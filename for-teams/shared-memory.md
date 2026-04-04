# Shared Memory

How knowledge flows across your team through Kronus.

## How It Works

Each team member's Kronus has its own memory. When Kronuses are connected through a shared Telegram group, certain memories can be shared across the team.

Three modes:

- **Automatic sharing**: project-level decisions, architectural choices, and team context that affect everyone
- **Explicit sharing**: a developer tags a memory as "shared" to propagate it to the team
- **Private by default**: personal preferences, individual workflows, and user-specific context stay on your machine

## What Gets Shared

Project decisions and context that the whole team needs:

- "We decided to use PostgreSQL for the user service"
- "Sprint 4 is focused on the billing module"
- "The API migration is blocked on the auth refactor"
- "New team member Alex starts Monday, covering frontend"
- "Client approved the v2 design. Moving to implementation"
- "Deploy process changed: now requires staging approval before production"

## What Stays Private

Individual preferences and work-in-progress:

- "I prefer tabs over spaces"
- "My morning routine starts with /daily-briefing at 9am"
- "I'm working on a draft proposal for Client X"
- "Remind me to follow up with the vendor on Thursday"

You control what is shared. Nothing leaves your machine without either matching the automatic sharing rules or being explicitly tagged.

## The New Team Member Advantage

When a new developer joins and sets up Kronus:

1. They install Kronus and run the setup onboarding
2. They join the team's Telegram group
3. They inherit all shared project memories from the team

They do not start from zero. They start with weeks or months of team context. Architectural decisions, naming conventions, deployment processes, key contacts: all available from day one.

This is one of the biggest time savings for teams. Onboarding goes from weeks of "ask someone who was there" to hours of "Kronus already knows."

## Viewing Shared Memory

**Dashboard Brain panel**: filter by "shared" to see all team-wide memories. Search by keyword, filter by project, type, or date.

**Telegram**: ask natural language questions and Kronus pulls from shared memory.

```
"What decisions have we made about the auth module?"
"What's our deployment process for staging?"
"Who's working on the billing feature?"
```

**Memory files**: shared entries are stored in project memory directories, accessible to all connected instances.

## Managing Shared Memory

### Adding a shared memory

From the terminal:
```bash
kronus memory add --shared "We're using Redis for session storage. PostgreSQL was too slow for this use case."
```

From Telegram:
```
@kronusbot remember (shared): deployment to production requires PM approval in the team channel
```

### Removing outdated memories

Shared memories can become stale. Any team member with developer access can update or remove them:

```bash
kronus memory remove --id mem_abc123
```

Or ask in Telegram:
```
@kronusbot forget the decision about using Redis for sessions. We switched back to PostgreSQL.
```

## Memory Conflicts

When two team members record conflicting information, Kronus flags the conflict in the team channel and asks for resolution. It does not silently overwrite. The most recent entry is marked as pending until the conflict is resolved.

## Next Steps

- [Team Setup](team-setup.md): getting your team connected
- [Dashboard](dashboard.md): the Brain panel for browsing and searching memory
- [Telegram Workflows](telegram-workflows.md): asking questions against team memory

---

[kronus.tech](https://kronus.tech) · [GitHub](https://github.com/kronus-tech/kronus) · [LinkedIn](https://www.linkedin.com/in/parik-ahlawat/)
