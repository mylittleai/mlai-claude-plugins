---
description: Show the current plan and state, fix any checkbox drift
allowed-tools: Read, Write, Bash
---

# mtplan:status

Display the full plan and current execution state. Also check for and fix any divergence between PLAN.md checkboxes and STATE.md status.

## Process

1. Run `mtplan dir` to get the plan directory (called `<dir>` below). Read `<dir>/PLAN.md` and `<dir>/STATE.md`.
2. **Consistency check.** Compare STATE.md status and context against PLAN.md checkboxes. Collect the numbers of items that STATE.md says are complete but PLAN.md still shows as `- [ ]`.
3. **Write back.** Write the current STATE.md content, with `last_updated` refreshed, to `<dir>/.mtplan-state-draft.md` with the Write tool (Read it first if it already exists). Then run `mtplan write-state --from <dir>/.mtplan-state-draft.md [drift item numbers]`. This fixes drift and keeps the stop hook from asking for a save after a read-only check. Never pass content inline in a shell command, and never Edit PLAN.md directly.
4. If drift was fixed, report it inline: "Fixed checkbox drift: checked off items X, Y, Z."
5. Output PLAN.md content (with any corrections applied).
6. Output STATE.md header fields (phase, status, next_action, blocked, branch, last_updated).
7. Stop. Do not offer next steps or ask what to do — the user asked to see the status, not for advice.
