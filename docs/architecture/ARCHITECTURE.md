# Architecture — SocietyHub

Status: proposed minimal design for the ₹34,000 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Decision records are in `adr/`.

## Deployment shape and modules

**One Next.js full-stack modular application.** Modules: society/unit/resident/role → approved rate card/due generation → UPI/manual receipt/reconciliation ledger → complaint assignment/resolution → manual visitor entry/exit → audit/retention. Every mutation passes server-side validation and society/unit/role authorization. No gate hardware, face recognition, accounting suite, payment verification or multi-society module exists.

Data flow: approved rate card → unit/period due → manual receipt/reference/allocation → reconciliation. Resident complaint → admin assignment/resolution. Gate visitor entry → exit. All workflows are synchronous with version guards and append-only history where required. No external provider call occurs.

## Conceptual data model and access

- `Society(id,name,status)` and `Unit(id,societyId,unitNumber,block,category,status)` — Admin read/write; Resident read own; Gate read approved unit label only. Unique society + unit number; maximum 200 active units.
- `Resident(id,societyId,unitId,name,contactRef,role,status)` — Admin read/write; Resident read/update own permitted fields; Gate read only approved active visitor fields.
- `RateCard(id,societyId,version,rates,status,approvedBy,effectivePeriod)` — Admin read/write/approve; Worker read.
- `Due(id,unitId,period,rateVersion,amountMinor,currency,status,dueDate)` — Admin read/generate/issue; Resident read own; Worker calculate. Unique unit + period + rate version.
- `Receipt(id,societyId,unitId,dueId,amountMinor,currency,paymentReference,receivedAt,status,createdBy)` — Admin read/write; Resident read own; Worker read. Unique society + payment reference.
- `Reconciliation(id,receiptId,dueId,allocatedMinor,status,actor,reason,createdAt)` — Admin read/write; Resident read own outcome; Worker read.
- `Complaint(id,societyId,unitId,residentId,category,description,status,assignee,version)` — Admin read/assign/resolve; Resident read/create own; Gate no access; Worker read.
- `VisitorEntry(id,societyId,unitId,visitorName,contactRef,purpose,status,enteredAt,exitedAt,gateOperator,version)` — Admin/Gate read/write within scope; Resident read own unit if approved; Worker read.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Admin read; service append. Redact contacts/payment/visitor fields.

All entities carry stable IDs, society scope and created/updated timestamps. Money is integer minor units with currency. Dues/receipts/complaints/visitor edits have uniqueness/version/audit guards. Exact constraints/retention are implemented after SH-01 to SH-06 close.

## State flow and invariants

Dues: `bill_draft → issued → paid_or_overdue`; complaint: `complaint_open → assigned → resolved`; visitor: `entered → exited`

- Rate approval/generation creates `bill_draft`; admin issue moves `bill_draft → issued`; due date passes without full allocation → `paid_or_overdue` with `overdue`.
- Full approved receipt allocation moves `issued/overdue → paid_or_overdue` with `paid`; partial/over/under allocation follows SH-03 and never silently marks paid.
- Receipt reversal/reconciliation creates a new ledger event and preserves the original receipt; duplicate payment references are rejected.
- Complaint submission creates `complaint_open`; admin assignment: `complaint_open → assigned`; resolution: `assigned → resolved` with note; reopen requires reason and history.
- Visitor entry creates `entered`; gate records exit as `exited`; edits are audited and retention follows SH-05. No face recognition or hardware event occurs.

Reject invalid transitions and stale versions. A failed save/reconciliation leaves the prior state unchanged and visible for retry.

## Security and privacy model

- Single-society scope. Every unit, resident, due, receipt, complaint and visitor query checks society and unit/role scope; anonymous access is denied.
- Use one maintained auth mechanism with secure sessions. Admins manage; residents access own unit/complaints; gate accesses only approved visitor functions; worker cannot approve rates, reconcile or resolve.
- Validate rates/periods, payment references/amounts/allocations, complaint statuses and visitor fields; parameterize database access.
- Record audit for rates, dues, receipts/reconciliation, complaints, visitor entries and denied attempts. Keep contacts/payment/visitor data out of logs/public pages.
- Use synthetic society data until production approval. Agree retention/backup, directory protection and offboarding before live residents/visitors.

## Product-specific safety / design decisions

- One society and at most 200 active units; no multi-society SaaS claim.
- Dues use only approved fixed rate versions; receipts are manual UPI/manual records, not verified payments.
- Duplicate payment references are rejected and reversals preserve ledger history.
- Gate access is limited to visitor functions; resident directory and visitor data are protected/retained under policy.

These decisions are recorded with Status, Context, Decision and Consequences in `adr/`.
