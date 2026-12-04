# ClinicQueue — Build Progress Ledger

Last updated: NOT STARTED
Current milestone target: M1 — scope feasibility

## Prompt Status

| Prompt | Stage | Gate | Status | Notes / Commit |
|---|---|---|---|---|
| `10-discovery-spec-lock.md` | Start | `CQ-01`–`CQ-06`, `MINORS` | NOT STARTED | |
| `11-plan.md` | Start | `CQ-01`–`CQ-05` | NOT STARTED | |
| `12-scaffold.md` | Start | none | NOT STARTED | |
| `13-ci-guardrails.md` | Start | none | NOT STARTED | |
| `14-data-model.md` | Start | `CQ-01`, `CQ-02` | NOT STARTED | |
| `15-auth-permissions.md` | Start | `CQ-05` | NOT STARTED | |
| `16-cross-cutting-foundations.md` | Start (before `20+`) | none | NOT STARTED | |
| `20-feature-F1.md` | Build (**Golden Example**) | `CQ-01` | NOT STARTED | |
| `21-feature-F2.md` | Build | `CQ-03` | NOT STARTED | |
| `22-feature-F3.md` | Build | `CQ-02` | NOT STARTED | |
| `23-feature-F4.md` | Build | `CQ-03`, `CQ-04` | NOT STARTED | |
| `30-integration-whatsapp.md` | Build | `CQ-04` | NOT STARTED | |
| `35-background-work.md` | Build | `CQ-01`, `CQ-03`, `CQ-04` | NOT STARTED | |
| `36-realtime-or-live-updates.md` | Build | `CQ-03` | NOT STARTED | |
| `38-ui-states-and-a11y.md` | Build | `CQ-03` | NOT STARTED | |
| `39-privacy-consent-retention.md` | Build | `CQ-04`, `CQ-05`, `MINORS` | NOT STARTED | |
| `50-unit-test-gap-pass.md` | Test | none | NOT STARTED | |
| `51-integration-tests.md` | Test | none | NOT STARTED | |
| `52-e2e-acceptance.md` | Test | none | NOT STARTED | |
| `53-negative-security-privacy-tests.md` | Test (Fresh chat) | none | NOT STARTED | |
| `54-concurrency-idempotency-resilience.md` | Test | none | NOT STARTED | |
| `55-test-evidence-register.md` | Test | `CQ-05` | NOT STARTED | |
| `56-accessibility-and-responsive-checks.md` | Test | none | NOT STARTED | |
| `57-performance-smoke.md` | Test | none | NOT STARTED | |
| `60-self-review-and-human-pass.md` | Review | none | NOT STARTED | |
| `61-security-review.md` | Review (Fresh chat) | none | NOT STARTED | |
| `62-independent-review.md` | Review (Fresh chat) | none | NOT STARTED | |
| `63-supply-chain-and-license-audit.md` | Review | none | NOT STARTED | |
| `70-deployment-staging.md` | Ship | `CQ-04` | NOT STARTED | |
| `71-backup-restore-runbook.md` | Ship | `CQ-05` | NOT STARTED | |
| `72-handover-docs.md` | Ship | `CQ-05` | NOT STARTED | |
| `73-release-gate-audit.md` | Ship (Fresh chat) | `CQ-05`, `CQ-06`, `MINORS` | NOT STARTED | |

---

## Acceptance Cases & Required Checks (`docs/engineering/TESTING_STRATEGY.md`)

| Case ID / Check | Owning Prompt(s) | Level | Status | Evidence Ref |
|---|---|---|---|---|
| `CQ-F1-P` (Unique token issue, open queue/date, approved sequence & consent) | `20-feature-F1.md` | Unit + Integration + E2E | NOT RUN | |
| `CQ-F1-F` (Reject closed queue, invalid contact, duplicate issue; deny patient/public/worker & cross-clinic) | `20-feature-F1.md`, `53` | Unit + Integration | NOT RUN | |
| `CQ-F2-P` (Public display shows approved token/status/ETA only & reconnects cleanly) | `21-feature-F2.md`, `36` | Unit + Integration + E2E | NOT RUN | |
| `CQ-F2-F` (Zero name/phone/clinical data to browser; stale/reconnecting label; deny public controls & cross-clinic) | `21-feature-F2.md`, `36`, `53` | Integration + E2E | NOT RUN | |
| `CQ-F3-P` (Call, start, skip, recall, finish with valid transitions & audit) | `22-feature-F3.md` | Unit + Integration + E2E | NOT RUN | |
| `CQ-F3-F` (Invalid transition/stale version leaves state unchanged; deny patient/public/worker; prevent 2-session overwrite) | `22-feature-F3.md`, `53`, `54` | Unit + Integration | NOT RUN | |
| `CQ-F4-P` (Eligible consented token sends approved estimated-turn template & records provider status) | `23-feature-F4.md`, `30`, `35` | Unit + Integration + E2E | NOT RUN | |
| `CQ-F4-F` (Opt-out/no-consent blocked; timeout/denial leaves `failed`; deny public; duplicate requests do not duplicate message) | `23-feature-F4.md`, `30`, `39`, `53`, `54` | Unit + Integration | NOT RUN | |
| `TESTING_STRATEGY §State/Concurrency` (All legal/illegal transitions, daily reset, 2-session race, issue/callback replay, ETA estimate non-repeat) | `22`, `30`, `35`, `36`, `50`, `54` | Unit + Integration | NOT RUN | |
| `TESTING_STRATEGY §Security/Ops` (Zero PII in logs/public payloads, retention/opt-out, staging smoke, backup restore) | `15`, `16`, `39`, `53`, `70`, `71` | Integration + Ops drill | NOT RUN | |

---

## Decisions and Deviations
*(Populate from `_state/SPEC-LOCK.md` and approved ADRs during build; keep factual.)*
