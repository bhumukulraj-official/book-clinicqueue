# ClinicQueue — AI Build Playbook

**Product:** ClinicQueue (Smart Token System) for one clinic or hospital OPD (`docs/product/PILOT_SPEC.md`). Issues daily queue tokens (`F1`), shows an anonymous live display (`F2`), lets reception call/skip/recall/finish tokens (`F3`), and sends opt-in estimated-turn WhatsApp alerts (`F4`). Fixed pilot budget: ₹28,000 (`docs/product/SCOPE.md`).
**Stack:** One Next.js full-stack TypeScript application, PostgreSQL, bounded notification worker (`npm run worker`), and polling or SSE display updates (`docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/ADR-001-stack.md`).
**Milestone Gates:**
- **M1 — Scope feasibility:** F1 inputs, representative sample data, permissions, and WhatsApp sandbox success; client owner approves bounded scope and baseline fixtures.
- **M2 — Reviewable pilot:** Demonstrate F1–F4 and failure handling on staging; owner reviews artifacts and requests in-scope corrections.
- **M3 — Handover:** Acceptance tests, repository/export, deployment instructions, and restore evidence; named signatory records final acceptance (`docs/product/SCOPE.md`, `internal-files/delivery.md`).

---

## 1. Run Order & Checkpoints

Run prompts in numeric order **with one critical exception: run `16-cross-cutting-foundations.md` BEFORE any `20+` feature prompt** (`20`–`23`) so features inherit shared logging, redaction, error envelopes, validation, idempotency, and version-guard helpers.

