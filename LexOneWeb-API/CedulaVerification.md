# Cédula profesional verification

Every lawyer account must have a **cédula profesional** verified against the SEP *Registro
Nacional de Profesionistas* before it is created. This applies to:

| Flow | Who verifies | Where |
|---|---|---|
| Lawyer sign-up | the lawyer | iOS `TaskerSignup`, Android `TaskerSignupActivity`, web `/tasker/tasker-signup` |
| Lawyer Google sign-up (new account) | the lawyer | web `/tasker/tasker-signup` (Google button) |
| Law office (despacho) sign-up | the office's **first lawyer** (at least one per office) | web `/despacho/signup` (Android: no screen yet) |
| Add member to a law office, type **Lawyer** | the new lawyer | web despacho dashboard, Android `AddLawyerActivity` |
| Add member to a law office, type **Staff** | nobody (no cédula) | same screens |

Stories (GitHub project "LexOne backlog"): lexone-api#27, lexone-web#44, lexone-ios#25,
lexone-android#26 (done); open follow-ups lexone-android#27 (law office sign-up screen) and
lexone-api#28 (existing lawyers, admin view, enforcement).

## How it works

1. The user fills the sign-up form, then uploads the **PDF of the cédula** (electronic cédula
   from SEP, or a scan of the plastic card).
2. The client calls `POST /cedula/verify` with the PDF and the **name typed in the form**.
3. The API:
   1. reads the cédula number from the PDF text (`Cédula Profesional … 12345678`). If the PDF has
      no text (scan/photo) it answers `CEDULA_NUMBER_NOT_FOUND`, and the client asks the user to
      type the number and calls again with `cedula_number`. A typed number must match the PDF when
      the PDF has one.
   2. rejects a cédula already used by another account (`CEDULA_ALREADY_REGISTERED`).
   3. looks it up in SEP through the AWS Lambda
      `GET https://ln3fqw572b.execute-api.mx-central-1.amazonaws.com/v1/cedulas/{numero}`.
   4. checks the degree is in law (`CEDULA_ALLOWED_PROFESSIONS`, see below).
   5. compares the typed name with the SEP name (rules below).
   6. stores the PDF in the private S3 bucket (`cedulas/{numero}/{uuid}.pdf`, AES256, never public).
   7. returns a `verification_token` (valid **1 hour**) and the SEP data to show the user.
4. The client sends the token as `cedula_token` in the sign-up request. The sign-up endpoint
   checks the token again (same person, cédula still free) and stores the cédula on the user.

The token is signed HS256 with a key derived from the API private key; it cannot be used as a
session token. The PDF is not attached to sign-up requests, only the token.

### Name match

Accents, case, word order and particles (`de`, `del`, `la`, `las`, `los`, `y`) are ignored.
The typed name must:

- contain only words that are in the SEP name (nombre + primer apellido + segundo apellido),
- include at least one given name (`nombre`),
- include the complete first surname (`primerApellido`).

The second surname is optional. Examples for `JESICA JEANETTE MENEZ MATIAS`:
`Jésica Ménez` ✔, `Jeanette Menez Matias` ✔, `Jesica Matias` ✘ (no first surname),
`Jesica Perez Menez` ✘ (extra word).

## API contract

All responses are HTTP 200 with `status_code` in the body (API convention) and, on errors,
an `error_code` that clients map to their own text.

### `POST /api/v1/cedula/verify` and `POST /web/api/v1/cedula/verify`

No auth (used before the account exists). `multipart/form-data`:

| Field | Required | Notes |
|---|---|---|
| `file` | yes | PDF, max 5 MB |
| `name` | yes | full name exactly as typed in the sign-up form |
| `cedula_number` | no | 4-10 digits; send only after `CEDULA_NUMBER_NOT_FOUND` |

Success:

```json
{
  "status_code": 200,
  "verification_token": "eyJ…",
  "expires_in": 3600,
  "cedula": {
    "numero": "12345678",
    "nombre": "JESICA JEANETTE",
    "primer_apellido": "MENEZ",
    "segundo_apellido": "MATIAS",
    "nombre_completo": "JESICA JEANETTE MENEZ MATIAS",
    "profesion": "LICENCIATURA EN DERECHO",
    "institucion": "UNIVERSIDAD AUTÓNOMA DEL ESTADO DE MORELOS",
    "anio_registro": 2021,
    "tipo": "C1"
  }
}
```

Errors:

| `status_code` | `error_code` | Meaning / client action |
|---|---|---|
| 400 | `INVALID_PARAMS` | file or name missing |
| 400 | `CEDULA_FILE_INVALID` / `CEDULA_FILE_TOO_LARGE` | not a PDF / over 5 MB |
| 400 | `CEDULA_NUMBER_INVALID` | typed number is not 4-10 digits |
| 422 | `CEDULA_NUMBER_NOT_FOUND` | no number in the PDF: show a number field and retry with `cedula_number` (`pdf_numbers` lists candidates if several) |
| 422 | `CEDULA_NUMBER_MISMATCH` | typed number differs from the PDF (`pdf_numbers`) |
| 409 | `CEDULA_ALREADY_REGISTERED` | cédula belongs to another account |
| 404 | `CEDULA_NOT_FOUND` | not in SEP |
| 422 | `CEDULA_NOT_LAW_PROFESSION` | degree is not law (`cedula` included) |
| 409 | `CEDULA_NAME_MISMATCH` | name differs; `cedula.nombre_completo` shows the SEP name |
| 429 | `CEDULA_TOO_MANY_ATTEMPTS` | more than 10 attempts in 15 min from one IP |
| 502 | `CEDULA_SERVICE_UNAVAILABLE` | Lambda/SEP down or timed out (10 s): retry later |

