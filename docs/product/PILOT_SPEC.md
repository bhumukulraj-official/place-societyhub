# Pilot specification — SocietyHub

Status: **Proposed for client confirmation**. Price: **₹34,000**. Buyer: one residential society / apartment association. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need, payer and current workflow

Residential societies manage maintenance dues, receipts, complaints and visitor registers across spreadsheets and paper. The buyer is one society committee/admin; the buyer pays the studio **₹34,000** and pays hosting directly. Today the admin calculates fixed-rate dues, records UPI/manual payments in a ledger, assigns complaints in chat and the gate writes visitor entries in a register. The job is to manage one society/up to 200 units, generate fixed-rate dues, record/reconcile receipts, track complaints and keep manual visitor entries. The buyer can show unit-level dues/receipts, complaint status and a controlled gate log without an accounting suite. Success means F1–F4 pass, roles are scoped, receipts/reconciliation are duplicate-safe and visitor/directory access follows retention/privacy rules.

Current cost baseline to confirm before M1: units, receipts/complaints/visitor entries per month, admin/gate time and current register/software spend. No numeric collection, labour or security-outcome claim is made.

### Constraints and assumptions

One society, up to 200 units, one approved rate card, manual UPI/payment recording, one complaint workflow and one production environment. No gate hardware, visitor face recognition, accounting suite, multi-society SaaS or automated payment verification. The client supplies resident/admin/gate roles, rate approval, receipt/duplicate/reconciliation rules, complaint assignment/statuses, visitor retention/access and directory protection.

## 2. FRD-level behavior

### Roles and permissions

- **Society admin/committee:** manages units/residents/rates, generates dues, records/reconciles receipts, assigns/resolves complaints and views visitor logs/directory under policy.
- **Resident:** views own unit dues/receipts/complaints and submits complaints; cannot view other units, reconcile payments or access the full visitor directory.
- **Gate operator:** creates/updates manual visitor entries and views the active visitor list; cannot access dues, receipts, complaints or the resident directory beyond approved fields.
- **Worker/service:** computes dues projections and receipt reconciliation candidates; cannot approve rates, mark receipts reconciled or resolve complaints.
- **Anonymous/public:** no access to society, unit, resident, payment, complaint or visitor data.

### F1 — Manage one society and up to 200 units

- **Actor:** Society admin.
- **Input:** society profile, unit number/block, resident/owner/tenant contact and role assignment.
- **Output:** `Society` and up to 200 `Unit` records with scoped `Resident` memberships.
- **Validation:** required fields, unique unit number, maximum 200 active units and valid role/contact; directory access follows SH-06.
- **Empty state:** no units shows an empty roster and an add-unit action.
- **Error state:** duplicate unit, 201st active unit or invalid role leaves the prior roster unchanged and shows field errors.
- **Permission failure:** resident/gate/anonymous cannot manage units/residents or read other units; cross-society access is denied.

### F2 — Generate fixed-rate maintenance dues

- **Actor:** Admin approves rates/generates; worker computes.
- **Input:** approved rate card, unit/area or fixed category, billing period and due date.
- **Output:** `Due` in `bill_draft`/`issued` with rate version, amount and unit/period.
- **Validation:** one due per unit/period/rate version, approved rate, integer minor-unit money and rounding; no unapproved rate changes.
- **Empty state:** no units/rate card shows no dues and a configuration action.
- **Error state:** missing rate, duplicate period or stale approval leaves dues ungenerated and shows a retryable error.
- **Permission failure:** resident/gate/worker cannot approve rates or generate/alter dues; cross-society access is denied.

### F3 — Record UPI/manual receipts and reconciliation

- **Actor:** Admin records/reconciles; resident views own.
- **Input:** due/unit, amount, UPI/manual reference, received date, payer note and reconciliation status.
- **Output:** `Receipt` and `Reconciliation` with duplicate check, allocation and audit.
- **Validation:** positive amount/currency, unique society + payment reference under SH-03, valid due/unit and approved over/under-payment treatment; no payment verification API.
- **Empty state:** no receipts shows a true empty ledger and a record action.
- **Error state:** duplicate reference, invalid amount/due or stale reconciliation leaves the prior ledger unchanged and shows a retryable error.
- **Permission failure:** resident/gate/worker cannot record/reconcile or read other units; cross-society access is denied.

### F4 — Track complaints and manual visitor entries

- **Actor:** Resident submits complaint; admin assigns/updates; gate creates visitor entries.
- **Input:** complaint category/description/status/assignee; visitor name/contact/unit/purpose/entry-exit time.
- **Output:** `Complaint` in `complaint_open → assigned → resolved`; `VisitorEntry` with gate/operator/timestamps.
- **Validation:** required complaint/visitor fields, valid assignee/status, bounded text and visitor retention/access under SH-05.
- **Empty state:** no complaints/visitors shows the corresponding true empty list and permitted action.
- **Error state:** invalid assignee/status/visitor fields or stale version leaves the prior state unchanged and shows a retryable error.
- **Permission failure:** resident cannot view others' complaints or visitor logs; gate cannot access dues/complaints/directory; anonymous access is denied.

### State and action rules

Dues: `bill_draft → issued → paid_or_overdue`; complaint: `complaint_open → assigned → resolved`; visitor: `entered → exited`

- Rate approval and generation: creates `bill_draft`; admin issue moves `bill_draft → issued`; due date passes without full allocation → `paid_or_overdue` with `overdue`.
- Receipt allocation: full approved allocation moves `issued/overdue → paid_or_overdue` with `paid`; partial/over/under allocation follows SH-03 and never silently marks paid.
- Receipt reversal/reconciliation creates a new ledger event and preserves the original receipt; duplicate payment references are rejected.
- Complaint submission creates `complaint_open`; admin assignment: `complaint_open → assigned`; resolution: `assigned → resolved` with note; reopen requires reason and history.
- Visitor entry creates `entered`; gate records exit as `exited`; edits are audited and retention follows SH-05. No face recognition or hardware event occurs.

## 3. Open decisions

| ID | Decision | Owner | Status | Due gate / build impact |
|---|---|---|---|---|
| SH-01 | Society/unit/resident roles, provisioning and directory visibility | Client society admin | **Open — blocker** | M1; blocks F1 |
| SH-02 | Fixed rate card, unit categories, billing periods, due dates and approval | Client society admin + accountant | **Open — blocker** | M1; blocks F2 |
| SH-03 | Receipt numbering, UPI/manual reference uniqueness, duplicate/partial/over/under-payment and reconciliation | Client society admin + accountant | **Open — blocker** | M1; blocks F3 |
| SH-04 | Complaint categories, assignment, statuses, reopen and resolution visibility | Client society admin | **Open — blocker** | M2; blocks F4 |
| SH-05 | Visitor fields, entry/exit edit rights, retention and gate access | Client society admin | **Open — blocker** | M2; blocks F4 |
| SH-06 | Resident directory protection, representative units/receipts/visitors and acceptance signatory | Client owner | **Open — blocker** | M2/M3; blocks acceptance |
| SH-07 | Tax treatment, revisions, warranty/support/cancellation/IP | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved roles, rates, receipts, complaints, visitor and acceptance-owner items must be closed before a development prompt is treated as build-ready.
