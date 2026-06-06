# Agentic Coding Practice Scheme

This document preserves the background, strategy, plan, and roadmap for using `Ban` as a practice workshop for agentic coding. It expands the high-level README into a detailed learning scheme: what to build, how to sequence the work, how to compare tools, and how to grow from small scripts into research-grade systems.

## 1. Current Tool Baseline: Codex vs Claude Code

For this scheme, "Cloud Code" is interpreted as "Claude Code" for the main comparison, because Claude Code is the direct coding-agent peer to OpenAI Codex.

Google Cloud Code is a different kind of tool. It is a Google Cloud IDE extension focused on GKE, Cloud Run, Google Cloud workflows, and Gemini Code Assist, so it belongs more naturally in the "cloud deployment" part of the roadmap than in the "general autonomous coding agent" comparison.

### OpenAI Codex

OpenAI Codex is a software-development coding agent that can write, understand, review, debug, and automate code tasks. It can run locally through Codex CLI, inspect, edit, and run code in a selected directory, and support desktop workflows with parallel threads, worktrees, automations, cloud tasks, GitHub review workflows, MCP integrations, and multi-agent orchestration through the OpenAI Agents SDK.

### Claude Code

Claude Code is Anthropic's agentic coding tool. It reads codebases, edits files, runs commands, works across terminal, IDE, desktop, and browser surfaces, supports GitHub Actions through `@claude` mentions, and has an extension model using `CLAUDE.md`, skills, MCP, hooks, subagents, and agent teams.

### Practical Read

Use Codex when the goal is tight integration with ChatGPT and the OpenAI ecosystem, cloud task delegation, GitHub review loops, and OpenAI Agents SDK orchestration.

Use Claude Code when the goal is strong repo-level editing, long-form planning and refactoring, `CLAUDE.md`-driven conventions, subagents, hooks, and agent-team style workflows.

## 2. The Learning Scheme: Three Axes

Think of the AI-building journey as a three-dimensional curriculum.

### Axis A: Product Complexity

This is the visible application surface.

1. Script
2. CLI tool
3. Local desktop app
4. Single-page web app
5. Backend-backed web app
6. Mobile app
7. SaaS MVP
8. Production SaaS
9. AI-native multi-agent platform

### Axis B: Domain Depth

This is the intellectual difficulty.

1. Personal utility
2. Common business workflow
3. Data dashboard
4. Knowledge/RAG system
5. Developer tooling
6. Scientific computing
7. Research replication
8. Mathematical exploration
9. Formal reasoning, theorem proving, and automated discovery

### Axis C: Agentic Complexity

This is how sophisticated the AI-building process becomes.

1. Chat prompt generates code snippet
2. Agent edits one file
3. Agent edits a small repo
4. Agent runs tests and fixes failures
5. Agent uses external tools through MCP
6. Agent opens GitHub PRs
7. Multiple agents: architect, implementer, reviewer, tester
8. Continuous CI/eval loop
9. Research-grade autonomous experimentation system

### Key Principle

Do not increase all three axes at once.

For example, do not start with "mobile SaaS for mathematical research with multi-agent orchestration." Start with a local script for a math calculation, then a desktop visualizer, then a web app, then a collaborative research platform.

## 3. Product-Complexity Ladder: From Simple to SaaS

Scores: Complexity and Dependency are 1-5. First-use time means how quickly the project becomes personally useful. Build time means rough AI-assisted v0.1 time for a focused builder, not production hardening.

