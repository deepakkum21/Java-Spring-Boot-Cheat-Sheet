# Database Sharding — System Design Interview Study Guide

**Source:** *Database Sharding Explained for Beginners (with Hands-On Labs)* (`https://www.youtube.com/watch/WpXmMxIgzdU`)[cite: 1]

---

## 1. When & Why We Need Sharding

* **Baseline (Single DB):** A single app server + single database (`users`, `chirps`, `likes` tables) works well at small scale (hundreds of users)[cite: 1].
* **Vertical Scaling Ceiling:** Scaling up (renting a bigger machine) hits hardware/cloud limits once traffic reaches millions of users[cite: 1].
* **Read Replicas Help Reads, Not Writes:**
  * Read replicas hold copies of data and offload read traffic (e.g., opening profiles)[cite: 1].
  * **Why writes stay on the primary:** Concurrent writes to different nodes cause race conditions and conflicting state (e.g., two simultaneous likes from `99` both writing `100` instead of `101`, or conflicting updates `x = 9` vs `x = 10`)[cite: 1]. Because all writes hit the primary, write throughput hits a single-machine bottleneck[cite: 1].
* **Horizontal Scaling (Sharding):** Splitting rows across multiple independent database instances (**shards**) with the **same schema** so multiple primaries share write and read load[cite: 1].

---

## 2. Choosing a Shard Key (5 Core Properties)

The **shard key** is the column used to assign a row to a shard[cite: 1]. Changing it later is expensive because existing rows must be re-evaluated and potentially migrated across shards[cite: 1].

1. **High Cardinality:** Many distinct values so data can scale across many shards without skew (e.g., `user_id` vs. `country` where high-population countries overload shards while small ones sit nearly empty)[cite: 1].
2. **Even Distribution:** Values spread evenly over time without creating a write hotspot on one shard (e.g., `signup_year` funnels all new signups into the current year's shard, whereas sequential `user_id` with modulo/hashing spreads new rows across shards)[cite: 1].
3. **Access Pattern Alignment:** Matches common query patterns to avoid **scatter-gather** (querying all shards and merging results)[cite: 1]. Example: if queries fetch all posts by a user, shard by `user_id`, not `post_id`[cite: 1].
4. **Immutability:** The shard key value should never change[cite: 1]. If a shard key changes (e.g., `username`), the row's target shard can change, requiring data movement and risking partial failures mid-copy[cite: 1].
5. **Collocation:** Keeps related data across tables on the same shard (e.g., sharding `users`, `chirps`, and `likes` by `user_id` so a user's profile, posts, and likes are co-located for fast single-shard reads)[cite: 1].

---

## 3. Sharding Strategies

| Strategy | How It Works | Best For | Key Trade-off / Bottleneck |
| :--- | :--- | :--- | :--- |
| **Hash Sharding** | Apply a deterministic hash function to the shard key, then `hash % num_shards`[cite: 1]. | Even distribution and point/user-key lookups[cite: 1]. | Range queries are inefficient; naive `N` changes cause heavy **resharding** (~80% movement going from 4 to 5 shards in the example)[cite: 1]. |
| **Range Sharding** | Assign contiguous value ranges (e.g., date ranges like Jan–Mar, Apr–Jun) to shards[cite: 1]. | Range-heavy queries (e.g., transactions by date range)[cite: 1]. | Hotspots on the active/latest range (e.g., today's transactions all hit the newest shard)[cite: 1]. |
| **Directory Sharding** | Maintain a lookup/directory table mapping keys/tenants to specific shards[cite: 1]. | Asymmetric tenants/groups (e.g., isolating a 50,000-user enterprise customer onto its own shard)[cite: 1]. | Extra lookup hop on every request; directory itself is a critical dependency/SPOF if not made fast and highly available[cite: 1]. |
| **Geographic (Two-Level) Sharding** | Level 1: route by region/country; Level 2: shard within region by `hash(user_id)`[cite: 1]. | Data residency/compliance laws and low regional latency[cite: 1]. | Uneven regional sizes require sub-sharding within each region[cite: 1]. |

* **Hashing Note:** Avoid randomized per-process hashes (like Python's default `hash()` across restarts)[cite: 1]. Use a deterministic hash function (e.g., via `hashlib` or database-supported hashed sharding) so inputs map consistently across restarts and machines[cite: 1].

---

## 4. Routing Layer Placement

The **routing layer** computes/resolves the target shard and forwards the request[cite: 1].

* **In-App / Client / Microservices:** Lowest latency (direct connection to shard)[cite: 1]. Downside: shard-count changes require updating and deploying routing logic consistently across every service[cite: 1].
* **Proxy / Router Tier:** Centralized routing logic (e.g., a proxy layer in front of shards)[cite: 1]. Downside: adds one network hop and can become a bottleneck/SPOF unless scaled with multiple proxy instances[cite: 1].
* **Database-Level Routing:** The database handles forwarding when a request hits any node[cite: 1]. Downside: less custom routing flexibility; tied to database capabilities[cite: 1].

---

## 5. Handling Hotspots & The Celebrity Problem

A **hotspot** occurs when one key/shard receives disproportionate traffic (e.g., a celebrity with 40M followers overloading one shard)[cite: 1].

1. **Dedicated Shard (Directory Override):** Route the celebrity's `user_id` to a dedicated shard via a routing rule[cite: 1].
2. **Caching:** Serve high-volume read traffic from a cache ahead of the database so reads do not hit the shard[cite: 1].
3. **Key Salting (for Write Hotspots):** Append a salt suffix (e.g., `500-1` through `500-10`) to hot write keys so writes hash across multiple existing shards[cite: 1].
   * **Trade-off:** Reading aggregated counts (e.g., total likes) requires reading and summing across all salted keys[cite: 1]. Apply salting only to hot keys, not all users[cite: 1].

---

## 6. Resharding, Consistent Hashing & Virtual Nodes

* **Resharding:** Moving data between shards when adding/removing shards[cite: 1]. With naive modulo (`hash % N`), changing `N` remaps most keys[cite: 1].
* **Consistent Hashing:**
  * Place the hash space on a circular **hash ring** and place shards on the ring[cite: 1].
  * Hash the key to a point on the ring and walk **clockwise** to the first shard[cite: 1].
  * Adding or removing a shard only remaps keys in the affected arc of the ring, keeping most keys untouched[cite: 1].
* **Virtual Nodes (vnodes):** Map each physical shard to multiple points (virtual nodes) around the ring[cite: 1].
  * Improves load balance across shards[cite: 1].
  * Distributes a failed or newly added shard's key range across multiple neighbor shards rather than dumping it onto a single shard[cite: 1].

---

## 7. Quick Interview Cheat Sheet

* **Why not just add read replicas for write scaling?** Replicas scale reads, not writes; concurrent writes across replicas risk conflicting updates/lost increments, so writes stay centralized on the primary[cite: 1].
* **How do you pick a shard key?** Check cardinality, even distribution, query/access patterns (avoid scatter-gather), immutability, and collocation of related tables[cite: 1].
* **How do you fix a celebrity write/read hotspot?** Isolate via directory rule, cache hot reads, and salt hot write keys (while aggregating across salted keys on read)[cite: 1].
* **Why use consistent hashing with virtual nodes?** Minimizes data movement during scale-out/scale-in and spreads load and failover impact evenly across shards[cite: 1].