| Order | Prompt | Mode | Fresh chat | Attach (`@`) | Expected artifact | Human checkpoint |
|---|---|---|---|---|---|---|
| 1 | `10-discovery-spec-lock.md` | Plan (read-only) | Yes | `README.md`, `docs/**`, `internal-files/*` | `ai-prompts/_state/SPEC-LOCK.md` | Answer CQ-01–CQ-06 & MINORS gate |
| 2 | `11-plan.md` | Plan | No | `ai-prompts/01-AGENT-RULES.md`, `02-STANDARDS.md`, `_state/SPEC-LOCK.md`, `docs/**` | `ai-prompts/_state/PLAN.md` | Approve vertical slices before coding |
| 3 | `12-scaffold.md` | Agent | No | `01-AGENT-RULES.md`, `02-STANDARDS.md`, `_state/SPEC-LOCK.md`, `_state/PLAN.md` | Tooling, `AGENTS.md`, `.env.example`, `.cursorignore`, `README.md`, commit | Verify real commands & fill `01-AGENT-RULES.md` |
| 4 | `13-ci-guardrails.md` | Agent | No | `01-AGENT-RULES.md`, `02-STANDARDS.md §S2/S8`, `_state/PLAN.md` | `.github/workflows/*`, `CODEOWNERS`, PR template | Configure branch protection & reviewers |
| 5 | `14-data-model.md` | Agent | No | `02-STANDARDS.md §S6`, `ADR-002-data.md`, `ARCHITECTURE.md`, `_state/SPEC-LOCK.md` | DB schema, migrations, constraints, synthetic seed | Review uniqueness, version, & consent fields |
| 6 | `15-auth-permissions.md` | Agent | No | `02-STANDARDS.md §S1`, `ADR-003-auth.md`, `PILOT_SPEC.md`, `_state/SPEC-LOCK.md` | Reception auth, clinic-scoped guards, role denial tests | Verify reception-only & zero-PII boundaries |
| 7 | `16-cross-cutting-foundations.md` | Agent | No | `02-STANDARDS.md §S1/S5/S6`, `ARCHITECTURE.md`, `_state/PLAN.md` | Logger/redactor, error envelope, health, headers, version/idempotency helpers | Confirm log redaction of `contactRef` & tokens |
| 8 | `20-feature-F1.md` | Plan then Agent | Yes | `PILOT_SPEC.md §F1`, `01-AGENT-RULES.md`, `02-STANDARDS.md`, `_state/*` | Token issue flow (**Golden Example**) + tests | Review F1 style; approve as repo anchor |
| 9 | `21-feature-F2.md` | Plan then Agent | No | `PILOT_SPEC.md §F2`, F1 anchor, `02-STANDARDS.md §S1/S4/S6`, `_state/*` | Anonymous display projection & view + tests | Verify zero contact/name fields reach browser |
| 10 | `22-feature-F3.md` | Plan then Agent | No | `PILOT_SPEC.md §F3`, F1 anchor, `02-STANDARDS.md §S1/S6`, `_state/*` | Call/start/skip/recall/finish & audit + tests | Verify 409 version guard & one-serving rule |
| 11 | `23-feature-F4.md` | Plan then Agent | No | `PILOT_SPEC.md §F4`, F1 anchor, `INTEGRATION_CONTRACT_WHATSAPP.md` | Notification eligibility, status & manual retry UI | Verify ETA estimate wording & opt-in gate |
| 12 | `30-integration-whatsapp.md` | Plan then Agent | No | `INTEGRATION_CONTRACT_WHATSAPP.md`, `ADR-004`, `02-STANDARDS.md §S1/S5` | Provider HTTP client, raw-body webhook, `ProviderEvent` dedup | Confirm sandbox-only mode & signature check |
| 13 | `35-background-work.md` | Plan then Agent | No | `ARCHITECTURE.md`, `DEPLOYMENT.md`, `INTEGRATION_CONTRACT_WHATSAPP.md` | `npm run worker`, retry backoff, daily reset/retention job | Check graceful shutdown & permanent-failure stop |
| 14 | `36-realtime-or-live-updates.md` | Plan then Agent | No | `PILOT_SPEC.md §F2`, `ADR-001`, `02-STANDARDS.md §S12`, `_state/SPEC-LOCK.md` | SSE/polling updates, reconnect sync, stale-data label | Test disconnect & stale threshold behavior |
| 15 | `38-ui-states-and-a11y.md` | Plan then Agent | No | `PRD.md`, `PILOT_SPEC.md`, `02-STANDARDS.md §S4/S12` | Empty/loading/error/permission states, mobile/TV layout | Inspect mobile reception & distance TV legibility |
| 16 | `39-privacy-consent-retention.md` | Plan then Agent | No | `02-STANDARDS.md §S3`, `PILOT_SPEC.md`, `ADR-002`, `_state/SPEC-LOCK.md` | Consent notice/record, easy withdrawal, erasure, retention job | Confirm DPDP notice text & minors rule |
| 17 | `50-unit-test-gap-pass.md` | Agent | No | `TESTING_STRATEGY.md`, `02-STANDARDS.md §S7`, domain modules | Full branch/transition unit tests | Confirm zero skipped/weakened tests |
| 18 | `51-integration-tests.md` | Agent | No | `TESTING_STRATEGY.md`, `02-STANDARDS.md §S7`, `INTEGRATION_CONTRACT_WHATSAPP.md` | Real PostgreSQL + route handler + HTTP fake tests | Confirm real DB & HTTP boundary fakes only |
| 19 | `52-e2e-acceptance.md` | Agent | No | `TESTING_STRATEGY.md`, `PILOT_SPEC.md`, `02-STANDARDS.md §S7` | Critical E2E journeys for `CQ-F1`–`CQ-F4` | Verify no lower-level duplication |
| 20 | `53-negative-security-privacy-tests.md` | Agent | **Yes** | `PILOT_SPEC.md`, `ARCHITECTURE.md`, `02-STANDARDS.md §S1/S2/S3` | Role denial, PII absence, webhook forgery, log redaction tests | Human reviews every security test |
| 21 | `54-concurrency-idempotency-resilience.md` | Agent | No | `PILOT_SPEC.md`, `TESTING_STRATEGY.md`, `INTEGRATION_CONTRACT_WHATSAPP.md` | Race, replay, timeout, reconnect, deterministic clock tests | Verify 409 conflicts & zero double sends |
| 22 | `55-test-evidence-register.md` | Agent | No | `TESTING_STRATEGY.md`, `_state/PROGRESS.md` | `docs/engineering/TEST_EVIDENCE.md` | Confirm unrun tests marked `NOT RUN` |
| 23 | `56-accessibility-and-responsive-checks.md` | Agent | No | `02-STANDARDS.md §S4`, `PRD.md` | axe-core report, 320px/200% zoom & keyboard-only evidence | Manually spot-check TV display & keyboard flow |
| 24 | `57-performance-smoke.md` | Agent | No | `02-STANDARDS.md §S12`, `PRD.md` | `EXPLAIN` plans, pilot smoke metrics, mobile web vitals | Confirm query indexes & p95 < 500 ms |
| 25 | `60-self-review-and-human-pass.md` | Agent | No | `01-AGENT-RULES.md`, `02-STANDARDS.md §S2/S9`, `git diff` | Diff cleanup, invisible-char & protected-file check | Human reviews full codebase diff |
| 26 | `61-security-review.md` | Read-only review | **Yes** | `ARCHITECTURE.md`, `02-STANDARDS.md §S1`, `docs/engineering/TEST_EVIDENCE.md` | ASVS L1/L2 & doc security findings report | Resolve critical/high findings before staging |
| 27 | `62-independent-review.md` | Read-only review | **Yes** | `docs/**`, `02-STANDARDS.md`, `_state/SPEC-LOCK.md` | Ranked findings list (no code edits) | Triage findings via `90-bugfix.md` |
| 28 | `63-supply-chain-and-license-audit.md` | Read-only review | No | `package.json`, lockfile, `.github/workflows/*`, `02-STANDARDS.md §S2` | Dependency & licence register for handover | Confirm zero GPL/viral blockers |
| 29 | `70-deployment-staging.md` | Plan then Agent | No | `DEPLOYMENT.md`, `02-STANDARDS.md §S5`, `INTEGRATION_CONTRACT_WHATSAPP.md` | Staging deployment, migration run, sandbox F1–F4 smoke | Human provides staging & sandbox secrets |
| 30 | `71-backup-restore-runbook.md` | Plan then Agent | No | `DEPLOYMENT.md`, `02-STANDARDS.md §S3/S5` | Backup/restore drill log + DPDP Rule 7 breach runbook | Verify isolated restore drill passes |
| 31 | `72-handover-docs.md` | Agent | No | `HANDOVER.md`, `02-STANDARDS.md §S3/S13`, actual codebase | As-built architecture, data inventory, processors, `CHANGELOG.md` | Verify docs describe built code only |
| 32 | `73-release-gate-audit.md` | Read-only review | **Yes** | `SCOPE.md`, `HANDOVER.md`, `TESTING_STRATEGY.md`, `internal-files/delivery.md` | M1–M3 & S9 gate audit + proposed doc updates | Client signatory review; never mark paid/accepted |

