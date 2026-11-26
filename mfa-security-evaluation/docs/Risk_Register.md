# Risk Register — Hardened MFA Prototype

| Risk ID | Risk Description | Likelihood | Impact | Mitigation / Contingency Plan |
|---|---|---|---|---|
| R-01 | Accidental commit of `.env` or secret keys into Git | Medium | High | Keep `.gitignore` active before any commit, use `.env.example` with empty values, and run a secret scan before pushing. |
| R-02 | Argon2id cost parameters push login latency above $p_{95} \le 1\text{s}$ at 50 concurrent users | Medium | Medium | Benchmark Argon2id parameters during load testing and tune memory/iterations while maintaining strong security margins. |
| R-03 | WebAuthn browser/authenticator compatibility issues during lab testing | Medium | Medium | Test across supported browsers/authenticators early and document clear setup instructions for evaluators. |
| R-04 | Account recovery flow weakened or abused during testing/demo | Low | High | Enforce password re-verification, strict rate limiting, single-use recovery codes, mandatory re-enrollment, and audit logging. |
| R-05 | Schedule slippage across the 14-week graduation project timeline | Medium | Medium | Lock the design package first, build modular milestones, and keep scope strictly aligned with In-Scope items. |