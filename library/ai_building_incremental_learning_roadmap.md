# Incremental AI-Building Roadmap: From Simple Apps to Research and Mathematics

**Generated:** June 6, 2026  
**Purpose:** A structured brainstorming map for learning how to use AI coding agents, such as OpenAI Codex and Claude Code, to build increasingly complex software systems: from small local utilities, to desktop and mobile apps, to SaaS products, and eventually to scientific and mathematical exploration systems.

---

## 1. Executive Summary

The core idea is to learn AI-assisted application building along three independent axes:

1. **Product complexity**: script -> CLI -> desktop app -> web app -> mobile app -> SaaS -> AI-native platform.
2. **Domain depth**: personal utility -> common business apps -> data tools -> knowledge systems -> developer tooling -> scientific computing -> research replication -> mathematical exploration -> formal reasoning.
3. **Agentic complexity**: one prompt -> one-file edits -> repo-level coding agent -> tests and self-repair -> MCP/tool use -> GitHub PR workflows -> multi-agent systems -> continuous evaluation -> research-grade autonomous experimentation.

The safest learning rule is:

> Increase only one axis at a time.

For example, do **not** begin with a multi-tenant mobile SaaS that uses RAG, agents, billing, research replication, and theorem proving. Instead, start with a small local tool that is useful immediately, then turn it into a desktop app, then into a backend-backed web app, then into a SaaS system, then into a research or math platform.

The best unifying long-term project theme is:

> **Personal Research OS**: a system that starts as a local research-note organizer and gradually evolves into a PDF knowledge assistant, collaborative SaaS, research replication workbench, mathematical conjecture explorer, and formal reasoning assistant.

---

## 2. Tool Clarification: Codex, Claude Code, and Google Cloud Code

In the earlier discussion, "Cloud Code" was interpreted primarily as **Claude Code**, because Claude Code is the direct peer to OpenAI Codex as an agentic coding tool.

There is also **Google Cloud Code**, which is different. Google Cloud Code is an IDE extension and cloud development toolchain focused on Google Cloud workflows such as Kubernetes, Cloud Run, GKE, and cloud deployment. It is useful for cloud deployment, but it is not the same category as a general-purpose autonomous coding agent.

### Practical interpretation

| Name | Category | Best use |
|---|---|---|
| OpenAI Codex | AI coding agent | Building, editing, reviewing, debugging, and automating code tasks across local, cloud, and GitHub workflows |
| Claude Code | AI coding agent | Repo-level coding, refactoring, terminal-based implementation, GitHub Actions integration, convention-driven development |
| Google Cloud Code | Cloud IDE/deployment extension | Google Cloud, GKE, Cloud Run, Kubernetes, and deployment-oriented workflows |

### Source links to verify current details

- OpenAI Codex documentation: https://developers.openai.com/codex
- Codex CLI documentation: https://developers.openai.com/codex/cli
- Codex GitHub integration: https://developers.openai.com/codex/integrations/github
- Codex MCP documentation: https://developers.openai.com/codex/mcp
- Anthropic Claude Code documentation: https://code.claude.com/docs/en/overview
- Google Cloud Code documentation: https://cloud.google.com/code/docs

Because these products change quickly, verify official documentation before making a tooling decision.

---

## 3. The Three-Axis Learning Model

Think of the roadmap as a three-dimensional curriculum.

### Axis A: Product Complexity

This is the visible product surface.

| Level | Product form | What changes |
|---:|---|---|
| 1 | Script | One command, one input, one output |
| 2 | CLI tool | Reusable command-line interface with arguments and configuration |
| 3 | Local desktop app | Clickable UI, local database, packaged application |
| 4 | Single-page web app | Browser UI, local or frontend-only state |
| 5 | Backend-backed web app | API, database, authentication, server-side logic |
| 6 | Mobile app | Device UX, mobile constraints, push/sync patterns |
| 7 | SaaS MVP | Users, teams, hosted deployment, basic roles, basic operations |
| 8 | Production SaaS | Billing, observability, security, backups, admin tools, reliability |
| 9 | AI-native platform | Agents, evaluations, queues, audit logs, human approval loops |

### Axis B: Domain Depth

This is the intellectual or subject-matter difficulty.

| Level | Domain | What changes |
|---:|---|---|
| 1 | Personal utility | You are the user; fast feedback |
| 2 | Common business workflow | Clear requirements, forms, records, exports |
| 3 | Data dashboard | Data ingestion, transformations, visual decisions |
| 4 | Knowledge/RAG system | Retrieval, citations, grounding, hallucination control |
| 5 | Developer tooling | Repos, logs, CI, diffs, pull requests |
| 6 | Scientific computing | Models, numerical methods, assumptions, validation |
| 7 | Research replication | Papers, datasets, experiment reproduction, benchmarks |
| 8 | Mathematical exploration | Search, conjectures, counterexamples, symbolic computation |
| 9 | Formal reasoning | Machine-checked proofs, theorem provers, verifiers |

### Axis C: Agentic Complexity

This is how sophisticated your AI-assisted coding process becomes.

| Level | Agentic pattern | What changes |
|---:|---|---|
| 1 | Chat prompt | Ask for a code snippet or small function |
| 2 | One-file edit | Agent modifies a single file |
| 3 | Small repo edit | Agent edits a small project with multiple files |
| 4 | Test-driven repair | Agent runs tests and fixes failures |
| 5 | Tool/MCP use | Agent connects to external files, APIs, docs, or tools |
| 6 | GitHub workflow | Agent reviews PRs, comments, opens patches, responds to issues |
| 7 | Role-based multi-agent | Architect, implementer, reviewer, tester, doc writer |
| 8 | Continuous eval loop | Automated tests, model evals, regression checks, CI gates |
| 9 | Research-grade autonomous system | Experiment generation, execution, logging, auditing, replication |

