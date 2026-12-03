# ADR-002 — PostgreSQL for tokens, queue events and notifications

- **Status:** Accepted
- **Context:** Reception actions must be ordered and auditable, daily token numbers must not collide, and duplicate notification requests must not message a patient twice.
- **Decision:** Use PostgreSQL for `Queue`, `Token`, `QueueEvent`, `Notification`, `ProviderEvent` and `AuditEntry`. Enforce unique queue + business date + token number, a queue version for optimistic concurrency, unique notification idempotency keys and unique provider event IDs. Store contact details separately from public display projections.
- **Consequences:** Queue history and notification evidence are reproducible. The client must approve retention and public fields. Exact indexes/constraints are set after CQ-01 to CQ-04 close.
