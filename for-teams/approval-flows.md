# Approval Flows

How your team controls what the AI can do. Every sensitive action requires human approval.

## Why Approvals Matter

AI with full system access is powerful but risky. Approval flows keep humans in control:

- No production changes without explicit sign-off
- No credential access without approval
- No external API calls without permission
- Full audit trail of who approved what and when

## How Approvals Work

### The Flow

1. Claude Code wants to perform a sensitive action (modify a protected file, run a risky command, access an external API)
2. Kronus's scope guard intercepts the request
3. An approval request is sent to Telegram (personal DM or team channel, depending on configuration)
4. The request includes: what action, which file or command, and why it is being requested
5. An authorized team member taps Approve or Deny
6. The decision is logged in the audit trail
7. Claude Code proceeds or stops based on the response

### What Triggers Approvals

- File modifications outside the project's allowlist
- Commands flagged as potentially dangerous (destructive git operations, system commands)
- Access to production configurations or environment files
- External API calls to sensitive services
- Deployment commands
- Database migrations and modifications

### What Does Not Need Approval

- Reading files within the project directory
- Running tests
- Generating code suggestions
- Querying memory
- Routine file edits within the project's allowlist
- Standard development commands (build, lint, format)

## Configuring Scope Guard

The scope guard is configured per project. You define what is allowed, what is blocked, and what requires approval:

```bash
kronus scope set --project my-project \
  --allow "src/**" \
  --approve "database/migrations/**" \
  --approve "infrastructure/**" \
  --block "production.env"
```

- **allow**: these paths can be modified without asking
- **approve**: modifications here trigger an approval request
- **block**: these paths are never accessible to AI, regardless of approval

## Team Approval Routing

In team settings, approvals can route to specific people based on the type of change:

| Change Type | Routed To | Example |
|---|---|---|
| Frontend code | Frontend lead | Modifying React components |
| Infrastructure | DevOps lead | Changing Docker or Terraform configuration |
| Database | Backend lead | Migration files |
| Security-sensitive | Security lead | Auth module, credential handling |
| Client-facing | PM | Content changes, API response formats |

This matches how real teams work. The person with domain knowledge reviews the relevant changes. Configure routing in the project's Kronus config:

```bash
kronus approvals route --project my-project \
  --pattern "src/frontend/**" --to "@sarah" \
  --pattern "database/**" --to "@mike" \
  --pattern "infrastructure/**" --to "@devops-team"
```

## Approval Speed

Approvals are designed to be fast, not bureaucratic:

- Telegram notifications arrive instantly
- One tap to approve or deny
- Full context provided so you can decide quickly without switching tools
- Batch approvals for related changes (approve all files in a single PR at once)

If nobody responds within a configurable timeout (default: 30 minutes), the action is denied. Fail-closed, not fail-open. The timeout is configurable per project.

## Dashboard Audit Trail

Every approval decision is logged and visible in the dashboard Sessions panel:

- **What was requested**: the specific action and affected files
- **Who approved or denied**: the team member who responded
- **When**: timestamp of the request and the response
- **Context**: which session, which project, what the AI was working on
- **Outcome**: what happened after approval or denial

This is useful for:

- **Compliance**: proving that humans reviewed sensitive changes
- **Retrospectives**: understanding AI behavior patterns over time
- **Debugging**: tracing back when something went wrong

## Common Patterns

### Development Team

Allow all source code modifications. Require approval for infrastructure, deployment, and database changes. Block production credentials.

### Agency / Client Work

Allow all code within the project. Require PM approval for client-facing changes. Route security-sensitive changes to the tech lead.

### Solo Developer

Minimal approvals. Allow most actions. Require approval only for production deployments and credential access. Useful as a safety net even when working alone.

## Next Steps

- [Team Setup](team-setup.md): configuring approval routing during team setup
- [Dashboard](dashboard.md): viewing the audit trail
- [Telegram Workflows](telegram-workflows.md): how approvals appear in team channels

---

[kronus.tech](https://kronus.tech) · [GitHub](https://github.com/kronus-tech/kronus) · [LinkedIn](https://www.linkedin.com/in/parik-ahlawat/)