### Key rule

Avoid increasing all three axes at once. A good move adds exactly one new challenge.

Example of a good progression:

1. Local script for research notes.
2. Desktop app for browsing those notes.
3. Web app with login and database.
4. PDF ingestion and citation-based question answering.
5. Team SaaS knowledge base.
6. Research-replication assistant.
7. Mathematical conjecture explorer.

---

## 4. Product-Complexity Ladder: From Script to AI-Native Platform

Scoring:

- **Complexity**: 1 = very easy, 5 = very hard.
- **Dependency**: 1 = mostly self-contained, 5 = many external services and moving parts.
- **First-use time**: how quickly you can get something personally useful.
- **Build time**: rough AI-assisted v0.1 time for a focused builder, not production hardening.

| Level | Project type | Example | Scope | Outcome | Why choose it | Complexity | Dependency | First-use time | Build time | Coding/agent approach |
|---:|---|---|---|---|---|---:|---:|---|---|---|
| 1 | Tiny script | File renamer, CSV cleaner, Markdown formatter | One input, one output | A command you can run locally | Fast feedback, low risk | 1 | 1 | 15-30 min | 1-3 hrs | Single Codex/Claude session; ask for script plus tests |
| 2 | CLI tool | Research notes organizer CLI | Args, config file, local storage | Reusable terminal utility | Teaches packaging and edge cases | 1.5 | 1.5 | 1 hr | 3-6 hrs | Agent edits repo; add pytest or unit tests |
| 3 | Local desktop app | Notes app, Pomodoro + task tracker, local SQLite dashboard | GUI plus local DB | Clickable app on your machine | Good bridge from script to product | 2 | 2 | 2-4 hrs | 1-2 days | Use Tauri, Electron, PySide, or similar; agent scaffolds UI |
| 4 | Single-page web app | Habit tracker, flashcard app, decision calculator | Frontend only or local storage | Shareable browser app | Teaches UI state and product polish | 2 | 1.5 | 2-4 hrs | 1-2 days | React/Vite/Next.js; fast iteration with coding agent |
| 5 | Backend-backed web app | Personal CRM, recipe manager, job tracker | API, database, basic auth | Real data app | Introduces full-stack architecture | 3 | 3 | 1 day | 2-5 days | Next.js/FastAPI plus SQLite/Postgres; agent runs tests |
| 6 | Mobile app | Habit app, field checklist, photo journal | Mobile UI plus sync | Usable phone app | Teaches device constraints | 3.5 | 3 | 1-2 days | 4-8 days | Expo/React Native; avoid native modules early |
| 7 | SaaS MVP | Team knowledge base, lightweight CRM, support inbox | Auth, teams, roles, deployment | Public product MVP | Teaches SaaS primitives | 4 | 4 | 3-5 days | 1-3 weeks | Use agent with issue-by-issue PRs; add CI |
| 8 | Production-ish SaaS | Billing, observability, admin console, backups | Multi-tenant app | Sellable service | Real-world engineering discipline | 4.5 | 5 | 1-2 weeks | 3-8 weeks | Codex/Claude in GitHub loop; security review required |
| 9 | AI-native platform | Multi-agent research assistant, automated analyst, code-review SaaS | Agents, evals, queues, audit logs | Differentiated AI product | Deepest learning; combines app plus AI infrastructure | 5 | 5 | 2-4 weeks | 2-4 months | Multi-agent, MCP, evals, traces, CI, human approval |

Recommended product path:

> 1 -> 3 -> 5 -> 7 -> 9

This gives you local automation, GUI, full stack, SaaS, and finally agentic platform experience without forcing you to complete every intermediate variation.

---

## 5. Domain-Depth Ladder: From Common Apps to Research and Mathematics

| Level | Domain | Example project | Scope | Outcome | Why this topic | Complexity | Dependency | First-use time | Build time | Coding perspective |
|---:|---|---|---|---|---|---:|---:|---|---|---|
| 1 | Personal productivity | Daily planner that converts notes into tasks | Local app, no cloud | Personal workflow tool | Immediate utility | 1 | 1 | Same day | 1 day | Single agent; no external APIs |
| 2 | Common business | Invoice parser + expense tracker | Upload PDF/image, extract fields, export CSV | Small-business utility | Common pain point | 2.5 | 3 | 1-2 days | 3-7 days | Add OCR/API carefully; validate outputs |
| 3 | Education | Flashcard generator from notes | Paste notes, generate quiz, spaced repetition | Learning app | Good AI + UI blend | 2.5 | 2 | 1 day | 3-5 days | Prompt templates plus local DB |
| 4 | Knowledge/RAG | Ask questions over PDFs with citations | Ingest docs, chunk, embed, search | Research assistant | Teaches retrieval and grounding | 3.5 | 4 | 2-3 days | 1-2 weeks | Vector DB, eval questions, citation checks |
| 5 | Developer tooling | PR risk reviewer or flaky-test explainer | Analyze repo, CI logs, diffs | Engineering productivity tool | Great fit for coding agents | 3.5 | 3.5 | 2-4 days | 1-2 weeks | GitHub API, CI integration, agent review |
| 6 | Data science | Forecasting dashboard for sales/usage | ETL, charts, forecasts | Decision dashboard | Teaches reproducible analytics | 3.5 | 3 | 2-5 days | 1-2 weeks | Python, pandas, FastAPI, charts |
| 7 | Scientific computing | Simulation visualizer: epidemics, particles, climate toy model | Numerical model plus visualization | Interactive science app | Moves from CRUD to models | 4 | 3 | 3-7 days | 2-4 weeks | NumPy/SciPy, tests against known cases |
| 8 | Research replication | Reproduce a paper's figure or benchmark | Paper -> code -> results | Reproducibility artifact | Strong research training | 4.5 | 4 | 1 week | 3-8 weeks | Literature parsing, notebooks, experiment tracking |
| 9 | Mathematical exploration | Conjecture search for sequences, graphs, combinatorics | Generate objects, compute invariants, find patterns | Discovery assistant | Bridges programming and math | 4.5 | 3.5 | 1-2 weeks | 1-2 months | Python/SageMath/SymPy; property-based tests |
| 10 | Formal reasoning | Lean theorem assistant helper | Formalize small theorem, check proof | Machine-checked math artifact | Highest rigor | 5 | 4 | 2-4 weeks | 2-4 months | Lean, proof search, agent with strict verifier |

