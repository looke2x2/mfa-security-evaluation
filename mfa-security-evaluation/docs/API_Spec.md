# API Specification — Hardened MFA Prototype

> Note: All sensitive endpoints enforce rate limiting, input validation, and structured error responses without leaking internal stack traces or secrets.

## 1. Authentication & Session Endpoints
- `POST /api/auth/register`
  - **Body:** `{ "identifier": "string", "password": "string" }`
  - **Behavior:** Validates input, hashes password with **Argon2id**, creates user account, records audit log.
  - **Responses:** `201 Created` | `400 Bad Request` | `409 Conflict`
- `POST /api/auth/login`
  - **Body:** `{ "identifier": "string", "password": "string" }`
  - **Behavior:** Checks rate limit/lockout, verifies password via **Argon2id**. If MFA is enabled, returns pre-auth challenge state (`MFA_TOTP_REQUIRED` or WebAuthn options); if baseline password-only mode is active, issues session cookie.
  - **Responses:** `200 OK` | `401 Unauthorized` | `423 Locked` | `429 Too Many Requests`
- `POST /api/auth/logout`
  - **Behavior:** Invalidates active session, clears cookie, logs `LOGOUT`.
  - **Responses:** `200 OK`

## 2. TOTP Endpoints
- `POST /api/mfa/totp/enroll` (Authenticated session)
  - **Behavior:** Generates TOTP secret, encrypts it using environment key, stores pending secret, returns `otpauth` URI + single-use recovery codes.
  - **Responses:** `200 OK` | `401 Unauthorized`
- `POST /api/mfa/totp/verify-enroll` (Authenticated session)
  - **Body:** `{ "code": "123456" }`
  - **Behavior:** Decrypts pending secret, verifies 6-digit TOTP code + replay guard, activates TOTP and stores hashed recovery codes.
  - **Responses:** `200 OK` | `400 Bad Request` | `401 Unauthorized`
- `POST /api/auth/mfa/totp/verify` (Pre-auth MFA state)
  - **Body:** `{ "preAuthToken": "string", "code": "123456" }`
  - **Behavior:** Enforces rate limit, verifies TOTP code + replay protection, issues session cookie, logs `LOGIN_MFA_TOTP_SUCCESS`.
  - **Responses:** `200 OK` | `401 Unauthorized` | `429 Too Many Requests`

## 3. WebAuthn (FIDO2) Endpoints
- `POST /api/mfa/webauthn/register/options` (Authenticated session)
  - **Behavior:** Creates registration challenge with TTL and RP configuration.
  - **Responses:** `200 OK` | `401 Unauthorized`
- `POST /api/mfa/webauthn/register/verify` (Authenticated session)
  - **Body:** `{ "credential": {} }`
  - **Behavior:** Verifies origin, challenge, and attestation; saves `credential_id`, `public_key`, and initial `sign_count`.
  - **Responses:** `200 OK` | `400 Bad Request`
- `POST /api/auth/mfa/webauthn/verify` (Pre-auth MFA state)
  - **Body:** `{ "preAuthToken": "string", "assertion": {} }`
  - **Behavior:** Verifies assertion signature, `rpId`, `origin`, challenge, and monotonic `sign_count`; updates `sign_count` and issues session cookie.
  - **Responses:** `200 OK` | `401 Unauthorized`

## 4. Account Recovery Endpoint
- `POST /api/auth/recovery/start`
  - **Body:** `{ "identifier": "string", "password": "string" }`
  - **Behavior:** Enforces recovery rate limit, verifies **Argon2id** password, issues short-lived recovery step token.
  - **Responses:** `200 OK` | `401 Unauthorized` | `429 Too Many Requests`
- `POST /api/auth/recovery/verify`
  - **Body:** `{ "recoveryToken": "string", "recoveryCode": "string" }`
  - **Behavior:** Verifies unused recovery code hash, marks code consumed (`used_at` set, single-use), flags mandatory MFA re-enrollment, and logs `RECOVERY_USED`.
  - **Responses:** `200 OK` | `401 Unauthorized` | `429 Too Many Requests`