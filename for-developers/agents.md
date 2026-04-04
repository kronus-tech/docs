# Agents

Agents are specialized AI assistants that handle specific types of work. Instead of one generic AI trying to do everything, Kronus routes each task to the agent best suited for it.

## How Agents Work

When you give Kronus a task, it analyzes what kind of work is involved and dispatches the right agent. Each agent has:

- **A specific domain.** Frontend development, security auditing, proposal writing. Each agent is tuned for its domain.
- **A system prompt.** Instructions that shape how the agent approaches problems, what it prioritizes, and how it communicates.
- **Access to relevant tools.** MCP servers, file access, command execution. Each agent gets the tools it needs, not all tools.
- **A cost tier.** Simple tasks use cheaper, faster models. Complex tasks use more capable models. This happens automatically based on the agent's role and the task complexity.

## Your Agents Are Personalized

This is a key difference from other AI tools. Kronus does not ship a fixed set of generic agents.

During the 15-minute setup onboarding, Kronus asks about your role, tech stack, workflow, and team structure. It then generates agents tailored to your answers. A React developer gets different agents than a DevOps engineer. An agency owner gets different agents than a solo freelancer.

While the examples below show development-focused agents, the setup onboarding generates agents for any profession. A medical researcher gets a literature-review agent. A financial analyst gets a market-analysis agent. A professor gets a curriculum-builder agent. A lawyer gets a contract-review agent. The agent system adapts to your domain.

The result: agents that know your stack from the start and are organized around the way you actually work.

You can view, modify, and create agents in your `.claude/agents/` directory. Each agent is a markdown file. No special tooling required to customize them.

## Agent Examples

Your set will differ based on your setup onboarding, but here are representative examples.

### Development Agents

**frontend-dev.** React, Next.js, Tailwind, component architecture. Knows your component patterns, styling conventions, and state management approach. Handles UI implementation, component refactoring, and frontend debugging.

**backend-infra.** APIs, databases, Docker, Terraform, infrastructure. Handles endpoint implementation, database schema changes, container configuration, and infrastructure provisioning.

**ai-engineer.** RAG pipelines, prompt engineering, model selection, evaluation. Handles AI feature implementation, prompt optimization, and model integration work.

### Review and Quality Agents

**code-reviewer.** Analyzes pull requests for code quality, performance issues, security concerns, and architectural consistency. References your project's established patterns when reviewing.

**security-auditor.** Static analysis, dependency vulnerability scanning, OWASP checks. Finds security issues before they reach production.

**fuzzing-agent.** Edge cases, boundary conditions, adversarial inputs. Tests the paths that developers typically miss: empty strings, negative numbers, Unicode edge cases, concurrent access patterns.

### Business and Content Agents

**proposal-writer.** Generates proposals, statements of work, and RFP responses based on your past projects, pricing, and client context.

**memory-retriever.** Queries your memory system for past decisions, project context, and historical patterns. Useful when you need to remember why something was built a certain way.

### Orchestration Agents

**planner.** Breaks complex tasks into steps, assigns each step to the right agent, manages dependencies between steps. This is the agent that coordinates multi-agent work.

**team-lead.** Coordinates multiple agents working simultaneously in swarm mode. Manages parallel execution, merges results, resolves conflicts between agent outputs.

## Teams and Swarms

Agents work together on complex tasks. When a task requires multiple types of expertise, the planner agent breaks it into subtasks and dispatches them to specialized agents.

**Example: comprehensive code review.** You ask Kronus to review a large PR. The planner dispatches three agents in parallel:
- code-reviewer examines logic, readability, and architecture
- security-auditor checks for vulnerabilities and dependency issues
- fuzzing-agent identifies edge cases the tests don't cover

All three run simultaneously. Results are merged into a single review with categorized findings.

**Example: feature implementation.** You describe a feature. The planner:
1. Breaks it into frontend and backend tasks
2. Dispatches frontend-dev and backend-infra in parallel
3. Runs code-reviewer on the output
4. Runs test generation on the reviewed code

Each agent focuses on what it knows. The planner handles coordination.

## Cost Routing

Different agents run on different model tiers based on task complexity:

- **Fast, inexpensive models.** Text extraction, formatting, pattern matching, simple scanning. Tasks where speed matters more than depth.
- **Balanced models.** Code implementation, review, content writing, security analysis. The default for most development work.
- **Most capable models.** Task orchestration, multi-file reasoning, complex planning. Used only when the task genuinely requires it.

This routing happens automatically. You do not need to configure which model each agent uses. Kronus selects based on the agent's role and the specific task.

The result: you pay less for simple tasks without sacrificing quality on complex ones.

## Creating Custom Agents

You can create agents beyond what the setup onboarding generates. Add a markdown file to `.claude/agents/` with this structure:

```markdown
---
name: agent-name
description: What this agent does
model: sonnet
tools: [github, filesystem]
---

# System Prompt

Instructions for the agent. What it specializes in, how it should approach problems, what it should prioritize.
```

The frontmatter defines metadata (name, description, model tier, available tools). The body is the system prompt that shapes the agent's behavior.

### Tips for Good Custom Agents

- **Be specific about the domain.** "Reviews Python code for data pipeline projects" is better than "reviews code."
- **Include your conventions.** If your team uses specific patterns, mention them in the system prompt.
- **Set the right model tier.** Use fast models for simple tasks, balanced for implementation, capable for complex reasoning.
- **Limit tool access.** Give the agent only the tools it needs. A code reviewer doesn't need Slack access. A proposal writer doesn't need filesystem access.

### Project-Level Agents

Agents in a project's `.claude/agents/` directory take priority over global agents with the same name. This lets you customize agent behavior per project without changing your global configuration.

A client project might have a stricter code-reviewer. An open-source project might have an agent tuned for community contribution guidelines. Each project gets the agents it needs.

## Skills vs Agents

Kronus also has skills: quick, single-command workflows for common tasks. The difference:

- **Skills** are fast, focused, and cheap. `/test`, `/review`, `/audit`, `/invoice`. One command, one output.
- **Agents** handle complex, multi-step work. Architecture analysis, comprehensive code review, feature planning. They reason, iterate, and coordinate.

Use skills for quick workflows. Use agents (or teams of agents) when the task requires depth.

---

[kronus.tech](https://kronus.tech) · [GitHub](https://github.com/kronus-tech/kronus) · [LinkedIn](https://www.linkedin.com/in/parik-ahlawat/)
