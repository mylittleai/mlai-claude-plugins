---
description: Remove mtplan from a project (archives state files)
argument-hint: ""
allowed-tools: Read, Write, Edit, Bash, AskUserQuestion
---

# Teardown

Remove the multiturn plan protocol, archiving state for future reference.

## Process

1. Run `mtplan dir` to get the plan directory (called `<dir>` below). Verify mtplan is active: check for `<dir>/PLAN.md`, `<dir>/STATE.md`, or bootstrap section in CLAUDE.md. If none exist: "mtplan is not active. Nothing to tear down."

2. Ask with AskUserQuestion: "Archive or discard?" with options:
   - **Archive** — move files to `<dir>/archive/mtplan/`, preserve history
   - **Discard** — delete files, no archive

3. If Archive:
   ```
   mkdir -p <dir>/archive/mtplan
   ```
   Move `<dir>/PLAN.md` → `<dir>/archive/mtplan/PLAN-[YYYY-MM-DD].md` (use `git mv` if tracked).
   Move `<dir>/STATE.md` → `<dir>/archive/mtplan/STATE-[YYYY-MM-DD].md`.

   If Discard: delete `<dir>/PLAN.md` and `<dir>/STATE.md`.

4. Remove `## Context Persistence Protocol (MANDATORY)` section and everything below it from CLAUDE.md. If CLAUDE.md is then empty, ask whether to delete it.

5. Display summary. Hooks are global (via plugin hooks.json) and guard on file existence — they become no-ops automatically when PLAN.md is removed.
