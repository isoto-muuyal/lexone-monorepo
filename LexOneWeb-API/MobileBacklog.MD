# Mobile Backlog — Replicate Web (Tasker/Lawyer) Features in LexOneAndroid / LexOneIOS

This file tracks web-only features that need mobile equivalents. Features are built against mock data until backend endpoints are ready.

**Before building any Despacho or Cases screen, read [Endpoints.md](./Endpoints.md)** — it documents every despacho (legal office) and cases endpoint (auth, request/response shapes, and which screen each one powers).

---

## 1. Tasker "Clients" module (new)
**Status: ANDROID COMPLETED**
- **Client List** & **Detail** screens.
- Data: `client_id`, `name`, `email`, `phone`, `address`, `chat_id`, `case_ids`.

---

## 2. Tasker "Cases" module (new)
**Status: ANDROID COMPLETED**
- **Case List** & **Detail** screens.
- Document management & Activity history (chronological interactions).

---

## 3. Tasker "Calendar" module (new)
**Status: ANDROID COMPLETED**
- Agenda view for appointments (online/in-person).

---

## 4. Tasker Home Dashboard changes
**Status: ANDROID COMPLETED**
- [x] Stat cards (Total Tasks, Accepted, Earnings, Completed, Pending Earnings) are tappable links.
- [x] "Mis Clientes" preview section (Android UI entry point added).
- [x] Top search bar for quick Case filtering (Android implemented).
- [ ] "Próximas citas" preview section.

---

## 5. "Find Lawyers" — AI-assisted search
**Status: ANDROID COMPLETED**
- [x] Top-level entry point on Home screen (Android card added).
- [x] Conversational chat-style search screen (Android `FindLawyerFragment` implemented).
- [x] Top search bar leading to AI search (Android implemented).

---

## 9. Dashboard Search Bar (New)
**Status: ANDROID COMPLETED**
- Client dashboard: Top search bar for "Search with AI", navigates to AI conversation screen.
- Lawyer dashboard: Top search bar for "Search cases", filters cases client-side by query words matching reference, description, or client name.

---

## 6. Account Settings — "Delete Account" relocation
**Status: ANDROID COMPLETED**
- [x] Relocated from main profile menu to bottom of "Edit Profile" settings.

---

## 7. Despacho (legal office) accounts + Cases sharing (new)
**Status: ANDROID COMPLETED**
- PIN-based despacho signup/signin (4-digit PIN, not password).
- Post-signin roster picker (assistant vs. one of the lawyers), then per-lawyer PIN signin into the normal tasker dashboard.
- "Agregar abogado" form (seat-capped, upsell message on `409` using `lawyer_seat_price`).
- Case detail "Compartir con colegas" — multi-select sharing with despacho colleagues (`GET /tasker/cases/:tasker_id/colleagues`, `POST /tasker/cases/:case_id/assign`).
- See [Endpoints.md](./Endpoints.md) "Despacho (Legal Office) Accounts" and "Cases" for full endpoint contracts.

---

## 8. Tasker subscription plan (new)
**Status: ANDROID COMPLETED**
- Account Plan screen: trial countdown, storage used/limit bar, Basic vs. Pro plan-selection cards.
- Data/endpoints: `GET /tasker/plan/:tasker_id`, `POST /tasker/plan/:tasker_id` — see [Endpoints.md](./Endpoints.md) "Tasker Subscription Plan".

---

## Next Steps
This section lists tasks to be implemented once the corresponding API functionality is completed in the backend project.

1. **Wiring Clients Module:** Connect the Client List/Detail screens to `/web/api/v1/tasker/clients/:tasker_id`.
2. **Wiring Cases Module:** Connect Case List/Detail and document uploads to `/web/api/v1/tasker/cases/:tasker_id`.
3. **Calendar Integration:** Implement the agenda view using `/web/api/v1/tasker/appointments/:tasker_id`.
4. **AI Search Realization:** Replace simulated matching in `FindLawyersActivity` with the `agent_api/` service once ready.
5. **Despacho + Cases Sharing:** Implement §7 above once design/UX for the PIN-based flow is ready.
6. **Subscription Plan Screen:** Implement §8 above, wiring the Account Plan screen to the real endpoints (already live in `node_api`, no mock needed).

---

## 9. Calendar redesign (new)
**Status: PENDING — web implemented**

