# Top 5 Commonly Misused Spring Boot Annotations

This guide covers five real-world Spring Boot pitfalls that frequently cause silent bugs in production, along with why they happen and how to fix them.

## Quick Reference

| Annotation | Common Mistake | Why It Breaks | Recommended Fix |
| :--- | :--- | :--- | :--- |
| **`@Transactional`** | Calling a transactional method from another method in the same class | Bypasses the Spring AOP proxy; no transaction is created | Move the method to another Spring bean (or use `TransactionTemplate`) |
| **`@Autowired`** | Field injection (`@Autowired private Repo repo;`) | Prevents `final` fields, hides dependencies, harder to unit test | Use constructor injection (no `@Autowired` needed for a single constructor) |
| **Lombok `@Data`** | Placing `@Data` on JPA `@Entity` classes | Generated `equals`/`hashCode` and `toString` break Hibernate proxies and `Set`s | Use `@Getter` and `@Setter`, and handle `equals`/`hashCode` explicitly |
| **`@Async`** | Using `void` return type with the default executor | Exceptions are silently swallowed; default pool can grow unbounded | Use a named, bounded `ThreadPoolTaskExecutor` and return `CompletableFuture` |
| **`@Scheduled`** | Running cron jobs in a multi-instance deployment | Every instance executes the job simultaneously (duplicate work) | Add distributed locking with **ShedLock** (`@SchedulerLock`) |

---

## 1. `@Transactional` and Self-Invocation

Spring implements `@Transactional` using **AOP proxies** (CGLIB or JDK Dynamic Proxies). When an external bean calls your service, the call goes through the proxy, which opens and commits/rolls back the transaction. When a method calls `this.otherMethod()` inside the **same class**, it bypasses the proxy completely—the annotation is silently ignored.

```java
// Avoid: proxy is bypassed on self-invocation
public void processOrder() {
    this.saveOrder(); // @Transactional here will NOT run
}

@Transactional
public void saveOrder() {
    // ...
}
```

* **Fix:** Extract `saveOrder()` into a separate Spring bean and inject it, or use `TransactionTemplate` for programmatic transaction boundaries.
* **Extra catch:** By default, `@Transactional` only rolls back on unchecked (`RuntimeException`) exceptions, not checked exceptions—use `@Transactional(rollbackFor = Exception.class)` if you need to roll back on checked exceptions.

---

## 2. `@Autowired` Field Injection vs. Constructor Injection

Field injection hides a class's dependencies, makes it impossible to declare fields `final` (breaking immutability), and forces you to use reflection or spin up a Spring context just to write a simple unit test.

```java
// Avoid
@Service
public class OrderService {
    @Autowired
    private OrderRepository orderRepository;
}

// Recommended (since Spring 4.3, @Autowired is optional for a single constructor)
@Service
public class OrderService {
    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }
}
```

Constructor injection also makes **circular dependencies** fail fast at startup rather than hiding them.

---

## 3. Lombok `@Data` on JPA `@Entity`

`@Data` bundles `@Getter`, `@Setter`, `@ToString`, `@EqualsAndHashCode`, and `@RequiredArgsConstructor`. Two of those cause serious JPA/Hibernate bugs:

* **`equals()` / `hashCode()`:** Lombok includes all fields. When a new entity is saved, its database-generated `id` changes from `null` to a value, which changes its `hashCode()` and breaks any `HashSet` or `HashMap` holding it.

* **`toString()`:** Touches `@OneToMany` / `@ManyToOne` lazy-loaded associations, triggering `LazyInitializationException` outside a session, N+1 queries, or `StackOverflowError` on bidirectional relationships.

* **Fix:** Use `@Getter` and `@Setter` on entities, exclude associations from `@ToString` (or use `@ToString(onlyExplicitlyIncluded = true)`), and implement `equals`/`hashCode` using a natural business key or Hibernate-safe ID check.

---

## 4. `@Async` on `void` Methods *(Nuance Check)*

While fire-and-forget `@Async void` methods **do** execute asynchronously on a background thread, they introduce two major production risks:

1. **Swallowed exceptions:** If an `@Async void` method throws an exception, the caller never sees it unless you register an `AsyncUncaughtExceptionHandler`. Returning `CompletableFuture<T>` lets callers handle results, timeouts, and failures cleanly.
2. **Unbounded queues:** Spring Boot's default `ThreadPoolTaskExecutor` has an unbounded queue (`Integer.MAX_VALUE`), which can cause `OutOfMemoryError` under heavy load.

```java
@Async("notificationExecutor") // Named, bounded ThreadPoolTaskExecutor bean
public CompletableFuture<Void> sendEmail(String to) {
    // ...
    return CompletableFuture.completedFuture(null);
}
```

---

## 5. `@Scheduled` Across Multiple Instances

`@Scheduled` is purely in-memory and local to each JVM. If you scale your service to 3 pods in Kubernetes, a midnight billing job will fire **3 times simultaneously**, causing duplicate charges or race conditions.

* **Fix:** Pair `@Scheduled` with **ShedLock** (`@SchedulerLock`), which uses a shared store (PostgreSQL, MySQL, Redis, MongoDB) to ensure only one instance acquires the lock for a given execution window:

```java
@Scheduled(cron = "0 0 0 * * *")
@SchedulerLock(name = "midnightBillingJob", lockAtLeastFor = "PT5M", lockAtMostFor = "PT15M")
public void runBilling() {
    // Runs on only one instance
}
```