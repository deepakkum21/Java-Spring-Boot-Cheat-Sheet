# Stock Market Trading Application — System Design (Interview Revision)

> **Core Problem:** How to handle thousands of orders per second while guaranteeing that the **same shares are never sold twice** (zero race conditions / double-spending).

---

## 1. High-Level Architecture Diagram

```text
                        [ PART 1: BROKER (Parallel Processing) ]
                               (e.g., Zerodha, Robinhood)

   +----------+       +---------------+       +------------------------+
   | User App | ----> | Load Balancer | ----> | Order Servers (1..N)   |
   |  (John)  | <---- |               |       | - Check balance        |
   +----------+  Ack  +---------------+       | - Reserve $2,000       |
        ^                                     +-----------+------------+
        |                                                 | (Async)
        | Trade Event                                     v
   +----+------------+                        +------------------------+
   | Event Publisher |                        |     Message Queue      |
   +----+------------+                        +-----------+------------+
        ^                                                 |
        |                                                 v
        |                                     +------------------------+
        |                                     | Order Forwarding Svc   |
        |                                     +-----------+------------+
        |                                                 |
========|=================================================|=====================
        |                                                 v
        |               [ PART 2: STOCK EXCHANGE (Sequential / Lock-Free) ]
        |                          (e.g., Nasdaq, NYSE)
        |
        |                                     +------------------------+
        |                                     |       Sequencer        |
        |                                     | (Assigns Seq #1, #2..) |
        |                                     +-----------+------------+
        |                                                 |
        |                                   +-------------+-------------+
        |                                   |                           |
        |                                   v (Write-Ahead)             v (Strict Order)
        |                      +------------------------+  +------------------------+
        |                      |  Append-Only Log File  |  |    Matching Engine     |
        |                      |    (On Disk - WAL)     |  | (Single Thread / RAM)  |
        |                      |  *Crash Recovery*      |  |                        |
        |                      +------------------------+  |  [Order Book: AAPL]    |
        |                                                  |  Buy List  | Sell List |
        |                                                  | (Max Heap) |(Min Heap) |
        |                                                  +------------+-----------+
        |                                                               |
        +----------------------- Trade Execution Event -----------------+
```

---

## 2. Two-Part Architecture Breakdown

| Layer | Examples | Processing Model | Primary Goal |
| :--- | :--- | :--- | :--- |
| **Broker** | Zerodha, Robinhood | **Parallel / Asynchronous** | High throughput, fast user response, balance validation |
| **Exchange** | Nasdaq, NYSE | **Strictly Sequential (per stock)** | Fairness (FIFO), data consistency, zero double-selling |

---

## 3. End-to-End Flow (Example: John buys 10 AAPL @ \$200)

### Phase A: Broker Side

1. **Load Balancer:** Distributes thousands of concurrent incoming orders across multiple stateless servers (e.g., Server 5).
2. **Pre-Trade Validation:** Server 5 checks John's balance and **reserves \$2,000** immediately.
3. **Async Queueing:** Order is pushed to a **Message Queue**. The server immediately returns an *"Order Received"* acknowledgment to John's app without waiting for trade execution.
4. **Forwarding:** A separate worker service pulls orders from the queue and sends them to the exchange.

### Phase B: Exchange Side

1. **Sequencer:** Assigns a strictly increasing sequence number to every incoming order to establish a deterministic **time priority** (who came first).
2. **Persistence (WAL):** A separate component writes all new and canceled orders to an **append-only log file on disk** *before* processing.
3. **Matching Engine:**
   * Operates on the **Order Book** (two sorted lists kept entirely in **RAM**):
     * **Buy List (Bids):** Highest price on top.
     * **Sell List (Asks):** Lowest price on top.
   * For John's buy order (\$200), it only checks the top of the **Sell List**.
     * If top sell $\le \$200$: Execute trade immediately.
     * Otherwise: Insert John's order into the Buy List to wait.
4. **Notification:** On trade execution, the Matching Engine emits a trade event $\rightarrow$ Broker $\rightarrow$ John's App.

---

## 4. Key Interview Talking Points (Why This Works)

* **How do we prevent selling the same shares twice?**
  * **Single-threaded Matching Engine** per stock. Because only one thread mutates the order book sequentially, race conditions between threads reading the same available shares are completely eliminated.
* **Isn't a single thread slow?**
  * **No.** With no multiple threads, there are **zero locks/mutexes** and zero context-switching overhead.
  * The entire order book lives in **RAM** (zero database queries during matching).
  * *Interview Stat:* The **LMAX** platform benchmarked a single-threaded engine at **6 million orders/second**.
* **How do we scale horizontally?**
  * **Sharding by Stock Symbol:** Run different groups of stocks on separate matching engines (e.g., `AAPL` on Engine 1, `ANTH` on Engine 2). Orders for different stocks don't contend with each other.
* **What happens if the server crashes (RAM is wiped)?**
  * **Log Replay / Event Sourcing:** Because every incoming and canceled order is written to disk in sequence before hitting the engine, the matching engine can deterministically **rebuild the entire in-memory order book** by replaying the log file from the start (or from the last snapshot).

---

## 5. Quick Revision Q&A Cheat Sheet

* **Q: Why use a Message Queue at the broker?**
  * **A:** Decouples user-facing API latency from exchange execution latency (asynchronous processing) and absorbs traffic spikes.
* **Q: How are ties broken when two buyers offer the same price?**
  * **A:** **Price-Time Priority (FIFO)** enforced by the **Sequencer's** sequence number.
* **Q: Where is the source of truth?**
  * **A:** The **Append-Only Log** on disk (the in-memory Order Book is just a fast, rebuildable state).