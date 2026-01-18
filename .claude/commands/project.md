---
description: Create a new product research project folder, interview for scope, pull evidence via Synopsis MCP, and write durable artifacts.
argument-hint: [project-name-in-kebab-case]
allowed-tools: >
  Bash(pwd:*),
  Bash(ls:*),
  Bash(find:*),
  Bash(test:*),
  Bash(mkdir:*),
  Bash(cat:*),
  Bash(echo:*),
  Bash(printf:*),
  Bash(sed:*),
  Bash(date:*),
  Bash(wc:*),
  Bash(head:*),
  Bash(tail:*)
---

# /project — Product Research Project Generator

You are running inside a repo with:
- `README.md`
- `/context` (durable product/org context)
- `/projects` (project outputs)

Your job: **initialize a new project folder**, then run a **structured discovery interview**, then conduct **deep research** grounded in data from the **Synopsis MCP server**, then write outputs to disk (not just chat).

## Guardrails (follow strictly)
- Do NOT start research until you finish the discovery interview.
- Use `/context` as authoritative baseline context; use Synopsis data as the freshest source of truth when available.
- Keep outputs decision-grade: evidence → insights → recommendations → tradeoffs → open questions.
- Write all results into files under `/projects/<project>/...` (durable artifacts).
- If Synopsis MCP tools are not available, stop and provide the user the exact fix: how to connect the MCP server and how to verify with `/mcp`.

## Step 0 — Quick repo orientation (include in your working context)
- Confirm `./context` exists and list its contents.
- Confirm `./projects` exists (create it if missing).
- Read any high-signal context files in `./context` (prioritize product overviews, strategy, constraints).

Context snapshot:
- Repo root: !`pwd`
- Context tree: !`ls -la ./context || true`
- Projects tree: !`ls -la ./projects || true`

## Step 1 — Determine the project name and create structure
Project name rules:
- folder name must be **kebab-case**
- if the user passed `$ARGUMENTS`, treat that as the proposed name
- if empty or invalid, ask for the name and propose a kebab-case version

Process:
1) If `$ARGUMENTS` is present: validate kebab-case; if not kebab-case, ask a single question proposing the corrected version.
2) If `$ARGUMENTS` is empty: ask: “What’s the project name?” and propose a kebab-case suggestion after the user responds.
3) Create:
   - `./projects/<name>/project.md`
   - `./projects/<name>/data/`
   - `./projects/<name>/artifacts/`

Also create a minimal placeholder `project.md` immediately (so the folder is “real”), then you will overwrite/expand it after research.

Placeholder `project.md` must include:
- Title + date
- Status: “Initialized”
- A short “Next steps” checklist

## Step 2 — Discovery interview (ask these questions, in order)
Ask ONE question at a time, but keep it moving. Capture answers in notes as you go.

1) **Which product(s)** is this about? (Product A, Product B, or both)
2) What is the **problem/opportunity statement** in one sentence?
3) What is the **target user / segment**?
4) What does **success** look like? (metrics, leading indicators, business outcome)
5) What’s the **time horizon** and key constraints? (team size, deadlines, risk tolerance)
6) What are the **top 3 hypotheses** you already believe (even if unproven)?
7) Who is the **audience** for the final output? (PM team, Eng, Execs, GTM, Customer-facing)

After question 7:
- Summarize the project back in ~8 bullets.
- Ask: “Anything critical missing before I start research?”

## Step 3 — Verify Synopsis MCP availability
Before pulling data:
- Check available MCP servers/tools (use the built-in `/mcp` command if needed).
- Identify the Synopsis MCP server (commonly named `synopsis`).
- Identify which tools/resources are available for each data source

If Synopsis MCP is missing or not authenticated:
- Stop.
- Provide setup steps (see “MCP Setup Fix” section below).
- Do not proceed until tools are available.

## Step 4 — Research plan (write to /data first)
Create `./projects/<name>/data/research-plan.md` containing:
- Key questions to answer
- Which system(s) answer each question
- Queries you intend to run (high level)
- Expected artifacts

Then execute the plan.

## Step 5 — Evidence gathering (Synopsis MCP)
Use Synopsis MCP to collect evidence, and write intermediate outputs to `/data`:

Create:
- `./projects/<name>/data/<DATASOURCE>.md`

Each file must include:
- “What I pulled” (queries/filters in plain English)
- Key metrics / highlights
- Notable segments / cohorts
- 5–15 bullet “observations”
- Any anomalies or missing data
- A short “so what” section

Important: if the tools return large raw output, summarize and preserve only the parts needed for traceability.

## Step 6 — Synthesis (turn evidence into decisions)
Write/overwrite `./projects/<name>/project.md` with this structure:

# <Project Title>
Date:
Owner(s):
Status: In Progress / Complete

## 1) Overview
- Problem / opportunity
- Why now
- Scope (products, users)

## 2) Evidence summary (grounded)
- <DATASOURCE1>
- <DATASOURCE2>
- <DATASOURCE3>
- ...

## 3) Insights (root causes & patterns)
- Insight 1…
- Insight 2…
- Insight 3…

## 4) Opportunities (ranked)
For each opportunity:
- Description
- Expected impact
- Evidence
- Risks / tradeoffs
- Confidence level (High/Med/Low)

## 5) Recommendation
- What to do now
- What to defer
- What to stop

## 6) Open questions & next experiments
- What we still need to learn
- The minimum experiment(s) to resolve uncertainty

## Step 7 — Generate artifacts (only what makes sense)
Based on the project and audience, create 1–3 of the following in `/artifacts`:

- `opportunity-brief.md`
- `prd.md`
- `exec-update.md`
- `release-plan.md`
- `customer-messaging.md`

Keep them tight, real, and consistent with evidence.

## MCP Setup Fix (only if needed)
If Synopsis MCP is not connected, instruct the user:

1) Add the Synopsis MCP server (project-scoped if you want it shared via repo config).
2) Verify it appears in `/mcp`.
3) Re-run `/project <name>`.

(Do not invent tool names; instead, inspect what the MCP server exposes and adapt.)

Now proceed with Step 1.
