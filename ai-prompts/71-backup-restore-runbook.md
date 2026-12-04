# 71 — Backup, Restore Drill & Incident Runbook · ClinicQueue

**Stage:** Ship  
**Mode:** Plan then Agent · **Fresh chat:** no  
**Run after:** `70-deployment-staging.md`  
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S3`, `§S5`, `§S13`), `ai-prompts/_state/SPEC-LOCK.md`, `docs/operations/DEPLOYMENT.md`, `docs/handover/HANDOVER.md`, `docs/engineering/TEST_EVIDENCE.md`  
**Anchor:** `14-data-model.md` migrations & `docs/operations/DEPLOYMENT.md`  
**Gate:** `CQ-05` (backup/retention owner & period closed or approved assumption in `_state/SPEC-LOCK.md`)  
**Human inputs needed:** Human backup owner confirmation and off-host encrypted backup storage destination (`DEPLOYMENT.md`)  
**Produces:** Backup/restore drill script/doc (`docs/operations/BACKUP_RESTORE_DRILL.md`), incident + DPDP breach runbook (`docs/operations/INCIDENT_RUNBOOK.md`), recorded restore drill evidence in `docs/engineering/TEST_EVIDENCE.md`, update to `ai-prompts/_state/PROGRESS.md`

## Role
Senior SRE/ops engineer proving ClinicQueue's PostgreSQL backup restore drill and documenting clinic-ready incident and DPDP breach response procedures.

## Context
- `DEPLOYMENT.md §Backups, retention and recovery ownership`: Client owner owns DB backups, WhatsApp account recovery, and retention; baseline proposes daily encrypted PostgreSQL backups with 7 daily copies stored separately from production credentials, and **at least one isolated restore drill before M3** (`TESTING_STRATEGY.md`). No recovery SLA is sold at ₹28,000.
- `DEPLOYMENT.md §Minimal incident runbook`: Covers (1) WhatsApp outage / expired token, (2) incorrect queue/token state, (3) patient/data exposure, (4) bad deploy/migration.
- `02-STANDARDS.md §S3` (DPDP Rules 2025 Rule 7): Exposure runbook must enable notifying each affected person **without delay** and the Data Protection Board **without delay** (detailed report within **72 hours**), querying `AuditEntry` logs for *what, when, how many tokens/contacts, which fields*.

## Task
Execute and record an actual isolated PostgreSQL backup-and-restore drill on a synthetic/staging-parity database, document exact backup/restore commands and retention limits, and write the operational incident + DPDP Rule 7 breach runbook.

## Process
1. **Explore (read-only):** inspect `DEPLOYMENT.md`, `SPEC-LOCK.md` (`CQ-05`), `14` schema/tables, and `AuditEntry` structure.
2. **Plan:** define the isolated restore drill steps (`pg_dump` → clean disposable DB `pg_restore` → migration/row-count/F1–F4 sanity check) and the 4 incident + DPDP Rule 7 procedures in ≤ 6 bullets.
3. **Execute isolated restore drill:** run backup (`pg_dump` custom/encrypted or local drill equivalent) against a synthetic populated test DB, restore into a brand-new disposable PostgreSQL DB, verify `Queue`/`Token`/`QueueEvent`/`Notification`/`ConsentRecord`/`AuditEntry` row counts and `/api/health/ready`, and drop the disposable DB cleanly.
4. **Write operational docs:** create `docs/operations/BACKUP_RESTORE_DRILL.md` (with real drill output, timestamp, backup retention limits, and client ownership notes) and `docs/operations/INCIDENT_RUNBOOK.md` (all 4 `DEPLOYMENT.md` incidents + DPDP Rule 7 72-hour breach workflow + audit query examples).
5. **Record evidence:** update `docs/engineering/TEST_EVIDENCE.md` with the restore drill timestamp & outcome (`TESTING_STRATEGY §Security/Ops`), and update `ai-prompts/_state/PROGRESS.md`.
6. **Self-review:** verify no real patient phone numbers or credentials appear in scripts/docs and no recovery SLA guarantees are implied.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`. Do not run restore commands against production or overwrite an active database (`02-STANDARDS.md §S2`).
- Standards for this stage: `02-STANDARDS.md §S3/S5/S13` (drilled restore recorded, Rule 7 breach timeline & `AuditEntry` queries, backup retention documented, no compliance guarantees).
- Do not build: automated multi-region failover clusters (`SCOPE.md` excludes HA/24/7 SLAs) or edit existing `docs/operations/DEPLOYMENT.md`.

## Acceptance (done means)
- [ ] Isolated PostgreSQL backup & restore drill executed against synthetic data and verified by row counts + app readiness check.
- [ ] `docs/operations/BACKUP_RESTORE_DRILL.md` documents exact commands, drill evidence, backup retention limits, and human ownership (`CQ-05`).
- [ ] `docs/operations/INCIDENT_RUNBOOK.md` covers all 4 `DEPLOYMENT.md` incidents plus DPDP Rule 7 breach notification steps (without delay / 72h detailed report).
- [ ] `docs/engineering/TEST_EVIDENCE.md` and `ai-prompts/_state/PROGRESS.md` updated cleanly.

## Failure budget
If local/staging `pg_dump` or `pg_restore` fails version parity or schema restore after 3 attempts, stop and report the exact PostgreSQL error without falsifying restore evidence.

## Output contract
Finish with a **verification report**: (1) files created/changed, (2) exact backup/restore drill commands & verified row counts, (3) `§Security/Ops` restore check status, (4) new dependencies ("none"), (5) assumptions (`CQ-05`), (6) items requiring legal/client owner confirmation (backup storage, DPDP breach contacts), (7) **human review focus** (restore evidence & Rule 7 breach workflow). Propose Conventional Commit (`docs(ops): record isolated backup restore drill and incident runbook`) and PR description.

## Stop and ask if
- A backup/restore test could touch a non-disposable database.
- `CQ-05` backup/retention owner or schedule is still completely undefined in `_state/SPEC-LOCK.md`.
