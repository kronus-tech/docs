# Quick Start: Your First Day with Kronus

You've installed Kronus and completed the setup onboarding. Here's what to do next.

---

## After Installation

Four things are now running:

1. **Kronus daemon**: background process managing sessions, memory, and connections. Starts automatically on boot
2. **Dashboard**: web interface at `localhost:8420`. Open it in your browser
3. **Telegram bot**: connected to your account and ready for messages
4. **Claude Code**: enhanced with your personalized agents, skills, and memory

You don't need to start anything manually. Everything is live.

---

## Five Things to Try in the First Hour

### 1. Ask Kronus about your project

Open Telegram and send a message to your Kronus bot:

> "What's in this project?"

Or open your terminal in a project directory and run `claude`.

Kronus reads your codebase, cross-references it with the context from your setup onboarding, and responds with a structured overview: tech stack, file structure, key patterns, and any context it already has from your onboarding.

This is also a good test of memory. After this first conversation, Kronus will remember the project context for every future session.

### 2. Check the Dashboard

Open `localhost:8420` in your browser. You'll see three main panels:

- **Sessions**: a live feed of Claude Code activity. Every command, every file read, every output. If Kronus is working on something, you'll see it here in real time
- **Brain**: your memory store. After the setup onboarding and your first conversation, you'll already see structured memories: project context, your preferences, initial observations about your codebase
- **Projects**: an overview of all connected projects with status, recent activity, and accumulated cost

Bookmark this. It's where you check what Kronus is doing and what it knows.

### 3. Run a skill

Skills are single-command workflows. Try one from your terminal:

```
/test-gen src/auth/login.ts
```
Generates unit tests for a specific file.

```
/quick-review
```
Reviews your recent code changes.

```
/dep-check
```
Scans your dependencies for known vulnerabilities.

```
/standup-update
```
Generates a standup update from your recent git activity.

Skills run fast. Most complete in under a minute. The results appear in your terminal or Telegram, depending on where you triggered them.

### 4. Use an agent

Agents handle complex, multi-step work. Try these in Telegram or terminal:

> "Run a security audit on this repo"

This triggers the security-auditor agent. It scans your code for vulnerabilities, checks dependencies, looks for hardcoded secrets, and produces a structured report with severity levels and fix suggestions.

> "Review the latest changes"

This triggers the code-reviewer agent. It analyzes your recent commits for quality, security, performance, and maintainability issues.

Agents take longer than skills (minutes, not seconds) and produce detailed, structured output. You'll see their progress in the Dashboard sessions panel.

### 5. Send a voice message

Open Telegram and record a voice message:

> "Generate tests for the user authentication module and then run them"

Kronus transcribes your message, identifies the intent, selects the right tools, and executes. No special syntax. Natural language works.

Voice is particularly useful when you're away from your desk. Commuting, walking, between meetings. Your AI keeps working.

---

## For Non-Developers on the Team

If a developer on your team installed Kronus and added you to the team configuration, here's what you can do right now:

**Ask questions about the project via Telegram:**
> "What's the status of the billing feature?"
> "When was the last deployment?"
> "What's blocking the frontend team?"

Kronus answers from project memory and recent activity. No need to interrupt developers for status updates.

**Open the Dashboard** at the URL your team lead shared. See live activity, project status, and session history. Everything the AI is doing is visible here.

**Approve or deny actions** when they require sign-off. If a scope guard rule routes an approval to you, you'll get a Telegram message with the details and options to approve or deny.

**Use voice messages** in Telegram. Describe what you need in plain language. If it's within your permissions, Kronus handles it.

---

## What Happens Over Time

Kronus gets more useful the more you use it. Here's what to expect:

**Day 1**: Kronus knows your project structure, tech stack, and basic preferences from the setup onboarding. It can navigate your codebase and answer questions about it.

**Week 1**: Memory now includes your architectural decisions, code review patterns, team communication preferences, and project-specific context. Morning briefings start surfacing relevant information automatically.

**Month 1**: Hundreds of structured memories across projects. Cross-project awareness means Kronus can reference patterns from one project when working on another. The "second brain" effect becomes tangible: Kronus remembers things you've forgotten.

**Month 3+**: Deep institutional knowledge. New team members onboard faster because the shared memory contains months of context. Your AI assistant knows your codebase history, your decision rationale, and your team's working patterns better than any documentation could capture.

---

## Troubleshooting

**Dashboard not loading?** Make sure the Kronus daemon is running: `kronus status` in your terminal.

**Telegram not responding?** Check your bot connection: `kronus telegram status`.

**Memory seems empty?** Memory accumulates through usage. Have a few conversations about your project and check the Brain panel again.

**Skills not found?** Run `kronus skills list` to see your available skills. If something is missing, re-run the setup onboarding or add it manually.

---

## Next Steps

- [The Setup Onboarding](setup-onboarding.md): understand what got generated and how to adjust it
- [Agents](../for-developers/agents.md): deep dive into the agent system
- [Telegram Workflows](../for-teams/telegram-workflows.md): advanced Telegram usage
- [The Second Brain](../concepts/second-brain.md): the vision behind all of this

---

[kronus.tech](https://kronus.tech) · [GitHub](https://github.com/kronus-tech/kronus) · [LinkedIn](https://www.linkedin.com/in/parik-ahlawat/)
