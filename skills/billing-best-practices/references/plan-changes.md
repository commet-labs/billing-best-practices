# Plan Changes

Customers change plans. Upgrades, downgrades, interval changes -- each has different timing, billing implications, and customer impact. Getting this wrong means either overcharging customers or giving away free access.

## The Core Rule

Define upgrade and downgrade direction in the catalog. In Commet, plan groups use `sortOrder`; price is not the classifier. Interval direction and paid/free transitions have their own explicit rules.

The catalog decides by default. An API request between paid plans can choose for itself: `effective: "now"` applies the change at once with proration, `effective: "period_end"` waits for the renewal, and either one accepts any paid plan of the organization, also outside the plan group.

## Upgrades (Higher-Ordered Plan)

| Aspect | Behavior |
|--------|----------|
| When applied | Immediately |
| Billing period | Resets from change date |
| Allocations | Reset to new plan values |
| Proration | Credit for unused old plan, full charge for new plan |

```typescript
import { Commet } from "@commet/node";

const commet = new Commet({ apiKey: process.env.COMMET_API_KEY! });

const subscription = await commet.subscriptions.getActive({
  customerId: "cus_abc123",
});

await commet.subscriptions.changePlan({
  id: subscription.id,
  newPlanId: "pln_pro",
});

// Happens immediately:
// 1. Credit calculated for unused days on old plan
// 2. New plan charged at full price (period resets)
// 3. Prorated invoice generated
// 4. Usage/credits/balance reset to new plan values
```

### What Resets on Upgrade

| Model | What Happens |
|-------|-------------|
| Metered | Usage window resets. Pending overage billed at old rate. |
| Credits | Plan credits reset to new plan value. Purchased credits preserved. |
| Balance | Balance reset to new plan's included balance. |
| Seats | New included count applies. Extra seats recalculated. |

## Downgrades (Lower-Ordered Plan)

| Aspect | Behavior |
|--------|----------|
| When applied | At end of current period |
| During current period | Customer keeps current plan and all features |
| Credit | None -- they already paid and get to use it |
| At renewal | Switches to the new plan's current version and price |

```typescript
const subscription = await commet.subscriptions.getActive({
  customerId: "cus_abc123",
});

await commet.subscriptions.changePlan({
  id: subscription.id,
  newPlanId: "pln_starter",
});

// Nothing changes right now
// At next renewal: switches to Starter, charges Starter price
```

### Downgrade Warnings

#### Seats Exceeding New Limit

If the customer has 8 active seats and downgrades to a plan with 5 included seats, the outcome depends on the target plan's seat feature:

- **Overage enabled:** they can downgrade and pay for 3 extra seats at the new plan's rate. Show: "You have 8 active seats. The Starter plan includes 5. You'll be charged for 3 extra seats at $15/seat."
- **Overage disabled:** an immediate change is rejected with `seat_limit_exceeded`. A scheduled downgrade returns `seatLimitWarning` and is canceled at renewal if seats still exceed the limit; one that sends `effective` is rejected at once instead. Ask the customer to remove seats first.

#### Usage Exceeding New Limit

If the customer's current usage would exceed the new plan's included amount, show the estimated overage cost at the new plan's pricing.

## Billing Interval Changes

Changing the billing interval uses the order weekly, monthly, quarterly, semiannual, yearly:

| Change | Behavior | Reason |
|--------|----------|--------|
| Monthly to Yearly | Immediate | Commitment upgrade (customer gets better price) |
| Yearly to Monthly | End of period | Commitment downgrade (customer already paid for the year) |

```typescript
// Monthly to yearly -- applied immediately
const subscription = await commet.subscriptions.getActive({
  customerId: "cus_abc123",
});

await commet.subscriptions.changePlan({
  id: subscription.id,
  newBillingInterval: "yearly", // same plan, different interval
});

// Customer gets credit for unused monthly period
// Charged full yearly price, new annual period starts
```

## Combined Changes

### Upgrade + Interval Change

Interval direction is evaluated before plan-group order. A move to a longer interval is immediate even when the target plan has a lower order.

