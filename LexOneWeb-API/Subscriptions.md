# Subscriptions (PayPal)

Lawyers (`tasker`) and law offices (`despacho`) buy monthly plans on the **web**. PayPal charges
the card or PayPal balance every month and pays the money into the LexOne PayPal Business account.

| Who | Plans | Page | Effect while active |
|---|---|---|---|
| Lawyer | `basic`, `pro` | `/tasker/account-plan` | `User.plan` = `basic` or `pro` |
| Law office | `despacho` | `/despacho/subscription` | `User.plan` = `pro` for the office account |

Endpoint contracts: [Endpoints.md](./Endpoints.md) → "Subscriptions (PayPal / Stripe)".
Entitlement checks: [Paywall.md](./Paywall.md).

## How a purchase works

1. The web page calls `POST /subscription/checkout/paypal { plan }`. The API creates a PayPal
   subscription (`custom_id` = the account's `userId`) and stores it as `pending`.
2. The browser goes to PayPal; the user approves.
3. PayPal sends the user back to `…?checkout=success&provider=paypal&subscription_id=I-…`.
   The page calls `POST /subscription/paypal/confirm`, which reads the subscription from PayPal
   and activates the plan when PayPal reports `ACTIVE`.
4. PayPal webhooks keep it in sync afterwards (monthly payments, failed payments, cancellations).
   Every webhook is verified with PayPal (`verify-webhook-signature`) and the state is re-read from
   PayPal; unverified calls get `400`.
5. Cancel (`POST /subscription/cancel`) stops billing at PayPal right away. The plan stays active
   until the end of the paid month; an hourly job (`src/jobs/subscriptionExpiry.js`) then
   moves the account back to `basic`.
6. Switching plan (e.g. Basic → Pro) = new subscription. When the new one activates, the old one
   is cancelled at PayPal so nobody is billed twice.

## One-time setup (manual)

### 1. PayPal account

- A **PayPal Business** account in the name of the company (or person) that receives the money.
  Personal accounts cannot use the Subscriptions API.
- To open it PayPal asks for: legal business name and type, RFC/tax id, business address,
  phone, website (`https://lex-one.online`), the legal representative's ID, and a bank account
  (CLABE in Mexico) in the same name to withdraw funds. Verify the email and the bank account.
- Enable recurring payments if PayPal asks (Account Settings → Payments).
- The account currency should match `Settings.currencyCode` (Admin → Pricing shows it; e.g. `MXN`).

### 2. API app credentials

1. Sign in to <https://developer.paypal.com> with the business account.
2. Apps & Credentials → **Sandbox** → Create App (type: Merchant). Copy Client ID and Secret.
3. Later, the same in **Live** for real money.

### 3. API server environment (GitHub secrets of `lexone-api`, then deploy)

| Variable | Value |
|---|---|
| `PAYPAL_MODE` | `sandbox` first, `live` for production |
| `PAYPAL_CLIENT_ID` | from step 2 |
| `PAYPAL_CLIENT_SECRET` | from step 2 (never commit it) |
| `PAYPAL_WEBHOOK_ID` | printed by the setup script (step 5) |
| `WEB_URL` | `https://lex-one.online` (PayPal return/cancel pages) |

Env values win over the fields in Admin → Pricing. Prefer env for the secret.

### 4. Prices

Admin → Pricing: set **Basic**, **Pro** and **Despacho plan price** (monthly, in
`currencyCode`). Prices must be above 0.

### 5. Create the PayPal plans and webhook

From `node_api/` with the env above (e.g. inside the API container):

```bash
node scripts/paypalSetup.js --webhook-url=https://api.lex-one.online/web/api/v1/subscription/paypal/webhook
```

It creates the product, the three monthly plans and the webhook, and saves the plan ids and the
webhook id in Settings. Put the printed webhook id in `PAYPAL_WEBHOOK_ID` and redeploy.

After a price change run `node scripts/paypalSetup.js --force` (PayPal plans have a fixed price).
Current subscribers keep the old price until they subscribe again.

### 6. Test in sandbox, then go live

1. developer.paypal.com → Sandbox accounts: use the generated **personal** buyer account.
2. Log in on the web as a lawyer → Suscripción → choose Pro → Pagar con PayPal → approve with the
   sandbox buyer → back on LexOne the plan shows "Activa".
3. Admin → Suscripciones lists it with provider PayPal.
4. For live: set `PAYPAL_MODE=live` and the live Client ID/Secret, deploy, run the setup script
   again (live has its own plans and webhook), set the new `PAYPAL_WEBHOOK_ID`, deploy.

## Mobile apps

Do not sell these plans inside the iOS or Android apps. Apple (App Store Review Guideline 3.1.1)
and Google Play (Payments policy) require their own billing for digital subscriptions used in
the app, and reject apps that sell them with PayPal or link to an external checkout. Apps may show
the current plan (`GET /subscription/me`), and the user buys it on the web.

## Known gaps

- `POST /tasker/plan/:tasker_id` still lets a lawyer set `basic`/`pro` without paying (kept for the
  mobile apps). Restrict it to `basic` once paid plans are live.
- Annual billing exists only for Stripe price ids; PayPal plans are monthly.
