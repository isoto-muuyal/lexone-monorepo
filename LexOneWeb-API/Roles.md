# LexOne — Roles and Permissions

Four roles exist in the system, stored as `role` on every user document.
Account creation for `admin` is seeded directly; all other roles self-register via their respective signup flows.

---

## 1. user — Client

Clients are individuals seeking legal help.

| Area | Permissions |
|------|-------------|
| Account | Register · Login · Forgot/reset password · Edit profile · Deactivate/delete account |
| Search | Browse and search lawyers by name or specialty |
| Appointments | Book appointments with a lawyer · View own upcoming/past appointments |
| Bookings (legacy) | Book a service · View booking status and details · Pay for a booking |
| Documents | No access to case documents |
| Chat | Chat with their assigned lawyer |
| Notifications | Receive push notifications for appointment changes and booking updates |

**Auth middleware:** `userJwt`
**Frontend routes:** `/user/*`

---

## 2. tasker — Lawyer / Attorney

Lawyers can practice independently or be assigned to a law office (despacho).

| Area | Permissions |
|------|-------------|
| Account | Register · Login · Forgot/reset password · Edit profile and bio · Upload credential documents |
| Availability | Set weekly availability windows · Add and delete calendar blocks |
| Appointments | View all own appointments · Accept/update/cancel appointments · Mark as paid |
| Cases | Create cases · Add activities · Upload case documents · Link clients to cases |
| Clients | View own client list and client details (plus despacho colleagues' clients if in a despacho) |
| Services | Add and manage services |
| Portfolio | Manage portfolio entries |
| Verification | Submit documents for verification |
| Subscription | View subscription status (trial / basic / pro) · Select a plan · Checkout via Stripe or PayPal · Cancel subscription |
| Notifications | Receive push notification when a client books a new appointment |

**Despacho membership:** A lawyer can belong to at most one despacho (`despachoId` field). When set, they share visibility of clients and cases with office colleagues via `getScopeTaskerIds()`.

**Auth middleware:** `taskerJwt` (most routes), `commonJwt` (shared read routes)
**Frontend routes:** `/tasker/*`

---

## 3. despacho — Law Office

A despacho is a law firm that manages a group of lawyers (taskers).

| Area | Permissions |
|------|-------------|
| Account | Register · Login · Edit office profile · Change password |
| Lawyers | Add lawyers to the office (up to `maxSeats`) · View office roster · Remove a lawyer |
| Cases & Clients | View all clients and cases across all office lawyers |
| Dashboard | Office-wide dashboard with combined stats |
| Subscription | Manage office subscription (separate from individual lawyer plans) |

**Seat cap:** Controlled by the `maxSeats` field (default 10) set at signup or by admin override.

**Auth middleware:** `despachoJwt`
**Frontend routes:** `/despacho/*`

---

## 4. admin — Platform Administrator

Admins manage the entire platform. There is no public signup; admin accounts are seeded via `node_api/scripts/seedAdmin.js`.

| Area | Permissions |
|------|-------------|
| Users | List all users (filter by role / plan / status) · Freeze / unfreeze a user · Soft-delete a user · Export users as CSV |
| Plans | Override any tasker's subscription plan (trial / basic / pro) |
| Subscriptions | View all subscriptions · Filter by status / plan · Override any subscription record |
| Pricing | Set plan prices, storage limits, Stripe Price IDs, PayPal Plan IDs, trial duration |
| Reports | View site-wide usage reports |
| Banners | Create · toggle · delete homepage banners |
| App settings | Manage app defaults and help text |

**Auth middleware:** `adminJwt`
**Frontend routes:** `/admin/*`

---

## Status codes on user documents

| `status` value | Meaning | Who sets it |
|----------------|---------|-------------|
| `1` | Active (default) | — |
| `0` | Frozen — cannot log in | Admin via `/admin/users/:id/freeze` |
| `2` | Soft-deleted | Admin via `DELETE /admin/users/:id` |

---

## Subscription plans (tasker only)

| Plan | Features |
|------|----------|
| `trial` | Full access for 30 days (configurable); reverts to restricted after expiry |
| `basic` | Standard profile, chat, 500 MB document storage, appears in search |
| `pro` | Top-of-search placement, 5 GB storage, required for despacho membership |

Plan status is further refined by `subscriptionModel.status`: `trialing`, `active`, `past_due`, `cancelled`, `expired`.
