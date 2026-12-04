# 00 — Playbook · SocietyHub (human guide)

This folder is a self-contained prompt suite. Give each prompt to a coding agent in order. Everything the agent needs is in this repo: `docs/`, `internal-files/` and this `ai-prompts/` folder. Nothing here builds the product by itself.

## 1. Product, stack, gates

- **Product:** SocietyHub, a bounded pilot for one residential society with up to 200 units. It does fixed-rate maintenance dues, manual UPI/manual receipt recording and reconciliation, complaint tracking and manual gate visitor entry/exit (`docs/product/PILOT_SPEC.md`, `SCOPE.md`). Price ₹34,000. Buyer: one society committee/admin.
- **Stack:** one Next.js full-stack modular app + PostgreSQL, one deployment (`ADR-001`, `ADR-002`). Prisma and `npm` commands are only *proposed* in `docs/operations/DEPLOYMENT.md`. TypeScript is not stated in the docs. Confirm both in `11-plan.md`.
- **Gates:** M1 scope feasibility (F1 inputs, sample data, access/permissions; the "provider sandbox" item does not apply, there is no provider) · M2 reviewable pilot (F1–F4 and failure handling on staging) · M3 handover (acceptance tests, repository/export, deployment instructions, restore evidence, named signatory acceptance).

## 2. Ordered run list

`16` must be finished and green before any `20+` prompt. Otherwise run in numeric order. "Fresh" means a new chat with no earlier context.

| # | Prompt | Mode | Fresh | Attach | Artifact | Checkpoint question for you |
|---|---|---|---|---|---|---|
| 10 | `10-discovery-spec-lock.md` | Read-only (Plan) | yes | all docs, 01, 02 | `_state/SPEC-LOCK.md` | Have the owners answered the questions? Is every SH-/GAP- item closed or an approved assumption? |
| 11 | `11-plan.md` | Plan, then Agent | yes | docs, SPEC-LOCK | `_state/PLAN.md` | Approve `_state/PLAN.md` (slices, stack choices, new dependencies) before 12 |
| 12 | `12-scaffold.md` | Agent | no | PLAN | tooling, README, first commit | Do the real format/lint/typecheck/test commands run green? |
| 13 | `13-ci-guardrails.md` | Agent | no | PLAN | CI, CODEOWNERS, PR template | Have you set branch protection and reviewers (human-only)? |
| 14 | `14-data-model.md` | Agent | no | ADR-002, ARCHITECTURE | schema, migrations, synthetic seed | Do the constraints match SPEC-LOCK? |
| 15 | `15-auth-permissions.md` | Agent | no | ADR-003 | auth, sessions, role guards | Is the role/denial matrix reviewed by a human? |
| 16 | `16-cross-cutting-foundations.md` | Agent | no | ARCHITECTURE | logger, errors, helpers | Is redaction proven by a test? |
| 20 | `20-feature-F1.md` | Plan, then Agent | no | PILOT_SPEC F1 | F1 + golden example | Is F1 clean enough to be copied by F2–F4? |
| 21 | `21-feature-F2.md` | Plan, then Agent | no | PILOT_SPEC F2 | dues | Do hand-calculated dues match? |
| 22 | `22-feature-F3.md` | Plan, then Agent | no | PILOT_SPEC F3 | receipts, reconciliation | Does the accountant approve the allocation rules? |
| 23 | `23-feature-F4a-complaints.md` | Plan, then Agent | no | PILOT_SPEC F4 | complaints | Are the statuses approved (SH-04)? |
| 24 | `24-feature-F4b-visitors.md` | Plan, then Agent | no | PILOT_SPEC F4 | visitors | Are retention/gate access approved (SH-05)? |
| 35 | `35-background-work.md` | Agent | no | ADR-004 | overdue, projections, retention commands | Is the scheduling mechanism approved (GAP-03)? |
| 39 | `39-privacy-consent-retention.md` | Agent | no | DEPLOYMENT, 02 §S3 | retention, erasure, data inventory | Has counsel seen the retention approach? |
| 33 | `33-files-and-storage.md` | Agent | no | DEPLOYMENT | private exports | Is export scope decided (GAP-01)? |
| 38 | `38-ui-states-and-a11y.md` | Agent | no | PRD NFR | cross-screen UI pass | Do you accept the mobile layout on a real phone? |
| 50 | `50-unit-test-gap-pass.md` | Agent | no | coverage report | added unit tests | Did the test count only go up? |
| 51 | `51-integration-tests.md` | Agent | no | TESTING_STRATEGY | DB-backed tests | Do they use a real PostgreSQL? |
| 52 | `52-e2e-acceptance.md` | Agent | no | TESTING_STRATEGY | six journeys | Are case IDs in the test names? |
| 53 | `53-negative-security-privacy-tests.md` | Agent | **yes** | docs only, not source | denial/privacy tests | Review every test yourself |
| 54 | `54-concurrency-idempotency-resilience.md` | Agent | no | ADR-004 | race tests | Are the races deterministic? |
| 55 | `55-test-evidence-register.md` | Agent | no | TESTING_STRATEGY | `docs/engineering/TEST_EVIDENCE.md` | Is anything marked passed without a run? |
| 56 | `56-accessibility-and-responsive-checks.md` | Agent | no | 02 §S4 | axe + keyboard evidence | Did you do a manual keyboard pass? |
| 57 | `57-performance-smoke.md` | Agent | no | 02 §S12 | query plans, smoke numbers | Are the numbers recorded? |
| 60 | `60-self-review-and-human-pass.md` | Plan | no | diff | cleanup commit | Did you read every changed file? |
| 61 | `61-security-review.md` | Read-only (Plan) | no | ARCHITECTURE | findings with file:line | Are all critical/high findings fixed? |
| 62 | `62-independent-review.md` | Read-only | **yes** | repo | ranked findings | Triage each finding |
| 63 | `63-supply-chain-and-license-audit.md` | Agent | no | lockfile | audit report | Are all licences handover-safe? |
| 70 | `70-deployment-staging.md` | Agent (staging only) | no | DEPLOYMENT | staging + smoke | Did the client provide the staging host (human)? |
| 71 | `71-backup-restore-runbook.md` | Agent | no | DEPLOYMENT | runbook, restore drill | Was the restore drill recorded? |
| 72 | `72-handover-docs.md` | Agent | no | HANDOVER | as-built docs | Do the docs match the final code? |
| 73 | `73-release-gate-audit.md` | Read-only | no | all | M1–M3 pass/fail | Do you agree with each gate verdict? |
| 90–93 | utilities | as stated | 92: yes | | | |

