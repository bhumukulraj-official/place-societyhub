# Testing and acceptance — SocietyHub

Status: **cases defined; execution not yet recorded**. Use synthetic society, units, residents, rates, receipts, complaints and visitors. Every case needs fixture, environment, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| SH-F1-P / SH-F1-F | Society/units/residents | **Pass:** admin creates one society and up to 200 units with unique numbers and scoped resident roles. | **Fail:** duplicate unit, the 201st active unit or invalid role leaves the roster unchanged; resident/gate/anonymous cannot manage or read other units; cross-society access is denied. |
| SH-F2-P / SH-F2-F | Fixed-rate dues | **Pass:** an approved rate card generates one correct due per unit/period with rate version and due date. | **Fail:** missing rate, duplicate period or stale approval leaves dues ungenerated; resident/gate/worker cannot approve rates or alter dues; cross-society access is denied. |
| SH-F3-P / SH-F3-F | Receipts/reconciliation | **Pass:** admin records a valid UPI/manual receipt, allocates it to the correct due and reconciles with audit. | **Fail:** duplicate payment reference, invalid amount/due or stale reconciliation leaves the ledger unchanged; partial/over/under-payment follows SH-03 and never silently marks paid; resident/gate/worker cannot record/reconcile or read others. |
| SH-F4-P / SH-F4-F | Complaints/visitors | **Pass:** a resident submits a complaint, admin assigns/resolves with history, and gate records visitor entry/exit with timestamps. | **Fail:** invalid assignee/status/visitor fields or stale version leaves prior state unchanged; resident cannot see others' complaints/visitor logs; gate cannot access dues/complaints/directory; anonymous is denied. |

## Role, ledger and workflow checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including overdue, partial payment, reversal, complaint reopen and visitor exit.
- Test admin versus resident versus gate on direct IDs, directory fields, receipts, complaints and visitor logs.
- Hand-calculate dues/receipts for fixed rates and verify duplicate references, partial/over/under-payment and reversal history.
- Test concurrent complaint assignment and visitor edits; stale versions cannot overwrite silently.

## Security and operational checks

- Resident sees only own unit/dues/receipts/complaints; gate sees only approved visitor functions; worker cannot approve/reconcile/resolve; anonymous is denied.
- Payment references, resident contacts and visitor data are absent from logs/public pages; retention and directory protection are verified.
- Staging smoke, backup restore and one representative unit/due/receipt/complaint/visitor verification are recorded before M3.

## Release gate / evidence register

No unresolved critical/high security, cross-unit access, ledger-integrity, privacy or data-loss defect is accepted. The society admin/accountant approves F1–F4, roles/rates/receipts/complaints/visitor rules and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, result, timestamp and reviewer |
| Dues/receipt evidence | Rate/period/version, payment reference, allocation/reconciliation and expected vs actual |
| Complaint/visitor evidence | Assignment/status/history, gate entry/exit and access result |
| Handover | Accepted limitations, retention owner and client signatory |
