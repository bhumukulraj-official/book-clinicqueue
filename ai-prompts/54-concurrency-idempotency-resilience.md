# 54 — Concurrency, Idempotency & Resilience Tests · ClinicQueue

**Stage:** Test  
**Mode:** Agent · **Fresh chat:** no  
**Run after:** `53-negative-security-privacy-tests.md`  
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S5`, `§S6`, `§S7`), `ai-prompts/_state/SPEC-LOCK.md`, `docs/product/PILOT_SPEC.md`, `docs/engineering/TESTING_STRATEGY.md` (`§State, concurrency and provider checks`), `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`  
**Anchor:** `51-integration-tests.md`  
**Gate:** none  
**Human inputs needed:** Local/CI PostgreSQL test DB  
**Produces:** Deterministic concurrency, replay, timeout, and reconnect tests (`tests/resilience/...`), update to `ai-prompts/_state/PROGRESS.md`

## Role
Senior distributed-systems/QA engineer proving ClinicQueue's race, replay, provider-timeout, and display-reconnect guarantees against real PostgreSQL.

## Context
- `TESTING_STRATEGY.md §State, concurrency and provider checks`:
  1. Two reception sessions acting concurrently on the same token/queue (`CQ-F3-F` — optimistic version guard returns `409` without silent overwrite; single serving token invariant holds).
  2. Parallel/replayed token issues (`CQ-F1-F` — unique daily sequence allocation under concurrency; same idempotency key returns original token without advancing sequence).
  3. Notification replay, ETA fluctuation non-repeat, and `ProviderEvent.providerEventId` callback replay (`CQ-F4-F` — never sends twice).
  4. WhatsApp HTTP timeout / 5xx error leaves `failed` + scheduled `nextAttemptAt` backoff (`CQ-F4-F`).
  5. Display reconnect reloads authoritative `queueVersion` and clears/activates `DISPLAY_STALE_AFTER_SECONDS` cleanly (`CQ-F2-P`, `CQ-F2-F`).
- `02-STANDARDS.md §S7`: Deterministic injected `Clock` and `IdGenerator` — zero `sleep` calls.

## Task
Implement deterministic tests using `Promise.all` against real PostgreSQL transactions, an HTTP fake simulating slow/failing WhatsApp responses, and injectable clock stepping for stale display & retry backoff.

## Process
1. **Explore (read-only):** inspect transaction/locking code in `F1`/`F3`/`F4`/`30`/`35`/`36` and `TESTING_STRATEGY.md`.
2. **Plan:** enumerate the 6 concurrency/replay/resilience scenarios and exact deterministic clock/HTTP-fake hooks in ≤ 6 bullets.
3. **Tests first (add only):** write failing or strict behavioral concurrency/replay tests covering all 6 scenarios with `CQ-F1-F`, `CQ-F2-P/F`, `CQ-F3-F`, `CQ-F4-F` tags.
4. **Fix genuine race/idempotency bugs only if exposed:** report any transactional isolation fix; never drop assertions or change concurrency expectations.
5. **Verify:** execute the resilience test suite multiple runs in sequence (`vitest --run` × 3) to confirm zero flakiness, plus format, lint, typecheck, and `npm audit`.
6. **Self-review:** confirm zero `sleep` waits, deterministic clock usage, and clean DB reset.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`.
- Standards for this stage: `02-STANDARDS.md §S5/S6/S7` (atomic transactions, 409 conflict, idempotency persistence, timeouts + backoff, deterministic clock/IDs).
- **Anti-cheating rules:** never serialize concurrent test promises with `await` to hide a race, never catch and ignore `409`/serialization errors silently unless asserted, never add `skip`/`only`, and never use `setTimeout` sleeps.
- Do not build: distributed locking services or Redis clusters (`ADR-001`).

## Acceptance (done means)
- [ ] Concurrent `call`/`start`/`finish` from two reception sessions leaves exactly 1 winner and 1 `409` loser; single-serving invariant holds.
- [ ] Concurrent token issue produces unique sequential `tokenNumber`s; idempotent retry returns original token without extra sequence increment.
- [ ] Replayed notification trigger, ETA change, and duplicate webhook `providerEventId` never double-send or corrupt state.
- [ ] WhatsApp timeout/5xx maps cleanly to `failed`/`nextAttemptAt`; deterministic clock advances trigger & clear display stale banner.
- [ ] Format, lint, typecheck, repeated test runs, and `npm audit` pass; `ai-prompts/_state/PROGRESS.md` updated.

## Failure budget
If PostgreSQL serialization retries or connection-pool timeouts make concurrent tests non-deterministic after 3 attempts, stop and report exact isolation level and pool config.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands & repeat-run outputs, (3) case IDs covered (`CQ-F1-F`, `CQ-F2-P/F`, `CQ-F3-F`, `CQ-F4-F`, `§State/Concurrency`), (4) new dependencies ("none"), (5) any race condition fixed, (6) open questions, (7) **human review focus** (DB lock/version behavior, `Promise.all` race assertions, deterministic clock setup). Propose Conventional Commit (`test(resilience): add concurrency, replay, timeout, and reconnect tests`) and PR description.

## Stop and ask if
- A real race condition requires changing schema constraints or `ADR-002` locking strategy.
- `CQ-01`–`CQ-04` leaves an ambiguity about concurrent behavior not resolved in `_state/SPEC-LOCK.md`.
