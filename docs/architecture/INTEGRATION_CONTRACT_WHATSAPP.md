# Integration contract — WhatsApp estimated-turn alert (ClinicQueue)

Status: **proposed; provider, business number, template and sandbox/live approval not yet confirmed**. Owner: Client clinic owner + Studio lead. Close CQ-04 before build.

| Item | Contract |
|---|---|
| Provider / direction | One approved WhatsApp provider; outbound opt-in estimated-turn alert and inbound delivery/failure status. No inbound queue control or clinical messaging. |
| Sandbox vs live | Provider sandbox/test recipient first; live only after sender, template and client approval. |
| Credentials / scopes | Server-side token/secret reference with minimum send/status scopes; rotate at handover. |
| Webhook/callback | Verify delivery webhook signature where supported, validate provider message ID and persist before acknowledging. |
| Idempotency | Unique token + notification trigger + template version key; retry/callback cannot send a duplicate alert. |
| Failure / timeout | Denied template, expired token, invalid recipient, timeout or rate limit leaves `failed` with sanitized retry state and never shows “sent” or “delivered”. |
| Retry | Bounded backoff for transient failures; permanent failures stop for operator review. Manual retry reuses the same key. |
| Consent | Send only after explicit opt-in and honor opt-out. ETA is labelled an operational estimate, not a guaranteed time. |
| Data limits | Message contains only approved token/queue/ETA fields; no patient name, phone list, diagnosis or clinical data. Public display and logs exclude contact details. |
