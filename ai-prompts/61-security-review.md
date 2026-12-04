# 61 — Security & Privacy Architecture Review · ClinicQueue

**Stage:** Review  
**Mode:** Read-only review (DO NOT edit code) · **Fresh chat: YES**  
**Run after:** `60-self-review-and-human-pass.md`  
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/ADR-003-auth.md`, `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `docs/product/PILOT_SPEC.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S2`, `§S3`), `ai-prompts/_state/SPEC-LOCK.md`, `docs/engineering/TEST_EVIDENCE.md`  
**Anchor:** Entire built codebase (`src/`, `worker/`, `prisma/` or schema, `next.config.*`, `tests/security/`)  
**Gate:** none  
**Human inputs needed:** Human triage of every Critical/High finding into `90-bugfix.md`  
**Produces:** Ranked security/privacy findings report in chat (plus optional status update in `ai-prompts/_state/PROGRESS.md` only if permitted — or human updates)

## Role
Independent AppSec reviewer auditing ClinicQueue's source code against `ARCHITECTURE.md §Security and privacy model` and OWASP ASVS 5.0 (`02-STANDARDS.md §S1`).

## Context
- Applicable OWASP ASVS 5.0 chapters (`02-STANDARDS.md §S1`): L1 across V1, V2, V3, V4, V6, V7, V8, V11, V12, V13, V14, V15, V16; **L2 required on** V2 Validation & Business Logic, V4 API & Web Service, V6 Authentication, V7 Session Management, V8 Authorization, V13 Configuration, V14 Data Protection, and V16 Security Logging & Error Handling.
- ClinicQueue security invariants: single-clinic `businessId` check on every reception query; zero `contactRef`/PII on `/display`, browser props, or logs; Argon2id/bcrypt + `HttpOnly`/`Secure`/`SameSite` + CSRF + rate limits; raw-body constant-time HMAC verification on `/api/webhooks/whatsapp`; DPDP Rule 3/6/10 hooks (`02-STANDARDS.md §S3`).
- Remember: cite ASVS by chapter name only; never invent requirement numbers; never claim ClinicQueue "is compliant" or "is secure".

## Task
Perform a thorough, read-only code audit verifying every rule of ClinicQueue's security/privacy model and applicable ASVS 5.0 chapters, citing exact `file:line` references for both verified controls and defects.

## Process
1. **Explore (read-only):** trace every entry point (`/api/**`, Server Actions, RSC pages `/display` and `/reception`, `worker/**`, middleware, auth/session/CSRF, DB queries, logger/error handlers, `next.config.*`, `.env.example`, `.cursorignore`).
2. **Plan:** state audit checklist covering V1–V4, V6–V8, V11–V16, and DPDP technical controls in ≤ 6 bullets.
3. **Trace controls (read-only):** verify positive enforcement and look for bypasses (missing `requireReception` or `businessId` check, Prisma returning `contactRef` to RSC props, `JSON.parse` before HMAC verification, unredacted `contactRef`/tokens in logs or error `details`, pre-ticked consent, missing rate limits, `NEXT_PUBLIC_*` secrets).
4. **Compile ranked findings:** list each finding as `[Critical | High | Medium | Low]` with `file:line`, ASVS chapter / doc rule violated, exploit/failure scenario, and exact fix direction (no code edits).

## Constraints
- **Read-only:** do NOT edit source code, tests, configs, or docs.
- Standards for this stage: `02-STANDARDS.md §S1/S2/S3` (ASVS chapters by name only, DPDP technical measures without legal compliance claims).
- Check that no test secrets, real phone numbers, or bypassed security checks exist.

## Acceptance (done means)
- [ ] Every API route, server action, RSC display prop, worker entry point, and webhook handler is audited with `file:line` citations.
- [ ] Every applicable ASVS 5.0 chapter (`L1` / `L2` targets) and DPDP technical control (`S3`) has an explicit Pass / Finding / N/A note.
- [ ] Findings are ranked cleanly by severity with reproducible evidence; zero files were modified during this review.

## Failure budget
If any file or middleware route cannot be traced cleanly within one pass, list the unverified files explicitly as `NEEDS INSPECTION` rather than guessing.

## Output contract
Finish with a **security review report**: (1) files inspected, (2) ASVS 5.0 & `ARCHITECTURE.md` control table (`file:line` evidence), (3) ranked findings (`Critical`/`High`/`Medium`/`Low`), (4) positive security controls confirmed, (5) `CQ-F1`–`CQ-F4` privacy/auth gaps, (6) legal/counsel items remaining open, (7) **human review focus** (all Critical/High findings to route via `90-bugfix.md`).

## Stop and ask if
- Critical/High flaws (PII leak on `/display`, missing auth/CSRF, unsigned webhook acceptance) appear — route immediately to `90-bugfix.md` before staging (`70`).
