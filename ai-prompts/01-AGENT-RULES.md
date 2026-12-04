# ClinicQueue — Agent Rules (save as `AGENTS.md` in `12-scaffold`)

**Product:** ClinicQueue — bounded single-clinic OPD token queue, anonymous live display (`F2`), reception queue operations (`F1`, `F3`), and opt-in estimated-turn WhatsApp alerts (`F4`).
**Stack:** TypeScript, Next.js full-stack app, PostgreSQL (proposed Prisma ORM), bounded notification worker (`npm run worker`), polling or SSE display (`CQ-03`).

## Doc Map
- Product behavior & open decisions (`CQ-01`–`CQ-06`): `docs/product/PILOT_SPEC.md`, `docs/product/PRD.md`
- Commercial fence & exclusions: `docs/product/SCOPE.md`
- Architecture, tables, & ADRs: `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/ADR-001..004`
- WhatsApp rules: `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`
- Acceptance cases (`CQ-F1..F4`) & evidence: `docs/engineering/TESTING_STRATEGY.md`
- Deploy, env vars, & runbook: `docs/operations/DEPLOYMENT.md`
- Standards & working ledger: `ai-prompts/02-STANDARDS.md`, `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `ai-prompts/_state/PROGRESS.md`

## Commands (run real commands; never invent)
- Install: `npm ci` · Dev: `[FILL AFTER 12-scaffold]` · Worker: `[FILL AFTER 12-scaffold, proposed npm run worker]`
- Format: `[FILL AFTER 12-scaffold]` · Lint: `[FILL AFTER 12-scaffold]` · Typecheck: `[FILL AFTER 12-scaffold]`
- Unit / Integration / E2E / Audit: `[FILL AFTER 12-scaffold]`

## Style & Human-Code Rules
- **Mirror local code:** match nearest module, then the `F1` golden example (`20-feature-F1.md`).
- **Domain vocabulary:** use `clinic`, `queue`, `token`, `tokenNumber`, `reception`, `display`, `waiting`, `called`, `serving`, `completed`, `skipped`, `notification`, `consent`, `contactRef`, `queueEvent` — never `data`, `item`, `manager`, `helper`, `utils`.
- **Simplicity:** small plain functions and plain data; no single-use abstractions, class hierarchies, DI containers, or unrequested config; tolerate small duplication until the third use.
- **Types & errors:** strict TypeScript, zero `any` or unjustified casts; validate at boundaries with schemas; fail closed; no catch-and-ignore or defensive dead branches.
- **Comments:** explain non-obvious *why* or invariant tags (`// CQ-F3: stale version returns 409`); no narration, banner dividers, emojis, commented-out code, ownerless TODOs, or AI mentions.
- **Change discipline:** minimal focused diffs; zero drive-by refactors; verify every package before adding (`02-STANDARDS.md §S2`); read installed types rather than guessing APIs.

## Privacy, Security & Do-Not-Build Non-Negotiables
- **Never expose PII on display or logs:** patient `contactRef` (E.164 phone), names, and provider tokens must never reach public browser payloads, display projections, or logs.
- **Server-side enforcement:** verify reception session, clinic scope, legal state transitions, optimistic concurrency versions, and idempotency keys on the server.
- **Honest states:** ETA is always labelled an operational estimate; WhatsApp failures leave `failed`, never false `sent`/`delivered`; stale display is labelled stale.
- **Do not build:** clinical diagnosis, EMR/hospital integrations, guaranteed 10-min ETA, unapproved notification channels, inbound WhatsApp queue control, native apps, multi-tenant admin, payments, LLM calls, file uploads, patient login accounts.
- **No legal compliance claims:** build technical controls per `02-STANDARDS.md`; never claim the app "is compliant" or "is secure".

## Protected Files (do not edit unless current prompt's *Produces* lists them)
- `AGENTS.md`, `.cursor/rules/**`, `.github/workflows/**`, `Dockerfile*`, `docker-compose*`, `package.json` scripts (`postinstall`/`prepare`/`prebuild`), lockfiles (outside approved `93`/`12` updates), lint/format/TS config, `.env*`, applied DB migrations, existing tests (add only; never edit/skip/delete to pass).
- Never edit `docs/**` (except `docs/engineering/TEST_EVIDENCE.md` in `55` or handover docs in `72`) or `internal-files/**`.

## Tests & Verification
- Tests follow Arrange–Act–Assert, embed case IDs (`CQ-F1-P`, etc.) in behavior names, use real PostgreSQL for integration and fakes only at HTTP/clock/random boundaries. Never add `skip`/`only`/`xfail`.
- **Done (`02-STANDARDS.md §S9`):** all format, lint, typecheck, test, and audit commands pass with pasted real output + clean self-review + `_state/PROGRESS.md` updated.
- **Verification report format:** (1) files changed, (2) exact commands & results, (3) case IDs covered, (4) new dependencies ("none" expected), (5) assumptions, (6) open questions, (7) human review focus, plus Conventional Commit message & PR description.

## Escalation
- Stop and ask on: open decisions (`CQ-01`–`CQ-06`, `MINORS`) not locked in `_state/SPEC-LOCK.md`, doc contradictions, missing sandbox credentials, scope creep, unapproved dependencies, or anything touching production or real patient phone numbers.