**Utilities (on demand):** `90-bugfix.md` · `91-change-request.md` · `92-resume-context.md` · `93-dependency-update.md`.

---

## 2. Acceptance Case Traceability Table

Official IDs come from `docs/engineering/TESTING_STRATEGY.md`. Additional required checks from `TESTING_STRATEGY.md` prose ("State, concurrency and provider checks" and "Security and operational checks") are cross-referenced explicitly.

| Case ID / Requirement | Owning prompt(s) | Lowest proof level | Also verified in |
|---|---|---|---|
| `CQ-F1-P` (Issue unique token with sequence & consent) | `20-feature-F1.md` | Unit + Integration | `50`, `51`, `52`, `55` |
| `CQ-F1-F` (Reject closed queue, bad contact, duplicate issue, forbidden roles) | `20-feature-F1.md`, `53` | Unit + Integration | `50`, `51`, `53`, `54`, `55` |
| `CQ-F2-P` (Anonymous display approved fields & reconnect) | `21-feature-F2.md`, `36` | Unit + Integration | `51`, `52`, `54`, `55`, `56` |
| `CQ-F2-F` (Zero patient PII in browser, stale label on disconnect, deny controls/other clinic) | `21-feature-F2.md`, `36`, `53` | Integration + E2E | `51`, `53`, `54`, `55`, `56` |
| `CQ-F3-P` (Call, start, skip, recall, finish with audit) | `22-feature-F3.md` | Unit + Integration | `50`, `51`, `52`, `55` |
| `CQ-F3-F` (Reject invalid transition/stale version, single serving token, deny forbidden roles) | `22-feature-F3.md`, `53`, `54` | Unit + Integration | `50`, `51`, `53`, `54`, `55` |
| `CQ-F4-P` (Eligible consented token sends template alert & records status) | `23-feature-F4.md`, `30`, `35` | Unit + Integration | `51`, `52`, `55` |
| `CQ-F4-F` (Opt-out/no-consent blocked, timeout/denial leaves `failed`, no double send, deny public) | `23-feature-F4.md`, `30`, `39`, `53`, `54` | Unit + Integration | `51`, `53`, `54`, `55` |
| `TESTING_STRATEGY §State/Concurrency` (All legal/illegal transitions, daily reset, 2-session race, replay issue/callback, ETA estimate non-repeat) | `22`, `30`, `35`, `36`, `50`, `54` | Unit + Integration | `51`, `54`, `55` |
| `TESTING_STRATEGY §Security/Ops` (Zero PII in logs/public payloads, retention/opt-out, staging smoke, backup restore) | `15`, `16`, `39`, `53`, `70`, `71` | Integration + Ops drill | `53`, `55`, `61`, `70`, `71`, `73` |

