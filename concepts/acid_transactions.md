# ACID Transactions — Database Interview Study Guide

> **Interview Strategy:** Don't just recite what A-C-I-D stands for. For each letter, explain **what breaks in production without it** and **how the database engine prevents it**, then tie in isolation trade-offs and a concrete production example.

![](./img/acid1.png)

![](./img/acid2.png)

---

## 1. Visual Overview: The 4 Failure Stories & DB Guarantees

```text
+---------------------------------------------------------------------------------------------------+
|                                   ACID FAILURE STORIES & FIXES                                    |
+---------------+-----------------------------------------+-----------------------------------------+
|   PROPERTY    |         WHAT BREAKS WITHOUT IT          |         HOW THE DATABASE PREVENTS IT    |
+---------------+-----------------------------------------+-----------------------------------------+
| A · Atomicity | Money debited from Account A, server    | All-or-nothing transactions. On crash/  |
|               | crashes before crediting Account B.     | error, partial changes are undone       |
|               | ₹100 vanishes into thin air.            | (InnoDB undo log; Postgres MVCC + WAL   |
|               |                                         | keeps uncommitted versions invisible).  |
+---------------+-----------------------------------------+-----------------------------------------+
| C ·           | Application bug writes a negative       | Schema & integrity constraints enforced |
| Consistency   | balance or an order for a non-existent  | before commit: CHECK (balance >= 0),    |
|               | user_id.                                | FOREIGN KEY, UNIQUE, NOT NULL.          |
|               |                                         | (Distinct from CAP "C" = linearizable   |
|               |                                         | reads across replicas).                 |
+---------------+-----------------------------------------+-----------------------------------------+
| I · Isolation | Two concurrent users read seat A7 as    | Isolation levels + Row Locks / MVCC     |
|               | "available" at the exact same time and  | snapshots control what concurrent       |
|               | both book the last seat.                | transactions can observe.               |
+---------------+-----------------------------------------+-----------------------------------------+
| D ·           | App returns "Payment Successful", power | Write-Ahead Log (WAL / redo log) is     |
| Durability    | cuts immediately after, and the committed| flushed (fsync) to disk BEFORE commit   |
|               | row disappears on restart.              | is acknowledged; replayed on recovery.  |
+---------------+-----------------------------------------+-----------------------------------------+
```

---

## 2. How Internals Work Under the Hood (WAL, Undo/MVCC & Locking)

```text
  Client Transaction: BEGIN; UPDATE accounts SET bal = bal - 100 WHERE id = 'A'; ... COMMIT;
         │
         ├──► [1. Atomicity & Isolation (MVCC / Undo Logs)]
         │      • Postgres: Writes new row tuple with tx_id; invisible to others until committed.
         │      • MySQL InnoDB: Writes pre-image to Undo Log to roll back if aborted.
         │
         ├──► [2. Consistency (Constraint Verification)]
         │      • DB validates CHECK, FOREIGN KEY, UNIQUE, NOT NULL rules.
         │      • Any violation triggers automatic ROLLBACK.
         │
         └──► [3. Durability (Write-Ahead Logging / WAL)]
                • Sequential append to WAL/Redo Log on disk BEFORE returning "COMMIT OK".
                • If power fails right after COMMIT, crash recovery replays WAL to restore state.
```

---

## 3. SQL Isolation Levels & Read Anomalies

### Read Anomalies Explained

- **Dirty Read:** Reading uncommitted data written by another transaction that later rolls back.
- **Non-Repeatable Read:** Reading the same row twice within one transaction and getting different values because another committed transaction updated/deleted it in between.
- **Phantom Read:** Re-running the same range `SELECT ... WHERE ...` query within one transaction and seeing newly inserted (or deleted) rows committed by another transaction.

### SQL Standard Matrix

| Isolation Level      |  Dirty Read   | Non-Repeatable Read | Phantom Read  | Notes / Engine Defaults                                                          |
| :------------------- | :-----------: | :-----------------: | :-----------: | :------------------------------------------------------------------------------- |
| **Read Uncommitted** |   Possible    |      Possible       |   Possible    | Postgres treats this as _Read Committed_ (never allows dirty reads).             |
| **Read Committed**   | **Prevented** |      Possible       |   Possible    | **Default in PostgreSQL** (each statement sees a fresh snapshot).                |
| **Repeatable Read**  | **Prevented** |    **Prevented**    |  Possible\*   | **Default in MySQL InnoDB**. \*Postgres snapshot isolation also blocks phantoms. |
| **Serializable**     | **Prevented** |    **Prevented**    | **Prevented** | Strictest; prevents write skew via locks or serialization checks.                |

### Concurrency Race Condition vs. Row Locking (`SELECT ... FOR UPDATE`)

