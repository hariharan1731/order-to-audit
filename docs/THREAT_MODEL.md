# Threat model

Scope: the web application and its PostgreSQL database as shipped in this repository, run with Docker Compose behind
a reverse proxy that terminates HTTPS. This is a student project, not a hosted service.

## Assets
Ledger integrity (stock, invoices, payments), the audit log, customer details, user accounts.

## Trust boundaries

```mermaid
flowchart LR
  U[Browser] -- HTTPS via reverse proxy --> APP[Spring Boot app]
  APP -- JDBC, private network --> DB[(PostgreSQL)]
  subgraph Server
    APP
    DB
  end
```

## STRIDE review

| Threat | Example | Control in this codebase | Status |
|---|---|---|---|
| Spoofing | Guessing a password | Form login, BCrypt hashes, 8–72 char rule with a letter and a digit | Partial: **no login throttling or lockout** |
| Tampering | Editing a past stock movement or audit row | DB triggers reject UPDATE/DELETE; corrections are reversal rows; CSRF tokens on every POST | Mitigated |
| Tampering | Replaying an order or payment form | One-time request id with a unique column | Mitigated |
| Repudiation | "I never approved that" | Audit row with the acting user, written in the same transaction | Mitigated |
| Information disclosure | Stack traces, other roles' data | Plain error pages; role-based URL rules; accountant is read-only on stock | Mitigated |
| Denial of service | Flooding login or report exports | None in the app | **Open**: rely on the reverse proxy |
| Elevation of privilege | Salesman opening `/admin` | First-match URL rules ending in "deny unless logged in", tested per role with MockMvc | Mitigated |

## Known gaps
1. No rate limiting or account lockout on login.
2. Seeding demo users (`APP_SEED_ENABLED=true`) uses a published password. It must be off in real use.
3. No multi-factor authentication.
4. HTTPS depends on the reverse proxy; the app itself serves plain HTTP.
5. Database credentials come from environment variables; there is no secrets manager.
