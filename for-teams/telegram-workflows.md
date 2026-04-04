# Telegram Workflows for Teams

How teams use Telegram with Kronus for daily work.

## Setting Up Team Channels

Create Telegram groups for your projects. Each group becomes a collaborative workspace where developers and non-developers work alongside the AI.

Recommended structure:

- **One group per project** for clean context separation
- **One general group** for cross-project questions (optional)

Add the Kronus bot to each group. Every team member joins the groups relevant to their work.

## Daily Team Workflow

Here is what a typical day looks like for a team using Kronus through Telegram.

### Morning (9:00 AM)

Kronus posts the daily briefing to the project channel:

```
Daily Briefing: Project Alpha

Completed yesterday:
- Auth module: JWT refresh token flow implemented (Sarah)
- API: rate limiting added to /users endpoint (Mike)

In progress:
- Billing integration with Stripe (Sarah, 60% complete)
- Dashboard redesign: components migrated to new design system (Mike)

Blockers:
- Stripe webhook testing requires production API keys (Sarah)

AI cost this week: $12.40 across 3 developers
```

Everyone sees what happened, what is in progress, and what is stuck. No standup meeting required.

### Mid-Day (Developer)

A developer sends a task directly in the group:

```
@kronusbot run a security audit on the payment module
```

Kronus responds in the channel with the security-auditor agent findings, categorized by severity. The whole team sees the results.

### Afternoon (PM)

The PM asks a planning question:

```
@kronusbot what's blocking the sprint? can we hit the Friday deadline?
```

Kronus pulls from project memory and active sessions to give a structured answer. No need to interrupt developers.

### End of Day (Manager)

The manager checks the dashboard for completed sessions, cost tracking, and any pending approvals. Or asks in Telegram:

```
@kronusbot summarize today's progress
```

## Approval Flows in Telegram

When an AI action needs approval, the request appears in the channel:

```
Approval Request
Action: Modify database/migrations/002_add_billing.sql
Session: Billing integration
Reason: Adding billing_history table for Stripe webhook data

[Approve] [Deny]
```

Anyone with approval authority taps the button. The decision is logged and visible to the team. See [Approval Flows](approval-flows.md) for details on routing approvals to the right person.

## Voice Messages

Team members can send voice messages instead of typing:

```
"Quick update: the client call went well, they approved the design.
Budget is confirmed at $30K. Move to implementation phase."
```

Kronus transcribes the message, updates project memory with the key information, and can trigger follow-up actions. This is especially useful for PMs and managers who are on the go.

## Common Commands in Team Channels

These are natural language. No special syntax required.

| What You Want | What to Send |
|---|---|
| Project status | "What's the current status of the checkout feature?" |
| Ask about code | "How does the auth middleware work?" |
| Find a decision | "What did we decide about the caching strategy?" |
| Run a task | "Generate tests for the user service" |
| Check costs | "How much AI spend this week?" |
| Get context | "Catch me up on what happened while I was out" |
| Share a decision | "Remember: we're switching from REST to GraphQL for the mobile API" |

## Tips for Team Telegram

- **Tag the bot** explicitly in busy groups: @kronusbot. In quieter groups or DMs, the bot responds to all messages
- **Use voice** for quick updates when typing is slow
- **Pin important responses** from Kronus for team reference
- **Non-developers**: use natural language. No commands or technical syntax needed. Ask questions the way you would ask a colleague
- **Keep project groups focused**. Cross-project chatter goes in a general group
- **Review the daily briefing**. It replaces most status meetings

## Direct Messages vs. Group Channels

You can also DM the Kronus bot directly for individual work:

- Personal task management
- Drafting proposals or content
- Running agents on private work
- Checking your own session history

Group channels are for team-visible work. DMs are for individual productivity.

## Next Steps

- [Team Setup](team-setup.md): creating and configuring team channels
- [Approval Flows](approval-flows.md): how approval routing works in Telegram
- [Dashboard](dashboard.md): the visual complement to Telegram

---

[kronus.tech](https://kronus.tech) · [GitHub](https://github.com/kronus-tech/kronus) · [LinkedIn](https://www.linkedin.com/in/parik-ahlawat/)
