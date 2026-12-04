# 12 — Project Scaffold & Tooling · ClinicQueue

**Stage:** Start  
**Mode:** Agent · **Fresh chat:** no  
**Run after:** `11-plan.md` (human-approved `ai-prompts/_state/PLAN.md`)  
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S2`, `§S5`, `§S13`), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/operations/DEPLOYMENT.md`, `docs/architecture/adr/ADR-001-stack.md`  
**Anchor:** none yet  
**Gate:** none (`SPEC-LOCK.md` & `PLAN.md` approved)  
**Human inputs needed:** Approval of verified dependency list & pinned versions  
**Produces:** `package.json`, `package-lock.json`, `tsconfig.json`, lint/format/test configs, `AGENTS.md`, `.cursorignore`, `.env.example`, `README.md`, initial Next.js/worker skeleton, updates to `ai-prompts/01-AGENT-RULES.md` (`[FILL AFTER 12-scaffold]` commands) and `ai-prompts/_state/PROGRESS.md`, first commit

## Role
Senior TypeScript/Next.js engineer bootstrapping ClinicQueue's repository tooling, pinned runtime versions, and machine-enforced quality gates.

## Context
- Repo currently holds only planning docs (`docs/`, `internal-files/`, `.gitignore`, `README.md`); there is no `package.json` or source code yet.
- `DEPLOYMENT.md` defines env vars (`APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET`, `QUEUE_TIME_ZONE`, `TOKEN_PREFIX`, `TOKEN_DAILY_RESET`, `QUEUE_OPEN_TIME`, `QUEUE_CLOSE_TIME`, `PUBLIC_DISPLAY_FIELDS`, `ETA_WORDING`, `DISPLAY_STALE_AFTER_SECONDS`, `WHATSAPP_*`, `NOTIFICATION_MAX_ATTEMPTS`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL`) and `npm run worker`.
- `02-STANDARDS.md §S2` forbids taking versions from memory or unverified packages ("slopsquatting").

## Task
Scaffold the Next.js App Router + strict TypeScript + PostgreSQL/Prisma (or approved ORM from `PLAN.md`) + test runner (Vitest + Playwright) + ESLint + Prettier workspace, configure `.cursorignore`, `.env.example`, `AGENTS.md` (copied/tailored from `01-AGENT-RULES.md`), and update `README.md` and `01-AGENT-RULES.md` with real verified commands.

## Process
1. **Explore (read-only):** inspect existing `.gitignore`, `README.md`, `DEPLOYMENT.md`, and `PLAN.md`. Look up current stable Node.js LTS and registry versions/licences/ages (>30d) for every package named in `PLAN.md`.
2. **Plan:** list in ≤ 6 bullets the exact versions/licences verified, files to create, and commands to configure. Wait if any package is <30 days old or licence conflicts.
3. **Scaffold & configure:** create `package.json` (with exact pinned versions and zero unsafe `postinstall` scripts), `tsconfig.json` (`strict: true`, `noUncheckedIndexedAccess: true`), ESLint/Prettier configs, test runner config, `.cursorignore` (`.env*`, `*.key`, `*.pem`, credentials), redacted `.env.example` (matching `DEPLOYMENT.md` + test defaults), `AGENTS.md`, and minimal `src/` + `worker/` entrypoints.
4. **Verify:** run `npm ci`, format check, lint, typecheck, smoke test run, `npm run build`, and `npm audit --audit-level=high`. Update `[FILL AFTER 12-scaffold]` in `ai-prompts/01-AGENT-RULES.md` and `README.md` with only real, verified commands.
5. **Self-review & commit:** inspect `package-lock.json` diff and `git status`, update `ai-prompts/_state/PROGRESS.md`, and make the initial scaffold commit.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`. Only edit protected files explicitly listed in *Produces*.
- Standards for this stage: `02-STANDARDS.md §S1/S2/S5/S13` (pin exact versions; verify registry age/maintainer/licence; `npm audit`; `.cursorignore` blocks `.env*`; `README.md` has real commands only).
- Do not build: business features (`F1`–`F4`), DB domain tables (`14`), auth (`15`), or WhatsApp client (`30`).
- Never copy real secrets or real patient contacts into `.env.example` or fixtures; never use `NEXT_PUBLIC_*` for server secrets.

## Acceptance (done means)
- [ ] `package.json` & `package-lock.json` pin verified stable LTS/current packages with compatible licences.
- [ ] `tsconfig.json` enforces `strict: true` and `noUncheckedIndexedAccess: true`.
- [ ] `.cursorignore` excludes `.env*`, `*.pem`, `*.key`; `.env.example` covers all `DEPLOYMENT.md` keys with fake values.
- [ ] `AGENTS.md` exists and `ai-prompts/01-AGENT-RULES.md` + `README.md` contain exact verified format/lint/typecheck/test/build/audit commands.
- [ ] Format, lint, typecheck, empty/smoke test, build, and `npm audit` run green.
- [ ] `ai-prompts/_state/PROGRESS.md` updated.

## Failure budget
If `npm install` fails registry verification, dependency peer resolution, or audit after 3 focused attempts, stop and report the exact package conflict or CVE without loosening `strict` checks or audit thresholds.

## Output contract
Finish with a **verification report**: (1) files created/changed, (2) exact commands run and output summary, (3) case IDs covered ("none — scaffold"), (4) verified dependencies with registry age & licence, (5) assumptions made, (6) open questions, (7) **human review focus** (`package.json`, `package-lock.json`, `.cursorignore`, `.env.example`, `AGENTS.md`). Propose Conventional Commit (`build(scaffold): initialize Next.js TypeScript workspace and tooling`) and PR description.

## Stop and ask if
- Any package in `PLAN.md` is missing, deprecated, under 30 days old, or carries a copyleft/incompatible licence.
- Registry lookup or audit reveals an unresolved high/critical CVE with no safe version.
