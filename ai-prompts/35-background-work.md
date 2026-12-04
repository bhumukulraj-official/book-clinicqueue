# 35 — Bounded Notification Worker & Scheduled Jobs · ClinicQueue

**Stage:** Build  
**Mode:** Plan then Agent · **Fresh chat:** no  
**Run after:** `30-integration-whatsapp.md` (WhatsApp sender & webhook exist)  
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S3`, `§S5`, `§S6`, `§S7`), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/ADR-001-stack.md`, `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `docs/operations/DEPLOYMENT.md`  
**Anchor:** `20-feature-F1.md` & `30-integration-whatsapp.md`  
**Gate:** `CQ-01`, `CQ-03`, `CQ-04` (daily sequence reset time, ETA trigger, retry policy closed or approved assumptions in `_state/SPEC-LOCK.md`)  
**Human inputs needed:** none (local DB & WhatsApp HTTP fake)  
**Produces:** `npm run worker` entrypoint, poll/dispatch loop, jittered exponential backoff & dead-letter (`failed`) handling, daily queue maintenance/retention job hook, worker unit + integration tests, update to `ai-prompts/_state/PROGRESS.md`

## Role
Senior Node.js/PostgreSQL systems engineer building ClinicQueue's bounded background notification worker (`npm run worker`) and scheduled maintenance jobs.

## Context
- `ADR-001` & `DEPLOYMENT.md`: One bounded worker (`npm run worker`) computes ETA eligibility, dispatches opted-in WhatsApp notifications, and updates `Notification` state (`queued` → `sent` / `failed` / `opted_out`) using `NOTIFICATION_MAX_ATTEMPTS`.
- **Invariants (`INTEGRATION_CONTRACT_WHATSAPP.md`, `PILOT_SPEC.md`):** Bounded backoff with jitter for transient errors; permanent failures (invalid recipient, denied template) stop immediately in `failed` for reception review; worker **cannot** mutate `Token` status or `ConsentRecord`; old jobs beyond active day/opted-out are suppressed cleanly.
- `02-STANDARDS.md §S5`: Processes are stateless and shut down gracefully on `SIGTERM`/`SIGINT` without dropping in-flight DB updates; no unauthenticated admin HTTP endpoints.

## Task
Implement `npm run worker` (single-tick runner + bounded loop for production, injectable `Clock`/sleep-free tick for tests) handling ETA notification evaluation, transient vs permanent WhatsApp retry scheduling (`nextAttemptAt`), dead-letter marking when `attempts >= NOTIFICATION_MAX_ATTEMPTS`, graceful shutdown, and CLI hooks for daily reset (`CQ-01`) / retention (`39`).

## Process
1. **Explore (read-only):** inspect `23-feature-F4.md`, `30-integration-whatsapp.md`, `SPEC-LOCK.md`, and `DEPLOYMENT.md` (`NOTIFICATION_MAX_ATTEMPTS`).
2. **Plan:** describe worker tick steps, row claiming (`FOR UPDATE SKIP LOCKED` or atomic claim), backoff math, permanent-failure cutoff, and CLI hooks in ≤ 6 bullets.
3. **Tests first:** write unit tests (jittered exponential backoff calculation, transient vs permanent error classifier, max-attempt dead-letter cutoff) and real-DB integration tests (`CQ-F4-P`, `CQ-F4-F`, `§State/Concurrency`: worker sends eligible token once, transient failure schedules `nextAttemptAt`, permanent failure stops immediately at `failed`, opted-out/completed token never sends, worker cannot call token transitions). Confirm tests fail first.
4. **Implement:** add pure retry/backoff calculator, single-tick processor (`runWorkerTick`), CLI daemon (`npm run worker`) with `SIGTERM`/`SIGINT` drain, and daily sequence/retention CLI runner.
5. **Verify:** run unit + integration tests, format, lint, typecheck, and `npm audit`. Verify `npm run worker -- --once` works against test DB.
6. **Self-review:** verify zero `Token` writes inside worker code, zero `contactRef` in worker logs, and bounded memory/DB connection usage.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md` and mirror `20-feature-F1.md` separation of pure logic vs DB service.
- Standards for this stage: `02-STANDARDS.md §S1/S5/S6/S7` (graceful shutdown, bounded backoff + jitter, deterministic clock injection in tests, zero PII in logs, CLI admin scripts only).
- Do not build: Redis/RabbitMQ/BullMQ brokers (`ADR-001` keeps PostgreSQL only), scheduled marketing campaigns, or HTTP endpoints to trigger worker admin actions without reception auth.

## Acceptance (done means)
- [ ] `npm run worker` executes cleanly, drains on `SIGTERM`/`SIGINT`, and processes queued/due notifications using PostgreSQL without Redis.
- [ ] Transient errors schedule `nextAttemptAt` with capped jittered backoff until `NOTIFICATION_MAX_ATTEMPTS`; permanent errors stop immediately in `failed`.
- [ ] Worker never alters `Token.status` or `ConsentRecord`, and logs zero phone numbers or secrets.
- [ ] Tests (`CQ-F4-P`, `CQ-F4-F`, backoff/dead-letter), format, lint, typecheck, and `npm audit` pass.
- [ ] `ai-prompts/_state/PROGRESS.md` updated.

## Failure budget
If concurrent worker ticks double-send a notification or graceful shutdown hangs after 3 attempts, stop and report the exact DB locking/signal behavior.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands & outputs, (3) case IDs covered (`CQ-F4-P`, `CQ-F4-F`, `§State/Concurrency`), (4) new dependencies ("none"), (5) assumptions (`CQ-01`/`CQ-03`/`CQ-04`), (6) open questions, (7) **human review focus** (atomic job claiming, permanent-vs-transient failure handling, `SIGTERM` drain, read-only `Token` boundary). Propose Conventional Commit (`feat(worker): add bounded notification worker and retry backoff`) and PR description.

## Stop and ask if
- `CQ-01` (daily reset behavior), `CQ-03` (ETA trigger), or `CQ-04` (`NOTIFICATION_MAX_ATTEMPTS` / permanent error list) is missing from `_state/SPEC-LOCK.md`.
- Someone suggests adding Redis or an external queue broker (`SCOPE.md` / `ADR-001`).
