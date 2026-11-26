# Threat Model — Hardened MFA Prototype (TOTP & WebAuthn)

## 1. Assets
- User credentials (Argon2id password hashes).
- TOTP shared secrets (encrypted at rest using a key from environment variables, never stored in plaintext or source code).
- Single-use account recovery codes (hashed at rest; invalidated immediately upon use).
- WebAuthn public keys, credential IDs, and signature counters.
- Session tokens / authentication cookies and security audit logs.

## 2. Attacker Model
- Remote unauthenticated or partially authenticated attacker (e.g., credential stuffing, phishing/AiTM relay, brute-force/rate-limit bypass, replay/cloned authenticator, session hijacking, or abusive recovery attempts).
- Insider/repo observer inspecting source code and version history (must find zero hardcoded secrets or real credentials).

## 3. Six Core Attacks & Written Mitigations

| # | Attack Vector | Threat Description | Engineered Mitigation |
|---|---|---|---|
| 1 | **Phishing / Adversary-in-the-Middle (AiTM)** | Attacker lures victim to a lookalike domain to capture passwords or real-time TOTP codes. | Enforce **WebAuthn (FIDO2)** origin-bound cryptographic challenge-response (`rpId` + `origin` verification) and clear UI warnings/indicators. |
| 2 | **Online Brute-Force & Credential Stuffing** | Automated high-rate guessing of passwords, TOTP 6-digit codes, or recovery codes. | Apply per-account and per-IP **rate limiting**, progressive backoff/lockout after repeated failures, and **Argon2id** password hashing. |
| 3 | **Replay Attack & Cloned Authenticator** | Reusing captured OTP/auth payloads or using a cloned authenticator/stale counter. | Enforce TOTP time-step window with single-use replay prevention, verify WebAuthn `signCount` monotonic progression, and mark recovery codes as single-use (`used_at`). |
| 4 | **Session Hijacking & Token Theft** | Stealing session identifiers via XSS or insecure cookie handling. | Issue server-managed/signed session tokens with `HttpOnly`, `Secure` (in HTTPS), and `SameSite` flags, plus explicit session invalidation on logout/password reset. |
| 5 | **Account Recovery Abuse / Bypass** | Attacker exploits weak recovery flows to bypass MFA or lock out legitimate users. | Require verified primary authentication + **single-use recovery codes** (or verified step-up recovery), rate-limit recovery attempts, and log all recovery events in audit logs. |
| 6 | **Secrets Exposure in Repository / Config** | Leaking API keys, encryption keys, or DB credentials via committed `.env` or config files. | Enforce `.gitignore` excluding `.env` and local DB files, store secrets strictly in environment variables (`.env.example` only holds empty keys), and scan commits for secrets. |