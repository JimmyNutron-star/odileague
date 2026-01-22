# Virtual Sports Scraper – Master Workflow Specification

## 1. Purpose

This document defines the **complete, authoritative workflow** for the Virtual Sports Scraper. It is the single source of truth for system behavior and must be followed exactly during implementation.

Primary goals:
- Scrape all odds **before matches begin**
- Capture live goal events accurately
- Preserve data integrity under strict timing constraints
- Operate across multiple leagues and markets simultaneously
- Prevent irreversible data loss or corruption

---

## 2. Core Principles (Non‑Negotiable)

1. Odds are **lost forever once a match starts**
2. Missing data is acceptable; corrupted data is not
3. Match state transitions are **one‑way only**
4. All writes must be **idempotent (update, never overwrite)**
5. LIVE indicators and timers are treated as **hard triggers**
6. No component may assume or infer state without DOM evidence

---

## 3. High‑Level System Components

The system is composed of the following independent but coordinated components:

1. **Page Session Manager (Popup Handler)**
2. **Timer Watcher (Round Controller)**
3. **League Controllers (one per league)**
4. **Market Scrapers (one per market per league)**
5. **Live Match Watcher**
6. **Goal Watcher**
7. **Results Scraper (scheduled)**
8. **Standings Scraper (scheduled)**
9. **Central State Manager**
10. **Data Storage Layer (UPSERT‑only)**

---

## 4. Page Session Manager (Popup & Reload Authority)

### Responsibility

This component runs **before all others**.

It is responsible for handling a **full-screen roadblock popup** that appears on every page load or reload.

The popup structure is:
- Root container: `<div class="roadblock">`
- Close button container: `<div class="roadblock-close">`
- Actual close control: `<div class="roadblock-close"><button>...</button></div>`

### Required Behavior

- Detect the presence of `<div class="roadblock">`
- Locate the close button inside `.roadblock-close button`
- Click the button to dismiss the popup
- Confirm the popup has been removed from the DOM
- Verify the page is fully interactive

### Rules

- No other component may run until the roadblock popup is closed
- Popup handling must be safe to run repeatedly
- Popup handling must re-run after **every reload**
- Popup handling must never assume dismissal without DOM confirmation

Failure to close the popup invalidates all downstream logic.

---

## 5. Timer Watcher (Round Controller)

### Responsibility

- Monitor the round timer on the main page
- Detect **round start (≈120s)** and **round end**

### Rules

- Initial odds scraping may only begin **at the start of a new round**
- Odds scraping must stop when:
  - Timer reaches **10 seconds remaining**, OR
  - Any match becomes LIVE

The timer resets every **2 minutes** and is authoritative.

---

## 6. League Controllers (Parallel Execution)

### Responsibility

- One controller per league in the league selector
- Operate **simultaneously and independently**

Each league controller:
- Waits for round start confirmation
- Launches market scrapers in parallel
- Tracks match states for its league only

No league may block another.

---

## 7. Market Scrapers (Parallel, Time‑Bound)

### Scope

Markets include:
- 1X2
- GG/NG
- Double Chance
- All markets available via dropdown (26+)

### Rules

- Markets may be scraped **in parallel**
- All odds scraping must finish **before 10 seconds remaining**
- Odds scraping must stop immediately when a match goes LIVE
- Markets are scraped **once per round**

Odds must be stored immediately and never re‑requested after LIVE.

---

## 8. Live Match Watcher

### Trigger Element

```
<div class="live active">LIVE <span>MM'</span></div>
```

### Behavior

- Detects when a match becomes LIVE
- LIVE state lasts **~35 seconds only**
- LIVE detection immediately:
  - Stops all odds scraping
  - Activates Goal Watcher

LIVE is a **hard, irreversible transition**.

---

## 9. Goal Watcher (Event‑Based)

### Trigger Source

Live match DOM section containing goal minute markers:

- Each `<span>` with a minute (e.g., `37'`) represents a goal event

### Rules

- Only active while match is LIVE
- Each goal minute is recorded **once**
- Goal data is append‑only
- No inference of goals is allowed

If LIVE window closes, goal scraping stops.

---

## 10. Match Completion Rule

Once a match is played:
- Odds are permanently unavailable
- No retries are allowed
- System must **not attempt recovery**

The correct behavior is to preserve existing data and move on.

---

## 11. Results & Standings Scrapers

### Schedule

- Run every **30 minutes**

### Rules

- Read‑only operations
- Update existing records only
- Must not interfere with live rounds

---

## 12. Central State Manager

### Responsibility

- Maintain authoritative state per match:
  - NOT_STARTED
  - ODDS_SCRAPED
  - LIVE
  - FINISHED

### Rules

- State transitions are one‑way
- State is derived only from DOM evidence

---

## 13. Data Storage Rules

- All writes use UPSERT semantics
- No deletions
- No overwrites of historical events
- Restarting the scraper must not corrupt state

---

## 14. Failure Handling Philosophy

- Prefer skipping over guessing
- Prefer partial datasets over corrupted ones
- Log and continue

---

## 15. Final Authority Statement

This document defines system reality.

If an implementation decision conflicts with this workflow, **the workflow wins**.

No optimization, shortcut, or redesign is permitted without revising this document.

