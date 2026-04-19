---
name: commit-writer
description: >
  Analyzes changes and writes conventional commit messages.
  Atomic commits only. Never git add . — uses git add -p.
  Auto-triggers when user says "commit", "push", "save changes",
  "commit this", or "ship it".
---

## Trigger
User says "commit", "push", "save", or "ship it".

## Skip if
No uncommitted changes exist, or user wants to write their own message.

## Procedure

1. Run `git status` and `git diff --stat` to see what changed.
2. If changes span multiple concerns, split into atomic commits:
   - Group by: schema, service, route, component, config, docs.
   - Each commit = one logical change.
3. For each commit group:
   a. Run `git add -p` (NEVER `git add .`) — stage only relevant hunks.
   b. Write message in conventional format:
      ```
      type(scope): imperative description under 72 chars
      ```
      Types: `feat`, `fix`, `refactor`, `chore`, `docs`, `test`, `perf`
   c. Present message to user for approval before committing.
4. After all commits, run `git log --oneline -5` to confirm.
5. Ask: "Push to remote?" — never auto-push.

## Rules
- Never commit `.env`, `node_modules`, or build artifacts.
- Never use `git add .` under any circumstances.
- One logical change per commit. If unsure, split smaller.
- Scope should be the module/area changed (auth, ui, db, api).
