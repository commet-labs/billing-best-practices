# Billing Checklist

A pre-launch checklist for SaaS billing. Go through each section before accepting real payments. Billing bugs are the most expensive kind -- they either cost you money or damage customer trust.

## Sandbox Testing

- [ ] **Create a test subscription end-to-end.** Customer creation, plan selection, checkout, payment, active subscription. Verify every step.
- [ ] **Test each plan.** Free, paid monthly, paid yearly, trial. Each path has different logic.
- [ ] **Test success and decline payment methods.** Use the sandbox credentials documented for the provider configured on the organization.
- [ ] **Verify invoice generation.** After a billing cycle, check that invoices contain the correct line items, amounts, and tax.
- [ ] **Test the full billing cycle.** Advance the sandbox Test Clock (dashboard Dev Tools, or `commet.testClock.advance(...)` and poll `commet.testClock.get()` until the run finishes). Verify renewals, trial conversion, dunning retries and scheduled changes.

```typescript
import { Commet } from "@commet/node";

const commet = new Commet({ apiKey: process.env.COMMET_API_KEY! });

// Create a test customer
const customer = await commet.customers.create({
  fullName: "Test Customer",
  email: "test@example.com",
  externalId: "test_user_001",
});

// Create a subscription
const subscription = await commet.subscriptions.create({
  customerId: customer.id,
  planId: "pln_pro",
});

// Verify the subscription is in the expected state
console.log(subscription.status); // "pending_payment" or "active" (free)
```

## Webhook Endpoints

