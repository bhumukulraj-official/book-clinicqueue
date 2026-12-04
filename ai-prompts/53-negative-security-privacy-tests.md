# 53 — Negative Security & Privacy Tests · ClinicQueue

**Stage:** Test  
**Mode:** Agent · **Fresh chat: YES (required — write from docs, NOT by reading implementation)**  
**Run after:** `52-e2e-acceptance.md`  
**Attach / @-reference:** `docs/product/PILOT_SPEC.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/ADR-003-auth.md`, `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `docs/engineering/TESTING_STRATEGY.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S2`, `§S3`), `ai-prompts/_state/SPEC-LOCK.md`  
**Anchor:** Route/API URL paths & test runner config ONLY (do NOT read service implementation files before designing attacks)  
**Gate:** none  
**Human inputs needed:** **Mandatory human review of all generated security/privacy tests (`02-STANDARDS.md §S2`)**  
**Produces:** Independent negative security & privacy test suite (`tests/security/...`), update to `ai-prompts/_state/PROGRESS.md`

## Role
Independent security test engineer writing black-box/grey-box abuse, authorization, privacy, and webhook forgery tests directly from ClinicQueue's specs and `02-STANDARDS.md`.

## Context
- `02-STANDARDS.md §S2`: Security-critical tests are written **test-first from docs in a fresh chat** independent of the implementation and reviewed by a human.
- Attack surfaces from `ARCHITECTURE.md` & `PILOT_SPEC.md`:
  - **Roles vs forbidden actions:** anonymous, public display viewer, patient, worker scope, and cross-clinic reception actor vs every reception mutation (`F1`, `F3`, `F4` retry, consent/erasure `39`) and worker-only endpoints.
  - **Public PII leakage (`CQ-F2-F`):** public display JSON, HTML/RSC payload, headers, and error responses must never contain `contactRef`, phone patterns, names, or secrets.
  - **Log redaction (`§Security/Ops`):** captured stdout logs during issue, notification fail, and denied requests must contain zero synthetic patient phones, cookies, `SESSION_SECRET`, or `WHATSAPP_ACCESS_TOKEN`.
  - **Inbound webhook (`INBOUND_WEBHOOK = YES`):** forged HMAC signature, tampered raw body after signing, missing signature header, and invalid payload must fail closed (`401`/`403`) without updating `Notification`.
  - **Auth/Session/CSRF/Input:** cookie mutation without CSRF token, expired/logged-out session cookie reuse, oversized body, malformed E.164 / SQL-like / HTML-injection inputs. (`EXTERNAL_FETCH = NO`, so SSRF tests are N/A.)

## Task
From `docs/` and `02-STANDARDS.md` alone, write comprehensive negative security and privacy integration tests covering every role-vs-action cell, cross-clinic isolation, PII absence on `/display` & logs, CSRF/session checks, malformed input rejection, and WhatsApp webhook forgery, then run them against the app.

## Process
1. **Explore (docs-only first):** read the attached docs and route URL map/OpenAPI/contract paths only; **do not** inspect internal implementation code so tests stay independent of coding assumptions.
2. **Plan:** draft the role × endpoint denial matrix, PII/log leak checks, and webhook forgery cases in ≤ 6 bullets.
3. **Write negative tests:** create isolated security test file(s) using synthetic canary phones (`+919999988877`) and secret tokens so any leak is trivially detected via substring/regex assertions.
4. **Execute against app:** run the new tests. If any security test **fails** (app allows forbidden action or leaks PII/stack traces), **DO NOT weaken the test** — report it immediately as a vulnerability finding for `90-bugfix.md`.
5. **Verify:** run format, lint, typecheck, tests, and `npm audit`.
6. **Flag for human review:** list every negative assertion for human sign-off per `02-STANDARDS.md §S2`.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`.
- Standards for this stage: `02-STANDARDS.md §S1/S2/S3` (fresh chat from docs, ASVS V2/V4/V6/V7/V8/V14/V16 L2 checks, raw-body webhook forgery, log redaction, zero PII leakage).
- **Anti-cheating rules:** NEVER inspect implementation code to tailor expectations, NEVER loosen status expectations (`200` instead of `401`/`403`), NEVER add `skip`/`only`, and NEVER ignore a failing security assertion.
- Do not build: SSRF tests (`EXTERNAL_FETCH = NO`) or live attacks against external/staging/production hosts.

## Acceptance (done means)
- [ ] Every forbidden `(role, action)` pair across `anonymous`, `public`, `worker`, and `other-clinic` fails closed (`401`/`403`/`404`).
- [ ] Canary `contactRef` and secrets are demonstrably absent from `/display` HTML/RSC/JSON responses, error envelopes, and captured stdout logs.
- [ ] Forged/tampered WhatsApp webhook signatures and missing CSRF tokens are rejected (`401`/`403`); logged-out sessions cannot replay.
- [ ] All security tests pass (or genuine failures are reported cleanly without weakening tests); format/lint/typecheck/`npm audit` pass.
- [ ] `ai-prompts/_state/PROGRESS.md` updated and marked **needs human security-test review**.

## Failure budget
If any security test uncovers an app vulnerability or ambiguous route path after 3 checks, stop and report the exact failing request/response without modifying the test expectation or app code in this prompt.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands & results, (3) case IDs covered (`CQ-F1-F`, `CQ-F2-F`, `CQ-F3-F`, `CQ-F4-F`, `§Security/Ops`), (4) new dependencies ("none"), (5) any vulnerabilities uncovered (for `90-bugfix.md`), (6) open questions, (7) **human review focus** (mandatory human review of every role-denial, PII-canary, log-redaction, and webhook-forgery test). Propose Conventional Commit (`test(security): add independent negative security and privacy suite`) and PR description.

## Stop and ask if
- A security test reveals a real access-control bypass, PII leak, or signature bypass (stop and route to `90-bugfix.md`).
- Route paths or auth fixture conventions cannot be inferred without reading app internals.
