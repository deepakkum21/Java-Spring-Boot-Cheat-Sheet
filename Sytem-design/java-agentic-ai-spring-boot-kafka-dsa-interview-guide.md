# Java Agentic AI, Spring Boot, Kafka & DSA Interview Guide

> Detailed, interview-ready answers covering **Spring AI**, **Spring Boot**, **Java 21+**, **Kafka**, and **External K-Way Merge (DSA)**—including production follow-up traps and an async double-buffered `AutoCloseable` Java implementation for Q9.

---

## Agentic AI

### 1. Have you worked with Spring AI? What is `temperature`?

**Framing the experience question:** Be direct about your level of hands-on experience. If you have built with it, mention the core abstractions Spring AI provides to integrate LLMs cleanly into Java services:

* Portable client/model interfaces (`ChatClient`, `ChatModel`, `EmbeddingModel`, `VectorStore`) so you can swap providers without rewriting business logic.
* Structured outputs (mapping LLM responses directly into Java `record`s/POJOs).
* **Advisors** (middleware interceptors for RAG retrieval, chat memory, and logging).
* **Tool/function calling** (exposing Java methods to the model so an agent can query APIs or databases—using `@Tool` in Spring AI 1.0+, or function callbacks in earlier milestones).

If you haven't shipped it in production yet, bridge honestly by referencing equivalent Spring patterns (REST clients, interceptors, dependency injection) and explaining the core architecture above.

**What is `temperature`?** LLMs do not output a deterministic word; at each generation step they compute raw scores (**logits**, $z_i$) for every token in the vocabulary. **Temperature ($T$)** is a scaling hyperparameter applied inside the **softmax** step before sampling the next token:

$$
P(i) = \frac{e^{z_i / T}}{\sum_j e^{z_j / T}}
$$

* **Lower $T$ (toward `0.0`):** Sharpens the probability distribution so the highest-scoring token overwhelmingly dominates. Outputs become focused, predictable, and repeatable. At `0.0`, sampling generally acts like greedy decoding (`argmax`), though tiny variations can still occur on GPU inference due to floating-point arithmetic, batching, or Mixture-of-Experts routing.
* **Higher $T$ (e.g., `1.0` or higher):** Flattens the distribution, giving lower-ranked tokens a higher chance of being picked. Outputs become more diverse and surprising—at the cost of higher hallucination or incoherence risk. Most APIs support a range of `0.0–1.0` or `0.0–2.0`.

In Spring AI, you pass this through provider chat options (for example, `OpenAiChatOptions.builder().temperature(0.2).build()`).

> **Interview follow-up tip:** Mention **`top_p` (nucleus sampling)**, which restricts sampling to the smallest set of top tokens whose cumulative probability sums to `p`. In practice, tune **either** `temperature` **or** `top_p`, rather than tuning both aggressively together.

---

### 2. What temperature would you use for RAG, normal chat, and poetic/creative writing?

| Use Case | Typical Temperature | Why It Fits |
| :--- | :--- | :--- |
| **RAG (Retrieval-Augmented Generation)** | **`0.0 – 0.2`** (often `0.0`) | Prioritizes faithfulness to retrieved chunks, accurate citations, valid JSON/structured extraction, and low hallucination. |
| **Normal Chat / General Assistant** | **`0.5 – 0.7`** (`~0.7` is a common default) | Balances factual coherence with natural, non-repetitive phrasing across multi-turn conversations. |
| **Poetic / Creative Writing** | **`0.8 – 1.2`** (rarely above `1.2`) | Encourages richer metaphors, varied diction, and brainstorming without degrading into gibberish. |

**Agentic nuance interviewers like to hear:** Even in a friendly or creative app, use **`0.0`** for internal **agent control steps**—intent routing, classification, and tool-calling argument generation—so the agent reliably outputs valid tool schemas. Only raise the temperature on the final user-facing synthesis step if tone/variety matters. (Also note that certain specialized reasoning models ignore or restrict custom temperature settings.)

---

### 3. How do you deploy an Agentic AI app, save costs, and expose it?

#### A. Deployment

