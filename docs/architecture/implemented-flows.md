# LexOne: flows as implemented today

This document describes the flows that the code actually implements as of 2026-11-30, laid out in the same order as the PDF "LexOne: diagramas de flujo" so the two can be compared side by side.

Sources reviewed:

| Layer | Repo | Local path |
|---|---|---|
| API | `lexone-api` | `LexOneWeb-API/node_api` |
| Web | `lexone-web` | `LexOneWeb-API/web_src` |
| Android | `lexone-android` | `LexOneAndroid` |
| iOS | `lexone-ios` | `LexOneIOS` |

The flows were reconstructed from routes, controllers, screens and the endpoints each client calls. The apps were not run, so small UI details may differ.

Each section has:

- a diagram of the real flow,
- platform coverage,
- a comparison table against the PDF with an empty **Decision** column for the discussion (keep the current flow, adopt the PDF flow, or a mix).

Labels used in the tables: **Same** (matches the PDF), **Different** (exists but works differently), **Missing** (not built), **Extra** (built but not in the PDF).

---

## 1. Lawyer flow, part 1: registration, account and certification

### 1.1 Actual flow

```mermaid
flowchart TD
    A[Get started / role selection] --> B{Account type?}
    B -- Lawyer --> C[Lawyer sign-up<br/>name, email, mobile, password, location<br/>photo optional, Google/Apple sign-in available]
    B -- Despacho --> D[Despacho sign-up<br/>contact name, email, password, PIN,<br/>address, office address]

    C --> C1[Terms checkbox<br/>Web, Android only; not stored by API]
    C1 --> E[Account created<br/>plan = trial, 1-month free trial]

    D --> D1[Despacho login: email + password]
    D1 --> D2[Roster screen]
    D2 -- Assistant --> D3[Assistant enters despacho PIN<br/>Assistant dashboard]
    D3 --> D4[Add lawyer: name, email, PIN,<br/>areas of expertise, up to 5 credential files<br/>cap = 10 seats]
    D4 --> D5[Lawyer created with plan = pro<br/>no trial, no verification step]
    D2 -- Lawyer --> D6[Pick own name from roster + 4-digit PIN]
    D6 --> F

    E --> F[Profile: bio/about, areas of expertise,<br/>services/categories, portfolio]
    F --> G[My verification: upload documents<br/>generic media upload, 2 MB on web,<br/>no document types, stored unencrypted]
    G --> H[Wait for admin]
    H --> I{Admin toggles verified}
    I -- verified = 1 --> J[Verified badge on public profile only]
    I -- verified = 0 --> H
```

### 1.2 Platform coverage

| Step | API | iOS | Android | Web |
|---|---|---|---|---|
| Role selection | n/a | Yes | Yes (`RoleSelectionActivity`) | Yes (`/get-started`) |
| Lawyer sign-up, optional photo, Google/Apple | Yes | Yes | Yes | Yes |
| Terms checkbox | Not stored | Client sign-up only | Yes | Lawyer and client only, not despacho |
| Despacho sign-up, roster, PIN login | Yes | Yes | Yes | Yes |
| Add lawyer to despacho (10-seat cap) | Yes | Yes | Yes (`AddLawyerActivity`) | Yes |
| Profile: about, expertise, services | Yes | Yes | Yes | Yes |
| Document upload for verification | Generic | `CertificatePage` | `VerificationActivity` | `MyVerification.js` |
| Admin verification | Manual toggle | n/a | n/a | Admin dashboard |

### 1.3 Comparison with the PDF

| PDF step | Today | Status | Decision |
|---|---|---|---|
| Registro con foto opcional | Same, plus Google/Apple sign-in | Same / Extra | |
| Aceptar términos | Checkbox on some screens; acceptance not saved | Different | |
| ¿Tipo de cuenta? solo / despacho | Chosen at role selection, separate sign-ups | Same | |
| Despacho hasta 15 cuentas | Cap is 10 | Different | |
| Designar cuentas | Assistant adds each lawyer (name, email, PIN, expertise, files) | Same | |
| Acceso por número y código de protección | Pick name from roster + PIN; no account number | Different | |
| — | Despacho has a separate "assistant" identity with its own PIN | Extra | |
| — | Solo lawyers get a 1-month free trial on sign-up | Extra | |
| Perfil profesional: especialidades y experiencia | Areas of expertise and bio; no years of experience | Different | |
| Constancia de situación: un clic al portal | Not built | Missing | |
| Subir cédula y constancia encriptados | One generic upload, no types, unencrypted | Different | |
| Validación con IA | Not built; admin checks by hand | Missing | |
| Check de validación, rechazada: vuelve a subir | Admin sets verified on/off; no reject reason or resubmit | Different | |
| Abogado certificado, insignia visible | Badge on public profile only, not in search results | Different | |
| — | Despacho lawyers skip verification entirely | Extra (gap) | |