| Level | Project type | Example | Scope | Outcome | Why choose it | Complexity | Dependency | First-use time | Build time | Coding/agent approach |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Tiny script | File renamer, CSV cleaner, Markdown formatter | One input, one output | A command you can run locally | Fast feedback, low risk | 1 | 1 | 15-30 min | 1-3 hrs | Single Codex/Claude session; ask for script plus tests |
| 2 | CLI tool | Research notes organizer CLI | Args, config file, local storage | Reusable terminal utility | Teaches packaging and edge cases | 1.5 | 1.5 | 1 hr | 3-6 hrs | Agent edits repo; add pytest/unit tests |
| 3 | Local desktop app | Simple notes app, Pomodoro plus task tracker, local SQLite dashboard | GUI plus local DB | Clickable app on your machine | Good bridge from script to product | 2 | 2 | 2-4 hrs | 1-2 days | Use Tauri/Electron/PySide; agent can scaffold UI |
| 4 | Single-page web app | Habit tracker, flashcard app, decision calculator | Frontend only or local storage | Shareable browser app | Teaches UI state and product polish | 2 | 1.5 | 2-4 hrs | 1-2 days | React/Vite/Next.js; Codex/Claude good for iteration |
| 5 | Backend-backed web app | Personal CRM, recipe manager, job tracker | Auth-light, API, database | Real data app | Introduces full-stack architecture | 3 | 3 | 1 day | 2-5 days | Next.js/FastAPI plus SQLite/Postgres; agent runs tests |
| 6 | Mobile app | Habit app, field checklist, photo journal | Mobile UI plus sync | Usable phone app | Teaches device constraints | 3.5 | 3 | 1-2 days | 4-8 days | Expo/React Native; avoid native modules early |
| 7 | SaaS MVP | Team knowledge base, lightweight CRM, support inbox | Auth, teams, roles, deployment | Public product MVP | Teaches SaaS primitives | 4 | 4 | 3-5 days | 1-3 weeks | Use agent with issue-by-issue PRs; add CI |
| 8 | Production-ish SaaS | Billing, observability, admin console, backups | Multi-tenant app | Sellable service | Real-world engineering discipline | 4.5 | 5 | 1-2 weeks | 3-8 weeks | Codex/Claude in GitHub loop; security review required |
| 9 | AI-native platform | Multi-agent research assistant, automated analyst, code-review SaaS | Agents, evals, queues, audit logs | Differentiated AI product | Deepest learning; combines app plus AI infra | 5 | 5 | 2-4 weeks | 2-4 months | Multi-agent, MCP, evals, traces, CI, human approval |

The best starter sequence is:

1. Tiny script
2. Local desktop app
3. Backend-backed web app
4. SaaS MVP
5. AI-native platform

That sequence gives local automation, GUI experience, full-stack architecture, SaaS primitives, and finally agentic platforms.

## 4. Domain-Depth Ladder: From Common Apps to Math and Research

| Level | Domain | Example project | Scope | Outcome | Why this topic | Complexity | Dependency | First-use time | Build time | Coding perspective |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Personal productivity | Daily planner that converts notes into tasks | Local app, no cloud | Personal workflow tool | Immediate utility | 1 | 1 | Same day | 1 day | Single agent; no external APIs |
| 2 | Common business | Invoice parser plus expense tracker | Upload PDF/image, extract fields, export CSV | Small-business utility | Common pain point | 2.5 | 3 | 1-2 days | 3-7 days | Add OCR/API carefully; validate outputs |
| 3 | Education | Flashcard generator from notes | Paste notes, generate quiz, spaced repetition | Learning app | Good AI plus UI blend | 2.5 | 2 | 1 day | 3-5 days | Prompt templates plus local DB |
| 4 | Knowledge/RAG | Ask questions over your PDFs with citations | Ingest docs, chunk, embed, search | Research assistant | Teaches retrieval and grounding | 3.5 | 4 | 2-3 days | 1-2 weeks | Vector DB, eval questions, citation checks |
| 5 | Developer tooling | PR risk reviewer or flaky-test explainer | Analyze repo, CI logs, diffs | Engineering productivity tool | Great fit for coding agents | 3.5 | 3.5 | 2-4 days | 1-2 weeks | GitHub API, CI integration, agent review |
| 6 | Data science | Forecasting dashboard for sales/usage | ETL, charts, forecasts | Decision dashboard | Teaches reproducible analytics | 3.5 | 3 | 2-5 days | 1-2 weeks | Python, pandas, FastAPI, charts |
| 7 | Scientific computing | Simulation visualizer: epidemics, particles, climate toy model | Numerical model plus visualization | Interactive science app | Moves from CRUD to models | 4 | 3 | 3-7 days | 2-4 weeks | NumPy/SciPy, tests against known cases |
| 8 | Research replication | Reproduce a paper's figure or benchmark | Paper to code to results | Reproducibility artifact | Strong research training | 4.5 | 4 | 1 week | 3-8 weeks | Literature parsing, notebooks, experiment tracking |
| 9 | Mathematical exploration | Conjecture search for sequences, graphs, combinatorics | Generate objects, compute invariants, find patterns | Discovery assistant | Bridges programming and math | 4.5 | 3.5 | 1-2 weeks | 1-2 months | Python/SageMath/SymPy; property-based tests |
| 10 | Formal reasoning | Lean theorem assistant helper | Formalize small theorem, check proof | Machine-checked math artifact | Highest rigor | 5 | 4 | 2-4 weeks | 2-4 months | Lean, proof search, agent with strict verifier |

