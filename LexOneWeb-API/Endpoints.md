# LexOne New Endpoints Reference

Documents the endpoints added for the **Despacho (legal office) accounts** and
**Cases sharing/creation** work. All routes are prefixed with
`/web/api/v1` (i.e. `${REACT_APP_BASE_URL}/web/api/v1/...`).

**Auth header convention:** every protected route reads the JWT from the raw
`Authorization` header — **no `Bearer ` prefix** (e.g.
`Authorization: <access_token>`), matching the rest of this API.

---

## Base URLs (production)

| API | Base URL | Used for |
|---|---|---|
| Web API (`/web/api/v1`) | `https://api.lex-one.online/web/api/v1/` | AI agent chat, lawyer search, calendar, cases, clients, despacho, admin. Everything in this file. |
| Mobile API (`/api/v1`) | `https://api.lex-one.online/api/v1/` | Legacy mobile endpoints (signin, socialsignin, profile, bookings). |

The host is **`api.lex-one.online`**. `https://lex-one.online` (no `api.`) is the web frontend
(nginx serving the React build), not the API. Requests to `https://lex-one.online/web/api/v1/...`
do not reach the API.

Both APIs accept the same JWT from mobile login (`commonJwt`).

---

## AI Lawyer Agent (chat)

### `POST /lawyers/agent`
Conversational "Find Lawyers" assistant. It is backed by an LLM (OpenAI-compatible client in
`node_api/src/controllers/web/agentController.js`; env `OPENAI_API_BASE`, `OPENAI_API_KEY`,
`OPENAI_MODEL`). This is the endpoint behind the chat screen on **all platforms**:

| Platform | Caller |
|---|---|
| Web | `web_src/src/Pages/User/FindLawyers.js` |
| iOS | `LexOne/ViewController/HomePage/AgentChatPage.swift` (`LAWYERS_AGENT_API = "lawyers/agent"`) |
| Android | Must call this endpoint from `FindLawyerFragment`. Do **not** use `GET /lawyers/search` for the chat. |

- **Full URL:** `POST https://api.lex-one.online/web/api/v1/lawyers/agent`
- **Auth:** none required (public). Sending the `Authorization` header is harmless.
- **Headers:** `Content-Type: application/json`, optional `Accept-Language: es|en|fr|ar`.
- **Timeout:** use at least 60 s. The request makes up to two LLM calls.
- **Request body (JSON):**
  ```json
  {
    "message": "Me quiero divorciar y tenemos dos hijos",
    "history": [
      { "role": "user",  "text": "Necesito un abogado" },
      { "role": "model", "text": "¿Podrías contarme más sobre tu situación?" }
    ],
    "location": "Ciudad de México"
  }
  ```
  - `message` (required): the new user message. Empty gives `status_code: 400`.
  - `history` (optional): previous turns in order, **excluding** the current `message`.
    `role` is `"user"` or `"model"` (not `"assistant"`). Send it on every request: the server is
    stateless and uses it to keep context.
  - `location` (optional): the client's city or profile location. It boosts lawyers in the same
    city in the ranking; it does not filter.
- **Response, clarifying question** (the need is too vague):
  ```json
  { "status_code": 200, "type": "question", "reply": "¿Se trata de un divorcio de mutuo acuerdo?", "authorized": true }
  ```
- **Response, results:**
  ```json
  {
    "status_code": 200,
    "type": "results",
    "reply": "Encontré 3 abogados especializados en derecho familiar...",
    "lawyers": [
      {
        "user_id": "string",
        "name": "string",
        "about": "string",
        "rating": "string",
        "location": "string",
        "user_image": "string",
        "plan": "trial | basic | pro"
      }
    ],
    "authorized": true
  }
  ```
  `lawyers` can be empty, in which case `reply` says so. `rating` is a string. Treat every field
  as optional when decoding.
- **Errors:** HTTP is always 200. Check `status_code`:
  - `400`: missing `message`.
  - `500`: server error, with `message`. Show a generic "try again" bubble.
  - When the LLM fails, the server still returns `status_code: 200, type: "question"` with an
    apology in `reply`.
- **Client rendering:**
  1. Show `reply` as an assistant bubble.
  2. If `type == "results"`, render one lawyer card per item in `lawyers`.
  3. Append the user message and `reply` to the local `history` for the next call.

### Follow-up endpoints from a lawyer card

| Step | Method and path (prefix `/web/api/v1` unless noted) | Auth |
|---|---|---|
| Lawyer profile | `GET /user/taskerprofile/:taskerId` | JWT |
| Availability calendar | `GET /lawyers/:tasker_id/available-slots?from=YYYY-MM-DD&to=YYYY-MM-DD&include_booked=1` | JWT |
| Book an appointment | `POST /lawyers/:tasker_id/appointments` with JSON `{start_at, end_at, type: "online"\|"in-person", title, client_id, client_name, client_email, client_phone}`; `409` means the slot was taken | JWT |

`available-slots` falls back to a default Monday to Friday, 09:00 to 17:00 schedule
(`America/Mexico_City`) when the lawyer has not configured availability. With `include_booked=1`
it also returns taken slots with `status: "booked"`; free slots have `status: "available"`.

---

## Lawyer calendar (lawyer side)