---

## 2. Lawyer flow, part 2: package, agenda and daily work

### 2.1 Actual flow

```mermaid
flowchart TD
    A[Lawyer signed in<br/>plan = trial] --> B[Account plan screen<br/>trial days left, storage limit]
    B --> C{Choose plan}
    C -- Basic / Pro --> D[Web: Stripe or PayPal checkout<br/>iOS, Android: plan shown, no checkout]
    C -- Despacho --> E[Web only: despacho subscription<br/>Stripe or PayPal, seat price]
    D --> F[Subscription gate<br/>paywall when trial ends or plan lacks feature]
    E --> F

    F --> G[Availability settings<br/>weekly windows + blocked times<br/>internal only, no email calendar sync]
    G --> H

    subgraph H[Daily work]
        H1[Calendar<br/>appointments, cancel]
        H2[Clients<br/>contacts, notes, encrypted PII]
        H3[Cases<br/>status, activities, documents in S3]
        H4[Assign case to<br/>despacho colleagues]
        H5[Consultations<br/>answer client questions<br/>iOS only]
        H6[Revenue<br/>Android only]
    end

    H --> I[Notifications<br/>push + in-app bell only]
```

### 2.2 Platform coverage

| Step | API | iOS | Android | Web |
|---|---|---|---|---|
| View plan and trial | Yes | Yes (`PlanView`) | Yes (`AccountPlanActivity`) | Yes (`/tasker/account-plan`) |
| Pay for a plan (Stripe, PayPal) | Yes | No | No | Yes |
| Despacho subscription | Yes | No | No | Yes |
| Availability and blocked times | Yes | Yes | Yes | Yes |
| Calendar of appointments | Yes | Yes | Yes | Yes |
| Clients | Yes | Yes | Yes | Yes |
| Cases, activities, documents | Yes | Yes | Yes | Yes |
| Assign to colleagues | Yes | Yes | Yes | Yes |
| Consultations (answer clients) | Yes | Yes | No | No |
| Revenue | Yes | No | Yes | No |
| Mark appointment paid | Yes | No | No | No |
| Push + in-app notifications | Yes | Yes | Yes | Yes |

### 2.3 Comparison with the PDF

| PDF step | Today | Status | Decision |
|---|---|---|---|
| Elegir paquete según tipo de cuenta | Trial, Basic, Pro for lawyers; separate despacho plan | Same | |
| — | 1-month free trial before paying, then paywall | Extra | |
| Método de pago: tarjeta, transferencia y más | Card (Stripe) and PayPal, web only | Different | |
| Conectar agenda, sincroniza con correos | Internal availability only | Missing | |
| Operación diaria: Agenda | Yes | Same | |
| Operación diaria: Expedientes | Clients and cases are separate modules | Same | |
| Operación diaria: Comunicación, chat e historial | Consultations (iOS only) plus legacy chat; case activity log | Different | |
| Operación diaria: Compartir por número o compañeros | Colleagues only, inside the despacho | Different | |
| Operación diaria: Cobros | Revenue on Android; mark-paid unused | Different | |
| Operación diaria: Asistente IA | Not built for lawyers | Missing | |
| Recordatorios por correo y WhatsApp | Push and in-app bell only, no scheduled reminders | Missing | |

---

## 3. Client flow, part 1: advice, search and case

### 3.1 Actual flow

```mermaid
flowchart TD
    A[Client sign-up<br/>email/password or Google/Apple<br/>terms checkbox] --> B[Home]
    B --> C[AI lawyer finder<br/>separate page, not part of onboarding]
    B --> D[Lawyer search<br/>iOS, Android only; sorted by name]
    C --> E[AI returns top 5<br/>ranked by plan, location,<br/>credential count, rating]
    D --> F
    E --> F[Lawyer public profile<br/>name, about, location, rating,<br/>verified badge, weekly availability<br/>no email or phone]

    F --> G[Pick a free slot<br/>available-slots]
    F --> G2[Ask a consultation<br/>written question, iOS only]
    G --> H[Appointment created immediately<br/>status = scheduled<br/>lawyer gets push]
    H --> I[Client: my appointments<br/>can cancel]

    H --> J[Lawyer creates case by hand<br/>may link the appointment,<br/>which links the client account]
    J --> K

    subgraph K[Client: my cases, read-only]
        K1[Status and activity timeline]
        K2[See documents uploaded by lawyer]
    end
```

### 3.2 Platform coverage

| Step | API | iOS | Android | Web |
|---|---|---|---|---|
| Client sign-up | Yes | Yes | Yes | Yes |
| AI lawyer finder | Yes | Yes (`AgentChatPage`) | Yes | Yes (`/find-lawyers`) |
| Keyword lawyer search | Yes | Yes | Yes | No |
| Public lawyer profile | Yes | Yes | Yes | Yes |
| Book a slot | Yes | Yes | Yes | Yes |
| Consultations (ask a lawyer) | Yes | Yes | No | No |
| My appointments, cancel | Yes | Yes | No | Yes |
| My cases (read-only) | Yes | Yes | No | Yes |

