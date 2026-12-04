# 10 — Discovery & Spec Lock · ClinicQueue

**Stage:** Start  
**Mode:** Plan then Agent (read-only analysis of repo docs; writes only `_state/`) · **Fresh chat:** yes  
**Run after:** None (first prompt in the lifecycle)  
**Attach / @-reference:** `README.md`, `docs/product/PILOT_SPEC.md`, `docs/product/PRD.md`, `docs/product/SCOPE.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/*`, `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `docs/engineering/TESTING_STRATEGY.md`, `docs/operations/DEPLOYMENT.md`, `docs/handover/HANDOVER.md`, `internal-files/*`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md`  
**Anchor:** none yet  
**Gate:** `CQ-01`, `CQ-02`, `CQ-03`, `CQ-04`, `CQ-05`, `CQ-06`, `MINORS` (this stage opens and documents them)  
**Human inputs needed:** Clinic owner + studio lead answers to up to 7 locking questions below before M1 build starts  
**Produces:** `ai-prompts/_state/SPEC-LOCK.md`, update to `ai-prompts/_state/PROGRESS.md`

## Role
Senior engineer locking ClinicQueue's scope, open decisions, risk flags, and data classification before planning or scaffolding.

## Context
- ClinicQueue is a ₹28,000 bounded pilot for one clinic/OPD queue (`F1`–`F4`); `docs/product/PILOT_SPEC.md §3` lists `CQ-01`–`CQ-06` as unresolved blockers.
- Doc gaps require locking: `F3` Input omits `start` while state rules use `waiting → called → serving → completed` (`PILOT_SPEC.md` vs `ARCHITECTURE.md`); `Queue.version` vs `Token.version` (`ADR-002` vs `ARCHITECTURE.md`); ORM (`DEPLOYMENT.md` proposes Prisma); polling vs SSE (`ADR-001`, `CQ-03`).
- `02-STANDARDS.md §S3` flags clinic/OPD attendance phone contacts as sensitive-by-nature personal data and gates `MINORS` (`Act s.9`, `Rule 10`), requiring confirmation on guardian-only contact entry.
- `02-STANDARDS.md §S1` requires mandatory raw-body HMAC webhook verification (`CQ-04`), stricter than "where supported" in `INTEGRATION_CONTRACT_WHATSAPP.md`.

## Task
Produce `ai-prompts/_state/SPEC-LOCK.md` containing:
1. Complete open-decision ledger for `CQ-01`–`CQ-06`, `MINORS`, F3 `start` action, ORM (`Prisma`), display transport (`polling` vs `SSE`), and auth library. For each item, propose a conservative default marked `ASSUMPTION — needs owner approval`.
2. Confirmed Risk Flags table (`YES`: `PERSONAL_DATA`, `SENSITIVE_DATA`, `INBOUND_WEBHOOK`, `SCHEDULER`, `REALTIME`, `PUBLIC_UI`; `OPEN`: `MINORS`; `NO`: `PAYMENTS`, `LLM`, `FILE_UPLOAD`, `EXTERNAL_FETCH`, `MULTI_TENANT`, `PDF_OR_DOCX_EXPORT`, `EXTERNAL_API_EXPOSED`).
3. Data Classification matrix (`contactRef`, `ConsentRecord`, `AuditEntry`, reception credentials, `WHATSAPP_*` secrets) matching `02-STANDARDS.md §S3`.
4. At most 7 sharp, numbered questions for the clinic owner & studio lead to close `CQ-01`–`CQ-06` and `MINORS`.

## Process
1. **Explore (read-only):** read every attached planning doc and verify all IDs, states, roles, and exclusions. Do not create source code or edit existing docs.
2. **Plan:** outline `SPEC-LOCK.md` structure in ≤ 6 bullets; confirm zero source code changes.
3. **Author `_state/SPEC-LOCK.md`:** draft the open-decision ledger, conservative assumptions, risk-flag confirmation, data classification, and ≤ 7 owner questions.
4. **Verify:** cross-check every `CQ-*` ID, state name (`waiting`, `called`, `serving`, `completed`, `skipped`), and exclusion against `PILOT_SPEC.md` and `SCOPE.md`.
5. **Update ledger:** set `10-discovery-spec-lock.md` status in `ai-prompts/_state/PROGRESS.md` to `DONE (pending owner answers)` and record decisions.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`. Do not write product code, schemas, migrations, or edits to `docs/**` or `internal-files/**`.
- Standards for this stage: `02-STANDARDS.md §S1/S3` (classify clinic contact data as sensitive-by-nature; enforce mandatory signed webhooks under `CQ-04`; surface `MINORS` gate without claiming legal compliance).
- Do not build: anything in `SCOPE.md §Explicitly excluded` (clinical diagnosis, hospital EMR, guaranteed 10-min ETA, multi-tenancy, patient accounts, native apps).
- Never silently resolve an open decision; every unconfirmed default must carry `ASSUMPTION — needs owner approval`.

## Acceptance (done means)
- [ ] `ai-prompts/_state/SPEC-LOCK.md` covers `CQ-01`–`CQ-06`, `MINORS`, `F3` action set, `Queue`/`Token` version rule, ORM, auth mechanism, and polling-vs-SSE transport.
- [ ] All 14 risk flags and the data classification matrix match `docs/` and `02-STANDARDS.md §S3`.
- [ ] ≤ 7 sharp questions for the owner are clearly listed and mapped to `M1`/`M2`/`M3`.
- [ ] Zero files outside `ai-prompts/_state/` were created or modified.
- [ ] `ai-prompts/_state/PROGRESS.md` updated.

## Failure budget
If doc contradictions prevent proposing a safe default after re-reading the planning pack, stop and report the exact conflicting doc sections rather than guessing.

## Output contract
Finish with a **verification report**: (1) files changed, (2) checks/reads verified, (3) case IDs mapped (`CQ-F1`–`CQ-F4`), (4) new dependencies ("none"), (5) `ASSUMPTION — needs owner approval` items, (6) the ≤ 7 owner questions, (7) **human review focus** (`_state/SPEC-LOCK.md` assumptions & `MINORS` gate). Propose Conventional Commit (`docs(spec): lock pilot decisions and risk register`) and PR summary.

## Stop and ask if
- Any existing source code or unrecognized files exist outside the planning pack.
- The owner asks to add features from `SCOPE.md §Explicitly excluded` (route to `91-change-request.md`).
