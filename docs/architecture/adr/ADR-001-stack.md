# ADR-001 — Next.js full-stack application

- **Status:** Accepted
- **Context:** ClinicQueue needs a reception UI, an anonymous live display and a small notification worker for one clinic queue.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and a bounded worker for ETA/notification processing. Use server-sent events or the simplest maintained polling mechanism approved for the display; no separate realtime platform by default.
- **Consequences:** One deployment fits ₹28,000. The client must approve hosting and display refresh behavior. A hospital integration or multi-clinic realtime platform requires a new ADR and scope/price review.