### 3.3 Comparison with the PDF

| PDF step | Today | Status | Decision |
|---|---|---|---|
| Crear cuenta | Same, plus Google/Apple | Same | |
| Asesoría con IA al crear la cuenta | AI finder exists but is a separate page | Different | |
| Buscar abogado, primero los mejor calificados | Search sorted by name; AI sorts by plan first | Different | |
| Perfil: contacto directo y correo | No contact details shown | Missing | |
| — | Profile shows weekly availability | Extra | |
| Pedir cita, elige horario | Same | Same | |
| ¿Abogado confirma? No: otra fecha | Appointment is booked at once, no confirmation | Missing | |
| Crear caso, se abre el expediente | Lawyer creates it by hand, optionally from the appointment | Different | |
| Dentro del caso: chat con abogado | Consultations exist (iOS) but are not tied to a case | Different | |
| Dentro del caso: subir documentos | Only the lawyer uploads; client reads | Missing | |
| Dentro del caso: revisión de documentos | No review status | Missing | |
| Dentro del caso: agendar citas | Client books from the lawyer profile, not from the case | Different | |

---

## 4. Client flow, part 2: conciliation and rating

### 4.1 Actual flow

```mermaid
flowchart TD
    A[Case in progress<br/>status: started / accepted / pending] --> B[Lawyer adds activities<br/>en progreso, pausada, completada, cancelada]
    B --> C{Lawyer sets final status}
    C -- settled --> D[Settled + settlement notes<br/>written by the lawyer<br/>Android has a settle dialog]
    C -- completed --> E[Completed]
    D --> F[Client sees status in my cases]
    E --> F
    F --> G[Push + in-app notifications only]

    H[Legacy bookings flow] --> I[Rate tasker after a booking<br/>stars + comment]
    I --> J[Average rating on lawyer<br/>not used to order search]
```

### 4.2 Platform coverage

| Step | API | iOS | Android | Web |
|---|---|---|---|---|
| Case statuses and activities | Yes | Yes | Yes | Yes |
| Settle with notes | Yes | Shows status | Settle dialog | Shows status |
| Rate the lawyer | Booking-based only | Legacy `MakeReview` | Legacy `DialogReviewTasker` | Legacy booking pages |

### 4.3 Comparison with the PDF

| PDF step | Today | Status | Decision |
|---|---|---|---|
| Conciliación: propuesta de acuerdo | No proposal object; lawyer writes notes | Missing | |
| ¿Hay acuerdo? | Not modeled; lawyer just sets `settled` | Missing | |
| Convenio firmado, se archiva | No signed convenio document | Missing | |
| Sigue el proceso: audiencias y seguimiento | Case stays open with activities | Same | |
| Historial del caso | Activity timeline | Same | |
| Recordatorios correo y WhatsApp | Push and in-app only | Missing | |
| Calificar al abogado | Only through the old bookings flow, not per case | Different | |
| Las calificaciones ordenan el ranking | Rating is not used to sort search | Missing | |

---

## 5. Legacy Tudofy flows still in the apps

These come from the original Tudofy services marketplace and are not in the PDF. They are still reachable in the code.

| Flow | Where | Notes |
|---|---|---|
| Categories, subcategories, services | All clients + API | Lawyers pick "services" like taskers |
| Post a need, browse needs | All clients + API | Clients post tasks; lawyers browse them |
| Hire tasker, book service, booking statuses | All clients + API | Separate from LexOne appointments |
| Pay booking, rewards, Stripe Connect payouts | All clients + API | Separate from subscriptions |
| Legacy chat (socket) | All clients + API | Separate from consultations |
| Reviews on bookings | All clients + API | The only rating path today |

Decision needed: which of these stay, get hidden, or get removed.

| Flow | Decision |
|---|---|
| Categories and services | |
| Needs (post / browse) | |
| Bookings and booking payments | |
| Legacy chat | |
| Booking reviews | |

---

## 6. Cross-cutting differences to discuss

| Topic | Today | PDF | Decision |
|---|---|---|---|
| Verification owner | Admin by hand | AI + check | |
| Despacho lawyers | Skip verification, always Pro | Not specified | |
| Trial | 1-month free trial for solo lawyers | Not in PDF | |
| Notifications | Push + in-app | Email + WhatsApp | |
| Payments | Card + PayPal, web only | Card, transfer and more | |
| Client chat | Consultations (iOS only) + legacy chat | Chat inside the case | |
| Ranking | Plan first (AI), name (search) | Rating first | |
