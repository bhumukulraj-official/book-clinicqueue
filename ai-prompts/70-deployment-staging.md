# 70 — Staging Deployment, Onboarding & Smoke Verification · ClinicQueue

**Stage:** Ship  
**Mode:** Plan then Agent · **Fresh chat:** no  
**Run after:** `63-supply-chain-and-license-audit.md` (reviews & CVEs cleared)  
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S5`, `§S7`), `ai-prompts/_state/SPEC-LOCK.md`, `docs/operations/DEPLOYMENT.md`, `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `docs/engineering/TEST_EVIDENCE.md`  
**Anchor:** `package.json`, `.env.example`, migration files  
**Gate:** `CQ-04` (WhatsApp sandbox sender, approved template, webhook secret ready)  
**Human inputs needed:** **Human-only:** staging host/PostgreSQL provisioning, HTTPS/DNS, staging env secrets, and WhatsApp sandbox credentials (never paste real production credentials into chat)  
**Produces:** Deployment checklist/configs (if needed), documented rollback procedure, staging smoke verification log in `docs/engineering/TEST_EVIDENCE.md`, update to `ai-prompts/_state/PROGRESS.md`

## Role
Senior release engineer coordinating ClinicQueue's staging deployment, WhatsApp sandbox onboarding, and pre-M2 smoke checks.

## Context
- `DEPLOYMENT.md`: Staging mirrors production with separate synthetic clinic data, DB, WhatsApp sandbox sender, and HTTPS display URL. Deploy steps: pre-migration DB backup → `npx prisma migrate deploy` (or approved migration cmd) → `npm run start` behind HTTPS + `npm run worker` → signed WhatsApp sandbox webhook.
- Smoke & failure cases required on staging (`DEPLOYMENT.md` line 33): `F1`–`F4` happy paths, closed queue, duplicate token, stale reception version (`409`), display disconnect/stale label, missing consent, failed WhatsApp send, and replay confirming zero duplicate tokens/messages.
- **Human vs Agent boundary:** Agent prepares/verifies staging scripts, smoke checks, and rollback notes using synthetic patients only. **Only humans** provision accounts/DNS, set production/staging secrets, approve WhatsApp live activation, or trigger production deploy.

## Task
Validate `.env.example` completeness, finalize staging deploy & rollback instructions matching exact repo commands, guide/run synthetic staging smoke verification (web + `npm run worker` + WhatsApp sandbox), and record staging results in `docs/engineering/TEST_EVIDENCE.md`.

## Process
1. **Explore (read-only):** inspect `DEPLOYMENT.md`, `.env.example`, `package.json`, `61`/`62` review status, and health endpoints (`/api/health/live`, `/api/health/ready`).
2. **Plan:** outline exact staging preflight, migration sequence, worker startup, sandbox smoke tests, and rollback step in ≤ 6 bullets. Confirm zero production credentials are present.
3. **Prepare & validate:** verify production build (`npm run build`), migration status check, and staging deploy/rollback commands locally or in staging sandbox without altering production.
4. **Execute staging smoke (with human-operated staging/sandbox):** verify `/api/health/ready`, `CQ-F1`–`CQ-F4` synthetic journeys, stale display & `409` conflict, sandbox WhatsApp send + signed webhook delivery, and failed-send non-false-success. (Keep unrun checks `NOT RUN` if staging env is not yet live.)
5. **Record evidence:** log exact staging URL/environment (redacted), provider mode (`sandbox`), timestamps, and smoke outcome in `docs/engineering/TEST_EVIDENCE.md`.
6. **Update ledger:** update `ai-prompts/_state/PROGRESS.md`.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`. Never request, print, or store production secrets or real patient phone numbers.
- Standards for this stage: `02-STANDARDS.md §S1/S5/S7` (env parity, expand-then-contract migrations, written rollback, sandbox-only WhatsApp until M3 client approval).
- Do not build: production deployment automation containing secrets, custom Kubernetes/Terraform infrastructure outside `DEPLOYMENT.md`, or live WhatsApp sends to real patients.

## Acceptance (done means)
- [ ] Staging deploy steps, migration step, worker startup, and written rollback match actual repo commands and `DEPLOYMENT.md`.
- [ ] Staging health endpoints, WhatsApp sandbox signature verification, and `F1`–`F4` + failure/replay smoke checks pass (or unprovisioned items stay explicitly `NOT RUN` awaiting human staging setup).
- [ ] Zero real patient contacts or secrets appear in staging smoke records (`docs/engineering/TEST_EVIDENCE.md`).
- [ ] `ai-prompts/_state/PROGRESS.md` updated.

## Failure budget
If staging migration, worker startup, or sandbox webhook handshake fails after 3 focused diagnostic checks, stop and report exact HTTP/DB error without disabling webhook signature verification or env validation.

## Output contract
Finish with a **verification report**: (1) files changed, (2) staging/build/smoke commands & outputs, (3) case IDs verified on staging (`CQ-F1`–`CQ-F4`), (4) new dependencies ("none"), (5) human-only steps completed vs pending (prod creds, DNS, live WhatsApp approval), (6) rollback readiness summary, (7) **human review focus** (migration/rollback step, `.env.example` parity, sandbox evidence). Propose Conventional Commit (`docs(ops): document staging deploy, rollback, and smoke evidence`) and PR description.

## Stop and ask if
- Staging PostgreSQL or WhatsApp sandbox webhook endpoint is unavailable (record `NOT RUN` and pause for human provisioning).
- Any step attempts to touch production DB, production credentials, or live WhatsApp numbers.
