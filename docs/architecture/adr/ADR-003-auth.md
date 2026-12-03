# ADR-003 — Reception, public display and patient authorization

- **Status:** Accepted
- **Context:** Reception controls the queue, while the public display must be anonymous and patients must not see other patients' contact details.
- **Decision:** Use one maintained reception authentication mechanism with secure sessions and clinic-scoped authorization. Public display routes expose only a server-built projection of token number/status/approved ETA. Worker may compute ETA/send notifications but cannot operate the queue. Patient contact and notification actions are never public.
- **Consequences:** No patient account or public queue control is built. The client must own reception offboarding. Multi-clinic or patient-login features need a new ADR and price.
