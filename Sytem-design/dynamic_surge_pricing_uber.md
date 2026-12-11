# System Design Interview Guide: Dynamic Surge Pricing (Uber)

Dynamic surge pricing balances real-time supply and demand by raising prices in undersupplied areas—encouraging price-sensitive riders to wait and incentivizing nearby drivers to relocate. In a system design interview, the challenge is building a **low-latency, geo-distributed, fault-tolerant streaming pipeline** that avoids price oscillation, gaming, and revenue loss during failures.

---

## 1. Requirements & Capacity Estimation

### Core Requirements

| Category | Requirement | Design Implication |
| :--- | :--- | :--- |
| **Functional** | Compute real-time surge multiplier per geo-zone | Continuous stream processing (sliding windows) |
| | Serve fare estimates and lock quoted prices | Short-lived signed tokens / TTL cache |
| | Broadcast surge heatmaps to drivers | Coarse-grained polygon/hex push or polling |
| | Enforce regulatory caps & emergency overrides | Dynamic config / geofenced kill-switches |
| | Audit trail for billing disputes & ML training | Immutable append-only event log |
| **Non-Functional** | **Read Latency:** $< 50\text{ ms}$ p99 for quote checks | In-memory serving (Redis + local L1 cache) |
| | **Freshness:** $15\text{--}60\text{ sec}$ recalculation lag | Near real-time Flink/Spark Streaming (not synchronous) |
| | **Availability:** High ($99.99\%$, **AP over CP**) | Fail-open to stale/baseline prices; never block bookings |
| | **Consistency:** Eventual for heatmaps; strong for quote-to-book | Quote lock prevents charging more than shown |

### Back-of-the-Envelope Scale (Global Peak)
* **Active Drivers (Supply):** 5M concurrent drivers sending GPS pings every 4 seconds $\approx \mathbf{1.25\text{M writes/sec}}$.
* **Rider Signals (Demand):** App opens ("eyeballs"), destination inputs, and booking requests $\approx \mathbf{500\text{K--1M events/sec}}$.
* **Active Geo-Cells (H3 Res 8):** $\sim 500\text{K}$ active urban hexagons globally at peak.
* **Memory Footprint for Serving:** Each cell stores `(h3_index, multiplier, additive_surge, updated_at, metadata)` $\approx 64\text{ bytes}$. $500\text{K} \times 64\text{ bytes} \approx \mathbf{32\text{ MB}}$ per active snapshot—trivial to fit entirely in Redis and even replicate in local application memory.

---

## 2. High-Level Architecture & Core Algorithms

```text
[Driver App (GPS)] ──┐
[Rider App (Demand)]─┼─► [API Gateway] ─► [Kafka (partitioned by City/Parent H3)]
[Weather / Events] ──┘                                 │
                                                       ▼
                                         [Stream Processor (Apache Flink)]
                                         • Deduplicate rider signals
                                         • Stateful sliding windows (e.g., 5m window, 30s slide)
                                         • Compute effective Supply & Demand per H3 cell
                                                       │
                                                       ▼
                                         [Pricing & Smoothing Engine]
                                         • Base formula / ML model
                                         • Spatial smoothing (H3 k-ring neighbors)
                                         • Temporal smoothing (EMA + hysteresis)
                                         • Regulatory caps & emergency kill-switch
                                                       │
                    ┌──────────────────────────────────┼──────────────────────────────────┐
                    ▼                                  ▼                                  ▼
         [Redis Cluster (Serving)]         [Heatmap Fan-out Service]         [ClickHouse / S3 (Audit)]
         • Key: surge:{h3_res8}            • WebSocket / SSE / Polling       • Immutable price history
         • Replicated per region           • Coarser hexes for UI            • ML retraining & disputes
                    │
                    ▼
          [Pricing Service Pods] ◄─── Local L1 Cache (5–10s TTL)
          • Computes final fare
          • Issues HMAC-signed quote_token (TTL: 2–5 min)
```

