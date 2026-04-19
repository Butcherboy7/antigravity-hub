---
name: context-reset
description: >
  Re-anchors agent by reading project state files, summarizing what exists,
  and asking what's next. Use at session start or when context is stale.
  Auto-triggers when user says "reset", "where were we", "what's the state",
  "new session", or "catch up".
---

## Trigger
User says "reset", "where were we", "new session", "catch up", or starts fresh.

## Skip if
User already gave a specific task — just do the task.

## Procedure

1. Read these files IN ORDER (skip any that don't exist):
   - `HANDOFF.md` (project state, what's done, what's next)
   - `AGENTS.md` or `README.md` (project identity)
   - `package.json` or `pyproject.toml` or `Cargo.toml` (stack detection)
   - Schema files: `prisma/schema.prisma`, `schema.sql`, `models.py`

2. Output a compact summary:
```
## Project State

**Stack:** [detected from config files]
**Status:** [from HANDOFF.md or inferred]

### Done
- [completed items, max 5]

### In Progress  
- [wip items]

### Broken/Blocked
- [known issues]
```

3. Ask: **"What are we building next?"**

4. Do NOT read source code files. Only state/config files.
5. Do NOT start building anything until user answers.
