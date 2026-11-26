# Sequence Diagrams — Hardened MFA Prototype (TOTP & WebAuthn)

## 1. TOTP Enrollment Flow
```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Browser as Web UI (Arabic)
    participant API as Auth API (Node.js/Express)
    participant DB as Database

    User->>Browser: Request TOTP setup
    Browser->>API: POST /api/mfa/totp/enroll (Authenticated Session)
    API->>API: Generate random base32 secret & otpauth URI
    API->>API: Encrypt secret using TOTP_ENCRYPTION_KEY (env)
    API->>DB: Store encrypted TOTP secret (pending verification)
    API-->>Browser: Return QR / otpauth URI + one-time recovery codes
    User->>Browser: Enter 6-digit TOTP code from authenticator app
    Browser->>API: POST /api/mfa/totp/verify-enroll { code }
    API->>DB: Fetch & decrypt TOTP secret
    API->>API: Verify TOTP code (time window + replay check)
    API->>DB: Mark TOTP enabled & store hashed single-use recovery codes
    API-->>Browser: 200 OK (TOTP active)