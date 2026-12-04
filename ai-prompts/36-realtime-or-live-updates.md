# 36 — Live Display Updates, Reconnect & Stale State · ClinicQueue

**Stage:** Build  
**Mode:** Plan then Agent · **Fresh chat:** no  
**Run after:** `21-feature-F2.md`, `22-feature-F3.md` (display projection and queue version mutations exist)  
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S4`, `§S12`), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/product/PILOT_SPEC.md` (`§2 F2`, `§State and action rules`), `docs/product/SCOPE.md` (`§Go/no-go`), `docs/architecture/adr/ADR-001-stack.md`, `docs/operations/DEPLOYMENT.md`  
**Anchor:** `21-feature-F2.md` display endpoint & `/display` component  
**Gate:** `CQ-03` (polling vs SSE transport, reconnect interval, `DISPLAY_STALE_AFTER_SECONDS` closed or approved assumption in `_state/SPEC-LOCK.md`)  
**Human inputs needed:** none  
**Produces:** Live update endpoint/poller (per `CQ-03`), version-monotonic client state reducer, reconnect snapshot reload & stale-banner UI, unit + integration tests (`CQ-F2-P`, `CQ-F2-F`), update to `ai-prompts/_state/PROGRESS.md`

## Role
Senior Next.js frontend/realtime engineer implementing ClinicQueue's honest, version-ordered live display refresh and reconnect recovery.

## Context
- `PILOT_SPEC.md §2 F2` & `SCOPE.md §Go/no-go`: Display updates must be ordered by `Queue.version`; reconnect **must** reload authoritative queue state; connection loss shows reconnecting/last-updated state; data older than `DISPLAY_STALE_AFTER_SECONDS` is visibly labelled stale and never presented as live.
- `ADR-001` & `02-STANDARDS.md §S12`: Use the simplest maintained polling or SSE mechanism approved in `CQ-03` (never introduce Socket.io/Pusher/Redis pubsub by default).
- Low-end clinic hardware & unstable OPD Wi-Fi require backoff on reconnect without tight retry loops or browser memory leaks.

## Task
Implement the `CQ-03`-approved polling or SSE transport for `/display`, a pure monotonic state reducer (`applyDisplaySnapshot` rejecting older `queueVersion` packets), authoritative snapshot sync on reconnect/visibility-change, and explicit `"Reconnecting"` / `"Stale — last updated ..."` non-colour UI banners.

## Process
1. **Explore (read-only):** inspect `21-feature-F2.md`, `SPEC-LOCK.md` (`CQ-03`), `DEPLOYMENT.md` (`DISPLAY_STALE_AFTER_SECONDS`), and `ADR-001`.
2. **Plan:** confirm polling vs SSE choice from `CQ-03`, reconnect backoff, stale threshold logic, and client state reducer in ≤ 6 bullets.
3. **Tests first:** write unit tests for the display state reducer (`CQ-F2-P` accepts newer `queueVersion`; `CQ-F2-F` drops out-of-order lower `queueVersion`, marks stale once `now - lastSyncedAt > DISPLAY_STALE_AFTER_SECONDS`, resets stale on fresh authoritative snapshot) and integration tests for `/api/display` live/SSE response headers (`Cache-Control: no-store`, zero PII). Confirm tests fail first.
4. **Implement:** update `/api/display` (or `/api/display/stream` if SSE in `CQ-03` with clean heartbeat & abort cleanup), pure reducer, and `/display` hook with reconnect backoff + `aria-live` status banner.
5. **Verify:** run unit + integration tests, format, lint, typecheck, and `npm audit`.
6. **Self-review:** verify stream/interval cleanup on unmount, rate limits on public endpoint, and zero PII in stream payloads.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md` and mirror `21-feature-F2.md`.
- Standards for this stage: `02-STANDARDS.md §S1/S4/S12` (no caching of stale projections, public endpoint rate limits, `aria-live` stale announcements not colour-only, simplest polling/SSE mechanism).
- Do not build: WebSockets/third-party realtime SaaS (`ADR-001`), multi-clinic live broadcast rooms, or automatic silent suppression of disconnect warnings.

## Acceptance (done means)
- [ ] `CQ-F2-P`: `/display` updates monotonically by `queueVersion` and fetches authoritative snapshot upon reconnect.
- [ ] `CQ-F2-F`: stale/disconnected states beyond `DISPLAY_STALE_AFTER_SECONDS` visibly show stale/reconnecting text and last-updated time (`Asia/Kolkata`).
- [ ] Out-of-order older `queueVersion` updates are ignored; SSE/polling timers clean up cleanly with zero leaks.
- [ ] Format, lint, typecheck, tests, and `npm audit` pass; `ai-prompts/_state/PROGRESS.md` updated.

## Failure budget
If SSE stream connections hit Next.js buffering/serverless timeout or reconnect loops spike requests after 3 attempts, stop and ask whether `CQ-03` should switch to simple interval polling.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands & outputs, (3) case IDs covered (`CQ-F2-P`, `CQ-F2-F`, `§State/Concurrency`), (4) new dependencies ("none"), (5) assumptions (`CQ-03`), (6) open questions, (7) **human review focus** (version monotonicity, reconnect reload, stale banner, stream/timer cleanup). Propose Conventional Commit (`feat(display): add version-ordered live updates and stale reconnect state`) and PR description.

## Stop and ask if
- `CQ-03` (polling vs SSE, `DISPLAY_STALE_AFTER_SECONDS`, reconnect rule) is missing from `_state/SPEC-LOCK.md`.
- Hosting environment (`DEPLOYMENT.md`) does not support long-lived SSE connections if SSE was chosen.
