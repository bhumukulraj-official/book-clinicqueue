# 56 — Accessibility & Responsive Checks · ClinicQueue

**Stage:** Test  
**Mode:** Agent · **Fresh chat:** no  
**Run after:** `38-ui-states-and-a11y.md`, `52-e2e-acceptance.md` (UI and Playwright exist)  
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S4`, `§S7`), `docs/product/PRD.md`, `docs/engineering/TEST_EVIDENCE.md`  
**Anchor:** `52-e2e-acceptance.md` Playwright suite  
**Gate:** none  
**Human inputs needed:** Human physical check on actual clinic reception phone & OPD display TV/monitor (`HANDOVER.md`)  
**Produces:** Automated `axe-core` + 320px/200%-zoom + keyboard-only tests (`tests/a11y/...`), updated `docs/engineering/TEST_EVIDENCE.md` & `ai-prompts/_state/PROGRESS.md`

## Role
Senior accessibility QA engineer verifying WCAG 2.2 Level AA across ClinicQueue's `/login`, `/reception`, and `/display` views with automated and keyboard-only checks.

## Context
- `02-STANDARDS.md §S4` (WCAG 2.2 Level AA): automated `axe-core` audit on every key screen + manual/scripted keyboard-only pass recorded as evidence.
- Key checks for ClinicQueue:
  - `/login`: paste & password managers work, visible focus, error text linked programmatically.
  - `/reception`: full F1/F3/F4 workflow operable via `Tab`/`Enter`/`Space` alone, ≥ 24×24 px targets (44×44 px mobile), 320 px & 200% zoom reflow with zero horizontal scroll (`scrollWidth <= innerWidth`), un-ticked consent notice.
  - `/display`: large high-contrast OPD display readability, non-colour/non-sound indicators for called/stale states, `aria-live` announcements, `prefers-reduced-motion` respected.

## Task
Run automated `@axe-core/playwright` (verify package against `PLAN.md` / `§S2` first if not already in `devDependencies`) on `/login`, `/reception`, and `/display` across empty, active, error, and stale states, verify 320 px mobile and 200% zoom reflow, run a scripted keyboard-only end-to-end traversal, and record evidence.

## Process
1. **Explore (read-only):** inspect `tests/` Playwright config, `package.json` (`@axe-core/playwright` presence), and `/login`, `/reception`, `/display` routes.
2. **Plan:** list screens, UI states (empty, active, `409` error, stale display), viewports (`320x640`, `1280x720` @ 200% zoom, `1920x1080` TV), and keyboard paths in ≤ 6 bullets. (Ask first if `@axe-core/playwright` was not in `PLAN.md`.)
3. **Tests first:** write accessibility Playwright specs checking zero critical/serious `axe-core` WCAG 2.2 AA violations across all screens/states, `document.documentElement.scrollWidth <= window.innerWidth` at 320 px & 200% zoom, target bounding boxes ≥ 24×24 CSS px, and keyboard-only navigation (`Tab`/`Shift+Tab`/`Enter`) through login → issue → call → finish.
4. **Fix genuine a11y defects only if found:** fix markup/contrast/focus bugs cleanly without suppressing `axe-core` rules.
5. **Verify:** run Playwright a11y tests + manual keyboard checklist walkthrough, format, lint, typecheck, and `npm audit`. Append exact commands & violation counts (`0`) to `docs/engineering/TEST_EVIDENCE.md`.
6. **Self-review:** confirm no `axe.disableRules` workarounds were added.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`.
- Standards for this stage: `02-STANDARDS.md §S2/S4/S7` (WCAG 2.2 AA by standard name, no invented requirement numbers, zero disabled axe rules, verified npm dependencies only).
- **Anti-cheating rules:** never silence `axe-core` rules with `.disableRules()` or `exclude()` to force a pass, never skip keyboard focus checks, never edit existing functional tests.

## Acceptance (done means)
- [ ] Zero critical/serious `axe-core` violations on `/login`, `/reception`, and `/display` (empty, active, error, stale states).
- [ ] Zero horizontal scroll at 320 px width and 200% zoom; interactive targets ≥ 24×24 CSS px; `prefers-reduced-motion` verified.
- [ ] Keyboard-only journey (`login` → `F1` → `F3`) passes with visible focus indicators.
- [ ] Commands, dates, and zero-violation results recorded in `docs/engineering/TEST_EVIDENCE.md`; `ai-prompts/_state/PROGRESS.md` updated.

## Failure budget
If `axe-core` flags contrast or ARIA issues requiring architectural layout changes after 3 fixes, stop and report the exact node selector and WCAG rule description.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands, viewports & `axe-core` results, (3) screens & states audited, (4) new dependencies (only if approved), (5) keyboard-only checklist results, (6) items requiring human TV/phone check, (7) **human review focus** (any UI fixes & `TEST_EVIDENCE.md` a11y section). Propose Conventional Commit (`test(a11y): verify WCAG 2.2 AA, keyboard flow, and 320px reflow`) and PR description.

## Stop and ask if
- `@axe-core/playwright` is missing from `PLAN.md`/`package.json` and needs approval under `02-STANDARDS.md §S2`.
- Achieving WCAG contrast conflicts with client-mandated branding from `_state/SPEC-LOCK.md`.
