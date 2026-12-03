# Deployment, integrations and operations — ClinicQueue

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, WhatsApp account, database or production URL exists yet. Runtime: one Next.js full-stack application with a bounded notification worker and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS and support for the approved live-display update mechanism, one PostgreSQL database and private export/log storage if used.
- One approved WhatsApp provider/business number, template and sandbox/live access (CQ-04), plus one reception device and one public display device/browser.
- Client clinic owner supplies token prefix/reset/sequence (CQ-01), call/skip/recall/finish and counter rules (CQ-02), public fields/ETA wording/reconnect behavior (CQ-03), reception roles, representative queue fixture, retention and acceptance signatory.
- The client pays WhatsApp, hosting and message fees directly. No hospital/clinical system or diagnosis integration is required.

## Provider-specific readiness

Close CQ-01 to CQ-04 before activation. Verify `../architecture/INTEGRATION_CONTRACT_WHATSAPP.md` in sandbox/test mode: opt-in recipient, approved template, delivery callback and failure retry. Test the anonymous display on the actual reception/display devices and confirm no patient name/phone/clinical field is exposed. A provider failure must leave a visible failed notification, not a false sent/delivered state.

## Environment separation

Use separate synthetic development, staging and production clinics, databases, WhatsApp senders and display URLs. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and reception session.
- `QUEUE_TIME_ZONE`, `TOKEN_PREFIX`, `TOKEN_DAILY_RESET`, `QUEUE_OPEN_TIME`, `QUEUE_CLOSE_TIME` — approved token/queue rules.
- `PUBLIC_DISPLAY_FIELDS`, `ETA_WORDING`, `DISPLAY_STALE_AFTER_SECONDS` — anonymous display and honest stale/reconnect behavior.
- `WHATSAPP_PROVIDER`, `WHATSAPP_API_BASE_URL`, `WHATSAPP_ACCESS_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_TEMPLATE_NAME`, `WHATSAPP_TEMPLATE_LANGUAGE`, `WHATSAPP_WEBHOOK_SECRET` — approved notification path.
- `NOTIFICATION_MAX_ATTEMPTS`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — bounded retry, recovery baseline and sanitized logging.

Never commit patient contacts, queue payloads, provider tokens or session secrets. Use synthetic patients/tokens until production consent/retention is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network and database access.
3. Deploy staging with `npm run start` behind HTTPS and start the proposed notification worker with `npm run worker`. Configure the WhatsApp sandbox webhook with signature verification. Run F1–F4 smoke and failure cases: closed queue, duplicate token, stale reception version, display disconnect, missing consent and failed send.
4. Verify token sequence/reset, call/skip/recall/finish, one serving token per approved counter rule, anonymous public fields, reconnect/stale label and opt-in notification status. Replay issue/notification requests and confirm no duplicate token/message.
5. Deploy production only after client approval. Record version, migration, queue/template versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client clinic owner/technical contact owns database backups, WhatsApp account recovery and patient/contact retention. Proposed baseline until CQ-05 closes: daily encrypted PostgreSQL backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Token/contact/notification retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe queue operation errors, display disconnects/stale projections, WhatsApp send/delivery failures, old notification jobs, database health and backup age. Alert through one client-approved channel without patient identity/contact payloads or secrets. Track WhatsApp/hosting usage against the approved cap and pause sends on repeated permanent failure or budget exhaustion.

## Minimal incident runbook

- **WhatsApp outage/expired token:** pause sends, preserve queued notifications, rotate/re-authorize and replay idempotently; verify no duplicate alerts.
- **Incorrect queue/token state:** pause reception mutations, preserve audit evidence, correct the rule and reconcile affected tokens with the clinic.
- **Patient/data exposure:** revoke affected access/keys, stop public display/share, preserve sanitized evidence and notify the client owner under the approved response process.
- **Bad deploy/migration:** stop worker/writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