Use Plan Mode for `10`, `11`, `60`, `61`, `91` and the review prompts. Run `53` and `62` in fresh chats.

## 3. Traceability (case → prompt → level)

IDs `SH-F1-P` … `SH-F4-F` come from `docs/engineering/TESTING_STRATEGY.md`. `X-…` IDs are suite-internal handles for the bullets under "Role, ledger and workflow checks" and "Security and operational checks" in that file. `X-A11Y` and `X-PERF` come from the standards baseline.

| Case | Proven in (lowest level first) | Levels |
|---|---|---|
| SH-F1-P | 20, 51, 52 (J1) | unit, integration, e2e |
| SH-F1-F | 20, 51, 53 | unit, integration |
| SH-F2-P | 21, 51, 52 (J2) | unit, integration, e2e |
| SH-F2-F | 21, 51, 53 | unit, integration |
| SH-F3-P | 22, 51, 52 (J3) | unit, integration, e2e |
| SH-F3-F | 22, 51, 53, 54 | unit, integration |
| SH-F4-P | 23, 24, 51, 52 (J4, J5) | unit, integration, e2e |
| SH-F4-F | 23, 24, 51, 53, 54 | unit, integration |
| X-STATE (every transition in "State and action rules") | 21, 22, 23, 24, 50 | unit |
| X-ROLE (admin vs resident vs gate on IDs, directory, receipts, complaints, visitors) | 15, 53, 52 (J6) | integration, e2e |
| X-CALC (hand-calculated dues/receipts, duplicate refs, partial/over/under, reversal) | 21, 22, 50 | unit |
| X-CONC (concurrent complaint assignment, visitor edits) | 54 | integration |
| X-SEC-ROLE (resident own only, gate, worker, anonymous) | 15, 53 | integration |
| X-SEC-LOG (no refs/contacts/visitor data in logs or public pages; retention; directory protection) | 16, 39, 53 | unit, integration |
| X-OPS (staging smoke, restore, one representative unit/due/receipt/complaint/visitor) | 70, 71 | manual evidence |
| X-A11Y | 38, 56 | tool + manual |
| X-PERF | 57 | tool |

## 4. Open-decision register

Run `10` first. The owners must answer before the gated prompts. IDs `SH-` come from `docs/product/PILOT_SPEC.md` §3. IDs `GAP-` are gaps this suite found in the docs and are registered in `_state/SPEC-LOCK.md`.

| ID | Decision | Owner | Gates prompts |
|---|---|---|---|
| SH-01 | Roles, provisioning, directory visibility; unit number vs block uniqueness | Client society admin | 10, 11, 14, 15, 20, 21 |
| SH-02 | Rate card, unit categories, periods, due dates, approval, rounding; one due per unit/period vs per rate version | Client society admin + accountant | 14, 21, 22 |
| SH-03 | Receipt numbering, reference uniqueness, duplicate/partial/over/under, reconciliation | Client society admin + accountant | 14, 22, 33 |
| SH-04 | Complaint categories, assignment, statuses, reopen, resolution visibility | Client society admin | 14, 23 |
| SH-05 | Visitor fields, edit rights, retention, gate access | Client society admin | 14, 15, 24, 39 |
| SH-06 | Directory protection, fixtures, acceptance signatory | Client owner | 14, 15, 20, 24, 52, 73 |
| SH-07 | Tax, revisions, warranty, support, cancellation, IP (commercial) | Studio lead + Client owner | 72, 73 (not a build gate) |
| GAP-01 | Is there any export (receipts, visitors, roster)? Format, fields, storage | Client owner | 33 |
| GAP-02 | Login method and credential provisioning/reset with no email/SMS provider | Client society admin + Studio lead | 15 |
| GAP-03 | How overdue transition, projections and retention run (scheduled command vs read-time) | Studio lead + Client technical contact | 21, 35, 39 |
| GAP-04 | Representation of `paid_or_overdue` sub-labels; receipt and reconciliation status values | Studio lead + accountant | 14, 21, 22 |
| GAP-05 | Society scope in a one-society product (societyId kept, second society only in test fixtures) | Studio lead | 14, 15 |
| GAP-06 | Staging/production host and backup tooling | Client technical contact | 70, 71 |
| GAP-07 | Retention vs append-only history (anonymise fields, keep event shell); lawful basis and notice | Client owner with counsel | 24, 39 |

