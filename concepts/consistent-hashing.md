# Consistent Hashing vs. Modulo Sharding — Interview Study Guide

**Source:** _Database Sharding Explained for Beginners (with Hands-On Labs)_ (`https://youtube.com/shorts/AIuZExZFHNU?si=-bLDfAORM-ScU6Cu`)

## 1. The Problem with Modulo Sharding (`user_id % N`)

- **Initial Setup:** Splitting 50 million users across 4 shards using `user_id % 4` (`10 % 4 = 2` for Alan; `13 % 4 = 1` for John).
- **Adding a Shard Breaks Mappings:** Changing from 4 to 5 shards changes the divisor to `5` (`10 % 5 = 0` for Alan; `13 % 5 = 3` for John).
- **Operational Impact:** Almost all existing data must be physically migrated across machines when adding a shard—creating massive network/I/O overhead (e.g., moving billions of photos) and downtime risk.

---

## 2. How Consistent Hashing Works (Clock / Ring Analogy)

- **Ring Setup:** Map shards onto a circular space (like a 12-hour clock, e.g., shards placed at `12:00`, `3:00`, `6:00`, and `9:00`).
- **Key Placement & Lookup:** Hash a user's ID to a position on the ring and move **clockwise** to the first shard encountered.
  - _Example:_ If Alan's ID maps to `2:00`, walking clockwise hits `3:00` first, so he is assigned to that shard.
- **Adding a New Shard:** Place the new shard on the ring (e.g., at `10:30`).
  - Only keys in the affected arc (between `9:00` and `10:30`) now hit the new shard first and move.
  - Keys outside that arc (like Alan at `2:00` still hitting `3:00`) remain untouched, minimizing data movement.

---

## 3. Interview Quick Takeaways

- **Core Benefit:** Minimizes data migration when scaling out (or in) shards compared to `hash(key) % N`.
- **Interview Follow-Up to Know:** Pure ring placement can still create uneven shard sizes or hotspots if shards are spaced unevenly—production systems typically use **virtual nodes** (multiple ring positions per physical shard) to balance load and failover evenly.
