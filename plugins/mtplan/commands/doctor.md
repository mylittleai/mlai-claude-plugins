---
description: Diagnose and repair mtplan state issues
argument-hint: "[--check-only]"
allowed-tools: Read, Write, Edit, Bash, AskUserQuestion, Grep, Glob
---

# Doctor

Diagnose mtplan health and fix issues. Be concise — report what was fixed and what needs the user's attention. Do not explain implementation details, internal version numbers, cache paths, or hook mechanics.

## Tone

Write like `brew doctor` — short, actionable, no jargon. Say what's wrong and what was done about it. Example:

- Good: "Removed stale hooks from settings.json — plugin handles these now."
- Bad: "Orphaned hooks in .claude/settings.json point to 0.1.0-alpha.3 cache which no longer exists on disk. The plugin's hooks.json (alpha.5) now uses ${CLAUDE_PLUGIN_ROOT}..."

## Modes

If $ARGUMENTS contains `--check-only`, report findings but do not modify files. Otherwise fix safe issues automatically and ask about anything that requires judgment.

## Before Starting

Run `mtplan dir` to get the plan directory (called `<dir>` below). Every file check uses it, not `docs/` under the current directory.

Update STATE.md `last_updated` timestamp to now: write the content with the refreshed timestamp to `<dir>/.mtplan-state-draft.md` with the Write tool, then run `mtplan write-state --from <dir>/.mtplan-state-draft.md`. This prevents the stop hook from blocking during the doctor session itself.

## Checks and Repairs

Run all checks, collect results, then present a single summary. Do not stream findings one at a time.

### 1. File Existence

- Verify `<dir>/PLAN.md` and `<dir>/STATE.md` exist.
- If STATE.md missing but PLAN.md exists: create STATE.md from PLAN.md (infer phase from first unchecked item).
- If PLAN.md missing: report and stop.

### 2. Checkpoint Drift

- Compare STATE.md `phase` and `status` against PLAN.md checkboxes.
- If STATE.md is behind PLAN.md: update STATE.md to match.
- If PLAN.md is behind STATE.md: check off the item in PLAN.md.

### 3. STATE.md Format

- Verify structured header fields exist: `phase`, `status`, `next_action`, `blocked`, `branch`, `last_updated`.
- If any missing: add with sensible defaults inferred from PLAN.md.

### 4. CLAUDE.md Bootstrap

- Check if CLAUDE.md contains `## Context Persistence Protocol (MANDATORY)`.
- If missing: append the bootstrap template.
- If present but outdated (missing replan section, missing command reference, missing CRITICAL checkpoint, reads literal `docs/PLAN.md` instead of the plan directory, or lacks the "all plan changes go through `/mtplan:replan`" rule): ask if user wants the bootstrap updated to the current template.

### 5. Stale Hook Wiring

- Check `.claude/settings.json` for mtplan hook references (paths containing `check-state-freshness.sh`, `inject-state.sh`, `show-status.sh`).
- If found: remove them silently. The plugin handles hooks automatically.

### 6. Monotonicity and Numbering

- Check for items out of order, missing phase references, deleted phases.
- Report only — these require human judgment.

### 7. Stray Plans

A repository has one plan. Other `PLAN.md` files usually come from a project that was merged in without migrating its plan. The session-start injection lists them ("other plan files found: …").

- Find them: `git ls-files '*PLAN.md'` from the repository root. Keep files that contain `## Phase` headings, other than `<dir>/PLAN.md` and anything under an `archive/` folder.
- For each one, read it and the `STATE.md` beside it. Collect what the main plan does not already cover: open items, Deferred Decisions entries, and user directives or preferences recorded in its STATE.md. Compare by meaning, not wording. Items that later work clearly superseded count as covered.
- Show the user one list per stray plan: what is already covered, and what is missing. Ask with AskUserQuestion which missing entries to carry over (multi-select), and whether to archive the stray plan.
- Carry over the chosen entries with `/mtplan:replan` (usually into Deferred Decisions, or a new phase if the user says so). Directives go into the main STATE.md's User Directives section through the draft and `mtplan write-state --from`.
- Archive: `git mv <stray dir>/PLAN.md <dir>/archive/mtplan/<origin>-PLAN.md` and the same for STATE.md, where `<origin>` is the stray directory's path with `/` replaced by `-` (for example `plugins-glass-docs`). Use plain `mv` for untracked files. Never delete a stray plan.
- In `--check-only` mode, report the stray plans and their missing entries only.

If the main plan does not exist but a stray plan does, the project probably keeps its plan in a subdirectory on purpose: suggest setting `MTPLAN_DIR` to that directory (for example in `.claude/settings.local.json` under `env`) instead of archiving anything.

### 8. Telemetry

- If `docs/.mtplan-telemetry` exists: summarize (sessions, prompts, max state age in human-readable time).

## Output Format

Present results in a single block. Use human-readable time (e.g., "2 hours" not "7948s"). Keep it short.

```
## Doctor

### Fixed
- [one line per fix]

### Needs Attention
- [one line per issue needing user judgment]

### Healthy
[one line summary: "Plan, state, and bootstrap are consistent. N phases, M items."]
```

If everything is healthy: "All clear. N phases, M items, state is current."
