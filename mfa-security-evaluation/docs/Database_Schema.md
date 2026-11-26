
# Database Schema — Hardened MFA Prototype

> Note: Sensitive secrets (TOTP secrets) are encrypted at rest using an environment key; passwords use **Argon2id** hashes; recovery codes are stored as hashes and marked single-use (`used_at`). No real keys or credentials appear in this schema.

## Tables Overview

### 1. `users`
- `id` (UUID / INTEGER, Primary Key)
- `email` / `username` (VARCHAR, Unique, Not Null)
- `password_hash` (TEXT, Not Null — Argon2id hash)
- `mfa_mode` (VARCHAR — `'none'`, `'totp'`, `'webauthn'`, `'both'`)
- `totp_secret_encrypted` (TEXT, Nullable — encrypted secret at rest)
- `totp_enabled` (BOOLEAN, Default `false`)
- `recovery_required` (BOOLEAN, Default `false` — triggers re-enrollment after recovery)
- `failed_login_attempts` (INTEGER, Default `0`)
- `locked_until` (TIMESTAMP, Nullable)
- `created_at` (TIMESTAMP, Not Null)

### 2. `webauthn_credentials`
- `id` (UUID / INTEGER, Primary Key)
- `user_id` (Foreign Key -> `users.id`)
- `credential_id` (TEXT, Unique, Not Null)
- `public_key` (TEXT, Not Null)
- `sign_count` (BIGINT, Not Null, Default `0`)
- `transports` (VARCHAR, Nullable)
- `created_at` (TIMESTAMP, Not Null)

### 3. `recovery_codes`
- `id` (UUID / INTEGER, Primary Key)
- `user_id` (Foreign Key -> `users.id`)
- `code_hash` (TEXT, Not Null)
- `used_at` (TIMESTAMP, Nullable — non-null means consumed / single-use)
- `created_at` (TIMESTAMP, Not Null)

### 4. `auth_challenges`
- `id` (UUID / INTEGER, Primary Key)
- `user_id` (Foreign Key -> `users.id`, Nullable)
- `challenge_type` (VARCHAR — `'webauthn_reg'`, `'webauthn_auth'`, `'totp_preauth'`, `'recovery'`)
- `challenge_value` (TEXT, Not Null)
- `expires_at` (TIMESTAMP, Not Null)
- `consumed_at` (TIMESTAMP, Nullable)

### 5. `audit_logs`
- `id` (UUID / INTEGER, Primary Key)
- `user_id` (Foreign Key -> `users.id`, Nullable)
- `event_type` (VARCHAR, Not Null)
- `ip_address` (VARCHAR, Nullable)
- `user_agent` (TEXT, Nullable)
- `metadata_json` (TEXT, Nullable)
- `created_at` (TIMESTAMP, Not Null)