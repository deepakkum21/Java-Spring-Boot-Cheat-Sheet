# Production Readiness Checklist:

> Adapted from the YouTube Short _"Claude, mere app ko production ready bana do"_ into a structured **System Design & Backend/Frontend Interview Guide**.
>
> **Core Rollout Order (Day 1 Strategy):**
>
> 1. **SECURE + Backups** (Non-negotiable from Day 1)
> 2. **FAST + UX Polish** (Better retention & lower cost)
> 3. **SCALABLE + Deep Observability** (Introduce as traffic/users grow)

---

![](./img/tgings%20for%20production%20readiness.png)

## ⚡ 1. FAST (Performance Optimization)

| \#  | Concept                       | Interview Explanation & Why It Matters                                                                                                                                            |
| :-- | :---------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | **Redis Caching**             | Keep hot, read-heavy data in memory to cut DB load and drop latency from tens of ms to sub-ms (use Cache-Aside + TTLs).                                                           |
| 2   | **Debounce Search Box**       | Wait $200\text{–}400\text{ ms}$ after the user stops typing before firing an API request, preventing wasted backend queries on every keystroke.                                   |
| 3   | **Lazy-Load Images**          | Defer loading off-screen images (`loading="lazy"`) until near the viewport to improve initial page load and bandwidth usage.                                                      |
| 4   | **Convert Photos to WebP**    | Smaller file sizes than PNG/JPEG with comparable quality (also neutralizes embedded SVG/script upload risks when re-encoding).                                                    |
| 5   | **Paginate API Results**      | Never return unbounded lists. Use **cursor-based pagination** for large/infinite feeds and offset pagination only for small, bounded datasets.                                    |
| 6   | **Fix N+1 Queries**           | Fetching a parent list in 1 query and then querying each child in a loop ($N$ queries). Fix via `JOIN`, `IN (...)` batching, ORM `JOIN FETCH` / `include`, or GraphQL DataLoader. |
| 7   | **Enable Brotli Compression** | Compresses text assets (HTML, CSS, JS, JSON) more efficiently than Gzip at the CDN/reverse-proxy layer to reduce transfer time.                                                   |

---

## ✨ 2. LOOKS GOOD (Frontend & UX Engineering)

| \#  | Concept                         | Interview Explanation & Why It Matters                                                                                                                    |
| :-- | :------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 8   | **Skeleton Loaders**            | Show structural placeholders instead of blank screens or generic spinners to improve perceived performance while data fetches.                            |
| 9   | **Optimistic UI**               | Update the UI immediately on user action (e.g., liking a post) while the API request completes in the background—always **roll back** cleanly on failure. |
| 10  | **Prevent Layout Shifts (CLS)** | Reserve explicit `width`/`height` or `aspect-ratio` for images, ads, and async containers so content doesn't jump as it loads.                            |
| 11  | **Responsive Layouts**          | Design mobile-first using fluid grids (`flex`/`grid`) and breakpoints so interfaces adapt cleanly across screen sizes.                                    |
| 12  | **Proper Empty States**         | Handle zero-data, zero-search-result, and first-time-user states gracefully with helpful copy and a clear Call-To-Action (CTA).                           |
| 13  | **Smooth Page Transitions**     | Use lightweight CSS/GPU-accelerated transitions (`transform`, `opacity`) to keep navigation fluid without blocking the main thread.                       |

---

## 🔒 3. SECURE (Security Essentials — Day 1 Priority)

