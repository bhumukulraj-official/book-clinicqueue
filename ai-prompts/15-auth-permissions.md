# 15 — Reception Auth, Sessions & Role Scoping · ClinicQueue

**Stage:** Start  
**Mode:** Agent · **Fresh chat:** no  
**Run after:** `14-data-model.md` (DB schema and migrations exist)  
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S6`), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/ADR-003-auth.md`, `docs/product/PILOT_SPEC.md`  
**Anchor:** `14-data-model.md` schema files  
**Gate:** `CQ-05` (reception roles/permissions closed or approved assumption in `_state/SPEC-LOCK.md`)  
**Human inputs needed:** none (uses test credentials / synthetic reception user)  
**Produces:** Reception authentication, session management, CSRF & rate-limit guards, role/clinic-scope middleware/helpers, auth denial tests, update to `ai-prompts/_state/PROGRESS.md`

## Role
Senior application-security engineer implementing ClinicQueue's single-clinic reception authentication and strict server-side role boundaries.

## Context
- `ADR-003` defines four actors: **Reception/operator** (configures queue, issues/operates tokens, views/retries notifications), **Public display viewer** (anonymous token projection only), **Patient/token holder** (no login account; receives opt-in alert, views public display), **Worker/service** (computes ETA, sends alerts; cannot operate tokens or change queue config).
- `02-STANDARDS.md §S1` (ASVS L2 V6/V7/V8) mandates deny-by-default server auth, Argon2id/bcrypt password hashing, `HttpOnly`/`Secure`/`SameSite` cookies, session rotation on login, server-side logout invalidation, CSRF protection on cookie mutations, login rate limiting, and `businessId` ownership checks.
- Cross-clinic queue/token access must fail closed (`PILOT_SPEC.md` §F1–F3).

## Task
Implement reception login/logout/session resolution, password hashing, CSRF protection, login rate limiting, and server-side authorization guards (`requireReception(businessId)`, `requireWorkerScope()`, public anonymous route boundary), plus denial-path tests for every forbidden role and cross-clinic access.

## Process
1. **Explore (read-only):** inspect `SPEC-LOCK.md` (`CQ-05`), `ADR-003-auth.md`, `PLAN.md`, and the DB user/session schema from `14`.
2. **Plan:** summarize auth mechanism, cookie flags, session table/rotation, CSRF token flow, rate limit, and denial tests in ≤ 6 bullets.
3. **Tests first:** write integration tests proving: valid reception login sets `HttpOnly`/`SameSite` cookie and rotates session ID; wrong password fails with rate-limit enforcement; logout invalidates session server-side; cookie mutation without CSRF fails `403`; anonymous/public/worker cannot pass `requireReception`; cross-clinic `businessId` fails `403`/`404` and emits `AuditEntry`. Confirm tests fail before code.
4. **Implement:** write minimal auth/session/CSRF/scope modules and `/api/auth/login` + `/api/auth/logout` + login UI/form (supporting paste and password managers per `02-STANDARDS.md §S4`).
5. **Verify:** run all auth/denial tests, format, lint, typecheck, and `npm audit`.
6. **Self-review:** verify zero plaintext passwords, zero session tokens in logs, and fail-closed defaults on all non-public routes.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`.
- Standards for this stage: `02-STANDARDS.md §S1/S4/S6` (ASVS V6/V7/V8 L2, Argon2id/bcrypt, CSRF, rate limit, login allows paste/password managers, `AuditEntry` on failed logins/denials without leaking secrets).
- Do not build: patient registration/login accounts (`ADR-003`), OAuth/social logins unless `CQ-05` explicitly requires one, multi-clinic tenant switching UI, or custom crypto.
- Never bypass auth checks via query parameters or client-supplied `role`/`businessId` headers.

## Acceptance (done means)
- [ ] Passwords hashed with Argon2id (or bcrypt) and verified in constant time; sessions rotate on login and invalidate server-side on logout.
- [ ] Cookie-authenticated mutations verify CSRF tokens; login endpoint rate-limits brute force.
- [ ] `requireReception` enforces clinic `businessId` scope; worker scope cannot pass reception guards; anonymous requests fail `401`.
- [ ] Denied attempts log structured events + `AuditEntry` without credentials or PII.
- [ ] Denial tests (`TESTING_STRATEGY §Security/Ops`, `CQ-F1-F`, `CQ-F3-F` auth paths), format, lint, typecheck, and `npm audit` pass.
- [ ] `ai-prompts/_state/PROGRESS.md` updated.

## Failure budget
If Argon2id native bindings fail on the build platform or session/CSRF tests fail after 3 attempts, stop and ask before substituting hashing algorithms or relaxing CSRF checks.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands & test outputs, (3) case IDs/checks covered (`CQ-F1-F`/`CQ-F3-F` auth denials, `§Security/Ops`), (4) new dependencies (only if approved in `PLAN.md`), (5) assumptions, (6) open questions, (7) **human review focus** (session storage, cookie flags, CSRF logic, `requireReception` guard). Propose Conventional Commit (`feat(auth): add reception session auth, CSRF, and role scoping`) and PR description.

## Stop and ask if
- `CQ-05` reception roles/permissions have neither a client decision nor an approved assumption in `_state/SPEC-LOCK.md`.
- An unapproved auth dependency is needed.
