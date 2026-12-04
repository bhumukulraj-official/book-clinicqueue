# 11 — Architecture & Slice Plan · ClinicQueue

**Stage:** Start  
**Mode:** Plan (waits for human approval before `12-scaffold`) · **Fresh chat:** no  
**Run after:** `10-discovery-spec-lock.md` (`ai-prompts/_state/SPEC-LOCK.md` exists with owner answers or explicit approved assumptions)  
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md`, `ai-prompts/_state/SPEC-LOCK.md`, `docs/product/PILOT_SPEC.md`, `docs/product/SCOPE.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/*`, `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `docs/engineering/TESTING_STRATEGY.md`  
**Anchor:** none yet  
**Gate:** `CQ-01`, `CQ-02`, `CQ-03`, `CQ-04`, `CQ-05` (must be closed or marked approved assumptions in `_state/SPEC-LOCK.md`)  
**Human inputs needed:** Written approval of `ai-prompts/_state/PLAN.md` and named dependencies before running `12-scaffold.md`  
**Produces:** `ai-prompts/_state/PLAN.md`, update to `ai-prompts/_state/PROGRESS.md`

## Role
Staff Next.js and PostgreSQL engineer breaking ClinicQueue into thin, independently verifiable vertical slices inside the ₹28,000 pilot boundary.

## Context
- `ADR-001` dictates one Next.js full-stack app + one bounded notification worker (`npm run worker`), PostgreSQL (`ADR-002`), and single-clinic reception auth (`ADR-003`).
- Build order rule: cross-cutting foundations (`16`) must precede `F1`–`F4` (`20`–`23`), and `F1` (`20`) produces the golden example pattern for `F2`–`F4`.
- Scope fence (`SCOPE.md`): 4 features only (`F1`–`F4`), one clinic/queue, no multi-clinic portal, no clinical fields, no guaranteed 10-min ETA, no payments, no LLM.

## Task
Write `ai-prompts/_state/PLAN.md` defining the ordered vertical slices (data → domain logic → API/route → UI → tests), exact module paths, proposed packages (to verify at `12-scaffold`), test levels per `TESTING_STRATEGY.md`, and "done" criteria for stages `12`–`73`.

## Process
1. **Explore (read-only):** read `ai-prompts/_state/SPEC-LOCK.md`, `ARCHITECTURE.md`, ADRs, and `INTEGRATION_CONTRACT_WHATSAPP.md`. Confirm all `CQ-01`–`CQ-05` gates are closed or have approved assumptions.
2. **Plan:** draft the slice sequence in ≤ 6 bullets first and confirm `16` precedes `20`–`23` and `F1` sets the module structure.
3. **Write `_state/PLAN.md`:** detail each slice (`12`–`39`, `50`–`57`, `70`–`73`) with target files, domain functions vs thin Next.js route handlers, schema tables (`Queue`, `Token`, `QueueEvent`, `Notification`, `ProviderEvent`, `AuditEntry`, `ConsentRecord`), and mapped `CQ-F1`–`CQ-F4` cases.
4. **Verify:** check that every package proposed fits `02-STANDARDS.md §S2` (maintained, licence compatible, minimal) and no slice introduces out-of-scope features.
5. **Update ledger & wait:** update `ai-prompts/_state/PROGRESS.md` and pause for explicit human approval of `PLAN.md`.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`. Write only `_state/PLAN.md` and `_state/PROGRESS.md`; do not write source code or edit `docs/**`.
- Standards for this stage: `02-STANDARDS.md §S2/S6/S7/S12` (minimal approved dependency list; pure domain modules separated from Next.js glue; simplest polling/SSE choice from `CQ-03`; real-DB integration + HTTP-edge fake test boundaries).
- Do not build: separate microservices, Redis/Kafka queues, multi-clinic tenant switcher, patient login portals, or custom reporting engines.
- Every slice must stay small enough (≤ ~15 files per prompt) to review cleanly.

## Acceptance (done means)
- [ ] `ai-prompts/_state/PLAN.md` covers stages `12` through `73` with `16` scheduled before `20`–`23`.
- [ ] Every `CQ-F1-P/F` through `CQ-F4-P/F` case and `TESTING_STRATEGY.md` check has an owning slice and test level.
- [ ] Proposed dependencies are explicitly named for `12-scaffold` registry verification (no surprise packages later).
- [ ] Plan aligns with every closed decision or approved assumption in `_state/SPEC-LOCK.md`.
- [ ] `ai-prompts/_state/PROGRESS.md` updated and approval requested before proceeding.

## Failure budget
If `CQ-01`–`CQ-05` still contain unapproved blockers in `_state/SPEC-LOCK.md`, stop after listing the unblocked slices and ask the owner to approve assumptions before finalizing `PLAN.md`.

## Output contract
Finish with a **verification report**: (1) files changed, (2) doc/gate checks, (3) `CQ-F1`–`CQ-F4` slice coverage, (4) planned dependency shortlist (for registry verification in `12`), (5) assumptions referenced from `SPEC-LOCK.md`, (6) open questions, (7) **human review focus** (slice boundaries, proposed ORM/auth/test stack, single-clinic simplicity). Propose Conventional Commit (`docs(plan): define vertical build slices for ClinicQueue`) and PR description.

## Stop and ask if
- Any `CQ-01`–`CQ-05` decision lacks both a client answer and an approved assumption in `_state/SPEC-LOCK.md`.
- Any planned feature exceeds the ₹28,000 pilot boundary or `SCOPE.md`.
