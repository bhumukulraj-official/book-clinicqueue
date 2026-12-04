# 52 — E2E Critical Acceptance Journeys · ClinicQueue

**Stage:** Test  
**Mode:** Agent · **Fresh chat:** no  
**Run after:** `51-integration-tests.md`  
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S4`, `§S7`), `ai-prompts/_state/SPEC-LOCK.md`, `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PILOT_SPEC.md`, `docs/product/PRD.md`  
**Anchor:** `20-feature-F1.md` & `38-ui-states-and-a11y.md` UI flows  
**Gate:** none  
**Human inputs needed:** none (local built Next.js + test PostgreSQL + HTTP WhatsApp fake)  
**Produces:** Slim Playwright E2E suite for critical `CQ-F1`–`CQ-F4` journeys, update to `ai-prompts/_state/PROGRESS.md`

## Role
Senior test automation engineer building ClinicQueue's lean browser E2E suite for critical OPD journeys only.

## Context
- `02-STANDARDS.md §S7`: Keep E2E tests **small and focused on critical journeys only**; cases already proven at unit (`50`) and API/DB integration (`51`) level must NOT be duplicated here.
- `PRD.md §Main user journey` & `TESTING_STRATEGY.md`: Critical browser journeys are:
  1. Reception login → issue consented token (`CQ-F1-P`) → public `/display` shows anonymous token & estimate without PII (`CQ-F2-P`, `CQ-F2-F`).
  2. Reception calls → starts → finishes token (`CQ-F3-P`); second token skips & recalls (`CQ-F3-P`).
  3. Worker tick triggers opt-in WhatsApp send to HTTP fake & reception sees `sent`/`delivered` (`CQ-F4-P`), plus failed send UI retry (`CQ-F4-F`) and display disconnect/stale banner (`CQ-F2-F`).

## Task
Implement 3–4 deterministic Playwright E2E specs mapped cleanly to `CQ-F1`–`CQ-F4` against the built Next.js app, test PostgreSQL DB, and local HTTP WhatsApp fake, using locator assertions instead of `sleep`.

## Process
1. **Explore (read-only):** inspect Playwright config from `12`, pages (`/login`, `/reception`, `/display`), and `TESTING_STRATEGY.md`.
2. **Plan:** define the exact 3–4 critical browser journeys and confirm non-duplication with `50`/`51` in ≤ 6 bullets.
3. **Tests first:** write deterministic Playwright specs embedding `CQ-F1-P`, `CQ-F2-P`, `CQ-F2-F`, `CQ-F3-P`, `CQ-F4-P`, `CQ-F4-F` in test titles; inspect `/display` DOM & network payloads to assert absence of `contactRef`.
4. **Fix UI wiring bugs only if uncovered:** never patch tests with arbitrary `waitForTimeout` sleeps.
5. **Verify:** run Playwright suite against production-style Next.js build (`npm run build` + start + worker tick) + test DB + HTTP fake, plus format, lint, typecheck, and `npm audit`.
6. **Self-review:** check tests contain zero `waitForTimeout`/`sleep`, zero `skip`/`only`, and zero real phone numbers.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`.
- Standards for this stage: `02-STANDARDS.md §S7` (slim E2E pyramid top, deterministic assertions, real Next.js server + test DB + HTTP fake, no `sleep`).
- **Anti-cheating rules:** never use `page.waitForTimeout`, never `skip`/`only`, never swallow failed locator assertions, never snapshot entire pages, and never weaken assertions to get green.
- Do not duplicate low-level validation permutations already covered in `50`/`51`.

## Acceptance (done means)
- [ ] Playwright suite verifies `CQ-F1-P`, `CQ-F2-P`, `CQ-F2-F` (zero PII in browser + stale disconnect banner), `CQ-F3-P`, `CQ-F4-P`, and `CQ-F4-F` (visible failure/retry) cleanly.
- [ ] Zero `sleep`/`waitForTimeout` calls; zero `skip`/`only` markers; tests pass reliably across repeat runs.
- [ ] Format, lint, typecheck, E2E suite, and `npm audit` pass; `ai-prompts/_state/PROGRESS.md` updated.

## Failure budget
If Playwright navigation, SSE/polling sync, or test DB seeding flakes after 3 attempts, stop and report the exact trace/DOM error without adding `sleep` waits.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands & Playwright outputs, (3) case IDs covered (`CQ-F1`–`CQ-F4`), (4) new dependencies ("none"), (5) assumptions, (6) open questions, (7) **human review focus** (E2E coverage scope, network PII check, deterministic waits). Propose Conventional Commit (`test(e2e): add critical ClinicQueue acceptance journeys`) and PR description.

## Stop and ask if
- Playwright browsers cannot run in the environment or require modifying protected CI/system configs.
- An E2E journey reveals an unclosed behavior gap in `CQ-01`–`CQ-05`.
