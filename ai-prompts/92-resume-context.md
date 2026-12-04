# 92 — Resume Context in Fresh Chat · ClinicQueue

**Stage:** Utility  
**Mode:** Plan (read-only recovery first) then handoff to next prompt · **Fresh chat:** yes  
**Run after:** Any completed stage when starting a new agent session  
**Attach / @-reference:** `ai-prompts/00-PLAYBOOK.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `ai-prompts/_state/PROGRESS.md`, `docs/engineering/TEST_EVIDENCE.md` (if created)  
**Anchor:** `git log` & `20-feature-F1.md` (if `F1` is already built)  
**Gate:** Check `ai-prompts/_state/SPEC-LOCK.md` & `ai-prompts/_state/PROGRESS.md` for any open `CQ-01`–`CQ-06` blockers  
**Human inputs needed:** Confirmation to run the identified next prompt  
**Produces:** Read-only session recovery summary naming the exact next prompt and prerequisites (no code edits in this step)

## Role
Senior ClinicQueue engineer reconstructing complete project state from repo artifacts and git history before executing the next stage.

## Context
- Long builds span multiple fresh chats; ClinicQueue state lives strictly in `ai-prompts/_state/SPEC-LOCK.md`, `_state/PLAN.md`, `_state/PROGRESS.md`, `docs/engineering/TEST_EVIDENCE.md`, and `git log` — never rely on chat memory.
- Remember the run-order rule: `16-cross-cutting-foundations.md` must complete before `20`–`23`, and `20-feature-F1.md` defines the golden example for `F2`–`F4`.

## Task
Inspect the repository's `_state/*` ledgers, `git status`, recent `git log`, and existing code/tests, and output a crisp state brief identifying completed stages, open blockers (`CQ-01`–`CQ-06`, `MINORS`), test status, and the exact next prompt file to run.

## Process
1. **Explore (read-only):** read `00-PLAYBOOK.md`, `01-AGENT-RULES.md`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`, `_state/PROGRESS.md`, and run `git status` + `git log -n 10 --oneline`.
2. **Verify consistency:** cross-check `PROGRESS.md` statuses against actual committed files and `TEST_EVIDENCE.md` (flag any discrepancy, uncommitted work, or broken tests).
3. **Report state & next step:** summarize in ≤ 10 lines: current milestone (`M1`/`M2`/`M3`), last completed prompt, any uncommitted/dirty files, open gates, and the exact next prompt to execute (with its required mode & fresh-chat rule). Wait for user confirmation before running that prompt.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`. **Read-only** during recovery: do not edit files or start the next slice without human go-ahead.
- Never print `.env*` secrets or real patient contacts while inspecting workspace status.
- If `PROGRESS.md` contradicts `git log` (e.g., claims `DONE` with missing files), report the contradiction immediately.

## Acceptance (done means)
- [ ] `_state/SPEC-LOCK.md`, `_state/PLAN.md`, `_state/PROGRESS.md`, `git status`, and recent `git log` read completely.
- [ ] Last completed prompt, open `CQ-*` gates, and exact next prompt file (checking `16`-before-`20+`) are stated accurately.
- [ ] Zero code files were modified during context recovery.

## Failure budget
If `_state/SPEC-LOCK.md` or `_state/PLAN.md` is missing or `git status` shows conflicting dirty edits after checking, stop and report the exact missing artifact rather than guessing where the build stopped.

## Output contract
Finish with a **session resume brief**: (1) artifacts & git commits inspected, (2) completed prompts vs `NOT STARTED`, (3) `CQ-F1`–`CQ-F4` & `TEST_EVIDENCE.md` current state, (4) dirty/uncommitted files (if any), (5) open `CQ-*` / `MINORS` gates, (6) exact next prompt to run (`NN-*.md`), its mode, and files to attach.

## Stop and ask if
- Uncommitted edits or broken checks exist from an interrupted session.
- `PROGRESS.md` does not match the actual files present in the repo.
