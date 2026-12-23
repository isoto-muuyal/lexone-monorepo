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
4. **AI Search Realization:** The chat screen (`FindLawyerFragment`) must call `POST https://api.lex-one.online/web/api/v1/lawyers/agent`, not `GET lawyers/search`. The contract is in `LexOneWeb-API/Endpoints.md`, section "AI Lawyer Agent (chat)". iOS is done (`AgentChatPage.swift`); Android is pending.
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

---

## 17. Lawyer calendar parity with iOS (new)
**Status: ANDROID PENDING** (iOS done in `LexOne/ViewController/Tasker/Calendar/`)

Endpoint contracts: `LexOneWeb-API/Endpoints.md`, section **"Lawyer calendar (lawyer side)"**.
Android already has the agenda (section 9) and a Mon–Fri availability screen (section 10).
Remaining gaps:

1. **Entry point:** add a "Mi calendario" item to the lawyer profile menu, after "Mis asuntos".
   It opens the agenda (section 9). The agenda keeps its "Editar Disponibilidad" button.
2. **Availability screen:**
   - Show all 7 days, including Saturday and Sunday (`day_of_week` 0 = Sunday … 6 = Saturday).
   - On save, send all 7 days, with `enabled: false` for days off. An empty `weekly_windows`
     array makes the server fall back to the default Mon–Fri 9:00–17:00 schedule.
   - Add a slot length selector (30/45/60/90 min, `slot_duration_minutes`).
   - Show the time zone and offer "use this device's time zone".
   - Send back `buffer_minutes`, `min_notice_minutes` and `booking_window_days` as received.
   - When `is_default: true`, show "Aún no configuras tu horario. Por defecto apareces
     disponible de lunes a viernes, 9:00 a 17:00." and pre-fill the device time zone.
   - Validate that the end time is after the start time.
3. **Appointment actions:** tapping an appointment in the agenda offers:
   - "Marcar como realizada" (`PUT /tasker/appointments/:id` with `{tasker_id, status: "completed"}`).
   - "El cliente no asistió" (`status: "no_show"`).
   - "Cancelar cita" (`PUT /tasker/appointments/:id/cancel` with `{tasker_id}`), after a
     confirmation; the client gets a push notification.
   - "Llamar al cliente" when `client_phone` is present.
   - Hide `cancelled` appointments. Show a status label: Agendada, Realizada or No asistió.
4. **Client booking calendar:** the client side (lawyer profile, "Ver disponibilidad y agendar")
   must call `GET /lawyers/:tasker_id/available-slots?from&to&include_booked=1`. Show green for
   available, grey for booked (`status: "booked"`, not tappable) and blue for selected. Book with
   `POST /lawyers/:tasker_id/appointments`, where `type` is `"online"` or `"in-person"` (hyphen).
   A `409` response means the slot was taken; reload. See Endpoints.md, "Follow-up endpoints from
   a lawyer card".

---

## 18. Lawyer approval (admin) (new)
**Status: BACKEND + WEB DONE, no mobile change needed**

The lawyer dashboard shows "Esperando aprobación del administrador" while the profile has
`profile_verified: "false"`. Admins approve a lawyer in the web admin (Users tab, "Aprobar"),
which calls `POST /web/api/v1/admin/users/:user_id/verify`. Mobile only has to re-fetch the profile
on dashboard open, which it already does. "Freeze" and "Unfreeze" are a separate field (`status`).

---

## 19. Paid subscriptions (PayPal, web only)
**Status: BACKEND + WEB DONE. Mobile: show status only, never sell in-app.**

Lawyers (`basic`, `pro`) and law offices (`despacho`) pay monthly with PayPal on the web
(`/tasker/account-plan`, `/despacho/subscription`). Setup: `LexOneWeb-API/Subscriptions.md`.
Contracts: `LexOneWeb-API/Endpoints.md`, section **"Subscriptions (PayPal / Stripe)"**.

Mobile (iOS and Android):
- Do **not** add PayPal/Stripe buttons or links to an external checkout. App Store guideline 3.1.1
  and Google Play payments policy require store billing for digital subscriptions and reject apps
  that bypass it.
- Optional: on the plan screen show the current plan with `GET /web/api/v1/subscription/me`
  (`subscription.plan`, `status`, `current_period_end`, `cancel_at_period_end`). No buy button.
- The web calendar now matches iOS (lawyer agenda with Realizada / No asistió / Cancelar,
  7-day availability with slot length and time zone, client booking on the lawyer profile). No
  mobile change needed for that.

---

## 20. Client portal: "Mis citas" and "Mis casos" (new)
**Status: BACKEND + WEB + iOS DONE, ANDROID PENDING**

