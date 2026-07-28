# LexOne — Booking Test Plan

This plan covers both the legacy task-based booking flow (`bookingController.js`) and the calendar-based appointment flow (`calendarController.js`). For LexOne's legal context, the **appointment flow** is the primary one.

---

## 1. Scope

| Flow | Controller | Who books | Route |
|------|------------|-----------|-------|
| Appointment (calendar) | `calendarController.js` | Client books a lawyer | `POST /lawyers/:tasker_id/appointments` |
| Legacy booking | `bookingController.js` | Client books a service | `POST /user/bookservice` |

---

## 2. Prerequisites

Before running tests:
- A tasker (lawyer) account exists with `status: 1` (active)
- The lawyer has a `LawyerAvailability` record with at least one `weekly_windows` entry
- A client (`user`) account exists with `status: 1`
- Both accounts have valid JWT tokens
- No conflicting calendar blocks exist for the test time slot

---

## 3. Appointment Flow — Happy Path

### 3.1 Get Available Slots

**Request:**
```
GET /tasker/:tasker_id/available-slots?date=YYYY-MM-DD
Authorization: <client or tasker token>
```
**Expected:** `status_code: 200`, array of time slots matching the lawyer's weekly windows for that date.

**Verify:**
- Slots outside `min_notice_minutes` window are excluded
- Slots beyond `booking_window_days` are excluded
- Already-booked slots are not returned

---

### 3.2 Create Appointment

**Request:**
```
POST /lawyers/:tasker_id/appointments
Authorization: <client token>
Content-Type: application/x-www-form-urlencoded

client_id=<user_id>
client_name=Test Client
client_email=test@example.com
start_at=<ISO datetime within an available slot>
end_at=<ISO datetime within the same slot>
type=online
title=Initial Consultation
```
**Expected:** `status_code: 200`, `appointment` object with:
- `tasker_id` = `:tasker_id` from route
- `status` = `"scheduled"`
- `payment_method` = `"none"`
- `payment_status` = `"not_required"`
- `price_amount` = `0`
- A `CalendarBlock` record was created in the DB with `source: "appointment"`
- Lawyer receives a push notification (if `deviceToken` set)

---

### 3.3 Duplicate Slot (Conflict)

**Request:** Same slot as 3.2.
**Expected:** `status_code: 409`, message `"Slot is no longer available"`

---

### 3.4 Slot Outside Availability

**Request:** A time outside the lawyer's weekly windows.
**Expected:** `status_code: 409`, message `"Requested time is outside lawyer availability"`

---

### 3.5 Invalid Time Range

**Request:** `start_at` >= `end_at`.
**Expected:** `status_code: 400`, message `"Invalid appointment time range"`

---

### 3.6 Lawyer With No Availability Set

**Request:** Any slot for a lawyer without a `LawyerAvailability` record.
**Expected:** `status_code: 400`, message `"Lawyer availability is not configured"`

---

### 3.7 View Appointments (Lawyer)

**Request:**
```
GET /tasker/appointments/:tasker_id
Authorization: <tasker token>
```
**Expected:** `status_code: 200`, array includes the newly created appointment.

---

### 3.8 Update Appointment

**Request:**
```
PUT /tasker/appointments/:appointment_id
Authorization: <tasker token>
Content-Type: application/x-www-form-urlencoded

tasker_id=<tasker_id>
notes=Reschedule confirmed
```
**Expected:** `status_code: 200`, `appointment.notes` = `"Reschedule confirmed"`.

---

### 3.9 Reschedule (Update with New Time)

**Request:** `PUT` with new `start_at` / `end_at` in an open slot.
**Expected:** `status_code: 200`, the `CalendarBlock` start/end times update to match.

**Verify conflict protection:** Rescheduling into the same time as another appointment returns `409`.

---

### 3.10 Cancel Appointment

**Request:**
```
PUT /tasker/appointments/:appointment_id/cancel
Authorization: <tasker token>
Content-Type: application/x-www-form-urlencoded

tasker_id=<tasker_id>
```
**Expected:**
- `status_code: 200`, `appointment.status` = `"cancelled"`
- The corresponding `CalendarBlock` record is deleted from the DB
- Client receives a push notification (if `client_id` set and client has `deviceToken`)

---

### 3.11 Mark Appointment Paid