### Spatial Indexing: Why Uber H3?

| Approach | Shape | Adjacency | Suitability for Surge |
| :--- | :--- | :--- | :--- |
| **Geohash** | Rectangle | 8 neighbors (4 edge, 4 diagonal at different distances) | Poor for smoothing; distortion near poles/equator |
| **Quadtree** | Adaptive Squares | Uneven neighbor sizes across boundaries | Great for nearest-driver search, complex for gradient math |
| **Uber H3** | **Hexagon** | **6 equidistant neighbors** | **Ideal.** Uniform distance simplifies spatial smoothing and eliminates corner artifacts |

* **Resolution choice:** Typically **H3 Resolution 8** (average area $\approx 0.74\text{ km}^2$, edge $\approx 461\text{ m}$) for dense cities, falling back hierarchically to **Resolution 7** ($\approx 5.16\text{ km}^2$) or **Resolution 6** in sparse suburbs.

### Demand, Supply & Smoothing Math

1. **Weighted Demand ($D_t$):** Not all rider actions represent equal intent.
   $$D_t = 0.2 \cdot N_{\text{app\_open}} + 0.6 \cdot N_{\text{dest\_entered}} + 1.0 \cdot N_{\text{ride\_requested}}$$
2. **Effective Supply ($S_t$):** Include idle drivers and those finishing a trip within 2–3 minutes inside the hex.
   $$S_t = N_{\text{idle}} + 0.5 \cdot N_{\text{dropping\_off\_soon}}$$
3. **Laplace-Smoothed Ratio (avoids divide-by-zero):**
   $$R_t = \frac{D_t}{S_t + \alpha}$$
   (where $\alpha$ is a prior constant tuned by hex resolution, e.g., $\alpha = 3$).
4. **Spatial Smoothing (k-ring averaging):** Blend a hex's raw multiplier $M_{\text{raw}}(h)$ with its 6 immediate neighbors ($k=1$ ring):
   $$M_{\text{spatial}}(h) = 0.6 \cdot M_{\text{raw}}(h) + 0.4 \cdot \frac{1}{6} \sum_{n \in \text{neighbors}(h)} M_{\text{raw}}(n)$$
5. **Temporal Smoothing (EMA):** Dampen sudden spikes between recalculation windows:
   $$M_t = \beta \cdot M_{\text{spatial}, t} + (1 - \beta) \cdot M_{t-1} \quad (\text{e.g., } \beta = 0.3)$$

---

## 3. API Design & Quote Locking

### Key Endpoints
* **`POST /v1/pricing/estimate`**: Takes `(user_id, pickup_lat_lng, dropoff_lat_lng, vehicle_type)`. Maps pickup to H3, reads surge from L1/Redis, computes fare, and returns:
  ```json
  {
    "base_fare": 120.0,
    "surge_multiplier": 1.6,
    "estimated_total": 192.0,
    "currency": "INR",
    "quote_token": "eyJhbGciOiJIUzI1NiJ9...",
    "expires_at": "2026-12-05T14:32:00Z"
  }
  ```
* **`POST /v1/rides/book`**: Takes `(quote_token, pickup_lat_lng, dropoff_lat_lng, payment_method)`. Verifies the signature, expiration, and that the coordinates haven't shifted outside the quoted cell before dispatching.
* **`GET /v1/drivers/heatmap?bbox=...`**: Returns compressed H3 cell IDs and multipliers for the driver's viewport.

