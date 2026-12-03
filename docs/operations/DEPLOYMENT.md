# Deployment, integrations and operations — SocietyHub

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, database, private document/export storage or production URL exists yet. Runtime: one Next.js full-stack modular application with PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS, one PostgreSQL database and private receipt/export/visitor storage as approved.
- Client society admin/accountant supplies society/unit/resident roles/provisioning/directory visibility (SH-01), fixed rate card/unit categories/billing periods/due dates/approval (SH-02), receipt numbering/UPI/manual reference uniqueness/duplicate/partial/over/under-payment/reconciliation (SH-03), complaint categories/assignment/statuses/reopen/resolution visibility (SH-04), visitor fields/entry/exit edit rights/retention/gate access (SH-05), directory protection, representative units/receipts/visitors and acceptance signatory.
- No gate hardware, face recognition, accounting suite, payment verification or multi-society account is required. The client pays hosting/storage directly.

## Provider-specific readiness

There is no live payment or gate provider. Before activation, verify society/unit/resident authorization, fixed-rate due generation, UPI/manual receipt uniqueness/reconciliation, complaint workflow and manual visitor entry/exit with synthetic data. Confirm payment verification is manual and no gate hardware/face recognition/accounting sync is claimed. Any future payment/gate/accounting integration needs a new ADR, integration contract and scope/price decision.

## Environment separation

Use separate synthetic development, staging and production societies, databases and storage prefixes. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and admin/resident/gate sessions.
- `SOCIETY_LIMIT=1`, `UNIT_LIMIT=200`, `ROLE_PERMISSION_MATRIX`, `DIRECTORY_VISIBILITY_RULE` — approved topology/access.
- `RATE_CARD_VERSION`, `UNIT_CATEGORIES`, `BILLING_PERIOD_RULE`, `DUE_DATE_RULE`, `RATE_APPROVER` — dues configuration.
- `RECEIPT_NUMBER_PREFIX`, `UPI_MANUAL_REFERENCE_RULE`, `PAYMENT_DUPLICATE_RULE`, `PARTIAL_OVER_UNDER_RULE`, `RECONCILIATION_RULE` — receipt/ledger behavior.
- `COMPLAINT_CATEGORIES`, `COMPLAINT_ASSIGNMENT_RULE`, `COMPLAINT_STATUSES`, `COMPLAINT_REOPEN_RULE`, `RESOLUTION_VISIBILITY` — complaint workflow.
- `VISITOR_FIELDS`, `VISITOR_ENTRY_EXIT_RULE`, `GATE_ACCESS_POLICY`, `VISITOR_RETENTION_DAYS` — visitor/gate behavior.
- `RECEIPT_EXPORT_FIELDS`, `EXPORT_STORAGE_DIR` or `EXPORT_BUCKET`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — private export, retention and sanitized logging.

Never commit resident directory/contact data, payment references, visitor records, credentials or session secrets. Use synthetic units/residents/visitors until production retention/access is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private receipt/export/visitor storage as approved. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network, database and storage access.
3. Deploy staging with `npm run start` behind HTTPS. Run F1–F4 smoke and failure cases: cross-unit/directory access, unapproved rate/due, duplicate/partial/over/under payment, complaint permission/reopen and visitor retention/gate access.
4. Verify one society/200 units, approved fixed-rate dues, manual UPI/receipt/reconciliation with duplicate reference rejection, complaint assignment/status/resolution and manual visitor entry/exit. Confirm no payment verification, gate hardware/face recognition or accounting sync occurs.
5. Deploy production only after client approval. Record version, migration, rate/receipt/complaint/visitor rule versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client society admin/technical contact owns database/receipt/visitor backups and resident/payment/visitor retention. Proposed baseline until SH-05/SH-06 close: daily encrypted PostgreSQL and private-export backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Unit/resident/due/receipt/complaint/visitor/directory retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe due generation errors, receipt/reconciliation mismatches, complaint assignment/status errors, visitor access/retention jobs, directory access attempts, database health and backup age. Alert through one client-approved channel without resident/payment/visitor payloads or secrets. No external per-transaction provider cost exists; hosting/storage spend remains under the client-approved cap.

## Minimal incident runbook

- **Incorrect dues/receipts:** pause due/receipt actions, preserve rate/receipt/reconciliation evidence, obtain admin/accountant correction and identify affected units; never silently alter issued receipts.
- **Resident/visitor/directory exposure:** revoke affected sessions/exports, stop public sharing, preserve sanitized evidence and notify the society admin under the approved response process.
- **Complaint/visitor workflow incident:** pause affected mutations, preserve assignment/status/entry evidence, correct the rule and reconcile impacted records with the admin/gate.
- **Bad deploy/migration:** stop writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
