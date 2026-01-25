# Database Design – Timer-Based Web Scraper

This database is designed for a **time-critical web scraping system**
where data must be collected within a strict **2-minute round window**
and finalized before a **10-second cutoff**.

The system supports **parallel scraping agents**, ensures **data integrity**,
and scales to high-frequency market updates.

---

## Core Design Principles

- **Round-based scraping**
- **Hard time cutoff enforced at database level**
- **Append-only data storage**
- **Agent accountability**
- **Selector-locked market scraping**
- **Partition-ready for scalability**

---

## Scrape Round Model

Each scrape cycle is represented as a **scrape round**.

- Duration: 120 seconds
- Cutoff: last 10 seconds
- All data must belong to a round
- Late data is rejected automatically

---

## Data Flow

