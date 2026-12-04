# 72 — Handover Documentation Pack (As-Built) · ClinicQueue

**Stage:** Ship  
**Mode:** Agent · **Fresh chat:** no  
**Run after:** `71-backup-restore-runbook.md`  
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S3`, `§S8`, `§S13`), `ai-prompts/_state/SPEC-LOCK.md`, `docs/handover/HANDOVER.md`, `docs/operations/DEPLOYMENT.md`, `docs/product/SCOPE.md`, `63` audit output, actual codebase (`package.json`, schema, routes, worker)  
**Anchor:** Actual built codebase & `docs/handover/HANDOVER.md`  
**Gate:** `CQ-05` (acceptance owner & retention owner noted in `_state/SPEC-LOCK.md`)  
**Human inputs needed:** Human confirmation of secret rotation checklist & client-owned processor accounts (`HANDOVER.md`)  
**Produces:** `docs/handover/AS_BUILT_ARCHITECTURE.md`, `docs/handover/DATA_INVENTORY_AND_PROCESSORS.md`, `docs/handover/DEPENDENCY_AND_LICENSE_REGISTER.md`, `docs/operations/HANDOVER_RUNBOOK.md`, `CHANGELOG.md` (Keep a Changelog 1.1.0, `0.x`), update to `ai-prompts/_state/PROGRESS.md`

## Role
Senior technical writer & engineer assembling ClinicQueue's factual, as-built client handover bundle.

## Context
- `HANDOVER.md` requires transferring: real source, lockfile, actual commands, worker config, redacted `.env.example`, migrations, WhatsApp setup, synthetic fixtures, known limitations, secret-rotation procedure, and data/retention obligations — while keeping the truthful description (`proposed/pilot ClinicQueue` until client acceptance).
- `02-STANDARDS.md §S3/S8/S13`: Document **only what actually exists in the final code**, never aspirational plans. Include:
  1. As-built architecture, routes, worker (`npm run worker`), retention CLI, env vars (names only, zero secrets), and any new ADRs for deviations.
  2. DPDP Data Inventory (`contactRef`, `ConsentRecord`, `AuditEntry`, `ReceptionUser`) + Processors list (hosting provider, PostgreSQL provider, WhatsApp BSP + note on DPA/legal review).
  3. Dependency & licence register from `63-supply-chain-and-license-audit.md`.
  4. Secret rotation guide (`SESSION_SECRET`, `WHATSAPP_ACCESS_TOKEN`, `WHATSAPP_WEBHOOK_SECRET`, DB password, developer offboarding) per `HANDOVER.md §Source and access transfer procedure`.
  5. `CHANGELOG.md` in Keep a Changelog 1.1.0 (`0.x.y` — never `1.0.0` before M3 acceptance).

## Task
Inspect the built repo and produce the factual handover documents and `CHANGELOG.md`, verifying every route, table, script, env variable, processor, and known limitation directly against code.

## Process
1. **Explore (read-only):** inspect `package.json`, `.env.example`, schema, API routes, `worker/`, `docs/operations/BACKUP_RESTORE_DRILL.md`, `docs/operations/INCIDENT_RUNBOOK.md`, `63` audit, and `HANDOVER.md`.
2. **Plan:** map each handover artifact and confirm zero speculative features or aspirational claims in ≤ 6 bullets.
3. **Author handover pack:** write `AS_BUILT_ARCHITECTURE.md`, `DATA_INVENTORY_AND_PROCESSORS.md`, `DEPENDENCY_AND_LICENSE_REGISTER.md`, `HANDOVER_RUNBOOK.md` (including secret rotation & known limitations/open decisions), and `CHANGELOG.md` (`0.1.0` / current `0.x`).
4. **Verify:** cross-check every file path, npm script, env var name, and table column cited in the handover docs against the actual repository. Confirm zero secrets or real patient contacts appear.
5. **Update ledger:** update `ai-prompts/_state/PROGRESS.md`.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`. Do NOT edit `docs/handover/HANDOVER.md`, `docs/product/**`, or `internal-files/**` (`73` handles release gate proposals).
- Standards for this stage: `02-STANDARDS.md §S3/S8/S13` (Keep a Changelog 1.1.0, `0.x` SemVer before M3 sign-off, DPDP inventory & processor list, zero legal compliance claims).
- Never mark ClinicQueue "accepted", "delivered", "paid", or "compliant".

## Acceptance (done means)
- [ ] All 5 handover artifacts reflect verified facts from the final codebase (`routes`, `tables`, `npm scripts`, `env keys`, `dependencies`).
- [ ] DPDP data inventory names every personal-data field, purpose, retention period, and processor (flagged for client counsel DPA review).
- [ ] Secret rotation steps cover `SESSION_SECRET`, `WHATSAPP_*`, DB credentials, and removing studio developer access post-M3.
- [ ] `CHANGELOG.md` uses Keep a Changelog 1.1.0 format with `0.x` versioning; `ai-prompts/_state/PROGRESS.md` updated.

## Failure budget
If the codebase contains undocumented env vars, routes, or unapproved deviations from `docs/architecture/adr/` after checking, list them under **Known Limitations / Deviations** and flag for ADR creation rather than hiding them.

## Output contract
Finish with a **verification report**: (1) files created/changed, (2) factual cross-check commands run (`npm scripts`, routes, schema check), (3) handover deliverables mapped to `HANDOVER.md`, (4) new dependencies ("none"), (5) known limitations & open items documented, (6) items requiring client legal/owner input, (7) **human review focus** (secret rotation guide, data inventory, dependency licences, `CHANGELOG.md`). Propose Conventional Commit (`docs(handover): add as-built architecture, data inventory, and runbook`) and PR description.

## Stop and ask if
- Any feature deviation from `docs/architecture/adr/` lacks a recorded ADR (`02-STANDARDS.md §S13`).
- Any dependency licence or unresolved `61`/`62` finding still blocks handover.
