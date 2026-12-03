# Handover — ClinicQueue

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹28,000 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for token issue, anonymous display, reception actions and opt-in notification |
| Live/staging application and worker | Not deployed | HTTPS URL, reception/display access and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| WhatsApp provider and credentials | Not configured | Client-owned sender/template, sandbox/live evidence and rotated secrets |
| Reception/display devices | Not configured | Device/browser owner, network access and reconnect check |
| Operational transfer | Not performed | Commands, worker/queue, monitoring, backup owner and incident runbook |
| Final client acceptance | Not recorded | Named clinic signatory and approval date |

## Product-specific artifacts to verify

- Token issue with approved prefix/daily sequence, duplicate-token handling and queue open/close behavior.
- Anonymous live display with approved fields, ETA estimate wording, reconnect and stale-data label; no patient identity or clinical data.
- Reception call/skip/recall/finish evidence, concurrent-version guard and one-serving-token rule.
- Opt-in WhatsApp alert with consent/opt-out, provider message ID and delivery/failure status; retry evidence must show no duplicate message.
- Permission evidence: patient/public/worker cannot operate the queue or read contact details.

## Open integration/compliance gates

- CQ-01: token prefix, daily reset/sequence, queue open/close and duplicate-token rule — Client clinic owner — **Open — blocker**.
- CQ-02: call/skip/recall/finish rules, counters and concurrent reception behavior — Client clinic owner — **Open — blocker**.
- CQ-03: public fields, ETA wording/algorithm, reconnect and stale-data display — Client clinic owner + Studio lead — **Open — blocker**.
- CQ-04: WhatsApp provider, template, consent/opt-out, sender and delivery webhook — Client owner + provider — **Open — blocker**.
- CQ-05: reception roles, representative queue fixture, acceptance signatory and retention — Client owner — **Open — blocker**.
- CQ-06: tax, revisions, warranty/support/cancellation and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, worker configuration, redacted `.env.example`, migrations, WhatsApp configuration, synthetic queue fixtures, display/notification samples and known limitations. Invite the client to its own hosting and WhatsApp account rather than emailing passwords. Rotate temporary provider/session secrets and remove developer access only after the client verifies token flow, display, notification and restore. Confirm token/contact/notification export, retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, provider sandbox/live mode, token/message IDs, display/device evidence, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed ClinicQueue pilot for one clinic/OPD queue**. Do not call it built, clinically integrated or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed patient data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm token/queue/display/ETA rules, WhatsApp access, reception roles, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