The jump from level 6 to level 10 is not "more UI." It is more verification. For research and math, the product is not just an app. The product is a reproducible claim.

## 5. Recommended Project Ideas by Horizontal

These broad horizontal areas form the brainstorming map.

### Horizontal 1: Personal Productivity

Starter: local task extractor from Markdown notes.

Mid: desktop life dashboard with tasks, calendar import, and weekly review.

Advanced: AI personal operating system that routes tasks, drafts replies, creates plans, and tracks commitments.

Why choose it: you are the user, so feedback is immediate.

Good outcome: a tool you actually use every day.

AI-building lesson: prompt quality, local storage, UI iteration, human-in-the-loop workflows.

Recommended stack: Python CLI to Tauri/React desktop to Next.js app.

Agent mode: single Codex/Claude session early; repo-level agent later.

### Horizontal 2: Small-Business Operations

Starter: invoice/receipt parser.

Mid: quote/invoice/customer tracker.

Advanced: mini-ERP for leads, invoices, payments, support, and analytics.

Why choose it: common workflows have clear acceptance criteria.

Good outcome: something a freelancer or small team could use.

AI-building lesson: data modeling, forms, permissions, PDF/email integration.

Recommended stack: Next.js, Postgres/Supabase, object storage, PDF parser.

Agent mode: use Codex/Claude to generate schemas, migrations, CRUD pages, and tests. Add GitHub review once money/customer data appears.

### Horizontal 3: Education and Learning

Starter: flashcard generator.

Mid: adaptive quiz app from uploaded notes.

Advanced: AI tutor with curriculum graph, misconception tracking, and spaced repetition.

Why choose it: great bridge between useful app and deeper AI.

Good outcome: a study system with measurable learning loops.

AI-building lesson: content generation, evaluation, personalization, UI clarity.

Recommended stack: Next.js or mobile app with local-first data.

Agent mode: single agent for app; separate content QA agent later.

### Horizontal 4: Knowledge Work / RAG

Starter: "Ask my notes" local search.

Mid: PDF question-answering with citations.

Advanced: team knowledge base with source-grounded answers, permissions, and audit logs.

Why choose it: it teaches the difference between "AI sounds right" and "AI is grounded."

Good outcome: searchable personal or team memory.

AI-building lesson: embeddings, chunking, retrieval, citations, evaluation sets.

Recommended stack: Python/FastAPI, Postgres plus pgvector, Next.js frontend.

Agent mode: use MCP once the system needs to read docs, GitHub issues, Notion, Google Drive, Slack, or browser context. Codex supports MCP in CLI and IDE, and Claude Code supports MCP for external tools and data sources.

### Horizontal 5: Developer Productivity

Starter: log summarizer.

Mid: CI failure explainer.

Advanced: PR risk reviewer that checks tests, migrations, security, and breaking changes.

Why choose it: coding agents are naturally strong here.

Good outcome: a tool that saves engineering time.

AI-building lesson: repo traversal, test execution, GitHub APIs, code review heuristics.

Recommended stack: GitHub Actions, Python/TypeScript, LLM API, local rules file.

Agent mode: excellent Codex/Claude comparison arena. Codex can review GitHub PRs through `@codex review` and start cloud tasks from comments; Claude Code GitHub Actions can respond to `@claude` mentions in issues/PRs and create PRs or implement features.

