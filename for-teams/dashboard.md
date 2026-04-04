# Team Dashboard

The dashboard gives everyone visibility into what the AI is doing, what it knows, and what it costs.

## Accessing the Dashboard

The dashboard runs at `localhost:8420` on the developer's machine.

For team access:
- **Same network**: share the URL directly with team members
- **Remote access**: set up a tunnel (the developer configures this)
- **Role-based views**: developers see everything, others see a filtered view appropriate to their role

## Dashboard Panels

### Sessions Panel

Live feed of all AI activity.

- **Active sessions** (green dot): what Claude Code is working on right now
- **Completed sessions** (checkmark): finished tasks with results
- **Waiting for approval** (orange dot): actions needing human sign-off

Click any session to see details: what files were read, what was written, what commands ran, how long it took, and what it cost.

**For PMs**: see what work is happening without interrupting developers.

**For managers**: monitor AI activity across projects in real time.

### Brain Panel

The team's collective knowledge, searchable and browsable.

- All memory entries with full-text search
- Filter by project, by type (decisions, people, technical), by date
- See shared memories vs. private ones
- Understand what the AI knows about your projects

**For PMs**: search for past decisions. "What did we decide about the API versioning?"

**For new team members**: browse project history and team context to get up to speed fast.

### Projects Panel

Overview of all projects with cost tracking.

- **Status**: active, paused, completed
- **Recent activity**: latest sessions and changes per project
- **Cost tracking**: AI spend per project, per developer, per time period
- **Budget monitoring**: are costs on track against the budget?

**For managers**: cost accountability without asking anyone.

**For finance**: track AI spend against project budgets with exportable data.

## What Each Role Sees

| Panel | Developer | PM / Manager | Client (read-only) |
|---|---|---|---|
| Sessions | Full detail (code, commands, files) | Summary (status, duration, cost) | Activity feed only |
| Brain | All memories | Shared memories | Project milestones |
| Projects | Full detail + configuration | Status + costs | Status only |

Role-based access is configured during team setup. The developer who hosts the dashboard controls who sees what.

## Real-Time Updates

The dashboard uses live streaming (SSE). Changes appear instantly. No need to refresh.

When a session starts, completes, or requests approval, you see it immediately. This makes the dashboard useful as a persistent monitor on a second screen or a shared team display.

## Cost Tracking

The Projects panel tracks Claude Code API costs automatically:

- **Per session**: how much each task cost
- **Per developer**: individual usage over time
- **Per project**: total spend against budget
- **Trends**: daily, weekly, monthly views

This is especially useful for teams that need to justify AI tooling costs or allocate spend across client projects.

## Using the Dashboard with Telegram

The dashboard and Telegram are complementary:

- **Telegram** is for interaction: sending tasks, asking questions, approving actions
- **Dashboard** is for visibility: monitoring activity, reviewing history, tracking costs

Most team members use both. Developers lean on Telegram for quick interactions and the dashboard for detailed session review. PMs and managers often prefer the dashboard for its visual overview.

## Next Steps

- [Team Setup](team-setup.md): configuring dashboard access for your team
- [Approval Flows](approval-flows.md): managing approvals from the dashboard
- [Shared Memory](shared-memory.md): the Brain panel in detail

---

[kronus.tech](https://kronus.tech) · [GitHub](https://github.com/kronus-tech/kronus) · [LinkedIn](https://www.linkedin.com/in/parik-ahlawat/)
