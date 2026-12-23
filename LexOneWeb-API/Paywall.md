# Paywall / Entitlements (lawyers)

The paying customers are the lawyers (role `tasker`, plus `despacho`). Some features will be
capped or put behind a paywall. Every API endpoint now has an entitlement entry that controls
whether a lawyer may use it, based on their subscription.

**Current state: every endpoint is `allowed: true`, so nothing is blocked.**

## Pieces

| File | Role |
|---|---|
| `node_api/src/config/entitlements.json` | The registry: one entry per endpoint (209 today), keyed by `"METHOD /full/path"`. |
| `node_api/src/middlewares/entitlements.js` | `applyEntitlements(router, prefix)` adds the check in front of every route. It is called in `src/app.js` for `/api/v1` and `/web/api/v1`. |
| `node_api/src/middlewares/subscriptionGate.js` | `evaluateSubscription(tasker_id, plans)` checks trial, active subscription, `past_due` grace period and plan. It is shared with the existing `requireActiveSubscription` middleware. |
| `node_api/scripts/generateEntitlements.js` | Regenerates the registry from the route files. It keeps existing edits, adds new routes as `allowed: true` and drops routes that no longer exist. |
| `node_api/tests/entitlements.test.js` | Fails if any route is missing from the registry, or if anything is not `allowed: true`. Update that second assertion once you start paywalling. |

## Entry format

```json
"POST /web/api/v1/tasker/appointments": {
  "feature": "tasker.appointments",
  "allowed": true,
  "plans": ["pro"],
  "cap": 10
}
```

- `feature` groups endpoints. It is generated from the first two path segments; rename it freely.
- `allowed`:
  - `true` means the endpoint is open to everyone.
  - `false` means the lawyer, identified by `tasker_id` in params, body or query, needs an active
    trial or subscription. When `plans` is set, the subscription must also be on one of those
    plans. Otherwise the response is `{ status_code: 402, authorized: false, feature, message }`.
- `cap` is optional and is not enforced generically. Its value is passed to the controller as
  `req.entitlement.cap`, and the controller counts its own usage, for example the number of
  cases or clients, then returns 402 once the cap is reached.

## What clients see on every endpoint

- `req.entitlement = { feature, authorized, cap }` is available to controllers.
- Response header `X-Feature-Access: allowed | denied`.
- JSON object responses include `"authorized": true|false`. Mobile decoders ignore unknown keys,
  so this does not break existing apps. The apps can use the flag to show lock or upgrade UI.

## Client handling

| Platform | Where | Behaviour |
|---|---|---|
| Android | `api/PaywallInterceptor.kt`, `api/PaywallHandler.kt` | OkHttp interceptor; upgrade dialog opens `AccountPlanActivity`. |
| Web | `web_src/src/utils/paywall.js`, installed in `src/index.js` | Global axios response interceptor; antd modal opens `/tasker/account-plan` (lawyer) or `/despacho/subscription` (despacho). |

The web app triggers only on `authorized === false` in the body or `X-Feature-Access: denied`.
A denial with `status_code: 403` shows "account inactive"; any other denial shows "upgrade plan".
A plain `status_code: 403` without `authorized: false` is ignored, because the backend also
uses 403 for unrelated errors such as "You can't delete this account". Android currently treats
every 403 as a frozen account and should adopt the same rule.

`app.js` sets `cors({ exposedHeaders: ["X-Feature-Access"] })` so browsers on another origin can
read the header.

## Workflow to paywall a feature

1. In `entitlements.json`, set `"allowed": false` and optionally `plans` and `cap` on the
   endpoints of that feature.
2. Update the "everything allowed" assertion in `tests/entitlements.test.js`.
3. In the apps, handle `status_code: 402` and `authorized: false` by showing the upgrade screen.

After adding routes, run `node scripts/generateEntitlements.js`. Routes missing from the
registry are allowed by default and logged at startup.

## Known gaps

- Subscriptions are mounted and PayPal is wired (see [Subscriptions.md](./Subscriptions.md)).
  Selling requires the PayPal setup steps listed there.
- The lawyer is identified from the **verified JWT** (`Authorization` header, roles `tasker` and
  `despacho`), so the same rule applies on iOS, Android and Web and cannot be spoofed with another
  `tasker_id`. Only routes without a token fall back to `tasker_id` in params, body or query.
  Clients (`user`), admins and anonymous requests are never paywalled.
