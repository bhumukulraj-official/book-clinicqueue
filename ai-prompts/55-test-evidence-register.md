# 55 — Test Execution & Evidence Register · ClinicQueue

**Stage:** Test  
**Mode:** Agent · **Fresh chat:** no  
**Run after:** `54-concurrency-idempotency-resilience.md`  
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S7`, `§S9`), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PROGRESS.md`, `docs/engineering/TESTING_STRATEGY.md`  
**Anchor:** `docs/engineering/TESTING_STRATEGY.md` evidence table format  
**Gate:** `CQ-05` (representative clinic queue fixture closed or approved assumption in `_state/SPEC-LOCK.md`)  
**Human inputs needed:** Reviewer name/handle for evidence sign-off (`TESTING_STRATEGY.md` requires reviewer field)  
**Produces:** `docs/engineering/TEST_EVIDENCE.md`, update to `ai-prompts/_state/PROGRESS.md` (does NOT silently rewrite `TESTING_STRATEGY.md` or `HANDOVER.md`)

## Role
Senior QA lead executing ClinicQueue's full local/CI test suite against the representative fixture and compiling an accurate, sanitized evidence register.

## Context
- `TESTING_STRATEGY.md §Release gate / evidence register` requires recording:
  - **Test execution:** Test ID (`CQ-F1-P`..`CQ-F4-F` + state/concurrency/security/ops checks), Fixture ID, Environment, Provider mode (`WhatsApp HTTP fake` / `sandbox`), Result, Timestamp (`UTC` & `Asia/Kolkata`), Reviewer.
  - **Queue evidence:** Token/sequence, action/transition, queue version, and sanitized audit excerpt.
  - **Notification evidence:** Consent state, template, idempotency key, provider reference/status, and retry result.
- `02-STANDARDS.md §S7`: Never mark anything passed without an observed test run; unrun items remain `NOT RUN`. Never record patient `contactRef` or secrets in evidence logs.

## Task
Run the full automated suite (unit, DB integration, security, resilience, and E2E) using the `CQ-05` representative queue fixture and synthetic contacts, capture sanitized queue/notification evidence excerpts, and write `docs/engineering/TEST_EVIDENCE.md`.

## Process
1. **Explore (read-only):** check `TESTING_STRATEGY.md` columns, `SPEC-LOCK.md` (`CQ-05` representative fixture), and `_state/PROGRESS.md`.
2. **Plan:** list commands to execute in order and confirm where `NOT RUN` items (such as live staging smoke `70` or backup restore `71`) will remain `NOT RUN` until those stages execute.
3. **Run suites (no code tweaks):** execute format, lint, typecheck, unit, PostgreSQL integration, security (`53`), concurrency (`54`), E2E (`52`), and `npm audit`. Capture exact exit codes, counts, timestamps, and sanitized fixture outputs.
4. **Author `docs/engineering/TEST_EVIDENCE.md`:** populate every required table (`Test execution`, `Queue evidence`, `Notification evidence`, `Handover` status = `PENDING M3 SIGNATORY`) with zero real PII/contacts (`+9199999000xx` masked or synthetic fixture IDs only). Mark staging/restore/a11y/perf items not yet executed as `NOT RUN`.
5. **Verify:** inspect `docs/engineering/TEST_EVIDENCE.md` for accuracy against actual command output and confirm zero phone numbers or secrets leaked.
6. **Update ledger:** update `ai-prompts/_state/PROGRESS.md` with exact case ID statuses and evidence refs.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`. Do not edit `docs/engineering/TESTING_STRATEGY.md` (`73` proposes updates at handover) or any source tests.
- Standards for this stage: `02-STANDARDS.md §S7/S9` (strict truthfulness — `NOT RUN` if not run; zero `skip`/`only`; sanitized evidence only).
- **Anti-cheating rules:** never fabricate pass timestamps, never summarize failing suites as passing, never edit tests to make the register green.

## Acceptance (done means)
- [ ] `docs/engineering/TEST_EVIDENCE.md` matches all columns and evidence sections defined in `docs/engineering/TESTING_STRATEGY.md`.
- [ ] Every executed `CQ-F1-P/F`–`CQ-F4-P/F`, state/concurrency, and security check cites actual run timestamp, environment, fixture ID, and provider mode (`fake`/`sandbox`).
- [ ] Unrun checks (`70` staging smoke, `71` restore drill, `56` a11y, `57` perf if not yet run) are explicitly `NOT RUN`.
- [ ] Zero real patient phone numbers, credentials, or provider tokens appear in `TEST_EVIDENCE.md`.
- [ ] `ai-prompts/_state/PROGRESS.md` updated.

## Failure budget
If any suite fails during evidence collection, stop immediately, keep status `FAIL` / `NOT RUN` honestly, and route the defect to `90-bugfix.md`.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact test commands, counts & timestamps, (3) `CQ-*` pass/fail/`NOT RUN` summary, (4) new dependencies ("none"), (5) assumptions (`CQ-05` fixture), (6) open items (`70`/`71`/`56`/`57`), (7) **human review focus** (reviewer attribution & sanitized evidence check). Propose Conventional Commit (`docs(test): record initial ClinicQueue test evidence register`) and PR description.

## Stop and ask if
- Any test fails or uses real credentials/contacts.
- `CQ-05` representative queue fixture is missing from `_state/SPEC-LOCK.md`.
