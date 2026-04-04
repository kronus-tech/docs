# Installation

Getting Kronus running takes about 15 minutes. One person on your team handles the technical setup. After that, everyone else connects through Telegram and a web browser. No technical knowledge required for them.

## What You Need

- **Claude Code**: a subscription from Anthropic (Pro at $20/mo, Max at $100-200/mo, or Team at $150/person/mo)
- **A computer**: Mac, Linux, or Windows
- **Telegram**: a free messaging app, available on phone and desktop

Kronus itself is free. It runs on your own Claude Code plan at zero additional cost.

---

## For Everyone: Connecting After Someone Sets Up Kronus

If a developer on your team has already installed Kronus, you do not need to install anything.

1. **Telegram**: open the Telegram app on your phone or computer. Your developer will share a link to the Kronus bot. Tap the link, send "hello," and you are connected. That is it.
2. **Dashboard**: your developer will share a web address (like `http://localhost:8420`). Open it in your browser. Bookmark it. You can now see what the AI is working on, review its memory, and track project activity.

No terminal. No code. No configuration. If you can use a messaging app and a web browser, you can use Kronus.

---

## For Developers: Full Setup

### Step 1: Install Claude Code

If you do not have Claude Code yet, follow the installation guide at [code.claude.com](https://code.claude.com). Verify it is working:

```bash
claude --version
```

You will also need Node.js v18 or later for the daemon and MCP servers.

### Step 2: Install Kronus

```bash
# The main repo is private during beta. Request access at kronus.tech
git clone https://github.com/kronus-tech/kronus.git
cd kronus

# Run the installer
./install.sh
```

The installer handles:

- Setting up the Kronus daemon (the background process that keeps everything running)
- Configuring the dashboard at `localhost:8420`
- Connecting to Telegram (you will scan a QR code or enter a bot token)
- Installing default connections to GitHub, your filesystem, and the memory system

### Step 3: Run the Setup Onboarding

```bash
kronus init
```

This starts a conversation that takes about 15 minutes. Kronus asks about:

- **Your profession and role**: not just your tech stack, but what you actually do every day. A professor, a consultant, a developer, a project manager. Your profession shapes everything Kronus generates for you.
- **Your daily workflow**: what tasks you repeat, what tools you reach for, what slows you down.
- **Your tools**: GitHub, Slack, Linear, Notion, Gmail, Google Sheets, or any other service you use regularly.
- **Your team**: how you communicate, who needs access, what roles they have.
- **Your projects**: the codebases, clients, or subject areas you work on.

Based on your answers, Kronus generates:

- **Personalized agents** tuned to your profession and domain. A professor gets a grading agent. A consultant gets a proposal agent. A developer gets code review agents.
- **Skills** for your daily workflow. Quick commands that handle the tasks you repeat most.
- **Connections** to your tools through MCP servers.
- **Per-project configurations** for each area of work you described.

This is not one-size-fits-all. A professor and a developer on the same team will get entirely different setups based on their answers.

### Step 4: Verify

```bash
# Check the daemon is running
kronus status

# Open the dashboard
open http://localhost:8420
```

Then open Telegram, find your Kronus bot, and send "hello" to verify the connection.

---

## What Is Running After Installation

Four components run after setup:

| Component | What It Does | Who Uses It |
|---|---|---|
| Kronus daemon | Background process managing sessions, memory, and connections | Runs automatically, no interaction needed |
| Dashboard | Web page at localhost:8420 showing sessions, memory, and projects | Everyone on the team, in their browser |
| Telegram bot | Listens for messages, sends results and approval requests | Everyone on the team, on their phone or desktop |
| Claude Code | The AI engine running underneath | Developers use it directly. Everyone else uses it through Telegram and the dashboard |

The daemon starts automatically when your computer turns on. Everything else depends on it.

---

## Adding Team Members

After your own setup is complete, see [Team Setup](../for-teams/team-setup.md) for adding your team.

The short version: non-technical team members only need to join the Telegram group and get the dashboard link. No installation, no terminal, no configuration. A professor joins the Telegram bot and starts asking questions within minutes.

---

## Updating

```bash
cd kronus
git pull
./install.sh --update
```

Updates preserve your memory, configurations, and personalized agents. Only the daemon and dashboard are updated.

---

## Troubleshooting

**Telegram not connecting**

Re-run the Telegram setup:
```bash
kronus telegram-setup
```

This reconnects the bot without affecting your other configuration.

**Dashboard not loading**

The dashboard requires the daemon. Verify the daemon is running:
```bash
kronus status
```

If the daemon is running but the dashboard is not loading, check if port 8420 is in use by another process.

**Daemon not starting**

Check `kronus logs` for errors. The most common cause is Claude Code not being installed or not authenticated. Run `claude --version` to verify.

**MCP servers failing**

Check your API tokens in `.claude/mcp.json`. Tokens expire and need refreshing. The most common fix:
```bash
kronus mcp refresh
```

**Setup onboarding did not finish**

You can resume where you left off:
```bash
kronus init --resume
```

Or start fresh:
```bash
kronus init --reset
```

---

## Uninstalling

```bash
./install.sh --uninstall
```

This removes the daemon and dashboard but preserves your memory and configurations in `.claude/`. Your data stays on your machine.

---

## Next Steps

- [Team Setup](../for-teams/team-setup.md): get your team on Kronus
- [Using Telegram](../for-everyone/using-telegram.md): how to use Kronus from your phone
- [Dashboard](../for-teams/dashboard.md): explore the web interface

---

[kronus.tech](https://kronus.tech) · [GitHub](https://github.com/kronus-tech/docs) · [LinkedIn](https://www.linkedin.com/in/parik-ahlawat/)
