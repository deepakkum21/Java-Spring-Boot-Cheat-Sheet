# System Design Interview: URL Shortener (10M Writes / 1B Reads per Day)

> A structured interview guide covering capacity estimation, short-code generation, multi-layer caching, CDN offloading, deletion/invalidation, and common follow-up cross-questions.

---

## 1. Requirements & Capacity Estimation

**Problem Statement:** Design a URL shortener (like TinyURL / Bitly) that handles:

* **Writes (New URLs):** $10\text{ million/day}$
* **Reads (Redirects):** $1\text{ billion/day}$
* **Read-to-Write Ratio:** **$100 : 1$** (heavily read-dominant)

### Quick Back-of-the-Envelope Math

| Metric | Calculation | Result |
| :--- | :--- | :--- |
| **Average Write QPS** | $10^7 / 86{,}400$ | $\approx 116\text{ writes/sec}$ |
| **Average Read QPS** | $10^9 / 86{,}400$ | $\approx 11{,}574\text{ reads/sec}$ |
| **Peak Read QPS** (e.g., viral link) | 10M clicks / 60s | $\approx 166{,}667\text{ reads/sec}$ (on a *single* key) |
| **5-Year URL Volume** | $10^7 \times 365 \times 5$ | $\approx 18.25\text{ billion URLs}$ |
| **Storage (5 Years)** | $18.25 \times 10^9 \times \sim500\text{ bytes}$ | $\approx 9.1\text{ TB}$ |

---

## 2. Core Data Model

A single table storing the mapping between the generated short code and the original long URL:

```sql
CREATE TABLE url_mappings (
    short_code    VARCHAR(7) PRIMARY KEY, -- Indexed & unique
    original_url  TEXT NOT NULL,
    created_at    TIMESTAMP NOT NULL,
    expires_at    TIMESTAMP NULL,
    user_id       BIGINT NULL
);
```

---

## 3. Short Code Generation & Collision Handling

* **Approach:** Generate a **7-character random string** using Base62 characters (`a-z`, `A-Z`, `0-9`).
* **Total Keyspace:**

  $$
  62^7 = 3{,}521{,}614{,}606{,}208 \approx \mathbf{3.5\text{ trillion}}
  $$

  This easily covers $18.25\text{ billion}$ URLs over 5 years (less than $0.6\%$ utilization).
* **Handling Collisions:** Add a **`UNIQUE` constraint** (or `PRIMARY KEY`) on `short_code`. If an `INSERT` fails due to a duplicate key violation, catch the error and retry with a newly generated code.

---

## 4. Redirect Flow & Multi-Layer Caching Strategy

When a user opens a short URL (`https://sho.rt/aB3x9Zp`), the server looks up the original URL and responds with an **HTTP `302 Found`** redirect.

### Why We Can't Hit the DB Directly

At $1\text{ billion}$ redirects/day ($100\times$ more reads than writes), hitting the database on every request wastes I/O and creates a scaling bottleneck.

### Layer 1: Redis (Application Cache)

* Cache popular short-code-to-URL mappings in **Redis** using a **Cache-Aside** pattern.
* With a Pareto distribution (80/20 rule), caching the top 20% of daily active URLs absorbs the vast majority of database reads.

### Layer 2: CDN (Edge Cache for Hot Keys)

* **The Viral Link Problem:** A celebrity shares a short link that gets **10 million clicks in 1 minute** ($\approx 166\text{k req/sec}$). Even a Redis cluster can suffer from a **hot-key bottleneck** on a single shard.
* **The Solution:** Cache the **`302` redirect response** at the **CDN edge** (`Cache-Control` headers). Subsequent clicks are served directly from edge PoPs worldwide and **never reach our origin servers or Redis**.

---

## 5. Deletion & Cache Invalidation

When a user deletes a short URL:

1. Delete the mapping from the **database**.
2. Invalidate (delete) the key from **Redis**.
3. Trigger a **CDN purge** for that short URL path.
4. Any subsequent request returns **`404 Not Found`**.

---

## 6. High-Value Interview Follow-Up Questions

### Q1: Why `302 Found` instead of `301 Moved Permanently`?

