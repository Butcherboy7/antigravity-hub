# PLAYBOOK — Agentic Vibe Coding Cheat Sheet

> Read this when you forget how any of this works.
> Last updated: 2026-04-19

---

## Global Skills Registry

| Skill | Trigger phrase | What it does |
|-------|---------------|-------------|
| `caveman` | "caveman mode", "less tokens", "be brief" | Compresses agent output ~75%. Levels: lite/full/ultra |
| `token-guard` | Always active (background) | Forces agent to read less, write less, never repeat context |
| `spec-writer` | "I want to build X", "new feature", "spec this" | Converts vague idea → tight spec (models, routes, risks). Stops before code |
| `code-critic` | "review this", "check this", "is this safe" | Adversarial bug hunter. Finds crashes, security gaps, over-engineering |
| `commit-writer` | "commit", "push", "save changes" | Writes conventional commits. Atomic only. Never `git add .` |
| `context-reset` | "reset", "where were we", "new session" | Reads HANDOFF.md, summarizes state, asks what's next |
| `find-skills` | "find a skill for X", "is there a skill for" | Discovers and installs community skills via `npx skills` |

**Caveman + Token-guard work together:** Token-guard controls what the agent *reads* (input discipline). Caveman controls what the agent *writes* (output compression). Both active = maximum efficiency.

---

## Workflows (slash commands)

| Command | When to use |
|---------|------------|
| `/spec` | Before building anything. Outputs spec, waits for approval |
| `/build` | After spec approved. Scaffolds models → logic → routes → UI |
| `/critic` | After building. Finds real bugs, ignores style |
| `/secure` | On any API route/endpoint. Red-team for exploits |
| `/ux` | On any UI component. Design critique + exact fixes |
| `/ship` | Before deploy. Runs critic + secure + ux + build check |
| `/reset` | Context is stale or new session. Re-reads project state |
| `/recap` | End of session. Compact reasoning trace for learning |

---

## Rules vs Workflows vs Skills — When to Use What

| Type | Loaded when | Token cost | Use for |
|------|------------|-----------|---------|
| **Rules** | Auto, every message matching glob/always | Low (short) | Hard constraints: "never do X", "always do Y" |
| **Workflows** | On demand via `/command` | Zero until invoked | Multi-step procedures: spec → build → ship |
| **Skills** | Auto via semantic match or explicit invoke | Medium (read once) | Reusable behaviors: how to review, how to commit |

**Rule of thumb:** If it's a constraint → rule. If it's a procedure → workflow. If it's a behavior/persona → skill.

---

## Day 1 — New Project Checklist

```
1. Create project directory
2. Initialize project (framework CLI, git init)
3. Create HANDOFF.md in project root:
   - What this project is (one line)
   - Stack chosen and why
   - What's done, what's next
4. Create project-level .agents/AGENTS.md (if stack-specific rules needed):
   - Architecture patterns for THIS project
   - Stack-specific constraints
5. Describe the feature → spec-writer auto-triggers
6. Approve spec → /build
7. /critic → /secure → fix
8. /ship when ready
9. /recap to capture learnings
```

---

## The Daily Build Loop

```
Start session:
  → "reset" (context-reset reads HANDOFF.md)
  → pick a task

Build loop:
  → describe feature → spec-writer fires
  → approve → /build
  → /critic on what was built
  → /secure on any routes
  → "commit" → commit-writer fires
  → repeat

End session:
  → /recap (capture reasoning for learning)
  → HANDOFF.md auto-updated by /build and /ship
```

---

## Token Saving — Top 5 Habits

1. **Start with "reset" not "read everything"** — context-reset reads only state files, not source code
2. **Use caveman mode for long sessions** — say "caveman mode" at session start, saves ~75% output tokens
3. **Be specific in requests** — "fix the auth check in login.py line 42" not "something's wrong with auth"
4. **Don't ask the agent to explain then do** — just say "fix it", skip "explain what's happening"
5. **One task per conversation** — cheaper to start fresh than carry stale context across 50 messages

---

## Chat Hygiene — When to Start a New Chat

Long context = hallucinations. The model starts mixing old instructions with new ones.
**HANDOFF.md is your memory transfer between chats.** It exists precisely so new chats aren't cold starts.

### Start a NEW chat when:
| Signal | Why |
|--------|-----|
| A task is fully done (built + committed) | Clean slate for next feature |
| Topic switches to unrelated feature | Old context becomes noise |
| You've done 3+ separate tasks in one chat | Context weight kills accuracy |
| Agent gives a wrong/weird answer | Stale context causing drift |
| You paste a big error after a long session | Old code context confuses analysis |

### The Pattern
```
Task done → /recap → commit → NEW CHAT
New chat → paste HANDOFF.md → "reset" → next task
```

### Agent Will Tell You
`token-guard` (always active) will end its response with:
> ⚡ **New chat recommended** — [reason]. Start fresh, paste HANDOFF.md.

When you see this — do it. Don't ignore it.

---

## Global vs Project-Level — What Goes Where