* **Decouple orchestration from inference:** Containerize your Spring Boot/Spring AI orchestrator on Kubernetes (EKS/GKE/AKS) or serverless containers (Cloud Run, ECS Fargate). Keep the Java service focused on state, retries, tool execution, and guardrails.
* **Model hosting:** Use managed LLM APIs (OpenAI, Anthropic, Bedrock, Vertex AI) to start fast, or self-hosted GPU pods running inference servers (like vLLM or TGI) with autoscaling driven by request queue depth/GPU memory for strict privacy or high steady traffic.
* **State & long-running workflows:** Store short-term session memory in Redis, long-term embeddings in a vector DB (e.g., Postgres with `pgvector`), and offload multi-step background agent runs to durable queues/workflows (Kafka, SQS, Temporal).
* **Observability & safety rails:** Emit OpenTelemetry traces tracking **token count, latency per tool call, and step count**. Set hard timeouts, circuit breakers, and a strict **max-iteration limit** to stop runaway agent loops.

#### B. Cost Optimization

* **Model routing (tiering):** Route simple tasks (intent classification, extraction, formatting, short summaries) to small, inexpensive models; escalate only complex reasoning steps to frontier models.
* **Prompt & semantic caching:** Enable provider **prefix/prompt caching** for long static system prompts and tool definitions. Put a **semantic/exact cache** (Redis + vector lookup) in front of the LLM for repeated FAQs or similar queries.
* **Context & token hygiene:** Keep system prompts concise, compress older chat turns (sliding window + rolling summary), use **reranking** after vector search so you inject only the top relevant chunks instead of huge prompts, and cap `max_tokens`.
* **Batch APIs & async processing:** For offline jobs (evaluations, nightly summaries, bulk enrichment), use discounted asynchronous batch APIs instead of real-time endpoints.
* **Hard budgets:** Enforce per-tenant token quotas and `max_steps` per run so a stuck loop cannot silently rack up bills.

#### C. Exposing It for Use

* **API Gateway layer:** Put REST/streaming endpoints behind an API Gateway handling OAuth2/JWT auth, **token-based rate limiting** (not just request count, since one huge prompt costs far more than ten small ones), and prompt-injection filtering.
* **Streaming UX:** Use **SSE (Server-Sent Events)** via `Flux<String>` / `SseEmitter` or WebSockets so tokens and intermediate "calling tool…" status updates stream back immediately instead of blocking until the full agent workflow finishes.
* **Async job pattern:** For heavy multi-minute research agents, return `202 Accepted` with a `job_id`, execute asynchronously on workers, and expose polling or webhook callbacks.
* **Standardized integrations:** Expose OpenAPI REST endpoints for web/mobile clients, or wrap reusable tools/resources behind **MCP (Model Context Protocol)** servers when integrating with external agent hosts.

---

## Java & Spring Boot

### 4. How does `@Transactional` work internally in Spring Boot?

`@Transactional` relies on **Spring AOP dynamic proxies** around your Spring beans (via `@EnableTransactionManagement`, auto-configured in Spring Boot).

* **Proxy type:** Spring wraps the bean in either a **JDK Dynamic Proxy** (interface-based) or a **CGLIB subclass proxy** (class-based, typically the default in Spring Boot via `spring.aop.proxy-target-class=true`).

**Step-by-step execution when a caller invokes `orderService.placeOrder()`:**

1. The caller hits the **proxy**, not the actual target bean.
2. The proxy delegates to **`TransactionInterceptor`**.
3. The interceptor reads `@Transactional` metadata (propagation, isolation, timeout, read-only, rollback rules) via `TransactionAttributeSource`.
4. It asks the **`PlatformTransactionManager`** (e.g., `JpaTransactionManager` or `DataSourceTransactionManager`) to start a new transaction or join an existing one based on the propagation setting.
5. Under the hood, **`TransactionSynchronizationManager`** binds the JDBC `Connection` / JPA `EntityManager` to the **current thread via `ThreadLocal`** and sets `autoCommit = false`.
6. The proxy invokes your target method body.
7. **On normal return:** `TransactionManager.commit()` flushes and commits.
8. **On exception:** It checks rollback rules. By default, Spring rolls back on **unchecked exceptions (`RuntimeException`, `Error`)** and **commits** on **checked exceptions** unless you specify `rollbackFor = Exception.class`.
9. **Cleanup:** Releases the connection back to the pool and clears the `ThreadLocal` binding.

**Four classic follow-up traps:**

* **Self-invocation bypass:** Calling `this.methodB()` from `methodA()` inside the same bean bypasses the proxy completely, so `@Transactional` on `methodB()` is silently ignored. Fix: move `methodB()` to another bean or use `TransactionTemplate`.
* **Private / `final` methods:** CGLIB cannot override `private` or `final` methods, so `@Transactional` placed there won't intercept calls through the proxy.
* **Swallowed exceptions:** Catching an exception inside the method without rethrowing (or calling `setRollbackOnly()`) prevents rollback.
* **Spawning new threads:** Because the transaction is bound to `ThreadLocal`, child threads created via `@Async`, `CompletableFuture`, or an `ExecutorService` do **not** inherit the parent transaction.

