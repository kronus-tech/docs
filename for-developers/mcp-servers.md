# MCP Servers

MCP (Model Context Protocol) servers connect Kronus to external tools and services. They give Claude Code the ability to interact with systems beyond your local filesystem.

## What MCP Servers Do

Each MCP server exposes a set of tools that Claude Code can call during a session. Without MCP servers, Claude Code can only work with your local files and terminal. With them, it can create GitHub PRs, send Slack messages, manage Linear tickets, search the web, and more.

You interact with Claude Code normally. It decides when to use an MCP tool based on what you asked for.

Example: "Create a GitHub issue for the auth rate-limiting bug and post it to #backend-bugs on Slack."

Claude Code uses two MCP servers (GitHub and Slack) to complete this in one step. You don't invoke the servers directly.

## Supported MCP Servers

Kronus supports these MCP servers out of the box. During the setup onboarding, the ones relevant to your workflow are configured automatically.

| Server | Capabilities |
|---|---|
| **GitHub** | Create/review PRs, manage issues, browse repos, comment on code |
| **Slack** | Post messages, read channels, manage threads |
| **Gmail** | Read, send, search email |
| **Google Calendar** | Create events, check availability, manage scheduling |
| **Linear** | Create tickets, manage sprints, update project status |
| **Notion** | Read/write pages, query databases, manage knowledge bases |
| **Brave Search** | Web search for documentation, research, troubleshooting |
| **Filesystem** | Extended file operations beyond Claude Code's defaults |
| **Memory** | Query the Kronus memory system programmatically |
| **Context7** | Pull documentation for libraries and frameworks |
| **Playwright** | Browser automation, E2E testing, screenshot capture |

## Configuration

MCP servers are configured in `.claude/mcp.json` at the project or user level.

### Basic Structure

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-github"],
      "env": {
        "GITHUB_TOKEN": "ghp_xxxxxxxxxxxx"
      }
    },
    "slack": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-slack"],
      "env": {
        "SLACK_BOT_TOKEN": "xoxb-xxxxxxxxxxxx"
      }
    }
  }
}
```

### Adding a New MCP Server

1. Install the server package (most are published as npm packages)
2. Add the configuration to `.claude/mcp.json`
3. Provide the required authentication tokens
4. Restart your Kronus session

```json
{
  "mcpServers": {
    "linear": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-linear"],
      "env": {
        "LINEAR_API_KEY": "lin_api_xxxxxxxxxxxx"
      }
    }
  }
}
```

The MCP server is now available to all agents and skills in that project.

### Configuration Locations

- **User-level**: `~/.claude/mcp.json` (available in all projects)
- **Project-level**: `.claude/mcp.json` (available only in that project)

Project-level configuration overrides user-level for servers with the same name.

## Practical Examples

### GitHub Workflow

```
You: "Review the open PRs and summarize which ones are ready to merge"

Kronus uses the GitHub MCP server to:
1. List open PRs
2. Check CI status on each
3. Read review comments
4. Return a summary with recommendations
```

### Cross-Service Automation

```
You: "Check Linear for any unassigned backend tickets,
     pick the highest priority one, create a branch for it,
     and post to #backend that I'm working on it"

Kronus uses three MCP servers:
1. Linear: query unassigned tickets, filter by priority
2. GitHub: create a branch named after the ticket
3. Slack: post a message to #backend with the ticket link and branch name
```

### Research and Documentation

```
You: "Look up the latest Next.js 15 migration guide
     and update our migration checklist in Notion"

Kronus uses two MCP servers:
1. Context7 or Brave Search: find the migration docs
2. Notion: update the team's migration checklist page
```

## The Hub Marketplace

Kronus Hub is a marketplace where developers publish and discover MCP servers:

- Install community-built MCP servers with one command
- Publish your own MCP servers and earn revenue from usage
- Two commission tiers: lower for Kronus-integrated apps, higher for standalone UI-only apps
- Users who connect their Kronus to Hub apps earn a portion of the platform fee

Hub handles authentication, metering, and payment flows. You build the MCP server, Hub handles the business side.

## Professional Tool Connections

MCP servers aren't just for developer tools. The setup onboarding configures connections for any profession:

- **Medical professionals**: research databases, patient management systems, DICOM viewers
- **Financial professionals**: market data APIs, portfolio systems, Bloomberg (via Computer Use)
- **Academic**: learning management systems (Canvas, Moodle), citation databases, research repositories
- **Legal**: document management systems, case databases, contract repositories

Any specialized tool with an API can be connected. For tools without APIs, Computer Use lets Claude Code interact with them directly on your screen. The setup onboarding identifies your tools and configures the right connections automatically.

## Security

MCP servers require authentication tokens (API keys, OAuth tokens, bot tokens). Important details:

- Tokens are stored locally in your `mcp.json` or environment variables
- Tokens never leave your machine except when making API calls to the respective services
- Each MCP server only has access to the tools it exposes. The GitHub server cannot read your Slack messages
- Scope guard can restrict which MCP tools are available per project. A client project might have GitHub access but not Slack
- Never commit `mcp.json` files with real tokens. Add them to `.gitignore` or use environment variable references

### Using Environment Variables

Instead of hardcoding tokens in `mcp.json`:

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

Then set `GITHUB_TOKEN` in your shell profile or a local `.env` file.

---

[kronus.tech](https://kronus.tech) · [GitHub](https://github.com/kronus-tech/kronus) · [LinkedIn](https://www.linkedin.com/in/parik-ahlawat/)