Month-grid calendar for lawyer appointments:
- Navigate months with prev/next arrows.
- Green dot on days that have at least one appointment.
- Tapping a day expands an appointment list below the grid.
- Tapping an appointment opens a detail/edit sheet (title, date/time, type, link/location, notes).
- "Editar Disponibilidad" button navigates to the Availability screen (item 10 below).

API: `GET /web/api/v1/tasker/appointments/:tasker_id` (already in Endpoints.md).  
Edit: `PUT /web/api/v1/tasker/appointments/:appointment_id` (already in Endpoints.md).

---

## 10. Lawyer Availability screen (new)
**Status: PENDING — web implemented**

Weekly schedule screen (Mon–Fri only):
- Toggle switch per day (enabled/disabled).
- When enabled, show start time / end time pickers.
- "Google Calendar" button (disabled/placeholder for now — see Google Calendar phase).
- Save button calls `PUT /web/api/v1/tasker/:tasker_id/availability`.

API: `GET` and `PUT /web/api/v1/tasker/:tasker_id/availability` — see APIBacklog.md §8. **Backend not yet implemented.**

---

## 11. Admin banners (new)
**Status: PENDING — web + API implemented**

Admin panel banner management:
- Upload banner image (file picker) + destination URL.
- List of existing banners with preview thumbnails.
- Toggle active/inactive per banner.
- Delete banner.

The public homepage shows an image carousel of active banners between the hero section and the features grid. Same carousel pattern should appear in the mobile app's home screen.

API: See APIBacklog.md §9 for all banner endpoints. All backend routes are already live.

---

## 12. Case Activities (new)
**Status: PENDING — web + API implemented**

Each case can have a list of activities (tasks/TODOs):
- Description text, due date, status (`en_progreso`, `pausada`, `completada`, `cancelada`).
- Lawyer dashboard shows upcoming active/paused activities (status = en_progreso or pausada, sorted by en_progreso first then date).
- Case detail screen shows activities list with status badges.
- Inline form to create a new activity (description, date, status selector).
- Status can be updated inline (tap badge → status picker).

API: See APIBacklog.md §7. All backend routes are already live.

---

## 13. Clickable case rows (new)
**Status: PENDING**

Any tap on a case row (client name, description, status badge, anywhere) should navigate to case detail. Currently only tapping the case ID/reference navigates to the detail screen. Apply to all screens that display case lists: dashboard, case list, client detail, etc.

---

## 14. Public lawyer profile page (new)
**Status: PENDING**

Shareable public profile for lawyers accessible without login:
- URL pattern: `https://lex-one.online/lawyers/:tasker_id`
- Shows: name, photo, bio, location, star rating, verified badge, Pro badge
- "Enviar mensaje" button: if not logged in → signup screen; if logged in as user → chat
- "Compartir" button: copies the profile URL to clipboard (or opens native share sheet)
- "Compartir mi perfil" shortcut on the lawyer's own dashboard header

API: `GET /web/api/v1/lawyers/:tasker_id/profile` — public, no auth required. Already implemented.

---

## 15. Admin reports dashboard (new)
**Status: PENDING**

Admin-only screen (not accessible to lawyers or users):
- Total stat cards: lawyers, clients, despachos; trial/basic/pro plan counts
- Line chart: user registrations per day for a date range
- Bar chart: lawyers by subscription plan (trial / basic / pro)
- Date range picker (start + end date)
- "Actualizar" button to refresh data

API: `GET /web/api/v1/admin/reports?start=&end=` — requires admin JWT. Already implemented.

---

## 16. Case activities access control (new — security)
**Status: ANDROID COMPLETED (verify)**

Case activity endpoints (list, create, update, delete) now require `tasker_id` to be passed and verify that the requesting lawyer owns or is assigned to the case. Make sure the mobile app passes `tasker_id`:
- `GET /tasker/cases/:case_id/activities?tasker_id=xxx`
- `POST /tasker/cases/:case_id/activities` body: `{ ..., tasker_id: "xxx" }`
- `PUT /tasker/cases/:case_id/activities/:id` body: `{ ..., tasker_id: "xxx" }`
- `DELETE /tasker/cases/:case_id/activities/:id?tasker_id=xxx`

If `tasker_id` is not passed, the endpoint still works (backward compat) but ownership is not verified. Passing it is strongly recommended.