### Horizontal 6: Data Analysis and Decision Dashboards

Starter: CSV explorer.

Mid: KPI dashboard with filters and charts.

Advanced: forecasting and anomaly detection dashboard with explanations.

Why choose it: very useful, but still bounded.

Good outcome: a data product that turns raw files into decisions.

AI-building lesson: ETL, schema inference, charts, statistics, model validation.

Recommended stack: Python, pandas, DuckDB, Streamlit or Next.js.

Agent mode: ask the agent to generate tests for every transformation. Do not trust generated charts unless the data pipeline is tested.

### Horizontal 7: Scientific Computing

Starter: unit-conversion or equation visualizer.

Mid: simulation visualizer for physical, biological, or economic systems.

Advanced: parameter-sweep platform with experiment tracking.

Why choose it: moves you beyond common apps into model-based software.

Good outcome: interactive model you can inspect, vary, and reproduce.

AI-building lesson: numerical correctness, performance, visualization, scientific assumptions.

Recommended stack: Python, NumPy/SciPy, matplotlib/Plotly, FastAPI, notebooks.

Agent mode: one agent implements; another reviews numerical assumptions; a third generates tests from known analytical cases.

### Horizontal 8: Research Replication

Starter: reproduce one chart from a public dataset.

Mid: reproduce a paper's benchmark table.

Advanced: automated paper-to-replication pipeline.

Why choose it: this is where AI becomes a research accelerator.

Good outcome: a repo with data, code, environment, and a reproducibility report.

AI-building lesson: literature parsing, environment setup, experiment tracking, result comparison.

Recommended stack: Python, notebooks, Docker, DVC or simple artifact folders.

Agent mode: use multi-agent only after you have a strict checklist: paper reader, implementation agent, experiment runner, result auditor.

### Horizontal 9: Mathematical Exploration

Starter: SymPy equation solver or visualizer.

Mid: graph invariant explorer.

Advanced: conjecture generator for combinatorics, number theory, or dynamical systems.

Why choose it: it trains the AI workflow to search, test, falsify, and explain.

Good outcome: a system that proposes patterns and finds counterexamples.

AI-building lesson: symbolic computation, brute force search, property-based testing, proof boundaries.

Recommended stack: Python, SymPy, NetworkX, SageMath where useful.

Agent mode: human must own definitions; agent can generate code, test cases, counterexample searches, and visualizations.

### Horizontal 10: Formal Methods and Theorem Proving

Starter: Lean helper for simple algebraic identities.

Mid: theorem library navigator.

Advanced: conjecture-to-proof assistant for a narrow domain.

Why choose it: it is the deepest rigor path.

Good outcome: machine-checked proofs, not just plausible explanations.

AI-building lesson: formal specification, compiler/verifier feedback, proof search.

Recommended stack: Lean, Python helpers, theorem corpus search.

Agent mode: ideal for iterative repair loops because the verifier gives hard feedback. This is where "agent writes, verifier rejects, agent repairs" becomes a serious workflow.

## 6. A Concrete 12-Project Ladder

This is the cleanest recommended progression.

| Step | Build this | Product complexity | Domain depth | Agent complexity | Main learning |
| --- | --- | --- | --- | --- | --- |
| 1 | Markdown task extractor CLI | 1 | 1 | 1 | Prompt to code to test loop |
| 2 | CSV/data cleaner with tests | 1 | 2 | 2 | Deterministic correctness |
| 3 | Desktop notes/task app | 3 | 1 | 2 | GUI plus local state |
| 4 | Web habit/flashcard app | 4 | 3 | 2 | Frontend product iteration |
| 5 | Backend personal CRM | 5 | 2 | 3 | API plus DB plus auth basics |
| 6 | PDF knowledge assistant | 5 | 4 | 4 | Retrieval, citations, evals |
| 7 | Mobile companion app | 6 | 3 | 4 | Sync plus mobile UX |
| 8 | Team SaaS knowledge base | 7 | 4 | 5 | Multi-user SaaS |
| 9 | CI failure explainer | 5 | 5 | 5 | Developer-tool integration |
| 10 | Scientific simulation dashboard | 5 | 7 | 5 | Numerical modeling |
| 11 | Paper replication workbench | 6 | 8 | 6 | Research reproducibility |
| 12 | Math conjecture explorer | 6 | 9 | 7 | Search, falsification, proof boundary |