- [ ] **Webhook URL is configured and reachable.** Test with a ping event.
- [ ] **Verify signature validation.** Reject requests with invalid signatures.
- [ ] **Handle all critical events:**
  - `subscription.activated`
  - `subscription.canceled`
  - `subscription.plan_changed` (also sent when a cancellation or exhausted dunning moves the subscription to the plan group's default plan)
  - `subscription.past_due`
  - `payment.failed`
  - `payment.recovered`
  - `invoice.created`
- [ ] **Idempotent handlers.** Processing the same event twice should not create duplicate side effects.
- [ ] **Return 200 quickly.** Do heavy processing async. Webhook timeouts cause retries.
- [ ] **Log every event.** You'll need this for debugging billing issues in production.

```typescript
app.post("/webhooks/commet", express.raw({ type: "application/json" }), async (req, res) => {
  const event = commet.webhooks.verifyAndParse({
    rawBody: req.body.toString("utf8"), // raw bytes, not express.json()
    signature: req.header("x-commet-signature") ?? null,
    secret: process.env.COMMET_WEBHOOK_SECRET!,
  });

  // Reject requests with invalid signatures
  if (!event) {
    res.status(400).send("invalid signature");
    return;
  }

  // Return 200 immediately, process async
  res.status(200).send("ok");

  // Process the event
  await processEvent(event);
});
```

## Failed Payment Handling

- [ ] **Grace period is configured.** Customers should keep access during retries.
- [ ] **Retry schedule makes sense.** Not too aggressive (annoys payment processors), not too slow (loses recovery window).
- [ ] **Customer notification emails work, and only once.** Commet sends payment-failed, recovered and canceled emails unless customer emails are turned off. Either keep them or send your own, not both.
- [ ] **Payment update flow works.** Click the link in the failure email and verify the customer can update their card in one step.
- [ ] **In-app banner shows for past_due customers.** They should see a clear, non-blocking warning with a link to fix payment.
- [ ] **Exhausted retries end correctly.** With a plan-group default plan the subscription moves to it (`subscription.plan_changed`); otherwise it is canceled (`cancelReason: "dunning_exhausted"`). Access is updated, data is preserved, customer can resubscribe.

## Plan Changes

- [ ] **Upgrade works and is charged correctly.** Verify the prorated invoice has the right credit and charge amounts.
- [ ] **Downgrade schedules for end of period.** Customer keeps current plan until renewal.
- [ ] **Interval change (monthly to yearly) works.** Treated as upgrade, applied immediately.
- [ ] **Seats on upgrade.** Old extra-seat charges are not credited; seats above the new plan's included amount are billed for the full new period.
- [ ] **Usage overage is billed on upgrade.** Pending overage is charged at the old plan's rate.
- [ ] **Warning messages show for downgrades.** If seats or usage exceed the new plan's limits, the customer sees a clear warning before confirming.

## Tax Setup

- [ ] **Tax registrations are configured.** You must register in each jurisdiction where you have nexus before collecting tax.
- [ ] **Product tax category is correct.** Verify it against the tax system or Merchant of Record actually responsible for calculation.
- [ ] **Tax appears on test invoices.** Create a test subscription with a taxable address and verify tax is calculated.
- [ ] **Tax-exempt customers handled.** If you have B2B customers, verify VAT ID validation and reverse charge invoicing.
- [ ] **Refund reverses tax.** When you refund a payment, verify that the tax amount is also reversed.

## Customer Portal

- [ ] **Customers can view their invoices.** List and download.
- [ ] **Customers can update their payment method.** Without contacting support.
- [ ] **Customers can upgrade/downgrade.** With clear pricing and proration preview.
- [ ] **Customers can cancel.** With clear messaging about what they'll lose and when.
- [ ] **Customers can view their usage.** Current period usage, included amounts, overage.

## Multi-Currency (If Applicable)

- [ ] **Regional prices are set.** Round numbers in each currency, not just exchange rate conversions.
- [ ] **Country price resolution works.** Test request countries in Sandbox with the public Country override, including countries with and without a configured price.
- [ ] **Zero-decimal currencies are handled.** CLP, PYG, JPY, and KRW don't use decimal places.
- [ ] **Invoices show the correct currency.** All amounts in the subscription's currency.
- [ ] **Proration works in non-USD currencies.** Verify the math with a non-USD test subscription.

## Usage Tracking (If Applicable)

- [ ] **Usage events are being recorded.** Send test events and verify they appear in the billing system.
- [ ] **Included amounts are correct.** Verify that the first N units are free, then overage kicks in.
- [ ] **Overage pricing is correct.** Send events beyond the included amount and check the invoice.
- [ ] **Usage resets at period boundaries.** Verify that monthly resets happen correctly, especially for quarterly/yearly plans.
- [ ] **Idempotent event tracking.** Sending the same event twice should not double-count.

```typescript
// Test usage tracking
await commet.usage.track({
  customerId: "cus_test",
  featureCode: "api_calls",
  value: 1,
  eventId: "usage_abc123",
}, { idempotencyKey: "req_abc123" });
```

## Credits and Balance (If Applicable)

- [ ] **Credits block when exhausted, unless the plan allows credit overage.** By default access is denied when plan credits + purchased credits = 0; with `blockOnExhaustion: false` and a price per credit, the shortfall is billed at renewal.
- [ ] **Credit purchase works.** Customer buys a quantity of credits, credits are available immediately.
- [ ] **Purchased credits survive cancellation.** Cancel and reactivate, verify purchased credits are restored.
- [ ] **Balance top-up works.** Customer adds funds, balance is updated immediately.
- [ ] **Balance blocking/overage works.** Test both `blockOnExhaustion: true` (blocks immediately) and `false` (allows negative balance, charges at period end).

## Monitoring and Alerts

- [ ] **Webhook deliveries are healthy.** Billing runs inside Commet, so there is no billing cron for you to monitor. Watch for failed or deactivated webhook endpoints (Commet emails you) and reconcile invoices against payments.
- [ ] **Failed payment alerts are configured.** You should know when a payment fails, not just the customer.
- [ ] **Invoice generation errors are monitored.** A billing cycle that fails silently is worse than one that fails loudly.
- [ ] **Revenue dashboard shows correct numbers.** Reconcile totals with the configured provider backends and invoices.

## Before You Go Live

1. Run through every path in sandbox mode with test data.
2. Verify invoices match expected amounts to the penny.
3. Test payment failures, retries, and cancellation end-to-end.
4. Confirm webhooks are processing reliably.
5. Check tax calculations for your key markets.
6. Verify the customer portal works for all self-service actions.
7. Switch API keys from test to live.
8. Monitor the first real billing cycle closely.

## Related

- [Subscription Lifecycle](./subscription-lifecycle.md) - States and transitions to test
- [Failed Payments](./failed-payments.md) - Dunning flow to verify
- [Tax Compliance](./tax-compliance.md) - Tax registration requirements
- [Multi-Currency](./multi-currency.md) - Currency-specific testing
