# 51 — Integration Tests (PostgreSQL & Provider Boundary) · ClinicQueue

**Stage:** Test  
**Mode:** Agent · **Fresh chat:** no  
**Run after:** `50-unit-test-gap-pass.md`  
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S6`, `§S7`), `ai-prompts/_state/SPEC-LOCK.md`, `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `docs/engineering/TESTING_STRATEGY.md`  
**Anchor:** `20-feature-F1.md` & `30-integration-whatsapp.md` integration tests  
**Gate:** none  
**Human inputs needed:** Local/CI PostgreSQL test DB (disposable container or schema)  
**Produces:** Integration test suite exercising real PostgreSQL + Next.js route handlers/services + HTTP-boundary WhatsApp fake, update to `ai-prompts/_state/PROGRESS.md`

## Role
Senior integration test engineer verifying ClinicQueue's API handlers, PostgreSQL constraints, worker ticks, and WhatsApp contract boundaries together.

## Context
- `TESTING_STRATEGY.md`: Requires real DB verification across `F1`–`F4` (`CQ-F1-P/F` through `CQ-F4-P/F`), daily reset/sequence, optimistic concurrency, notification delivery/failure status, consent/opt-out, and anonymized retention.
- `02-STANDARDS.md §S7`: Use a real PostgreSQL instance (disposable test container or isolated schema) and exercise route handlers + services + Prisma/SQL end to end. Use an HTTP-boundary fake (`msw` or local `http.createServer`) with synthetic payloads modeled on `INTEGRATION_CONTRACT_WHATSAPP.md` — never mock internal services.

## Task
Build and verify the integrated API + PostgreSQL + worker + WhatsApp boundary test suite covering full `F1` → `F3` → `F2` → `F4` data flows, webhook delivery updates, consent opt-out/erasure, and DB constraint enforcement.

## Process
1. **Explore (read-only):** inspect `14`–`39` integration tests, test DB setup/reset hooks, and `INTEGRATION_CONTRACT_WHATSAPP.md`.
2. **Plan:** map each `CQ-F1`–`CQ-F4` scenario and worker/webhook flow to real-DB + HTTP-fake integration tests in ≤ 6 bullets.
3. **Tests first (add only):** write integration tests using synthetic patient fixtures (`+9199999000xx`) and deterministic `Clock`/ID injectors; verify clean setup/teardown between tests so tests are order-independent.
4. **Fix integration wiring bugs only if uncovered:** report any real handler/SQL mismatch; never weaken assertions.
5. **Verify:** run the full integration suite against a clean migrated PostgreSQL DB, format, lint, typecheck, and `npm audit`.
6. **Self-review:** ensure zero calls to live WhatsApp URLs, zero test-order coupling, and clean test isolation.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`.
- Standards for this stage: `02-STANDARDS.md §S7` (real PostgreSQL, HTTP-edge fakes only, deterministic clock/IDs, synthetic payloads).
- **Anti-cheating rules:** never mock `issueToken`/`operateToken`/Prisma/WhatsApp adapter under test, never skip/delete existing tests, never lift expected outputs blindly, never use `sleep` waits, and never swallow errors.
- Do not build: browser E2E flows (`52`) or negative-security suite (`53` runs separately in a fresh chat).

## Acceptance (done means)
- [ ] Integration suite runs against real migrated PostgreSQL with isolated cleanup between tests.
- [ ] WhatsApp tests hit a local HTTP fake with synthetic payloads covering 200 accepted, 4xx/5xx/timeout `failed`, and signed delivery webhook `delivered`/`failed`.
- [ ] Full `CQ-F1-P/F` through `CQ-F4-P/F` service/route behavior passes end-to-end at API + DB boundary.
- [ ] Format, lint, typecheck, integration tests, and `npm audit` pass; `ai-prompts/_state/PROGRESS.md` updated.

## Failure budget
If DB test isolation causes lock contention or route tests flake after 3 attempts, stop and report exact fixture/pool diagnostics without adding `sleep` retries.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact DB setup + integration test commands & outputs, (3) case IDs covered (`CQ-F1`–`CQ-F4`), (4) new dependencies ("none"), (5) assumptions, (6) open questions, (7) **human review focus** (DB test isolation, HTTP fake fidelity, any wiring bugs fixed). Propose Conventional Commit (`test(integration): verify API, PostgreSQL, and WhatsApp boundary`) and PR description.

## Stop and ask if
- Local/CI PostgreSQL is unavailable or `INTEGRATION_CONTRACT_WHATSAPP.md` lacks payload details needed for synthetic contract fixtures.
- A failing integration test requires modifying `SCOPE.md` behavior.
