# 21 — Feature F2: Live Anonymous Token Display · ClinicQueue

**Stage:** Build  
**Mode:** Plan then Agent · **Fresh chat:** no  
**Run after:** `20-feature-F1.md` (`F1` golden example exists)  
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S4`, `§S6`, `§S7`), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/product/PILOT_SPEC.md` (`§2 F2`), `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/ADR-001-stack.md`, `docs/architecture/adr/ADR-003-auth.md`, `docs/engineering/TESTING_STRATEGY.md` (`CQ-F2-P`, `CQ-F2-F`)  
**Anchor:** `F1` golden example files (`src/domain/`, `src/services/`, `src/app/api/`, `src/components/` from `20-feature-F1.md`)  
**Gate:** `CQ-03` (public display fields, ETA wording/algorithm, reconnect & stale-data display, polling vs SSE closed or approved assumption in `_state/SPEC-LOCK.md`)  
**Human inputs needed:** none  
**Produces:** Anonymous display projection domain logic + ETA helper, public display API endpoint, `/display` screen UI, unit + integration tests (`CQ-F2-P`, `CQ-F2-F`), update to `ai-prompts/_state/PROGRESS.md`

## Role
Senior full-stack engineer implementing ClinicQueue's F2 anonymous waiting-room token display, strictly mirroring the `F1` golden example.

## Context
- `PILOT_SPEC.md §2 F2` & `SCOPE.md §Go/no-go`: Public display shows only approved anonymous fields (current called/serving token, waiting list/count, optional `ETA_WORDING` explicitly marked as an operational estimate), ordered by `Queue.version`.
- **Zero PII rule (`ADR-003`):** Patient name, `contactRef` (phone), consent status, notification history, and clinical data must **never** be selected in public queries or serialized to the browser.
- Empty state displays `"No active tokens"` plus the clinic's approved message. Disconnected/stale state (`DISPLAY_STALE_AFTER_SECONDS`) must show a visible reconnecting/stale label and never pretend stale tokens are live (`36` handles advanced live transport/reconnect polish).

## Task
Implement the pure server-side anonymous display projection & ETA calculation module, the public projection endpoint (scoped to the configured clinic/display slug; no controls or cross-clinic leakage), and the accessible high-contrast `/display` page, copying `20-feature-F1.md`'s structure and test conventions.

## Process
1. **Explore (read-only):** read `F1` golden example files, `SPEC-LOCK.md` (`CQ-03`), `PILOT_SPEC.md §F2`, and `TESTING_STRATEGY.md`.
2. **Plan:** summarize projection DTO fields, ETA formula/wording, empty/stale/cross-clinic rules, and files to touch in ≤ 6 bullets.
3. **Tests first:** write unit tests (ETA estimation wording + projection serializer explicitly stripping non-public keys) and real-DB integration tests for `CQ-F2-P` (returns approved fields ordered by queue version, shows `"No active tokens"` when empty) and `CQ-F2-F` (response JSON contains zero `contactRef`/phone/consent/internal fields; invalid/other-clinic display key fails closed; public cannot call queue controls). Confirm tests fail first.
4. **Implement:** add pure projection & ETA domain functions, read-only public query service (explicit Prisma `select` allow-list — never `include` sensitive relations), thin public route with rate limiting, and `/display` UI component with high-contrast large typography and `aria-live="polite"`.
5. **Verify:** run unit + integration tests, format, lint, typecheck, and `npm audit`.
6. **Self-review:** inspect browser payload DTOs and verify no `contactRef`, `name`, or queue mutation endpoints appear on public routes.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md` and mirror `20-feature-F1.md`'s layout.
- Standards for this stage: `02-STANDARDS.md §S1/S4/S6/S12` (server-side DTO allow-list, public rate limits, distance-readable contrast + non-colour status indicators, no patient PII).
- Do not build: audio/TTS beyond optional non-essential cue, multi-clinic directory, patient-facing token booking, or reception controls on `/display`.
- Never present ETA as a guaranteed "your turn in 10 minutes" promise.

## Acceptance (done means)
- [ ] `CQ-F2-P`: `/display` and public endpoint return only approved fields (`tokenNumber`, `status`, operational `etaDisplay`, `queueVersion`, `generatedAt`) and `"No active tokens"` empty state.
- [ ] `CQ-F2-F`: zero `contactRef`, phone patterns, names, or clinical fields appear in server responses or serialized Next.js page props; cross-clinic/invalid display access fails closed.
- [ ] Tests named after `CQ-F2-P` and `CQ-F2-F` pass; format, lint, typecheck, and `npm audit` pass.
- [ ] `ai-prompts/_state/PROGRESS.md` updated.

## Failure budget
If Next.js RSC prop serialization leaks internal DB fields or public route caching serves stale tokens after 3 attempts, stop and report the exact caching/serialization behavior.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands & outputs, (3) case IDs covered (`CQ-F2-P`, `CQ-F2-F`), (4) new dependencies ("none"), (5) assumptions (`CQ-03`), (6) open questions, (7) **human review focus** (Prisma `select` allow-list, RSC prop serialization, ETA wording, rate limit). Propose Conventional Commit (`feat(f2): add anonymous live token display projection and view`) and PR description.

## Stop and ask if
- `CQ-03` (approved public fields, ETA wording, display access URL/slug) is missing from `_state/SPEC-LOCK.md`.
- Any requested display field could identify a patient.
