# How Kronus Works

Kronus has three layers. Think of it like a building with three floors. Each floor does one job, and together they make the most powerful AI available to anyone, not just developers.

---

## Layer 1: Your Devices and Tools

This is where you already live. Your phone, your laptop, your browser. The apps and services you use every day: Gmail, Google Sheets, Slack, Notion, your project management tool, your accounting software, your spreadsheets.

Kronus meets you here. You do not need to learn a new tool or switch to a different screen. You send a message on Telegram from your phone. You open a dashboard in your browser. You record a voice note. You keep using the tools you already know.

**What this means for you:** a professor sends a Telegram message from their phone between classes. A contractor opens the dashboard on their laptop at the job site. A bookkeeper uploads bank statements through a chat window. Nobody opens a terminal. Nobody writes code.

---

## Layer 2: Kronus

This is the middle layer. Kronus sits between you and the AI engine, and it handles three things:

### It connects everything.

When you send a message on Telegram, Kronus routes it to the AI. When the AI needs to check your spreadsheet, Kronus connects to it. When the result is ready, Kronus delivers it back to your Telegram, your email, or your dashboard. You talk to Kronus. Kronus talks to the AI and your tools.

Kronus connects to Gmail, Google Sheets, GitHub, Slack, Linear, Notion, web search, and more. During setup, you tell Kronus which tools you use, and it configures the connections.

### It remembers your work.

Most AI tools forget everything when you close the window. Kronus does not. After every session, it saves what happened: decisions you made, preferences you expressed, project details, client context, document history. Before the next session, it pulls in whatever is relevant.

Day 1, it knows the basics. Week 1, it knows your preferences and patterns. Month 1, it knows why you made specific decisions, what formats you prefer, which clients need what, and how your work has evolved. A professor's Kronus remembers the syllabus, the grading rubric, every assignment feedback pattern, and which students need extra attention.

This memory is automatic. You do not need to tell it to remember. It learns from every interaction.

### It keeps you in control.

When the AI is about to do something sensitive (access a file, send an email, make a change to your data), Kronus pauses and asks for your approval. You get a notification on Telegram with Approve and Deny buttons. Nothing happens without your permission.

You set the boundaries. Kronus enforces them. Full audit trails for every action, so you always know what the AI did and when.

---

## Layer 3: Claude Code

This is the engine. Claude Code is built by Anthropic, and it is the most capable AI available for reasoning, analysis, and building. It can read documents, analyze data, write reports, build applications, generate content, and solve complex problems.

Claude Code is what makes Kronus powerful. When you ask Kronus to grade 120 essays, Claude Code reads every one, applies your rubric, and writes the feedback. When you ask for a cost estimate, Claude Code crunches the numbers. When you ask it to build an inventory tracker, Claude Code writes the application.

You never interact with Claude Code directly (unless you are a developer who wants to). Kronus handles the connection. You send a plain English message. Claude Code does the heavy lifting. You get the result.

---

## How They Work Together

Here is a real example. A shop owner sends a message on Telegram:

> "Compare this week's sales to last week. Flag anything running low. Draft reorder lists for each supplier."

Here is what happens:

1. **Layer 1 (Your devices):** The message arrives through Telegram on the shop owner's phone.
2. **Layer 2 (Kronus):** Kronus receives the message, pulls in relevant memory (the shop's product catalog, supplier list, minimum stock levels from previous sessions), and connects to the sales spreadsheet through the configured tools.
3. **Layer 3 (Claude Code):** Claude Code reads the spreadsheet data, compares the two weeks, identifies low-stock items, and generates supplier-specific reorder lists.
4. **Layer 2 (Kronus):** Kronus formats the result and saves the new context (this week's stock levels, which items were reordered).
5. **Layer 1 (Your devices):** The reorder lists arrive in the shop owner's Telegram chat, ready to forward to each supplier.

The whole thing takes minutes. The shop owner never sees a terminal, a command line, or a line of code.

---

## Everything Stays on Your Machine

Your data, your memory, your configurations: all stored locally on your machine. No Kronus server holds your information.

The only data that leaves your machine is the AI request itself, which goes directly to Anthropic (the company that built Claude Code). This is identical to what happens when you use Claude Code on its own. Kronus adds no additional external connections.

If you disconnect from the internet, your memory and configurations are still there. You just cannot make AI requests until you reconnect.

---

## The Memory Cycle

This is what makes Kronus different from other AI tools:

1. You work with Kronus through any interface (Telegram, dashboard, voice, or terminal)
2. After the session ends, Kronus extracts what it learned: decisions, preferences, project details, results
3. That knowledge is categorized and stored on your machine
4. Before the next session, Kronus identifies what is relevant and brings it in automatically
5. The AI starts the new session already knowing the context from every previous session

This cycle compounds. The more you use Kronus, the better it understands your work.

A bookkeeper's Kronus on day one needs detailed instructions for every client's chart of accounts. By month three, it categorizes transactions automatically based on patterns it has learned, and only asks about the exceptions.

---

## Personalized to Your Profession

During setup, Kronus asks about your profession, your workflow, and your tools. Based on your answers, it generates:

- **Agents**: AI specialists for complex tasks in your field. A grading agent for a professor. A contract review agent for a paralegal. A financial analysis agent for an analyst.
- **Skills**: quick commands for tasks you repeat. Generate an invoice. Draft a report. Categorize transactions. Summarize a document.
- **Tool connections**: links to the specific services you use every day.

Two people on the same team get different setups. A project manager gets status tracking and reporting tools. A developer gets code review and testing tools. Each one is tuned to how that person actually works.

---

## Cost Routing

Not every question needs the most powerful AI model. Simple tasks (formatting, categorization, lookups) use a faster, less expensive model. Complex tasks (analysis, building, multi-step reasoning) use the most capable model. This happens automatically. You save money on simple work without sacrificing quality on hard problems.

---

## Getting Started

Installation takes about 15 minutes for the technical setup. The setup onboarding asks about your profession, your workflow, and your tools. After that, Kronus runs in the background and you use it through whichever interface you prefer: Telegram, dashboard, voice, or terminal.

---

[kronus.tech](https://kronus.tech) · [GitHub](https://github.com/kronus-tech/kronus) · [LinkedIn](https://www.linkedin.com/in/parik-ahlawat/)
