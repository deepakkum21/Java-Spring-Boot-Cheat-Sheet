# System Design Interview: Preventing Artificial Surge Manipulation (Uber)

## 1. Problem Statement

**Scenario:** At a high-demand location like an airport, there are **500 drivers** physically present in the waiting area. However, **450 drivers** intentionally turn off their Uber apps simultaneously.

**The Exploit:**

* **Actual Supply:** 500 drivers
* **Perceived Supply:** 50 drivers online
* **Current Demand:** 400 riders
* **Result:** Uber’s dynamic pricing algorithm detects a severe supply-demand mismatch and triggers **Surge Pricing**.
* Once the surge multiplier increases, the 450 drivers turn their apps back on simultaneously to capture high-fare rides.

**Interview Question:**

> *"How would you design a system to detect and prevent drivers from artificially inflating surge pricing at airports?"*

---

## 2. Solution 1: Airport Virtual Queue (FIFO)

The most effective way to eliminate the exploit is to remove the driver's **financial incentive** to go offline.

### How It Works

1. **Geofencing & Queue Entry:** When a driver enters the designated airport waiting zone, they are placed into a First-In, First-Out (FIFO) virtual queue (e.g., Driver 1 gets position #1, Driver 500 gets position #500).
2. **State Tracking:** Ride requests are strictly dispatched to the drivers at the front of the queue.
3. **Penalty for Going Offline:** If a driver (e.g., at position #300) goes offline and returns 10 minutes later after a surge begins, they **do not** reclaim position #300. They are sent directly to the **back of the queue** (position #500+).

### Why It Works

* Drivers who attempt to game the system by going offline lose their wait time and priority.
* By the time they reach the front of the queue again, the surge has likely subsided.
* *Note: This is a real-world mechanism actively used by Uber at major airports.*

---

## 3. Solution 2: Anomaly Detection (Mass Off-On Patterns)

While a virtual queue handles dispatch fairness, the **pricing engine** itself needs to distinguish between a genuine supply drop and coordinated manipulation.

### Example Timeline of an Attack

* **10:00 AM:** 420 drivers online (Normal state)
* **10:10 AM:** 20 drivers online (Coordinated mass log-off)
* **10:15 AM:** Surge pricing activates
* **10:20 AM:** 400 drivers come back online simultaneously

### System Design: Anomaly Scoring

Individual drivers going offline is normal behavior; 400 drivers doing it simultaneously is a statistical anomaly. We can build a real-time **Anomaly Detection Pipeline** that monitors the following signals:

* **Concurrency:** Number of drivers going offline within the same narrow time window.
* **Offline Duration:** How long drivers stay offline before logging back in.
* **Location Telemetry:** Density of drivers physically inside the airport geofence vs. online status.
* **Historical Behavior:** Baseline driver supply patterns for that specific airport, day, and time.
* **Surge Correlation:** Sudden spikes in re-activations immediately following a surge multiplier increase.

### Actionable Outcome

The system calculates a real-time **Anomaly Score** for the geofenced zone:

* **Low Score:** Genuine driver shortage $\rightarrow$ Proceed with normal surge pricing.
* **High Score:** Artificial shortage detected $\rightarrow$ **Freeze or cap the surge multiplier** until supply normalizes, preventing the exploit from paying off.

---

## 4. Quick Summary for Your Interview

| Approach | Layer | Core Mechanism | Goal |
| :--- | :--- | :--- | :--- |
| **Virtual FIFO Queue** | Dispatch / Marketplace | Lose queue spot upon going offline | Remove driver incentive |
| **Anomaly Detection** | Pricing Engine | Track mass off-on patterns & score them | Prevent false surge triggers |