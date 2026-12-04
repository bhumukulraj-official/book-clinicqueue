# 60 — Self-Review & Human Diff Pass · ClinicQueue

**Stage:** Review  
**Mode:** Agent · **Fresh chat:** no  
**Run after:** `57-performance-smoke.md` (all test & smoke stages done)  
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S2`, `§S8`, `§S9`), `docs/product/SCOPE.md`, `ai-prompts/_state/PLAN.md`  
**Anchor:** `20-feature-F1.md` golden example  
**Gate:** none  
**Human inputs needed:** Final human line-by-line review of the cleaned diff before security/independent review  
**Produces:** Cleaned-up codebase matching `01-AGENT-RULES.md`, clean guardrail check outputs, update to `ai-prompts/_state/PROGRESS.md`

## Role
Tough staff engineer reviewing ClinicQueue's implemented branch to strip AI boilerplate, enforce domain clarity, and prepare a human-reviewable codebase.

## Context
- `01-AGENT-RULES.md` & `02-STANDARDS.md §S2/S9`: Code must read like an experienced human engineer wrote it specifically for ClinicQueue (`token`, `queue`, `reception`, `display`, `contactRef`, `consent`, `notification`, `queueEvent`).
- Reviewers must check for over-engineering, dead code, comment narration, scope creep past `SCOPE.md`, unapproved dependencies, protected-file edits, weakened/skipped tests, and invisible Unicode characters (`U+202A`–`U+202E`, `U+2066`–`U+2069`, `U+200B`–`U+200D`, `U+FEFF`).

## Task
Audit all source files and git history created since `12-scaffold.md`, fix only style/noise/dead-code/over-abstraction issues (without changing behavior or weakening tests), run all CI guardrails and tests, and prepare a crisp human review brief.

## Process
1. **Explore (read-only):** inspect `git diff` against initial scaffold, `package.json`, protected files list (`01-AGENT-RULES.md`), and comment/naming consistency against `20-feature-F1.md`.
2. **Plan:** list every cleanup target (dead helpers, generic names like `data`/`helper`/`utils`, redundant comments, unused exports) in ≤ 6 bullets. Do not alter features or tests.
3. **Clean up:** trim comment noise/AI phrasing/unused abstractions, restore strict ClinicQueue domain terminology, and verify zero protected-file drift (`docs/product/**`, `docs/architecture/**`, `internal-files/**`, `.env*`).
4. **Scan & verify:** run invisible-character scanner, test-integrity check (no `skip`/`only`, no deleted tests), format, lint, typecheck, unit/integration/security/concurrency suites, and `npm audit`.
5. **Self-review:** confirm behavior is unchanged and diff stays minimal and reviewable.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`. Never edit tests to make cleanup pass; never add AI mentions to comments.
- Standards for this stage: `02-STANDARDS.md §S2/S8/S9` (invisible-char scan, test integrity, protected-file boundary, Conventional Commits).
- Do not build: new features, performance rewrites, or edits to `docs/product/**`, `docs/architecture/**`, or `internal-files/**`.

## Acceptance (done means)
- [ ] Zero dead code, single-use wrappers, generic `helper`/`utils` names, banner comments, emojis, or ownerless TODOs remain.
- [ ] Zero invisible Unicode/bidi characters (`U+202A`–`U+202E`, `U+2066`–`U+2069`, `U+200B`–`U+200D`, `U+FEFF`) exist in tracked files.
- [ ] Protected files (`docs/product/**`, `docs/architecture/**`, `internal-files/**`, `.env*`, applied migrations) are untouched except authorized `TEST_EVIDENCE.md`.
- [ ] Format, lint, typecheck, all automated test suites, and `npm audit` pass; `ai-prompts/_state/PROGRESS.md` updated.

## Failure budget
If cleanup introduces a test failure or exposes a genuine bug/scope drift after 3 attempts, revert the cleanup edit and route real bugs to `90-bugfix.md`.

## Output contract
Finish with a **verification report**: (1) files cleaned, (2) exact commands & full suite outputs, (3) case IDs re-verified (`CQ-F1`–`CQ-F4`), (4) new dependencies ("none"), (5) protected-file & test-integrity audit result, (6) items flagged for `61`/`62` review, (7) **human review focus** (diff summary by module for human sign-off). Propose Conventional Commit (`refactor(core): trim boilerplate and enforce domain naming consistency`) and PR description.

## Stop and ask if
- Any protected file or applied DB migration shows unauthorized changes.
- Any test had been skipped or weakened in an earlier stage.