The jump from common software to mathematics is not primarily about adding more UI. It is about adding stronger verification.

For research and mathematics, the product is not just an application. The product is a reproducible claim.

---

## 6. Horizontal Project Areas

This section lists broad horizontal areas you can use to organize project ideas.

---

### Horizontal 1: Personal Productivity

**Starter idea:** Local task extractor from Markdown notes.  
**Mid-level idea:** Desktop life dashboard with tasks, calendar import, weekly review, and simple analytics.  
**Advanced idea:** AI personal operating system that routes tasks, drafts replies, creates plans, tracks commitments, and reminds you of unresolved obligations.

**Why choose it:** You are the user, so feedback is immediate. You do not need to interview customers or guess requirements.

**Good outcome:** A tool you actually use every day.

**AI-building lessons:**

- Prompt quality.
- Local storage.
- UI iteration.
- Human-in-the-loop workflows.
- Simple automation before complex orchestration.

**Recommended stack progression:**

1. Python CLI.
2. SQLite storage.
3. Tauri/React or Electron desktop app.
4. Optional Next.js web app.

**Agent mode:**

- Start with a single Codex or Claude Code session.
- Add repo-level editing once the tool has multiple files.
- Add a reviewer agent only when data loss or synchronization risks appear.

---

### Horizontal 2: Small-Business Operations

**Starter idea:** Invoice or receipt parser.  
**Mid-level idea:** Quote, invoice, customer, and payment tracker.  
**Advanced idea:** Mini-ERP for leads, invoices, payments, support tickets, inventory, and analytics.

**Why choose it:** Business workflows have clear acceptance criteria: create record, update record, export report, send invoice, track payment.

**Good outcome:** A tool a freelancer or small team could use.

**AI-building lessons:**

- Data modeling.
- Forms and validation.
- Permissions.
- PDF/email integration.
- Import/export reliability.

**Recommended stack:**

- Next.js or Remix for full stack.
- Postgres or Supabase for database and auth.
- Object storage for PDFs/images.
- Background jobs for parsing.

**Agent mode:**

- Use Codex/Claude to generate schemas, migrations, CRUD pages, and tests.
- Add GitHub review once customer, payment, or sensitive business data appears.

---

### Horizontal 3: Education and Learning

**Starter idea:** Flashcard generator from notes.  
**Mid-level idea:** Adaptive quiz app from uploaded notes.  
**Advanced idea:** AI tutor with curriculum graph, misconception tracking, spaced repetition, and personal study plans.

**Why choose it:** This is a strong bridge between useful apps and deeper AI behavior.

**Good outcome:** A study system with measurable learning loops.

**AI-building lessons:**

- Content generation.
- Evaluation.
- Personalization.
- Spaced repetition.
- UI clarity.
- Avoiding confident wrong explanations.

**Recommended stack:**

- Next.js web app or Expo mobile app.
- Local-first storage early.
- Postgres later if multi-user.
- LLM prompt templates and answer-quality checks.

**Agent mode:**

- Single coding agent for app implementation.
- Separate content QA agent later to review generated questions and explanations.

---

### Horizontal 4: Knowledge Work / RAG

**Starter idea:** "Ask my notes" local search.  
**Mid-level idea:** PDF question-answering with citations.  
**Advanced idea:** Team knowledge base with source-grounded answers, permissions, audit logs, and feedback loops.

**Why choose it:** It teaches the difference between AI that sounds right and AI that is grounded in sources.

**Good outcome:** Searchable personal or team memory with cited answers.

**AI-building lessons:**

- Embeddings.
- Chunking.
- Retrieval.
- Citations.
- Hallucination control.
- Evaluation sets.
- Permission-aware retrieval.

**Recommended stack:**

- Python or TypeScript backend.
- FastAPI or Next.js.
- Postgres plus pgvector or a dedicated vector database.
- Document parser.
- Evaluation questions with known expected sources.

**Agent mode:**

- Start with single-agent coding.
- Add MCP/tool integrations when the system needs to read docs, GitHub issues, Notion, Google Drive, Slack, local files, or browser context.
- Add a separate retrieval-evaluation agent when hallucination risk matters.

