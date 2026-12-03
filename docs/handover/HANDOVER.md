# Handover — SocietyHub

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹34,000 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for units/residents, dues/receipts, complaints and visitor entries |
| Live/staging application | Not deployed | HTTPS URL, admin/resident/gate access and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Private receipt/visitor export | Not configured | Export sample, directory/visitor access policy and retention |
| Providers and credentials | Not configured | Client-owned hosting/storage billing and rotated secrets; no payment/gate/accounting provider |
| Operational transfer | Not performed | Commands, backup owner, monitoring and incident runbook |
| Final client acceptance | Not recorded | Named society admin/accountant signatory and approval date |

## Product-specific artifacts to verify

- One society/up to 200 units with resident roles/provisioning and protected directory visibility.
- Approved fixed rate card/unit categories/billing periods/due dates and due generation.
- UPI/manual receipts with numbering, reference uniqueness, duplicate/partial/over/under-payment handling and reconciliation.
- Complaint categories, assignment, statuses, reopen and resolution visibility.
- Manual visitor fields/entry/exit/edit rights/retention/gate access; no gate hardware or face recognition.
- Permission evidence: resident/gate/worker cannot access other units, directory, receipts or complaints beyond approved rights.

## Open integration/compliance gates

- SH-01: society/unit/resident roles, provisioning and directory visibility — Client society admin — **Open — blocker**.
- SH-02: fixed rate card, unit categories, billing periods, due dates and approval — Client society admin + accountant — **Open — blocker**.
- SH-03: receipt numbering, UPI/manual reference uniqueness, duplicate/partial/over/under-payment and reconciliation — Client society admin + accountant — **Open — blocker**.
- SH-04: complaint categories, assignment, statuses, reopen and resolution visibility — Client society admin — **Open — blocker**.
- SH-05: visitor fields, entry/exit edit rights, retention and gate access — Client society admin — **Open — blocker**.
- SH-06: resident directory protection, representative units/receipts/visitors and acceptance signatory — Client owner — **Open — blocker**.
- SH-07: tax, revisions, warranty/support/cancellation and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, redacted `.env.example`, migrations, rate/receipt/complaint/visitor rule versions, synthetic fixtures, receipt/visitor samples and known limitations. Invite the client to its own hosting/storage rather than emailing passwords. Rotate temporary secrets and remove developer access only after the client verifies dues/receipts, complaints, visitors and restore. Confirm unit/resident/due/receipt/complaint/visitor/directory export, retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, fixture IDs, rate/receipt/complaint/visitor rule versions, hand-check results, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed SocietyHub one-society manual-ledger/visitor pilot**. Do not call it built, payment-verified, gate-integrated or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed resident/payment/visitor data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm roles/directory/rate/receipt/complaint/visitor rules, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
