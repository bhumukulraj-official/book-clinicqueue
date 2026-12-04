# 16 — Cross-Cutting Foundations · ClinicQueue

**Stage:** Start (**MUST run BEFORE any `20+` feature prompt**)  
**Mode:** Agent · **Fresh chat:** no  
**Run after:** `15-auth-permissions.md` (DB schema and auth guards exist)  
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S5`, `§S6`), `ai-prompts/_state/PLAN.md`, `docs/architecture/ARCHITECTURE.md`, `docs/operations/DEPLOYMENT.md`  
**Anchor:** `15-auth-permissions.md` auth/route modules  
**Gate:** none  
**Human inputs needed:** none  
**Produces:** Shared `env` schema, structured JSON logger with PII/secret redactor, `requestId` & security headers middleware, uniform error envelope, `/api/health/live` & `/api/health/ready`, clock/ID injection helpers, optimistic-version (`409`) & idempotency helpers, update to `ai-prompts/_state/PROGRESS.md`

## Role
Staff TypeScript engineer establishing ClinicQueue's shared runtime infrastructure so `F1`–`F4` never reinvent validation, logging, redaction, or concurrency guards.

## Context
- `DEPLOYMENT.md` lists required env vars (`APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET`, `QUEUE_TIME_ZONE`, `TOKEN_PREFIX`, `TOKEN_DAILY_RESET`, `QUEUE_OPEN_TIME`, `QUEUE_CLOSE_TIME`, `PUBLIC_DISPLAY_FIELDS`, `ETA_WORDING`, `DISPLAY_STALE_AFTER_SECONDS`, `WHATSAPP_*`, `NOTIFICATION_MAX_ATTEMPTS`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL`).
- `02-STANDARDS.md §S1/S5/S6/S7` require startup env validation, stdout JSON logs that redact `contactRef`/phones/tokens/cookies, `{ error: { code, message, details? }, requestId }` envelope, health checks, security headers, injectable clock/ID sources, version conflict (`409`) checks, and idempotency persistence.

## Task
Build the shared `src/lib/` (or planned path) foundation modules, `/api/health/live`, `/api/health/ready`, and security headers config, with unit and route tests verifying redaction, fail-fast env parsing, error envelopes, and deterministic clock/ID utilities.

## Process
1. **Explore (read-only):** inspect `PLAN.md`, `.env.example`, `DEPLOYMENT.md`, and `14`/`15` code.
2. **Plan:** list the exact foundation modules, redacted fields, health checks, and headers in ≤ 6 bullets.
3. **Tests first:** write unit/integration tests proving: invalid env fails fast with clear field name (never printing secret values); logger redacts E.164/10-digit phone numbers, `contactRef`, `authorization`, `cookie`, and `WHATSAPP_ACCESS_TOKEN`; error helper maps validation (`400`/`422`), auth (`401`/`403`), conflict (`409`), rate limit (`429`) cleanly without stack traces; `/api/health/ready` checks PostgreSQL without leaking DB URLs; security headers exist on responses. Confirm tests fail first.
4. **Implement:** write env schema, redacting logger, `requestId` helper, error envelope & HTTP mapper, security headers (`CSP`, `HSTS`, `X-Content-Type-Options`, `Referrer-Policy`, `frame-ancestors`), health endpoints, injectable `Clock`/`IdGenerator`, and transaction/idempotency/version-guard primitives.
5. **Verify:** run unit + integration tests, format, lint, typecheck, and `npm audit`.
6. **Self-review:** check no feature (`F1`–`F4`) logic leaked in and zero secrets appear in test fixtures or logs.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`. Keep modules small, plain functions/types; no class hierarchies or DI containers.
- Standards for this stage: `02-STANDARDS.md §S1/S5/S6/S7` (ASVS V13/V14/V16, fail-fast env, redaction, security headers, deterministic clock/ID, standard error envelope).
- Do not build: `F1`–`F4` business logic (`20`–`23`), WhatsApp HTTP client (`30`), or UI screens beyond layout/headers.
- Never allow error responses to expose stack traces, SQL errors, or provider payloads to callers.

## Acceptance (done means)
- [ ] Startup env validation covers all `DEPLOYMENT.md` keys and fails cleanly on invalid/missing vars.
- [ ] Logger outputs structured JSON with `requestId` and demonstrably redacts phone numbers, `contactRef`, tokens, and cookies.
- [ ] `/api/health/live` and `/api/health/ready` return status without exposing config/PII.
- [ ] Error envelope, security headers, injectable clock/ID, version-guard (`409`), and idempotency helpers are tested and ready for `20-feature-F1.md`.
- [ ] Format, lint, typecheck, tests, and `npm audit` pass; `ai-prompts/_state/PROGRESS.md` updated.

## Failure budget
If Next.js middleware headers or env-startup loading conflicts with build-time static analysis after 3 focused attempts, stop and report the exact Next.js constraint rather than disabling CSP or env checks.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands & outputs, (3) case IDs/checks covered (`TESTING_STRATEGY §Security/Ops` logging/config baseline), (4) new dependencies ("none"), (5) assumptions, (6) open questions, (7) **human review focus** (redactor patterns, CSP/security headers, error mapper, version/idempotency helpers). Propose Conventional Commit (`feat(core): add env validation, redacting logger, headers, and API foundations`) and PR description.

## Stop and ask if
- Any required `DEPLOYMENT.md` env variable conflicts with `_state/SPEC-LOCK.md` or hosting constraints.
- Security header policy (e.g., kiosk framing for `F2`) requires an explicit `CQ-03` override.
