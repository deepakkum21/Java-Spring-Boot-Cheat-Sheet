# Connection Pooling: Interview Cheat Sheet

## 1. Why Connection Pooling Exists

Opening a fresh connection per query fails at scale in three ways:

1. **High setup cost:** TCP/TLS handshakes, auth, and (in PostgreSQL) a new backend process taking a few MB of RAM. _Benchmark cited: 20 clients ran 495 short txns vs. 9,042 when reusing connections (~18x–20x more work)._
2. **Connection limits & spikes:** Databases cap concurrent connections (e.g., PostgreSQL default `100` with `3` reserved for superuser/admin; MySQL default `151`; small managed instances like small RDS MySQL around `~60`). Exceeding the limit causes `"too many connections"` errors.
3. **Horizontal scaling multiplies connections:** Adding app servers (or multi-process web servers like Puma, or serverless functions like AWS Lambda) multiplies total open connections without coordination.

---

## 2. How a Connection Pool Works

- Pre-opens a set of connections and lends them out per request/transaction, then returns them to stay open.
- **Bounded waiting:** When all connections are busy, requests queue up to a **wait timeout** (e.g., **30s** default in HikariCP), failing fast if exceeded.
- **Why pools should stay small:** Beyond a DB's active compute/CPU capacity (the throughput **"knee"**), more concurrent connections cause context switching, lock contention, and cache thrashing—making queries slower.

---

## 3. Sizing Math & Hold Time Trap

### Little's Law (App / Demand Side)

$$\text{Connections Needed} \approx \text{Requests/sec (RPS)} \times \text{Connection Hold Time (sec)}$$

- Example: `50 RPS` $\times$ `0.1s` hold time = `5` connections (keep headroom for bursts).

### DB Rule of Thumb (Starting Point Only)

- Classic PostgreSQL rule of thumb: `(CPU cores × 2) + effective_spindles/disks` (disks = `0` if data fits in memory; e.g., 4 cores + 1 disk $\approx$ `9–10`). Always load-test on modern hardware/SSDs.

### Critical Trap: Long Hold Times

- Never keep a DB transaction open while calling slow external services (like a 2s payment HTTP call). A `2s` hold time at `50 RPS` jumps from ~`5` connections to `100+`.
- **Rule:** Do external/slow calls **outside** the transaction; hold the connection only while actively using the DB.

---

## 4. Three Pool Failure Modes & Guardrails

1. **Connection Leaks:** Exceptions skip returning a connection $\rightarrow$ pool starves while DB is idle. _Fix:_ Enable **leak detection** (e.g., in HikariCP) and always close/return in `finally`/try-with-resources.
2. **Stale / Dead Connections:** Network or DB closes an idle connection silently $\rightarrow$ next borrower gets an error. _Fix:_ Idle validation/ping checks + **max lifetime** set slightly shorter than DB/firewall/proxy idle timeouts.
3. **Pool Deadlock:** Requests acquire 1 connection and wait for a 2nd from the _same_ pool (e.g., main query + audit log). _Fix:_ Avoid nested borrows from one pool, or size floor above `(threads × (k - 1)) + 1` where `k` is max simultaneous connections per thread.

---

## 5. Multi-Server & Serverless: Shared Poolers

Total DB connections $\approx$ `servers × processes_per_server × pool_size` (plus separate pools per **read replica** and **shard**; e.g., Notion had to shard its poolers too).

Put a **shared pooler** between app servers and the DB:

- **PgBouncer** (PostgreSQL) or **AWS RDS Proxy** (recommended for AWS Lambda).
- **Real-world impact:** RevenueCat used PgBouncer to cut ~`1,200` app connections down to ~`100` DB connections.

### Pooling Modes

- **Session mode:** Client holds a real DB connection for the entire client session (doesn't solve high idle/concurrent connection counts).
- **Transaction mode:** Client gets a real DB connection only for one transaction, then releases it immediately. Much higher multiplexing, with two caveats:
  1. **Session state:** `SET`, `LISTEN`, session advisory locks, and unpooled prepared statements can break or behave unexpectedly across transactions (RDS Proxy may pin a connection when session state is used, reducing sharing).
  2. **Not a magic compute scaler:** A pooler queues and caps connections—it doesn't increase DB CPU/I/O capacity.

---

## 6. 4-Step Interview Walkthrough

1. **App-level pools:** Mention small per-app pools with wait timeout, leak detection, and max lifetime.
2. **Size & shorten hold time:** Estimate via `RPS × hold time`; keep external calls (payments/APIs) outside transactions.
3. **Add a shared pooler at scale:** For many servers or serverless (Lambda), sum total connections and place **PgBouncer / RDS Proxy** in **transaction mode** in front (noting session-state caveats).
4. **Account for replicas & shards:** Each read replica or shard has its own connection limit and pool.
