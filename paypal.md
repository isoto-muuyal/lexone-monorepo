# PayPal for LexOne: setup guide and plan for lawyer payments

This guide covers two things:

1. **Part A: lawyer subscriptions.** Lawyers and despachos pay LexOne every month. This is already built; it only needs the PayPal side set up.
2. **Part B: clients paying lawyers through the app.** This is not built yet. Part B explains the options, what PayPal requires, and what the code needs.

PayPal moves its menus from time to time. The menu paths below were correct when this was written; if one has moved, search for the item's name in the PayPal site's help search.

The technical reference for Part A is `LexOneWeb-API/Subscriptions.md`.

---

## Part A: lawyer subscriptions (already built)

### What you need to create

| # | What | Where | Notes |
|---|---|---|---|
| 1 | PayPal **Business** account | paypal.com → Sign Up → Business account | Personal accounts can't use the Subscriptions API. |
| 2 | Verified email and linked bank account | paypal.com → Wallet → Link a bank | In Mexico this is a CLABE in the same legal name as the account. |
| 3 | Business details | paypal.com → Settings (gear icon) → Business information | Legal name, RFC, address, phone, website `https://lex-one.online`, ID of the legal representative. |
| 4 | Currency | paypal.com → Wallet → Currencies | Must match `currencyCode` in LexOne Admin → Pricing (for example MXN). |
| 5 | **Sandbox** REST app | developer.paypal.com → Apps & Credentials → switch to **Sandbox** → Create App (type: Merchant) | Gives a sandbox Client ID and Secret. |
| 6 | Sandbox test buyer | developer.paypal.com → Testing Tools → Sandbox Accounts | A "Personal" account is created by default. Use it to approve test payments. |
| 7 | **Live** REST app | developer.paypal.com → Apps & Credentials → switch to **Live** → Create App | Only after sandbox testing works. Live has its own Client ID and Secret. |

You do **not** create the plans or the webhook by hand. The setup script creates them (step 3 below).

### What you need to do on your end

1. **Set prices.** In LexOne Admin → Pricing, set the Basic, Pro and Despacho monthly prices and the currency.
2. **Set the server environment variables** on the API server, not in git:

   | Variable | Value |
   |---|---|
   | `PAYPAL_MODE` | `sandbox` first, `live` later |
   | `PAYPAL_CLIENT_ID` | Client ID from the app in step 5 (or 7) |
   | `PAYPAL_CLIENT_SECRET` | Secret from the same app |
   | `WEB_URL` | `https://lex-one.online` (PayPal sends users back here) |
   | `PAYPAL_WEBHOOK_ID` | Printed by the setup script in the next step |

3. **Run the setup script** from `node_api/` on the server:

   ```sh
   node scripts/paypalSetup.js --webhook-url=https://api.lex-one.online/web/api/v1/subscription/paypal/webhook
   ```

   It creates the PayPal product, the three monthly plans and the webhook, and saves their IDs in LexOne Settings. Copy the printed webhook ID into `PAYPAL_WEBHOOK_ID` and redeploy.

4. **Test in sandbox.** Log in on the web as a lawyer → Suscripción → choose Pro → Pagar con PayPal → approve with the sandbox buyer. The plan should show "Activa", and Admin → Suscripciones should list it with provider PayPal.
5. **Go live.** Switch the variables to the Live app with `PAYPAL_MODE=live`, deploy, run the script again (live has its own plans and webhook), set the new `PAYPAL_WEBHOOK_ID`, and deploy again.
6. **After any price change**, run `node scripts/paypalSetup.js --force`. PayPal plans have a fixed price. Existing subscribers keep the old price until they subscribe again.

### Where to check things later in PayPal

| To see | Where |
|---|---|
| Subscriptions and their status | paypal.com → Pay & Get Paid → Subscriptions |
| Plans created by the script | paypal.com → Pay & Get Paid → Subscriptions → Subscription plans |
| Webhook and recent deliveries | developer.paypal.com → Apps & Credentials → your app → Webhooks |
| Received money | paypal.com → Activity |

### Mobile apps

Lawyer subscriptions unlock features inside the app, so Apple and Google treat them as digital goods: on iOS and Android they must be sold through in-app purchase, not PayPal. Today the apps only show the current plan, and lawyers pay on the web. Part B is different, because it pays for a real-world legal service (see the end of Part B).

---

## Part B: clients paying lawyers through the app (new)

**Yes, this can be added.** Today appointments are always created with price 0 and no online payment, and lawyers can only mark an appointment paid by hand as cash.

The main question is **whose account receives the money**. There are three options:

