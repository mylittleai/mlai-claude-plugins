---
description: Mark plan items complete and update state
argument-hint: "[item reference, e.g. '3.2' or 'Phase 2, Item 3']"
allowed-tools: Read, Write, Bash
---

# Checkpoint Plan Progress

Update PLAN.md checkboxes and STATE.md atomically (ADR-0002).

## Process

1. Run `mtplan dir` to get the plan directory (called `<dir>` below). Do not assume `docs/` under the current directory.
2. Read `<dir>/PLAN.md` and `<dir>/STATE.md`.
3. If $ARGUMENTS specifies an item, use it. Otherwise identify the next completed item from STATE.md context.
4. Write the updated STATE.md content (new `status`, `next_action`, `last_updated`) with the Write tool to `<dir>/.mtplan-state-draft.md`. If Write refuses because the draft already exists, Read it first, then overwrite.
5. Run `mtplan write-state --from <dir>/.mtplan-state-draft.md <item-number>`. The binary replaces STATE.md, checks off the item in PLAN.md, and removes the draft.

   Never pass STATE.md content inline in a shell command (no `printf`, `echo` or heredoc). Never use Edit or Write on PLAN.md or STATE.md themselves.
6. If all items in the current phase are now checked: notify "Phase [N] complete" and suggest entering plan mode for the next phase with Deferred Decisions triage.

## Rules

- **Atomic:** one checkbox per update.
- **Immediate:** update in the same step as the work.
- **Monotonic:** never uncheck a `[x]` item — create a new item instead (ADR-0009).
- **Co-committed:** PLAN.md and STATE.md changes belong in the same commit as the work.
- **Silent:** do not narrate the checkpoint to the user.

## Errors

- No PLAN.md/STATE.md: "Not initialized. Run `/mtplan:init` first."
- Binary reports `not found as unchecked: <ref>`: "Item [ref] is already complete or not in PLAN.md."
