# Product requirements — SocietyHub

Status: proposed for client confirmation. Budget envelope: ₹34,000. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need and payer

Residential societies manage maintenance dues, receipts, complaints and visitor registers across spreadsheets and paper. The buyer is one society committee/admin; the buyer pays the studio **₹34,000** and pays hosting directly. Today the admin calculates fixed-rate dues, records UPI/manual payments in a ledger, assigns complaints in chat and the gate writes visitor entries in a register. The job is to manage one society/up to 200 units, generate fixed-rate dues, record/reconcile receipts, track complaints and keep manual visitor entries. The buyer can show unit-level dues/receipts, complaint status and a controlled gate log without an accounting suite.

## Users and intended result

- **Society admin/committee:** manages units/residents/rates, generates dues, records/reconciles receipts, assigns/resolves complaints and views visitor logs/directory under policy.
- **Resident:** views own unit dues/receipts/complaints and submits complaints; cannot view other units, reconcile payments or access the full visitor directory.
- **Gate operator:** creates/updates manual visitor entries and views the active visitor list; cannot access dues, receipts, complaints or the resident directory beyond approved fields.
- **Worker/service:** computes dues projections and reconciliation candidates; cannot approve rates, reconcile or resolve complaints.
- **Anonymous/public:** no access. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Manage one society with up to 200 units, unique unit numbers and scoped resident roles.
2. **F2:** Generate fixed-rate maintenance dues from approved rate versions with one due per unit/period.
3. **F3:** Record UPI/manual receipts and reconciliation with unique payment references, allocation rules and reversal history.
4. **F4:** Track complaints through assignment/resolution and manual visitor entry/exit with role-scoped access and retention.

## Main user journey

The admin creates units/residents and approves the rate card. Dues are generated and issued. The admin records UPI/manual receipts, allocates and reconciles them. Residents submit complaints and the admin assigns/resolves them. Gate operators record visitor entry/exit. No payment verification, gate hardware or face recognition occurs.

Domain lifecycle proposal: dues `bill_draft → issued → paid_or_overdue`; complaint `complaint_open → assigned → resolved`; visitor `entered → exited`.

## Acceptance and success evidence

- Demonstrate F1–F4 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove the 200-unit boundary, role/unit isolation, rate/due calculations, duplicate payment references, partial/over/under-payment and reversal history.
- Prove residents cannot see other units, gate cannot access financial/complaint data and visitor retention/directory protection holds.
- No gate hardware, visitor face recognition, accounting suite, multi-society SaaS or automated payment verification claim. Agree numeric targets using representative units/receipts before acceptance.

## Dependencies and launch constraints

- The client supplies resident/admin/gate roles, rate approval, receipt/duplicate/reconciliation rules, complaint assignment/statuses, visitor retention/access and directory protection (`PILOT_SPEC.md` §3).
- One society, up to 200 units, one approved rate card, manual UPI/payment recording, one complaint workflow and one production environment.
- No gate hardware, visitor face recognition, accounting suite, multi-society SaaS or automated payment verification.

## Non-functional baseline

Use HTTPS, server-side secrets, least-privileged admin/resident/gate access, integer minor-unit money, version guards, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable resident/gate screens. Baseline workload is one society/200 units, not a multi-society platform. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. SH-01 through SH-06 are unresolved build/acceptance blockers; SH-07 is a commercial gate.
