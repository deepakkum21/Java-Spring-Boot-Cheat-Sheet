# Disaster recovery (DR)

```
Region (Multiple)
        |
AZ Availability Zone (3-4)
        |
Data Center (Multiple)
```

---

## The entire AWS Global Infrastructure is designed with the assumption that failures are inevitable.

## The goal is to minimize downtime and continue serving users with maximum availability and minimal disruption.

![](img/disaster-recovery/1.png)

`Smaller RTO` = **need more infrastructure, Replica Region should be up and running = More costly**

`Smaller RPO` = **need more frequent data replication (continuous) = More costly**

---

# 1. Backup & Restore (Cheapest)

- `DR region is empty` and do not takes any traffic.
  - `No app server running`
  - `No DB instance running`
- J`ust DB backup files present`

![](img/disaster-recovery/2.png)

## When disaster occurs

- We need to` manually create app servers, db servers in Region2`
- `Restore the database from latest backup`
- `Promote Region2 DB as primary`
- `Repoint DNS to Region2`
- `RTO=hours`,
- `RPO=hours(depends on backup frequency)`.

---

# 2. Pilot Live

- In `DR region keep the database alive (Continuous replicated from primary)`
- But `app server remains off`.
- And `DR region do not takes any traffic`.

![](img/disaster-recovery/3.png)

## When disaster occurs

- `Boot the app servers from pre-built templates in Region2`
- `Promote Region2 DB as primary`
- `Repoint DNS to Region2`
- `RTO=10 to 30 minutes`,
- `RPO= second to minutes` (depends on replication lag).

---

# 3. Active/Passive (warm standby)

- **In DR region keeps**:
  - `App server alive` : `but at smaller scale`, so during disaster all we need to do is scale up.
  - `the database is alive` (Continuous replicated from primary)

- And `DR region do takes traffic`:
  - Some follows: say 1% traffic served from DR region.
  - Note:
    - `DR DB act as READ Replica - so Read traffic is serve from REGION2 (DR) database itself.`
    - `But if Write traffic comes to DR region, it invokes Primary Region DB instance.`

  - S`ome follows: 0% traffic from DR but time to time test DR region by making Primary region down and make DR as new Primary and serve all traffic from DR to make sure not surprises will encounter in case of actual Disaster.`

![](img/disaster-recovery/4.png)

## When disaster occurs

- `Scale the app servers (say from 2 to 10)`
- `Promote Region2 DB as primary`
- `Repoint DNS to Region2`
- `RTO= minutes`,-
- `RPO= second to minutes` (depends on replication lag).

---

# 4. Active Active

- `No concept of Primary, DR anymore`
- `Both region serves the real users all the time.`
- `If one fails, other absorb the traffic. So no downtime at all.`
- `PROBLEM`: DB sync as both region have their own DB [read & write]

![](img/disaster-recovery/5.png)

## how to resolve DB conflict or DB sync issue

- `Last write wins`
- `geo Sharding`

- `Global DB - AWS aurora`
  - `1 region Database act as PRIMARY, which takes all WRITE requests`.
  - And `other regions can serve READ requests from their DB but when WRITE request comes, they invoked Primary DB.`
