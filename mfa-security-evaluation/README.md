# Hardened Multi-Factor Authentication (MFA) Prototype — TOTP & WebAuthn

Graduation project evaluating a hardened MFA framework supporting **Password-only baseline**, **Password + TOTP (RFC 6238)**, and **Password + WebAuthn (FIDO2)** across security resilience, usability (Arabic UI), and performance ($p_{95} \le 1\text{s}$ at **50 concurrent virtual users**).

> **Security & Workflow Policy:** Zero secrets or real credentials in the repository (`.gitignore` + `.env.example` with empty values). No implementation code is written prior to design package review.

## Design Package Index (`docs/` & `ux/`)
- [Software Requirements Specification (SRS)](docs/SRS.md)
- [Threat Model (6 Core Attacks & Mitigations)](docs/Threat_Model.md)
- [System Architecture](docs/Architecture.md)
- [Sequence Diagrams (5 Flows + Recovery Path)](docs/Sequence_Diagrams.md)
- [Database Schema](docs/Database_Schema.md)
- [API Specification](docs/API_Spec.md)
- [Risk Register](docs/Risk_Register.md)
- [ADR-001: Tech Stack & Security Decisions](docs/ADR-001.md)
- Arabic UI Mockups & Wireframes: `ux/`

## Role Distribution
- **Security & Architecture Lead:** Threat modeling, Argon2id/TOTP/WebAuthn security controls, recovery flow integrity, and secrets hygiene.
- **Backend & Database Lead:** Node.js/Express API implementation, database schema/migrations, rate limiting, and audit logging.
- **Frontend & Usability Lead:** Arabic UI screens (login, TOTP/WebAuthn enrollment, recovery flow) and usability evaluation protocols.
- **Evaluation, Performance & Documentation Lead:** Load testing (50 concurrent virtual users, $p_{95} \le 1\text{s}$), security test cases, proposal alignment, and technical documentation.

## 14-Week Project Gantt Chart

```mermaid
gantt
    title 14-Week Graduation Project Schedule (Hardened MFA Prototype)
    dateFormat  YYYY-MM-DD
    axisFormat  W%W

    section Phase 1: Proposal & Design Package
    Proposal v1.0 & 12-Part Design Package :a1, 2026-11-23, 7d

    section Phase 2: Core Auth & Database
    DB Schema, Argon2id Auth & Session Layer :a2, after a1, 14d

    section Phase 3: TOTP & WebAuthn MFA
    TOTP Enrollment/Verify & Recovery Codes :a3, after a2, 14d
    WebAuthn (FIDO2) Register & Assertion :a4, after a2, 14d

    section Phase 4: Arabic UI & Hardening
    Arabic Frontend UI & Rate Limiting/Audit :a5, after a3, 14d

    section Phase 5: Evaluation & Final Report
    Security, Usability & 50-VU Load (p95<=1s) :a6, after a5, 21d
    Final Thesis, Demo & Defense Prep :a7, after a6, 28d