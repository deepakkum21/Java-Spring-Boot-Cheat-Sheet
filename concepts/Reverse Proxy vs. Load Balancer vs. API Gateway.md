# Reverse Proxy vs. Load Balancer vs. API Gateway

---

![](./img/proxy1.png)

![](./img/proxy2.png)

---

## 1. The Core Mental Model: Questions, Not Memorized Definitions

On architecture diagrams, a **Reverse Proxy**, a **Load Balancer**, and an **API Gateway** often sit in the same spot with similar arrows—and **one software tool can perform multiple roles** (for example, Nginx can act as a reverse proxy, load balancer, and partial gateway; HAProxy can act as a reverse proxy and load balancer; Traefik or Kong can act as a proxy and API gateway).

To tell them apart in interviews, ask **what question each role answers** about an incoming request:

- **Reverse Proxy:** _"Where should I forward this request?"_ — Acts as a controlled entry point that hides internal/backend servers behind network rules while enabling edge capabilities like TLS termination, caching, routing, and filtering before traffic hits the backend.
- **Load Balancer:** _"Which healthy instance should receive it?"_ — Distributes traffic across multiple (typically identical) backend instances (e.g., via round-robin) and uses health checks to skip unhealthy nodes and reroute traffic seamlessly.
- **API Gateway:** _"Which service should receive it, and which API policies apply?"_ — Sits in front of distinct microservices (such as `/login`, `/orders`, `/payment`) and centralizes cross-cutting concerns like authentication, rate limiting, and logging at the boundary.

---

## 2. How Each Role Evolves & Solves a Real Problem

### Problem 1: Exposed Backend Server $\rightarrow$ Reverse Proxy

- **What breaks:** Clients connect directly to your real server's address, exposing it to attackers and bypassing centralized edge handling.
- **How the Reverse Proxy helps:** Clients talk to the proxy's public address while network rules restrict direct access to backend servers. The proxy forwards requests and responses while optionally handling TLS, caching, routing, and traffic filtering at the front door.

### Problem 2: Traffic Spike Overwhelms One Server $\rightarrow$ Load Balancer

- **What breaks:** Viral traffic (e.g., 10,000 users hitting one server at once) overwhelms a single machine.
- **How the Load Balancer helps:** Runs multiple identical app copies and spreads incoming requests across them (e.g., round-robin). Continuous health checks detect unhealthy instances within seconds, stop sending traffic to them, and reroute requests to healthy copies.

### Problem 3: Microservices Sprawl & Duplicated Logic $\rightarrow$ API Gateway

- **What breaks:** As an app splits into many distinct services (auth, orders, payments, etc.), clients must know many endpoints and every service duplicates authentication, rate limiting, and logging code.
- **How the API Gateway helps:** Provides a single smart entry point that routes by path/service and enforces shared cross-cutting policies (auth, rate limiting, logging) once at the edge. Individual services still perform their own fine-grained permission/authorization checks.

---

## 3. Comparison at a Glance

| Role              | Primary Question Answered                                 | Target Backend Topology                             | Typical Responsibilities                                            |
| :---------------- | :-------------------------------------------------------- | :-------------------------------------------------- | :------------------------------------------------------------------ |
| **Reverse Proxy** | Where should I forward this request?                      | Protected backend server(s) hidden by network rules | Controlled entry, TLS termination, caching, basic routing/filtering |
| **Load Balancer** | Which healthy instance should receive it?                 | Multiple (often identical) instances of a service   | Traffic distribution (e.g., round-robin), health checks, failover   |
| **API Gateway**   | Which service should get it, and what API policies apply? | Multiple distinct microservices                     | Path/service routing, centralized auth, rate limiting, logging      |

---

## 4. Real-World Placement & Common Interview Questions

- **No Single Fixed Diagram:** A common flow might pass through a CDN $\rightarrow$ Load Balancer $\rightarrow$ API Gateway $\rightarrow$ Microservices, with additional internal proxies or balancers around specific services as needed. Place each role where its job is required rather than forcing a rigid order.
- **Why put auth in the API Gateway instead of every microservice?** Centralizing authentication at the gateway eliminates duplicated code across services and reduces inconsistent implementations—while each service still validates its own domain/resource permissions.
- **Can a Load Balancer replace an API Gateway?** Not always: a load balancer distributes across healthy instances, whereas a gateway routes across distinct services and enforces API policies like auth and rate limiting.
- **Can an API Gateway replace a Load Balancer?** Sometimes a single product handles multiple functions, but the responsibilities remain distinct—service routing and API policies vs. instance-level load distribution and health-based failover.
