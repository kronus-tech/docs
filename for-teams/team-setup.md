# Team Setup

Kronus is built for mixed-skill teams. Not developer teams. The typical setup: one person handles the technical installation, and everyone else benefits immediately. No downloads, no subscriptions, no training required for the rest of the team.

## The Real Scenario

Most teams aren't five developers. They're one developer, a project manager, a designer, a marketing lead, and a founder. Or a professor, two teaching assistants, and a department coordinator. Or a contractor, a bookkeeper, and three clients.

Kronus works for all of them. Each person uses it through the interface that fits their role and comfort level.

## How It Works

Kronus is federated. Each technical team member runs their own instance on their own machine. Non-technical members connect through Telegram and the dashboard. There is no central server.

This means:
- Kronus itself is free. No per-seat licensing
- Each person running Kronus locally needs their own Claude Code subscription
- Non-technical team members do not need to install or pay for anything

## Step-by-Step Setup

### Step 1: One Person Installs

One technical team member installs Kronus on their machine and runs the setup onboarding. This creates the initial configuration and connects everything. See the [Installation Guide](../getting-started/installation.md).

### Step 2: Create a Telegram Group

Create a Telegram group for your project or team. Add the Kronus bot. This becomes the shared channel where:

- Anyone on the team can send questions and requests
- Kronus responds with answers grounded in project context
- Approval requests go to the right person
- Morning briefings are delivered

One group per project keeps context clean. Multiple projects? Create a group for each.

### Step 3: Add the Team

**The developer (or anyone technical):**
1. Installs Kronus on their machine
2. Runs the setup onboarding (generates personalized agents and skills)
3. Joins the Telegram group
4. Their instance connects to shared project context

**Everyone else (managers, marketers, professors, designers, clients, contractors):**
1. Join the Telegram group. That's it
2. Get the dashboard link for visual project tracking
3. Start sending messages and getting work done

No installation. No login to a new platform. No learning curve beyond sending a text message.

### Step 4: Configure Shared Projects

For shared work, the technical team member adds the project:

```bash
kronus project add --name "my-project" --path /path/to/repo
```

From that point, shared knowledge flows automatically. When any team member tells Kronus something important (a deadline changed, a client made a decision, a budget was approved), that information becomes available to everyone's interactions with Kronus.

## What Each Person Gets

| Role | Interface | What They Do |
|---|---|---|
| Developer | Terminal + Telegram + Dashboard | Code, run agents/skills, manage memory, approve technical actions |
| Project Manager | Telegram + Dashboard | Check status, get briefings, approve decisions, draft client updates |
| Marketer | Telegram + Dashboard | Request content, review analytics, manage campaigns, draft copy |
| Designer | Telegram + Dashboard | Send mockups for feedback, check implementation status, review assets |
| Professor | Telegram + Dashboard | Grade papers, check submissions, draft feedback, track student progress |
| Contractor | Telegram + Dashboard | Estimate materials, log hours, update clients, manage schedules |
| Client / Stakeholder | Dashboard (read-only) | View project status, milestones, recent activity |

## How Context Flows Across the Team

This is what makes mixed-skill teams work with Kronus. Context is not siloed by interface or role.

**The developer** pushes a new feature and Kronus updates the project memory.

**The project manager** messages Telegram: "What shipped this week?" Kronus answers with details from the developer's work, without the PM needing to ask the developer directly.

**The founder** opens the dashboard before a board meeting. The Projects panel shows status, costs, and activity across everything. No status meeting needed.

**The marketer** asks Kronus to draft a product update based on what shipped. Kronus writes it using the real feature details from project memory, not a vague summary.

Everyone is working from the same knowledge. Different interfaces, same brain.

## Team Size

Kronus works for a team of two or a team of twenty. Each local instance runs independently. Communication happens through Telegram and shared memory. There are no artificial team size limits.

No per-seat fees for Kronus itself. Each person running it locally needs their own Claude Code subscription. Everyone else accesses it through Telegram and the dashboard at no additional cost.

## Next Steps

- [Shared Memory](shared-memory.md): how knowledge flows across your team
- [Telegram Workflows](telegram-workflows.md): daily patterns for team communication
- [Dashboard](dashboard.md): giving everyone visibility into AI activity
- [Approval Flows](approval-flows.md): controlling what the AI can do

---

[kronus.tech](https://kronus.tech) · [GitHub](https://github.com/kronus-tech/kronus) · [LinkedIn](https://www.linkedin.com/in/parik-ahlawat/)
