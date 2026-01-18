<p>
  <a href="https://getsynopsis.ai">
    <img src="https://getsynopsis.ai/images/logo/logo_purple.svg" alt="Synopsis" width="400">
  </a>
</p>

## What is Synopsis?

[Synopsis](https://getsynopsis.ai) is managed data infrastructure that connects, normalizes, and makes your business data AI-ready—without a data engineering team. It compresses months of traditional data work into days, letting you ask questions in plain English and get answers grounded in real company data.

Synopsis exposes this unified data through an **MCP (Model Context Protocol) server**, which means AI tools like Claude Code can query your company data in real-time during research and analysis tasks.

---

## Purpose of This Repository

This repository provides an **example project structure** for Synopsis customers who want to use Claude Code as a research and synthesis engine.

It demonstrates how to:
- Organize durable context about your products and company
- Run structured research projects powered by Synopsis data
- Produce decision-ready artifacts (PRDs, opportunity briefs, roadmaps)

This is a starting point. Fork it, adapt it, and make it yours.

---

## Prerequisites

**You must be a Synopsis customer** to use the Synopsis MCP server. The MCP connects Claude Code to your company's data sources—without an active Synopsis account, Claude won't have access to the data that powers this workflow.

[Learn more about Synopsis →](https://getsynopsis.ai)

---

## Installation

### 1. Install Claude Code

If you haven't already, install [Claude Code](https://claude.ai/code).

### 2. Add the Synopsis MCP Server

Run the following command to register the Synopsis MCP server with Claude Code:

```bash
claude mcp add --transport http synopsis https://getsynopsis.ai/api/mcp
```

This enables Claude to query your unified data model, consisting of all the data from your connected data sources, directly.

### 3. Clone This Repository

```bash
git clone <this-repo-url>
cd <repo-name>
```

### 4. Customize for Your Role

Open `CLAUDE.md` and tailor the instructions to match your job and workflows.

---

## Customizing CLAUDE.md

The `CLAUDE.md` file contains instructions that guide Claude's behavior in this workspace. **This example is configured for Product Managers**, but you should adapt it to your role.

Consider updating:
- **Key Workflows** — What research patterns matter for your job?
- **Data Sources** — Which Synopsis connectors are most relevant to you?
- **Output Standards** — What artifacts do you need to produce?
- **Operating Principles** — What mental models should Claude apply?

For example:
- **Customer Success Managers** might focus on churn signals and renewal data
- **Engineering Managers** might emphasize sprint cycle times and bug trends
- **Executives** might want high-level dashboards and strategic summaries

The structure is flexible—make it work for how *you* need to think.

---

## Repository Structure

```
/context/           # Durable context about your products and company
/projects/          # Individual research projects
CLAUDE.md           # Instructions for Claude (customize this!)
README.md           # You are here
```

### `/context`

Contains authoritative, slow-changing information that applies across all projects: product overviews, user segments, strategic goals, known constraints.

Claude reads this before starting any project.

### `/projects`

Each research initiative gets its own folder with:
- `project.md` — The canonical research summary
- `/data` — Source material and intermediate outputs
- `/artifacts` — Decision-ready deliverables

---

## Getting Started

Once you've installed the MCP and customized `CLAUDE.md`, start a new research project:

```
/project
```

Claude will guide you through scoping the project, gathering data from Synopsis, and producing actionable outputs.

---

## Questions?

- **Synopsis support**: [getsynopsis.ai](https://getsynopsis.ai)
- **Claude Code documentation**: [claude.ai/code](https://claude.ai/code)
