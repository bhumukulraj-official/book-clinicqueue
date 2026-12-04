# 23 — Feature F4: Opt-In Turn Notification Orchestration · ClinicQueue

**Stage:** Build  
**Mode:** Plan then Agent · **Fresh chat:** no  
**Run after:** `21-feature-F2.md`, `22-feature-F3.md` (`F1`–`F3`, ETA projection, and token transitions exist)  
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S3`, `§S6`, `§S7`), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/product/PILOT_SPEC.md` (`§2 F4`), `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `docs/architecture/adr/ADR-004-notification.md`, `docs/engineering/TESTING_STRATEGY.md` (`CQ-F4-P`, `CQ-F4-F`)  
**Anchor:** `F1` golden example files (`20-feature-F1.md`)  
**Gate:** `CQ-03`, `CQ-04` (ETA threshold/wording, approved template, consent/opt-out rule closed or approved assumption in `_state/SPEC-LOCK.md`)  
**Human inputs needed:** none (uses provider interface / fake at boundary; live HTTP client built in `30`)  
**Produces:** Notification eligibility & ETA-trigger domain logic, notification queueing/retry service, reception notification status & retry UI, unit + integration tests (`CQ-F4-P`, `CQ-F4-F`), update to `ai-prompts/_state/PROGRESS.md`

## Role
Senior full-stack engineer implementing ClinicQueue's F4 opt-in estimated-turn notification lifecycle, eligibility rules, and reception retry surface.

## Context
- `PILOT_SPEC.md §2 F4` & `ADR-004`: Eligible tokens (`waiting` + active opt-in `ConsentRecord` + not `opted_out` + valid `contactRef` + matching `CQ-03`/`CQ-04` trigger position/ETA) enqueue one `Notification` (`queued`, `sent`, `delivered`, `failed`, `opted_out`) with deterministic idempotency key (`tokenId:trigger:templateVersion`).
- **Invariants:** Notification state is completely separate from `Token` state; ETA fluctuations must **not** trigger duplicate unapproved repeat alerts (`TESTING_STRATEGY.md`); ETA text is always labelled an operational estimate, never a 10-minute guarantee; provider failure leaves `failed` with sanitized error for operator retry (reusing the same idempotency key) and never false `sent`/`delivered`.
- Roles: Worker creates/updates sends (`35`); reception views notification status and triggers approved manual retries; public/patient cannot send or retry; worker cannot alter consent or token status.

## Task
Implement pure notification-eligibility & idempotency-key builders, `enqueueEligibleNotifications` and `retryFailedNotification` services (against an abstract WhatsApp sender port implemented in `30`), reception status/retry API + UI panel, and unit/integration tests covering `CQ-F4-P` and `CQ-F4-F` with a test-boundary sender fake.

## Process
1. **Explore (read-only):** inspect `F1`–`F3`, `SPEC-LOCK.md` (`CQ-03`/`CQ-04`), `INTEGRATION_CONTRACT_WHATSAPP.md`, and `ADR-004-notification.md`.
2. **Plan:** define trigger rule, idempotency key format, state transitions (`queued → sent → delivered` / `failed` / `opted_out`), and retry behavior in ≤ 6 bullets.
3. **Tests first:** write unit tests (eligibility filter, opt-out suppression, non-repeat on ETA jitter, idempotency key stability) and real-DB integration tests for `CQ-F4-P` (eligible consented token queues & dispatches via fake sender, records provider ref) and `CQ-F4-F` (missing consent/opted-out suppressed, invalid/failed send records `failed` + sanitized error without mutating token state, duplicate trigger/retry reuses key without duplicate send, public/patient denied, worker denied retry/consent mutation). Verify tests fail first.
4. **Implement:** pure eligibility evaluator, transactional `Notification` + `AuditEntry` service, reception status/retry route (`requireReception` + CSRF), and reception notification status view (with clear retry/failure banner and empty state when none queued).
5. **Verify:** run unit + integration tests, format, lint, typecheck, and `npm audit`.
6. **Self-review:** confirm zero patient phone numbers in logs/errors, zero template PII beyond `INTEGRATION_CONTRACT_WHATSAPP.md`, and clean separation from `30` HTTP transport.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md` and mirror `20-feature-F1.md`.
- Standards for this stage: `02-STANDARDS.md §S1/S3/S6/S7` (opt-in/opt-out check before every queue/send, idempotency key uniqueness, sanitized errors, zero PII in logs).
- Do not build: SMS/email fallback channels (`SCOPE.md`), inbound WhatsApp patient chat replies, real Meta/BSP HTTP calls (`30`), or automatic retries without backoff (`35`).

## Acceptance (done means)
- [ ] `CQ-F4-P`: consented eligible token creates one `Notification` with deterministic idempotency key and records `sent`/`delivered` via fake port.
- [ ] `CQ-F4-F`: unconsented/opted-out tokens never queue or send; ETA fluctuations do not re-trigger; simulated provider failures stay `failed` with sanitized error and manual retry reuses the same key; unauthorized roles denied.
- [ ] `Token` state remains untouched by notification success/failure; logs expose zero `contactRef` or message payloads.
- [ ] Format, lint, typecheck, tests, and `npm audit` pass; `ai-prompts/_state/PROGRESS.md` updated.

## Failure budget
If idempotency under repeated queue events or retry key generation creates duplicate `Notification` rows after 3 attempts, stop and report the exact trigger/DB constraint conflict.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands & outputs, (3) case IDs covered (`CQ-F4-P`, `CQ-F4-F`, `§State/Concurrency`), (4) new dependencies ("none"), (5) assumptions (`CQ-03`/`CQ-04`), (6) open questions, (7) **human review focus** (eligibility & opt-out guard, idempotency key, sanitized error storage, role checks). Propose Conventional Commit (`feat(f4): add opt-in turn notification orchestration and retry UI`) and PR description.

## Stop and ask if
- `CQ-03` (ETA trigger threshold) or `CQ-04` (template parameters, opt-out rules) is not closed or approved in `_state/SPEC-LOCK.md`.
- Template parameters require patient name or clinical info (`INTEGRATION_CONTRACT_WHATSAPP.md` forbids this).
