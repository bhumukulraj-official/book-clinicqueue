# 91 — Scope & Change-Request Triage · ClinicQueue

**Stage:** Utility  
**Mode:** Plan first (STOP with change-control note if out of scope; Agent only if explicitly in scope and approved) · **Fresh chat:** no  
**Run after:** Any stage when a client or stakeholder requests new or modified behavior  
**Attach / @-reference:** `docs/product/SCOPE.md`, `docs/product/PILOT_SPEC.md`, `docs/product/PRD.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/*`, `internal-files/quote-and-cost.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md`, `ai-prompts/_state/SPEC-LOCK.md`  
**Anchor:** `docs/product/SCOPE.md`  
**Gate:** Written client + studio lead change approval if out of scope (`SCOPE.md §Changes, timing and dependencies`)  
**Human inputs needed:** Exact requested change description & stakeholder confirmation  
**Produces:** Change-classification note (`IN SCOPE` vs `OUT OF SCOPE`); if out of scope, NO product code changes; if approved in-scope, updated `_state/SPEC-LOCK.md` / `_state/PLAN.md` + minimal slice

## Role
Staff technical lead protecting ClinicQueue's ₹28,000 fixed-price boundary by classifying requested changes strictly against `SCOPE.md`.

## Context
- `docs/product/SCOPE.md`:
  - **Included pilot:** F1 (issue tokens for one clinic queue), F2 (live anonymous token display), F3 (call/skip/finish token), F4 (opt-in estimated-turn WhatsApp alert), one clinic/operator/production env.
  - **Explicitly excluded:** clinical diagnosis, hospital/EMR integrations, guaranteed 10-min estimates, unapproved notification channels (SMS/email/IVR), inbound WhatsApp queue control, native mobile apps, enterprise multi-tenancy, data migration, 24/7 support, custom hardware, pentest/legal/tax certifications.
  - **Rule (`SCOPE.md §Changes, timing and dependencies`):** New connectors, extra roles/branches, larger batch sizes, or excluded promises require a **written change request with revised price/date** — never absorb them into ₹28,000.

## Task
Quote the exact governing lines of `docs/product/SCOPE.md` and `PILOT_SPEC.md`, classify the requested change as `IN SCOPE`, `CLARIFIES OPEN CQ-*`, or `OUT OF SCOPE`, and either stop with a formal change-control note (`OUT OF SCOPE`) or plan the bounded implementation (`IN SCOPE` only after confirmation).

## Process
1. **Explore (read-only):** read the requested change alongside `SCOPE.md`, `PILOT_SPEC.md`, `ARCHITECTURE.md`, ADRs, and `_state/SPEC-LOCK.md`.
2. **Classify & quote docs:** write ≤ 6 bullets quoting the exact `SCOPE.md` / `ADR` sentences that include or exclude the request, and evaluate impact on architecture/data/privacy (`02-STANDARDS.md`).
3. **Branch on verdict:**
   - **If `OUT OF SCOPE`:** **STOP immediately.** Do not write code or dependencies. Produce a written change-control note (what was asked, quoted `SCOPE.md` exclusion, impacted ADRs/contracts, and why a revised quote/ADR is needed).
   - **If `IN SCOPE` (or closes `CQ-01`–`CQ-05` within pilot rules):** update `_state/SPEC-LOCK.md` / `_state/PLAN.md` once human confirms, add failing tests first, implement minimally, and verify green checks.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`. Never edit `docs/product/SCOPE.md` or `internal-files/quote-and-cost.md` silently.
- Standards for this stage: `02-STANDARDS.md §S1/S3/S9/S13` (require new ADR for architectural deviation; preserve zero-PII display & privacy rules).
- Never absorb excluded features (extra clinics, SMS fallback, clinical fields, patient login) into the current codebase without written change approval.

## Acceptance (done means)
- [ ] Request is classified with verbatim citations from `docs/product/SCOPE.md` and `PILOT_SPEC.md`.
- [ ] Out-of-scope requests produce a clear change-control note and **zero code edits**.
- [ ] Any approved in-scope change updates `_state/SPEC-LOCK.md` / `_state/PROGRESS.md` and passes format, lint, typecheck, tests, and `npm audit`.

## Failure budget
If scope classification is borderline between pilot clarification and scope expansion, pause after quoting both sides in Plan Mode and ask the studio lead before writing code.

## Output contract
Finish with a **change triage report**: (1) request summary, (2) verbatim `SCOPE.md` / `ADR` citations, (3) verdict (`IN SCOPE` / `OUT OF SCOPE`), (4) ADR/security/privacy impact, (5) change-control note (if out of scope) or files/tests changed (if approved in scope), (6) open decisions affected (`CQ-01`–`CQ-06`), (7) **human review focus**.

## Stop and ask if
- The request touches any item listed in `SCOPE.md §Explicitly excluded / later phase` or breaks a Go/No-Go rule (`patient names on display`, `guaranteed ETA`).
