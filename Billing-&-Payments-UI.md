# Billing & Payments UI

Frontend integration with Razorpay for passes, credits, and Pro subscription checkout.

---

## Overview

The frontend handles the client-side of all payment flows. The backend creates Razorpay orders, and the frontend opens the Razorpay checkout modal where the user completes payment. After payment, the frontend sends verification data back to the backend.

All billing logic is split across:
- `src/store/api/subscriptionApi.js` -- Pro subscription endpoints
- `src/store/api/passesApi.js` -- Pass and credit purchase endpoints
- `src/hooks/useSubscription.js` -- Subscription state and tier checks
- `src/hooks/usePasses.js` -- Pass purchase flow
- `src/hooks/useTrialLimit.js` -- Free tier usage tracking
- `src/components/subscription/PassPurchaseModal.jsx` -- Checkout modal UI
- `src/utils/razorpay.js` -- Razorpay checkout modal helpers
- `src/utils/formatPrice.js` -- Price formatting (INR/USD/GBP/EUR)
- `src/utils/region.js` -- Region detection for pricing
- `src/pages/PricingPage.jsx` -- Pricing plans display

---

## Razorpay Modal Integration

### SDK Loading

The Razorpay checkout SDK is loaded via a script tag in `index.html`:

```html
<script src="https://checkout.razorpay.com/v1/checkout.js"></script>
```

This provides the `window.Razorpay` constructor globally.

### Checkout Flow (Passes and Credits)

```
1. User clicks "Buy Now" on PricingPage
2. Frontend calls POST /api/v1/passes/order (or /passes/credit-order)
   → sends { pass_id, tool_ids, region }
3. Backend creates Razorpay Order → returns { order_id, amount, currency, key_id, user_email, user_name }
4. Frontend opens Razorpay checkout modal:

   const rzp = new Razorpay({
     key: response.key_id,
     amount: response.amount,
     currency: response.currency,
     order_id: response.order_id,
     prefill: { email: response.user_email, name: response.user_name },
     handler: (paymentResponse) => {
       // paymentResponse contains:
       // - razorpay_payment_id
       // - razorpay_order_id
       // - razorpay_signature
     }
   })
   rzp.open()

5. User completes payment inside modal (UPI, card, wallet, net banking)
6. Modal calls handler with { razorpay_payment_id, razorpay_order_id, razorpay_signature }
7. Frontend calls POST /api/v1/passes/verify with all three values + item_id, item_type
8. Backend verifies HMAC signature → grants pass/credits
9. Frontend shows success confirmation and refreshes subscription status
```

### Pro Subscription Checkout Flow

```
1. User clicks "Upgrade to Pro" on PricingPage
2. Frontend calls POST /api/v1/subscription/checkout
3. Backend creates Razorpay Subscription → returns { order_id, amount, currency, key_id }
4. Frontend opens Razorpay checkout modal with subscription_id
5. User pays first month
6. Modal returns { razorpay_subscription_id, razorpay_payment_id, razorpay_signature }
7. Frontend calls POST /api/v1/subscription/verify
8. Backend verifies → activates Pro tier
9. Frontend updates subscription status, UI reflects Pro access
```

---

## Checkout Flow UI

### PricingPage (`src/pages/PricingPage.jsx`)

The pricing page displays:

1. **Tier comparison** -- Free vs Pro feature matrix
2. **Pro subscription card** -- monthly price with regional pricing (INR/USD/GBP/EUR)
3. **Pass catalog** -- 24 passes organized by category (Micro, Day, Sprint, Marathon, etc.)
4. **Credit packs** -- 4 credit pack options (Ink Drop, Ink Pot, Ink Well, Ink Barrel)

### Regional Pricing

The frontend detects the user's region and displays prices accordingly:

| Region | Currency | Pro Price |
|--------|----------|-----------|
| India (IN) | INR | Rs. 399/mo |
| USA (US) | USD | $5/mo |
| UK (GB) | GBP | 4/mo |
| Europe (EU) | EUR | 4.50/mo |

Region detection uses the `src/utils/region.js` utility, and prices are formatted via `src/utils/formatPrice.js`.

### PassPurchaseModal

The `PassPurchaseModal` component (`src/components/subscription/PassPurchaseModal.jsx`) handles:

- Displaying pass details (name, duration, tools count, daily uses)
- Tool selection (for passes that let users choose which tools to include)
- Initiating the Razorpay checkout via `src/utils/razorpay.js`
- Showing loading/success/error states during the purchase flow

---

## Subscription Management UI

### Status Display

The `useSubscription` hook fetches subscription status from `GET /api/v1/subscription/status`:

```json
{
  "tier": "free",
  "tool_uses_today": { "uppercase": 2 },
  "free_uses_per_tool": 3,
  "daily_login_bonus": false,
  "credit_balance": 5,
  "active_passes_count": 1,
  "region": "IN",
  "razorpay_subscription_id": null
}
```

The UI displays:
- Current tier badge (Free / Pro)
- Usage counters per tool (X of 3 free uses remaining)
- Credit balance
- Active pass count
- Upgrade prompts when limits are reached

### Cancellation

Pro users can cancel their subscription via `POST /api/v1/subscription/cancel`. The UI shows a confirmation dialog and immediately reflects the downgrade to free tier.

---

## Pass and Credit Display

### Active Passes

Fetched via `GET /api/v1/passes/active`:

```json
{
  "passes": [
    {
      "id": "uuid",
      "pass_id": "day_single",
      "tools_count": 1,
      "uses_per_day": 10,
      "uses_today": 3,
      "expires_at": "2026-03-28T00:00:00Z",
      "is_active": true
    }
  ],
  "credits": [...],
  "total_credits": 15
}
```

The UI shows:
- Active passes with remaining uses and expiry countdown
- Credit balance with consumption history
- Tool-level access indicators (which tools each pass covers)

### Free Tier Tracking

The `useTrialLimit` hook tracks free tier usage on the client side:
- Displays "X uses remaining" badges on tool icons
- Shows an upgrade prompt when a tool's free limit is reached (403 response)
- Tracks usage via the subscription status endpoint

---

## Test Credentials for Development

When using Razorpay test keys (`rzp_test_*`), use these credentials in the checkout modal:

### Test Cards

| Card Number | Type | Result |
|-------------|------|--------|
| `4111 1111 1111 1111` | Visa | Success |
| `5104 0600 0000 0008` | Mastercard | Success |

- **Expiry:** Any future date (e.g., `12/26`)
- **CVV:** Any 3 digits (e.g., `123`)
- **OTP** (if prompted): `1234`

### Test UPI

| UPI ID | Result |
|--------|--------|
| `success@razorpay` | Success |
| `failure@razorpay` | Failure |

### Test Net Banking

Select any bank -- all auto-succeed in test mode.

---

## Tier System Reference

| Tier | Access | Limit |
|------|--------|-------|
| **Free** | All tools | 3 uses/tool/day (configurable) |
| **Pass** | Selected tools | Per pass definition (3-200 uses/day, 1-365 days) |
| **Credits** | Any tool | 1 credit = 1 use (FIFO consumption) |
| **Pro** | All tools | Unlimited |

### Access Check Order (Backend)

When a user invokes a tool:

1. **Pro subscriber?** -- allowed
2. **Active pass** covers this tool and has daily uses left? -- consume 1 use
3. **Credits available?** -- consume 1 credit (oldest first, FIFO)
4. **Under free daily limit?** -- consume 1 free use
5. **None of the above** -- blocked (403)

### Always-Free Tools

These tools are never rate-limited: `find_replace`, `compare`, `random_text`, `password`, `regex_test`, `fmt_settings`, `markdown`, `save_txt`, `save_json`. Drawer tools are also free.

---

## Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| Razorpay modal doesn't open | SDK not loaded | Check `<script src="https://checkout.razorpay.com/v1/checkout.js">` in `index.html` |
| 503 "Payments not configured" | Backend missing Razorpay keys | Add `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET` to backend `.env` |
| "Payment verification failed" | Wrong key secret on backend | Verify `RAZORPAY_KEY_SECRET` matches Razorpay dashboard |
| Pro not activating after payment | Verify endpoint failed | Check browser console for errors on `/subscription/verify` call |
| Prices showing wrong currency | Region detection issue | Check `src/utils/region.js` and `/subscription/status` response |