---

### 5. Can a Java `record` be a `HashMap` key? Follow-up: Can you modify an `Employee`'s salary inside a `record`?

**Part 1: Can a `record` be a `HashMap` key?** **Yes.** A Java `record` automatically generates `private final` fields, no setters, and value-based **`equals()`** and **`hashCode()`** covering every component—which satisfies `HashMap`'s key contract cleanly as long as its components are immutable (e.g., `String`, primitives, `UUID`, `LocalDate`, or nested immutable records).

**Part 2 (Follow-up): Can you modify an `Employee`'s salary inside a `record`?** **Yes, if `Employee` itself is mutable.** Java records are **shallowly immutable**, not deeply immutable. The `final` modifier locks only the *reference* to the `Employee` object, not the object's internal fields:

```java
class Employee {
    private final String id;
    private double salary;

    Employee(String id, double salary) {
        this.id = id;
        this.salary = salary;
    }
    public void setSalary(double salary) { this.salary = salary; }
    // Suppose equals/hashCode includes both id and salary
}

record DeptLead(String dept, Employee lead) {}

Employee alice = new Employee("E1", 100_000);
DeptLead key = new DeptLead("Payments", alice);

// key.lead = new Employee(...);  // Compile error: reference cannot be reassigned
alice.setSalary(120_000);         // Allowed! (Same as key.lead().setSalary(120_000))
```

**Why this matters in a `HashMap`:** If `Employee.equals()`/`hashCode()` includes `salary`, mutating `salary` *after* calling `map.put(key, data)` changes `key.hashCode()`. A later `map.get(key)` hashes into the **wrong bucket** and returns `null`, effectively losing the entry in the map while leaking its memory.

**How to prevent it:**

* Make `Employee` itself immutable (ideally another `record`), **or**
* Make defensive copies in the record's compact constructor and accessor if you must wrap a mutable type (for collections, use `List.copyOf()`, `Map.copyOf()`, etc.).

---

### 6. What are Virtual Threads in Java, and how do they work?

Introduced in **Java 21 (JEP 444, Project Loom)**, virtual threads are **lightweight user-mode threads managed by the JVM** rather than the OS. You can run hundreds of thousands to millions concurrently because each uses only a few hundred bytes to a few kilobytes of heap memory initially (growing/shrinking dynamically), compared to platform threads which reserve roughly \~1 MB of OS stack each.

| Trait | Platform Thread | Virtual Thread |
| :--- | :--- | :--- |
| **Managed by** | OS kernel | JVM runtime |
| **Memory footprint** | \~1 MB stack (typical default) | Small heap-allocated continuation (grows on demand) |
| **Typical scale** | Hundreds to low thousands | Hundreds of thousands to millions |
| **Context switch cost** | Expensive (OS scheduler) | Cheap (JVM mounts/unmounts in user space) |

**How they work (carrier threads & mounting/unmounting):**

1. The JVM maintains a small pool of OS-backed platform threads called **carrier threads** (backed by a work-stealing `ForkJoinPool`, usually sized close to CPU core count).
2. When a virtual thread executes Java code, the JVM **mounts** it onto a carrier thread.
3. When it hits a JDK-supported **blocking operation** (network/socket I/O, HTTP/JDBC calls, `Thread.sleep()`, `BlockingQueue.take()`, `ReentrantLock`), the JVM **unmounts (parks)** the virtual thread, saving its stack frames onto the Java heap. The carrier thread immediately picks up another runnable virtual thread.
4. When the I/O finishes, the virtual thread is scheduled to **re-mount** onto an available carrier thread and resumes where it paused.

You get the scalability of non-blocking reactive code while keeping readable, imperative **thread-per-request** code and normal stack traces.

**Key production gotchas:**

* **I/O-bound vs. CPU-bound:** Virtual threads massively improve high-concurrency **I/O-bound** services; they do **not** speed up CPU-bound computation.
* **Never pool virtual threads:** Create one per task (e.g., `Executors.newVirtualThreadPerTaskExecutor()`). If you need to protect a downstream resource like a database, limit concurrency with a **`Semaphore`**, not a thread pool.
* **Pinning:** In JDK 21–23, blocking inside a `synchronized` block or native/JNI call **pins** the virtual thread to its carrier thread (preventing unmounting), so best practice was switching to `ReentrantLock` around blocking I/O. **JDK 24 (JEP 491)** resolved `synchronized` pinning for standard Java monitors, though blocking inside native frames can still pin.
* **`ThreadLocal` bloat:** Heavy per-thread caches inside `ThreadLocal` multiplied across a million virtual threads can exhaust heap memory—prefer `ScopedValue` where applicable.

