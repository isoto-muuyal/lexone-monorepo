# Admin Account Management — Plan

## What exists today (`/admin`, `web_src/src/Pages/Admin/AdminDashboard.js`, `adminJwt`)

| Capability | Endpoint | UI |
|---|---|---|
| List or search users and lawyers, filtered by role, plan and status | `GET /web/api/v1/admin/users` | Users tab |
| Export CSV | `GET /admin/users/export` | Users tab |
| Disable (freeze, `status: 0`) | `POST /admin/users/:user_id/freeze` | Users tab |
| Enable (unfreeze, `status: 1`) | `POST /admin/users/:user_id/unfreeze` | Users tab |
| Remove (soft delete, `status: 2`) | `DELETE /admin/users/:user_id` | Users tab |
| Set plan (`trial`, `basic`, `pro`) | `POST /admin/users/:user_id/plan` | Users tab |
| Approve or revoke a lawyer (`verified` 1/0, shown in the apps as `profile_verified`) | `POST /admin/users/:user_id/verify` | Users tab, "Aprobación" column |
| Override a subscription | `POST /admin/subscriptions/:id/override` | Subscriptions tab, **broken**: its router is not mounted (see `Paywall.md`) |

## Missing (this plan)

1. **Profile detail view** showing every profile field: identity, role, plan, trial end, status,
   created date, login providers (Google or Apple, never their IDs), lawyer data (categories,
   location, rating) and despacho membership.
2. **Edit profile**: name, email, mobile, location, `about` and categories. Approving a lawyer
   is already done with `POST /admin/users/:user_id/verify`.
3. **Restore** a soft-deleted account (`status: 2` back to `1`).
4. **Payment method**: card brand, last 4 digits, expiry date and provider. Never store or show
   full card data.
5. **Payment history**: subscription charges (paid, failed, refunded) and, for lawyers, the
   appointment payments they received.

## Backend (`node_api`)

### Phase 0: prerequisites
- Mount `routes/subscriptions.js` in `WebmainRoutev1.js` and configure the Stripe and PayPal
  environment variables. Without it there are no subscription records, webhooks or charges.
- Add a model `subscriptionInvoiceModel` with these fields: `subscriber_id`, `provider`,
  `provider_invoice_id`, `amount`, `currency`, `status`, `period_start`, `period_end`, `paid_at`
  and `hosted_invoice_url`.
  - The Stripe webhooks `invoice.paid`, `invoice.payment_failed` and `charge.refunded` fill it.
  - The PayPal webhooks `PAYMENT.SALE.COMPLETED` and `PAYMENT.SALE.REFUNDED` fill it too.
  - With a local record, history works even when the provider API is slow, and both providers
    share one format.

### Phase 1: endpoints (all `adminJwt`, all logged to `logModel`)

| Method | Path | Returns / does |
|---|---|---|
| GET | `/admin/users/:user_id` | Full profile, current subscription and payment method summary |
| PUT | `/admin/users/:user_id` | Edits an allow-listed set of fields; validates email and mobile uniqueness |
| POST | `/admin/users/:user_id/restore` | Sets `status: 1` on soft-deleted accounts |
| GET | `/admin/users/:user_id/payment-method` | Stripe: `customers.retrieve` plus `paymentMethods.list` for brand, last4, exp and default. PayPal: payer email and billing agreement status |
| GET | `/admin/users/:user_id/payments?offset&limit` | `subscriptionInvoices` plus `paymentTransactions` (appointment payments), merged and sorted by date |

Every new route needs an entry in `entitlements.json`; run `scripts/generateEntitlements.js`.

### Security
- Only fields on an allow-list are editable: role, password, provider IDs and tokens are not.
- Responses never include password hashes, provider IDs or full payment data.
- Each admin mutation creates an audit log entry with the admin ID, user ID, changed fields and a
  timestamp.

## Web (`web_src`)

- Users tab: clicking a row opens a **User drawer** (antd `Drawer`) with these tabs:
  - **Profile**: read view plus an Edit form calling `PUT /admin/users/:id`.
  - **Subscription**: plan, status and period, with the existing override and set-plan actions.
  - **Payment method**: card or PayPal summary.
  - **Payments**: a paginated table with date, concept, amount, status and an invoice link.
  - **Actions**: Enable, Disable, Remove and Restore, each behind a confirmation modal.
- Show status badges in the list: Active, Disabled, Deleted, Trial, Past due.

## Phases and estimate

| Phase | Scope | Size |
|---|---|---|
| 0 | Mount subscriptions router, invoice model, webhooks | M |
| 1 | Admin detail, edit, restore, payment method and payments endpoints, with tests | M |
| 2 | Web User drawer with its 4 tabs | M |
| 3 | Audit log view, filters by payment status | S |

## Open decisions

- Should "Remove" stay a soft delete or also allow a hard delete (data purge on request)?
- Should admins be able to edit a lawyer's email, given that it is their social login identity?