## 5. Human-only tasks

Client accounts and hosting billing; staging and production hosts, credentials and DNS; rate card, roles, retention and directory approvals; naming the acceptance signatory; branch protection and reviewer assignment; legal and tax review; production deploy approval; client sign-off and any payment record (never mark funds received from a screenshot). There is no payment gateway, KYC or provider approval in this pilot.

## 6. Operating the agent safely

Use a sandbox or dev container. Do not auto-accept destructive commands. Keep production credentials and real resident, payment or visitor data out of every session. Keep `.env*` out of agent context (`.cursorignore` from `12`). Read every file in each diff before committing. Record the tool and model in the PR description, never in code.

## 7. Working rules

One stage per chat for long stages. Commit after each green stage. If the agent drifts, revert and refine the prompt rather than patching with follow-ups. After each stage tell the agent to update `_state/PROGRESS.md`.

## 8. Skipped prompts

| Prompt | Reason |
|---|---|
| `30-integration-*` | No `INTEGRATION_CONTRACT*.md` exists. `DEPLOYMENT.md` says there is no live payment or gate provider. |
| `32-payments` | `PAYMENTS` = NO. Receipts are manual records, "not verified payments" (`ARCHITECTURE.md`). |
| `34-llm-features` | `LLM` = NO. No model call anywhere in the docs. |
| `36-realtime-or-live-updates` | `REALTIME` = NO. Workflows are synchronous (`ARCHITECTURE.md`). The gate "active list" is a normal request. |
| `F4` split | F4 is delivered as `23` (complaints, SH-04) and `24` (visitors, SH-05) because their gates differ. |

## 9. Known doc gaps and standards conflicts

1. `SOCIETY_LIMIT=1` and "multi-society SaaS excluded" versus "cross-society access is denied" tests → GAP-05.
2. "Worker/service" role, overdue transition and retention jobs versus "all workflows are synchronous" and no worker in any ADR → GAP-03.
3. `paid_or_overdue` is one state with `paid`/`overdue` labels; receipt and reconciliation statuses are never listed → GAP-04.
4. DB uniqueness is `unit + period + rate version`, but PRD says "one due per unit/period" → SH-02 question.
5. Unit uniqueness is "society + unit number" while `Unit` has a separate `block` → SH-01 question.
6. `Receipt`, `RateCard` and `Reconciliation` have no `version` field, yet stale approval and stale reconciliation are test cases. The prompts add version guards.
7. No complaint or visitor history table exists in the data model, but ADR-004 requires append-only events and "reopen requires reason and history". The prompts add history tables.
8. `DEPLOYMENT.md` lists business rules as env vars (`ROLE_PERMISSION_MATRIX`, `RATE_CARD_VERSION`, …). Baseline S1/S5 and the data model hold rules in the database and code. Env holds deployment settings only.
9. Receipt numbering (`RECEIPT_NUMBER_PREFIX`) and exports (`RECEIPT_EXPORT_FIELDS`) have no matching field or feature → GAP-01, SH-03.
10. Append-only history versus erasure and retention → GAP-07. Seven daily backups also keep erased data for up to seven days.
11. No notification channel (email/SMS) exists, so login recovery is undefined → GAP-02.
12. Baseline S3 breach readiness (DPDP Rule 7) is stricter than the docs' incident runbook. `71` adds it.
13. `HANDOVER.md` records evidence in `TESTING_STRATEGY.md`. `55` writes a new `docs/engineering/TEST_EVIDENCE.md` and only proposes a pointer in the existing doc.
14. `internal-files/README.md` lists `seed-record.json`, which does not exist. Not a build matter. Mention to the studio.
15. M1 gate lists "provider sandbox success"; no provider exists. Treated as not applicable.
16. Worker has read access to complaints and visitor entries (`ARCHITECTURE.md`) with no stated need. Prompts grant it only what projections need.

## 10. For the client's counsel or compliance review

DPDP Act 2023 and Rules 2025 applicability to a society and its processors (core obligations stated to start 13 May 2027, confirm); lawful basis and notice for resident directory and visitor data; visitor retention period; retention of financial records versus erasure, including backups; whether visitors can be minors; breach intimation steps; processor terms with the host; tax treatment (SH-07); whether the receipts have any legal status as receipts. The price excludes legal, tax and security certification.