---

## Kafka

### 7. How do you implement idempotency on the producer and consumer sides, and why?

**Why it is needed:** Networks fail ambiguously. If a producer sends a batch and times out waiting for the ACK, it cannot tell whether the broker lost the message or wrote it and dropped the ACK—retrying prevents data loss but risks **duplicate records**. On the consumer side, Kafka defaults to **at-least-once delivery**: if a consumer updates a database or charges a card and crashes *before* committing its offset, the message gets replayed on restart or rebalance. **Idempotency** ensures processing a message multiple times produces the same final state as processing it once.

#### Producer-Side Idempotency

Built into Kafka via **`enable.idempotence=true`** (default in modern clients since Kafka 3.0), paired with:

* `acks=all`
* `retries` greater than `0` (commonly `Integer.MAX_VALUE`)
* `max.in.flight.requests.per.connection` less than or equal to `5`

**How it works internally:**

1. On startup, the broker assigns the producer a unique **Producer ID (`PID`)**.
2. For each `(PID, Topic-Partition)`, the producer tags every batch with a monotonically increasing **Sequence Number** (`0, 1, 2, …`).
3. The broker tracks the recent sequence numbers (the last \~5 batches) per `(PID, Partition)`. If a retry arrives with a duplicate sequence number, the broker **returns an ACK without writing it twice**. If a sequence gap appears, it raises `OutOfOrderSequenceException` to preserve order.

> **Important limit:** Producer idempotency protects only **a single producer session and single partition**. If a producer restarts (receiving a new `PID`) or needs atomic writes across multiple partitions/topics, use **Kafka Transactions** (`transactional.id`) for atomic cross-partition writes—and upstream client idempotency keys for restarts.

#### Consumer-Side Idempotency

Kafka cannot automatically deduplicate external side effects (databases, payment APIs, emails)—your consumer must handle it:

1. **Include a unique key** (`event_id` or natural composite key like `order_id + event_type`) in every event.
2. **Enforce uniqueness at the DB boundary:** Add a `UNIQUE` constraint on `event_id` and use `INSERT ... ON CONFLICT DO NOTHING`, `UPSERT`, or conditional state transitions (`UPDATE orders SET status='PAID' WHERE id=? AND status='PENDING'`).
3. **Deduplication table + manual offset commit:** Write the business change *and* insert the `event_id` (optionally with `topic/partition/offset`) inside the **same local DB transaction**. Disable auto-commit (`enable.auto.commit=false`) and commit Kafka offsets only *after* the DB transaction commits. Even if the consumer crashes before committing the offset, replay hits the `UNIQUE` constraint and becomes a safe no-op.
4. **External HTTP calls:** Forward the `event_id` in an `Idempotency-Key` header (e.g., for payment gateways).
5. **Transactional reads:** When consuming from transactional producers, set `isolation.level=read_committed` so aborted transactions are skipped.

---

### 8. Why is Kafka so fast, and how does its storage work?

#### How Kafka's Storage Works

Each **topic** is split into **partitions**, and each partition is an **ordered, append-only commit log** stored in a directory on disk. Instead of one giant file, a partition rolls into **log segments** (e.g., \~1 GB or time-based), where each segment typically contains:

* **`.log`:** Raw message batches appended strictly to the end.
* **`.index`:** Sparse index mapping relative offsets to physical byte positions in `.log` (enabling fast offset lookups without linear scans).
* **`.timeindex`:** Sparse index mapping timestamps to offsets (supporting time-based seeks and retention expiry).

Unlike traditional queues that delete each message immediately upon ACK (causing random disk writes and B-tree/lock churn), Kafka keeps messages until **retention** expires or **log compaction** runs, tracking each consumer group's progress with a single lightweight integer (**offset**).

#### Six Reasons Kafka Is So Fast

