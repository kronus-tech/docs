# Security Model

Kronus is designed around a simple principle: your code and data stay on your machine. Everything else follows from that.

## Local-First Architecture

Everything runs locally. Code, memory, configurations, session history, agent definitions. All stored on your machine, managed by the Kronus daemon running in the background.

No Kronus server stores your data. There is no Kronus cloud. There is no account that holds your code.

The only external calls are to the Claude API (Anthropic), which is the same thing raw Claude Code does. Kronus adds no additional external dependencies. Your Claude Code API key stays on your machine and is never sent anywhere except Anthropic's API.

## Scope Guard

Scope guard is the security layer between the AI and your system. Think of it as a firewall with human approval built in.

### File Access Control
Each project has an allowlist that defines which files and directories the AI can read and write. If the AI tries to access something outside the allowlist, scope guard intercepts the request.

You define these boundaries per project. A web app project might allow full access to `src/` and `tests/` but block `config/production/` and `.env` files. A monorepo might allow access to your team's package but block other teams' code.

### Dangerous Command Blocking
Commands that could cause damage are blocked by default. Force-pushing to production, dropping databases, deleting directories outside the project, running unrecognized scripts. Scope guard catches these before they execute.

The default blocklist covers common dangerous patterns, and you can customize it per project.

### Interactive Approvals
When the AI needs to do something outside its allowlist, you get a notification:

1. The AI requests an action (modify a file, run a command, access an API)
2. Scope guard evaluates the request against the project's security policy
3. If the action falls outside allowed boundaries, you receive a Telegram message
4. The message describes exactly what the AI wants to do: "Kronus wants to modify config/database.yml. Approve or Deny?"
5. You tap Approve or Deny
6. If approved, the action proceeds. If denied, the AI is told the action was blocked and can try a different approach
7. The decision is logged in the audit trail

No action executes until you decide. There is no auto-approve mode. Every sensitive action requires human confirmation.

### Audit Trails
Every action the AI takes is logged: what it did, when, which project, which interface triggered it, and whether scope guard was involved. You can review the full history in the dashboard.

Audit trails are stored locally, alongside your other Kronus data.

## Per-Project Configuration

Each project can have its own security policy, independent of other projects:

- **Directory access**: which folders the AI can read and write
- **Command allowlist**: which shell commands are permitted
- **Approval requirements**: which types of changes need explicit approval
- **API access**: whether the AI can make external API calls from this project

A personal side project might have relaxed policies. A client project with sensitive data gets strict boundaries. A production infrastructure project might require approval for every command.

## Team Security

When multiple people use Kronus on the same team, each person has their own instance with their own permissions.

**Separate memory.** Each team member's memory is private by default. Only explicitly shared entries are visible to teammates. Your personal preferences, draft notes, and private context stay yours.

**Controlled sharing.** When memory is shared, you choose what to share. Project decisions and architectural context can be shared. Personal notes and client-specific information can stay private.

**Dashboard access levels.** The dashboard supports different access levels. Developers get full access. PMs and managers can view session status and project progress. Clients and stakeholders can see read-only summaries. Each level shows only what's appropriate.

**Cost tracking.** API costs are tracked per project and per user. This prevents runaway spending and makes it clear where resources go. You can set spending limits per project if needed.

## What Kronus Does NOT Do

Specifics matter more than promises. Here is what Kronus does not do:

- Does not send your code to any Kronus server. There is no Kronus server.
- Does not store your data in any cloud service. All data is local.
- Does not bypass scope guard approval flows, even for admin users.
- Does not allow one team member to access another's private memory.
- Does not auto-approve sensitive actions. Every one requires human confirmation.
- Does not retain data after uninstall. Remove Kronus and the data directory is gone.
- Does not add API calls beyond what raw Claude Code already makes to Anthropic.

## Comparison to Cloud-Based AI Tools

Many AI tools run your code on external servers. Background agents on cloud VMs, code analysis on vendor infrastructure, cloud-stored session history.

Kronus takes the opposite approach. Your machine is the only machine involved. This means:

- No vendor has a copy of your code
- No data breach at a third-party service can expose your codebase
- No compliance concern about code leaving your network
- No dependency on a vendor's infrastructure availability

The tradeoff is that Kronus requires your machine to be running. There is no cloud fallback. For most developers, this is preferable. For teams that need cloud execution, other tools may be a better fit.

---

[kronus.tech](https://kronus.tech) · [GitHub](https://github.com/kronus-tech/kronus) · [LinkedIn](https://www.linkedin.com/in/parik-ahlawat/)