### Stateless vs. Stateful Quote Locking
* **Stateless (HMAC / JWT signed token):** Zero DB writes on every fare check (critical when 90% of quotes don't convert to rides). The Pricing Service verifies the HMAC signature and `exp` timestamp in memory.
* **When to add state:** Store a hash of the `quote_id` in Redis *only upon booking* (or if single-use enforcement is required) to prevent replay attacks where a user reuses an old low-surge token inside its TTL window.

---

## 4. Interviewer Counter-Questions & Strong Answers

### Geo, Math & Marketplace Dynamics

**Q1: The "Boundary Cliff" Problem — What if a rider walks 10 meters across the street and the surge drops from 2.5x to 1.2x?**
* Apply **spatial smoothing** across H3 $k$-ring neighbors ($k=1$ and $k=2$) using a Gaussian decay kernel so multipliers form a smooth gradient rather than discrete steps.
* For even finer precision at request time, perform **bilinear/barycentric interpolation** between the nearest hex centroids based on the user's exact GPS coordinates.

**Q2: Price Thrashing (Oscillation) — High surge draws all drivers into Hex A and scares away riders. Surge crashes to 1.0x, drivers leave, and surge spikes again. How do you stop this?**
* Use **temporal smoothing (EMA)** so prices move gradually rather than snapping instantly.
* Add **hysteresis (deadbands)**: only publish a new multiplier if $|M_{\text{new}} - M_{\text{old}}| \ge 0.1\text{x}$, and enforce a minimum step duration (e.g., 60–120 seconds).
* Feed **en-route drivers** heading toward Hex A into the supply formula so the algorithm anticipates incoming supply before they physically cross the boundary.

**Q3: Cold Start / Sparse Rural Areas — A rural hex has 1 rider and 0 drivers. Does your formula return $\infty$?**
* Add **Laplace smoothing** ($S + \alpha$) to prevent division by zero.
* Enforce a **minimum demand threshold** (e.g., require $\ge 5$ unique requests in 5 minutes before triggering surge).
* **Hierarchical fallback:** If an H3 Res 8 hex has insufficient data, walk up the H3 tree to its parent Res 7 or Res 6 cell until the sample size is statistically significant.

**Q4: Driver Heatmap Lag — A driver drives 10 minutes toward a red 3.0x zone on the map, arrives, and it's 1.0x. Drivers lose trust and churn.**
* Power driver heatmaps with **predictive surge** (forecasting demand 5–15 minutes ahead using historical time-series + live trend velocity), not just trailing ratios.
* Implement **sticky surge bonuses**: once a driver enters a surged hex, lock that additive bonus (e.g., `+$4`) onto their account for their next accepted trip, even if they drift slightly outside or the surge dips.

---

### Fraud, Abuse & Signal Quality

**Q5: Driver Collusion — 50 drivers at an airport simultaneously go offline to trigger an artificial 3.0x surge, then all log back in. How do you detect and prevent this?**
* **Detect anomalous offline velocity:** If a cluster of idle drivers goes offline within seconds in the same hex without accepting trips or losing cell connectivity, flag the drop as artificial.
* **Slow supply decay:** Decay suddenly vanished drivers over 3–5 minutes instead of removing them instantly from $S_t$.
* **Airport FIFO queue mechanics:** Force drivers into a virtual queue; going offline resets their position to the back, eliminating the financial incentive to toggle.
* **Behavioral penalties:** Temporarily disqualify drivers from receiving surge bonuses if their account frequently toggles offline right before a spike and online right after.

**Q6: Double-Counting & Frustrated Refreshes — One rider checks the fare 20 times in a minute. Doesn't that look like 20 riders?**
* **Deduplicate by `user_id`** inside the Flink sliding window per H3 cell (keep only the *highest-intent* event per user in that window).
* For extreme memory efficiency at mega-scale, use **HyperLogLog** sketches per `(h3_cell, intent_type)` if approximate unique counts ($\sim 1\%$ error) are acceptable.
* Filter out scraper bots via rate limiting, TLS/device fingerprinting, and auth token checks upstream at the API Gateway.

**Q7: Quote Tampering & Stale Quotes — A user sees 1.2x, waits 4 minutes while surge rises to 2.5x, or edits the HTTP payload to send `1.0x`.**
* Never trust client-supplied prices. The client submits only the **HMAC-signed `quote_token`**.
* Check `exp` timestamp (typically 2–3 minutes during high volatility, up to 5 minutes normally). If expired, return `409 Conflict (PRICE_UPDATED)` with the refreshed fare and require explicit user re-confirmation.
* Include a **distance tolerance check**: if the user changes the pickup pin by $> 200\text{ m}$ (or moves into a different surged hex), invalidate the quote.

---

### Distributed Systems, Scale & Failures

**Q8: Hot Partitions (Stadium / Concert / New Year's Eve) — 50,000 people exit a stadium at once. All events share the same H3 key and overwhelm one Kafka partition and Flink worker.**
* **Write path (Flink):** Use **two-phase aggregation (salting)**. Append a random salt (`0..N-1`) to the H3 key for Stage 1 local deduplication/counting across $N$ workers, then strip the salt in Stage 2 to sum the $N$ partial aggregates.
* **Read path (Serving):** Put a **local in-memory L1 cache** (5–10 second TTL) inside every Pricing Service pod. Because surge only updates every 30–60 seconds, 50K QPS for the stadium hex hits pod RAM instead of hammering a single Redis shard.

**Q9: Pipeline Outage — Flink crashes or Redis becomes unreachable. Do we reject ride bookings?**
* **No — fail open.** Booking availability beats pricing optimality. Use a tiered fallback chain:
  1. **L1/Redis Stale Value:** Accept cached surge up to 5–10 minutes old (with a soft cap).
  2. **Historical Baseline:** Look up precomputed `(h3_cell, day_of_week, 15min_bucket)` medians stored locally or in a backup KV store.
  3. **Hard Default (`1.0x`):** If everything fails, charge base fare so rides still flow and log an alert for on-call.

**Q10: Global Multi-Region Architecture — How do you handle cross-continent latency and split-brain?**
* **Shard strictly by City / Mega-Region (Cell-based architecture).** Surge in Bengaluru has zero mathematical dependency on London.
* Deploy isolated `Kafka -> Flink -> Redis -> Pricing Service` stacks per geographic region. Cross-region replication is only needed asynchronously to a central data warehouse for global analytics and ML training.

**Q11: Clock Skew & Out-of-Order Events — Mobile GPS packets arrive 45 seconds late due to a tunnel.**
* Use **Event Time** (with **Watermarks** in Flink) rather than Processing Time, allowing a bounded out-of-order delay (e.g., 10–15 seconds).
* Drop events arriving past the allowed lateness—for real-time surge, 2-minute-old GPS data reflects the past and would corrupt current supply counts. (Sanity-check client timestamps against server ingest time to ignore devices with misconfigured clocks.)

---

### Business, Ethics & Modern Evolution

**Q12: Disasters & Regulatory Caps — A cyclone or transit strike spikes surge to 12x, causing PR backlash and legal violations.**
* Maintain a low-latency **Policy & Guardrails Service** synced to Flink/Pricing Engine with:
  * **Hard regulatory caps** per city/vehicle class (e.g., max `1.5x` or `2.0x` as mandated in several Indian states).
  * **Automated anomaly alerts** when city-wide average surge exceeds a threshold (e.g., $> 2.5\text{x}$ for 10 minutes).
  * **Manual kill-switch / Geofenced override:** Ops draws a GeoJSON polygon (converted to H3 cells) to immediately freeze surge at `1.0x` inside an emergency zone.

**Q13: Upfront Pricing vs. Pure Multiplier — Does Uber still just multiply base fare by `1.8x`?**
* Modern ride-hailing apps largely decouple **rider price** from **driver pay** using **route-based upfront pricing**:
  * ML models factor in pickup surge, *destination* demand (sending a driver to a dead zone costs more), real-time traffic ETA, and price elasticity.
  * Drivers often see **additive dollar/rupee surges** (e.g., `+₹80`) rather than multipliers, which prevents short trips from being unappealing compared to long trips during peak hours.