# Local AI Agent System

**Project Architecture & Build Plan**
*Personal Development Roadmap — April 2026*

> Source: `Local AI Agent System Plan.docx` (kept in this folder alongside this markdown version).

---

## 1. Project Vision

Build a fully local, self-improving AI agent system that automates the logic layer of software development. The system uses small local language models to handle reasoning, categorization, and workflow generation — freeing you to focus on architecture and high-level decisions. Over time, logic proven by the models gets replaced with deterministic code, and the model moves on to the next problem.

The end goal is a personal development team of specialized AI agents you own entirely — no cloud dependency, no ongoing API costs, no vendor lock-in.

---

## 2. Core Concept — The Build Loop

The workflow is simple and repeatable:

1. Create a task in your task management system
2. A local model picks up the task and reasons through the logic
3. Cursor (or another coding tool) codifies the logic into actual software
4. The model is removed and replaced with the deterministic code
5. Move to the next task — repeat

This means you are always focused on architecture and decisions, not implementation detail. The models handle the messy middle layer.

---

## 3. System Architecture — Agent Layers

### 3.1 You — The Architect (Top Layer)

You sit at the top of the system. You define tasks, review outputs, make architectural decisions, and decide when logic is solid enough to be hardcoded. You are not writing implementation code — you are directing agents and validating their work.

### 3.2 Task Manager Model

The conductor of the system. Responsibilities:

- Receives incoming tasks from your task management system
- Tags and labels tasks with metadata (type, domain, priority)
- Routes tasks to the appropriate categorization model
- Manages the vector database — delegates completed examples to the Storage Model
- Coordinates handoff between agent layers

This model does not do deep reasoning — it routes, delegates, and organizes.

### 3.3 Sorting & Categorization Layer (Key Innovation)

This is the most important architectural decision in your system. Rather than one general categorization model, you build a multi-tier sorting algorithm:

**Tier 1 — Expert Category Models**

Each task category has its own dedicated model trained on solid, validated examples from that category. Each model answers one question: does this task belong to my category or not? Binary decision — yes or no.

- Support Troubleshooting Model
- Feature Request Model
- Documentation Model
- Bug Report Model

*(Categories expand as your system grows.)*

**Tier 2 — Resolver Model**

After Tier 1 models vote, a Resolver Model looks across all category votes and finds the best fit. Like a sorting algorithm — it tries all variations and picks the last valid match. This prevents edge cases where a task could fit multiple categories.

**Tier 3 — Confidence Review Model**

Reviews recent categorizations, looks at clarity and confidence scores, and flags ambiguous examples for your manual review. Does not auto-apply changes — only suggests them. This protects your database from cascading errors.

### 3.4 BA (Business Analyst) Model

Receives a categorized task plus the top 5–10 most relevant examples from Chroma. Generates a step-by-step workflow based on your documented methodology. Responsibilities:

- Translates task requirements into actionable workflow steps
- Applies your VA troubleshooting methodology to new problems
- Generates hypothesis-based workflows (expected behavior vs actual behavior)
- Flags when a workflow fails so the failure gets stored as a learning example

The BA model runs your 4.5 years of support knowledge as a reusable pattern — not just your memory.

### 3.5 Storage Model

When a task completes (success or failure), the Storage Model receives the full example. Responsibilities:

- Passes the example to the Sorting Layer for categorization
- Stores the result (with metadata) in the appropriate Chroma category bucket
- Tags failures separately so they don't corrupt success patterns
- Maintains version history so bad categorizations can be rolled back

---

## 4. The Vector Database — Chroma

### What Is Chroma?

Chroma is a local vector database — a smart filing cabinet that understands meaning, not just keywords. When you store an example, Chroma converts it into a mathematical representation (embedding). When a new task arrives, Chroma finds the stored examples most similar to it and returns only the relevant ones.

You never pass hundreds of thousands of examples to a model. Chroma retrieves just the top 5–10 most relevant ones per task. The database can grow to any size without affecting model performance.

### How It Fits Your System

| Step | What Happens |
|------|--------------|
| Task arrives | Task Manager tags and routes it |
| Chroma query | System searches Chroma for similar past examples |
| Top results returned | 3–10 most relevant examples pulled |
| BA model receives | Task + retrieved examples + your system prompt |
| Workflow generated | BA model produces steps based on your methodology |
| Result stored | Storage Model saves the completed example back to Chroma |

### Weekly Maintenance (Confidence Review)

A weekly job runs the Tier 3 Confidence Review Model across your database. It flags examples that look miscategorized or ambiguous. You review the flags manually before anything gets moved. The database is your source of truth — changes are conservative and gated by your approval.

---

## 5. Starting Point — Your VA Knowledge Base

### Why Start Here

