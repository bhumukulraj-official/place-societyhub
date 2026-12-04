# 24 — Feature F4b: manual visitor entry and exit · SocietyHub

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `23-feature-F4a-complaints.md` green
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (F4, State and action rules), `ARCHITECTURE.md` (VisitorEntry, Security and privacy model), `adr/ADR-003-auth.md`, `adr/ADR-004-ledger-workflows.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S3, §S4, §S6, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 golden example named in the `20` report, plus the F4a module for versioned workflow style
**Gate:** SH-05 (visitor fields, edit rights, retention, gate access), SH-06 (resident visitor visibility), GAP-07 (retention vs append-only history)
**Human inputs needed:** approved visitor fields, retention days, who may edit entries, whether residents see visitors for their unit
**Produces:** visitor module (pure transition and validation functions, services, handlers, gate and admin screens), `VisitorEvent` history, tests, audit writes. Protected: none changed.

## Role
A senior engineer implementing a gate-operator visitor register with versioned edits and strict, minimal visibility.

## Context
- Actors: gate creates entries and records exit; admin reads and edits under policy; resident cannot view others' visitor logs; gate cannot access dues, receipts, complaints or the directory (`PILOT_SPEC.md` F4).
- Input: visitor name, contact, unit, purpose, entry/exit time. Output: `VisitorEntry` with gate operator and timestamps, state `entered → exited` (`ARCHITECTURE.md`).
- Validation: required visitor fields, bounded text, valid unit, retention and access under SH-05; exit not before entry.
- Empty state: no visitors shows a true empty list and the permitted action. Error state: invalid fields or stale version leaves prior state unchanged and shows a retryable error.
- Rules: entry creates `entered`; gate records exit as `exited`; edits are audited; **no face recognition or hardware event**. Edits carry a `version`; concurrent edits must not overwrite silently (`X-CONC`, proven in `54`).
- Visitor name and contact are personal data: not in logs, URLs or public pages; gate sees only approved active-visitor fields; the active list is what the gate may read.
- Retention is applied by the command built in `35`/`39`; this prompt stores what retention needs (timestamps, state) and nothing more.

## Task
Build F4b: pure `nextVisitorState(state, action)` and field validation (including exit ≥ entry); services that create an entry with a server-set timestamp from the injected clock and the logged-in gate operator, record exit and apply admin edits with a version check, each appending a `VisitorEvent` and an `AuditEntry` with redacted fields; a gate screen that is usable one-handed on a phone (entry form, active-visitors list, one-tap exit); an admin visitor log screen with date and unit filters and pagination; idempotency key on create; empty/loading/error/denied states; no resident visitor view unless SH-05/SH-06 approve one.

## Process
1. **Explore (read-only):** read the docs, SPEC-LOCK, the F1/F4a anchors, the schema (`VisitorEntry`, history table), shared helpers.
2. **Plan:** at most 6 bullets (transitions, field allow-list per role, version guard, screens, risks). Ask if SH-05 or SH-06 is open, and stop.
3. **Tests first:** write failing tests. Unit: transitions entered→exited and the illegal reverse, exit before entry rejected, field bounds (`X-STATE`). Integration on a real DB: gate records entry and exit with timestamps, history rows appended (`SH-F4-P`); invalid fields or stale version leave prior state; gate response contains only approved fields; gate denied on dues, receipts, complaints and directory; resident cannot read visitor logs; anonymous denied; admin reads and edits with audit (`SH-F4-F`); log output contains no visitor name or contact (`X-SEC-LOG`). Name tests after case IDs. Show them fail for the right reason.
4. **Implement:** smallest change to pass, following the anchors.
5. **Verify:** format, lint, typecheck, unit and integration tests, audit.
6. **Self-review the diff:** remove extras; list every file not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: imitate the anchors, domain names (`visitorEntry`, `gateOperator`), pure transition function, server-set times.
- Standards for this stage: `§S1` (field allow-list for gate, admin-only edits beyond exit unless SH-05 says otherwise), `§S3` (minimal fields, no logging, retention hooks), `§S4` (large touch targets, labelled fields, readable on slow phones), `§S6` (version guard → 409, idempotency key, `timestamptz`, pagination cap).
- Do not build: face recognition, camera or photo capture, ID-document scanning, QR/OTP pre-approval, boom-barrier or hardware integration, SMS to residents, blacklists, a resident directory, visitor analytics.
- No new dependency unless the plan names it.
- Never edit, skip, delete or loosen an existing test.
- Treat visitor input as untrusted: validate and encode on output.
- Never accept entry or exit times from the client; set them on the server.
- Do not log visitor names, contacts or purposes.
- Synthetic visitors only; do not scan or store ID numbers.

## Acceptance (done means)
- [ ] `SH-F4-P` (visitor half): gate records entry and exit with timestamps.
- [ ] `SH-F4-F` (visitor half): invalid fields or stale version leave prior state; resident cannot see visitor logs; gate cannot access dues/complaints/directory; anonymous denied.
- [ ] `X-STATE` visitor transitions and `X-SEC-LOG` visitor redaction tested.
- [ ] Gate responses contain only SH-05-approved fields.
- [ ] Tests at unit and integration level; names embed case IDs.
- [ ] Format, lint, typecheck, tests, audit pass.
- [ ] Diff contains only F4b work; `_state/PROGRESS.md` updated.

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: gate field allow-list, edit rights, version guard, log redaction. Propose `feat(visitors): record visitor entry and exit at the gate` and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record, protected files changed: no).

## Stop and ask if
SH-05 or SH-06 is unapproved; retention days are unknown; a request adds cameras, face matching, ID capture or hardware; GAP-07 is open and you are asked to delete history rows.
