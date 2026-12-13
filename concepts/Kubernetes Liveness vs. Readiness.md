# Kubernetes Liveness vs. Readiness Probes & Cascading Failures

![Kubernetes Liveness vs. Readiness](./img/Kubernetes%20Liveness%20vs.%20Readiness.png)

## 1. How a Liveness Probe Works & Why It Can Trigger a "Death Spiral"

- **Liveness Probe Basics:** On each Kubernetes node, the `kubelet` periodically checks container health (for example, via an HTTP request to `/health`) and restarts the container if checks fail repeatedly[cite: 1].
- **The Trap:** `/health` is application-defined, not built into Kubernetes. Teams often tie `/health` to downstream dependencies like a database query[cite: 1].
- **Cascading Failure ("Death Spiral"):**
  - Suppose 6 pods serve a food delivery backend against a shared database[cite: 1].
  - The database experiences a 30-second slowdown (e.g., heavy/long queries), while the pods themselves are healthy[cite: 1].
  - Database health checks in `/health` time out, causing `kubelet` to kill a pod[cite: 1].
  - Traffic shifts to the remaining 5 pods, increasing load on them as well, causing their probes to fail and triggering sequential pod kills/restarts across the fleet[cite: 1].
  - Simply raising the probe timeout only delays the threshold; under high enough database load, the longer timeout can still be breached[cite: 1].

---

## 2. Proper Fix: Separate Liveness and Readiness Probes

Use two distinct endpoints and probe types on the pod[cite: 1]:

| Probe Type          | Example Endpoint | What It Checks                                                                                                      | Action on Failure                                                                                    |
| :------------------ | :--------------- | :------------------------------------------------------------------------------------------------------------------ | :--------------------------------------------------------------------------------------------------- |
| **Liveness Probe**  | `/health`        | Only whether the container process itself is alive and able to respond (no DB/external dependency checks)[cite: 1]. | `kubelet` kills and restarts the broken container[cite: 1].                                          |
| **Readiness Probe** | `/ready`         | Downstream dependencies such as database connectivity/readiness[cite: 1].                                           | Kubernetes stops routing traffic to the pod until it recovers; container is **not** killed[cite: 1]. |

- **Outcome During a 30s DB Slowdown:** Pods fail `/ready` and temporarily stop receiving traffic, riding out the slowdown without being killed or causing a restart cascade[cite: 1].

---

## 3. Interview Quick Takeaways

- **Never tie liveness probes to external dependencies:** A slow shared dependency (like a DB) can cause mass pod restarts and worsen the outage[cite: 1].
- **Liveness = restart unhealthy container; Readiness = stop sending traffic until ready:** Keep liveness lightweight and isolated to local container health, and put dependency checks in readiness[cite: 1].
