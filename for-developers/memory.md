# Memory System

Every Claude Code session starts from zero. You explain your project, your decisions, your preferences. Every single time. Kronus fixes this with persistent memory.

## How Memory Works

### The Memory Cycle

1. You work with Claude Code (terminal, Telegram, or dashboard)
2. After the session ends, the daemon extracts structured knowledge
3. Knowledge is categorized and stored locally as markdown files
4. Before the next session starts, the daemon identifies relevant memories
5. Relevant memories are injected into the session's context window
6. Claude Code starts with context instead of a blank slate

This cycle runs automatically. You don't manage it manually.

### What Gets Extracted

The daemon extracts structured knowledge, not raw conversation:

- **Decisions**: "Chose PostgreSQL over MongoDB for the user service because of relational query patterns"
- **Project state**: "Auth module refactor is in progress, targeting v2.1 release"
- **People**: "Sarah owns the frontend. Marcus handles infrastructure. Alex reviews all PRs"
- **Preferences**: "This project uses Vitest, not Jest. Tabs, not spaces. Named exports only"
- **Todos**: "Need to add rate limiting to /api/auth before launch"
- **Technical context**: "API uses JWT with refresh tokens, 15-minute access token expiry, 7-day refresh"

### What Does NOT Get Stored

- Raw code. That belongs in your codebase, not memory
- Conversation transcripts. Memory is extracted knowledge, not chat logs
- Secrets or credentials. Filtered out during extraction
- Temporary debugging context. Only persistent knowledge is kept

## Memory Types

### User Memories

Your personal context: role, expertise level, preferences, communication style. These follow you across all projects.

```
# user_preferences.md
- Prefers Vitest over Jest
- Uses strict TypeScript, no `any`
- Named exports only, no default exports
- Wants code reviews to flag performance issues
```

### Project Memories

Decisions, architecture, and state specific to one project. These are scoped to the project directory.

```
# project_auth_decisions.md
- JWT auth with refresh tokens (decided 2026-01-15)
- Access tokens expire in 15 minutes
- Refresh tokens stored in httpOnly cookies, 7-day expiry
- Rate limiting: 5 attempts per minute on /api/auth/login
- Using argon2 for password hashing (switched from bcrypt 2026-02-01)
```

### Feedback Memories

Corrections you've made during sessions. These prevent the AI from repeating mistakes.

```
# feedback_corrections.md
- Do NOT use default exports in this project (corrected 2026-01-20)
- The staging database is on port 5433, not 5432 (corrected 2026-02-05)
- Always run migrations before seeding in this project (corrected 2026-02-10)
```

### Reference Memories

Pointers to external resources and systems.

```
# reference_external.md
- Linear project: https://linear.app/team/project-alpha
- Slack channel: #project-alpha-dev
- Staging URL: https://staging.project-alpha.com
- CI pipeline: GitHub Actions, runs on push to main
```

## Storage Format

Memories are plain markdown files stored in `.claude/projects/` directories. The structure looks like this:

```
~/.claude/projects/
  -Users-you-projects-myapp/
    memory/
      MEMORY.md              # Index file (table of contents)
      project_decisions.md
      project_architecture.md
      user_preferences.md
      feedback_corrections.md
      reference_external.md
```

`MEMORY.md` is the index. It lists all memory files with one-line descriptions so the daemon can quickly identify which memories are relevant for a given session.

```markdown
# Memory Index

- [Architecture Decisions](project_decisions.md) - Database, auth, and API design choices
- [Team Context](project_team.md) - Who owns what, review processes
- [User Preferences](user_preferences.md) - Coding style, tooling, review preferences
```

## Cross-Project Memory

Kronus manages memory per-project but can surface cross-project context when relevant.

Example: you're working on Project B and need to integrate with Project A's API. If you documented Project A's auth flow in a previous session, that memory can be injected into your Project B session.

This works because the daemon evaluates relevance based on the current task, not just the current project directory.

## Team Memory

When multiple people on a team each run their own Kronus:

- Shared memories can propagate across team members' Kronuses
- A database migration decision made by one developer becomes available to the whole team
- New team members inherit shared project context on day one. No onboarding docs needed
- Each person still has their own private memories (preferences, role-specific context)

## Viewing and Managing Memory

### Dashboard
The Brain panel shows all memories. Search by keyword, filter by type, edit or delete entries.

### CLI
The `memory-retriever` agent can query past context:

```
"What did I decide about the caching strategy for the user service?"
```

### Manual Editing
Memory files are plain markdown. Open them in any editor:

```bash
# List all memory files for a project
ls ~/.claude/projects/-Users-you-projects-myapp/memory/

# Edit directly
vim ~/.claude/projects/-Users-you-projects-myapp/memory/project_decisions.md
```

You can add, edit, or delete memory entries. The daemon respects manual changes.

## The Compounding Effect

Memory value grows over time:

- **Day 1**: Basic project context and your coding preferences
- **Week 1**: Architectural decisions, team dynamics, coding patterns established
- **Month 1**: Hundreds of structured entries. Morning briefings pull relevant context automatically. The AI catches inconsistencies with past decisions
- **Month 6**: Deep institutional knowledge. Cross-project awareness. The AI knows your codebase history, your team's conventions, your past debugging sessions

This accumulated context is the core value. Starting over with a different tool means rebuilding months of knowledge from scratch.

---

[kronus.tech](https://kronus.tech) · [GitHub](https://github.com/kronus-tech/kronus) · [LinkedIn](https://www.linkedin.com/in/parik-ahlawat/)