```text
  WITHOUT ROW LOCK (Read Committed):                WITH ROW LOCK (SELECT ... FOR UPDATE):
  ──────────────────────────────────                ──────────────────────────────────────
  Tx 1                    Tx 2                      Tx 1                    Tx 2
   │                       │                         │                       │
   ├─ SELECT seat A7       │                         ├─ SELECT seat A7       │
   │  (status = FREE)      ├─ SELECT seat A7         │  FOR UPDATE (LOCKED)  ├─ SELECT seat A7
   │                       │  (status = FREE)        │                       │  FOR UPDATE (WAITS...)
   ├─ UPDATE seat=BOOKED   │                         ├─ UPDATE seat=BOOKED   │
   ├─ COMMIT               ├─ UPDATE seat=BOOKED     ├─ COMMIT (Releases) ──►├─ Wakes up, sees BOOKED
   │                       ├─ COMMIT ❌ DOUBLE BOOK! │                       ├─ Aborts / Picks new seat ✅
```

---

## 4. High-Impact Interview Soundbites

### The Senior-Level Trade-Off Line

> _"Isolation isn't free. Serializable is the safest, but it adds locking contention or serialization failures that require client retries, reducing throughput. In practice, I keep the database's default isolation level and explicitly lock only the hot rows."_

### Ready-to-Say Real-World Example (Double Booking Fix)

> _"In a ticket booking system running on Read Committed, two concurrent transactions both read seat A7 as available and caused a double booking. I fixed it at two layers: first, I locked the target seat row during checkout using `SELECT ... FOR UPDATE` so concurrent requests serialize on that specific seat; second, I added a `UNIQUE (show_id, seat_id)` constraint on the bookings table as a database-level safety net to reject any duplicate insert."_

---

## 5. Common Follow-Up Questions & Crisp Answers

### Q1. What is MVCC (Multi-Version Concurrency Control)?

- Writers create a **new version** of a row rather than overwriting data in place, while each transaction reads from a consistent point-in-time **snapshot**.
- **Benefit:** Readers never block writers, and writers never block readers.
- **Cleanup:** Obsolete row versions are reclaimed asynchronously in the background (via `VACUUM` in PostgreSQL or undo log purging in MySQL InnoDB).

### Q2. What is a deadlock, and how do you handle or prevent it?

- **Cause:** Transaction $T_1$ holds a lock on Row $X$ and waits for Row $Y$, while Transaction $T_2$ holds Row $Y$ and waits for Row $X$—forming a cycle.
- **Resolution & Prevention:**
  1. The database deadlock detector automatically detects the cycle and aborts one victim transaction.
  2. **Canonical lock ordering:** Always lock rows/tables in a consistent deterministic order (e.g., ascending `id`).
  3. Keep transactions short and avoid external network calls inside transactions.
  4. Implement bounded retry logic in application code for deadlock/serialization errors.

### Q3. Optimistic vs. Pessimistic Locking — when do you use each?

| Approach                | Mechanism                                                                                                                                                                                            | Best Used When                                                                                                                     |
| :---------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------- |
| **Pessimistic Locking** | Acquires an exclusive lock upfront (`SELECT ... FOR UPDATE`) before modifying data.                                                                                                                  | **High contention** (frequent conflicts on hot rows, e.g., flash-sale inventory or seat booking) where retries would be expensive. |
| **Optimistic Locking**  | Reads without locking, then checks a `version` (or timestamp) column on write: `UPDATE items SET qty = qty - 1, version = version + 1 WHERE id = ? AND version = ?`. If `0` rows are updated, retry. | **Low contention** (rare conflicts, e.g., user profile updates) where avoiding lock overhead maximizes throughput.                 |

### Q4. Can you achieve ACID across microservices?

- Not with a single local database transaction.
- **Two-Phase Commit (2PC):** Coordinates commits across services/databases, but holds locks across network round-trips—blocking and fragile at scale.
- **Saga Pattern (Preferred):** Breaks a distributed workflow into a sequence of **local ACID transactions**. Each step publishes an event (reliably via the **Transactional Outbox** pattern) to trigger the next step, and failures trigger **compensating transactions** to undo prior steps.

### Q5. What is Write Skew?

- A concurrency anomaly permitted under **Snapshot Isolation** (e.g., PostgreSQL `Repeatable Read`): two concurrent transactions read the same overlapping dataset, each updates a **different** row, and together they violate a business invariant.
- _Classic Example:_ A hospital rule requires at least 1 doctor on call. Both Dr. A and Dr. B query `COUNT(*) WHERE on_call = true` (seeing `2`), then Dr. A sets `Dr. A = false` while Dr. B sets `Dr. B = false`. Neither modified the same row, so both commit—leaving `0` doctors on call.
- **Fix:** Use `Serializable` isolation, materialize a lockable parent/shift row (`SELECT ... FOR UPDATE`), or enforce constraints where possible.

---

## 6. Quick Engine Reference Cheatsheet

- **PostgreSQL:** Default isolation = `Read Committed`; `Repeatable Read` uses Snapshot Isolation (blocks phantom reads, still susceptible to write skew unless `Serializable` / SSI is used).
- **MySQL (InnoDB):** Default isolation = `Repeatable Read` (uses MVCC + next-key gap locking on locking reads to prevent phantoms).
- **Crash Recovery:** Both PostgreSQL (WAL) and MySQL InnoDB (Redo Log) enforce write-ahead logging—flushing log records to durable storage before acknowledging `COMMIT`.
