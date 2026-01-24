# 🍯 Honey Pot

**AI‑Driven Web Scraper & Agent‑Orchestrated Data Acquisition System**

Honey Pot is a **portfolio‑grade, database‑first, AI‑orchestrated web scraping system**.  
It demonstrates how **prompts, agents, and schema design** can work together to generate scalable, asynchronous scraping infrastructure.

This repository is intentionally designed so that **code is not the starting point** — **prompts are**.

---

## 🚀 What This Project Demonstrates

- Prompt‑driven code generation
- Agent‑based responsibility isolation
- Database‑first system design
- Async / scalable execution ("anti‑gravity" model)
- Clean GitHub‑ready architecture

Instead of hard‑coding logic, Honey Pot uses **AI prompts as first‑class system components**.

---

## 🧠 Core Idea

> **Prompts define behavior.**  
> **The database enforces truth.**  
> **Code is an artifact — not the source.**

Every part of the system that would normally require handwritten code instead contains a **clear, deterministic AI prompt** capable of generating that code on demand.

This makes the project:
- Reproducible
- Inspectable
- Extensible
- Portfolio‑ready

---

## 📁 Repository Structure

```text
honey-pot/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── prompts/
│   ├── system/
│   │   ├── ai_initializer.prompt.md
│   │   ├── agent_orchestration.prompt.md
│   │   └── async_execution.prompt.md
│   │
│   ├── database/
│   │   ├── db_architecture.prompt.md
│   │   ├── sql_migrations.prompt.md
│   │   └── agent_table_mapping.prompt.md
│   │
│   ├── agents/
│   │   ├── crawler_agent.prompt.md
│   │   ├── parser_agent.prompt.md
│   │   ├── validator_agent.prompt.md
│   │   ├── storage_agent.prompt.md
│   │   └── monitor_agent.prompt.md
│   │
│   └── codegen/
│       ├── scraper_codegen.prompt.md
│       ├── api_codegen.prompt.md
│       └── worker_codegen.prompt.md
│
├── database/
│   ├── schema.sql
│   ├── migrations/
│   │   └── 001_init.sql
│   └── README.md
│
├── src/
│   ├── main.py
│   ├── agents/
│   ├── workers/
│   ├── db/
│   └── utils/
│
├── configs/
│   ├── app.yaml
│   ├── agents.yaml
│   └── database.yaml
│
└── docs/
    ├── architecture.md
    ├── agent_responsibilities.md
    └── execution_flow.md
```

---

## 🧩 System Components

### 1. AI Initialization Layer

The **AI Initializer Prompt** bootstraps the entire system. It:
- Reads all agent definitions
- Reads the database schema
- Enforces execution constraints
- Generates production‑ready code

This ensures **system‑wide consistency**.

---

### 2. Agent Architecture

Each agent has:
- A single responsibility
- Explicit database permissions
- No overlap with other agents

**Example agents:**
- Crawler Agent (fetches pages)
- Parser Agent (extracts data)
- Validator Agent (checks integrity)
- Storage Agent (persists results)
- Monitor Agent (observability & errors)

Agents communicate **only through the database**.

---

### 3. Database‑First Design

The database is the **source of truth**.

It tracks:
- Targets
- Raw pages
- Parsed data
- Errors
- Agent actions
- Execution metadata

All schema and migrations are generated via prompts to ensure:
- Clear ownership
- Traceability
- Safe evolution

---

### 4. Async Execution (Anti‑Gravity Model)

Honey Pot uses an asynchronous execution model where:
- Agents run concurrently
- Tasks are non‑blocking
- Failures are isolated

This allows the system to scale **without rewriting logic**.

---

## ⚙️ Configuration‑Driven Behavior

All runtime behavior is controlled via YAML files:

```yaml
scraper:
  concurrency: 10
  delay_seconds: 2

agents:
  crawler: enabled
  parser: enabled
```

No code changes are required to adjust system behavior.

---

## 🧪 How to Use This Repository

1. Clone the repository
2. Read the prompts in `/prompts`
3. Use an LLM to generate code from the prompts
4. Apply SQL migrations
5. Run the generated system

This repo is designed for **learning, showcasing, and extension**.

---

## 📌 Why This Is Portfolio‑Grade

✔ Demonstrates system design thinking  
✔ Shows real‑world prompt engineering  
✔ Enforces clean agent boundaries  
✔ Database‑driven architecture  
✔ Async & scalable execution model

This project communicates **how you think**, not just what you can code.

---

## 🔮 Possible Extensions

- Vector database integration
- LLM‑based semantic parsing
- Distributed workers
- Web dashboard
- Job queue backends

---

## 📜 License

MIT License — free to use, modify, and learn from.

---

🍯 **Honey Pot is proof that prompts can be production architecture.**

