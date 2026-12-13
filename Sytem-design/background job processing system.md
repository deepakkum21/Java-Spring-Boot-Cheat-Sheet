# Background Job Processing System — Interview Study Guide

**Source:** _Database Sharding Explained for Beginners (with Hands-On Labs)_ (`https://youtube.com/shorts/xc4nXaKQp7s?si=eD8EsUCKY1-7otly`)

## 1. Evolution & Failure Modes

- **Version 1 — Synchronous / Naive Approach:**
  - Account setup saves the user in the DB, synchronously calls the email service, and returns confirmation only after sending.
  - _Failure mode:_ A slow email service (e.g., 2s latency) blocks the user with a loading screen, and an email failure/outage fails the entire signup request.

- **Version 2 — Asynchronous Queue + Transactional Outbox:**
  - Account setup saves the user, responds quickly, enqueues a job (e.g., SQS), and background workers process jobs asynchronously.
  - _Dual-write failure mode:_ If the DB commit succeeds but the process crashes before pushing to the queue, the account exists without a welcome email.
  - _Fix (Transactional Outbox):_ Write the job into an `outbox` table inside the **same database transaction** as the account record so either both commit or neither does. A separate relay/publisher process reads the outbox and pushes jobs to the queue.

- **Version 3 — Visibility Timeout & Idempotency:**
  - _Worker crash failure mode:_ Deleting a job immediately upon dequeue loses the job if the worker crashes mid-send.
  - _Fix (Visibility Timeout):_ Hide the job for a set window (e.g., 30s) instead of deleting it immediately; delete only after completion. If the worker crashes before completion, the job reappears after timeout for another worker.
  - _At-Least-Once & Duplicate Risk:_ If a worker sends the email and crashes before deleting/acknowledging the job, another worker retries it, causing duplicate emails.
  - _Fix (Idempotency):_ Attach a unique job ID; workers record processed IDs upon completion and skip already-seen job IDs.

- **Version 4 — Retries & Dead Letter Queue (DLQ):**
  - Transient or invalid/unreachable recipient issues can cause repeated failures.
  - Retry a bounded number of times (e.g., ~5 attempts) rather than retrying forever or dropping silently.
  - Move persistently failing jobs to a **Dead Letter Queue (DLQ)** where engineers can inspect root causes, fix issues, and replay jobs.

---

## 2. Interview Quick Takeaways

- **Why decouple with a queue:** Protects user-facing signup latency and availability from slow or failing downstream side effects (like sending emails).
- **How to prevent lost jobs on enqueue:** Use the **Transactional Outbox** pattern rather than dual-writing to DB and queue outside a single transaction.
- **How to prevent lost jobs on worker crash & avoid duplicates:** Combine **visibility timeouts** (at-least-once delivery) with **idempotent workers** keyed by unique job IDs.
- **How to handle poison/repeatedly failing jobs:** Cap retries and route persistent failures to a **DLQ** for investigation and replay.
