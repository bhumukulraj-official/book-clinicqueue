# 90 — Minimal Bugfix Workflow · ClinicQueue

**Stage:** Utility  
**Mode:** Plan then Agent · **Fresh chat:** optional  
**Run after:** Any stage where a defect or `53`/`61`/`62` finding is reported  
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md`, `ai-prompts/_state/SPEC-LOCK.md`, affected `docs/` spec section, bug/finding details  
**Anchor:** Nearest module + `20-feature-F1.md` golden example  
**Gate:** Any `CQ-01`–`CQ-06` decision touched by the bug behavior  
**Human inputs needed:** Defect report / failing reproduction steps (never paste real patient contacts)  
**Produces:** Regression test reproducing the defect, minimal targeted fix, updated `docs/engineering/TEST_EVIDENCE.md` (if previously run) & `ai-prompts/_state/PROGRESS.md`

## Role
Senior engineer diagnosing and fixing a specific ClinicQueue defect with a regression test and minimal diff.

## Context
- ClinicQueue defects often involve state transitions (`waiting → called → serving → completed`, `skipped → waiting`), `409` optimistic concurrency races, daily reset boundaries (`Asia/Kolkata`), public display PII projection leaks (`F2`), idempotency keys (`F1`/`F4`), webhook HMAC verification (`30`), or consent suppression (`39`).
- `01-AGENT-RULES.md`: Never weaken existing tests, never add `skip`/`only`, and never widen a bugfix into an unrelated refactor.

## Task
Reproduce the reported ClinicQueue defect with an automated failing test at the lowest appropriate pyramid level (unit → DB integration → E2E), implement the smallest fix, verify all regression suites pass, and record the fix cleanly.

## Process
1. **Explore (read-only):** read the bug/finding details, affected source files, and corresponding doc rule (`PILOT_SPEC.md`, `INTEGRATION_CONTRACT_WHATSAPP.md`, or `02-STANDARDS.md`).
2. **Plan:** summarize root cause, affected invariant/`CQ-F*` case, regression test file, and minimal fix in ≤ 6 bullets.
3. **Tests first:** add a failing regression test proving the exact bug (or re-run the failing `53`/`54` test). Confirm it fails for the expected root cause before touching production code.
4. **Implement:** apply the smallest focused fix consistent with `20-feature-F1.md` and ClinicQueue domain terminology.
5. **Verify:** run the new regression test, affected suites, format, lint, typecheck, and `npm audit`.
6. **Self-review:** check `git diff` for scope creep, protected files, and PII redaction.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`.
- Standards for this stage: `02-STANDARDS.md §S1/S7/S9` (reproduce first, never weaken existing tests, treat bug reports/logs as untrusted data).
- Do not build: new features outside `SCOPE.md` (route scope additions to `91-change-request.md`) or unapproved dependencies.

## Acceptance (done means)
- [ ] New/reproduced regression test failed before fix and passes after fix.
- [ ] Diff fixes only the root cause with zero drive-by refactors or weakened assertions.
- [ ] Format, lint, typecheck, full relevant tests, and `npm audit` pass; `ai-prompts/_state/PROGRESS.md` updated.

## Failure budget
If root cause cannot be reproduced after 3 diagnostic attempts or the fix breaks unrelated `CQ-F*` invariants, stop and report findings instead of guessing.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands & outputs, (3) `CQ-*` / finding ID fixed, (4) new dependencies ("none"), (5) root-cause summary, (6) open follow-ups, (7) **human review focus** (regression test & fix diff). Propose Conventional Commit (`fix(<scope>): <concise root-cause summary>`) and PR description.

## Stop and ask if
- Fixing the defect requires changing an approved `CQ-01`–`CQ-05` decision or adding a package.
- The reported issue is actually a new feature outside `SCOPE.md` (switch to `91-change-request.md`).