Screens for the logged-in lawyer: their agenda per day and their weekly hours. iOS reference:
`LexOne/ViewController/Tasker/Calendar/` (`LawyerCalendarPage.swift`, `LawyerScheduleSettingsPage.swift`),
opened from the profile menu item **"Mi calendario"**. Web reference: `web_src/src/Pages/Tasker/Calendar/`
(`CalendarPage.js`, `AvailabilityPage.js`) and client booking `web_src/src/components/Calendar/BookingCalendar.js`
on `/lawyers/:tasker_id`; shared helpers in `web_src/src/utils/calendar.js`. All routes need the JWT (`commonJwt`).
`tasker_id` is the lawyer's `user_id` from the login response.

### `GET /tasker/:tasker_id/availability`
Returns the lawyer's weekly hours.

```json
{
  "status_code": 200,
  "availability": {
    "tasker_id": "string",
    "timezone": "America/Mexico_City",
    "slot_duration_minutes": 60,
    "buffer_minutes": 0,
    "min_notice_minutes": 120,
    "booking_window_days": 60,
    "weekly_windows": [
      { "day_of_week": 1, "start_time": "09:00", "end_time": "17:00", "enabled": true }
    ],
    "is_default": true
  }
}
```

- `day_of_week`: `0` is Sunday through `6` Saturday (JavaScript `getDay()`).
- `start_time` and `end_time` are `"HH:mm"`, 24-hour, in `timezone`.
- `is_default: true` means the lawyer never saved hours. The response is then the default
  Monday to Friday, 09:00 to 17:00, `America/Mexico_City`, and clients see those hours. Show a
  notice such as "Por defecto apareces disponible de lunes a viernes, 9:00 a 17:00". When
  `is_default` is true, propose the device time zone in the editor.
- Several windows per day are allowed (for example a lunch break). The iOS editor shows one
  window per day.

### `PUT /tasker/:tasker_id/availability`
Saves the weekly hours. JSON body:

```json
{
  "timezone": "America/Mexico_City",
  "slot_duration_minutes": 60,
  "buffer_minutes": 0,
  "min_notice_minutes": 120,
  "booking_window_days": 60,
  "weekly_windows": [
    { "day_of_week": 1, "start_time": "09:00", "end_time": "17:00", "enabled": true },
    { "day_of_week": 6, "start_time": "09:00", "end_time": "13:00", "enabled": false },
    { "day_of_week": 0, "start_time": "09:00", "end_time": "17:00", "enabled": false }
  ]
}
```

- Send all 7 days, with `enabled: false` for days off. An **empty** `weekly_windows` array makes
  the server fall back to the default 9 to 5 schedule. All 7 days disabled means "no
  availability".
- Send back `buffer_minutes`, `min_notice_minutes` and `booking_window_days` exactly as received.
  The server resets omitted fields to their defaults.
- A time that is not `HH:mm` returns `status_code: 400`. Validate `end_time > start_time` on the
  client.
- Response: `{ "status_code": 200, "availability": { ... } }`.

### `GET /tasker/appointments/:tasker_id?from=<ISO>&to=<ISO>[&status=scheduled]`
Lists the lawyer's appointments whose `start_at` falls in `[from, to]`. The list is sorted by
`start_at`.

```json
{
  "status_code": 200,
  "appointments": [
    {
      "appointment_id": "string",
      "title": "Consulta",
      "client_id": "string",
      "client_name": "string",
      "client_email": "string",
      "client_phone": "string",
      "start_at": "2026-12-01T15:00:00.000Z",
      "end_at": "2026-12-01T16:00:00.000Z",
      "timezone": "America/Mexico_City",
      "type": "online | in-person",
      "link": "string | null",
      "location": "string | null",
      "notes": "string",
      "status": "scheduled | completed | cancelled | no_show",
      "payment_status": "not_required | unpaid | pending | paid | failed | refunded"
    }
  ]
}
```

- Dates are ISO 8601 UTC. Convert to the device time zone to group by day.
- iOS loads 7 days back and 28 days ahead in one call, groups by local day, hides `cancelled`,
  and marks days that have appointments with a dot in the day strip.

### `PUT /tasker/appointments/:appointment_id`
Updates an appointment. Body: `{ "tasker_id": "<lawyer id>", "status": "completed" | "no_show" }`.
It can also change `title`, `notes`, `link`, `location`, `start_at` and `end_at`; a moved time
that overlaps another booking returns `409`. `tasker_id` is required: the server only updates
appointments that belong to that lawyer, and returns `404` otherwise.

### `PUT /tasker/appointments/:appointment_id/cancel`
Body: `{ "tasker_id": "<lawyer id>" }`. Sets `status: "cancelled"`, frees the slot (clients see it
green again) and sends a push notification to the client.

### Related
- Client booking side (a client books a lawyer): see "Follow-up endpoints from a lawyer card"
  above.
- Approval gate: the lawyer dashboard shows "Esperando aprobación del administrador" while the
  profile has `profile_verified: "false"`. An admin approves the lawyer with
  `POST /admin/users/:user_id/verify` (see Admin Panel).

---

## Lawyer Search

### `GET /lawyers/search`
Full-text search across active lawyers. Returns results in alphabetical order. No auth required — this is a public discovery endpoint.

