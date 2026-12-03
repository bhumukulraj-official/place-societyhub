# ADR-004 — Versioned dues, duplicate-safe manual receipts and scoped workflows

- **Status:** Accepted
- **Context:** Rates can change, UPI references can be entered twice, and complaints/visitor entries can be edited concurrently.
- **Decision:** Generate dues only from an approved rate-card version with unique unit/period/rate constraints. Record UPI/manual receipts with a unique society + payment reference and explicit allocation/reconciliation status; reversals are new ledger events, not deletions. Use version guards and append-only events for complaint assignment/resolution and visitor entry/exit. No payment verification or gate hardware call occurs.
- **Consequences:** Financial and operational history is consistent and auditable. The client/accountant must close rate/receipt rules. Automated payment verification, accounting sync or hardware integration requires new scope and an integration ADR.