This ladder avoids a common mistake: building flashy UI before learning reliability.

The important pattern is:

1. Generate.
2. Run.
3. Test.
4. Inspect diff.
5. Improve instructions.
6. Repeat.

## 7. When to Use Single-Agent vs Multi-Agent

Use single-agent workflows for levels 1-5. Multi-agent structure is unnecessary overhead when the task is small.

Use agent plus reviewer around levels 6-7. Example: one agent implements the RAG pipeline, another reviews hallucination risk and missing tests.

Use multi-agent workflows around levels 8-12, where work naturally separates into roles.

| Role | What it does |
| --- | --- |
| Product/spec agent | Turns idea into acceptance criteria |
| Architect agent | Designs modules, data model, APIs |
| Implementation agent | Writes code |
| Test agent | Creates unit, integration, and eval tests |
| Security/reliability agent | Reviews auth, secrets, data safety, failure modes |
| Documentation agent | Produces README, runbook, usage guide |
| Research auditor | For science/math: checks assumptions, equations, and reproducibility |

Codex has explicit support paths for project guidance, skills, MCP, subagents, and multi-agent orchestration through the Agents SDK. Claude Code has `CLAUDE.md`, skills, MCP, hooks, subagents, and agent teams.

Recommendation: do not begin with multi-agent orchestration. Begin by learning how to write a crisp spec and verify one agent's output. Multi-agent helps only when you already know how to judge each role's work.

## 8. Codex vs Claude Code by Project Type

| Project type | Codex fit | Claude Code fit | My choice |
| --- | --- | --- | --- |
| Tiny scripts / CLIs | Excellent | Excellent | Either |
| Desktop app | Strong, especially with Codex app/worktrees | Strong, especially repo-wide editing | Either |
| Web app / full-stack app | Strong | Strong | Either; compare on same repo |
| GitHub PR review | Strong: `@codex review`, automatic reviews, cloud tasks | Strong: `@claude` GitHub Actions, PR/issue automation | Try both |
| SaaS MVP | Strong if you like Codex Cloud plus GitHub review | Strong if you like `CLAUDE.md`, hooks, subagents | Claude for long refactors; Codex for OpenAI ecosystem |
| GCP/Kubernetes/Cloud Run app | Useful, but not Google-specific | Useful, but not Google-specific | Google Cloud Code plus Gemini can help deployment |
| RAG/AI app | Strong with OpenAI APIs/Agents SDK | Strong with Claude/Anthropic ecosystem | Pick based on target model |
| Multi-agent software pipeline | Strong through OpenAI Agents SDK plus Codex MCP | Strong through Claude Code subagents/agent teams | Codex for programmable orchestration; Claude for integrated repo workflow |
| Scientific computing | Strong for code/tests | Strong for explanation/refactor | Use both; verify with tests |
| Math/formal proof | Useful but must be verifier-driven | Useful but must be verifier-driven | Neither alone; require Lean/SymPy/Sage verifier |

For the learning goal, do not frame it as "which is better?" Frame it as: use the same project twice. Build version A with Codex, version B with Claude Code, then compare:

1. number of prompts needed;
2. quality of first scaffold;
3. correctness after tests;
4. ability to follow project conventions;
5. quality of refactoring;
6. quality of explanations;
7. how often it breaks existing code;
8. how easy it is to review the diff.

## 9. The Best Portfolio Path

Build these five artifacts in order.

### Artifact 1: Local Automation Toolkit

Scope: 3-5 small scripts: CSV cleaner, Markdown task extractor, file organizer, log summarizer.

Outcome: reusable local tools.

Why: fastest way to learn agent prompting and testing.

Tool mode: Codex/Claude CLI.

Complexity: 1/5.

Dependency: 1/5.

### Artifact 2: Desktop Personal Workbench

Scope: local desktop app with notes, tasks, tags, search, and SQLite.

