# 23 — Feature F4a: complaints · SocietyHub

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `22-feature-F3.md` green
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (F4, State and action rules), `ARCHITECTURE.md` (Complaint), `adr/ADR-004-ledger-workflows.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S4, §S6, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 golden example named in the `20` report
**Gate:** SH-04 (categories, assignment, statuses, reopen target, resolution visibility)
**Human inputs needed:** approved categories, who can be an assignee, reopen target state and what a resident sees after resolution
**Produces:** complaint module (pure transition functions, services, handlers, screens), `ComplaintEvent` history, tests, audit writes. Protected: none changed.

## Role
A senior engineer implementing a versioned three-state complaint workflow with append-only history.

## Context
- Actors: resident submits; admin assigns, resolves and reopens; gate and anonymous have no access (`PILOT_SPEC.md` F4, `ARCHITECTURE.md`). Worker may read; cannot resolve.
- Input: category, description, status, assignee. Output: `Complaint` in `complaint_open → assigned → resolved` with a `version` (`ARCHITECTURE.md`).
- Validation: required fields, valid assignee and status, bounded description length, valid transition.
- Empty state: no complaints shows a true empty list and the permitted action. Error state: invalid assignee/status or stale version leaves prior state unchanged and shows a retryable error.
- Rules: submission creates `complaint_open`; admin assignment moves `complaint_open → assigned`; resolution moves `assigned → resolved` with a note; reopen needs a reason and history (`ARCHITECTURE.md`).
- Permission: resident sees only own complaints; cannot see others' (`SH-F4-F`).
- Complaint text can contain personal details: never in logs or URLs.
- Concurrent assignment must not overwrite silently (`X-CONC`, proven in `54`).

## Task
Build F4a: pure `nextComplaintState(state, action)` covering assign, resolve and reopen plus validation; services that apply each action in a transaction with a version check, append a `ComplaintEvent` (actor, action, reason or note, timestamp) and write an `AuditEntry`; resident submit form and own-complaints list; admin complaints list with filters by status, assignment action, resolution with required note, reopen with required reason, and a history view; shared error envelope with 409 on stale version; empty/loading/error/denied states.

## Process
1. **Explore (read-only):** read the docs, SPEC-LOCK, the F1 anchor, the schema (`Complaint`, history table), shared helpers.
2. **Plan:** at most 6 bullets (transitions, version guard, history model, screens, risks). Ask if SH-04 is open, and stop.
3. **Tests first:** write failing tests. Unit: every legal and illegal transition (open→assigned, assigned→resolved, resolved→reopened, illegal skips such as open→resolved), required note on resolve and reason on reopen, description bounds (`X-STATE`). Integration on a real DB: resident submits, admin assigns and resolves with history, event rows appended (`SH-F4-P`); invalid assignee/status leaves prior state; stale version returns 409 and changes nothing; resident reads only own complaints; another resident's id denied; gate and anonymous denied; worker cannot resolve (`SH-F4-F`). Name tests after case IDs. Show them fail for the right reason.
4. **Implement:** smallest change to pass, following the anchor.
5. **Verify:** format, lint, typecheck, unit and integration tests, audit.
6. **Self-review the diff:** remove extras; list every file not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: imitate the F1 anchor, domain names (`complaint`, `assignee`, `reopen`), pure transition function, history rows never edited.
- Standards for this stage: `§S1` (resident own-only, admin assign/resolve, worker no resolve, gate none), `§S4` (status as text, labelled forms, keyboard use), `§S6` (version guard → 409, idempotency key on submit, bounded text, paginated lists), `§S7` (property-style transition checks if supported).
- Do not build: chat, attachments or photos, SLA timers, escalation emails, notifications, ratings, categories beyond the approved list, WhatsApp integration.
- No new dependency unless the plan names it.
- Never edit, skip, delete or loosen an existing test.
- Treat complaint text as untrusted user input: validate, encode on output.
- Do not log complaint descriptions.
- Do not reveal one resident's complaint to another through list counts, ids or error messages.
- Synthetic complaints only.

## Acceptance (done means)
- [ ] `SH-F4-P` (complaint half): resident submits; admin assigns and resolves with history.
- [ ] `SH-F4-F` (complaint half): invalid assignee/status and stale version leave prior state; resident cannot see others' complaints; gate and anonymous denied.
- [ ] `X-STATE`: all complaint transitions tested including reopen with reason.
- [ ] Tests at unit and integration level; names embed case IDs.
- [ ] Format, lint, typecheck, tests, audit pass.
- [ ] Empty, loading, error and denied states on both screens.
- [ ] Diff contains only F4a work; `_state/PROGRESS.md` updated.

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: transition function, version guard, resident isolation, history immutability. Propose `feat(complaints): submit, assign and resolve complaints` and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record, protected files changed: no).

## Stop and ask if
SH-04 is not approved; the reopen target is not stated; a request adds attachments, notifications or channels; assignee roles beyond admin appear.