* **`301` (Permanent):** Browsers cache the redirect indefinitely on the client side. Future clicks bypass our server entirely, which saves bandwidth/load **but breaks click analytics** and makes **deletion/URL updates unreliable**.
* **`302` (Temporary):** Forces the browser to check with our server/CDN on every click (unless cached with an explicit TTL), giving us **accurate analytics**, **A/B testing**, and **safe deletion/expiration**.
* *Interview takeaway:* Use `302` (with short CDN TTL if needed) when analytics or deletion matter; use `301` only if you want zero analytics and maximum client-side caching.

---

### Q2: Random Base62 with retries works at first, but what happens when the table grows to billions of rows?

* As the table fills up, **collision probability rises**, causing extra DB round-trips per write.
* **Alternative 1: Distributed Counter + Base62 Encoding** Use a globally unique auto-increment ID (e.g., **Snowflake ID**, or range-allocated chunks from **ZooKeeper / etcd / DB sequence**). Convert the integer ID to Base62. This guarantees **zero collisions** and no retry loops. *(Security note: Sequential IDs are predictable—add a random permutation/bit-shuffling step if you want to prevent enumeration.)*
* **Alternative 2: Key Generation Service (KGS)** A dedicated service pre-generates millions of unique random 7-character keys in the background and stores them in a `unused_keys` table/queue. App servers grab keys in batches, giving **randomness + zero runtime collisions**.

---

### Q3: How do you protect against a "Hot Key" inside Redis *before* the CDN warms up?

* **Local In-Memory Cache (L1):** Keep a tiny LRU cache (e.g., Caffeine / Guava) inside each API server with a short TTL (e.g., 5–30 seconds) to absorb sudden spikes before they hit Redis.
* **Request Coalescing (Singleflight):** If 10,000 requests miss Redis for the same key simultaneously (**cache stampede**), only let **1** request query the database while the other 9,999 wait for that result.

---

### Q4: How do you prevent Cache Penetration (attackers requesting non-existent short codes)?

If someone spams random invalid codes, every request misses the CDN and Redis and hits the database.

* **Negative Caching:** Cache `404` responses in Redis/CDN with a short TTL (e.g., 1–5 minutes).
* **Bloom Filter:** Maintain a compact Bloom filter of existing short codes in memory/Redis to reject definitely non-existent codes before touching the DB.

---

### Q5: How would you handle deletion if CDN purge propagation takes a few seconds or fails?

* **Soft Delete + Eventual Consistency:** Mark `is_deleted = true` in the DB first, return `404` at origin, keep CDN TTLs short (e.g., 1–5 minutes for mutable links), and run purge retries asynchronously via a queue (e.g., Kafka/SQS) so temporary CDN API failures don't leave deleted links live forever.
* **Race Condition on Delete:** If a read fetches the URL right before a delete commits and writes the stale URL back to Redis after invalidation, use **delete-then-update ordering** or a **short versioned TTL** on Redis writes.

---

### Q6: How would you add Click Analytics without slowing down redirects?

* **Never write click counts synchronously to the DB** on the redirect path.
* Push lightweight click events (`short_code`, `timestamp`, `country`, `referrer`, `user_agent`) asynchronously to **Kafka** (or fire-and-forget log pipelines).
* Aggregate counts via a stream processor (e.g., Flink / Kafka Streams) or periodic batch jobs into an OLAP store (ClickHouse, BigQuery, or batched DB updates).
* *Note:* If redirects are cached at the CDN, parse **CDN edge logs** asynchronously to keep analytics accurate.

---

### Q7: How would you scale the database beyond a single node?

* Since we only look up by `short_code` (key-value access pattern), **sharding by `short_code`** (using consistent hashing) spreads both reads and writes evenly.
* A **NoSQL key-value store** (e.g., DynamoDB, Cassandra) also fits naturally here because there are no complex joins—only `PUT(short_code -> url)` and `GET(short_code)`.

---

## 7. Quick Architecture Summary

```text
User Browser
    │
    ▼
[ CDN Edge ]  ──(Cache Hit: 302 Redirect)──► Absorbs viral spikes (10M clicks/min)
    │
    │ (Cache Miss)
    ▼
[ Load Balancer ]
    │
    ▼
[ Stateless App Servers ] ──(Async Event)──► [ Kafka ] ──► [ Analytics Pipeline ]
    │
    ├──► [ Redis Cluster ] (Cache-Aside for popular mappings)
    │         │ (Cache Miss)
    │         ▼
    └──► [ Primary DB (Sharded SQL / DynamoDB) ] (Source of Truth)
```