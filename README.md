# odileague
Virtual Sports Scraper

A high-precision, event-driven web scraping system designed to collect virtual sports odds, live match events, results, and standings under strict timing and data-integrity constraints.

This project prioritizes correctness over completeness, ensuring no corrupted or invalid data is ever produced.

🚨 Important Notice (Read First)

This project is workflow-driven.

The system behavior is defined entirely in PROJECT_WORKFLOW.md

No redesigns, shortcuts, or “optimizations” are allowed

If code conflicts with the workflow, the workflow always wins

This repository is not a general scraper — it is a deterministic system with irreversible states.

📄 Documentation Structure
/docs
  ├── PROJECT_WORKFLOW.md        # Authoritative system design (system law)
  └── AI_ASSISTANT_PROMPT.md     # Mandatory prompt for AI-assisted development


You must read both documents before making changes.

🎯 Project Goals

Scrape all odds before matches begin

Capture live goal events accurately

Handle multiple leagues and markets simultaneously

Respect hard timing constraints

Prevent irreversible data loss

Maintain idempotent, corruption-free storage

🧠 Core Design Principles

Odds are lost forever once a match starts

Match state transitions are one-way

LIVE indicators are hard triggers

Timers are authoritative

Missing data is acceptable — corrupted data is not

All writes are UPSERT-only

DOM evidence is the only source of truth

🧩 System Components (High Level)

The system is composed of independent, asynchronous components:

Page Session Manager (Popup Handler)

Timer Watcher (Round Controller)

League Controllers (parallel)

Market Scrapers (parallel)

Live Match Watcher

Goal Watcher

Results Scraper (scheduled)

Standings Scraper (scheduled)

Central State Manager

Data Storage Layer (UPSERT-only)

Each component has one responsibility and must not be merged with others.

🛑 Critical Requirement: Popup Handling

On every page load or reload, a full-screen roadblock popup appears and must be handled before any logic runs.

Popup DOM structure:

<div class="roadblock">
  <div class="roadblock-close">
    <button>...</button>
  </div>
</div>


Rules:

Detect .roadblock

Click .roadblock-close button

Confirm removal from DOM

Only then proceed

Failure to close this popup invalidates all downstream logic.

⏱ Timing Constraints (Non-Negotiable)

Round timer resets every 2 minutes

Initial odds scraping may only begin at round start (~120s)

Odds scraping must stop when:

Timer ≤ 10 seconds, OR

Any match becomes LIVE

LIVE state lasts ~35 seconds only

These constraints must be enforced strictly.

⚽ LIVE Matches & Goals

LIVE detection is irreversible

LIVE immediately stops all odds scraping

Goal Watcher is active only while LIVE

Each goal minute is recorded once

Goal data is append-only

No inference or reconstruction is allowed.

📊 Results & Standings

Scraped every 30 minutes

Read-only

Must not interfere with live rounds

Update existing records only

🔄 State Management

Each match must follow this state machine:

NOT_STARTED → ODDS_SCRAPED → LIVE → FINISHED


Rules:

One-way transitions only

State is derived strictly from DOM evidence

No assumptions, no predictions

🤖 AI-Assisted Development

If using an AI coding assistant:

You must use AI_ASSISTANT_PROMPT.md

The prompt must not be altered

The AI is allowed to generate and debug code

The AI is not allowed to redesign the system

Any AI-generated code that violates the workflow is invalid.

❌ Forbidden Actions

Scraping odds after LIVE

Retrying forbidden operations

Using fixed delays instead of events

Guessing match or goal state

Deleting or overwriting historical data

Redesigning the workflow

“Optimizing” timing rules

✅ Definition of Done

A change is considered complete only if:

Popup is always handled correctly

Odds are scraped only at valid times

LIVE detection is immediate and reliable

Goal events are accurate and non-duplicated

Multi-league execution is isolated

Restarts do not corrupt data

All rules in PROJECT_WORKFLOW.md are respected

📌 Final Statement

This project is intentionally strict.

If you are unsure whether an action is allowed:

Do nothing and preserve data integrity.

That is always the correct choice.
