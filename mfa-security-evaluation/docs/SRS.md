# Software Requirements Specification (SRS) — Hardened MFA Prototype

## 1. Scope & Out-of-Scope
- **In-Scope:** Evaluating a hardened MFA prototype supporting Password-only baseline, Password + TOTP (RFC 6238), and Password + WebAuthn (FIDO2), including account recovery, security resilience against core attacks, usability metrics, and latency under load.
- **Out-of-Scope:** Full enterprise IAM federation, SMS/email OTP delivery pipelines, hardware HSM procurement, or production multi-region deployment beyond the controlled evaluation environment.

## 2. Functional Requirements
- **FR-1 (Account Registration & Password Auth):** Users can register and sign in using identifiers and passwords hashed with **Argon2id**.
- **FR-2 (TOTP Enrollment & Verification):** Authenticated users can enroll a TOTP authenticator (via encrypted secret at rest) and verify 6-digit time-based codes with replay protection.
- **FR-3 (WebAuthn / FIDO2 Enrollment & Verification):** Users can register and authenticate with WebAuthn credentials bound to `rpId` and `origin`, with `signCount` verification.
- **FR-4 (Account Recovery):** Users who lose their MFA authenticator can recover access using a verified primary credential plus a **single-use recovery code**, followed by mandatory MFA re-enrollment and audit logging.
- **FR-5 (Rate Limiting & Audit Logging):** The system enforces rate limits on login, MFA verification, and recovery endpoints, recording security events in an audit log.

## 3. Non-Functional Requirements & Target KPIs
- **NFR-1 (Performance / Latency):** Login and authentication flows achieve $p_{95} \le 1\text{s}$ under a load of **50 concurrent virtual users**.
- **NFR-2 (Security & Secrets Hygiene):** Zero secrets or real credentials stored in source code or version control; sensitive keys loaded from environment variables (`.env`) with `.gitignore` enforced.
- **NFR-3 (Usability):** Arabic-language user interface supporting clear enrollment, authentication, and recovery flows.