1. **Sequential Disk I/O:** Both producer appends and consumer reads move linearly through files. Combined with OS read-ahead and write buffering, sequential disk access avoids random seeks and delivers massive throughput.
2. **OS Page Cache (skipping JVM heap):** Brokers write directly to disk and lean on the **OS Page Cache** instead of caching messages in the JVM heap. This avoids GC pauses from huge message buffers, avoids double-caching, and preserves a **warm cache across broker restarts**.
3. **Zero-Copy Transfer (`sendfile`):** When consumers read unencrypted traffic, Kafka invokes the OS `sendfile()` system call to copy bytes straight from the **OS Page Cache → NIC socket buffer**, bypassing kernel-to-user-space copies and reducing CPU overhead and context switches. *(Note: standard user-space TLS/SSL disables classic `sendfile()` zero-copy because payload bytes must be encrypted in user space, though kTLS can help in modern setups.)*
4. **Batching & End-to-End Compression:** Producers pack messages into batches (`batch.size`, `linger.ms`) and compress them once (`lz4`, `zstd`, `snappy`). Brokers typically write and serve those compressed batches as-is, and consumers decompress them—reducing network, disk, and CPU load.
5. **Partition Parallelism:** Partitions distribute reads, writes, and replication independently across multiple brokers and disks.
6. **Non-blocking Network Model:** Uses NIO reactor threads to multiplex thousands of concurrent client connections over a compact binary wire protocol.

---

## DSA (Data Structures & Algorithms)

#### Step 1: Why the Naive Version Fails Under the Twist

With $N = 10^9$ transactions at roughly \~100 bytes each (timestamp, IDs, amount, JVM object overhead), materializing the data takes roughly **100 GB of RAM**—triggering an `OutOfMemoryError` if you either preload all sources or try to return a `List<Transaction>`.

#### Step 2: Optimal Solution — External K-Way Merge with Async Double-Buffered Prefetching

Instead of returning a `List<Transaction>`, return a lazy pull-based **`Iterator<Transaction>`** implementing **`AutoCloseable`**:

* **Min-Heap size stays tiny:** At most $K = 1{,}000$ entries (tens of KB).
* **Chunked lazy fetching (`batchSize = B`):** Fetching 1 record at a time causes $10^9$ slow disk/network round trips. Fetching chunks of size $B$ (e.g., `B = 1,000`) bounds memory to **$O(K \cdot B)$**, independent of $N = 10^9$.
* **Async double buffering:** When a chunk reaches `75%` consumed (`prefetchTriggerFraction = 0.75`), asynchronously prefetch the next chunk on a background thread so the merge loop rarely stalls waiting on I/O.
* **Java 21 virtual threads + `Semaphore`:** Ties directly back to Q6—lightweight concurrency across 1,000 sources without overwhelming downstream databases/APIs.
* **`ExecutorService.submit()` over `CompletableFuture`:** `Future.cancel(true)` actually interrupts blocked I/O workers on early shutdown, whereas `CompletableFuture.cancel(true)` does not.
* **Two-phase `AutoCloseable` cleanup:** Interrupt all in-flight fetches in parallel first, then safely close remaining cursors using `ReentrantLock.tryLock(...)` so non-thread-safe readers aren't closed mid-read.

#### Step 3: Upgraded Java 21+ Implementation (`LazyKWayMerger.java`)

