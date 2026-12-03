# Testing and acceptance — ClinicQueue

Status: **cases defined; execution not yet recorded**. Use a test clinic queue, synthetic patients and WhatsApp test mode. Every case needs fixture, environment, provider mode, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| CQ-F1-P / CQ-F1-F | Token issue | **Pass:** reception issues a unique token for the open queue/date with the approved sequence and consent state. | **Fail:** closed queue, invalid contact or duplicate issue is rejected without an unintended token; patient/public/worker cannot issue or read contacts. |
| CQ-F2-P / CQ-F2-F | Anonymous display | **Pass:** the display shows only approved token/status/ETA fields and reconnects to current state. | **Fail:** no name/phone/clinical field reaches the browser; connection loss shows reconnecting/stale state; public cannot access controls or another clinic. |
| CQ-F3-P / CQ-F3-F | Queue operations | **Pass:** reception calls, starts, skips/recalls and finishes tokens with valid transitions and audit. | **Fail:** invalid transition or stale queue version leaves the prior state unchanged; patient/public/worker cannot operate; two sessions cannot overwrite silently. |
| CQ-F4-P / CQ-F4-F | Turn notification | **Pass:** an eligible consented token receives the approved estimated-turn template and provider status is recorded. | **Fail:** no consent/opt-out, invalid recipient, provider timeout/denial leaves failed/retryable state and no false sent/delivered; public cannot send; duplicate requests do not duplicate messages. |

## State, concurrency and provider checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including skip/recall, reconnect and completed-token handling.
- Test token reset/sequence, two reception sessions acting on the same token, display reconnect and stale-data labelling.
- Replay token issue and notification requests and provider callbacks; confirm no duplicate token or WhatsApp message.
- Verify ETA wording is an estimate and changes do not create unapproved repeat notifications.

## Security and operational checks

- Public display and browser payloads contain no patient identity/contact; reception and worker permissions are enforced server-side.
- Provider credentials and patient contacts are absent from logs/public pages; retention and opt-out are verified.
- Staging smoke, backup restore and one representative token/display/queue/notification verification are recorded before M3.

## Release gate / evidence register

No unresolved critical/high security, privacy, duplicate-notification or queue-integrity defect is accepted. The clinic owner approves F1–F4, public fields/ETA/notification rules and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, provider mode, result, timestamp and reviewer |
| Queue evidence | Token/sequence, action/transition, queue version and sanitized audit |
| Notification evidence | Consent, template, idempotency key, provider reference/status and retry result |
| Handover | Accepted limitations, retention owner and client signatory |
