# ADR-004 — Opt-in WhatsApp notification with idempotent delivery

- **Status:** Accepted
- **Context:** The requested alert depends on a WhatsApp provider and an ETA that can change. Provider callbacks can repeat and sends can time out after acceptance.
- **Decision:** Use the approved WhatsApp provider/template with server-side credentials. Persist a notification and idempotency key before sending, verify delivery webhooks where available, and store provider reference/status/sanitized error. Send only to consented, eligible tokens; opt-out suppresses future sends. ETA text is labelled as an estimate and is never a guaranteed ten-minute promise.
- **Consequences:** Provider failure leaves visible retryable state and no false success. The client must close provider/template/consent decisions. A different channel or guaranteed ETA needs new scope and review.