```java
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicBoolean;
import java.util.concurrent.locks.ReentrantLock;

record Transaction(long timestamp, String id, double amount) {}

@FunctionalInterface
interface ChunkFetcher extends AutoCloseable {
    /**
     * Fetches the next time-sorted batch (up to batchSize) from the source
     * (JDBC cursor, file, object store, or API). Returns an empty list on EOF.
     */
    List<Transaction> fetchNextBatch(int batchSize) throws Exception;

    @Override
    default void close() throws Exception {
        // Implementations holding files, sockets, or DB cursors override this.
    }
}

final class AsyncDoubleBufferedSourceIterator implements Iterator<Transaction>, AutoCloseable {
    private final ChunkFetcher fetcher;
    private final int batchSize;
    private final double prefetchTriggerFraction;
    private final ExecutorService executor;
    private final Semaphore concurrencyLimiter; // nullable
    private final long closeAwaitTimeoutMillis;

    private final ReentrantLock fetchLock = new ReentrantLock();
    private final AtomicBoolean closed = new AtomicBoolean(false);
    private final AtomicBoolean fetcherClosed = new AtomicBoolean(false);

    // Foreground buffer consumed by the single merge thread
    private List<Transaction> activeBuffer = List.of();
    private int index = 0;
    private int prefetchTriggerIndex = 0;
    private boolean exhausted = false;

    // Background prefetch slot (at most one in-flight batch per source)
    private volatile Future<List<Transaction>> prefetchFuture;

    AsyncDoubleBufferedSourceIterator(
            ChunkFetcher fetcher,
            int batchSize,
            double prefetchTriggerFraction,
            ExecutorService executor,
            Semaphore concurrencyLimiter,
            long closeAwaitTimeoutMillis) {
        this.fetcher = Objects.requireNonNull(fetcher, "fetcher must not be null");
        this.batchSize = batchSize;
        this.prefetchTriggerFraction = prefetchTriggerFraction;
        this.executor = Objects.requireNonNull(executor, "executor must not be null");
        this.concurrencyLimiter = concurrencyLimiter;
        this.closeAwaitTimeoutMillis = closeAwaitTimeoutMillis;
    }

    /**
     * Triggers an async fetch if no batch is currently in flight.
     * Calling this across all K sources during startup warms buffers in parallel.
     */
    void startPrefetchIfNeeded() {
        if (closed.get() || exhausted || prefetchFuture != null) {
            return;
        }
        prefetchFuture = executor.submit(() -> {
            if (closed.get() || Thread.currentThread().isInterrupted()) {
                return List.of();
            }
            boolean permitAcquired = false;
            boolean lockAcquired = false;
            try {
                if (concurrencyLimiter != null) {
                    concurrencyLimiter.acquire();
                    permitAcquired = true;
                }
                if (closed.get() || Thread.currentThread().isInterrupted()) {
                    return List.of();
                }
                fetchLock.lockInterruptibly();
                lockAcquired = true;
                if (closed.get() || Thread.currentThread().isInterrupted()) {
                    return List.of();
                }
                List<Transaction> batch = fetcher.fetchNextBatch(batchSize);
                return (batch == null) ? List.of() : batch;
            } finally {
                if (lockAcquired) {
                    fetchLock.unlock();
                }
                if (permitAcquired) {
                    concurrencyLimiter.release();
                }
            }
        });
    }

    /**
     * Phase 1 of shutdown: interrupt any in-flight fetch without waiting.
     */
    void cancelPrefetch() {
        closed.set(true);
        activeBuffer = List.of();
        Future<List<Transaction>> future = prefetchFuture;
        prefetchFuture = null;
        if (future != null) {
            future.cancel(true);
        }
    }

    private List<Transaction> awaitPrefetchedBatch() {
        Future<List<Transaction>> future = prefetchFuture;
        prefetchFuture = null;
        if (future == null) {
            return List.of();
        }
        try {
            List<Transaction> batch = future.get();
            return (batch == null) ? List.of() : batch;
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new IllegalStateException("Interrupted while prefetching transaction batch", e);
        } catch (CancellationException e) {
            if (closed.get()) {
                throw new IllegalStateException("Source iterator closed during prefetch", e);
            }
            return List.of();
        } catch (ExecutionException e) {
            Throwable cause = e.getCause();
            if (cause instanceof Error err) {
                throw err;
            }
            if (cause instanceof RuntimeException re) {
                throw re;
            }
            throw new RuntimeException("Failed to fetch transaction batch", cause);
        }
    }

    private void swapToNextBatch(List<Transaction> batch) {
        if (batch.isEmpty()) {
            exhausted = true;
            activeBuffer = List.of();
            return;
        }
        activeBuffer = batch;
        index = 0;
        prefetchTriggerIndex = Math.min(
            batch.size() - 1,
            (int) Math.floor(batch.size() * prefetchTriggerFraction)
        );
        if (prefetchTriggerIndex == 0) {
            startPrefetchIfNeeded();
        }
    }

    @Override
    public boolean hasNext() {
        if (exhausted) {
            return false;
        }
        if (closed.get()) {
            throw new IllegalStateException("Source iterator is closed");
        }
        if (index < activeBuffer.size()) {
            return true;
        }
        activeBuffer = List.of();
        if (prefetchFuture == null) {
            startPrefetchIfNeeded();
        }
        swapToNextBatch(awaitPrefetchedBatch());
        return !exhausted;
    }

    @Override
    public Transaction next() {
        if (!hasNext()) {
            throw new NoSuchElementException();
        }
        Transaction tx = activeBuffer.get(index++);
        if (index >= prefetchTriggerIndex) {
            startPrefetchIfNeeded();
        }
        return tx;
    }

    @Override
    public void close() throws Exception {
        closed.set(true);
        activeBuffer = List.of();

        Future<List<Transaction>> future = prefetchFuture;
        prefetchFuture = null;
        if (future != null) {
            future.cancel(true);
        }

        closeFetcherSafely();
    }

    private void closeFetcherSafely() throws Exception {
        if (!fetcherClosed.compareAndSet(false, true)) {
            return;
        }
        boolean locked = false;
        try {
            try {
                locked = fetchLock.tryLock(closeAwaitTimeoutMillis, TimeUnit.MILLISECONDS);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
            fetcher.close();
        } finally {
            if (locked) {
                fetchLock.unlock();
            }
        }
    }
}

public final class LazyKWayMerger implements Iterator<Transaction>, AutoCloseable {
    private record HeapEntry(Transaction tx, int sourceId, AsyncDoubleBufferedSourceIterator it) {}

    private final AsyncDoubleBufferedSourceIterator[] sources;
    private final PriorityQueue<HeapEntry> minHeap;
    private final ExecutorService executor;
    private final boolean ownsExecutor;
    private final long closeAwaitTimeoutMillis;

    private final AtomicBoolean closed = new AtomicBoolean(false);
    private Exception deferredCloseException;

    /**
     * Convenience constructor using Java 21 virtual threads with bounded fetch concurrency.
     */
    public LazyKWayMerger(List<ChunkFetcher> fetchers, int batchSize, int maxConcurrency) {
        this(fetchers, batchSize, 0.75, maxConcurrency, null, 2_000L);
    }

    /**
     * Full constructor supporting custom ExecutorService (e.g., Spring-managed or Java 17 fixed pool).
     */
    public LazyKWayMerger(
            List<ChunkFetcher> fetchers,
            int batchSize,
            double prefetchTriggerFraction,
            int maxConcurrency,
            ExecutorService externalExecutor,
            long closeAwaitTimeoutMillis) {

        Objects.requireNonNull(fetchers, "fetchers must not be null");
        if (batchSize <= 0) {
            throw new IllegalArgumentException("batchSize must be > 0");
        }
        if (Double.isNaN(prefetchTriggerFraction)
                || prefetchTriggerFraction < 0.0
                || prefetchTriggerFraction > 1.0) {
            throw new IllegalArgumentException("prefetchTriggerFraction must be in [0.0, 1.0]");
        }
        if (maxConcurrency <= 0) {
            throw new IllegalArgumentException("maxConcurrency must be > 0");
        }
        if (closeAwaitTimeoutMillis < 0) {
            throw new IllegalArgumentException("closeAwaitTimeoutMillis must be >= 0");
        }

        for (int i = 0; i < fetchers.size(); i++) {
            Objects.requireNonNull(fetchers.get(i), "fetcher at index " + i + " must not be null");
        }

        if (externalExecutor == null) {
            this.executor = Executors.newVirtualThreadPerTaskExecutor();
            this.ownsExecutor = true;
        } else {
            this.executor = externalExecutor;
            this.ownsExecutor = false;
        }
        this.closeAwaitTimeoutMillis = closeAwaitTimeoutMillis;

        Semaphore limiter = new Semaphore(maxConcurrency);
        this.sources = new AsyncDoubleBufferedSourceIterator[fetchers.size()];
        this.minHeap = new PriorityQueue<>(
            Math.max(1, fetchers.size()),
            Comparator.comparingLong((HeapEntry e) -> e.tx().timestamp())
                      .thenComparingInt(HeapEntry::sourceId)
                      .thenComparing(e -> e.tx().id(), Comparator.nullsFirst(String::compareTo))
        );

        try {
            // Pass 1: create iterators and trigger all initial fetches in parallel
            for (int i = 0; i < fetchers.size(); i++) {
                AsyncDoubleBufferedSourceIterator it = new AsyncDoubleBufferedSourceIterator(
                    fetchers.get(i),
                    batchSize,
                    prefetchTriggerFraction,
                    this.executor,
                    limiter,
                    closeAwaitTimeoutMillis
                );
                sources[i] = it;
                it.startPrefetchIfNeeded();
            }

            // Pass 2: seed min-heap; immediately close empty sources
            for (int i = 0; i < sources.length; i++) {
                AsyncDoubleBufferedSourceIterator it = sources[i];
                if (it.hasNext()) {
                    minHeap.offer(new HeapEntry(it.next(), i, it));
                } else {
                    closeSourceEagerly(i);
                }
            }
        } catch (Throwable t) {
            try {
                close();
            } catch (Throwable closeEx) {
                t.addSuppressed(closeEx);
            }
            throw t;
        }
    }

    @Override
    public boolean hasNext() {
        if (closed.get()) {
            throw new IllegalStateException("LazyKWayMerger is closed");
        }
        return !minHeap.isEmpty();
    }

    @Override
    public Transaction next() {
        if (!hasNext()) {
            throw new NoSuchElementException();
        }
        HeapEntry smallest = minHeap.poll();
        AsyncDoubleBufferedSourceIterator it = smallest.it();

        if (it.hasNext()) {
            minHeap.offer(new HeapEntry(it.next(), smallest.sourceId(), it));
        } else {
            closeSourceEagerly(smallest.sourceId());
        }
        return smallest.tx();
    }

    private void closeSourceEagerly(int sourceId) {
        AsyncDoubleBufferedSourceIterator it = sources[sourceId];
        if (it == null) {
            return;
        }
        sources[sourceId] = null;
        try {
            it.close();
        } catch (Exception e) {
            recordCloseException(e);
        }
    }

    private void recordCloseException(Exception e) {
        if (deferredCloseException == null) {
            deferredCloseException = e;
        } else {
            deferredCloseException.addSuppressed(e);
        }
    }

    @Override
    public void close() throws Exception {
        if (!closed.compareAndSet(false, true)) {
            return;
        }
        minHeap.clear();

        // Phase 1: interrupt all in-flight fetches together
        for (AsyncDoubleBufferedSourceIterator it : sources) {
            if (it != null) {
                it.cancelPrefetch();
            }
        }

        // Phase 2: close every remaining source even if an earlier close() throws
        for (int i = 0; i < sources.length; i++) {
            closeSourceEagerly(i);
        }

        // Phase 3: shut down executor only if created internally
        shutdownOwnedExecutor();

        if (deferredCloseException != null) {
            Exception toThrow = deferredCloseException;
            deferredCloseException = null;
            throw toThrow;
        }
    }

    private void shutdownOwnedExecutor() {
        if (!ownsExecutor) {
            return;
        }
        executor.shutdown();
        try {
            if (!executor.awaitTermination(closeAwaitTimeoutMillis, TimeUnit.MILLISECONDS)) {
                executor.shutdownNow();
                executor.awaitTermination(closeAwaitTimeoutMillis, TimeUnit.MILLISECONDS);
            }
        } catch (InterruptedException e) {
            executor.shutdownNow();
            Thread.currentThread().interrupt();
        }
    }
}
```

