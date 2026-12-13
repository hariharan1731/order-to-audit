# Changelog

This project follows [Semantic Versioning](https://semver.org) and [Keep a Changelog](https://keepachangelog.com).

## [1.0.0] - 2026-12-13
First tagged release of the internship submission.

### Added
- Full purchase → production → order → approval → invoice → dispatch → payment → audit trail for the official benchmark.
- Five roles with deny-by-default URL rules.
- Append-only stock ledger, audit log, credit notes and payment reversals, enforced by database triggers.
- Gapless invoice and credit-note numbering per financial year; CGST/SGST or IGST by customer state.
- Reports in HTML, CSV, Excel and PDF; owner dashboard.
- One-command Docker Compose setup and a scripted demo recording.
- Case study, threat model and contributor docs.

### Fixed
- Duplicate and bounced payments (payment reversal, request id), audit gaps and error pages (PRs #1–#3).
