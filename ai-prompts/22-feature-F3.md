# 22 — Feature F3: Reception Call, Start, Skip, Recall & Finish · ClinicQueue

**Stage:** Build  
**Mode:** Plan then Agent · **Fresh chat:** no  
**Run after:** `20-feature-F1.md` (`F1` golden example exists)  
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S6`, `§S7`), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/product/PILOT_SPEC.md` (`§2 F3`, `§State and action rules`), `docs/architecture/ARCHITECTURE.md`, `docs/engineering/TESTING_STRATEGY.md` (`CQ-F3-P`, `CQ-F3-F`)  
**Anchor:** `F1` golden example files (`20-feature-F1.md`)  
**Gate:** `CQ-02` (call/start/skip/recall/finish action set, single active serving token per counter/queue rule, concurrent reception behavior closed or approved assumption in `_state/SPEC-LOCK.md`)  
**Human inputs needed:** none  
**Produces:** Token transition state machine, `operateToken` service, reception queue operation API & UI controls, unit + integration tests (`CQ-F3-P`, `CQ-F3-F`), update to `ai-prompts/_state/PROGRESS.md`

## Role
Senior full-stack engineer implementing ClinicQueue's F3 reception token lifecycle with atomic state transitions, version guards, and audit trail.

## Context
- `PILOT_SPEC.md §State and action rules` & `ARCHITECTURE.md`: legal transitions are `waiting → called` (`call`), `called → serving` (`start`), `serving → completed` (`finish`), `waiting/called → skipped` (`skip`), and `skipped → waiting` (`recall`, same token + audit, never a duplicate token).
- Note doc nuance (`SPEC-LOCK.md`): confirm via `CQ-02` whether `start` (`called → serving`) is an explicit reception button or combined per clinic workflow.
- Invariants: one active `serving` token per counter/queue rule (`CQ-02`); `completed`/`skipped` tokens are not callable without `recall`; optimistic version guard (`Queue.version` / `Token.version`) returns `409 Conflict` so two reception sessions cannot silently overwrite each other; every transition writes `QueueEvent` + `AuditEntry` in one DB transaction.
- Empty waiting queue shows no call action and a true empty state. Patient, public, worker, and cross-clinic actors are denied.

## Task
Implement the pure token state-machine transition validator (`transitionToken`), transactional `operateToken` service (enforcing `CQ-02` active-serving rule, version guard `409`, `QueueEvent`, `AuditEntry`, and queue version increment), thin reception API route (`requireReception` + CSRF), and keyboard-accessible reception queue controls mirroring `20-feature-F1.md`.

## Process
1. **Explore (read-only):** inspect `F1` golden example, `SPEC-LOCK.md` (`CQ-02`), `PILOT_SPEC.md §F3`, and `14`/`15`/`16` helpers.
2. **Plan:** list every legal and illegal transition, concurrency/counter lock check, and files to add/update in ≤ 6 bullets.
3. **Tests first:** write unit tests covering **every** legal and illegal state transition (`waiting`, `called`, `serving`, `completed`, `skipped`), and real-DB integration tests for `CQ-F3-P` (`call` → `start` → `finish`; `skip` → `recall` → `call`) and `CQ-F3-F` (stale version returns `409` leaving state untouched, second `serving` token rejected under `CQ-02`, calling `completed`/`skipped` rejected, worker/public/patient/cross-clinic denied). Confirm tests fail first.
4. **Implement:** pure state-transition function, transactional service with version check + `QueueEvent` + `AuditEntry`, thin route handler, and reception operator panel UI (with conflict refresh prompt on `409` and no call button when empty).
5. **Verify:** run unit + integration tests, format, lint, typecheck, and `npm audit`.
6. **Self-review:** verify zero client-trusted state fields and confirm F1 style consistency.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md` and mirror `20-feature-F1.md`.
- Standards for this stage: `02-STANDARDS.md §S1/S6/S7` (server-side transition enforcement, DB transaction + 409 version guard, branch-complete state-machine tests, `AuditEntry` on transitions & denials).
- Do not build: notification sending (`23`/`30`), multi-doctor routing engine unless `CQ-02` explicitly defines counters, or bulk CSV edits.
- Never silently auto-overwrite a stale version; always fail closed with `409` and prompt reception to refresh.

## Acceptance (done means)
- [ ] `CQ-F3-P`: reception executes valid `call`, `start` (per `CQ-02`), `skip`, `recall`, and `finish` flows with `QueueEvent` and `AuditEntry`.
- [ ] `CQ-F3-F`: all illegal transitions, stale versions (`409`), extra `serving` tokens, and unauthorized/worker/cross-clinic attempts leave state unchanged.
- [ ] Unit tests cover every state pair `(from, action)` and integration tests cover `CQ-F3-P` / `CQ-F3-F` against PostgreSQL.
- [ ] Format, lint, typecheck, tests, and `npm audit` pass; `ai-prompts/_state/PROGRESS.md` updated.

## Failure budget
If concurrent DB row locking / version checks allow a race to create two `serving` tokens under test after 3 attempts, stop and report the exact SQL/Prisma isolation behavior.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands & outputs, (3) case IDs covered (`CQ-F3-P`, `CQ-F3-F`, `§State/Concurrency`), (4) new dependencies ("none"), (5) assumptions (`CQ-02`), (6) open questions, (7) **human review focus** (state transition matrix, `409` concurrency check, counter lock, `AuditEntry`). Propose Conventional Commit (`feat(f3): add reception queue transitions with version guard`) and PR description.

## Stop and ask if
- `CQ-02` (whether `start` is separate from `call`, counter count, recall limits) is missing from `_state/SPEC-LOCK.md`.
- A requested queue rule requires clinical triage or priority override not in `PILOT_SPEC.md`.