| Option | How the money moves | LexOne commission | What PayPal requires | Effort |
|---|---|---|---|---|
| **1. Multiparty (marketplace), recommended** | Client pays and the money lands directly in the **lawyer's own PayPal account**. LexOne can keep a fee automatically. | Yes (`platform_fees`) | LexOne must be approved as a PayPal **partner or platform**, and each lawyer connects their PayPal account through PayPal's onboarding. | High |
| **2. Collect, then pay out** | Client pays **LexOne's** account; LexOne later sends lawyers their share with PayPal Payouts. | Yes | Payouts must be enabled on LexOne's account (PayPal reviews this). LexOne holds third-party money, which has legal and tax consequences: check with your accountant about invoices (CFDI) and holding client funds. | Medium |
| **3. Direct link, quick MVP** | Each lawyer saves their PayPal.me link or PayPal email. The client pays the lawyer directly, then the lawyer marks the appointment paid. | No | Nothing. | Low |

Recommendation: start with **option 3** now if you want something this month, and apply for **option 1** in parallel, because PayPal approval takes time. Avoid option 2 unless your accountant approves LexOne holding clients' money.

### Option 1: what you need to create and request

| # | What | Where |
|---|---|---|
| 1 | Apply to become a PayPal platform or partner (PayPal Complete Payments / multiparty) | developer.paypal.com → search "Multiparty" or "Partner"; PayPal usually requires talking to their sales or partner team. Ask for "Partner Referrals API" and "platform fees" for Mexico. |
| 2 | Partner credentials and your partner **merchant ID** | Given by PayPal after approval (developer.paypal.com → your app shows the partner features). |
| 3 | Webhook for order and onboarding events | developer.paypal.com → your app → Webhooks → Add Webhook. Events: `CHECKOUT.ORDER.APPROVED`, `PAYMENT.CAPTURE.COMPLETED`, `PAYMENT.CAPTURE.REFUNDED`, `MERCHANT.ONBOARDING.COMPLETED`, `MERCHANT.PARTNER-CONSENT.REVOKED`. |
| 4 | Decide the commission | Business decision: a percentage or fixed amount LexOne keeps from each payment. |
| 5 | Refund and cancellation policy | Business decision: who refunds, until when, and what happens to LexOne's fee. |

What each lawyer must do: have a PayPal **Business** account, then tap "Connect PayPal" in LexOne once. PayPal shows its own sign-up/consent screen and returns them to LexOne.

### Option 1: what the code needs

| Repo | Work |
|---|---|
| `lexone-api` | Lawyer PayPal onboarding: create a Partner Referral link, handle the return, store the lawyer's `paypal_merchant_id`, and track onboarding status. |
| `lexone-api` | Prices on appointments: the lawyer sets a consultation price. Today `price_amount` is always 0. |
| `lexone-api` | Checkout: create a PayPal Order with `payee.merchant_id` = the lawyer and `platform_fees` = LexOne's commission. Capture it after the client approves. Set `payment_method = online` and `payment_status`. |
| `lexone-api` | A PayPal webhook that verifies the signature with PayPal (reuse `utils/paypal.js` `verifyWebhook`) and handles capture, refund and consent-revoked events. |
| `lexone-api` | **Security fix first:** `POST /payments/webhook` (appointment payments) has no authentication and no signature check, so anyone can mark an appointment as paid. Verify the provider's signature or remove the route. |
| `lexone-api` | Refunds and the lawyer's payment history (feeds the "Cobros" screen). |
| `lexone-web` | Lawyer: "Connect PayPal", consultation price, payment history. Client: "Pay with PayPal" when booking, plus a payment status on the appointment. |
| `lexone-ios` | Same as web. Use PayPal's iOS SDK or a secure web checkout (`ASWebAuthenticationSession`). |
| `lexone-android` | Same as web. Use PayPal's Android SDK or Custom Tabs checkout. |

### Option 3 (quick MVP): what the code needs

| Repo | Work |
|---|---|
| `lexone-api` | Save `paypal_me_url` on the lawyer profile and return it on the public profile and on appointments. |
| `lexone-web`, `lexone-ios`, `lexone-android` | Lawyer: field for the PayPal.me link. Client: a "Pay with PayPal" button that opens the link. Lawyer: "Mark as paid" on the appointment (the endpoint already exists). |

### App Store and Play Store

Paying a lawyer for a legal consultation is a real-world service, not a digital feature. Apple and Google allow non-store payment methods such as PayPal for these payments, so this flow can live inside the iOS and Android apps. This differs from lawyer subscriptions (Part A), which must stay on the web or move to in-app purchase. Keep the two flows separate in the app so store reviewers can see the difference.

### Decisions needed from you

1. Option 1, 2 or 3, or option 3 now and option 1 later.
2. LexOne's commission per payment, if any.
3. Who refunds and the cancellation window.
4. Whether lawyers set one consultation price or a price per appointment type (online, in person).
