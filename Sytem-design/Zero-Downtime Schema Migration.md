# Zero-Downtime Schema Migration (Adding a Column to a Large Table) — Interview Study Guide

**Source:** _Database Sharding Explained for Beginners (with Hands-On Labs)_ (`https://youtube.com/shorts/zKa4FXts6Go?si=Rne9c-V3uKLue3QG`)

## 1. The Problem & Why Not to Do It in One Transaction

- **Scenario:** Adding a new column to a live table with ~300 million rows under 24/7 read/write traffic with zero downtime[cite: 1].
- **Anti-Pattern:** Adding the column and updating all 300 million rows in a single large transaction[cite: 1].
- **Why It Fails:** Massive row/table locking stalls live user reads and writes, causing latency spikes, timeouts, and degraded availability[cite: 1].

---

## 2. Three-Stage Safe Rollout

Break a risky all-at-once migration into small, reversible steps[cite: 1]:

1. **Stage 1 — Add Column as Nullable (No Default):**
   - Add the column as `NULL` without a default value[cite: 1].
   - In many modern databases, this is a fast metadata-only operation that finishes in milliseconds without rewriting all 300 million rows[cite: 1].
2. **Stage 2 — Update & Deploy Application Writes First:**
   - Update application logic to populate the new column on new writes before backfilling historical data[cite: 1].
   - Backfilling old rows first is a moving target because continuous 24/7 writes keep creating unfilled rows[cite: 1].
3. **Stage 3 — Backfill Historical Rows in Throttled Batches:**
   - Run a background job updating small batches (e.g., a few thousand rows per batch)[cite: 1].
   - Pause briefly between batches, monitor database load, and back off/wait if load spikes too high[cite: 1].

---

## 3. Interview Quick Takeaways

- **Core Principle:** Replace one risky, locking migration with incremental, non-blocking stages so the database stays online continuously[cite: 1].
- **Order of Operations:** Schema change (nullable, metadata-only) $\rightarrow$ dual/new write support in app code $\rightarrow$ throttled batch backfill of existing rows[cite: 1].
