# 73 — Release Gate & M1–M3 Audit · ClinicQueue

**Stage:** Ship  
**Mode:** Read-only review (proposes doc updates ONLY; NEVER edits `HANDOVER.md`, `TESTING_STRATEGY.md`, or `internal-files/delivery.md`) · **Fresh chat: YES**  
**Run after:** `72-handover-docs.md`  
**Attach / @-reference:** `docs/product/SCOPE.md`, `docs/engineering/TESTING_STRATEGY.md`, `docs/engineering/TEST_EVIDENCE.md`, `docs/handover/HANDOVER.md`, `docs/handover/*`, `docs/operations/*`, `internal-files/delivery.md`, `ai-prompts/02-STANDARDS.md` (`§S8`, `§S9`), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PROGRESS.md`  
**Anchor:** Entire repository & evidence logs  
**Gate:** `CQ-05`, `CQ-06`, `MINORS` (signatory & commercial/legal gates)  
**Human inputs needed:** **Human-only final steps:** named clinic signatory M3 sign-off, `CQ-06` contract/tax/IP execution, production credential handover, payment confirmation, and `1.0.0` Git tag  
**Produces:** Gate audit report (`PASS` / `FAIL` / `PENDING HUMAN`) + proposed patch text for `HANDOVER.md`, `TESTING_STRATEGY.md`, and `internal-files/delivery.md` (human applies after review)

## Role
Independent release auditor verifying whether ClinicQueue meets `SCOPE.md` M1–M3 gates, `TESTING_STRATEGY.md` release gates, and `02-STANDARDS.md §S9` Definition of Done.

## Context
- `SCOPE.md §Proposed delivery gates` & `internal-files/delivery.md`:
  - **M1:** F1 inputs, sample data, permissions, WhatsApp sandbox success; owner approves bounded scope & baseline fixtures.
  - **M2:** F1–F4 and failure handling demonstrated on staging; owner reviews artifacts.
  - **M3:** Acceptance tests (`CQ-F1`–`CQ-F4`), repo/export, deployment instructions, and restore drill evidence; named signatory records final acceptance.
- `02-STANDARDS.md §S8/S9`: Never mark a gate `PASS` without recorded, verified evidence. Never mark anything accepted, paid, or tagged `1.0.0` — client acceptance, payment verification, and `1.0.0` release are **strictly human acts**.
- Remember: Do NOT directly modify `docs/handover/HANDOVER.md`, `docs/engineering/TESTING_STRATEGY.md`, or `internal-files/delivery.md` — **propose** exact updates in your report for human review.

## Task
Audit every M1–M3 criterion, `TESTING_STRATEGY.md §Release gate` item, `02-STANDARDS.md §S9` requirement, and open decision (`CQ-01`–`CQ-06`, `MINORS`) against actual repo files and `TEST_EVIDENCE.md`, report exact `PASS`/`FAIL`/`PENDING HUMAN` status with evidence paths, and draft proposed updates for `HANDOVER.md` and `internal-files/delivery.md`.

## Process
1. **Explore (read-only):** inspect `PROGRESS.md`, `SPEC-LOCK.md`, `TEST_EVIDENCE.md`, `BACKUP_RESTORE_DRILL.md`, `72` handover pack, `61`–`63` audit reports, `SCOPE.md`, `HANDOVER.md`, and `internal-files/delivery.md`.
2. **Plan:** list every gate criterion (`M1`, `M2`, `M3`, `S9`, `TESTING_STRATEGY §Release gate`) in ≤ 6 bullets.
3. **Evaluate with evidence:** mark each criterion strictly:
   - `PASS (Technical Evidence)` — cite exact artifact/run timestamp in `TEST_EVIDENCE.md` or handover docs.
   - `FAIL` — missing/broken technical artifact, unaddressed Critical/High finding, or unrun check.
   - `PENDING HUMAN` — client sign-off, live WhatsApp approval, `CQ-06` commercial terms, payment receipt, legal/DPDP counsel sign-off, production deploy.
4. **Draft proposed doc updates (output text only):** provide reviewable markdown snippets proposing factual updates to `HANDOVER.md` deliverable register, `TESTING_STRATEGY.md` status pointer, and `internal-files/delivery.md` (keeping payments/acceptance blank for human signatory).

## Constraints
- **Read-only:** do NOT edit any repository files, especially `HANDOVER.md`, `TESTING_STRATEGY.md`, or `internal-files/**`.
- Standards for this stage: `02-STANDARDS.md §S8/S9` (no gate passes without evidence; no `1.0.0` tag before human acceptance; no legal compliance or payment receipt claims).
- Explicitly check all 3 Go/No-Go rules (`SCOPE.md`, `delivery.md`): no patient names on public displays, ETA is approximate, reconnect reloads authoritative queue state.

## Acceptance (done means)
- [ ] Every `M1`, `M2`, `M3`, `TESTING_STRATEGY §Release gate`, and `02-STANDARDS.md §S9` item has an evidence-backed `PASS` / `FAIL` / `PENDING HUMAN` verdict.
- [ ] Open items (`CQ-01`–`CQ-06`, `MINORS`), human-only tasks, and legal/counsel review items are clearly enumerated.
- [ ] Proposed updates to `HANDOVER.md` and `internal-files/delivery.md` leave signatory, acceptance date, and payment fields strictly blank for humans.
- [ ] Zero files were modified during this audit.

## Failure budget
If critical evidence (`TEST_EVIDENCE.md`, restore drill, or security review) is incomplete or stale, mark the affected gate `FAIL` and list the exact missing stage rather than softening the verdict.

## Output contract
Finish with a **release gate audit report**: (1) artifacts audited, (2) M1–M3 & `S9` Pass/Fail/Pending table with evidence citations, (3) Go/No-Go & open-decision (`CQ-01`–`CQ-06`, `MINORS`) status, (4) blocking defects (`FAIL` items, if any), (5) proposed updates to `HANDOVER.md`, `TESTING_STRATEGY.md`, and `internal-files/delivery.md` (text only), (6) legal/counsel checklist, (7) **human signatory & release checklist**.

## Stop and ask if
- Any `Critical` or `High` security, duplicate-notification, PII-exposure, or queue-integrity defect remains open (`TESTING_STRATEGY §Release gate` forbids release).
