---
name: spec-writer
description: >
  Converts vague feature requests into tight technical specs before code.
  Auto-triggers when user says "I want to build X", "add a feature for",
  "let's build", "new feature", or describes any feature idea.
---

## Trigger
User describes a feature, says "spec this", "plan this", or "I want to build X".

## Skip if
Spec already exists and user said "build it" or "start coding".

## Procedure

1. Read HANDOFF.md (if exists) for current project state.
2. Ask ONE clarifying question if scope is ambiguous. Otherwise proceed.
3. Output this exact template:

```
## Spec: [Feature Name]

**What:** One sentence.
**Why:** User problem solved.

### Data/Models
- Fields, types, relations. Flag breaking changes.

### Endpoints/Actions
- Method, path, input, output. Auth required?

### Components/Views
- Component tree. What's new vs reused.

### Risks
- Migration danger, auth gaps, perf concerns, edge cases.

### Open Questions
- Things only user can answer.
```

4. **STOP.** Do not write code. Wait for user approval.
5. After approval, suggest: "Run /build to scaffold this."