| Location | Scope | Contents |
|----------|-------|----------|
| `~/.gemini/GEMINI.md` | Every project, every agent | 6 universal rules (no secrets, handle errors, etc.) |
| `~/.agents/AGENTS.md` | Every project, agents that support .agents | Agent persona + HANDOFF.md mandate |
| `~/.agents/skills/` | Every project | Universal skills (caveman, critic, commit, etc.) |
| `~/.agents/workflows/` | Every project | Universal workflows (spec, build, ship, etc.) |
| `project/.agents/AGENTS.md` | This project only | Stack-specific arch rules, patterns |
| `project/.agents/rules/` | This project only | Glob-triggered rules for specific file patterns |
| `project/.agents/skills/` | This project only | Project-specific skills |
| `project/HANDOFF.md` | This project only | Living state doc — what's done, broken, next |

**Golden rule:** If it's true for EVERY project → global. If it mentions a framework/library name → project-level.

---

## How Caveman Fits With Everything

```
caveman (output compression)
  ↕ complements
token-guard (input discipline)
  ↕ enables
faster spec-writer / code-critic / commit-writer execution
  ↕ because
less tokens burned per skill invocation
```

- Caveman is OFF by default. Say "caveman mode" to activate.
- Caveman auto-disables for: security warnings, destructive operations, multi-step sequences.
- Caveman persists until "stop caveman" or session end.
- Caveman does NOT affect code output — only prose/explanations.
- Token-guard is ALWAYS on. No activation needed. It's background discipline.

---

## Wisdom Cache — Patterns Worth Knowing

> These are hard-won patterns that a 20-year engineer knows intuitively.
> Agent adds to this via /recap when a reusable pattern emerges.
> You learn by reading these. Agent learns by following them.

### Architecture
- **Separate concerns at the file level.** One file = one job. Route files don't contain business logic. Business logic doesn't contain database queries (unless ORM makes it natural).
- **Validate at the boundary, trust inside.** Parse/validate all external input at the API edge. Internal functions can trust their arguments.
- **Fail loudly in dev, gracefully in prod.** Throw hard errors locally. Return generic messages to users. Log everything server-side.

### Performance
- **Paginate everything from day one.** Every list query needs limit+offset. Retrofitting pagination is 10x harder.
- **Database indexes on foreign keys.** Always. No exceptions. The performance cliff is invisible until production.
- **Cache the question, not the answer.** Cache "what did the user ask for?" to avoid redundant requests. Don't cache computed results unless computation is provably expensive.

### Security
- **Auth check is line 1 of every handler.** Not line 5. Not "after parsing the body". Line 1.
- **Never log sensitive data.** No request bodies with passwords. No tokens. No session IDs. If you need to debug auth, log "auth attempted for user_id=X, result=Y".
- **Rate limit all public endpoints.** Even the ones you think nobody will abuse. Especially those.

### Frontend
- **Loading, error, empty states for every async component.** Three states minimum. If you skip one, it'll look broken in production.
- **Optimistic UI is almost always wrong for beginners.** Show a spinner. Confirm success. Then update UI. Optimistic updates cause subtle bugs.
- **Mobile-first isn't optional.** 60%+ of real users are on phones. Build mobile layout first, then expand for desktop.

### Git & Process
- **Small PRs merge faster and break less.** If your PR touches 20 files, it should be 4 PRs of 5 files.
- **Commit early, commit often.** A commit is a save point. You can always squash later. You can never un-lose work.
- **Branch names should be readable.** `feature/add-user-search` not `mybranch2`. Future-you will thank present-you.

### Debugging
- **Read the error message. All of it.** Most errors contain the fix in the message. Stack traces point to the exact line.
- **Binary search your bugs.** Comment out half the code. Does it still break? Yes → bug is in the remaining half. Repeat.
- **When stuck for 20 minutes, describe the problem in writing.** Writing forces clear thinking. Half the time you'll solve it while typing.

---

## Using Arena AI / External Planning LLMs

You have a two-LLM pipeline: **Arena AI** (planner) → **Antigravity** (executor).

1. Paste `~/.agents/BRIDGE.md` into Arena AI at the start of any planning session
2. Arena AI will know all skills, triggers, workflows, and production practices
3. Arena AI generates prompts you paste directly into Antigravity
4. At session end, run `/recap` in Antigravity, share the output with Arena AI next time

**The bridge makes Arena AI speak Antigravity's language.** No translation needed.

---

## Quick Reference — File Locations

```
~/.gemini/GEMINI.md                    ← Universal rules (6 lines)
~/.agents/AGENTS.md                    ← Agent persona + HANDOFF mandate
~/.agents/PLAYBOOK.md                  ← This file (you're here)
~/.agents/BRIDGE.md                    ← Paste into Arena AI / external LLMs
~/.agents/skills/caveman/SKILL.md      ← Token compression
~/.agents/skills/token-guard/SKILL.md  ← Input discipline (always on)
~/.agents/skills/spec-writer/SKILL.md  ← Feature → spec
~/.agents/skills/code-critic/SKILL.md  ← Adversarial review
~/.agents/skills/commit-writer/SKILL.md ← Atomic conventional commits
~/.agents/skills/context-reset/SKILL.md ← Session re-anchor
~/.agents/skills/find-skills/SKILL.md  ← Discover community skills
~/.agents/workflows/*.md               ← /spec /build /critic /secure /ux /ship /reset /recap
```
