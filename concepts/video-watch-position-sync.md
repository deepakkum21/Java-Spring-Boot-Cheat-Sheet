# System Design: Handling High-Frequency Writes & Replication Lag (Watch Position Sync)

![](./img/redis-video-jumpback.gif)

## 1. The Problem Statement

During peak hours, a user switches from watching a video on their **Mobile** app to their **TV**. Upon resuming on the TV, the video jumps back by **4 minutes**.

---

## 2. Root Cause Analysis & Math

- **Current Architecture:** The client app saves the user's watch position directly to the Primary Database every **10 seconds**. The TV app reads the watch position from a **Read Replica**.
- **Peak Load Calculation:**
  - Concurrent Viewers: $600,000$
  - Write Frequency: $1\text{ write} / 10\text{ seconds}$ per user
  - Total Write Throughput:

    $$
    \frac{600,000}{10} = 60,000\text{ writes/second (WPS)}
    $$

- **The Bottleneck (Replication Lag):** The read replica must replay every write from the primary database. At $60,000\text{ WPS}$, writes arrive faster than the replica can process and index them, causing the replica to fall **4 minutes behind**. When the TV reads from the replica, it gets stale data.

---

## 3. Naive Solution & Trade-off

- **Idea:** Reduce the save frequency from every 10 seconds to every **2 minutes** ($12\times$ fewer writes, dropping load to $5,000\text{ WPS}$).
- **Trade-off:** Degraded User Experience (UX). Users will routinely lose up to 2 minutes of watch progress whenever they switch devices or resume playback.

---

## 4. The Key Insight

Ask: _"Out of those 60,000 writes per second, how many actually get read?"_

- **Answer:** Only the **latest** one. Every previous position is overwritten 10 seconds later and never used.
- **Takeaway:** We are hammering a disk-backed database with massive write amplification for **ephemeral state**.

---

## 5. Optimal Solution: In-Memory State + Event-Driven Persistence

### Step 1: Move High-Frequency Updates to Redis

- Keep the **10-second** heartbeat updates, but write them to **Redis** instead of the primary database.
- Both Mobile and TV read the latest watch position directly from Redis.
- **Why Redis handles $60,000\text{ WPS}$ easily:**
  - It simply overwrites a value in RAM ($O(1)$).
  - No heavy B-tree indexing or synchronous disk I/O per update.
  - **Result:** No database replication lag; instant cross-device sync.

### Step 2: Persist to the Database Only on Lifecycle Events

Persist the watch position from the client (or Redis) to the durable primary database only when meaningful state transitions occur:

1. User **pauses** the video.
2. User **closes or backgrounds** the app.
3. The **video/episode ends**.

---

## 6. Key Interview Takeaways & Bonus Talking Points

- **Golden Rule:** _Never write data to a durable database if it is going to be overwritten in seconds._
- **Pattern Name:** This is a variation of **Write-Behind (Write-Back) Caching** / **Ephemeral State Offloading**.
- **Handling Edge Cases (Great for Senior+ Interviews):**
  - _What if the user's phone battery dies or the app crashes before a pause/close event?_ -> The latest position (within 10 seconds) is still safely in Redis. You can run a lightweight background worker to asynchronously flush dirty keys from Redis to the DB periodically (e.g., every few minutes) or when a TTL expires.
  - _Memory Management:_ Set a **TTL** (e.g., 24 hours) on Redis watch-position keys so inactive users don't consume RAM indefinitely.
