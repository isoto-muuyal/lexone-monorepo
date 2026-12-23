# Social Sign-In Hardening (Google / Apple)

## Problem

`POST /api/v1/user/socialsignin`, `POST /web/api/v1/user/socialsignin` and
`POST /web/api/v1/tasker/socialsignin` trust `login_id` and `email` exactly as the client
sends them. Nothing checks that the Google or Apple sign-in really happened.

Example: anyone who knows a user's email can send

```json
{ "login_type": "google", "login_id": "x", "email": "victim@mail.com",
  "device_mode": "1", "device_platform": "iOS" }
```

and receive a valid `access_token` for that user. Apple accounts can be taken over the same way
if the attacker knows `login_id`.

## Fix

The client sends the identity token issued by the provider. The backend verifies that token and
takes the identity from the token, never from the request body.

| Provider | Token the client sends | JWKS (public keys) | Issuer | Audience |
|---|---|---|---|---|
| Google | `GIDGoogleUser.idToken` | `https://www.googleapis.com/oauth2/v3/certs` | `accounts.google.com`, `https://accounts.google.com` | OAuth client IDs (iOS, Android, Web) |
| Apple | `ASAuthorizationAppleIDCredential.identityToken` | `https://appleid.apple.com/auth/keys` | `https://appleid.apple.com` | Bundle ID `com.lexayuda.app` and the Web Services ID |

### Backend (`node_api`)

- `src/middlewares/socialAuth.js` (`verifySocialToken`) runs in front of all three `socialsignin`
  routes. It does not add any dependency: it uses Node's `crypto` (JWK to key object), global `fetch`
  and the existing `jsonwebtoken`.
  - Downloaded JWKS keys are cached for 1 hour. If a token uses an unknown `kid`, the keys are
    re-downloaded, at most once per minute.
  - The middleware checks the RS256 signature, `iss`, `aud` and `exp`.
  - When the token is valid, the middleware overwrites `req.body.login_id` with `sub`. It also
    overwrites `req.body.email` with the token's email, but for Google only when
    `email_verified` is true.
  - When the token is missing:
    - If `SOCIAL_TOKEN_REQUIRED=true`, the request is rejected with `status_code: 401`.
    - Otherwise the legacy flow is allowed and a warning is logged. This keeps Android and Web
      working until they send tokens.
  - When the token is invalid, the request is always rejected with `status_code: 401`.
  - The check fails closed: if a token is sent but the audiences for that provider are not
    configured, the request is rejected.
  - Only `google` and `apple` are accepted. Any other `login_type` (including `facebook`) is
    rejected with `status_code: 400`. Facebook login is not supported and will not be implemented.
- New environment variables, documented in `.env.example`:
  - `GOOGLE_CLIENT_IDS`: comma-separated OAuth client IDs.
  - `APPLE_CLIENT_IDS`: comma-separated bundle IDs and Services IDs.
  - `SOCIAL_TOKEN_REQUIRED`: `false` until every client is updated.

### iOS

- **Google**: send `id_token = user.idToken?.tokenString`. Show sign-in errors, except when the
  user cancels. Keep the profile photo on signup.
- **Apple**: send `id_token = String(data: identityToken, encoding: .utf8)`. Remove the force
  unwraps on `email!` and `firstName!`, which crash when Apple omits those fields. Email and name
  are optional because Apple only returns them the first time.
- On any response other than 200, show the backend `message`.

### Web

- `web_src/src/utils/socialAuth.js` (`googleSocialSignin`) is shared by `UserLogin`, `UserSignup`,
  `TaskerLogin` and `TaskerSignup`. It opens the Firebase Google popup, sends
  `id_token = result.credential.idToken` (audience: the Firebase web OAuth client, already in
  `GOOGLE_CLIENT_IDS`), stores the session and uploads the Google photo for clients.
- The Facebook fallback is removed. Closing the popup is ignored; other errors and non-200
  responses are shown on the page.

## Rollout

1. Deploy the backend with `GOOGLE_CLIENT_IDS`, `APPLE_CLIENT_IDS` and
   `SOCIAL_TOKEN_REQUIRED=false`.
2. Ship iOS to TestFlight and test Google and Apple sign-up and login.
3. Android and Web send `id_token` (done). Deploy both.
4. When the logs show no more `social sign-in without id_token` warnings, set
   `SOCIAL_TOKEN_REQUIRED=true`.

## Follow-ups (out of scope)

- Facebook is removed from iOS, Android and Web, and the backend rejects `login_type: facebook`.
- The JWT signing key `src/middlewares/key.pem` is committed to git. Rotate it and load it from
  the environment or a secret store.

## Verification

- `node --test test/socialAuth.test.js` runs unit tests against a locally generated RSA key and a
  stubbed JWKS: a valid token passes, and a token with the wrong audience, a bad signature, an
  expired `exp` or an unknown `kid` is rejected.
- Manual check: a forged request without a token (shown above) must return `status_code: 401`
  once `SOCIAL_TOKEN_REQUIRED=true`.
