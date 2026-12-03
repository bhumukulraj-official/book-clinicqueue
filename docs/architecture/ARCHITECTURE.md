# Architecture — ClinicQueue

Status: proposed minimal design for the ₹28,000 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Decision records are in `adr/`.

## Deployment shape and modules

**One Next.js full-stack application with a bounded notification worker.** Modules: reception identity/queue configuration → token issue → queue operations/version guard → anonymous display projection → ETA/consent/notification → provider status → audit. Every mutation passes server-side validation and clinic-scope authorization. No clinical/hospital module exists.

Data flow: reception token/queue action → PostgreSQL transaction/queue event → display projection and ETA evaluation → opted-in WhatsApp notification → provider status. Display updates use the simplest maintained polling/SSE mechanism approved in CQ-03. Provider failure leaves retryable notification state and never false success.

## Conceptual data model and access

- `Queue(id,businessId,name,status,tokenPrefix,sequenceRule,openHours)` — Reception read/write; Worker read; Public read approved status only.
- `Token(id,queueId,businessDate,tokenNumber,status,contactRef,consent,issuedAt,version)` — Reception read/create/operate; Worker read eligible; Public read token number/status only through projection.
- `QueueEvent(id,tokenId,actor,action,fromState,toState,reason,createdAt)` — Reception read; service append.
- `Notification(id,tokenId,channel,templateVersion,idempotencyKey,providerReference,status,sanitizedError,nextAttemptAt)` — Reception read/retry; Worker create/update; Patient receives own message only.
- `ProviderEvent(id,businessId,providerEventId,payloadHash,processedAt)` — Worker create; unique provider event ID.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Reception read; service append. Redact contacts/provider secrets.

All entities carry stable IDs, business scope and created/updated timestamps. Unique queue + business date + token number and notification idempotency key. Contact data is not part of the public projection. Exact constraints/retention are implemented after CQ-01 to CQ-05 close.

## State flow and invariants

`waiting → called → serving → completed`; `waiting → skipped → waiting`

- Token issue creates `waiting`; daily sequence/reset follows CQ-01.
- Reception call: `waiting → called`; start: `called → serving`; finish: `serving → completed`.
- Skip: `waiting/called → skipped`; approved recall returns `skipped → waiting` with the same token and audit, not a duplicate.
- Notification state is separate from token state. Provider acceptance/delivery updates notification only.
- Reconnect reads current queue version; duplicate issue/notification requests use idempotency keys and cannot duplicate tokens/messages.
- Completed/skipped tokens are not callable without the approved recall path. Invalid transitions and stale versions are rejected.

## Security and privacy model

- Single-clinic scope. Every queue/token/notification query checks business ownership; public routes expose only the server-built anonymous projection.
- Use one maintained reception auth mechanism with secure sessions. Worker may compute ETA/send notifications but cannot operate the queue. Public cannot access contacts or controls.
- Verify notification delivery webhooks where available, validate consent/recipient/template and parameterize database access. Store provider credentials server-side and rotate at handover.
- Record audit entries for issue, call, skip, recall, finish, notification and denied attempts. Redact patient contacts and message payloads from logs.
- Use synthetic patients/provider test mode until production approval. Agree retention/backup and opt-out handling before live messages.

## Product-specific safety / design decisions

- Public display never exposes patient name, phone or clinical data.
- ETA is an operational estimate, not a guaranteed ten-minute promise.
- Notifications require opt-in and honor opt-out; provider failure never shows false success.
- Queue mutations use version guards and audit; duplicate requests cannot duplicate tokens/messages.

These decisions are recorded with Status, Context, Decision and Consequences in `adr/`.
