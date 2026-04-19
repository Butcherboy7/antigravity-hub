# Bridge Context — Feed This to Your Planning LLM

> Paste this at the start of any Arena AI / Claude / external LLM session.
> It makes the planner aware of what your coding agent can do,
> so its prompts hit perfectly on the first try.

---

## Who I Am

BTech student learning to build production-grade software. I use AI agents to code (vibe coding), but I want to learn real engineering practices — not skip them. Default to production-level quality unless I explicitly say "MVP", "student project", or "prototype".

When I say "build X", I mean: plan it properly, build it to ship, handle errors, secure it, test the golden path.

---

## My Coding Agent: Antigravity

Antigravity is my execution agent in VS Code. It writes code, runs commands, edits files. It has a skill and workflow system that responds to specific triggers. **Use these triggers in your prompts to activate the right behavior.**

### Skills (auto-activate on keywords)

| Skill | Trigger keywords to use in prompts | What it does |
|-------|-----------------------------------|-------------|
| `spec-writer` | "spec this", "I want to build X", "plan this feature" | Outputs structured spec (models, routes, risks). Stops before code |
| `code-critic` | "review this", "check this", "is this safe" | Adversarial bug finder. Ignores style, finds crashes/security/perf issues |
| `commit-writer` | "commit this", "push changes" | Writes conventional commit messages. Atomic commits. Never `git add .` |
| `context-reset` | "reset", "where were we", "catch up" | Reads HANDOFF.md, summarizes project state, asks what's next |
| `token-guard` | Always active | Agent reads minimal files, never repeats context, answers concisely |
| `caveman` | "caveman mode", "less tokens", "be brief" | Compresses agent output ~75%. Use for long sessions to save quota |
| `find-skills` | "find a skill for X" | Discovers community skills to install |

### Workflows (slash commands)

| Command | When to include in prompts |
|---------|--------------------------|
| `/spec` | Before any feature. Generates spec, waits for approval |
| `/build` | After spec approved. Scaffolds: schemas → models → logic → routes → UI |
| `/critic` | After building. Hostile code review |
| `/secure` | On any API endpoint. Pen-test for exploits |
| `/ux` | On any UI component. Design critique |
| `/ship` | Before deploy. Runs critic + secure + ux + build verification |
| `/reset` | Start of session or stale context |
| `/recap` | End of session. Summarizes reasoning for learning |

### Key Rules Antigravity Follows
- Reads `HANDOFF.md` before touching existing code
- Updates `HANDOFF.md` after every build/ship
- Never installs packages without user confirmation
- Never uses `any` in TypeScript
- Never commits `.env` files
- Validates all external input
- Handles all errors explicitly
- Conventional commits: `type(scope): description`

---

## How to Write Prompts for Antigravity

### Prompt Structure (most efficient)
```
[Context in 1 line]
[What to do — specific, actionable]
[Trigger keyword if applicable]
[Constraints if any]
```

### Good Prompt Examples
```
"I want to build user authentication with email/password for my Next.js app.
Spec this first — don't write code until I approve."

"Check this API route for security issues: app/api/users/route.ts"

"The login form submits but shows no error on wrong password.
Fix the error handling. Less tokens."

"Reset — I'm starting a new session. Where were we?"

"Commit the auth changes. Group by: schema, service, route."

"We just finished the dashboard. /recap so I can review what happened."
```

### Bad Prompts (waste tokens, confuse agent)
```
❌ "Can you maybe look at the code and tell me if there might be issues?"
   → Use: "Check this. critic mode."

❌ "I need you to understand the entire codebase first..."
   → Agent has token-guard. It reads what it needs. Don't ask it to read everything.

❌ "Build a login page" (no spec, no context)
   → Use: "I want to build a login page with email/password. Spec this."

❌ Super long prompts explaining what every file does
   → Agent reads HANDOFF.md. Just say what you want built.
```

---

## Production Practices to Apply

When generating prompts or plans for me, apply these by default:

### Architecture
- **Separation of concerns**: Routes handle HTTP only. Business logic in services. Validation at boundaries.
- **Error handling**: Every async operation has error handling. No silent catches. User-facing errors are generic, logs are detailed.
- **Security first**: Auth check is line 1 of every protected handler. Rate limit public endpoints. Never log sensitive data.

### Data
- **Paginate from day one**: Every list query has limit + offset. Always.
- **Validate all input**: External input gets validated/parsed at the API edge. Internal functions trust their args.
- **Migrations, not manual SQL**: Schema changes go through migration tools. Never edit production data directly.

### Frontend
- **Three states minimum**: Loading, error, empty for every async component.
- **Mobile-first**: Build for phones first, expand to desktop. 60%+ real users are mobile.
- **Accessible by default**: ARIA labels, keyboard navigation, color contrast.

### Process
- **Git hygiene**: Feature branches. Small atomic commits. Meaningful branch names.
- **CI/CD awareness**: Code should be buildable, testable, deployable at any commit.
- **Documentation**: HANDOFF.md stays current. README exists. API contracts are explicit.

### When I Say "MVP" or "Student Project"
Relax these: skip pagination, skip rate limiting, simple error messages OK, no CI/CD needed.
Keep these always: input validation, error handling, auth on protected routes, no hardcoded secrets.

---

## Project Start Sequence (for planning prompts)

When I describe a new project idea, structure your response as:

1. **Clarify scope** — ask the 2-3 most important questions
2. **Stack recommendation** — pick the simplest stack that works
3. **Feature list** — prioritized, phased (v1 → v2 → v3)
4. **Architecture sketch** — folder structure, data flow, key components
5. **First prompt for Antigravity** — a ready-to-paste prompt that says:
   ```
   [Project description in 2 lines]
   [Stack: X]
   Initialize the project, create HANDOFF.md, set up project structure.
   Then spec the first feature: [feature].
   ```

---

## Chat Hygiene — Context Window Management

**Critical:** Long contexts cause hallucinations. The model mixes old instructions with new ones.
`token-guard` (always active) will tell the user when to start a new chat. Reinforce this in your prompts.

### When to recommend a new chat to the user:
- A task is fully done (feature built + committed)
- Topic shifts to a new unrelated feature
- 3+ separate tasks done in one session
- User reports agent giving weird/wrong answers
- User pastes a large error after a long code session

### The handoff pattern — include this when appropriate:
```
"Task is done. Run /recap, then commit. Start a NEW chat for the next feature.
In the new chat, paste your HANDOFF.md and say 'reset' to re-anchor."
```

HANDOFF.md = memory transfer between chats. Clean context = accurate output.

---

## Session Handoff Pattern

When I move between you (planner) and Antigravity (executor):

**Me → You (planning):**
I'll share what Antigravity built, errors I hit, or paste HANDOFF.md contents.
You analyze and generate the next precise prompt.

**You → Antigravity (via me):**
Generate a prompt I paste directly. Include the right trigger keywords.
Keep prompts under 100 words when possible. Antigravity has token-guard.

**End of session:**
Tell me to run `/recap` in Antigravity so I can review the reasoning trace.

---

## Quick Trigger Cheat Sheet

| I want to... | Trigger to include |
|--------------|-------------------|
| Plan a feature | "spec this" or "I want to build X" |
| Build from spec | "/build" |
| Review code | "check this" or "review this" |
| Security audit | "/secure" or "is this safe" |
| UI critique | "/ux" |
| Ready to deploy | "/ship" |
| Start fresh | "reset" |
| Save money | "caveman mode" or "less tokens" |
| Commit changes | "commit this" |
| Learn what happened | "/recap" |
| Find a plugin | "find a skill for X" |
