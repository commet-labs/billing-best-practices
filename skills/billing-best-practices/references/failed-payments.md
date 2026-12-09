# Failed Payments

Failed payments are the largest source of involuntary churn in SaaS. Most payment failures are recoverable -- expired cards, insufficient funds, bank holds -- but only if you handle them well. A good dunning flow recovers 50-70% of failed payments automatically.

## What Happens When a Payment Fails

```
Payment fails
  |
  v
Subscription --> past_due (access maintained)
  |
  v
Automatic retries (with backoff)
  |
  +--> Payment succeeds --> active (back to normal)
  |
  +--> All retries exhausted --> moves to the plan group's default plan, if there is one
                                (subscription.plan_changed with cancelReason)
                            --> otherwise canceled, cancelReason "dunning_exhausted" (access revoked)
```

The customer keeps access during the grace period: usage and seats keep working. This is intentional -- cutting off access immediately punishes customers for problems that are usually temporary and outside their control. New purchases are blocked, though: while `past_due`, plan changes, add-ons, credit purchases and balance top-ups are rejected until the outstanding invoice is paid, and the API error's `details.recoveryUrl` is the link where the customer pays it.

## Retry Schedule

Space retries to account for common recovery patterns: bank holds clear within hours, card limit resets happen overnight, and customers update payment methods within a few days.

In Commet the retry window is set per organization in **Settings → Revenue recovery**. Each window has a fixed calendar counted from the original decline:

| Window | Retries | Days after the failure |
|--------|---------|------------------------|
| 7 days (default) | 4 | 1, 3, 5, 7 |
| 14 days | 6 | 1, 3, 5, 7, 10, 13 |
| 21 days | 8 | 1, 3, 5, 9, 11, 13, 15, 20 |
| 30 days | 8 | 1, 3, 5, 9, 14, 19, 24, 29 |

A subscription never retries for longer than its billing period: weekly subscriptions always use 7 days and monthly ones at most 21. A subscription keeps the window it had when its payment failed. Each retry tries the default saved method, then the other saved methods on the same connection. When the last retry is declined, the invoice becomes `uncollectible`, `payment.retry_failed` fires, and the subscription moves to the plan group's default plan or is canceled.

```typescript
import { Commet } from "@commet/node";

const commet = new Commet({ apiKey: process.env.COMMET_API_KEY! });

// Check subscription status after a payment failure event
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
    case "payment.failed":
      // event.data.recoveryUrl is a ready-to-use pay link (no createRecoveryLink needed).
      // Commet already emails the customer unless customer emails are off,
      // so use this for in-app messaging.
      await showPaymentBanner(event.data.customerId, event.data.recoveryUrl);
      break;

    case "payment.recovered":
      await clearPaymentWarning(event.data.customerId);
      break;

    case "payment.retry_failed":
      // All retries exhausted -- the subscription was canceled
      // or moved to the plan group's default plan
      await handleInvoluntaryChurn(event.data.customerId);
      break;
  }
});
```

## Customer Communication

The emails customers get during a payment failure directly impact recovery rates. Be helpful, not threatening.

**Commet already sends these emails by default.** It emails the customer when a payment fails, when it is recovered, and when the subscription is canceled or its plan changes, unless customer emails are turned off in the organization settings (Customer communication). Choose one:

- Keep Commet's emails and use webhooks only for in-app messaging.
- Turn off customer emails and send the sequence below yourself, linking to `recoveryUrl` from `payment.failed`.

Don't do both, or customers get every message twice.

### Email Sequence

**Email 1: Payment failed (immediately)**
- Subject: "Your payment didn't go through"
- Tone: helpful, no urgency
- Content: what happened, link to update payment method
- Don't mention cancellation yet

**Email 2: Reminder (before final retry)**
- Subject: "Action needed: update your payment method"
- Tone: slightly more urgent
- Content: remind them of what they'll lose, link to update payment method

**Email 3: Final notice (after cancellation)**
- Subject: "Your subscription has been canceled"
- Tone: factual, helpful
- Content: what happened, how to resubscribe, what they lose

### Communication Principles

1. **Link directly to payment update.** Every email should have a one-click path to fix the issue.
2. **Show what they'll lose.** "Your team's 3 active projects will become read-only" is more effective than "your subscription will be canceled."
3. **Don't blame the customer.** "Your payment didn't go through" not "your card was declined."

## Grace Period Design

The grace period is the time between the first failure and cancellation. During this time the customer has full access while retries happen and they have the opportunity to update their payment method.

**Best practices:**
- Keep access during the entire grace period
- Show an in-app banner ("Payment issue -- update your card") but don't block usage
- Make the payment update flow as short as possible (one screen, pre-filled card form)

```typescript
// Show a banner for past_due customers
async function getSubscriptionBanner(customerId: string) {
  // getActive() returns only active or trialing subscriptions
  const { data } = await commet.subscriptions.list({
    customerId,
    status: "past_due",
  });
  const subscription = data[0];

  if (subscription) {
    // If you stored recoveryUrl from payment.failed, use it instead.
    // Call createRecoveryLink only when you need a fresh link.
    const recovery = await commet.subscriptions.createRecoveryLink({
      id: subscription.id,
    });

    return {
      type: "warning",
      message: "We couldn't process your payment. Please update your payment method.",
      action: recovery.url,
    };
  }

  return null;
}
```

## What Happens to Usage During Failure

| Consumption Model | During Grace Period | After Cancellation |
|-------------------|--------------------|--------------------|
| Metered | Usage continues to accumulate | Access ends |
| Credits | Plan + purchased credits remain available | No cancellation-specific balance reset |
| Balance | Balance remains available | No cancellation-specific balance reset |

## Involuntary Churn Prevention

Beyond retry logic and emails, there are structural decisions that reduce involuntary churn:

**Before the failure:**
- Send "card expiring soon" emails 30 days before expiration
- Use payment-method update and recovery capabilities exposed by the active provider
- Accept multiple payment methods

**During the failure:**
- Retry with smart timing (not just fixed intervals)
- Keep access during grace period
- Make payment update frictionless

**After cancellation:**
- Send a "we miss you" email with a direct resubscribe link
- Preserve purchased credits so reactivation feels seamless
- Don't delete their data immediately -- give them a window to come back

## Pre-Dunning: Card Expiry Warnings

The cheapest payment failure to recover is the one that never happens.

```typescript
// Capture card expiry from payment method events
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

  if (
    event.event === "payment_method.attached" ||
    event.event === "payment_method.updated"
  ) {
    const { customerId, card } = event.data;
    if (card) {
      await saveCardExpiry(customerId, card.expMonth, card.expYear);
    }
  }
});

// Then, in a daily job, warn customers whose saved card
// expires within the next 30 days
```

## Related

- [Subscription Lifecycle](./subscription-lifecycle.md) - How `past_due` fits into the state machine
- [Billing Checklist](./billing-checklist.md) - Pre-launch checks for payment failure handling
- [Invoicing](./invoicing.md) - How failed payment invoices are tracked
