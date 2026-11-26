# System Architecture — Hardened MFA Prototype

## 1. High-Level Architecture Diagram
```mermaid
flowchart LR
    subgraph Client["Client Layer (Arabic Web UI + WebAuthn API)"]
        UI["HTML/CSS/JS Frontend"]
        Authn["Authenticator (Passkey / TOTP App)"]
    end

    subgraph Server["Application Layer (Node.js + Express)"]
        RL["Rate Limiter & Security Middleware"]
        AuthSvc["Auth & Session Service (Argon2id + Cookies)"]
        TotpSvc["TOTP Service (Encrypted Secret + Replay Guard)"]
        WebAuthnSvc["WebAuthn Service (rpId, origin, signCount)"]
        RecSvc["Recovery Service (Single-Use Codes + Re-Enroll)"]
        AuditSvc["Security Audit Logger"]
    end

    subgraph Storage["Data & Config Layer"]
        DB[("Database (PostgreSQL / Local SQLite)")]
        Env[("Environment Variables (.env)")]
    end

    UI <--> Authn
    UI <-->|"HTTPS / JSON"| RL
    RL --> AuthSvc
    AuthSvc --> TotpSvc
    AuthSvc --> WebAuthnSvc
    AuthSvc --> RecSvc
    AuthSvc --> AuditSvc
    AuthSvc <--> DB
    TotpSvc <--> DB
    WebAuthnSvc <--> DB
    RecSvc <--> DB
    AuditSvc --> DB
    Server -.->|"Secrets & Config"| Env