### Downgrade + Interval Change

A move to a shorter interval is scheduled even when the target plan has a higher order. When the interval does not change, plan-group order decides.

## Intro Offers and Plan Changes

An applied Offer (intro or otherwise) belongs to the subscription. On a plan or interval change it continues on the new plan for the cycles it still had left, and the change charge counts as the next discounted cycle. It ends with the change only when the Offer's plan or interval limit leaves out the new plan or interval, when the change moves to a free plan, or when an immediate change passes its own `offerId` or `promoCode`, which then applies with its full duration. A scheduled change accepts neither.

- Proration credit is based on what they actually paid (the intro price), not the list price
- Automatic Introductory Offer eligibility is evaluated at creation; an active, past-due, or paused subscription in the organization disqualifies it

## Edge Cases

### Upgrade on Day 1 of Cycle

Credit is nearly 100% of the old plan. The customer effectively pays the price difference.

### Upgrade on Last Day of Cycle

Credit is minimal. The customer paid for almost the entire old cycle before switching.

### Multiple Upgrades in Same Period

Each upgrade is calculated independently. If a customer upgrades from A to B to C in the same period, the B-to-C proration is based on B's price and the time since the B upgrade, not anything related to A.

### Upgrade Then Downgrade Request

If a customer upgrades and then immediately requests a downgrade, the downgrade is scheduled for the end of the period. No refund for the upgrade.

### Reactivation After Cancellation

A canceled subscription can be reactivated through the reactivation operation. Reactivation charges first and restores state only after payment succeeds. It returns on the latest version of what was bought: the plan's current version for a plan code, the experiment's latest version for an experiment code while it runs, or the same version for a `planVersionId`. Active add-ons that version does not sell are deactivated.

## Consumption Model Changes

Commet does not require plans in a group to share a consumption model (metered, credits, or balance). An immediate change resets the allocation owned by the new plan's model, and purchased credits are preserved. Before mixing models in one group, decide how customers should experience unused usage, credits, or balance when they switch.

## Plan Change Events

Listen for plan change events to update your application:

```typescript
app.post("/webhooks/commet", express.raw({ type: "application/json" }), async (req, res) => {
  const event = commet.webhooks.verifyAndParse({
    rawBody: req.body.toString("utf8"), // raw bytes, not express.json()
    signature: req.header("x-commet-signature") ?? null,
    secret: process.env.COMMET_WEBHOOK_SECRET!,
  });

  if (!event) {
    res.status(400).send("invalid signature");
    return;
  }

  switch (event.event) {
    case "subscription.plan_changed":
      await updateCustomerFeatures(
        event.data.customerId,
        event.data.currentPlan.id
      );
      break;

    case "subscription.plan_change_scheduled":
      // Plan or interval change scheduled for end of period
      await showScheduledChangeNotice(
        event.data.customerId,
        event.data.scheduledPlan.id,
        event.data.effectiveAt
      );
      break;

    case "subscription.version_changed":
      // Same plan, newer version: features and prices may differ
      await refreshCustomerFeatures(event.data.customerId);
      break;
  }
});
```

A subscription can also move to a newer version of the same plan when you edit the plan and move existing subscribers; Commet never moves them on its own. Its features and prices change without a plan change, so refresh cached entitlements on `subscription.version_changed` or query feature access directly. A move now sends it at once; a move at renewal sends it at that renewal, whose invoice is already on the new version, and changes nothing in the current period before then.

A pending move that will not happen sends `subscription.version_change_canceled` with a `reason`: `canceled_by_merchant` when you revoke it or cancel its plan move, `version_change_failed`, or the code of what the subscription no longer fits at renewal, such as `addon_unavailable`. Neither event is sent when the subscription ends or changes to another plan before the move applies: a plan change lands on the new plan's current version and is reported by the plan change events. An endpoint receives version events only after it lists them.

## Related

- [Proration](./proration.md) - Detailed math for mid-cycle charges
- [Subscription Lifecycle](./subscription-lifecycle.md) - State transitions during changes
- [Invoicing](./invoicing.md) - How plan change invoices look
