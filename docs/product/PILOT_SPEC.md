# Pilot specification — ClinicQueue

Status: **Proposed for client confirmation**. Price: **₹28,000**. Buyer: Clinic / Hospital OPD. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need, payer and current workflow

Clinics have crowded waiting halls and patients cannot tell when to return. The buyer is the owner/manager of one clinic or hospital OPD; the buyer pays the studio **₹28,000** and pays WhatsApp/hosting/message fees directly. Today reception calls names or numbers verbally and patients wait in the room. The job is to issue one queue's tokens, show an anonymous live display, let reception call/skip/finish and send an opt-in estimated-turn WhatsApp alert. The buyer can show shorter perceived waits and an orderly token flow without clinical integration. Success means F1–F4 pass on a test queue, duplicate tokens/notifications are prevented, public fields contain no patient identity and the client signs off the evidence.

Current cost baseline to confirm before M1: daily patients, reception calls/queue-management minutes, current token/display/SMS spend and peak waiting-time evidence. No numeric waiting-time, staffing or patient-satisfaction improvement is claimed.

### Constraints and assumptions

One clinic, one queue, one reception role, one public display, one WhatsApp number/template and one production environment. No clinical diagnosis, hospital integration or guaranteed ten-minute estimate. The client supplies token reset/prefix/daily sequence, queue order, recall/skip rules, public fields, ETA wording/algorithm, notification provider/template/consent, reconnect behavior and reception permissions. ETA is an operational estimate and can change as the queue moves.

## 2. FRD-level behavior

### Roles and permissions

- **Reception/operator:** configures the queue, issues tokens, calls/skips/recalls/finishes tokens and views notification status.
- **Public display viewer:** sees only token numbers and status/ETA fields approved for display; no name, phone or clinical data.
- **Patient/token holder:** receives an opt-in notification and may view only the public display; cannot operate the queue.
- **Worker/service:** computes ETA and sends approved notifications; cannot call/skip/finish tokens or change queue configuration.
- **Anonymous/public:** no reception or notification administration.

### F1 — Issue tokens for one clinic queue

- **Actor:** Reception/operator.
- **Input:** queue/date, optional patient contact for notification, consent flag and token-issue action.
- **Output:** unique daily token in `waiting` with sequence, issued time and optional notification subscription.
- **Validation:** queue is open, daily sequence/prefix and contact/consent are valid; one active token per approved patient/contact rule if configured.
- **Empty state:** no tokens shows an empty queue and an issue action.
- **Error state:** closed queue, invalid contact or duplicate issue is rejected with a visible reason; no token is consumed unless the approved sequence rule says so.
- **Permission failure:** patient/public/worker cannot issue tokens or read contact details; cross-clinic queue access is denied.

### F2 — Show live anonymous token display

- **Actor:** Public display viewer; worker publishes updates.
- **Input:** current called/serving token and approved waiting/ETA fields.
- **Output:** live anonymous display with token number, status and optional estimated-turn wording.
- **Validation:** only approved public fields are exposed; updates are ordered by queue version; reconnect fetches current state.
- **Empty state:** no active tokens shows “No active tokens” and the clinic's approved message.
- **Error state:** connection loss shows reconnecting/last-updated state; stale data is labelled and not presented as live.
- **Permission failure:** public cannot access patient contact, queue controls or other clinics; hidden fields are not sent to the browser.

### F3 — Reception call, skip and finish

- **Actor:** Reception/operator.
- **Input:** token ID, action `call`, `skip`, `recall` or `finish`, optional reason and queue version.
- **Output:** token in `called`, `serving`, `completed`, or `skipped → waiting` under the approved rule, with audit.
- **Validation:** only valid transitions; one active serving token per counter/queue rule; version guard prevents two reception sessions overwriting each other.
- **Empty state:** no waiting tokens shows no call action and a true empty queue.
- **Error state:** stale token/version or invalid transition leaves the prior state unchanged and shows a refresh/retry message.
- **Permission failure:** patient/public/worker cannot call/skip/finish; cross-clinic token actions are denied.

### F4 — Send opt-in estimated-turn notification

- **Actor:** Worker sends; reception may retry under the approved rule.
- **Input:** consented token/contact, approved WhatsApp template, current ETA/queue position and notification idempotency key.
- **Output:** notification in `queued`, `sent`, `delivered`, `failed` or `opted_out`, linked to token and provider reference.
- **Validation:** consent and template/recipient are valid; ETA is labelled as an estimate; one notification per token/trigger under the approved rule.
- **Empty state:** no consented/eligible token means no send and no fabricated notification.
- **Error state:** provider timeout/denial/invalid recipient leaves `failed` with sanitized retry state; no false “sent” or “delivered”.
- **Permission failure:** worker cannot change consent or queue state; public cannot send/retry; opted-out contacts are not sent.

### State and action rules

`waiting → called → serving → completed`; `waiting → skipped → waiting`

- Token issue: creates `waiting`; daily sequence/reset follows CQ-01.
- Reception call: `waiting → called`; starting service: `called → serving`; finish: `serving → completed`.
- Skip: `waiting/called → skipped`; recall under the approved rule returns `skipped → waiting` with the same token and audit, not a duplicate token.
- Notification eligibility is evaluated from the approved queue position/ETA and consent; provider acceptance/delivery updates notification state, not token state.
- Reconnect reads the current queue version; duplicate issue/notification requests use idempotency keys and cannot create duplicate tokens/messages.
- Completed/skipped tokens are not callable without the approved recall path; all transitions are audited.

## 3. Open decisions

| ID | Decision | Owner | Status | Due gate / build impact |
|---|---|---|---|---|
| CQ-01 | Token prefix, daily reset/sequence, queue open/close and duplicate-token rule | Client clinic owner | **Open — blocker** | M1; blocks F1 |
| CQ-02 | Call/skip/recall/finish rules, counters and concurrent reception behavior | Client clinic owner | **Open — blocker** | M1; blocks F3 |
| CQ-03 | Public display fields, ETA wording/algorithm, reconnect and stale-data display | Client clinic owner + Studio lead | **Open — blocker** | M1; blocks F2/F4 |
| CQ-04 | WhatsApp provider, template, consent/opt-out, sender and delivery webhook | Client owner + provider | **Open — blocker** | M1; blocks F4 |
| CQ-05 | Reception roles/permissions, representative queue fixture, acceptance signatory and retention | Client owner | **Open — blocker** | M2/M3; blocks acceptance |
| CQ-06 | Tax treatment, revisions, warranty/support/cancellation/IP | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved token, queue, display, notification and acceptance-owner items must be closed before a development prompt is treated as build-ready.
