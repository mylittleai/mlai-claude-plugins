---
description: Audit PLAN.md checkboxes and rewrite STATE.md before ending a session
argument-hint: ""
allowed-tools: Read, Write, Bash
---

# Save Session State

Full STATE.md rewrite so a fresh agent can resume without loss. Do not narrate this process — write silently.

## Process

1. Run `mtplan dir` to get the plan directory (called `<dir>` below). Do not assume `docs/` under the current directory: in a git repository the plan lives in the main worktree, or wherever `MTPLAN_DIR` points.
2. Read `<dir>/PLAN.md` and `<dir>/STATE.md`.
3. **Audit PLAN.md checkboxes.** Compare what you know was completed this session against PLAN.md. Identify any items that are complete but still show `- [ ]`. Build a list of item numbers to check off (e.g., `2.1 2.3 2.5`).
4. **Write the full STATE.md content** with the Write tool to `<dir>/.mtplan-state-draft.md` (if Write refuses because the draft already exists, Read it first, then overwrite):

```
phase: [current phase]
status: [precise completion level]
next_action: [numbered, actionable steps]
blocked: [no, or specific reason]
branch: [current git branch]
last_updated: [ISO 8601 timestamp]

## Active Contract
[What is being built, why, current approach. Written for a fresh agent.]

## Context for Fresh Agent
[Completed phases, current progress, failed approaches, relevant paths, user directives, branch state.]
```

5. **Commit it through the binary** in one Bash call:
   ```
   mtplan write-state --from <dir>/.mtplan-state-draft.md [item numbers]
   ```
   The binary replaces STATE.md, checks off the listed items in PLAN.md, and removes the draft. Never pass STATE.md content inline in a shell command (no `printf`, `echo` or heredoc): markdown in shell arguments breaks quoting and triggers security prompts. Never use Edit or Write on PLAN.md or STATE.md themselves.
6. If the binary prints `not found as unchecked: …`, those item numbers were wrong or already checked. Fix the list and rerun with a fresh draft.

Do not display a save summary. Do not mention the stop hook. Do not narrate steps.

## Quality Check

A fresh agent reading only CLAUDE.md, PLAN.md, and STATE.md must be able to:
- Identify where work left off.
- Know what to do next without asking.
- Understand any blockers or context.

## Pitfalls

- Vague next_action ("continue working") is useless — write specific steps.
- Missing failed approaches means the next session may retry them.
- Forgetting to include item numbers in the write-state call causes checkbox drift.
