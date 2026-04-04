# The Setup Onboarding

When you install Kronus, it doesn't hand you a generic configuration and wish you luck. It onboards you. About 15 minutes of conversation that shapes everything Kronus generates for you.

This is the first thing that happens after installation, and it's the reason no two Kronus setups are identical.

---

## How It Works

The setup onboarding is a guided conversation. Kronus asks you questions, you answer naturally, and it builds your configuration from what you tell it. No forms. No dropdowns. Just a conversation about how you work.

### What it asks about

**Your projects**: What are you building? What's the tech stack? Monorepo or multiple repos? What stage is each project in?

**Your role**: Are you a frontend developer? Full-stack? DevOps? A PM? A founder doing everything? Your role determines which agents and skills get generated.

**Your tools**: Do you use GitHub or GitLab? Linear or Jira? Slack or Teams? Gmail or Outlook? Kronus connects to the tools you actually use, not the ones it assumes you use.

**Your workflows**: What do you do repeatedly? Code review every PR? Generate invoices monthly? Write proposals weekly? Run security scans before releases? These become skills and agent workflows.

**Your communication style**: How do you prefer to interact? Detailed explanations or concise answers? Do you want to approve every action or trust Kronus to handle routine tasks? This shapes the scope guard configuration.

**Your team**: Who else will use Kronus? What are their roles? What should they have access to? This sets up team routing and approval flows.

---

## What Gets Generated

Based on your answers, Kronus creates:

### Personalized Agents

A frontend developer gets agents tuned for component architecture, design system work, and browser testing. A DevOps engineer gets agents for infrastructure review, deployment pipelines, and monitoring. A PM gets agents for project summarization, stakeholder updates, and timeline tracking.

The agents aren't cosmetically different. They have different system prompts, different tool access, different model routing, and different output formats. An agent built for your domain knows the terminology, patterns, and priorities of your domain.

### Tailored Skills

Skills are single-command workflows. The onboarding identifies which ones matter to you. If you write proposals, you get `/upwork-proposal` configured for your positioning. If you manage dependencies, `/dep-check` is ready. If you never write invoices, `/invoice-gen` stays out of your way.

### MCP Connections

Kronus ships with 9+ MCP server integrations. The onboarding activates the ones you need and configures them for your accounts. GitHub repos get connected. Slack channels get mapped. Linear projects get linked. Only what you use, nothing extra.

### Per-Project Configuration

If you work across multiple codebases, each project gets its own configuration. Different agents, different personas, different memory partitions. Your client project stays separate from your open-source work. Context never bleeds across boundaries.

### Memory Seed

The onboarding itself becomes your first batch of structured memories. Your preferences, your project context, your team dynamics. From the very first real session after the onboarding, Kronus already knows you.

---

## Why This Matters

Every other AI tool ships the same generic experience to every user. A frontend developer at a startup and a DevOps engineer at an enterprise get the same assistant, the same suggestions, the same workflows. The burden of customization falls entirely on the user.

Kronus inverts this. It starts personalized. The setup onboarding ensures that from your first real session, the agents understand your domain, the skills match your workflows, and the connections link to your tools.

And it compounds. The onboarding is the seed. Every session after adds more memory. Your patterns, your decisions, your preferences accumulate. The longer you use Kronus, the sharper it gets. But it starts sharp, not generic.

---

## Re-running and Adjusting

The setup onboarding isn't a one-time lock-in.

- **Re-run the onboarding** anytime your role, projects, or tools change. Kronus regenerates your configuration from scratch
- **Manual adjustments**: every generated config file is readable YAML or Markdown. Edit agents, skills, and settings directly if you prefer
- **Incremental updates**: tell Kronus "I switched from Jira to Linear" in any session and it updates the relevant configuration

---

## Professional Personalization

The setup onboarding doesn't assume you're a developer. It adapts to your profession.

Describe your work as a medical researcher: Kronus generates agents for literature review, data analysis, and paper writing. Describe your work as a financial analyst: you get agents for market analysis, portfolio tracking, and risk modeling. Describe your work as a professor: agents for curriculum design, test generation, and grading.

The onboarding also asks about your tools. What software do you use? What databases? What cloud services? Kronus configures MCP connections and API integrations for your specific ecosystem. A professor's Kronus connects to their LMS. A banker's connects to their financial data feeds. A lawyer's connects to their document management system.

For tools without APIs, Computer Use lets Claude Code interact with them directly on your screen. If your workflow involves a desktop application, Kronus can still work with it.

---

## For Teams

Each team member runs their own setup onboarding. A developer's Kronus looks different from a PM's Kronus, even on the same project. The onboarding captures individual workflows and preferences while the shared project memory keeps everyone aligned on context.

This means onboarding a new team member is a 15-minute onboarding, not a week of documentation reading. Kronus generates their personalized setup and injects the team's shared memory on day one.

---

## Next Steps

- [Quick Start](quickstart.md): what to do after the onboarding
- [Agents](../for-developers/agents.md): deep dive into how agents work
- [Skills](../for-developers/skills.md): the full skill system

---

[kronus.tech](https://kronus.tech) · [GitHub](https://github.com/kronus-tech/kronus) · [LinkedIn](https://www.linkedin.com/in/parik-ahlawat/)
