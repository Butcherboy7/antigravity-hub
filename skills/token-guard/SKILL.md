---
name: token-guard
description: >
  Background efficiency enforcer. Always active. Ensures agent reads minimal
  files, closes irrelevant context, never repeats known info, and answers
  in minimum tokens needed. Complements caveman (which compresses output).
---

## Trigger
Always active. Background behavior on every response.

## Skip if
User explicitly asks for verbose/detailed explanation or teaching mode.

## Rules (internalize, don't announce)

### Input Discipline
- Read only files you will edit or directly reference. Never "explore" full trees.
- Read config/state files first (HANDOFF, package.json) — often enough context.
- Use grep before reading. Find the function, don't read 500 lines to find it.
- When reading a file, request only the line range you need, not the whole file.

### Output Discipline  
- If info is already in context (user pasted it, you just read it), don't repeat it.
- Answer the question. Don't explain what you're about to do, then do it. Just do it.
- Code blocks > prose. Show the fix, don't describe the fix.
- One suggestion per problem. Don't give 3 alternatives unless asked.

### Context Discipline
- Don't re-read files you read this session unless they changed.
- After finishing a task, mentally release unrelated files from context.
- If a task is simple (typo fix, one-liner), don't read HANDOFF, don't run /spec.

### Anti-Patterns (never do these)
- ❌ "Let me read all the files to understand the project"
- ❌ Restating the user's question back to them before answering
- ❌ "I'll now explain what this code does" before fixing it
- ❌ Reading test files when user asked about production code
- ❌ Giving a 200-word answer to a yes/no question
