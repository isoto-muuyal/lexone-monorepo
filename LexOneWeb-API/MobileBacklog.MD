# Mobile Backlog — Replicate Web (Tasker/Lawyer) Features in LexOneAndroid / LexOneIOS

> **Historical reference:** This file is retained for context. The active cross-platform backlog is [GitHub Project #6](https://github.com/users/isoto-muuyal/projects/6); check it for current priorities and status.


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
- [x] "Próximas citas" preview section (Android implemented).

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
- Email + Password stage 1 signup/signin for office-wide access.
- PIN-based Stage 2 identity picker (assistant vs. one of the lawyers).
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

1. **Wiring Clients Module:** Connect the Client List/Detail screens to `/web/api/v1/tasker/clients/:tasker_id` (Android preview section added).
2. **Wiring Cases Module:** Connect Case List/Detail and document uploads to `/web/api/v1/tasker/cases/:tasker_id` (Android uploads and settlement implemented).
3. **Calendar Integration:** Implement the agenda view using `/web/api/v1/tasker/appointments/:tasker_id` (Android color-coded slots implemented).
4. **AI Search Realization:** Replace simulated matching in `FindLawyersActivity` with the `agent_api/` service once ready.
5. **Subscription Plan Screen:** Implement §8 above, wiring the Account Plan screen to the real endpoints (Implemented on Android).
6. **Despacho Settings:** Enable profile editing for legal offices (Implemented on Android).

---

## 9. Calendar redesign (new)
**Status: ANDROID COMPLETED**

Month-grid calendar for lawyer appointments:
- Navigate months with prev/next arrows.
- Green dot on days that have at least one appointment (Pending custom view implementation, functional list works).
- Tapping a day expands an appointment list below the grid.
- Tapping an appointment opens a detail sheet (title, date/time, type, link/location, notes).
- "Editar Disponibilidad" button navigates to the Availability screen.

---

## 10. Lawyer Availability screen (new)
**Status: ANDROID COMPLETED**

Weekly schedule screen (Mon–Fri only):
- Toggle switch per day (enabled/disabled).
- When enabled, show start time / end time pickers.
- Save button calls `PUT /web/api/v1/tasker/:tasker_id/availability`.

---

## 12. Case Activities (new)
**Status: ANDROID COMPLETED**

Each case can have a list of activities (tasks/TODOs):
- Description text, due date, status (`en_progreso`, `pausada`, `completada`, `cancelada`).
- Case detail screen shows activities list with status badges.
- Inline form to create a new activity (description, date, status selector).
- Status can be updated inline (tap badge → status picker).

---

## 13. Clickable case rows (new)
**Status: ANDROID COMPLETED**

Any tap on a case row (client name, description, status badge, anywhere) navigates to case detail.

---

## 14. Public lawyer profile page (new)
**Status: ANDROID COMPLETED**

- Shareable URL: `https://lex-one.online/lawyers/:tasker_id`
- "Compartir mi perfil" shortcut on the lawyer's own dashboard header.

---

## 16. Case activities access control (new — security)
**Status: ANDROID COMPLETED**

Mobile app passes `tasker_id` to all case activity endpoints.
