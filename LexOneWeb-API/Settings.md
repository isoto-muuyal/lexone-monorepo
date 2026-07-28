# LexOne — Settings Audit

What settings each role can change, where they live in the code, and any gaps.

---

## 1. user — Client

| Setting | What it does | UI component | Backend endpoint |
|---------|-------------|--------------|-----------------|
| Push / booking notifications | Toggle on/off | `UserAccountSetting.js` | `POST /user/profile` (`booking_notification`) |
| Push / chat notifications | Toggle on/off | `UserAccountSetting.js` | `POST /user/profile` (`chat_notification`) |
| Edit profile (name, email, mobile, image) | Change personal info | `editProfileSettings.js` | `POST /user/profile` |
| Change password | Update login password | `ChangePassword.js` | `POST /user/resetpassword` (requires old password) |
| Delete account | Soft-delete the account | `UserAccountSetting.js` → modal | `POST /user/deleteaccount` |
| Language | Switch UI language | `Footer.js` language picker | `i18next` — client-side only, no persistence |

**Gap:** Language preference is not persisted to the server. On a new device the user returns to the default. Low priority for now.

---

## 2. tasker — Lawyer / Attorney

| Setting | What it does | UI component | Backend endpoint |
|---------|-------------|--------------|-----------------|
| Push / booking notifications | Toggle on/off | `TaskerAccountSetting.js` | `POST /tasker/profile` (`booking_notification`) |
| Push / chat notifications | Toggle on/off | `TaskerAccountSetting.js` | `POST /tasker/profile` (`chat_notification`) |
| Edit profile (name, email, mobile, bio, image) | Change personal info | `TaskereditProfileSettings.js` | `POST /tasker/profile` |
| Availability windows | Set weekly schedule | `AvailabilityPage.js` | `PUT /tasker/:tasker_id/availability` |
| Areas of expertise | Legal specialties | `TaskereditProfileSettings.js` | `POST /tasker/profile` (`areas_of_expertise`) |
| Change password | Update login password | `ChangePassword.js` (inside `TaskerSidebar.js`) | `POST /tasker/resetpassword` |
| Subscription plan | Choose trial / basic / pro | `AccountPlan.js` | `GET/POST /tasker/plan/:tasker_id` |
| Credential documents | Upload bar card etc. | `MyVerification.js` | `POST /tasker/uploaddocs` |
| Language | Switch UI language | `Footer.js` language picker | Client-side only |

**Gap:** No "deactivate account" link in the sidebar for taskers (the code exists at `POST /tasker/deactivateaccount` but is not wired to a UI button).

---

## 3. despacho — Law Office

| Setting | What it does | UI component | Backend endpoint |
|---------|-------------|--------------|-----------------|
| Firm name / contact name / address | Update office profile | `DespachoSettings.js` *(new — #14)* | `PUT /despacho/profile` *(new — #14)* |
| Change password | Update office login password | `DespachoSettings.js` *(new — #14)* | `PUT /despacho/profile` with `current_password` + `new_password` |
| Subscription | View / manage office subscription | `DespachoSubscription.js` | Subscription endpoints |
| Add lawyers | Add a lawyer to the office roster | `AssistantDashboard.js` | `POST /despacho/addlawyer` |
| Language | Switch UI language | `Footer.js` | Client-side only |

**Previously missing (now implemented in this issue):**
- No profile edit existed for the law office
- No password-change UI existed for the despacho role
- `DespachoSidebar.js` now has a "Settings" link pointing to `/despacho/settings`
- `DespachoSettings.js` page is the new settings screen

**Remaining gap:** No notification preferences for despacho (not critical — despacho role doesn't receive booking/chat notifications in the current flow).

---

## 4. admin — Platform Administrator

| Setting | What it does | UI component | Backend endpoint |
|---------|-------------|--------------|-----------------|
| Site name, contact email, copyright | App-wide brand settings | `AdminDashboard.js` pricing tab | `GET/POST /admin/pricing` |
| Stripe / PayPal keys | Payment provider config | `AdminDashboard.js` pricing tab | `GET/POST /admin/pricing` |
| Lawyer plan prices, storage limits, trial days | Subscription configuration | `AdminDashboard.js` pricing tab | `GET/POST /admin/pricing` |
| Banners | Add / toggle / remove homepage banners | `AdminDashboard.js` banners tab | `GET/POST/DELETE /admin/banners` |
| User management | Freeze, unfreeze, delete, set plan | `AdminDashboard.js` users tab | `GET/POST/DELETE /admin/users/*` |
| Subscription overrides | Override any subscriber's status/plan | `AdminDashboard.js` subscriptions tab | `POST /admin/subscriptions/:id/override` |

**Gap:** Admin has no password-change UI. Admin accounts are seeded once (`scripts/seedAdmin.js`); to change the password the admin must re-run the seed script or update the DB directly. Low priority — admin is a staff-only, single-account role.

---

## Summary of gaps

| Gap | Priority | Notes |
|-----|----------|-------|
| Language preference not persisted for any role | Low | i18next handles it client-side; cross-device sync not needed yet |
| Tasker "deactivate account" not wired to UI | Low | Backend exists (`POST /tasker/deactivateaccount`) |
| Despacho notification preferences | Low | Not relevant in current flow |
| Admin password change UI | Low | Staff-only; DB-level change is acceptable for now |
