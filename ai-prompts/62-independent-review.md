# 62 — Independent Codebase & Spec Review · ClinicQueue

**Stage:** Review  
**Mode:** Read-only review (DO NOT edit code) · **Fresh chat: YES**  
**Run after:** `61-security-review.md`  
**Attach / @-reference:** `docs/product/PILOT_SPEC.md`, `docs/product/PRD.md`, `docs/product/SCOPE.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/*`, `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `docs/engineering/TESTING_STRATEGY.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md`, `ai-prompts/_state/SPEC-LOCK.md`  
**Anchor:** Entire built codebase & `docs/engineering/TEST_EVIDENCE.md`  
**Gate:** none  
**Human inputs needed:** Human triage of findings (`90-bugfix.md` for defects; `91-change-request.md` for scope creep)  
**Produces:** Ranked independent review findings report only (no file edits)

## Role
Fresh-context principal engineer conducting an adversarial, read-only review of ClinicQueue against its planning pack and `02-STANDARDS.md`.

## Context
- This prompt runs in a completely fresh chat with zero prior implementation bias.
- Focus areas:
  - **Spec fidelity:** Do `F1`–`F4` match `PILOT_SPEC.md`, `SPEC-LOCK.md`, and `INTEGRATION_CONTRACT_WHATSAPP.md`? Are all `CQ-01`–`CQ-05` decisions accurately implemented without silent assumptions?
  - **Scope discipline (`SCOPE.md`):** Did any out-of-scope feature creep in (clinical data, EMR hooks, 10-min guarantee claims, patient accounts, multi-tenancy, unapproved channels)?
  - **State/concurrency & failure honesty:** Can two reception operators overwrite each other (`409`)? Can WhatsApp timeouts/errors show false `sent`? Can `/display` show stale state as live?
  - **Maintainability & test integrity:** Does code match human-written simplicity (`01-AGENT-RULES.md`), and do tests prove real behavior without cheating?

## Task
Read the planning docs, `_state/SPEC-LOCK.md`, implemented codebase, and tests cold, and produce a severity-ranked findings report (`Critical`, `High`, `Medium`, `Low`) citing exact `file:line` references without modifying any file.

## Process
1. **Explore (read-only):** read `SPEC-LOCK.md`, `PILOT_SPEC.md`, `SCOPE.md`, `ARCHITECTURE.md`, and scan the codebase (`src/`, `worker/`, schema, `tests/`, `docs/engineering/TEST_EVIDENCE.md`).
2. **Plan:** state the review dimensions (spec compliance, scope fence, concurrency/idempotency, test truthfulness, human code quality) in ≤ 6 bullets.
3. **Inspect carefully (read-only):** verify each `CQ-F1`–`CQ-F4` invariant, error path, UI state, and test assertion against the docs.
4. **Emit ranked findings:** return numbered findings (`Critical` → `Low`) with `file:line`, doc citation, why it matters, and recommended fix prompt (`90-bugfix.md` or `91-change-request.md`). If zero defects are found in a category, state explicitly what was checked.

## Constraints
- **Read-only:** zero edits to code, tests, docs, or `_state/` files.
- Standards for this stage: `02-STANDARDS.md §S1–S9, §S12–S13` (verify `S9` Definition of Done honestly).
- Never accept "looks fine"; verify edge cases like daily reset rollover, `skipped → waiting` recall, ETA wording, and `TEST_EVIDENCE.md` truthfulness.

## Acceptance (done means)
- [ ] Every feature (`F1`–`F4`), WhatsApp contract rule, `SCOPE.md` exclusion, and `TESTING_STRATEGY.md` check has been reviewed against actual code.
- [ ] All findings include exact `file:line`, severity, doc reference, and clear fix path.
- [ ] Zero files modified during review.

## Failure budget
If missing specs or unrun evidence prevents verifying a requirement, record it as a `High` gap (`UNVERIFIED`) rather than assuming it works.

## Output contract
Finish with an **independent review report**: (1) files/modules reviewed, (2) severity-ranked findings (`Critical`/`High`/`Medium`/`Low`), (3) scope-creep check against `SCOPE.md`, (4) test-integrity & `TEST_EVIDENCE.md` audit, (5) `01-AGENT-RULES.md` code-quality check, (6) readiness recommendation (`ready for 63/70` vs `fix Critical/High first`), (7) **human review focus**.

## Stop and ask if
- Major doc vs implementation divergence or `SCOPE.md` breach is detected (pause staging `70` until human resolves via `90`/`91`).
