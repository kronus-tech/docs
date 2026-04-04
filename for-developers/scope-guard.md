# Scope Guard

Scope guard is Kronus's permission layer. It controls what Claude Code can and cannot do on your system, requiring explicit approval for sensitive operations.

## Why It Exists

Claude Code has full access to your terminal, filesystem, and any connected MCP servers. That's powerful. It's also dangerous. A misunderstood prompt can lead to force-pushing to main, deleting the wrong directory, or exposing credentials in a command.

Scope guard sits between Claude Code and your system. It intercepts sensitive operations and asks you before proceeding.

## How It Works

### File Access Control

Each project defines an allowlist of directories the AI can read and write freely. Anything outside that boundary requires approval.

```
Project: ~/projects/myapp

Allowed (auto-approved):
  ~/projects/myapp/src/
  ~/projects/myapp/tests/
  ~/projects/myapp/docs/

Requires approval:
  ~/projects/myapp/.env
  ~/projects/myapp/infrastructure/
  ~/projects/other-project/
  /etc/
```

Inside the allowlist, Claude Code operates without interruption. Outside it, the daemon intercepts the request.

### Dangerous Command Blocking

Certain command patterns are blocked or flagged by default:

```
Blocked by default:
  git push --force origin main
  git push --force origin production
  DROP TABLE / DROP DATABASE
  rm -rf /
  kubectl delete namespace production

Flagged (requires approval):
  git push --force origin [non-protected-branch]
  rm -rf [project-directory]
  docker system prune
  Any command containing credentials or tokens
```

These patterns are configurable per project. You can add your own blocked patterns or relax defaults for trusted contexts.

### Interactive Approvals

When Claude Code tries to do something outside its permissions:

1. The daemon intercepts the request before execution
2. You receive a notification via Telegram (or dashboard, if open)
3. The notification shows exactly what's being requested:

```
Kronus wants to run:
  rm -rf dist/ && npm run build

Project: myapp
Context: Cleaning build artifacts before rebuild

[Approve] [Deny]
```

4. Tap Approve or Deny
5. If approved, the action proceeds. If denied, Claude Code is informed and adjusts its approach
6. The decision is logged in the audit trail

### Mobile Approvals

This is where the Telegram interface becomes critical for scope guard. You're away from your desk, an agent is running a task, and it needs approval to modify a config file. You get a Telegram notification, review the request, tap a button. The task continues.

No need to be at your terminal for approvals.

## Permission Modes

Kronus supports different permission levels per project:

| Mode | Behavior |
|---|---|
| `default` | Approval required for sensitive operations |
| `acceptEdits` | File edits auto-approved. System commands still need approval |
| `plan` | AI can only plan and suggest. No execution. Good for review-first workflows |
| `bypassPermissions` | Everything auto-approved. Use only for trusted, low-risk tasks |

Set the mode in your project's CLAUDE.md:

```markdown
# Project Settings
Permission mode: acceptEdits
```

Or override per-session when launching from the CLI or dashboard.

### Choosing a Mode

- **Personal side project, solo dev**: `acceptEdits` or `bypassPermissions` is fine
- **Client production codebase**: `default` or `plan`
- **Reviewing someone else's PR**: `plan` (read-only analysis, no changes)
- **Running automated CI tasks**: `default` with pre-approved command patterns

## Per-Project Configuration

Each project can have its own scope guard rules. Configure them in `.claude/` or the project's CLAUDE.md.

Example: a project with strict infrastructure controls:

```markdown
# Scope Guard Rules

## Blocked Commands
- Any `terraform apply` without `--auto-approve=false`
- Any `kubectl` command targeting the `production` namespace
- Any `docker push` to the production registry

## Auto-Approved
- File changes within src/ and tests/
- Git commits and pushes to feature branches
- npm install / npm run test / npm run build

## Require Approval
- Changes to .env, docker-compose.yml, terraform/
- Git push to main or release branches
- Any database migration command
```

## Audit Trail

Every action is logged, whether approved, denied, or auto-approved:

```json
{
  "timestamp": "2026-03-31T14:22:05Z",
  "action": "file_write",
  "target": "infrastructure/terraform/main.tf",
  "status": "approved",
  "approved_by": "par1k (via Telegram)",
  "context": "Adding CloudFront distribution for static assets",
  "session_id": "sess_abc123"
}
```

View the audit trail in the dashboard's security panel. Filter by action type, status, date range, or project. Query it programmatically through the memory system.

## Team Approvals

In team settings, approvals can be routed to specific people based on the type of change:

- Infrastructure changes route to the DevOps lead
- Frontend changes route to the frontend lead
- Security-sensitive changes (auth, encryption, credentials) route to the security lead
- Database schema changes route to the DBA or backend lead

This is configured at the team level. When a Kronus agent needs approval for a Terraform change, the notification goes to the person who owns infrastructure, not to every team member.

## Comparison with Other Approaches

Some AI tools use declarative policy engines: you write rules, the engine enforces them silently. Scope guard takes a different approach. It keeps you in the loop with interactive approvals. You see what's happening and make the call.

Policy engines are good for known patterns. Interactive approvals handle the unknown. When an AI does something you didn't anticipate, you want a human reviewing it, not a policy that may not have a rule for it.

---

[kronus.tech](https://kronus.tech) · [GitHub](https://github.com/kronus-tech/kronus) · [LinkedIn](https://www.linkedin.com/in/parik-ahlawat/)