---

### Horizontal 5: Developer Productivity

**Starter idea:** Log summarizer.  
**Mid-level idea:** CI failure explainer.  
**Advanced idea:** PR risk reviewer that checks tests, migrations, security, dependency changes, and breaking changes.

**Why choose it:** Coding agents are naturally strong at developer tooling because they can read code, logs, diffs, and tests.

**Good outcome:** A tool that saves engineering time.

**AI-building lessons:**

- Repo traversal.
- Test execution.
- GitHub APIs.
- Code review heuristics.
- CI integration.
- Structured comments and actionable recommendations.

**Recommended stack:**

- GitHub Actions.
- Python or TypeScript.
- LLM API.
- Local rules file for repo-specific conventions.
- Optional database for historical failures.

**Agent mode:**

- Excellent comparison arena for Codex vs Claude Code.
- Use the same repository and assign the same issue to both tools.
- Compare prompt count, diff quality, test pass rate, and reviewability.

---

### Horizontal 6: Data Analysis and Decision Dashboards

**Starter idea:** CSV explorer.  
**Mid-level idea:** KPI dashboard with filters and charts.  
**Advanced idea:** Forecasting and anomaly detection dashboard with explanations.

**Why choose it:** Very useful, bounded, and measurable.

**Good outcome:** A data product that turns raw files into decisions.

**AI-building lessons:**

- ETL.
- Schema inference.
- Data validation.
- Chart design.
- Forecasting.
- Statistical sanity checks.

**Recommended stack:**

- Python.
- pandas.
- DuckDB.
- Streamlit for fastest local dashboard or Next.js for productized dashboard.
- matplotlib/Plotly for charts.

**Agent mode:**

- Ask the agent to generate tests for every transformation.
- Do not trust generated charts unless the data pipeline is tested.
- Add a data-auditor agent later to check outliers, missing values, and leakage.

---

### Horizontal 7: Scientific Computing

**Starter idea:** Unit-conversion or equation visualizer.  
**Mid-level idea:** Simulation visualizer for physical, biological, or economic systems.  
**Advanced idea:** Parameter-sweep platform with experiment tracking and reproducibility reports.

**Why choose it:** This moves you beyond CRUD and into model-based software.

**Good outcome:** Interactive model you can inspect, vary, reproduce, and explain.

**AI-building lessons:**

- Numerical correctness.
- Performance.
- Visualization.
- Scientific assumptions.
- Validation against known cases.

**Recommended stack:**

- Python.
- NumPy/SciPy.
- matplotlib/Plotly.
- FastAPI.
- Jupyter notebooks.
- Optional Docker for reproducibility.

**Agent mode:**

- One agent implements the model.
- Another reviews numerical assumptions.
- A third generates tests from known analytical or limiting cases.

---

### Horizontal 8: Research Replication

**Starter idea:** Reproduce one chart from a public dataset.  
**Mid-level idea:** Reproduce a paper's benchmark table.  
**Advanced idea:** Automated paper-to-replication pipeline.

**Why choose it:** This is where AI becomes a research accelerator rather than just an app-building assistant.

**Good outcome:** A repository with data, code, environment, results, and a reproducibility report.

**AI-building lessons:**

- Literature parsing.
- Environment setup.
- Dataset handling.
- Experiment tracking.
- Result comparison.
- Reproducibility discipline.

**Recommended stack:**

- Python.
- Jupyter notebooks.
- Docker or dev containers.
- Simple artifact folders, DVC, or MLflow depending on complexity.

**Agent mode:**

Use multi-agent only after you have a strict checklist. Good roles:

1. Paper reader.
2. Implementation agent.
3. Experiment runner.
4. Result auditor.
5. Documentation/report agent.

---

### Horizontal 9: Mathematical Exploration

**Starter idea:** SymPy equation solver and visualizer.  
**Mid-level idea:** Graph invariant explorer.  
**Advanced idea:** Conjecture generator for combinatorics, number theory, graph theory, or dynamical systems.

**Why choose it:** It trains the AI workflow to search, test, falsify, and explain.

**Good outcome:** A system that proposes patterns and finds counterexamples.

**AI-building lessons:**

- Symbolic computation.
- Brute-force search.
- Property-based testing.
- Counterexample generation.
- Proof boundaries.

**Recommended stack:**

- Python.
- SymPy.
- NetworkX.
- SageMath where useful.
- Hypothesis for property-based tests.

**Agent mode:**

- Human owns definitions and mathematical intent.
- Agent generates code, tests, counterexample searches, and visualizations.
- Add a proof/verifier step when the system starts making claims.

---

### Horizontal 10: Formal Methods and Theorem Proving

**Starter idea:** Lean helper for simple algebraic identities.  
**Mid-level idea:** Theorem library navigator.  
**Advanced idea:** Conjecture-to-proof assistant for a narrow domain.

**Why choose it:** This is the deepest rigor path.

**Good outcome:** Machine-checked proofs, not just plausible explanations.

**AI-building lessons:**

- Formal specification.
- Compiler/verifier feedback.
- Proof search.
- Narrow-domain reasoning.
- The difference between informal intuition and formal proof.

**Recommended stack:**

- Lean.
- Python helpers.
- Theorem corpus search.
- Optional local database of examples.

**Agent mode:**

This is ideal for iterative repair loops:

1. Agent writes a proof.
2. Verifier rejects it.
3. Agent reads the error.
4. Agent repairs the proof.
5. Repeat until the verifier accepts or the strategy changes.