---

## 3. Open-Decision Register

`10-discovery-spec-lock.md` must run first. No prompt may silently guess a gated decision; closed answers or owner-approved assumptions must live in `ai-prompts/_state/SPEC-LOCK.md`.

| ID | Decision | Owner | Blocks prompt(s) |
|---|---|---|---|
| `CQ-01` | Token prefix, daily reset/sequence, queue open/close, duplicate-token rule | Client clinic owner | `10`, `11`, `14`, `20`, `35` |
| `CQ-02` | Call/start/skip/recall/finish rules, counter limit, concurrent reception behavior | Client clinic owner | `10`, `11`, `14`, `22` |
| `CQ-03` | Public display fields, ETA wording/algorithm, polling vs SSE, reconnect & stale threshold | Client clinic owner + Studio lead | `10`, `11`, `21`, `23`, `35`, `36`, `38` |
| `CQ-04` | WhatsApp provider, approved template, consent/opt-out, sender, delivery webhook signature | Client owner + Provider | `10`, `11`, `23`, `30`, `35`, `39`, `70` |
| `CQ-05` | Reception roles/permissions, representative fixture, acceptance signatory, data retention | Client owner | `10`, `11`, `15`, `39`, `55`, `71`, `72`, `73` |
| `CQ-06` | Tax treatment, revision count, warranty/support/cancellation, IP terms | Studio lead + Client owner | `10`, `73` (commercial gate) |
| `MINORS` (from S3) | Whether minors' contacts may be collected or require parent/guardian confirmation | Client owner + Legal counsel | `10`, `39`, `72`, `73` |

---

## 4. Human-Only Tasks

- Supply and own WhatsApp Business Account, sender phone number ID, approved template, and live credentials (`CQ-04`).
- Confirm `CQ-01` through `CQ-06` decisions and sign M1, M2, and M3 approvals (`internal-files/delivery.md`).
- Provision staging and production hosting, PostgreSQL database, HTTPS/DNS, and encrypted off-host backups.
- Configure GitHub branch protection, required checks, and `CODEOWNERS` reviewer assignment (`13`).
- Review security-critical tests (`53`), every diff, supply-chain licences (`63`), and production secret rotation at handover (`72`).
- Commission legal/tax compliance and DPDP Act 2023 / Rules 2025 counsel review.
- Record client acceptance, invoice, and payment receipt outside the product (`internal-files/delivery.md`).

---

## 5. Operating the Agent Safely & Working Rules

