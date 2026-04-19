# Global Agent System — Handoff

## What Was Built
- **5 universal skills**: spec-writer, code-critic, commit-writer, context-reset, token-guard
- **8 universal workflows**: /spec, /build, /critic, /secure, /ux, /ship, /reset, /recap
- **PLAYBOOK.md**: Master cheat sheet for entire system
- **BRIDGE.md**: Context doc to paste into Arena AI / external planning LLMs
- **Clean GEMINI.md**: 6 universal lines, zero stack references
- **Clean AGENTS.md**: Universal agent persona

## What Was Removed
- Stack-specific skills: db-migrate (Prisma), ui-system (Tailwind/shadcn)
- Stack-specific rules: baseline.md, backend.md, db.md, ui.md (all Next.js)
- Empty workflow: backend.md
- All Next.js/Prisma/Tailwind references from global config

## What's Still Here (Preserved)
- `caveman` skill (installed via npx skills, tracked in .skill-lock.json)
- `find-skills` skill (installed via npx skills, tracked in .skill-lock.json)

## Design Decision
Global (~/.agents/) is stack-agnostic. Stack-specific rules belong in each project's
own `.agents/` directory. This prevents confusion when switching between projects
using different technologies.

## Next Steps
- When starting a new project, create project-level `.agents/AGENTS.md` with stack-specific rules
- Move any saved Next.js rules into the Next.js project's local `.agents/rules/` directory
- Read PLAYBOOK.md to understand the full system
