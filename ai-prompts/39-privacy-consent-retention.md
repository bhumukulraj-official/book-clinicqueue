# 39 — Privacy, Consent, Opt-Out & Data Retention · ClinicQueue

**Stage:** Build  
**Mode:** Plan then Agent · **Fresh chat:** no  
**Run after:** `20-feature-F1.md`, `23-feature-F4.md`, `35-background-work.md` (token issue, notification, and worker exist)  
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S3`, `§S6`), `ai-prompts/_state/SPEC-LOCK.md`, `docs/product/PILOT_SPEC.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `docs/handover/HANDOVER.md`  
**Anchor:** `20-feature-F1.md` & `23-feature-F4.md`  
**Gate:** `CQ-04`, `CQ-05`, `MINORS` (retention period, opt-out channel, notice/grievance contact, minor-patient guardian rule closed or approved in `_state/SPEC-LOCK.md`)  
**Human inputs needed:** Clinic grievance contact string and legal-counsel-reviewed DPDP notice text (or explicit placeholder flagged for legal review)  
**Produces:** Standalone DPDP opt-in notice UI, `ConsentRecord` + easy withdrawal/opt-out endpoint & UI, patient contact lookup/correction/erasure service & CLI, scheduled retention anonymization script, tests (`CQ-F4-F`, `§Security/Ops`), update to `ai-prompts/_state/PROGRESS.md`

## Role
Senior privacy-engineering developer implementing ClinicQueue's DPDP Act 2023 / Rules 2025 technical measures (`02-STANDARDS.md §S3`).

## Context
- `02-STANDARDS.md §S3` classifies clinic OPD phone contacts (`contactRef`) as **sensitive-by-nature** personal data and requires technical hooks for DPDP Rules 2025 (Rules 3, 6, 7, 10; sources cite 13 May 2027 commencement for core obligations).
- Notice & consent (Rule 3): standalone, plain-language notice naming clinic, data (`contactRef`), purpose (`turn_alert` WhatsApp message only), withdrawal method, and grievance contact; **no pre-ticked checkbox**; stored in `ConsentRecord` (`purpose`, `noticeVersion`, `templateVersion`, `channel`, granted/withdrawn timestamps).
- Withdrawal & rights: withdrawing consent / opting out must be as easy as opting in, immediately transition pending `Notification` rows to `opted_out`, and block further alerts (`CQ-F4-F`). Reception/admin must also support contact access, correction, and erasure/anonymization (`contactRef = null`, keeping anonymous daily token totals and PII-free 1-year `AuditEntry` logs).
- `MINORS = OPEN` (`Act s.9`, `Rule 10`): confirm guardian-only contact entry or block minor contacts without verifiable parental consent per `_state/SPEC-LOCK.md`; zero tracking/profiling.

## Task
Implement standalone opt-in notice display + consent versioning, reception/webhook opt-out withdrawal flow immediately suppressing sends, patient-contact lookup/correction/anonymization operations (reception-authenticated + CLI), and scheduled retention anonymization job preserving PII-free 1-year audit logs.

## Process
1. **Explore (read-only):** read `SPEC-LOCK.md` (`CQ-04`, `CQ-05`, `MINORS`), `02-STANDARDS.md §S3`, `14` schema, `20`, `23`, and `35`.
2. **Plan:** specify notice text/version constant, withdrawal path, erasure/anonymization fields, retention window cutoff (`CQ-05`), and `MINORS` confirmation control in ≤ 6 bullets.
3. **Tests first:** write unit + real-DB integration tests proving: pre-checked consent is rejected; consent stores `noticeVersion`/`templateVersion`/timestamp; withdrawing consent sets `opted_out` and suppresses worker/manual sends (`CQ-F4-F`); erasure/anonymization scrubs `contactRef` across `Token` & `ConsentRecord` while preserving anonymous `Token` count and PII-free `AuditEntry` (`§Security/Ops`); retention job anonymizes only records older than `CQ-05` days; non-reception cannot invoke erasure/access endpoints. Confirm tests fail first.
4. **Implement:** add standalone notice component (plus guardian confirmation note if required by `MINORS` decision), withdrawal/opt-out handler (reception UI + inbound opt-out hook if `CQ-04` supports it), authenticated contact access/correct/erase service + routes, and `npm run retention` CLI hook for worker/cron.
5. **Verify:** run unit + integration tests, format, lint, typecheck, and `npm audit`.
6. **Self-review:** verify no audit log retains erased phone numbers and no analytics/tracking cookies exist on any screen.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`. Never claim ClinicQueue "is DPDP compliant"; mark notice copy and legal applicability for client counsel review.
- Standards for this stage: `02-STANDARDS.md §S1/S3/S6` (Rule 3 notice/consent/easy withdrawal, Rule 6 PII-free 1-year security logs, Rule 10 minors safety, authenticated access only).
- Do not build: marketing consent toggles, behavioral tracking, analytics scripts, or automatic deletion of 1-year security `AuditEntry` logs (`§S3 Rule 6`).

## Acceptance (done means)
- [ ] Opt-in UI shows standalone plain-language notice, grievance contact, and unchecked consent box; `MINORS` guardian rule enforced per `SPEC-LOCK.md`.
- [ ] Opt-out immediately suppresses `queued`/`failed` notifications (`opted_out`) and passes `CQ-F4-F`.
- [ ] Reception/CLI access, correction, and anonymization/retention scrub `contactRef` completely while preserving PII-free audit trails and anonymous counts.
- [ ] Integration tests (`CQ-F4-F`, `§Security/Ops`), format, lint, typecheck, and `npm audit` pass; `ai-prompts/_state/PROGRESS.md` updated.

## Failure budget
If anonymizing `contactRef` breaks unique constraints or foreign-key audit references after 3 attempts, stop and report the exact schema constraint rather than deleting `Token` or `AuditEntry` rows needed for integrity.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands & outputs, (3) case IDs/checks covered (`CQ-F4-F`, `§Security/Ops`), (4) new dependencies ("none"), (5) assumptions (`CQ-05`, `MINORS`), (6) items requiring legal counsel review, (7) **human review focus** (notice text, consent withdrawal atomicity, anonymization scrubbing, retention cutoff). Propose Conventional Commit (`feat(privacy): add DPDP notice, consent withdrawal, and retention anonymization`) and PR description.

## Stop and ask if
- `CQ-05` retention period or `MINORS` policy is still open without an approved assumption in `_state/SPEC-LOCK.md`.
- A requirement asks to add marketing messages, tracking cookies, or unconsented patient data retention.
