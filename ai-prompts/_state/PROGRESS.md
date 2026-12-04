# PROGRESS — SocietyHub

Build agents update this file at the end of every stage. Status values: `NOT STARTED`, `IN PROGRESS`, `DONE`, `BLOCKED (<reason>)`. Case status values: `NOT RUN`, `PASS (<evidence ref>)`, `FAIL`.

## Prompts

| Prompt | Stage | Status |
|---|---|---|
| 10-discovery-spec-lock | Start | NOT STARTED |
| 11-plan | Start | NOT STARTED |
| 12-scaffold | Start | NOT STARTED |
| 13-ci-guardrails | Start | NOT STARTED |
| 14-data-model | Start | NOT STARTED |
| 15-auth-permissions | Start | NOT STARTED |
| 16-cross-cutting-foundations | Start | NOT STARTED |
| 20-feature-F1 | Build | NOT STARTED |
| 21-feature-F2 | Build | NOT STARTED |
| 22-feature-F3 | Build | NOT STARTED |
| 23-feature-F4a-complaints | Build | NOT STARTED |
| 24-feature-F4b-visitors | Build | NOT STARTED |
| 33-files-and-storage | Build | NOT STARTED |
| 35-background-work | Build | NOT STARTED |
| 38-ui-states-and-a11y | Build | NOT STARTED |
| 39-privacy-consent-retention | Build | NOT STARTED |
| 50-unit-test-gap-pass | Test | NOT STARTED |
| 51-integration-tests | Test | NOT STARTED |
| 52-e2e-acceptance | Test | NOT STARTED |
| 53-negative-security-privacy-tests | Test | NOT STARTED |
| 54-concurrency-idempotency-resilience | Test | NOT STARTED |
| 55-test-evidence-register | Test | NOT STARTED |
| 56-accessibility-and-responsive-checks | Test | NOT STARTED |
| 57-performance-smoke | Test | NOT STARTED |
| 60-self-review-and-human-pass | Review | NOT STARTED |
| 61-security-review | Review | NOT STARTED |
| 62-independent-review | Review | NOT STARTED |
| 63-supply-chain-and-license-audit | Review | NOT STARTED |
| 70-deployment-staging | Ship | NOT STARTED |
| 71-backup-restore-runbook | Ship | NOT STARTED |
| 72-handover-docs | Ship | NOT STARTED |
| 73-release-gate-audit | Ship | NOT STARTED |
| 90-bugfix, 91-change-request, 92-resume-context, 93-dependency-update | Utility | on demand |

## Acceptance cases

`SH-F*` IDs are from `docs/engineering/TESTING_STRATEGY.md`. `X-…` IDs are suite-internal handles for the doc's role, ledger, workflow, security and operational check bullets, plus two standards checks.

| Case | Pass/fail meaning | Owning prompts | Levels | Status |
|---|---|---|---|---|
| SH-F1-P | Admin creates one society and up to 200 units, unique numbers, scoped resident roles | 20, 51, 52 | unit, integration, e2e | NOT RUN |
| SH-F1-F | Duplicate unit, 201st active unit, invalid role leave roster unchanged; resident/gate/anonymous cannot manage or read other units; cross-society denied | 20, 51, 53 | unit, integration | NOT RUN |
| SH-F2-P | Approved rate card yields one correct due per unit/period with rate version and due date | 21, 51, 52 | unit, integration, e2e | NOT RUN |
| SH-F2-F | Missing rate, duplicate period, stale approval leave dues ungenerated; resident/gate/worker cannot approve or alter; cross-society denied | 21, 51, 53 | unit, integration | NOT RUN |
| SH-F3-P | Valid UPI/manual receipt recorded, allocated to the right due, reconciled with audit | 22, 51, 52 | unit, integration, e2e | NOT RUN |
| SH-F3-F | Duplicate reference, invalid amount/due, stale reconciliation leave ledger unchanged; partial/over/under follows SH-03 and never silently marks paid; resident/gate/worker cannot record/reconcile/read others | 22, 51, 53, 54 | unit, integration | NOT RUN |
| SH-F4-P | Resident submits complaint, admin assigns/resolves with history, gate records visitor entry/exit with timestamps | 23, 24, 51, 52 | unit, integration, e2e | NOT RUN |
| SH-F4-F | Invalid assignee/status/visitor fields or stale version leave prior state; resident cannot see others' complaints/visitor logs; gate cannot access dues/complaints/directory; anonymous denied | 23, 24, 51, 53, 54 | unit, integration | NOT RUN |
| X-STATE | Every transition in PILOT_SPEC "State and action rules" incl. overdue, partial, reversal, reopen, visitor exit | 21, 22, 23, 24, 50 | unit | NOT RUN |
| X-ROLE | Admin vs resident vs gate on direct IDs, directory fields, receipts, complaints, visitor logs | 15, 53, 52 | integration, e2e | NOT RUN |
| X-CALC | Hand-calculated dues/receipts; duplicate refs; partial/over/under; reversal history | 21, 22, 50 | unit | NOT RUN |
| X-CONC | Concurrent complaint assignment and visitor edits cannot overwrite silently | 54 | integration | NOT RUN |
| X-SEC-ROLE | Resident own only; gate approved visitor functions only; worker cannot approve/reconcile/resolve; anonymous denied | 15, 53 | integration | NOT RUN |
| X-SEC-LOG | Payment refs, contacts, visitor data absent from logs/public pages; retention and directory protection verified | 16, 39, 53 | unit, integration | NOT RUN |
| X-OPS | Staging smoke, restore, one representative unit/due/receipt/complaint/visitor verification before M3 | 70, 71 | manual evidence | NOT RUN |
| X-A11Y | axe-core on key screens, keyboard pass, 320 px/200% zoom | 38, 56 | tool + manual | NOT RUN |
| X-PERF | Query plans, p95 and web vitals sized to the pilot | 57 | tool | NOT RUN |

## Decisions and deviations

(empty — record each approved assumption, deviation from the docs and ADR link here)
