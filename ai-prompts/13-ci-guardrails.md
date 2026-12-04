# 13 — CI & Repository Guardrails · ClinicQueue

**Stage:** Start  
**Mode:** Agent · **Fresh chat:** no  
**Run after:** `12-scaffold.md` (verified commands, lockfile, and `AGENTS.md` exist)  
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S2`, `§S8`, `§S9`), `ai-prompts/_state/PLAN.md`, `package.json`, `.github/*` (if any)  
**Anchor:** `package.json`  
**Gate:** none  
**Human inputs needed:** Human must later configure GitHub branch protection rules and team handles in `CODEOWNERS`  
**Produces:** `.github/workflows/ci.yml`, `.github/CODEOWNERS`, `.github/pull_request_template.md`, guardrail check script(s), update to `ai-prompts/_state/PROGRESS.md`

## Role
Senior DevSecOps/TypeScript engineer enforcing ClinicQueue's formatting, testing, supply-chain, and AI-safety guardrails automatically in CI.

## Context
- `02-STANDARDS.md §S2` and `§S8` require SHA-pinned GitHub Actions, least-privilege `permissions`, lockfile-strict `npm ci`, format/lint/typecheck/tests/`npm audit`, secret scan, invisible-character scan (`U+202A`–`U+202E`, `U+2066`–`U+2069`, `U+200B`–`U+200D`, `U+FEFF`), test-deletion/skip check, protected-file check, and Conventional Commits check.
- Protected files for ClinicQueue include `AGENTS.md`, `.cursor/rules/**`, `.github/**`, `docs/product/**`, `docs/architecture/**`, `internal-files/**`, `.env*`, and applied migrations.

## Task
Create the GitHub Actions CI workflow (`.github/workflows/ci.yml`), `CODEOWNERS`, and PR template (`.github/pull_request_template.md`), plus small repo-local check scripts for invisible Unicode characters, skipped/deleted tests, protected-file modifications, and Conventional Commit titles.

## Process
1. **Explore (read-only):** inspect `package.json`, `ai-prompts/01-AGENT-RULES.md`, and `02-STANDARDS.md §S2/S8`. Look up exact current 40-char commit SHAs for official GitHub Actions (`actions/checkout`, `actions/setup-node`, etc.).
2. **Plan:** outline CI jobs, least-privilege permissions, scripts, and PR template fields in ≤ 6 bullets.
3. **Tests/checks first:** write a small unit/script verification test (e.g., verifying the invisible-char scanner catches `U+202E`/`U+200B` and passes clean ASCII/UTF-8, and the skip/only scanner flags `it.skip`/`test.only`). Verify tests fail before implementation.
4. **Implement:** add `.github/workflows/ci.yml` (all third-party actions pinned by full 40-char SHA + version comment; `permissions: contents: read`), check scripts (`scripts/ci-guardrails.*`), `.github/CODEOWNERS` (placeholder `@OWNER_HANDLE` flagged for human fill), and `.github/pull_request_template.md` (summary, `CQ-*` IDs, test plan, security/privacy impact, protected-files yes/no, AI tool/model record).
5. **Verify:** run all guardrail scripts, format, lint, typecheck, tests, and `npm audit`. Check YAML syntax and verify zero unpinned action tags (`@v4` etc.).
6. **Self-review:** confirm zero production credentials, no curl-pipe-sh, and clear documentation of GitHub-side manual settings.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`. Only edit `.github/**`, guardrail scripts, `package.json` (if adding safe `ci:*` scripts), and `ai-prompts/_state/PROGRESS.md`.
- Standards for this stage: `02-STANDARDS.md §S2/S8/S9` (40-char SHA pinning, `permissions: contents: read`, invisible-character scan, test-integrity scan, Conventional Commits check, AI-assistance record in PR template).
- Do not build: deployment CD pipelines to production (`70`), or skip CI checks with `continue-on-error: true`.
- Explicitly state in the report what still requires a human in GitHub UI (branch protection, required status checks, `CODEOWNERS` handles).

## Acceptance (done means)
- [ ] `.github/workflows/ci.yml` runs `npm ci`, format, lint, typecheck, unit tests, `npm audit`, secret scan, invisible-char scan, test-skip/deletion guard, protected-file warning/guard, and PR commit-lint.
- [ ] Every `uses:` action in `.github/workflows/*.yml` uses a verified 40-char commit SHA and `permissions:` is minimal.
- [ ] `.github/pull_request_template.md` captures `CQ-*` IDs, security/privacy check, protected-files check, and AI tool/model disclosure.
- [ ] Guardrail script tests pass locally; format/lint/typecheck/audit pass.
- [ ] `ai-prompts/_state/PROGRESS.md` updated.

## Failure budget
If GitHub Action commit SHAs cannot be verified or guardrail scripts produce false positives on ClinicQueue's own docs/UTF-8 arrows (`→`), fix or stop after 3 attempts and report clearly.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs covered ("CI guardrails"), (4) new dependencies, (5) assumptions, (6) human GitHub-UI actions required (branch protection, `CODEOWNERS`), (7) **human review focus** (`.github/workflows/ci.yml` SHAs & permissions, `CODEOWNERS`, guardrail scripts). Propose Conventional Commit (`ci(guardrails): add SHA-pinned CI workflow and safety checks`) and PR description.

## Stop and ask if
- A third-party GitHub Action cannot be pinned to an exact 40-char commit SHA from an official release.
- Any guardrail would require modifying existing `docs/**` or `internal-files/**`.