**Request:**
```
PUT /tasker/appointments/:appointment_id/mark-paid
Authorization: <tasker token>
Content-Type: application/x-www-form-urlencoded

tasker_id=<tasker_id>
```
**Expected:** `status_code: 200`, `appointment.payment_status` = `"paid"`, `paid_at` is set.

---

## 4. Appointment Flow — Auth & Edge Cases

| Test | Input | Expected |
|------|-------|----------|
| Missing auth token | Any protected endpoint, no `Authorization` header | `status_code: 401` |
| Expired JWT | Valid-format token but expired | `status_code: 401` |
| Book for another lawyer's slot | Route param `:tasker_id` does not match token owner | 200 OK (commonJwt) — route does not enforce ownership; verify if business rule requires restriction |
| Cancel non-existent appointment | Random `appointment_id` | `status_code: 404` |
| Cancel appointment of a different lawyer | `:tasker_id` in body doesn't match appointment's `tasker_id` | `status_code: 404` |
| Get slots — no weekly windows configured | Lawyer has availability record but empty `weekly_windows` | Returns empty slots array |

---

## 5. Legacy Booking Flow (bookingController.js)

Used for marketplace task bookings, kept for backward compatibility.

### 5.1 Book a Service

**Request:**
```
POST /user/bookservice
Authorization: <user JWT>
Content-Type: application/x-www-form-urlencoded

tasker_id=<tasker_id>
service_id=<service_id>
booking_date=YYYY-MM-DD
...other fields per bookService signature
```
**Expected:** `status_code: 200`, booking created with a unique `bookingId` prefixed by `BOOKING_PREFIX` (`.env`).

### 5.2 View User Bookings

```
POST /user/bookings
Authorization: <user JWT>
```
**Expected:** Array of bookings belonging to this user.

### 5.3 View Booking Detail

```
GET /user/bookingdetails/:bookingId
Authorization: <any JWT>
```
**Expected:** Full booking object.

### 5.4 Booking Status Update

```
POST /user/bookingstatus
Authorization: <user JWT>
booking_id=<id>
status=<new_status>
```
**Expected:** `status_code: 200`, `status` field updated.

---

## 6. Mobile API Parity

The mobile apps call the same `/web/api/v1/*` endpoints with identical request/response shapes. Verify:

- [ ] Same JWT token works across web and mobile clients (no platform-specific signing)
- [ ] `POST /lawyers/:tasker_id/appointments` returns dates as ISO strings (mobile parses them correctly)
- [ ] `GET /tasker/appointments/:tasker_id` response serialization matches what `CalendarPage.js` and the Android/iOS calendar views expect
- [ ] Cancel notification reaches mobile device when `devicePlatform` is `android` or `iOS`

---

## 7. Regression Checklist

Before each release, verify:

- [ ] Creating an appointment adds a `CalendarBlock` — confirm by fetching `/tasker/:tasker_id/calendar-blocks`
- [ ] Cancelling an appointment removes the `CalendarBlock`
- [ ] `payment_method: "none"` is the default on all newly created appointments (no legacy payment fields required)
- [ ] Slots already blocked by a manual `CalendarBlock` (reason: "Blocked") are not returned as available
- [ ] Lawyer availability timezone is respected — a 9am–5pm EST window does not appear as 9am in UTC
- [ ] `min_notice_minutes` prevents booking a slot in the past or too soon
- [ ] `booking_window_days` prevents booking too far into the future
- [ ] Push notification is sent to the lawyer on appointment creation
- [ ] Push notification is sent to the client on appointment cancellation

---

## 8. Manual Test Curl Examples

```bash
# Get available slots for a lawyer on a given date
curl -H "Authorization: $TOKEN" \
  "$API/web/api/v1/tasker/$TASKER_ID/available-slots?date=2026-08-01"

# Create an appointment
curl -X POST -H "Authorization: $TOKEN" \
  -d "client_id=$CLIENT_ID&client_name=Test&client_email=t@t.com&start_at=2026-08-01T10:00:00Z&end_at=2026-08-01T11:00:00Z&type=online" \
  "$API/web/api/v1/lawyers/$TASKER_ID/appointments"

# Cancel the appointment
curl -X PUT -H "Authorization: $TOKEN" \
  -d "tasker_id=$TASKER_ID" \
  "$API/web/api/v1/tasker/appointments/$APPOINTMENT_ID/cancel"
```