#### Step 4: Usage Example (`try-with-resources`)

```java
List<ChunkFetcher> fetchers = openCursorsForAllSources(); // e.g., 1,000 sources

try (LazyKWayMerger merger = new LazyKWayMerger(fetchers, 1_000, 64)) {
    List<Transaction> writeBatch = new ArrayList<>(10_000);
    while (merger.hasNext()) {
        writeBatch.add(merger.next());
        if (writeBatch.size() == 10_000) {
            flushToSink(writeBatch);
            writeBatch.clear();
        }
    }
    if (!writeBatch.isEmpty()) {
        flushToSink(writeBatch);
    }
}
```

#### Step 5: Complexity & Production Summary

| Aspect | Single-Buffered Baseline | Upgraded Double-Buffered (`LazyKWayMerger`) |
| :--- | :--- | :--- |
| **Time Complexity** | $O(N \log K)$ | $O(N \log K)$ (CPU unchanged; I/O hidden) |
| **Memory Peak** ($K{=}1{,}000, B{=}1{,}000, \sim100\text{ B/rec}$) | \~100 MB | **\~200 MB** worst case (foreground + prefetched chunk) |
| **Startup Latency** | Serial across all $K$ sources | **Parallel warmup** bounded by `maxConcurrency` |
| **Merge-Loop I/O Stall** | Full round-trip stall every $B$ items | Mostly hidden behind remaining 25% of foreground chunk |
| **Early Exit / Failure** | Risk of leaked cursors/threads | Two-phase cancel + `AutoCloseable` + suppressed exceptions |

* **Overflow bug prevention:** Uses `Comparator.comparingLong(...)` instead of `a.timestamp - b.timestamp`.
* **Constructor leak guard:** Catches `Throwable` if warmup fails mid-way and runs `close()`, attaching close errors via `addSuppressed(...)`.
* **Eager close on exhaustion:** Closes each source immediately upon EOF instead of holding 999 finished cursors open until the slowest source finishes.
* **Single-consumer contract:** `hasNext()` / `next()` are called from one merge thread; `close()` is thread-safe for shutdown hooks or timeout handlers.