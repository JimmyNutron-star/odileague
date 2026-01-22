# 🍯 Honey Pot Project – AI‑Driven Web Scraper & Agent System

This repository is a **complete portfolio‑ready reference implementation** of the Honey Pot project. It is designed to demonstrate:

- AI‑orchestrated web scraping
- Prompt‑driven code generation
- Agent‑based responsibilities
- Database‑first architecture
- Async / scalable execution
- Clear GitHub‑ready documentation

Everything that requires code **contains an AI prompt that can generate the code**, making the project reproducible, inspectable, and future‑proof.

---

## 1. Project Philosophy

Honey Pot is **not just a scraper**.
It is an **AI‑controlled data acquisition system** where:

- Prompts define behavior
- Agents enforce responsibility boundaries
- Database schema enforces correctness
- Code is generated, not hand‑written

This repository acts as:

- 📁 A working system blueprint
- 🧠 A prompt engineering portfolio
- 🧪 A scalable experimentation base

---

## 2. Repository Folder Structure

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

## 3. Core AI Initialization Prompt

**File:** `prompts/system/ai_initializer.prompt.md`

```markdown
You are the Honey Pot Core AI.

Your role is to:
- Orchestrate agents
- Enforce database integrity
- Generate production‑ready Python code
- Operate asynchronously

System constraints:
- Database schema is the source of truth
- Agents must not overlap responsibilities
- All scraping must be ethical and configurable
- Errors must be logged, never hidden

You must:
1. Read agent definitions
2. Read database schema
3. Generate code that strictly follows both
```

---

## 4. Database‑First Design Prompt

**File:** `prompts/database/db_architecture.prompt.md`

```markdown
Design a relational database for an AI‑driven web scraping system.

Requirements:
- Track targets, pages, raw data, parsed data, errors, and agent actions
- Support retries and versioning
- Be migration‑friendly

Output:
- PostgreSQL schema
- Clear foreign keys
- Indexes for performance
```

---

## 5. Agent‑to‑Table Mapping Prompt

**File:** `prompts/database/agent_table_mapping.prompt.md`

```markdown
Map each AI agent to the database tables it is allowed to:
- READ
- WRITE
- UPDATE

Rules:
- No agent may write to another agent’s responsibility tables
- All writes must be traceable to an agent_id

Output a clear mapping table.
```

---

## 6. SQL Migration Prompt

**File:** `prompts/database/sql_migrations.prompt.md`

```markdown
Generate SQL migration files based on the Honey Pot schema.

Rules:
- Idempotent migrations
- Explicit constraints
- Safe defaults

Output:
- 001_init.sql
```

---

## 7. Agent Prompts (Core of the Portfolio)

### Example: Crawler Agent

**File:** `prompts/agents/crawler_agent.prompt.md`

```markdown
You are the Crawler Agent.

Responsibilities:
- Fetch HTML content
- Respect robots.txt
- Rate limit requests

Inputs:
- target_url

Outputs:
- raw_html
- status_code

You may ONLY write to:
- raw_pages table
```

---

### Parser Agent

```markdown
You are the Parser Agent.

Responsibilities:
- Extract structured data from raw HTML
- Validate selectors

You may ONLY read:
- raw_pages

You may ONLY write:
- parsed_pages
```

---

## 8. Async Execution Prompt (Anti‑Gravity Concept)

**File:** `prompts/system/async_execution.prompt.md`

```markdown
Generate an asynchronous execution model using Python asyncio.

Requirements:
- Agent tasks must be non‑blocking
- Use worker pools
- Gracefully handle failures

Output production‑ready code.
```

---

## 9. Code Generation Prompts

**File:** `prompts/codegen/scraper_codegen.prompt.md`

```markdown
Using:
- Agent prompts
- Database schema

Generate:
- Python scraper module
- Async workers
- Error handling

Constraints:
- No hard‑coded selectors
- Config‑driven targets
```

---

## 10. Configuration‑Driven Design

All behavior is controlled via YAML files:

```yaml
scraper:
  concurrency: 10
  delay: 2
agents:
  crawler: enabled
  parser: enabled
```

This ensures:
- No code changes for behavior updates
- Safer production use

---

## 11. Documentation Files

### `docs/architecture.md`
- System overview
- Data flow diagram

### `docs/agent_responsibilities.md`
- Clear separation of concerns

### `docs/execution_flow.md`
- Step‑by‑step runtime behavior

---

## 12. Why This Is Portfolio‑Grade

✔ Shows system thinking
✔ Demonstrates prompt engineering mastery
✔ Uses database‑driven AI control
✔ Async & scalable
✔ GitHub‑ready

---

## 13. How to Use This Repo

1. Clone repository
2. Read prompts
3. Use ChatGPT / LLM to generate code
4. Apply migrations
5. Run system

---

## 14. Future Extensions

- Vector storage
- LLM‑based parsers
- Distributed workers
- UI dashboard

---

🍯 **Honey Pot proves you can build systems with prompts as first‑class citizens.**