- **Auth:** none
- **Query params:**
  - `q` (optional) — search string matched case-insensitively against lawyer `name`, `about`, and `location` using a MongoDB `$or` regex. Omitting `q` returns all active lawyers.
- **Response:**
  ```json
  {
    "status_code": 200,
    "lawyers": [
      {
        "user_id": "string",
        "name": "string",
        "about": "string",
        "rating": "number | null",
        "location": "string",
        "user_image": "string | null",
        "plan": "trial | basic | pro"
      }
    ]
  }
  ```
- **Example:** `GET /web/api/v1/lawyers/search?q=familia+Mexico`
- **Use for:** plain keyword lookups, such as a search box or directory listing. This is a
  regex database search with no AI. **Do not use it for the "Find Lawyers" chat screen.** The
  chat uses `POST /lawyers/agent` (see above) on web, iOS and Android.

> **Case search on the lawyer dashboard** is client-side only — the mobile app should load `GET /tasker/cases/:tasker_id`, hold the list in memory, and score/filter locally by splitting the query into words and counting matches across `reference_id`, `description`, and `client_name`. No separate search endpoint exists.

---

## Cédula profesional verification

Required before creating any lawyer account (lawyer sign-up, Google sign-up of a new lawyer,
law office sign-up, adding a lawyer to an office). Full flow, error codes, data and rollout:
[CedulaVerification.md](./CedulaVerification.md).

### `POST /cedula/verify` (mobile `/api/v1` and web `/web/api/v1`)
- **Auth:** none
- **Body** (`multipart/form-data`): `file` (PDF, max 5 MB), `name` (as typed in the form), optional `cedula_number` (only after `CEDULA_NUMBER_NOT_FOUND`)
- **Response:**
  ```json
  { "status_code": 200, "verification_token": "...", "expires_in": 3600,
    "cedula": { "numero": "12345678", "nombre_completo": "JESICA JEANETTE MENEZ MATIAS", "profesion": "LICENCIATURA EN DERECHO", "institucion": "...", "anio_registro": 2021 } }
  ```
- **Errors:** `{ status_code, error_code, message }`, see [CedulaVerification.md](./CedulaVerification.md#api-contract).
- **Use for:** send `verification_token` as `cedula_token` in `tasker/signup`, `tasker/socialsignin` (new lawyer), `despacho/signup` and `despacho/addlawyer` (member type lawyer). Valid 1 hour.

---

## Despacho (Legal Office) Accounts

A despacho is a group account managed by an "asistente" that can onboard up
to `maxSeats` (default 10) lawyers who share clients/cases. Sign-in is
two-stage: **(1)** the despacho's generic office email + password (shared by
everyone in the office) gets you a despacho-role token, then **(2)** the
person picks who they are from the roster and confirms their own 4-digit PIN
(unique per assistant/lawyer) to actually reach a dashboard. The password is
never shared between people — only the PIN distinguishes identities.

### `POST /despacho/signup`
Creates a new despacho (asistente) account **and its first lawyer**. Every office starts with at least one lawyer with a verified cédula. No phone/OTP collected.

