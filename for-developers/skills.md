# Skills

Skills are single-command workflows. Instead of writing a multi-step prompt every time, you invoke a skill with one command and get a complete result.

## How Skills Work

A skill is a markdown file with a system prompt and metadata. When you type `/test-gen src/auth/login.ts`, Kronus loads the skill's prompt, injects your file as context, routes it to the right model tier, and returns a structured result.

Key properties:

- Invoked with a slash command: `/test-gen`, `/dep-check`, `/standup-update`
- Each skill has a defined purpose, a model tier (haiku, sonnet, or opus), and an output format
- Skills can chain together. `/test` runs `/test-gen` followed by `/test-run`
- Skills live as markdown files in `.claude/skills/`. You can create your own

## Built-in Skills

### Development

| Command | What It Does |
|---|---|
| `/test-gen [file]` | Generate unit/integration tests for a file or module |
| `/test-run` | Execute test suites, parse results, triage failures |
| `/test [file]` | Chain: generate tests, then run them |
| `/quick-review` | Lightweight code review for a single file or small diff |
| `/dep-check` | Dependency vulnerability scan (npm audit / pip audit) |
| `/secret-scan` | Scan for hardcoded secrets, API keys, credentials |

### Content and Business

| Command | What It Does |
|---|---|
| `/seo-article [topic]` | SEO-optimized technical blog post |
| `/linkedin-post [topic]` | LinkedIn thought leadership post |
| `/case-study` | Client case study from project notes |
| `/upwork-proposal [job]` | Tailored Upwork cover letter |
| `/cold-outreach [prospect]` | Personalized outreach email or DM |
| `/invoice-gen` | Professional invoice from project/hours data |
| `/lead-qualify [lead]` | Score and qualify an inbound lead |

### Operations

| Command | What It Does |
|---|---|
| `/standup-update` | Generate standup from recent commits and tasks |
| `/daily-briefing` | Morning briefing with git activity and priorities |
| `/project-summary` | Compress recent activity into a summary |
| `/meeting-notes [transcript]` | Extract action items from a meeting transcript |
| `/ci-comment` | Generate a PR comment from CI output |

### Composite Skills (Chains)

These run multiple skills in sequence:

| Command | Chain |
|---|---|
| `/test` | `/test-gen` then `/test-run` |
| `/review` | Full code review pipeline |
| `/audit` | `/secret-scan` + `/dep-check` + security analysis |

## Creating Custom Skills

Skills are markdown files with YAML frontmatter. Drop one into `.claude/skills/` and it's immediately available.

### Minimal Example

Create `.claude/skills/changelog.md`:

```markdown
---
name: changelog
description: Generate a changelog entry from recent commits
model: haiku
---

Read the git log for the last 7 days. Group commits by category
(features, fixes, refactors, docs). Output a markdown changelog
entry with the date as the heading.

Format:
## [date]
### Added
- ...
### Fixed
- ...
### Changed
- ...
```

Now `/changelog` works from any session in that project.

### Frontmatter Fields

```yaml
---
name: my-skill          # Required. The slash command name
description: What it does  # Required. Shown in skill listings
model: sonnet           # haiku | sonnet | opus. Controls cost routing
---
```

The `model` field controls which Claude model runs the skill:

- **haiku**: fast and cheap. Use for extraction, formatting, scanning, simple generation
- **sonnet**: balanced. Use for code implementation, content writing, analysis
- **opus**: expensive. Use only for complex multi-step reasoning. Rarely needed for skills

### Advanced Example: PR Summary

```markdown
---
name: pr-summary
description: Generate a PR description from staged changes
model: sonnet
---

Analyze the current git diff (staged changes). Write a pull request
description with:

1. A one-line title (under 72 characters)
2. A summary section with 2-3 bullet points explaining the change
3. A testing section describing how to verify
4. A list of files changed with brief explanations

Use the project's conventional commit style if one exists.
Output the title and body separately so they can be passed to `gh pr create`.
```

### Project-Level vs Global Skills

Skills can live in two places:

- **Global**: `~/.claude/skills/` (available in all projects)
- **Project**: `.claude/skills/` (available only in that project)

Project-level skills override global skills with the same name. This lets you customize behavior per project without affecting other work.

## Skills vs Agents

| | Skills | Agents |
|---|---|---|
| Execution | One-shot. Run, produce output, done | Multi-turn. Back-and-forth reasoning |
| Complexity | Template-driven, repeatable tasks | Context-dependent, complex tasks |
| Cost | Cheap (usually haiku or sonnet) | More expensive (sonnet or opus) |
| State | Stateless | Can maintain conversation state |
| Examples | Test generation, scanning, formatting | Architecture review, team coordination, planning |

Rule of thumb: if the task has a predictable structure and a clear input/output, it's a skill. If it requires exploration, judgment, or coordination, use an agent.

## Output Format

Skills return markdown by default. This makes them easy to read and pipe into other tools. When a skill chains into another skill or agent, it can return structured JSON instead.

You can see all available skills by running `/help` in any Kronus session.

---

[kronus.tech](https://kronus.tech) · [GitHub](https://github.com/kronus-tech/kronus) · [LinkedIn](https://www.linkedin.com/in/parik-ahlawat/)
