# Product requirements — ClinicQueue

Status: proposed for client confirmation. Budget envelope: ₹28,000. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need and payer

Clinics have crowded waiting halls and patients cannot tell when to return. The buyer is the owner/manager of one clinic or hospital OPD; the buyer pays the studio **₹28,000** and pays WhatsApp/hosting/message fees directly. Today reception calls names or numbers verbally and patients wait in the room. The job is to issue one queue's tokens, show an anonymous live display, let reception call/skip/finish and send an opt-in estimated-turn WhatsApp alert. The buyer can show an orderly token flow without clinical integration.

## Users and intended result

- **Reception/operator:** configures the queue, issues tokens, calls/skips/recalls/finishes and views notification status.
- **Public display viewer:** sees only approved token numbers/status/ETA; no name, phone or clinical data.
- **Patient/token holder:** receives an opt-in notification and views the public display; cannot operate the queue.
- **Worker/service:** computes ETA and sends notifications; cannot operate tokens or change queue configuration. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Issue unique daily tokens for one clinic queue with approved sequence/reset and consent.
2. **F2:** Show a live anonymous token display with only approved public fields and reconnect/stale state.
3. **F3:** Let reception call, skip, recall and finish tokens with valid transitions, audit and concurrency guards.
4. **F4:** Send an opt-in estimated-turn WhatsApp notification with consent, provider status and idempotent retry.

## Main user journey

Reception issues a token and the patient opts in. The public display shows the anonymous queue. Reception calls/skips/finishes tokens, and the worker sends an estimated-turn alert when eligible. Provider failure remains visible for retry; duplicate requests do not duplicate tokens or messages. ETA is an operational estimate, not a guaranteed ten-minute promise.

Domain lifecycle proposal: `waiting → called → serving → completed;waiting → skipped → waiting`.

## Acceptance and success evidence

- Demonstrate F1–F4 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove duplicate token issue, concurrent reception actions, display reconnect, public-field minimization, consent/opt-out and provider failure before go-live.
- Prove a duplicate notification request/callback cannot create a second message and no public response contains patient contact data.
- No clinical diagnosis, hospital integration or guaranteed ETA claim. Agree numeric targets using a representative test queue before acceptance.

## Dependencies and launch constraints

- The client supplies token reset/sequence, queue order, recall/skip rules, public fields, ETA wording/algorithm, notification provider/template/consent, reconnect behavior and reception permissions (`PILOT_SPEC.md` §3).
- One clinic, one queue, one reception role, one public display, one WhatsApp number/template and one production environment.
- No clinical diagnosis, hospital integrations or guaranteed ten-minute estimates.

## Non-functional baseline

Use HTTPS, server-side secrets, least-privileged reception access, queue version guards, input limits and audit trails for important writes. UI must expose empty/loading/error/reconnect states, keyboard-accessible controls and mobile-readable reception/display screens. Baseline workload is one clinic queue, not a hospital platform. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. CQ-01 through CQ-05 are unresolved build/acceptance blockers; CQ-06 is a commercial gate.
