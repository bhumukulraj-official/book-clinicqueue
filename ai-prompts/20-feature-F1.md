# 20 — Feature F1: Issue Tokens (Golden Example) · ClinicQueue

**Stage:** Build  
**Mode:** Plan then Agent · **Fresh chat:** yes  
**Run after:** `16-cross-cutting-foundations.md` (auth, DB, logger, validation, idempotency, error envelope exist)  
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S3`, `§S6`, `§S7`), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/product/PILOT_SPEC.md` (`§2 F1`, `§State and action rules`), `docs/architecture/ARCHITECTURE.md`, `docs/engineering/TESTING_STRATEGY.md` (`CQ-F1-P`, `CQ-F1-F`)  
**Anchor:** none yet — **your result becomes the golden example, so keep it clean, idiomatic, and typical of how this codebase should look**  
**Gate:** `CQ-01` (token prefix, daily reset/sequence, queue open/close, duplicate-token rule closed or approved assumption in `_state/SPEC-LOCK.md`)  
**Human inputs needed:** none (uses test clinic & synthetic `+9199999000xx` contacts)  
**Produces:** F1 domain module (`issueToken`), thin Next.js reception route/action, reception issue-token UI slice, unit + integration tests (`CQ-F1-P`, `CQ-F1-F`), update to `ai-prompts/_state/PROGRESS.md`

## Role
Senior full-stack engineer implementing ClinicQueue's F1 token-issuing slice as the clean, idiomatic golden example for `F2`–`F4`.

## Context
- `PILOT_SPEC.md §2 F1`: Reception/operator issues a unique daily token in `waiting` state for an open queue/businessDate (`QUEUE_TIME_ZONE`), with optional patient `contactRef` (E.164) and explicit opt-in consent (`02-STANDARDS.md §S3`).
- `PILOT_SPEC.md §State and action rules`: Duplicate issue requests use idempotency keys and must not create duplicate tokens or consume sequence numbers on rejected closed-queue/invalid-contact/duplicate errors (unless `CQ-01` says otherwise).
- Roles: Only authenticated `Reception/operator` scoped to `businessId` may issue tokens (`CQ-F1-F`); patient, public, and worker are denied; cross-clinic access is denied.
- Later prompts (`21`, `22`, `23`) will copy this slice's file structure, pure domain logic separation, error mapping, and test style.

## Task
Implement `F1`: pure domain logic for daily sequence formatting, queue open-hours/status validation, duplicate-active-contact rule (`CQ-01`), and `issueToken` service wrapped in a PostgreSQL transaction creating `Token` (`waiting`), `QueueEvent`, `ConsentRecord` (if opted in), and `AuditEntry` (with `contactRef` redacted), plus thin API route and reception desk issue form.

## Process
1. **Explore (read-only):** read `PILOT_SPEC.md §F1`, `SPEC-LOCK.md` (`CQ-01`), `PLAN.md`, and `14`/`15`/`16` modules.
2. **Plan:** reply in ≤ 6 bullets with exact files, domain functions, DB transaction flow, and tests. Confirm `CQ-01` is unlocked.
3. **Tests first:** write unit tests (sequence formatting, open/closed queue check, contact/consent validation) and real-DB integration tests covering `CQ-F1-P` (valid issue with & without optional opted-in contact) and `CQ-F1-F` (closed queue, invalid phone, duplicate idempotency replay returns same token without incrementing sequence, duplicate active contact per `CQ-01`, unauthenticated/worker/cross-clinic denied). Verify tests fail first.
4. **Implement:** keep domain rules in pure functions (`src/domain/...`), DB/transaction orchestration in a service (`src/services/...`), thin route handler with Zod + `requireReception` + CSRF (`src/app/api/...`), and accessible reception UI form (no pre-ticked consent box per `§S3`).
5. **Verify:** run unit + integration tests, format, lint, typecheck, and `npm audit`. Confirm logs redact `contactRef`.
6. **Self-review:** prune dead helpers/over-abstraction so F1 is an exemplary minimal golden example.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`. Establish clean ClinicQueue domain naming (`issueToken`, `tokenNumber`, `businessDate`, `contactRef`).
- Standards for this stage: `02-STANDARDS.md §S1/S3/S6/S7` (server-side reception & `businessId` check, E.164 validation, standalone opt-in notice + un-ticked consent, DB transaction & idempotency key, PII-redacted `AuditEntry` & logs).
- Do not build: public display (`21`), call/skip/finish (`22`), WhatsApp sending (`23`/`30`), or clinical/patient-name fields (`SCOPE.md`).
- Never silently generate tokens when the queue is closed or contact validation fails.

## Acceptance (done means)
- [ ] `CQ-F1-P`: reception issues unique daily `waiting` token with approved `CQ-01` prefix/sequence and optional explicit `ConsentRecord`.
- [ ] `CQ-F1-F`: closed queue, invalid phone, consent without phone, duplicate idempotency replay, or unauthorized/cross-clinic actor behaves strictly per spec without wasting sequence numbers unexpectedly.
- [ ] Tests named after `CQ-F1-P` and `CQ-F1-F` pass at unit and real-DB integration levels; logs contain zero `contactRef` values.
- [ ] Format, lint, typecheck, tests, and `npm audit` pass.
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`CQ-F1-P` / `CQ-F1-F` status).

## Failure budget
If transactional sequence allocation under concurrent issue requests or Prisma/SQL constraints fail after 3 attempts, stop and report exact DB locking/error details.

## Output contract
Finish with a **verification report**: (1) files changed (marking the golden example files), (2) exact commands & outputs, (3) case IDs covered (`CQ-F1-P`, `CQ-F1-F`), (4) new dependencies ("none"), (5) assumptions (`CQ-01`), (6) open questions, (7) **human review focus** (transaction/sequence concurrency, idempotency replay, PII redaction, consent UI). Propose Conventional Commit (`feat(f1): implement clinic token issuing golden slice`) and PR description.

## Stop and ask if
- `CQ-01` (prefix, daily reset/sequence, open/close rule, duplicate-token rule) is not closed or approved in `_state/SPEC-LOCK.md`.
- A UI change needs a new npm dependency or patient-name field.