| \#  | Concept                          | Interview Explanation & Why It Matters                                                                                                            |
| :-- | :------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------ |
| 14  | **Hash Passwords with Argon2id** | Memory-hard, slow password hashing resistant to GPU/ASIC brute-force attacks (never store plaintext, MD5, or SHA-256 passwords).                  |
| 15  | **Keep API Keys on the Server**  | Never bundle secrets in frontend JS or commit them to Git; store in environment variables or a secret manager (Vault, AWS Secrets Manager).       |
| 16  | **Implement RBAC**               | Role-Based Access Control enforces _authorization_ (who can do what), preventing broken access control / privilege escalation.                    |
| 17  | **Prevent SQL Injection**        | Always use **parameterized queries / prepared statements** and allowlist dynamic identifiers like `ORDER BY` columns.                             |
| 18  | **Add Rate Limiting**            | Throttle abusive traffic by IP **and** user/account ID (e.g., Token Bucket / Sliding Window in Redis) to stop brute-force, DDoS, and cost spikes. |
| 19  | **Configure Secure Cookies**     | Set `HttpOnly` (blocks JS/XSS theft), `Secure` (HTTPS only), and `SameSite=Lax` or `Strict` (mitigates CSRF).                                     |

---

## 📈 4. SCALABLE (Architecture & Growth)

| \#  | Concept                            | Interview Explanation & Why It Matters                                                                                                                           |
| :-- | :--------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 20  | **Horizontal Scaling**             | Add more stateless app instances behind a load balancer rather than only upgrading a single machine vertically.                                                  |
| 21  | **Move Heavy Work to a Job Queue** | Offload slow tasks (emails, video encoding, PDF generation, AI calls) to **Kafka / SQS / BullMQ** so API responses stay fast.                                    |
| 22  | **Keep Servers Stateless**         | Store session/state in external stores (Redis, DB, object storage) so any server node can handle any request and be replaced freely.                             |
| 23  | **Add Load Balancing**             | Distribute incoming traffic across healthy instances (L4/L7) with health checks and automatic failover.                                                          |
| 24  | **Implement Circuit Breakers**     | Stop calling a failing downstream dependency temporarily (open $\rightarrow$ half-open $\rightarrow$ closed) to prevent cascading failures across microservices. |
| 25  | **Use Idempotency Keys**           | Attach a unique key to mutating requests (especially payments/orders) so network retries never charge or create duplicate records twice.                         |

---

## 🛟 5. RELIABLE (Observability, Testing & Operations)

| \#  | Concept                       | Interview Explanation & Why It Matters                                                                                                                           |
| :-- | :---------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 26  | **Automated Backups**         | Scheduled DB backups with **Point-in-Time Recovery (PITR)**—and periodically **test restores**, because an untested backup isn't a backup.                       |
| 27  | **Structured Logging**        | Emit JSON logs containing `trace_id`, `user_id`, `latency_ms`, and `error_code` so logs are searchable and aggregatable (ELK, Loki, Datadog).                    |
| 28  | **OpenTelemetry Tracing**     | Distributed tracing propagates trace context across services/queues to pinpoint exactly which hop caused latency or failure.                                     |
| 29  | **Set API Timeouts**          | Always configure connect + read timeouts on outbound HTTP/DB calls so hung dependencies don't exhaust your thread/connection pools.                              |
| 30  | **Add Integration Tests**     | Test real interactions across API $\rightarrow$ Service $\rightarrow$ DB/Queue boundaries (e.g., Testcontainers) to catch contract and SQL bugs unit tests miss. |
| 31  | **Automated Rollbacks**       | Pair CI/CD deployments with health/error-rate gates so bad releases automatically revert to the last known good version.                                         |
| 32  | **Monitor $p95$ API Latency** | Averages hide slow tail requests. Track **$p95$ / $p99$ latency** alongside error rates and throughput (RED/GOLDEN signals) to measure real user experience.     |

---

## 🎯 Quick Interview Framing (How to Answer "How Do You Make an App Production-Ready?")

> _"I don't over-engineer everything on Day 1. First, I lock down **Security and Reliability basics** (Argon2id, server-side secrets, RBAC, parameterized queries, rate limiting, secure cookies, timeouts, and automated backups). Next, I optimize **Performance and UX** (fixing N+1 queries, pagination, Redis caching, compression, debouncing, and skeleton/empty states). Finally, as traffic grows, I layer in **Scalability and Observability** (stateless horizontal scaling, load balancing, async queues, idempotency keys, circuit breakers, OpenTelemetry tracing, and $p95$ latency alerts)."_