---

## 7. Concrete 12-Project Ladder

This is the cleanest practical progression.

| Step | Build this | Product complexity | Domain depth | Agent complexity | Main learning |
|---:|---|---:|---:|---:|---|
| 1 | Markdown task extractor CLI | 1 | 1 | 1 | Prompt -> code -> test loop |
| 2 | CSV/data cleaner with tests | 1 | 2 | 2 | Deterministic correctness |
| 3 | Desktop notes/task app | 3 | 1 | 2 | GUI plus local state |
| 4 | Web habit/flashcard app | 4 | 3 | 2 | Frontend product iteration |
| 5 | Backend personal CRM | 5 | 2 | 3 | API, DB, and auth basics |
| 6 | PDF knowledge assistant | 5 | 4 | 4 | Retrieval, citations, evals |
| 7 | Mobile companion app | 6 | 3 | 4 | Sync plus mobile UX |
| 8 | Team SaaS knowledge base | 7 | 4 | 5 | Multi-user SaaS |
| 9 | CI failure explainer | 5 | 5 | 5 | Developer-tool integration |
| 10 | Scientific simulation dashboard | 5 | 7 | 5 | Numerical modeling |
| 11 | Paper replication workbench | 6 | 8 | 6 | Research reproducibility |
| 12 | Math conjecture explorer | 6 | 9 | 7 | Search, falsification, proof boundary |

This ladder avoids the common mistake of building flashy UI before learning reliability. The important pattern is:

> Generate -> run -> test -> inspect diff -> improve instructions -> repeat.

---

## 8. Single-Agent vs Multi-Agent Usage

Use single-agent workflows for levels 1-5. Multi-agent is unnecessary overhead when the task is small.

Use agent plus reviewer around levels 6-7. Example: one agent implements the RAG pipeline, another reviews hallucination risk and missing tests.

Use multi-agent workflows around levels 8-12, where work naturally separates into distinct roles.

### Suggested agent roles

| Role | Responsibility |
|---|---|
| Product/spec agent | Turns idea into acceptance criteria |
| Architect agent | Designs modules, data model, APIs, and dependency boundaries |
| Implementation agent | Writes code and integrates features |
| Test agent | Creates unit, integration, and evaluation tests |
| Security/reliability agent | Reviews auth, secrets, data safety, error handling, and failure modes |
| Documentation agent | Produces README, runbook, usage guide, and changelog |
| Research auditor | Checks assumptions, equations, experimental setup, and reproducibility |
| Counterexample finder | For math/science, searches for cases that break a proposed claim |
| Formal verifier agent | Attempts proof or machine-checkable verification in Lean/SymPy/Sage/etc. |

### Recommended timing

| Project stage | Agent setup |
|---|---|
| Tiny script | Single chat or single CLI session |
| CLI tool | Single coding agent plus tests |
| Desktop app | Single coding agent, occasional review pass |
| Web app | Coding agent plus test generation |
| Backend app | Coding agent plus reviewer for data model and API contracts |
| SaaS MVP | GitHub issues, PRs, CI, coding agent, reviewer agent |
| Production SaaS | Add security, observability, and reliability review |
| Research system | Add paper reader, experiment runner, and auditor roles |
| Math/formal system | Add counterexample finder and formal verifier |

### Important caution

Do not start with multi-agent orchestration. First learn how to write a crisp spec and verify one agent's output. Multi-agent systems help only when you already know how to judge each role's work.

---

## 9. Codex vs Claude Code Comparison

The goal should not be to ask, "Which tool is better?" The better question is:

> Which tool performs better for this kind of project, this repo structure, this verification loop, and this working style?

### General comparison

| Project type | Codex fit | Claude Code fit | Suggested approach |
|---|---|---|---|
| Tiny scripts / CLIs | Excellent | Excellent | Either tool is fine |
| Desktop app | Strong, especially with Codex app/worktrees if available | Strong, especially repo-wide editing | Try both on same small app |
| Web app / full-stack app | Strong | Strong | Compare scaffold quality and test pass rate |
| GitHub PR review | Strong for review comments and cloud tasks | Strong for issue/PR automation | Try both on the same pull request |
| SaaS MVP | Strong if using OpenAI ecosystem and cloud task workflows | Strong if using repo conventions, CLAUDE.md, hooks, and subagents | Choose based on preferred workflow |
| GCP/Kubernetes/Cloud Run app | Useful, but not Google-specific | Useful, but not Google-specific | Add Google Cloud Code for deployment workflows |
| RAG/AI app | Strong with OpenAI APIs/Agents SDK | Strong with Anthropic ecosystem | Pick based on target model and deployment architecture |
| Multi-agent software pipeline | Strong with Agents SDK and programmable orchestration | Strong with subagents and repo workflow | Codex for programmable orchestration; Claude for integrated repo work |
| Scientific computing | Strong for code/tests | Strong for explanation and refactor | Use both; verify with tests |
| Math/formal proof | Useful but must be verifier-driven | Useful but must be verifier-driven | Neither alone; require Lean/SymPy/Sage/verifier feedback |

### Evaluation criteria for comparing tools

Use the same project twice. Build version A with Codex, version B with Claude Code, then compare:

1. Number of prompts needed.
2. Quality of first scaffold.
3. Correctness after tests.
4. Ability to follow project conventions.
5. Quality of refactoring.
6. Quality of explanations.
7. How often the agent breaks existing code.
8. How easy the diff is to review.
9. How well it handles ambiguous instructions.
10. How well it recovers from test failures.
11. Whether it creates maintainable file structure.
12. Whether it adds unnecessary complexity.

