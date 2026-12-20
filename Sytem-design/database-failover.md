# Database Interview Question: Primary Database Crash & Failover

![](./img/db-failover.png)

## 🎯 The Scenario

> _"It's 2:00 a.m. and your primary database server has crashed. You planned for this and have a read replica. What do you do?"_

### ⚠️ The Interview Trap

**Do NOT answer:** _"Immediately promote the replica to be the new primary."_

### 💡 The Core Insight

When the primary dies, **your application is not completely dead**:

- **Reads still work:** Users can still read data from the replica.
- **Writes are paused:** Writes always go to the primary, never to replicas.

Because the system is in a degraded (read-only) state rather than a total outage, you can afford a few minutes to execute a **safe, staged failover** rather than rushing and corrupting your data.

---

## 📊 Visual Diagrams

### 1. The 4-Stage Failover Workflow

```mermaid
flowchart TD
    A[🚨 2:00 AM: Primary DB Crashes] --> B{System Status}
    B -->|Reads| B1[✅ Serving from Replica]
    B -->|Writes| B2[❌ Failing / Paused]

    B2 --> S1[Stage 1: Check Replication Lag]
    S1 --> S1a[Assess data loss window<br/>Plan disk recovery if needed]

    S1a --> S2[Stage 2: Cut Off Old Primary]
    S2 --> S2a[Shut down / Network block<br/>Prevents Split-Brain]

    S2a --> S3[Stage 3: Promote Replica]
    S3 --> S3a[Run promote command<br/>Replica now accepts writes]

    S3a --> S4[Stage 4: Re-point Application]
    S4 --> S4a[Update single DB Endpoint / Proxy<br/>1 change instead of 40 app servers]

    S4a --> Z[✅ Full Read/Write Restored]
```

### 2. Why Stage 2 Matters: Preventing Split-Brain

```mermaid
graph LR
    subgraph "❌ Split-Brain (Dangerous)"
        App1[App Servers] -->|Writes A| OldP[Old Primary<br/>Woke Back Up]
        App1 -->|Writes B| NewP[Promoted Replica<br/>New Primary]
        OldP -.->|Data Diverges!| NewP
    end

    subgraph "✅ Clean Failover (Safe)"
        App2[App Servers] --> Endpoint[Single DB Endpoint / Proxy]
        Endpoint -->|All Writes| NewP2[Promoted Replica<br/>New Primary]
        Endpoint -.->|Blocked / Fenced| OldP2[Old Primary<br/>Shut Down]
    end
```

---

## 🛠️ The 4-Stage Failover Process

### Stage 1: Check Replication Lag

- **Why:** Most replicas use asynchronous replication—the primary confirms a write to the user first, then ships the change to the replica. Under normal load, lag is milliseconds; under heavy load, it can be several seconds.
- **Action:** Query the replica to see how far behind it was when the primary died (both **PostgreSQL** and **MySQL** track this).
- **Impact:**
  - If lag = `0`, you lost nothing.
  - If lag > `0`, you now know the exact time window of missing data. You can flag critical missing writes (like payments) immediately and attempt to recover them later from the dead primary's disk, rather than finding out from angry customers next week.

### Stage 2: Cut Off (Fence) the Old Primary

- **Why:** Crashed servers have a habit of rebooting and coming back online. If the old primary wakes up and starts accepting writes again while the replica is also accepting writes, you get a **Split-Brain** scenario.
- **The Danger of Split-Brain:** Two databases both believe they are the primary. Data diverges in two directions simultaneously, which is far worse and harder to fix than downtime.
- **Action:** Guarantee the old primary can never accept writes again by shutting the machine down, revoking its network access, or using fencing mechanisms (often called **STONITH** — _Shoot The Other Node In The Head_).

### Stage 3: Promote the Replica

- **Why:** Now that you know your data loss window and have eliminated the risk of split-brain, it is safe to make the replica the new primary.
- **Action:** Execute the promotion command.
  - _PostgreSQL example:_ `pg_ctl promote` (or `SELECT pg_promote();`)
  - _MySQL example:_ `STOP REPLICA; RESET REPLICA ALL;` and disable `read_only`.
- **Result:** The replica transitions out of read-only mode and begins accepting writes.

### Stage 4: Re-point the Application

- **Why:** Your application servers are still trying to send writes to the dead primary's address.
- **Action:** Update the database connection target to the newly promoted primary.
- **Best Practice to Mention:** Teams put a **single endpoint** (e.g., a DNS record, Load Balancer, or DB Proxy like PgBouncer/ProxySQL/RDS Proxy) in front of the database. This makes failover **1 configuration change** instead of redeploying 40 application servers.

---

## 🗣️ 30-Second Interview Summary

> _"I wouldn't blindly promote the replica because reads are still working and rushing risks data corruption. Instead, I'd follow four stages: first, **check replication lag** to quantify any potential data loss; second, **fence/cut off the old primary** at the network or power level to prevent a split-brain scenario if it reboots; third, **promote the replica** to accept writes; and fourth, **re-point the application**—ideally by updating a single proxy or DNS endpoint rather than individual app servers."_

---

## 🚀 Bonus Follow-Up Questions to Prepare For

1. **How do you prevent data loss completely?**
   - _Answer:_ Use **synchronous replication** (primary waits for replica confirmation before acknowledging the write), though this trades off write latency and availability.
2. **How do you automate this in production?**
   - _Answer:_ Mention high-availability orchestrators like **Patroni** (for PostgreSQL) or **Orchestrator** (for MySQL), which use consensus stores (etcd/Consul/ZooKeeper) to handle leader election and fencing automatically.
3. **What do you do after failover is complete?**
   - _Answer:_ Provision a new replica to restore redundancy, investigate the root cause of the crash, and recover any missing writes from the old primary's WAL/binlogs if lag was non-zero.
