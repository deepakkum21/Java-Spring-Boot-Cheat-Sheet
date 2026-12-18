# Redis Big Key Blocking & Lazy Free Solution

This document explains a classic production issue related to **Redis's single-threaded architecture** (Big Key Deletion Blocking) and how to resolve it using **Lazy Free**.

---

## 1. The Problem (Root Cause)

* **Single Main Thread:** Redis executes all commands sequentially on a single main thread. Normally, this is extremely fast (microseconds per command) because all data resides in RAM with no disk I/O wait.
* **Big Key Expiration:** At 12:00 AM, when a daily leaderboard (`Sorted Set`) containing 20 million players expires via TTL, Redis frees its memory **synchronously on the main thread** by default.
* **Blocking (3-Second Hang):** Deallocating memory for 20 million elements one by one takes roughly 3 seconds. During this window, the main thread is completely blocked, causing critical services sharing the same Redis instance—such as **Login** and **Wallet**—to hang.

---

## 2. The Solution: Redis Lazy Free

The **Lazy Free** feature allows Redis to immediately unlink (remove) the key from the keyspace dictionary (taking only microseconds) while offloading the heavy memory deallocation to a **background thread**. This prevents the main thread from blocking.

You can implement this in two ways:

### A. For Automatic Expiration (TTL) via `redis.conf`

Since the leaderboard expires via TTL, enable the following settings in your `redis.conf` file:

```text
# Free memory in the background when a key expires via TTL
lazyfree-lazy-expire yes

# Free memory in the background when a key is evicted due to maxmemory
lazyfree-lazy-eviction yes

# Make the DEL command behave like UNLINK (optional)
lazyfree-lazy-user-del yes
```

> **Note:** To apply this immediately without restarting Redis, run the following command in `redis-cli`:
>
> ```bash
> CONFIG SET lazyfree-lazy-expire yes
> ```

### B. For Manual Deletion (`UNLINK` instead of `DEL`)

If your application code manually deletes the leaderboard, use the non-blocking **`UNLINK`** command instead of the blocking `DEL` command:

```bash
UNLINK daily_leaderboard_key
```

---

## 3. Production Architecture Tip

In addition to enabling Lazy Free, it is a best practice to isolate workloads by placing **critical services (Login, Wallet)** and **heavy/analytical data (Leaderboards)** on separate Redis instances. This ensures that memory spikes or heavy operations on the leaderboard never impact core user authentication or payment flows.