### Suggested benchmark project

Use the **Research Notes CLI** as your first Codex vs Claude Code comparison.

Give both tools the same spec:

> Build a CLI that scans a folder of Markdown files, extracts tasks, tags, concepts, and links, and writes both `research-index.json` and `research-dashboard.md`. Include tests, error handling, and a README.

Measure:

- Time to first working version.
- Number of manual corrections.
- Test quality.
- Code clarity.
- CLI usability.
- README usefulness.
- Ease of extending to desktop app later.

---

## 10. Recommended Portfolio Path

Build five major artifacts in order.

---

### Artifact 1: Local Automation Toolkit

**Scope:** 3-5 small scripts:

- CSV cleaner.
- Markdown task extractor.
- File organizer.
- Log summarizer.
- Optional: simple note indexer.

**Outcome:** Reusable local tools.

**Why:** Fastest way to learn agent prompting, testing, and iteration.

**Tool mode:** Codex/Claude CLI.

**Complexity:** 1/5.  
**Dependency:** 1/5.  
**First-use time:** Same day.  
**Build time:** 1-3 days for the full toolkit.

**Acceptance criteria:**

- Each script runs from the command line.
- Each script has tests.
- Each script handles malformed input.
- Each script has README usage examples.
- No script overwrites user data without confirmation or backup.

---

### Artifact 2: Desktop Personal Workbench

**Scope:** Local desktop app with notes, tasks, tags, search, and SQLite.

**Outcome:** Daily-use app.

**Why:** Teaches UI, local state, packaging, and local-first architecture.

**Tool mode:** Codex app or Claude Code repo session.

**Complexity:** 2.5/5.  
**Dependency:** 2/5.  
**First-use time:** 1-2 days.  
**Build time:** 1-2 weeks.

**Acceptance criteria:**

- Import Markdown notes.
- Search notes and tasks.
- Edit tags.
- Store data locally.
- Export index to JSON/Markdown.
- Package or run with a simple command.

---

### Artifact 3: Web Knowledge Assistant

**Scope:** Upload PDFs/Markdown, ask questions, return cited answers.

**Outcome:** Useful personal research assistant.

**Why:** Teaches retrieval, grounding, hallucination control, and evaluation.

**Tool mode:** Coding agent plus MCP/tools later.

**Complexity:** 3.5/5.  
**Dependency:** 4/5.  
**First-use time:** 2-5 days.  
**Build time:** 2-4 weeks.

**Acceptance criteria:**

- Upload documents.
- Parse documents into chunks.
- Search relevant chunks.
- Answer questions with source citations.
- Show "I don't know" behavior when source support is weak.
- Include an evaluation set of known questions and expected sources.

---

### Artifact 4: SaaS Version of the Knowledge Assistant

**Scope:** Users, teams, auth, billing placeholder, deployment, admin dashboard.

**Outcome:** SaaS MVP.

**Why:** Teaches real product engineering: roles, deployment, operations, reliability, and security.

**Tool mode:** GitHub PR workflow, Codex/Claude review comments, CI.

**Complexity:** 4.5/5.  
**Dependency:** 5/5.  
**First-use time:** 1-2 weeks.  
**Build time:** 1-3 months.

**Acceptance criteria:**

- User authentication.
- Team workspace model.
- Permission-aware document retrieval.
- Deployment pipeline.
- Error logging.
- Admin dashboard.
- Data export.
- Basic billing placeholder, even if not fully monetized yet.

---

### Artifact 5: Research/Math Exploration Platform

**Scope:** Import papers or math definitions, run experiments, generate conjectures, search counterexamples, and record results.

**Outcome:** Research-grade experimental workbench.

**Why:** Bridges application building with scientific and mathematical exploration.

**Tool mode:** Multi-agent system with roles such as paper reader, model builder, experiment runner, counterexample finder, and proof/verifier assistant.

**Complexity:** 5/5.  
**Dependency:** 4-5/5.  
**First-use time:** 2-4 weeks.  
**Build time:** 2-6 months depending on scope.

**Acceptance criteria:**

- Every experiment is reproducible.
- Every result has an input configuration.
- Every claim links to code, data, and output.
- The system can search for counterexamples.
- The system separates conjecture from proof.
- Formal or symbolic verification is used where possible.

---

## 11. One Concrete Project Family: Personal Research OS

This is the strongest single roadmap because it spans the whole ambition: common utility -> serious knowledge work -> research -> mathematics.

### Evolution path

| Stage | Product | Main new capability |
|---:|---|---|
| 1 | CLI | Organize research notes |
| 2 | Desktop app | Browse notes and papers locally |
| 3 | Web app | Upload PDFs and ask cited questions |
| 4 | Mobile app | Capture ideas, voice notes, and whiteboard photos |
| 5 | SaaS | Share projects with collaborators |
| 6 | Agentic system | Assign agents to summarize papers, create experiments, and run code |
| 7 | Scientific mode | Replicate paper figures and benchmarks |
| 8 | Math mode | Generate conjectures and test counterexamples |
| 9 | Formal mode | Attempt Lean/SymPy/Sage verification for narrow claims |

### Why this project family works

It avoids restarting from scratch every time your ambition increases. The same conceptual system can grow gradually:

- Notes become documents.
- Documents become knowledge base.
- Knowledge base becomes research assistant.
- Research assistant becomes experiment workbench.
- Experiment workbench becomes conjecture explorer.
- Conjecture explorer becomes formal reasoning assistant.

---

## 12. Practical Rule for Choosing Each Next Project

Choose the next project only if it adds one new hard thing.

| Current skill | Add only one new challenge |
|---|---|
| Script works | Add packaging |
| CLI works | Add GUI |
| GUI works | Add database |
| Database works | Add backend API |
| Backend works | Add auth |
| Auth works | Add deployment |
| Deployment works | Add team/multi-tenant model |
| SaaS works | Add AI retrieval |
| Retrieval works | Add evals |
| Evals work | Add agents |
| Agents work | Add research experiments |
| Experiments work | Add formal verification |

Bad sequence:

> Build a multi-tenant mobile SaaS with billing, RAG, agents, scientific simulation, and theorem proving.

That creates too many new failure modes at once.

Good sequence:

> Local CLI -> desktop app -> backend web app -> RAG assistant -> SaaS -> research workbench -> math explorer -> formal verifier.

---

## 13. Recommended Starting Project: Research Notes CLI

Start here.

### Project description

Build a CLI that scans a folder of Markdown files and extracts:

- Tasks.
- Tags.
- Concepts.
- Links.
- Source file references.
- Optional dates or headings.

It should write:

- `research-index.json` for machine-readable output.
- `research-dashboard.md` for human-readable browsing.

### Why this is the right starting point

It is small, useful, and naturally grows into the larger Personal Research OS.

It teaches the exact AI-building loop you need:

1. Write a specification.
2. Ask a coding agent to implement it.
3. Run the tool.
4. Inspect output.
5. Add tests.
6. Improve edge cases.
7. Refactor structure.
8. Add one new capability.

### Scope

The CLI should:

- Accept an input folder.
- Recursively scan `.md` files.
- Extract Markdown checkboxes such as `- [ ]` and `- [x]`.
- Extract tags such as `#ai`, `#math`, `#research`.
- Extract Markdown links and raw URLs.
- Preserve source filename and line number when possible.
- Output JSON and Markdown summary files.
- Include tests for normal and malformed input.
- Provide a README with examples.

### Complexity and dependency

| Attribute | Score / estimate |
|---|---|
| Complexity | 1.5/5 |
| Dependency | 1/5 |
| First-use time | Same day |
| Build time | 3-6 hours for v0.1 |
| Best stack | Python or TypeScript |
| Best agent mode | Single Codex or Claude Code session |

### Suggested implementation stack

Option A: Python

- `argparse` or `typer` for CLI.
- `pathlib` for file scanning.
- `re` for simple extraction.
- `pytest` for tests.
- `json` for output.

Option B: TypeScript

- `commander` for CLI.
- `fs/promises` and `path` for scanning.
- `vitest` for tests.
- JSON output.

### Acceptance criteria

- Running `research-notes scan ./notes` generates both output files.
- Malformed Markdown does not crash the program.
- Empty folders produce a clear message.
- Output includes source file paths.
- Tasks include completion state.
- Links include label and URL when available.
- Tags are deduplicated.
- Tests pass from a clean checkout.

### Prompt to give Codex or Claude Code

```text
Build a CLI called research-notes that scans a folder of Markdown files and extracts tasks, tags, concepts, and links.

Requirements:
- Accept an input directory argument.
- Recursively scan .md files.
- Extract Markdown task checkboxes: - [ ] and - [x].
- Extract hashtags such as #ai, #math, #research.
- Extract Markdown links and raw URLs.
- Preserve source file path and line number where possible.
- Write research-index.json with structured output.
- Write research-dashboard.md with a human-readable summary.
- Include tests for normal input, empty folders, malformed Markdown, and files with no matches.
- Include README usage examples.
- Do not overwrite existing outputs unless --force is passed.
- Keep the implementation simple and maintainable.

Please first propose the file structure and test plan. Then implement it.
```

---

## 14. Second Project: Desktop Viewer for the Research Notes CLI

Once the CLI works, do not jump straight to SaaS. Build a local desktop viewer.

### Scope

- Load `research-index.json`.
- Show tasks, tags, links, and files.
- Filter by tag.
- Search by keyword.
- Open source files.
- Optionally rescan the notes folder.

### Why this is useful

It turns a command-line artifact into a product experience while keeping dependencies low.

### Recommended stack

- Tauri + React if you want a lightweight desktop app.
- Electron + React if you want the most common JavaScript desktop path.
- PySide/PyQt if you prefer Python.

### New learning

- UI state.
- Local file access.
- Simple packaging.
- Error display.
- Product polish.

---

## 15. Third Project: PDF Knowledge Assistant

After the desktop viewer works, add documents and retrieval.

### Scope

- Upload or import PDFs.
- Parse text.
- Chunk documents.
- Generate embeddings.
- Retrieve relevant chunks.
- Answer questions with citations.
- Store documents and chunks.

### Why this matters

This is the bridge from normal software to AI-native applications.

### New learning

- Document parsing.
- Embeddings.
- Retrieval quality.
- Cited answers.
- Evaluation datasets.
- Hallucination control.

### Critical acceptance criteria

- Answers must cite source chunks.
- The system must say when it does not have enough evidence.
- An evaluation set must test known questions and expected source documents.
- The system should not answer from unsupported memory when source documents are missing.

---

## 16. Fourth Project: SaaS Knowledge Base