You have 4.5 years of support troubleshooting knowledge. That is your most valuable training dataset and the clearest domain to start with. The mental model you already use — expected behavior vs actual behavior, isolating variables, confirming the fix — is exactly the kind of structured reasoning a BA model can replicate.

### First Step — Document 5–6 Real Examples

Pick 5–6 real support tickets you have handled. For each one, write out:

- The problem as reported
- What you expected the system to do
- What it was actually doing
- The steps you took to diagnose
- The resolution
- What you confirmed at the end

These become your first prompt examples. Feed them to the BA model and see if it generates workflows that match what you would do. Tweak the prompt until it does. That is your entire starting point — no vector database needed yet.

### Expanding Over Time

Once you have dozens of examples, move them into Chroma. Once you have hundreds, build out the Sorting Layer. The system scales with your knowledge base — start simple, grow deliberately.

---

## 6. Hardware Requirements

For a personal project at this scale, you do not need enterprise hardware. You are running inference only — not training — and handling dozens to hundreds of tasks per day, not millions.

| Setup | Specs | Best For |
|-------|-------|----------|
| Entry Level | RTX 4060, 16 GB VRAM total, 32 GB RAM | 1–2 agents, sequential tasks |
| Recommended | RTX 4070, 24 GB VRAM, 64 GB RAM | 3–4 agents, parallel tasks |
| Future Growth | RTX 4090 or dual GPU, 48 GB+ VRAM | Full multi-agent system, larger models |

Electricity cost is modest — significantly cheaper than ongoing API costs once hardware is paid off.

---

## 7. Software Stack (All Free & Open Source)

| Tool | Purpose | Cost |
|------|---------|------|
| Ollama or LM Studio | Run local models on your GPU | Free |
| Chroma | Local vector database for examples | Free |
| MCP Server | Connect models to your OS, files, task manager | Free (open source) |
| Cursor | AI-assisted coding to replace model logic with code | Subscription |
| Linear (your current TMS) | Task management and agent routing hub | Already have |

---

## 8. Build Roadmap — Phase by Phase

### Phase 1 — Prove the Concept (Weeks 1–4)

- Pick one task type from your VA work (e.g. troubleshooting a broken checkout)
- Document 5–6 real examples with full reasoning written out
- Build a simple prompt with those examples
- Run a local model (7B parameter) through Ollama
- Feed it a new task and see if the workflow matches what you would do
- Iterate on your prompt until it does

**Success =** the model produces a workflow you would actually follow.

### Phase 2 — Build the Memory Layer (Weeks 5–8)

- Install Chroma locally
- Store your 5–6 examples in Chroma with category metadata
- Build a simple connector: task in → Chroma query → top examples out → BA model
- Add more examples as you go
- Test that the right examples get retrieved for new tasks

**Success =** system pulls relevant examples automatically without hardcoding them.

### Phase 3 — Build the Sorting Layer (Weeks 9–16)

- Define 3–4 task categories based on your actual work
- Build one Expert Category Model per category with validated examples
- Build the Resolver Model that picks the best category match
- Connect the Sorting Layer to Chroma so examples route to the right buckets
- Add the Storage Model to save completed examples automatically

**Success =** new tasks categorize correctly without manual sorting.

### Phase 4 — Add the Manager Layer (Weeks 17–24)

- Build the Task Manager Model that reads your Linear tasks
- Connect it to the Sorting Layer and BA Model
- Add MCP server so models have OS-level context
- Build the weekly Confidence Review job
- Test full end-to-end flow: task in → categorize → retrieve examples → workflow out → store result

**Success =** tasks flow through the system with minimal manual intervention.

### Phase 5 — The Build Loop (Ongoing)

- Use Claude + Cursor to codify proven model logic into actual software
- Replace the model with deterministic code for each validated workflow
- Move the model to the next problem
- Repeat — the system gets faster and more reliable over time

**Success =** you are spending time on architecture, not implementation.

---

## 9. Key Design Principles

- **Start simple** — one category, one model, five examples. Expand from there.
- **Failures are data** — store failed workflows separately so the system learns from mistakes.
- **Never auto-apply categorization changes** — gate all database updates through your review.
- **Version history in Chroma** — always be able to roll back a bad categorization decision.
- **The model is a placeholder** — once logic is proven, replace it with code and move on.
- **Local first** — no network dependency, no API costs, no vendor lock-in.

---

## 10. Long-Term Vision

Once the system is mature, you will have:

- A task management system that automatically routes work to the right agent
- A self-improving knowledge base that gets smarter with every completed task
- A local AI development team — manager, BA, and categorization specialists
- A repeatable process for converting reasoning into deterministic software
- Full independence from any single AI provider or cloud service

You will not need to align yourself with specific models. You will have built your own fallback — a system you own, understand, and can extend indefinitely.

> *Start with one task. Build one example. See it work. Then expand.*