Outcome: daily-use app.

Why: teaches UI, state, packaging, and local-first architecture.

Tool mode: Codex app or Claude Code repo session.

Complexity: 2.5/5.

Dependency: 2/5.

### Artifact 3: Web Knowledge Assistant

Scope: upload PDFs/Markdown, ask questions, return cited answers.

Outcome: useful research assistant.

Why: teaches retrieval, grounding, hallucination control, and evals.

Tool mode: coding agent plus MCP later.

Complexity: 3.5/5.

Dependency: 4/5.

### Artifact 4: SaaS Version of the Knowledge Assistant

Scope: users, teams, auth, billing placeholder, deployment, admin dashboard.

Outcome: SaaS MVP.

Why: teaches real product engineering.

Tool mode: GitHub PR workflow, Codex/Claude review comments, CI.

Complexity: 4.5/5.

Dependency: 5/5.

### Artifact 5: Research/Math Exploration Platform

Scope: import papers or math definitions, run experiments, generate conjectures, search counterexamples, record results.

Outcome: research-grade experimental workbench.

Why: bridge from app-building to scientific exploration.

Tool mode: multi-agent with roles: paper reader, model builder, experiment runner, counterexample finder, proof/verifier assistant.

Complexity: 5/5.

Dependency: 4-5/5.

## 10. One Concrete Project Family That Grows All the Way

A good unifying theme is:

**Personal Research OS**

It can grow incrementally:

1. CLI: organize research notes.
2. Desktop app: browse notes and papers locally.
3. Web app: upload PDFs and ask cited questions.
4. Mobile app: capture ideas, voice notes, photos of whiteboards.
5. SaaS: share projects with collaborators.
6. Agentic system: assign agents to summarize papers, create experiments, run code.
7. Scientific mode: replicate paper figures.
8. Math mode: generate conjectures and test counterexamples.
9. Formal mode: attempt Lean/SymPy/Sage verification for narrow claims.

This is probably the strongest single roadmap because it spans the full ambition: common utility to serious knowledge work to research to mathematics.

## 11. Practical Rule for Choosing Each Next Project

Choose the next project only if it adds one new hard thing.

| Current skill | Add only one new challenge |
| --- | --- |
| Script works | Add packaging |
| CLI works | Add GUI |
| GUI works | Add database |
| Database works | Add backend API |
| Backend works | Add auth |
| Auth works | Add deployment |
| Deployment works | Add team/multi-tenant |
| SaaS works | Add AI retrieval |
| Retrieval works | Add evals |
| Evals work | Add agents |
| Agents work | Add research experiments |
| Experiments work | Add formal verification |

Bad sequence:

"Build a multi-tenant mobile SaaS with billing, RAG, agents, scientific simulation, and theorem proving."

That is too many new failure modes at once.

## 12. Recommended Starting Point

Start with:

**Project 1: Research Notes CLI**

Scope: a CLI that scans a folder of Markdown files and extracts tasks, tags, concepts, and links.

Outcome: a clean `research-index.json` plus a human-readable dashboard.

Why: it is small, useful, and naturally grows into the larger Personal Research OS.

Complexity: 1.5/5.

Dependency: 1/5.

First-use time: same day.

Build time: 3-6 hours.

Stack: Python or TypeScript.

Agent mode: single Codex or Claude Code session.

Acceptance criteria:

- parses files;
- preserves source links;
- handles malformed Markdown;
- includes tests;
- runs with one command.

Then grow it into:

1. desktop viewer;
2. web app;
3. PDF ingestion;
4. citation-based Q&A;
5. collaborative SaaS;
6. research replication assistant;
7. math conjecture explorer.

This gives a coherent path from "simple app" to "deep research system" without constantly restarting.

## Core Loop

The practical loop for this repo is:

1. Pick the next project.
2. Define one new hard thing.
3. Write clear acceptance criteria.
4. Use an agent to implement.
5. Run tests and inspect behavior.
6. Review the diff as a human craftsperson.
7. Capture lessons learned.
8. Use those lessons to sharpen the next project.

Ban should become a record of practice, not just a pile of generated code.