After the personal knowledge assistant works, make it multi-user.

### Scope

- User authentication.
- Team workspaces.
- Document permissions.
- Shared projects.
- Admin panel.
- Deployment.
- Logging and monitoring.

### New learning

- Auth.
- Multi-tenancy.
- Permission-aware retrieval.
- Deployment.
- Operations.
- Security review.

### Important caution

Permission-aware retrieval is non-negotiable. If one user can retrieve another user's private document through embeddings, the system is broken.

---

## 17. Fifth Project: Research and Math Exploration Workbench

After the SaaS foundation works, evolve it into a deeper exploration system.

### Scope

- Store papers, notes, datasets, experiments, and claims.
- Run reproducible experiments.
- Generate candidate hypotheses or conjectures.
- Search for counterexamples.
- Record all inputs and outputs.
- Link claims to evidence.
- Optionally use formal proof tools for narrow domains.

### Why this is powerful

This is where AI is no longer just building an app. It is helping you build a machine for inquiry.

### New learning

- Experiment design.
- Reproducibility.
- Counterexample search.
- Scientific audit trails.
- Formal verification boundaries.

---

## 18. Suggested File and Repo Conventions

Use conventions early so coding agents can follow them.

### Basic repo files

```text
README.md
TASKS.md
ARCHITECTURE.md
AGENT_GUIDE.md
CHANGELOG.md
.env.example
src/
tests/
scripts/
docs/
```

### `AGENT_GUIDE.md` should include

- Project purpose.
- How to run tests.
- How to start the app.
- Coding style.
- Dependency rules.
- Files the agent should not edit without permission.
- Security expectations.
- How to verify a change.

### Why this matters

Coding agents perform better when the repository contains clear instructions, fast tests, and a small number of obvious commands.

---

## 19. Suggested AI-Coding Workflow

Use this loop for almost every project:

1. Write a one-page spec.
2. Ask the agent to propose architecture before coding.
3. Ask for a test plan.
4. Let the agent implement a small slice.
5. Run tests.
6. Review the diff.
7. Ask the agent to fix failures.
8. Add missing tests.
9. Refactor only after the behavior works.
10. Commit small changes.

### Useful prompt pattern

```text
Before writing code:
1. Restate the goal.
2. Identify assumptions.
3. Propose the smallest implementation plan.
4. List files you expect to modify.
5. List tests you will add.

After that, implement only the first milestone.
```

This reduces large, uncontrolled changes.

---

## 20. Measurement Rubric

Use this rubric to compare projects and tools.

| Attribute | Question to ask | Score |
|---|---|---:|
| Product complexity | How many moving parts does the app have? | 1-5 |
| Dependency complexity | How many external systems are required? | 1-5 |
| Verification difficulty | How hard is it to know the output is correct? | 1-5 |
| AI suitability | How naturally can a coding agent help? | 1-5 |
| Learning value | How much does this project teach? | 1-5 |
| First-use speed | How quickly can I benefit from it? | 1-5 |
| Extension potential | Can it grow into the next stage? | 1-5 |
| Risk | How bad are errors, privacy leaks, or wrong outputs? | 1-5 |

For early projects, prefer:

- Low complexity.
- Low dependency.
- High first-use speed.
- High extension potential.

For later projects, accept higher complexity only when verification becomes stronger.

---

## 21. Recommended Next Actions

Start with the Research Notes CLI and use it as a controlled comparison between Codex and Claude Code.

### Step 1

Create a small folder of 10-20 Markdown notes with tasks, tags, and links.

### Step 2

Give the same spec to Codex and Claude Code.

### Step 3

Ask both tools to produce:

- File structure.
- Test plan.
- Implementation.
- README.

### Step 4

Run both versions and compare:

- Which one works faster?
- Which one has better tests?
- Which one is easier to understand?
- Which one handles edge cases better?
- Which one is easier to extend?

### Step 5

Keep the better version, then build the desktop viewer on top of it.

---

## 22. Summary Roadmap

The overall path is:

```text
Local script
  -> CLI utility
  -> Desktop app
  -> Backend web app
  -> RAG knowledge assistant
  -> SaaS product
  -> Developer/research automation
  -> Scientific simulation platform
  -> Research replication workbench
  -> Mathematical conjecture explorer
  -> Formal reasoning assistant
```

The recommended theme is:

```text
Personal Research OS
```

The recommended starting artifact is:

```text
Research Notes CLI
```

The recommended learning strategy is:

```text
One new hard thing at a time.
```

The recommended coding-agent strategy is:

```text
Single agent first. Tests always. Multi-agent only after the workflow is clear.
```

---

## 23. Compact Checklist

Use this checklist before starting each project.

- [ ] What is the smallest useful outcome?
- [ ] What is the input?
- [ ] What is the output?
- [ ] How will I know it worked?
- [ ] What tests prove it worked?
- [ ] What should the agent not change?
- [ ] What external dependencies are required?
- [ ] What data is sensitive?
- [ ] How can this grow into the next project?
- [ ] Am I adding only one new hard thing?

---

## 24. Final Recommendation

Begin with the **Research Notes CLI**.

It is the best first step because it is:

- Small enough to complete quickly.
- Useful immediately.
- Easy to test.
- Easy to compare across Codex and Claude Code.
- Naturally extendable into desktop, web, SaaS, research, and math systems.

Then evolve it into a **Personal Research OS**. This gives you one coherent path from practical app-building to deep scientific and mathematical exploration.
