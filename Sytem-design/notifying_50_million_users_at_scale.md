# System Design: Notifying 50 Million Users in One Shot 🔔

* **Source:** [KodeKloud YouTube Short](https://www.youtube.com/shorts/uZDNJq18YL0)

* **Core Topics:** Scalability, Push Notifications, Pub/Sub Architecture, Firebase Cloud Messaging (FCM), Message Priority & TTL, Thundering Herd Problem

## 🎯 Core Problem Statement

How do you send a time-sensitive notification (e.g., a **Flash Sale alert**) to **50 million users simultaneously** without crashing your backend infrastructure?

## ❌ Approach 1: Client Polling (Why It Fails)

In a polling model, client apps repeatedly ask the server, *"Is there a new notification for me?"* every few seconds.

* **The Math & Bottleneck:**

  * If 50 million clients poll every 5 seconds, your servers must handle $10\text{ million requests per second (RPS)}$ just to check for updates.

  * Over $99\%$ of these requests return empty responses (`204 No Content` or `null`), wasting massive amounts of CPU, memory, and network bandwidth.

* **Verdict:** Does not scale for real-time mass alerts.

## ❌ Approach 2: Individual Push Requests (Unicast Loop)

Looping through 50 million user device tokens in your database and making individual API calls to a push notification provider (like FCM or APNs).

* **The Bottleneck:**

  * Making 50 million individual network calls takes too long (by the time the last user gets the alert, the flash sale might be over).

  * High I/O overhead and rate-limiting risks on your backend workers.

## ✅ Approach 3: Pub/Sub Topics via FCM (The Solution)

Instead of targeting individual device tokens, use the **Publish-Subscribe (Pub/Sub)** pattern supported natively by push services like **Firebase Cloud Messaging (FCM)**.

1. **Subscribe:** All 50 million app instances subscribe to a single shared topic (e.g., `/topics/flash-sale` or `/topics/all-users`).

2. **Publish:** Your backend sends **one single API request** to FCM targeting that topic.

3. **Fan-Out:** FCM's globally distributed infrastructure handles the heavy lifting of fanning out that single message to all 50 million subscribed devices concurrently.

## ⚙️ Delivery Optimization: High Priority & TTL

For time-critical events like a flash sale, simply publishing to a topic isn't enough—you must configure message delivery headers properly:

1. **Set Priority to `High` (Bypassing Battery Optimizations):**

   * Modern mobile OSs (like Android Doze mode or iOS Low Power Mode) batch or delay **normal-priority** notifications to conserve battery life.

   * Because a flash sale is strictly time-sensitive, marking the payload as **High Priority** instructs the OS to wake the device and display the alert immediately rather than deferring it.

2. **Configure Time-To-Live (`TTL`) for Offline Devices:**

   * By default, push services queue undelivered messages for up to 4 weeks for devices that are offline or out of network coverage.

   * If a flash sale lasts only 30 minutes, delivering a stale alert hours later when the user reconnects creates a poor user experience (and wasted clicks). Setting a **short TTL** (matching the sale window) ensures FCM drops expired messages automatically instead of delivering them to offline devices once they come back online.

## ⚠️ The Hidden Trap: The Thundering Herd Problem

Successfully delivering the notification is only half the battle. **The real risk happens seconds after the notification arrives.**

* **What Happens:** Millions of users tap the notification at the exact same moment, opening the app and triggering simultaneous API requests (e.g., loading the home feed, fetching flash sale inventory, authenticating).

* **Impact:** This sudden traffic spike—known as the **Thundering Herd Problem**—can overwhelm your backend servers, databases, and caches, causing cascading failures.

### 🛡️ How to Mitigate the Thundering Herd

When discussing this in a system design interview, always propose follow-up defenses:

1. **Staggered Delivery / Jitter:** Roll out notifications in batches (e.g., 5 million users per minute) or introduce randomized delays on the client before fetching heavy payloads.

2. **Aggressive Edge Caching (CDN):** Serve static flash-sale landing pages and product metadata directly from a CDN so requests don't hit your origin database.

3. **Rate Limiting & Load Shedding:** Protect core services using API gateways, token buckets, or queues to gracefully handle traffic bursts.

4. **Pre-warming Infrastructure:** Auto-scale compute instances and pre-warm Redis/Memcached clusters *before* triggering the topic broadcast.

## 💡 Quick Interview Takeaways

* **Never poll** for high-scale, low-frequency broadcast events.

* **Offload fan-out** to managed push infrastructure using **Pub/Sub Topics** (`1 request -> N devices`).

* **Tune payload delivery:** Use **High Priority** to bypass OS battery-saving delays and **short TTLs** so offline users don't receive expired alerts.

* **Think end-to-end:** Delivery solves *push* scale, while caching, batching, and rate-limiting solve the resulting *pull* spike (Thundering Herd).