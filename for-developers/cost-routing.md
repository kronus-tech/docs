# Cost Routing

Not every task needs the most powerful model. Kronus routes tasks to the cheapest model that handles them well, so your Claude Code subscription goes further.

## How It Works

Claude Code supports multiple model tiers. Each Kronus agent and skill has a model tier defined in its configuration. When you invoke a skill or agent, Kronus routes the task to the appropriate model automatically.

| Tier | Model | Best For | Relative Cost |
|---|---|---|---|
| **Fast** | claude-haiku-4-5 | Extraction, formatting, scanning | Lowest |
| **Balanced** | claude-sonnet-4-6 | Implementation, review, content, analysis | Medium |
| **Powerful** | claude-opus-4-6 | Orchestration, planning, complex reasoning | Highest |

You don't configure this per-task. It happens based on the skill or agent you're using.

## What Routes Where

### Haiku (fast, cheap)

Tasks with predictable structure and simple transformations:

- Text extraction and formatting (meeting notes, CI comments, standup updates)
- Pattern matching and scanning (secret scan, dependency check)
- Lead qualification scoring
- Invoice generation
- Project summaries from git log
- Simple content formatting

Example: `/standup-update` reads your recent git log and formats it into a standup. That's extraction and formatting. Haiku handles it in seconds for minimal cost.

### Sonnet (balanced)

Tasks that require understanding code, generating content, or making judgments:

- Code implementation and review
- Test generation and execution
- Content writing (articles, posts, proposals)
- Architecture analysis
- Security auditing
- Profile optimization

Example: `/test-gen src/auth/login.ts` needs to understand your auth implementation, identify edge cases, and generate valid test code. Sonnet has the code comprehension for this.

### Opus (powerful, use sparingly)

Tasks that require multi-step reasoning across many files or coordinating multiple agents:

- Task orchestration and planning (planner agent)
- Agent team coordination (team-lead agent)
- Complex multi-step reasoning across large codebases
- Breaking down ambiguous problems into concrete steps

Example: "Refactor the payment system to support multiple currencies" requires the planner to analyze the existing codebase, identify all affected files, create a sequenced plan, and coordinate multiple agents. That's Opus territory.

Opus is never used for formatting, extraction, or simple generation. That would be burning money.

## Routing in Practice

### Skill Routing

Every skill defines its model in the frontmatter:

```markdown
---
name: dep-check
description: Dependency vulnerability scan
model: haiku
---
```

```markdown
---
name: test-gen
description: Generate tests for a file
model: sonnet
---
```

When you run `/dep-check`, it uses Haiku. When you run `/test-gen`, it uses Sonnet. No configuration needed.

### Agent Routing

Agents also define their model tier:

```markdown
---
name: code-reviewer
description: PR analysis, quality and security review
model: sonnet
---
```

```markdown
---
name: planner
description: Task orchestration and parallel planning
model: opus
---
```

### Composite Command Routing

Composite commands chain multiple skills. Each skill in the chain uses its own model tier:

```
/audit runs:
  1. /secret-scan    -> haiku  (pattern matching)
  2. /dep-check      -> haiku  (scanning)
  3. security review -> sonnet (analysis and judgment)
```

The cheap parts run on the cheap model. Only the analysis step uses the more expensive one.

## Why This Matters

Without cost routing, every task uses whatever model you have selected. A 10-second formatting task consumes the same resources as a complex architecture review. That burns through your Claude Code subscription faster than necessary.

With routing:
- A standup update costs almost nothing (Haiku, a few seconds)
- A code review costs a moderate amount (Sonnet, a couple minutes)
- Only genuinely complex orchestration uses the expensive model (Opus)

Over a month, this means your subscription handles significantly more work. The difference is especially noticeable if you run multiple agents and skills throughout the day.

## Customizing Routing

### Override a Skill's Model

Edit the skill's frontmatter:

```markdown
---
name: standup-update
model: sonnet    # upgraded from haiku for more detailed output
---
```

### Override an Agent's Model

Same approach. Edit the agent's frontmatter `model` field.

### Per-Session Override

Use the `/effort` command to adjust the model effort level for the current session. This doesn't change the model tier, but controls how much reasoning the model applies within its tier.

### Creating Cost-Efficient Custom Skills

When building custom skills, choose the cheapest model that produces acceptable output:

```markdown
---
name: changelog
description: Generate changelog from git log
model: haiku          # extraction + formatting = haiku
---
```

```markdown
---
name: api-design
description: Design a REST API from requirements
model: sonnet         # needs code generation = sonnet
---
```

```markdown
---
name: system-architect
description: Full system architecture analysis
model: opus           # multi-file reasoning = opus (rare)
---
```

Most custom skills should use haiku or sonnet. If you find yourself setting opus on a skill, consider whether it should be an agent instead.

## Viewing Usage

The dashboard tracks AI usage per project and per session:

- Which model was used for each task
- Token consumption per session
- Cost breakdown by project
- Monthly usage trends
- Which skills and agents consume the most resources

Use this data to identify opportunities. If a sonnet-tier skill could work with haiku, downgrade it. If an agent is running on opus but only doing simple analysis, switch it to sonnet.

---

[kronus.tech](https://kronus.tech) · [GitHub](https://github.com/kronus-tech/kronus) · [LinkedIn](https://www.linkedin.com/in/parik-ahlawat/)
