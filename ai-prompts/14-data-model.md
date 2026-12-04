# 14 — PostgreSQL Data Model & Migrations · ClinicQueue

**Stage:** Start  
**Mode:** Agent · **Fresh chat:** no  
**Run after:** `13-ci-guardrails.md` (`_state/PLAN.md` approved; scaffold & CI exist)  
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S3`, `§S6`), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/ADR-002-data.md`, `docs/product/PILOT_SPEC.md`  
**Anchor:** `package.json`  
**Gate:** `CQ-01`, `CQ-02` (closed or approved assumptions in `_state/SPEC-LOCK.md`)  
**Human inputs needed:** Local/test PostgreSQL `DATABASE_URL` (no production DB)  
**Produces:** DB schema, initial migration, synthetic seed script, schema constraint tests, update to `ai-prompts/_state/PROGRESS.md`

## Role
Senior PostgreSQL/ORM engineer modeling ClinicQueue's single-clinic queue, token, notification, consent, and audit tables with database-level invariants.

## Context
- `ADR-002` and `ARCHITECTURE.md` specify PostgreSQL tables: `Queue`, `Token`, `QueueEvent`, `Notification`, `ProviderEvent`, and `AuditEntry`.
- `02-STANDARDS.md §S3` requires structured DPDP consent capture (`ConsentRecord` or equivalent columns: subject, purpose `turn_alert`, `noticeVersion`, `templateVersion`, channel, affirmative boolean, granted/withdrawn timestamps) and retention/anonymization support.
- `PILOT_SPEC.md` and `ADR-002` reference both `queue version` and `Token.version`; store optimistic-concurrency `version` integers on both `Queue` and `Token`.
- All timestamps use UTC `timestamptz`; public IDs are opaque (UUID/CUID); `contactRef` is E.164 phone stored separately from any public projection.

## Task
Implement the PostgreSQL schema, initial reversible migration, foreign-key/hot-lookup indexes, check/unique constraints, and a synthetic seed script (`1` test clinic queue + synthetic tokens with fake `+9199999000xx` contacts) verified against a real test PostgreSQL database.

## Process
1. **Explore (read-only):** inspect `PLAN.md`, `SPEC-LOCK.md` (`CQ-01`/`CQ-02`), `ADR-002-data.md`, and `ARCHITECTURE.md`.
2. **Plan:** summarize table relationships, unique constraints, indexes, and enum/check values in ≤ 6 bullets.
3. **Tests first:** write integration tests against a disposable PostgreSQL schema proving: duplicate `(queueId, businessDate, tokenNumber)` fails, duplicate `Token.idempotencyKey` fails, duplicate `Notification.idempotencyKey` fails, duplicate `ProviderEvent.providerEventId` fails, and valid synthetic seed inserts cleanly. Confirm tests fail before schema/migration exists.
4. **Implement:** define schema (`Queue`, `Token`, `QueueEvent`, `Notification`, `ProviderEvent`, `AuditEntry`, `ConsentRecord`, plus `ReceptionUser`/`Session` if needed by `15`), generate migration, add DB-level check constraints (token status in `waiting|called|serving|completed|skipped`, notification status in `queued|sent|delivered|failed|opted_out`), and create synthetic seed script.
5. **Verify:** run migration on clean test DB, run seed, run constraint tests + format/lint/typecheck/`npm audit`. Confirm rollback/down steps are documented.
6. **Self-review:** confirm zero real patient data, zero clinical/diagnosis columns, and zero unindexed foreign keys.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`. Do not modify already-applied migrations once committed.
- Standards for this stage: `02-STANDARDS.md §S3/S6` (opaque IDs, `timestamptz`, DB-enforced uniqueness & check constraints, indexed FKs, structured consent & anonymization fields).
- Do not build: clinical notes/diagnosis columns, payment/invoice tables, multi-tenant org billing tables, or patient login accounts (`ADR-003`).
- Use only clearly synthetic clinic names and fake E.164 numbers (`+919999900001`–`+919999900099`).

## Acceptance (done means)
- [ ] Schema covers `Queue`, `Token`, `QueueEvent`, `Notification`, `ProviderEvent`, `AuditEntry`, and `ConsentRecord` with `businessId` scope.
- [ ] DB enforces `UNIQUE(queueId, businessDate, tokenNumber)`, `UNIQUE(Token.queueId, Token.idempotencyKey)` (nullable/partial if applicable), `UNIQUE(Notification.idempotencyKey)`, and `UNIQUE(ProviderEvent.providerEventId)`.
- [ ] `Queue.version` and `Token.version` exist for 409 optimistic concurrency; every FK and hot queue lookup is indexed.
- [ ] Migration runs cleanly forward on an empty test PostgreSQL DB and synthetic seed populates idempotently.
- [ ] Constraint integration tests, format, lint, typecheck, and `npm audit` pass.
- [ ] `ai-prompts/_state/PROGRESS.md` updated.

## Failure budget
If DB constraints, enum migrations, or test-DB connection fails after 3 attempts, stop and report exact SQL/ORM errors rather than removing DB uniqueness constraints.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact migration/test/lint commands & outputs, (3) case IDs supported (`CQ-F1`–`CQ-F4` schema invariants), (4) new dependencies ("none"), (5) assumptions (`CQ-01`/`CQ-02`), (6) open questions, (7) **human review focus** (migration SQL, unique/check constraints, consent/erasure columns). Propose Conventional Commit (`feat(db): add PostgreSQL schema, constraints, and synthetic seed`) and PR description.

## Stop and ask if
- `CQ-01` or `CQ-02` lacks both a closed decision and an approved assumption in `_state/SPEC-LOCK.md`.
- Any table requires a field for patient name, diagnosis, or payment processing.
