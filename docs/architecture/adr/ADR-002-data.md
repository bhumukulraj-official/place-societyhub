# ADR-002 — PostgreSQL with unit-scoped ledgers and audit

- **Status:** Accepted
- **Context:** Dues and receipts must be reproducible per unit/period, duplicate UPI references must be rejected, and complaints/visitor entries need scoped history.
- **Decision:** Use PostgreSQL for `Society`, `Unit`, `Resident`, `RateCard`, `Due`, `Receipt`, `Reconciliation`, `Complaint`, `VisitorEntry` and `AuditEntry`. Enforce the 200-unit limit, unique society + unit number, unique unit + billing period + rate version due, and unique society + payment reference. Store money as integer minor units and ledger/complaint/visitor events append-only where appropriate.
- **Consequences:** Dues/receipts and operational history are auditable. The client must approve retention and reconciliation rules. Exact constraints/indexes are set after SH-01 to SH-06 close.
