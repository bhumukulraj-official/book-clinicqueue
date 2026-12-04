# 50 — Unit Test Gap Pass · ClinicQueue

**Stage:** Test  
**Mode:** Agent · **Fresh chat:** no  
**Run after:** `39-privacy-consent-retention.md` (all F1–F4 and privacy domain modules exist)  
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S2`, `§S7`), `ai-prompts/_state/SPEC-LOCK.md`, `docs/product/PILOT_SPEC.md`, `docs/engineering/TESTING_STRATEGY.md`  
**Anchor:** `20-feature-F1.md` & `22-feature-F3.md` unit tests  
**Gate:** none  
**Human inputs needed:** none  
**Produces:** Missing unit tests for pure domain logic & state machines (`src/domain/**`), update to `ai-prompts/_state/PROGRESS.md`

## Role
Senior QA/TypeScript engineer closing branch and state-machine unit-test gaps across ClinicQueue's pure domain modules.

## Context
- `TESTING_STRATEGY.md`: Verify every state transition (`waiting → called → serving → completed`, `waiting/called → skipped → waiting`, `completed`/`skipped` restrictions), daily token sequence/reset (`CQ-01`), ETA wording non-repeat (`CQ-03`), notification eligibility/opt-out (`CQ-04`), and log redaction.
- `02-STANDARDS.md §S7`: Unit tests are fast with **zero I/O**, injectable `Clock`/ID sources, and exhaustive coverage of legal and illegal state-machine transitions (property-based where supported in `PLAN.md`, or full matrix).

## Task
Run coverage across domain/utility modules, identify untested branches or edge conditions (boundary open/close times in `Asia/Kolkata`, E.164 normalization, token sequence rollover, every `(state, action)` pair, notification backoff caps, display reducer ordering, redactor patterns), and add concise behavioral unit tests.

## Process
1. **Explore (read-only):** run the test suite with coverage and inspect domain modules + existing unit tests against `PILOT_SPEC.md` and `TESTING_STRATEGY.md`.
2. **Plan:** list the exact untested domain branches and the behavioral unit tests to add in ≤ 6 bullets.
3. **Tests first (add only):** write failing or new unit tests from the `PILOT_SPEC.md` rules (never derived by copying buggy implementation outputs).
4. **Fix genuine domain bugs only if found:** if a test exposes a real spec mismatch, pause or fix minimally without changing existing tests; report clearly.
5. **Verify:** run full unit tests with coverage, format, lint, typecheck, and `npm audit`.
6. **Self-review:** check zero network/DB calls, zero `sleep` waits, and zero cheated assertions.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`.
- Standards for this stage: `02-STANDARDS.md §S2/S7` (exhaustive state-machine coverage, deterministic clock/randomness, test names embed `CQ-F*` case IDs).
- **Anti-cheating rules:** never lift expected values blindly from existing output, never snapshot whole objects, never use `skip`/`only`/`xfail`, never mock the module under test, never swallow exceptions, and never edit/delete existing passing tests or weaken assertions.
- Do not build: integration/DB tests (`51`), E2E Playwright tests (`52`), or production code refactors unrelated to genuine bugs.

## Acceptance (done means)
- [ ] Every legal and illegal transition across `Token` and `Notification` states is exercised by unit tests (`TESTING_STRATEGY §State/Concurrency`).
- [ ] Sequence formatting, `Asia/Kolkata` business-date rollover, E.164 phone checks, ETA estimate wording, display version reducer, and PII redactor branches are covered.
- [ ] Zero `skip`/`only`, zero `sleep` waits, zero real DB/HTTP I/O in unit suite.
- [ ] Format, lint, typecheck, unit suite, and `npm audit` pass; `ai-prompts/_state/PROGRESS.md` updated.

## Failure budget
If coverage tooling errors or a domain rule contradicts `SPEC-LOCK.md` after 3 attempts, stop and report the exact mismatch rather than altering spec expectations.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands, coverage summary & test outputs, (3) case IDs covered (`CQ-F1`–`CQ-F4`, `§State/Concurrency`), (4) new dependencies ("none"), (5) assumptions, (6) any domain spec bugs uncovered, (7) **human review focus** (state transition matrix tests & any domain fixes). Propose Conventional Commit (`test(unit): complete branch coverage for ClinicQueue domain rules`) and PR description.

## Stop and ask if
- A unit test reveals an unclosed ambiguity in `CQ-01`–`CQ-04` that `_state/SPEC-LOCK.md` does not answer.
- Coverage gap requires refactoring protected files or adding an unapproved test package.