### Sign-up endpoints (new field `cedula_token`)

| Endpoint | Change |
|---|---|
| `POST /api/v1/tasker/signup` (mobile), `POST /web/api/v1/tasker/signup` | `cedula_token` required. Token name must match `name`. Response adds `cedula_verified`, `cedula_number`, `cedula_profession`, `cedula_verified_at`. |
| `POST /web/api/v1/tasker/socialsignin` | Only when it would **create** a lawyer: without `cedula_token` returns `status_code 412`, `error_code CEDULA_REQUIRED`, `new_account "true"`; the client shows the cédula step and repeats the call with `cedula_token`. Existing accounts sign in as before. The social name is not compared (the token already matched the typed name). |
| `POST /web/api/v1/despacho/signup` | New fields `lawyer_name`, `lawyer_email`, `lawyer_pin` (4 digits) and `cedula_token` (verified with `name = lawyer_name`). Creates the office **and** its first lawyer (member type `lawyer`, plan `pro`). `lawyer_email` must differ from `contact_email`. Response adds `lawyer` (roster member). Errors: `LAWYER_REQUIRED`, `LAWYER_EMAIL_EXISTS`. |
| `POST /web/api/v1/despacho/addlawyer` | New field `member_type`: `lawyer` (default) or `staff`. `lawyer` requires `cedula_token` matching `name` and uses a seat; `staff` needs no cédula, uses no seat, has no areas of expertise. Response = roster member. |
| `GET /web/api/v1/despacho/roster` | `lawyers` excludes staff; new `staff` array. Each member: `user_id`, `name`, `email`, `member_type`, `areas_of_expertise`, `status`, `cedula_verified`, `cedula_number`, `cedula_profession`, `cedula_verified_at`. |

Token errors on any sign-up endpoint: `CEDULA_REQUIRED` (400, missing),
`CEDULA_TOKEN_INVALID` (400, expired/invalid: verify again), `CEDULA_NAME_MISMATCH` (409, the
name was changed after verifying), `CEDULA_ALREADY_REGISTERED` (409).

Staff members are `role: "tasker"` with `memberType: "staff"`. They sign in through the office
roster with their PIN like lawyers, and they are excluded from public lawyer search
(`GET /lawyers/search`) and the AI lawyer agent.

## Data (MongoDB `users`)

| Field | Type | Notes |
|---|---|---|
| `cedula.numero` | string | unique (index `cedula_numero_unique`, partial) |
| `cedula.nombre`, `primerApellido`, `segundoApellido`, `profesion`, `institucion`, `tipo`, `fuente` | string | as returned by SEP |
| `cedula.anioRegistro` | number | |
| `cedula.consultadoEn` | date | when SEP was queried |
| `cedula.verifiedAt` | date | when the account stored it |
| `cedula.documentKey`, `cedula.documentName` | string | private S3 key and original file name of the PDF |
| `memberType` | `lawyer` \| `staff` | law-office members only |

Migration (there is no SQL database; this is the schema/data script):

```bash
cd node_api
node scripts/migrations/20261203_cedulaVerification.js --dry-run   # report only
node scripts/migrations/20261203_cedulaVerification.js             # apply
```

It creates the unique index, sets `memberType: "lawyer"` on existing office members and reports
how many lawyers have no verified cédula. Existing lawyers keep working; a follow-up can ask them
to verify from their profile.

## Configuration (API environment, all optional)

| Variable | Default | Purpose |
|---|---|---|
| `CEDULA_VERIFICATION_REQUIRED` | `true` | `false` makes `cedula_token` optional on every sign-up (use while store builds without the cédula step are still live). A token, when sent, is still checked and stored. |
| `CEDULA_ALLOWED_PROFESSIONS` | `DERECHO\|ABOGAD\|JURIDIC\|LEYES` | regex on the profession (accents removed, upper case). `*` accepts any degree (staging/testing). |
| `CEDULA_API_URL` | the Lambda URL above (without `/cedulas`) | SEP lookup service |
| `CEDULA_TOKEN_SECRET` | derived from `middlewares/key.pem` | set it only if several API instances use different key files |
| `S3_BUCKET_NAME`, `AWS_REGION` | existing | PDF storage. Without a bucket the PDF is not kept; verification still works. |

## Rollout

1. Deploy the API. `node_api/deploy/docker-compose.yml` sets `CEDULA_VERIFICATION_REQUIRED`
   to `false` unless the server `.env` says otherwise, so lawyer sign-up keeps working in the
   current App Store / Play builds (without the cédula step).
2. Run the migration.
3. Deploy the web.
4. Publish the iOS and Android builds with the cédula step.
5. Add `CEDULA_VERIFICATION_REQUIRED=true` to `/home/ubuntu/apps/lexone-api/.env` on the server
   and run `docker compose up -d` there (or redeploy).

For testing with a non-law cédula (for example `12345678`, Comunicación Humana), set
`CEDULA_ALLOWED_PROFESSIONS=*` in the test environment.