Flow: client books a lawyer → lawyer marks the visit and taps **"Crear caso"** on the appointment →
the client sees the case (status + progress, no documents) in **"Mis casos"**.
Contracts: `LexOneWeb-API/Endpoints.md`, section **"Client portal (Mis citas / Mis casos)"**.
iOS reference: `LexOne/ViewController/ClientPortal/` and the "Crear caso" action in
`LexOne/ViewController/Tasker/Calendar/LawyerCalendarPage.swift`.

1. Client profile menu: add "Mis citas" and "Mis casos". Rename the old marketplace "needs" item to
   "Mis solicitudes" (es) / "My requests" (en) so there are not two "Mis casos".
2. "Mis citas": `GET /user/appointments`. Sections Próximas (scheduled, not finished, soonest first)
   and Anteriores (latest first). Tap: join link (online, upcoming), "Ver caso" when `case_id`,
   "Cancelar cita" (only scheduled and not started) → `PUT /user/appointments/:id/cancel` after confirm.
3. "Mis casos": `GET /user/cases`, detail `GET /user/cases/:case_id` with activities. Read-only.
4. Lawyer agenda: "Crear caso" when the appointment has `client_id` and no `case_id` → prompt for
   reference + description → `POST /tasker/cases { tasker_id, appointment_id, reference_id, description }`.

---

## 21. Notifications feed + client home cleanup (new)
**Status: BACKEND + iOS DONE, ANDROID PENDING**

Contract: `LexOneWeb-API/Endpoints.md`, section **"Notifications feed"**. iOS reference:
`LexOne/ViewController/NotificationsFeed/NotificationsFeed.swift`, `TaskerDashboard.renderNotifications`.

1. Bell icon (client and lawyer) opens a list from `GET /notifications`: section "Requiere tu atención"
   (lawyers: `attention`, red = overdue, orange = due soon) and "Recientes" (`notifications`, unread
   marked). Opening the list calls `POST /notifications/read` (empty body).
   Tap: appointment types → lawyer agenda / client "Mis citas"; `message` → open that chat (`ref_id`).
2. Red dot on the bell when `unread_count > 0` or any attention item is overdue.
3. Lawyer dashboard: "Notificaciones" card on top with up to 3 rows (attention first, then unread),
   "Ver todas" opens the list. Hidden when empty.
4. Client home: remove the floating "+" (post a need) button.

---

## 22. Consultations ("Consultar") (new)
**Status: BACKEND + iOS DONE, ANDROID + WEB PENDING**

Contract: `LexOneWeb-API/Endpoints.md`, section **"Consultations"**. iOS reference:
`LexOne/ViewController/Consultations/Consultations.swift`.

1. Lawyer profile (client view): "Consultar" button above "Ver disponibilidad y agendar".
2. Opens the list of the client's consultations with that lawyer (`GET /consultations?tasker_id=`),
   unread count per row, and a "Nueva consulta" button.
3. Thread screen: message history (mine right, lawyer left), text box and send button.
   New consultation: first send = `POST /consultations { tasker_id, text }`; then
   `POST /consultations/:id/messages`. Refresh every 10 s while open.
4. Lawyer: profile menu "Consultas" → `GET /consultations` (all addressed to them) → same thread to reply.
5. Bell feed: `consultation_message` opens the thread (`ref_id` = consultation id).


---

## 23. Backlog P0 lexone-web #48–#52 (new)
**Status: BACKEND + WEB + iOS + ANDROID DONE**

- #48 "Solicitar certificación" button at the bottom of the login screens; link set in Admin →
  Configuración (`GET /app-config`).
- #49 Client home = AI lawyer chat (iOS `AgentChatPage` home mode, Android `FindLawyerFragment.newInstance(home = true)`).
- #50 Client 2nd tab = "Mis documentos" (own uploads + documents shared by lawyers).
- #51 Admin banners (`GET /banners`) at the top of the client home chat.
- #52 Android: available-slots now called with `from`/`to` = `yyyy-MM-dd` (ISO timestamps gave 400 → no slots).
Contracts: `LexOneWeb-API/Endpoints.md` sections "App config (certification link)" and "Client documents (Mis documentos)".

---

## 24. Backlog P0 lexone-web #53–#57 + lawyer document sharing on mobile (new)
**Status: DONE (backend, web, iOS, Android as applicable)**

- Lawyer "Cliente" share switch on case documents: Android `CaseDetailActivity` (download button now
  works too), iOS new `LawyerCaseDocumentsPage` (CRM → client → case: list, open, upload, share).
- #53 Android: categories section hidden on the booking screen.
- #54 duplicate of #49 (client home = chat), already done.
- #55 "Solicitar Constancia de Situación Profesional" login button on web/iOS/Android; own link in Admin → Configuración (`constancia_url`).
- #56 Android: law-office roster cards readable in dark mode (explicit light card).
- #57 Backend: law-office accounts and their members may be signed in on several devices.