- **Auth:** none
- **Body** (urlencoded): `contact_name`, `contact_email`, `password` (min 6 chars, shared office login), `pin` (4 digits, the assistant's own identity PIN), `address`, `office_address`, and the first lawyer: `lawyer_name` (as on the cédula), `lawyer_email` (different from `contact_email`), `lawyer_pin` (4 digits), `cedula_token` (from `POST /cedula/verify` with `name = lawyer_name`)
- **Response:**
  ```json
  { "status_code": 200, "user_id": "...", "access_token": "...", "name": "...", "email": "...", "type": "despacho",
    "lawyer": { "user_id": "...", "name": "...", "email": "...", "member_type": "lawyer", "cedula_verified": true, "cedula_number": "12345678" } }
  ```
- **Errors:** `CEDULA_REQUIRED`, `CEDULA_TOKEN_INVALID`, `CEDULA_NAME_MISMATCH`, `CEDULA_ALREADY_REGISTERED`, `LAWYER_REQUIRED`, `LAWYER_EMAIL_EXISTS`.
- **Use for:** the "Soy Despacho" signup screen. Store `access_token`/`user_id` and treat this session like any other login — `type: "despacho"` is the role to branch UI on.

### `POST /despacho/signin`
**Stage 1.** Signs in with the despacho's office email + password (not PIN — every person in the office shares this login).

- **Auth:** none
- **Body** (urlencoded): `email`, `password`
- **Response:** same shape as signup.
- **Use for:** despacho login screen. After this call, fetch `/despacho/roster` to show the "choose who you are" picker (assistant vs. one of the lawyers) — this token alone only grants despacho-role endpoints (`roster`, `assistantsignin`, `lawyersignin`, `addlawyer`), not a dashboard.

### `GET /despacho/roster`
Lists the despacho's own identity plus every member added under it: lawyers and staff.

- **Auth:** despacho JWT (`Authorization: <despacho access_token>`)
- **Response:**
  ```json
  {
    "status_code": 200,
    "assistant": { "user_id": "...", "name": "..." },
    "lawyers": [
      { "user_id": "...", "name": "...", "email": "...", "member_type": "lawyer", "areas_of_expertise": ["..."], "status": 1,
        "cedula_verified": true, "cedula_number": "12345678", "cedula_profession": "LICENCIATURA EN DERECHO", "cedula_verified_at": "..." }
    ],
    "staff": [
      { "user_id": "...", "name": "...", "email": "...", "member_type": "staff", "areas_of_expertise": [], "status": 1, "cedula_verified": false }
    ]
  }
  ```
- **Use for:** the post-signin picker screen — render the assistant row, one row per lawyer and one per staff member; clicking any reveals that identity's PIN input (stage 2, `lawyersignin` works for staff too). Members created before staff support have no `memberType` and are listed as lawyers.

### `POST /despacho/assistantsignin`
**Stage 2 (assistant identity).** Confirms the assistant's own PIN after the password sign-in above.

- **Auth:** despacho JWT
- **Body** (urlencoded): `pin`
- **Response:** same shape as `/despacho/signin` (a fresh despacho-role token).
- **Use for:** clicking the assistant row in the roster picker → enter PIN → `Enter` key or button submits → on success, navigate to the despacho/assistant dashboard.

### `POST /despacho/lawyersignin`
**Stage 2 (lawyer identity).** Signs a specific lawyer (under this despacho) into a normal **tasker**-role session, using their own PIN. This is how a lawyer "becomes themselves" after the office password sign-in.

- **Auth:** despacho JWT
- **Body** (urlencoded): `tasker_id` (the lawyer's `user_id` from the roster), `pin`
- **Response:**
  ```json
  {
    "status_code": 200,
    "user_id": "...",
    "access_token": "...",
    "name": "...",
    "email": "...",
    "user_image": "...",
    "location": "...",
    "type": "tasker",
    "despacho_id": "..."
  }
  ```
- **Use for:** after this call, store the session exactly like a normal lawyer login and navigate into the **same tasker dashboard/Cases/Clients screens used by independent lawyers** — no separate UI needed. `despacho_id` on the session is the signal that this tasker belongs to a despacho (used to show the "share with colleagues" UI in Cases — see below).

### `POST /despacho/addlawyer`
Adds a member under the despacho (the "Agregar integrante" flow). The form asks whether the member is a **lawyer** or **staff**.

- **Auth:** despacho JWT
- **Body** (`multipart/form-data`): `name`, `email`, `pin` (4 digits), `member_type` (`lawyer` default, or `staff`), `cedula_token` (required for `lawyer`, from `POST /cedula/verify` with the same `name`), repeated `areas_of_expertise` fields (lawyers only), up to 5 `files` (credential documents)
- Lawyers use a seat (cap below); staff do not, have no cédula and never appear in public lawyer search or the AI agent.
- **Response (success):**
  ```json
  { "status_code": 200, "user_id": "...", "name": "...", "email": "...", "member_type": "lawyer", "areas_of_expertise": ["..."], "status": 1, "cedula_verified": true, "cedula_number": "12345678" }
  ```
- **Errors:** cédula errors as in [CedulaVerification.md](./CedulaVerification.md#api-contract).
- **Response (seat cap reached, `status_code": 409`):**
  ```json
  { "status_code": 409, "message": "Seat limit reached", "lawyer_seat_price": "..." }
  ```
- **Use for:** the assistant-dashboard "add lawyer" form. On `409`, show an upsell message using `lawyer_seat_price` (read from `Setting`/`/appdefaults`) instead of a hard error — there is no payment/checkout flow yet, this is just the price signal.

---

## Cases

Cases belong to a `tasker_id` (the creating lawyer) and can additionally be
shared with despacho colleagues via `assigned_tasker_ids`. A tasker without a
despacho only ever sees/owns their own cases.

### `POST /tasker/cases`
Creates a new case. *(New this session — previously there was no case-creation endpoint.)*

- **Auth:** tasker/despacho JWT (`commonJwt`)
- **Body** (urlencoded): `tasker_id`, `reference_id` (required), `client_id` (optional), `client_name` (optional), `description` (optional), `status` (optional, defaults to `"started"`)
- **Response:**
  ```json
  { "status_code": 200, "case": { "case_id": "...", "tasker_id": "...", "assigned_tasker_ids": ["..."], "reference_id": "...", "client_id": null, "client_name": "...", "description": "...", "status": "started", "created_date": "YYYY-MM-DD", "documents": [] } }
  ```
- **Use for:** the "new case" form. The creating `tasker_id` is automatically added to `assigned_tasker_ids`, so the creator always sees their own case in `listCases`.

### `GET /tasker/cases/:tasker_id`
Lists every case visible to this tasker: their own cases, plus any despacho colleagues' cases they were assigned to.

- **Auth:** `commonJwt`
- **Use for:** the Cases list screen.

### `GET /tasker/cases/:tasker_id/:case_id`
Fetches one case's full detail (including embedded `documents`).

- **Auth:** `commonJwt`
- **Use for:** the Case detail screen.

### `GET /tasker/cases/:tasker_id/colleagues`
Returns the requesting tasker's despacho colleagues (empty array if they're not part of a despacho). *(New this session.)*

- **Auth:** `commonJwt`
- **Response:**
  ```json
  { "status_code": 200, "colleagues": [ { "user_id": "...", "name": "...", "email": "..." } ] }
  ```
- **Use for:** populating the "share with colleagues" multi-select on the Case detail screen. If `colleagues` is empty, hide that UI entirely — the tasker has no despacho.

### `POST /tasker/cases/:case_id/assign`
Sets which despacho colleagues (in addition to the owner) a case is shared with.

- **Auth:** `commonJwt`
- **Body** (urlencoded): `tasker_id` (must be the case's owner), `assigned_tasker_ids` (array — send as repeated `assigned_tasker_ids` fields)
- **Validation:** every id in `assigned_tasker_ids` must belong to the same despacho as `tasker_id`, or the call fails with `400`.
- **Response:** `{ "status_code": 200, "case": { ...same shape as createCase... } }`
- **Use for:** the "Compartir con colegas" save action on the Case detail screen.

### `GET /tasker/cases/:case_id/documents`
Lists a case's documents. (Documents are also already embedded in the `getCase`/`listCases` response — this is a standalone fetch if needed.)

- **Auth:** `commonJwt`
- **Query:** `tasker_id`

### `POST /tasker/cases/:case_id/documents`
Uploads a new document version to a case.

- **Auth:** `commonJwt`
- **Body** (`multipart/form-data`): `tasker_id`, `doc_type` (one of the document type labels, e.g. `"Contrato de Compraventa"`), `file`
- **Versioning:** the version number auto-increments per `doc_type` within the case (first upload of a type = v1, next = v2, etc).
- **Response:** `{ "status_code": 200, "document": { "doc_id": "...", "type": "...", "version": 1, "file_name": "...", "file_url": "...", "date": "YYYY-MM-DD" } }`
- **Use for:** the document upload UI on the Case detail screen. Stores `file_size_bytes` (from multer) on the document, which feeds the tasker storage-usage calculation used by `GET /tasker/plan/:tasker_id` below.

---

## Admin Panel

Admin accounts have no public signup — they're seeded directly
(`node_api/scripts/seedAdmin.js`) since this is an internal/staff role, not
self-serve. Web UI lives at `/admin/admin-login` → `/admin/dashboard`.

### `POST /admin/signin`
Signs in an admin with email + password.

- **Auth:** none
- **Body** (urlencoded): `email`, `password`
- **Response:** `{ "status_code": 200, "user_id": "...", "access_token": "...", "name": "...", "email": "...", "type": "admin" }`
- **Use for:** the Admin Login screen.

### `GET /admin/users`
Lists users for the admin user table.

- **Auth:** admin JWT (`Authorization: <admin access_token>`)
- **Query (optional filters):** `role` (`user`/`tasker`/`despacho`/`admin`), `plan` (`trial`/`basic`/`pro`)
- **Response:** `{ "status_code": 200, "users": [ { "user_id": "...", "name": "...", "email": "...", "role": "...", "plan": "...", "status": 1 } ] }`
- **Use for:** the Users tab table + filter dropdowns.

### `GET /admin/users/export`
Downloads the same user set as a CSV file.

- **Auth:** admin JWT
- **Response:** `Content-Type: text/csv`, `Content-Disposition: attachment` — columns `id,name,email,role,plan,status,created`.
- **Use for:** the "Export CSV" button (frontend downloads via `axios` `responseType: 'blob'` + a temporary `<a download>`).

### `POST /admin/users/:user_id/freeze`
Freezes a user account (`status: 0`) — blocks sign-in without deleting data.

- **Auth:** admin JWT
- **Response:** `{ "status_code": 200 }`

### `POST /admin/users/:user_id/unfreeze`
Reactivates a frozen account (`status: 1`).

- **Auth:** admin JWT
- **Response:** `{ "status_code": 200 }`

### `POST /admin/users/:user_id/verify`
Approves a lawyer or despacho, or revokes the approval. This sets the user's `verified` field,
which the apps receive as `profile_verified: "true" | "false"`. While it is `"false"`, the lawyer
dashboard shows "Esperando aprobación del administrador".

- **Auth:** admin JWT
- **Body (JSON or form):** `{ "verified": 1 }` approves (the default when omitted); `{ "verified": 0 }` revokes.
- **Response:** `{ "status_code": 200, "user_id": "...", "verified": 1 }`. `404` if the user is not a
  `tasker` or `despacho`; `400` for any other value.
- **Web UI:** Admin, Users tab, column "Aprobación", with **Aprobar** and **Revocar aprobación**
  buttons. `GET /admin/users` now includes `verified` (0 or 1) on each user and accepts `?verified=0` for lawyers pending approval or `?verified=1` for approved ones. The admin page has a matching "Aprobación" filter.
- "Freeze" and "Unfreeze" change `status` (account enabled or disabled). That is a separate field
  from approval.

### `POST /admin/users/:user_id/reset-password`
Generates a cryptographically random, one-time temporary password for a client (`user`) or lawyer
(`tasker`) account. The account's active sessions are restricted to password change, and the
temporary password can be used for one successful email/password login on web, iOS, or Android.

- **Auth:** admin JWT
- **Body:** none
- **Response:** `{ "status_code": 200, "user_id": "...", "temporary_password": "..." }`
- The password is returned only in this response; the admin portal displays it once. Share it
  securely with the account owner. If it is lost or already used, an admin must issue another one.
- On successful email/password login from web, iOS, or Android, the response includes `must_change_password: true`.
  Each app blocks normal navigation and presents a mandatory password-change form. The API rejects authenticated
  operations with `403` / `PASSWORD_CHANGE_REQUIRED`, except the role's existing
  `POST /user/resetpassword` or `POST /tasker/resetpassword` route. Phone and social sign-in cannot consume a temporary password; use email/password.
- Phone and social sign-in cannot consume this temporary password. The account owner must use
  email/password sign-in to replace it.

### `DELETE /admin/users/:user_id`
Soft-deletes a user account (`status: 2`).

- **Auth:** admin JWT
- **Response:** `{ "status_code": 200 }`

### `POST /admin/users/:user_id/plan`
Admin manually overrides a tasker's subscription plan — stands in for real billing since there's no payment processor yet.

- **Auth:** admin JWT
- **Body** (urlencoded): `plan` (`trial`/`basic`/`pro`)
- **Response:** `{ "status_code": 200, "plan": "..." }`
- **Use for:** the per-row plan `Select` in the Users tab.

### `GET /admin/pricing`
Reads the pricing/limits fields from the `Setting` document.

- **Auth:** admin JWT
- **Response:** `{ "status_code": 200, "basic_plan_price": "...", "pro_plan_price": "...", "lawyer_seat_price": "...", "trial_days": 30, "basic_storage_limit_mb": 500, "pro_storage_limit_mb": 5120 }`

### `POST /admin/pricing`
Updates the pricing/limits fields.

- **Auth:** admin JWT
- **Body** (urlencoded): same fields as the `GET` response (minus `status_code`)
- **Response:** same shape as `GET /admin/pricing`
- **Use for:** the Pricing tab save action.

---

## Tasker Subscription Plan

Every tasker (lawyer) gets a 1-month trial on signup (`status: 'trial'`,
`trialEndsAt` set from `Setting.trialDays`), then must pick **Basic** (free
profile, chat, 500MB storage, appears in search, can take clients) or
**Pro** (top-of-search placement, 5GB storage, required for despacho/legal-office
membership). Lawyers added via despacho `addlawyer` get `plan: "pro"`
directly, skipping the trial. Paid plans are bought with PayPal on the web — see
"Subscriptions (PayPal / Stripe)" below and [Subscriptions.md](./Subscriptions.md). Admin can
override via `/admin/users/:user_id/plan` above.

### `GET /tasker/plan/:tasker_id`
Returns the tasker's current plan, trial countdown, and storage usage.

- **Auth:** `commonJwt`
- **Response:**
  ```json
  {
    "status_code": 200,
    "plan": "trial",
    "trial_ends_at": "2026-07-20T00:00:00.000Z",
    "trial_days_remaining": 12,
    "storage_used_mb": 38,
    "storage_limit_mb": 500
  }
  ```
- **Use for:** the Account Plan screen (trial countdown, storage bar, plan cards). `storage_used_mb` is computed on-demand by summing `file_size_bytes` across the tasker's own case documents.

### `POST /tasker/plan/:tasker_id`
Tasker picks `basic` or `pro` directly — no payment step.

- **Auth:** `commonJwt`
- **Body** (urlencoded): `plan` (`basic`/`pro`)
- **Response:** `{ "status_code": 200, "plan": "..." }` on success, or `{ "status_code": 400, "message": "..." }` on failure.
- **Use for:** the "Choose Plan" buttons on the Account Plan screen.

## Subscriptions (PayPal / Stripe)

Paid monthly plans for lawyers (`basic`, `pro`) and law offices (`despacho`), bought on the web.
Setup and flow: [Subscriptions.md](./Subscriptions.md). Do not sell them inside the mobile apps
(App Store / Play billing rules); mobile may only show `GET /subscription/me`.

**Auth:** `subscriberJwt` — JWT of a `tasker` or `despacho`. The subscriber is always taken from
the token; a `tasker_id` in the body or query is ignored.

### `GET /subscription/me`
```json
{
  "status_code": 200,
  "subscriber_type": "tasker",
  "subscription": {
    "subscription_id": "665f…", "plan": "pro", "status": "active", "provider": "paypal",
    "price_amount": 399, "currency": "MXN",
    "current_period_end": "2026-12-29T10:00:00.000Z", "cancel_at_period_end": false
  },
  "plan": "pro",
  "trial_ends_at": null,
  "plans": [
    { "plan": "basic", "price": "199", "currency": "MXN", "paypal_available": true, "stripe_available": false },
    { "plan": "pro",   "price": "399", "currency": "MXN", "paypal_available": true, "stripe_available": false }
  ]
}
```
`subscription` is `null` when there is no live one (`trialing`, `active`, `past_due`). `plans` lists
what this role can buy; `paypal_available: false` means PayPal is not configured for that plan yet.
`status` values: `pending` (waiting for PayPal approval, never returned here), `trialing`, `active`,
`past_due`, `cancelled`, `expired`. With `cancel_at_period_end: true` the plan stays active until
`current_period_end`.

### `POST /subscription/checkout/paypal`
Body (JSON): `{ "plan": "pro" }` (`basic`/`pro` for lawyers, `despacho` for law offices).
Response: `{ "status_code": 200, "url": "https://www.paypal.com/…", "paypal_subscription_id": "I-…" }`.
Open `url`. PayPal returns to `/tasker/account-plan` or `/despacho/subscription` with
`?checkout=success&provider=paypal&subscription_id=I-…` (or `?checkout=cancelled`).
Errors: `400` invalid plan for this role, `503` PayPal not configured.

### `POST /subscription/paypal/confirm`
Body: `{ "subscription_id": "I-…" }` (from the return URL). Reads the subscription from PayPal and
activates the plan when PayPal says `ACTIVE`. Response: `{ "status_code": 200, "subscription": {…} }`.
`403` if the PayPal subscription belongs to another account, `404` if unknown.

### `POST /subscription/cancel`
No body. Stops billing at the provider; `cancel_at_period_end` becomes `true`.
Response: `{ "status_code": 200, "subscription": {…} }`.

### `POST /subscription/checkout/stripe`
Body: `{ "plan": "pro", "period": "monthly" }`. Same as PayPal but with a Stripe Checkout URL.
Only offered when `stripe_available` is true.

### Webhooks (called by the providers, no JWT)
- `POST /subscription/paypal/webhook` — verified with PayPal (`PAYPAL_WEBHOOK_ID`); `400` otherwise.
- `POST /subscription/stripe/webhook` — verified with `STRIPE_WEBHOOK_SECRET`; `400` otherwise.

### Admin
- `GET /admin/subscriptions?status&plan&provider` — list (Admin → Suscripciones).
- `POST /admin/subscriptions/:subscriber_id/override` — `{ plan, status, billing_period }`, creates a
  `manual` subscription if none exists.
- `GET/POST /admin/pricing` now also has `despacho_plan_price`, `paypal_webhook_id`,
  `currency_code` and `paypal_credentials_set` (the secret is never returned).

## Client portal (Mis citas / Mis casos)

Flow: the client books a lawyer (cita) → after the visit the lawyer creates a case from that
appointment ("Crear caso") → the client follows it read-only in "Mis casos".

**Auth:** `clientJwt` — JWT of a client (`role: "user"`). The client is always taken from the token.
References: web `web_src/src/Pages/User/ClientPortal/`, `web_src/src/utils/clientPortal.js`;
iOS `LexOne/ViewController/ClientPortal/`.

### `GET /user/appointments?scope=upcoming|past|all`
Appointments where `client_id` is this client (set when they booked from the app or web).
```json
{
  "status_code": 200,
  "appointments": [{
    "appointment_id": "665f…", "tasker_id": "…", "lawyer_name": "Lic. Ana", "lawyer_image": "https://…",
    "title": "Consulta", "start_at": "2026-12-01T16:00:00.000Z", "end_at": "2026-12-01T17:00:00.000Z",
    "timezone": "America/Mexico_City", "type": "online", "link": null, "location": null, "notes": "",
    "status": "scheduled", "case_id": null
  }]
}
```
Upcoming = `status: "scheduled"` and not finished. Hide nothing: show cancelled/completed under "past".

### `PUT /user/appointments/:appointment_id/cancel`
No body. Only the client's own `scheduled` appointment that has not started. Frees the slot and
notifies the lawyer (push). `404` when it is not theirs or can no longer be cancelled.

### `GET /user/cases` and `GET /user/cases/:case_id`
Cases shared with this client (`client_user_id`). Fields: `case_id`, `tasker_id`, `lawyer_name`,
`lawyer_image`, `reference_id`, `description`, `status` (`started|accepted|pending|settled|completed`),
`created_date`, `closed_at`. The detail adds `activities` (`description`, `date`, `status`; cancelled
ones hidden). Documents, settlement notes and colleagues are **not** exposed to clients.

### Lawyer side: share a case with the client
- `POST /tasker/cases` accepts `appointment_id` (one of the lawyer's own appointments). The case gets
  `client_user_id` from that appointment's `client_id`, `client_name` defaults to the appointment's,
  and the appointment gets `case_id` + `reference_id`. `404` if the appointment is not the lawyer's.
- `PUT /tasker/cases/:case_id` accepts `appointment_id` (link) or `share_with_client: false` (unlink).
- Case objects now include `client_user_id`; appointment objects include `client_id` and `case_id`.
- UI: web `CalendarPage` detail → "Crear caso"; iOS `LawyerCalendarPage` action sheet → "Crear caso".

## Notifications feed

Bell list for clients, lawyers and law offices. **Auth:** `identityJwt` (any `user`, `tasker` or
`despacho` token; the account comes from the token). iOS: `LexOne/ViewController/NotificationsFeed/`.

Stored events (`AppNotification`): `appointment_new` (lawyer, when a client books),
`appointment_cancelled` (to the other side, whoever cancels), `message` (one unread entry per chat,
updated with the latest text). `title` = the other person's name, `body` = appointment title or
message text; apps render the type label in the user's language. Push is still sent as before.

### `GET /notifications?limit=30`
```json
{
  "status_code": 200,
  "unread_count": 2,
  "notifications": [{ "notification_id": "…", "type": "appointment_new", "title": "Juan Pérez",
    "body": "Consulta", "ref_id": "<appointment_id>", "starts_at": "2026-11-30T19:00:00.000Z",
    "read": false, "created_at": "…" }],
  "attention": [{ "type": "case_activity_due", "case_id": "…", "reference_id": "EXP-1",
    "client_name": "Juan", "activity_id": "…", "description": "Presentar demanda",
    "due_date": "2026-11-27", "overdue": true }]
}
```
`attention` (lawyers only, computed, not stored): open activities (`en_progreso`, `pausada`) on open
cases that are overdue or due within 2 days. `ref_id`: appointment id, chat id (`message`).

### `POST /notifications/read`
Body `{ "ids": ["…"] }` marks those read; empty body marks all read. Response `{ status_code, updated }`.

## Consultations

"Consultar": written questions from a client to a lawyer, before or without an appointment. A
client can have several consultations with the same lawyer. **Auth:** `identityJwt`; client =
role `user`, lawyer = role `tasker` (the account comes from the token). iOS:
`LexOne/ViewController/Consultations/Consultations.swift` (client: lawyer profile → "Consultar";
lawyer: profile menu → "Consultas"). Each new message creates a `consultation_message` entry in the
other person's bell feed (one unread entry per consultation) and a push.

Consultation object: `consultation_id`, `client_id`, `tasker_id`, `other_name`, `other_image`,
`subject` (first 60 chars of the first message unless given), `status` (`open`/`closed`),
`last_message_at`, `last_message_preview`, `unread` (for the caller), `created_at`.

### `GET /consultations?tasker_id=`
Client: own consultations (optionally only with `tasker_id`). Lawyer: those addressed to them
(`tasker_id` ignored). Newest activity first.

### `POST /consultations`
Clients only. Body `{ "tasker_id": "…", "text": "…", "subject"?: "…" }` (text max 2000).
Response `{ status_code, consultation, message }`. `403` for lawyers, `404` unknown lawyer.

### `GET /consultations/:consultation_id/messages`
Participants only (`404` otherwise). Returns `{ consultation, messages: [{ message_id,
sender_role: "client"|"lawyer", mine, text, created_at }] }` oldest first and resets the caller's
unread count. Apps refresh it every 10 s while the thread is open.

### `POST /consultations/:consultation_id/messages`
Body `{ "text": "…" }`. Participants only. Reopens a closed consultation.

### `PUT /consultations/:consultation_id/close`
Either participant.

## App config (certification link)

### `GET /app-config` (public)
`{ "status_code": 200, "certification_url": "https://…", "constancia_url": "https://…" }` — empty
strings when not configured. `constancia_url` drives a second login button, **"Solicitar Constancia de
Situación Profesional"** (backlog #55), shown under the certification button on web, iOS and Android.
Web (`components/CertificationLink.js` on user/lawyer/despacho login), iOS (`LoginPage`) and Android
(`LoginActivity`) show a **"Solicitar certificación"** button at the bottom of the login screen only
when it is set, and open it in the browser.

### `POST /admin/app-config` (adminJwt)
Body `{ "certification_url"?: "https://…", "constancia_url"?: "https://…" }`; only the fields sent
change; only absolute http(s) links (empty string clears one).
Admin UI: Admin → Configuración.

Home banners for the mobile client home reuse `GET /banners` (Admin → Banners):
`{ banners: [{ banner_id, image, url }] }`.

## Client documents (Mis documentos)

Client tab "Mis documentos" (iOS `ClientDocumentsPage`, Android `ClientDocumentsFragment`).
**Auth:** `clientJwt` (client from the token). Files go to S3 with server-side encryption.

- `GET /user/documents` → `{ my_documents: [{ document_id, file_name, content_type, size_bytes, created_at }],
  shared_documents: [{ case_id, doc_id, reference_id, lawyer_name, file_name, type, version, date }] }`.
- `POST /user/documents` — multipart field `file`; PDF, JPEG, PNG, HEIC, DOC, DOCX; max 25 MB; max 200 files.
- `GET /user/documents/:document_id/download` → `{ url, file_name }` (signed S3 URL, 15 min).
- `DELETE /user/documents/:document_id`.
- `GET /user/cases/:case_id/documents/:doc_id/download` → `{ url }`, only for documents the lawyer
  shared in a case linked to this client.

Lawyer side: `PUT /tasker/cases/:case_id/documents/:doc_id/share { tasker_id, shared: true|false }`
("Cliente" switch on web case detail, Android `CaseDetailActivity`, iOS `LawyerCaseDocumentsPage`
from CRM → client → case). Apps open lawyer documents with
`GET /tasker/cases/:case_id/documents/:doc_id/download?tasker_id=…&format=json` → `{ url }`
(without `format=json` it redirects, which browsers opened from an app cannot authenticate). Case documents now include `shared_with_client`. Sharing only
reaches a client when the case has `client_user_id` (created from their appointment).

## Sessions: one device vs. several (backlog #57)

Clients and independent lawyers: one device per account. The JWT carries the `deviceToken` saved at
login; signing in on another device replaces it and older tokens get `401`.
Law offices: the `despacho` account and its members (`User.despachoId`, i.e. lawyers/staff picked in
the office roster) may be signed in on several devices at once — the device check is skipped for
them in every auth middleware (`deviceAllowed` in `middlewares/auth.js`). Push notifications for a
shared account go to the device that registered last.
