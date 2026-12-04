# 38 — UI States, Mobile Reception & Display Accessibility · ClinicQueue

**Stage:** Build  
**Mode:** Plan then Agent · **Fresh chat:** no  
**Run after:** `20-feature-F1.md`, `21-feature-F2.md`, `22-feature-F3.md`, `23-feature-F4.md`, `36-realtime-or-live-updates.md`  
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S4`, `§S12`), `ai-prompts/_state/SPEC-LOCK.md`, `docs/product/PILOT_SPEC.md`, `docs/product/PRD.md`  
**Anchor:** `20-feature-F1.md` & `21-feature-F2.md` UI components  
**Gate:** `CQ-03` (public display layout/ETA wording closed or approved assumption in `_state/SPEC-LOCK.md`)  
**Human inputs needed:** none  
**Produces:** Unified UI state coverage (loading, empty, error, permission denied, 409 conflict), WCAG 2.2 AA polish across `/login`, `/reception`, and `/display`, component/UI tests, update to `ai-prompts/_state/PROGRESS.md`

## Role
Senior frontend accessibility engineer hardening ClinicQueue's reception desk and waiting-room display UI for Indian clinics on low-end Android phones and OPD display screens.

## Context
- `PRD.md §Non-functional baseline`: UI must expose empty/loading/error/reconnect states, keyboard-accessible controls, and mobile-readable reception/display screens.
- `02-STANDARDS.md §S4` (WCAG 2.2 Level AA): full keyboard navigation, visible focus not hidden under sticky headers, 4.5:1 text / 3:1 UI contrast, ≥ 24×24 CSS px pointer targets (prefer 44×44 px on phone reception actions), 320 px width / 200% zoom reflow with zero horizontal scroll, programmatic labels, descriptive error messages, live regions, `prefers-reduced-motion`, distance-readable public display, and paste/password-manager friendly login.
- `02-STANDARDS.md §S12`: lean client JS bundle and low CLS for slow clinic networks.

## Task
Audit and refine all ClinicQueue screens (`/login`, `/reception` covering F1/F3/F4, `/display` covering F2) so every state (`loading`, `empty`, `error`, `409 conflict`, `reconnecting/stale`, `permission denied`) is cleanly handled, semantically marked up, mobile-first, and keyboard-operable.

## Process
1. **Explore (read-only):** inspect all Next.js pages, layout, CSS/Tailwind styles, and form components from `15`, `20`–`23`, and `36`.
2. **Plan:** list UI state gaps, contrast/target adjustments, semantic landmark fixes, and responsive/mobile improvements in ≤ 6 bullets.
3. **Tests first:** add React/component or headless DOM tests asserting: programmatic `<label>` & error associations on login and issue-token forms; consent checkbox defaults to **unchecked**; empty waiting queue hides `Call` action (`F3`); `"No active tokens"` renders when display is empty (`F2`); `409` conflict shows actionable refresh message; `aria-live` announces called token & stale state. Confirm failing assertions before edits.
4. **Implement:** add semantic landmarks (`header`, `main`, `section`), keyboard focus styles, ≥ 44×44 px mobile action targets, high-contrast distance typography on `/display`, explicit status badges (text + icon, never colour-only), `prefers-reduced-motion` guard, and clean error/permission boundaries.
5. **Verify:** run unit/component tests, build (`npm run build` checking client JS sizes), format, lint, typecheck, and `npm audit`.
6. **Self-review:** verify no extra UI libraries/icon bloat were added and no PII fields crept into `/display`.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`.
- Standards for this stage: `02-STANDARDS.md §S4/S12` (WCAG 2.2 AA, 320px/200% zoom reflow, non-colour status, paste-friendly auth, lean Android bundle).
- Do not build: dark/light theme builders, native mobile apps (`SCOPE.md`), patient self-service portals, or custom CSS animation frameworks.
- Keep ETA disclaimer wording visible next to estimated times on `/display` (`CQ-03`).

## Acceptance (done means)
- [ ] Every screen exposes explicit loading, empty, error, stale/reconnect, `409` conflict, and permission-denied states.
- [ ] Consent opt-in checkbox starts unchecked; login supports paste & password managers; empty queue omits invalid actions.
- [ ] Keyboard tab order, focus visibility, semantic labels, contrast ratios, 320px reflow, and distance TV typography are implemented without horizontal overflow.
- [ ] Component tests, production build, format, lint, typecheck, and `npm audit` pass; `ai-prompts/_state/PROGRESS.md` updated.

## Failure budget
If Next.js layout/CSS causes horizontal overflow at 320 px or bundle bloat after 3 focused attempts, stop and report the offending component/asset before adding dependencies.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands, build bundle summary & test outputs, (3) case IDs supported (`CQ-F1`–`CQ-F4` UI states), (4) new dependencies ("none"), (5) assumptions, (6) open questions, (7) **human review focus** (TV contrast/legibility, mobile 320px layout, consent notice UI, live-region text). Propose Conventional Commit (`feat(ui): polish reception/display states and WCAG 2.2 AA layout`) and PR description.

## Stop and ask if
- Any required UX text (clinic message on empty display, ETA wording, grievance notice) is missing from `_state/SPEC-LOCK.md`.
- Meeting WCAG contrast or responsive layout requires changing an approved brand design outside scope.