- Run agents inside a sandbox or dev container. **Never** enable auto-accept for destructive shell commands.
- **Never** expose production credentials, live WhatsApp tokens, or real patient phone numbers in any chat, fixture, or log. Ensure `.env*` and key files stay in `.cursorignore`.
- Use **Plan Mode** for `10`, `11`, `91`, and review prompts (`61`, `62`, `63`, `73`). Use **fresh chats** for `10`, `20`, `53`, `61`, `62`, `73`.
- Commit cleanly after every green stage; record AI tool/model in the PR description (never in code comments).
- Read **every changed file** in the diff before approving. If the agent drifts or widens scope, revert and refine the prompt instead of layering patches.

---

## 6. Skipped Prompts

| Prompt | Status | Reason |
|---|---|---|
| `32-payments.md` | Skipped | Product processes no payments or billing (`PAYMENTS = NO`; studio fee and provider bills are outside the app per `SCOPE.md`). |
| `33-files-and-storage.md` | Skipped | F1–F4 include no user file uploads or PDF/DOCX export features (`FILE_UPLOAD = NO`, `PDF_OR_DOCX_EXPORT = NO`). |
| `34-llm-features.md` | Skipped | F1–F4 use deterministic ETA/queue logic and approved WhatsApp templates, with no AI/LLM calls (`LLM = NO`). |

---

## 7. Known Doc Gaps & Standards Conflicts

1. **F3 action naming (`PILOT_SPEC.md` vs `ARCHITECTURE.md`):** `PILOT_SPEC.md` §F3 Input lists `call, skip, recall or finish`, whereas §F3 Output and `ARCHITECTURE.md` have four states (`waiting → called → serving → completed`) with a `start` action (`called → serving`). Prompts gate exact UI/API actions on `CQ-02`.
2. **Version field placement (`PILOT_SPEC.md`, `ARCHITECTURE.md`, `ADR-002`):** Docs refer interchangeably to `queue version` (`ADR-002`, `PILOT_SPEC.md`) and `Token.version` (`ARCHITECTURE.md`). Prompts enforce optimistic concurrency on both `Queue` and `Token`.
3. **ORM / Transport choices (`DEPLOYMENT.md`, `ADR-001`):** Prisma (`npx prisma migrate deploy`) is proposed in `DEPLOYMENT.md` but not locked in `ADR-002`; polling vs SSE is open under `CQ-03`. Gated in `10` and `11`.
4. **Evidence file path (`TESTING_STRATEGY.md` vs `HANDOVER.md`):** Docs ask for evidence in `TESTING_STRATEGY.md`, while agents write `docs/engineering/TEST_EVIDENCE.md` so planning docs stay untouched; `73` proposes doc updates.
5. **Standards > Docs elevations:**
   - **Privacy (`02-STANDARDS.md §S3`):** Requires structured DPDP consent records (notice version, purpose, timestamp, channel, easy withdrawal), erasure/anonymization, 1-year PII-free security log retention, and Rule 7 breach runbook (beyond `Token.consent` boolean in `ARCHITECTURE.md`), plus gating `MINORS` under DPDP s.9 / Rule 10.
   - **Auth & Webhooks (`02-STANDARDS.md §S1`):** Enforces ASVS L2 controls (Argon2id/bcrypt, `HttpOnly`/`Secure`/`SameSite` cookies, session rotation, CSRF protection, rate limiting) and **mandatory** raw-body constant-time webhook signature verification (stricter than "where supported" in `INTEGRATION_CONTRACT_WHATSAPP.md`).

---

## 8. Items for Client Legal / Compliance Review

- Applicability and effective dates of India DPDP Act 2023 and DPDP Rules 2025 (Rules 3, 6, 7, 10; cited sources note 13 May 2027 commencement for core obligations) for a clinic/OPD queue.
- Standalone privacy notice wording, WhatsApp opt-in consent language, grievance officer contact, and retention/deletion period (`CQ-05`).
- Minor/child patient contact rule (Act s.9, Rule 10): confirm guardian-only phone collection vs verifiable parental consent if minors' numbers are entered.
- WhatsApp Business API / BSP Data Processing Agreement (DPA) and security obligations (DPDP Rule 6).
- Tax treatment (GST), warranty, support, cancellation, and IP transfer terms (`CQ-06`).
