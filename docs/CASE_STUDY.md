# Case study: an order trail that can be audited

## The problem
A small food manufacturer buys raw material, makes Murukku, sells it to retailers and distributors, and gets paid. The
owner needs one trail from purchase to payment where the numbers reconcile and nothing can be quietly changed. The
internship brief gave an exact benchmark (opening stock, one purchase, one production run, two customers in two
states, one part payment) with expected results.

## The approach
**Record events, never overwrite them.** Stock movements, audit entries, credit notes and payment reversals are
append-only rows. Current values (stock on hand, outstanding, average cost) are derived from them. A database trigger
rejects `UPDATE` and `DELETE` on the ledgers, so a bug in Java cannot rewrite history.

```mermaid
flowchart LR
  P[Purchase] --> L[(stock_movement ledger)]
  R[Production run] -->|issue raw, add packets| L
  O[Order] --> A{Admin approval:<br/>available stock?}
  A -->|yes| I[Invoice: gapless number, GST split]
  I --> D[Dispatch] --> L
  I --> Pay[Payment / reversal]
  P & R & A & I & D & Pay --> AU[(audit_log, same transaction)]
```

## Hard parts and how they were solved

| Challenge | What could go wrong | Solution | Proof |
|---|---|---|---|
| Money arithmetic | Float drift in GST and costing | Integer paise everywhere; rates as paise per base unit with 4 decimals | `NoFloatingPointGuardTest` fails the build if `float`/`double` appear in money code |
| Two dispatches race for the last packets | Negative stock | `SELECT … FOR UPDATE` on the stock balance row inside the dispatch transaction | Integration tests on real PostgreSQL |
| Gapless invoice numbers | Tax rule broken by gaps or duplicates | Locked per-financial-year sequence row (`INV/2026-27/0001`) | Concurrency and numbering tests |
| Double tap on a weak phone network | Two orders or two payments | One-time request id per form, backed by a unique column | Idempotency tests |
| Correcting a mistake | Editing history destroys the audit trail | Reversal rows: credit notes for invoices, reversals for payments and runs | Trigger and reversal tests |
| An action fails halfway | Audit row without the business change, or the reverse | Audit writes use `Propagation.MANDATORY`, so they share the business transaction | Rollback tests |
| GST across states | Wrong tax heads | Tamil Nadu customer: CGST + SGST; any other state: IGST | Retailer A (TN) and Distributor B (Karnataka) benchmark tests |

## Trade-offs I accepted

| Choice | Gain | Cost |
|---|---|---|
| Weighted-average cost, not FIFO | Matches mixed flour bins; simple to verify | Not batch-exact |
| Server-rendered Thymeleaf, not a SPA | Works on a cheap phone, no app install, less attack surface | Less interactive UI |
| Strong DB constraints and triggers | Ledger stays correct even if Java has a bug | Logic lives in two places |
| Locked invoice sequence row | Gapless numbers | Invoice creation is serialised (fine at this scale) |

## Results (measured 13 Dec 2026)

| Measure | Result |
|---|---|
| Benchmark figures | All match the brief exactly, e.g. cost per packet Rs 31.14, margin 37.71%, Retailer A total Rs 7,875, outstanding Rs 3,875 ([full working](BENCHMARK.md)) |
| Automated tests | **593 pass, 0 fail**, including 17 real-browser tests (Chromium, WebKit and Firefox) |
| Line coverage (JaCoCo) | **94.5%** overall; services 94.9%, reports 97.9%, domain 91.0% |
| Branch coverage | **83.7%** overall |
| Size | ~10,500 lines of production code, ~10,900 lines of test code |
| Setup | One command: `docker compose up --build` |

## What I would do next
Login throttling, batch and expiry tracking (FEFO), and a load test of the dispatch and invoice paths. See the
[threat model](THREAT_MODEL.md) for the security gaps.
