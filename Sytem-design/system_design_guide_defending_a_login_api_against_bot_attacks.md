# System Design Interview Guide: Defending a Login API Against Distributed Bot Attacks

## 1. The Interview Prompt
> *"10,000 bots are hammering your login endpoint. How do you stop them without locking out real users?"*

---

## 2. Understanding the Problem & Why Naive Solutions Fail

Before jumping into architecture, an interviewer wants to see that you understand **why** this specific attack vector is dangerous and why standard defenses break down.

### The Attack Profile (Credential Stuffing & Distributed DDoS)
* **Distributed Origin:** Traffic originates from thousands of distinct IP addresses (botnets, residential proxies).
* **Low-and-Slow Per Entity:** Each IP only sends 1–2 requests, and each target user account only receives 1–2 login attempts using leaked email/password pairs (Credential Stuffing).
* **Asymmetric Resource Exhaustion:** Authentication is computationally expensive by design. Algorithms like `bcrypt`, `Argon2`, or `PBKDF2` are deliberately CPU-intensive to prevent offline brute-force cracking. When bots flood the endpoint, they exhaust server CPU, causing a Denial of Service (DoS) for legitimate users.

### Why Standard Defenses Fail
1. **Simple IP Rate Limiting:** Fails because traffic is distributed across thousands of IPs. No single IP crosses the threshold.
2. **Account Lockouts (e.g., "Lock after 5 failed attempts"):**
   * Fails against credential stuffing because bots only try 1–2 leaked pairs per account.
   * Creates a **Denial of Wallet / Denial of Access** vulnerability: Attackers can intentionally lock out legitimate users by sending 5 bad requests for known usernames.
3. **Blocking via User-Agent Headers:** Trivially spoofed by attackers (e.g., a Python script claiming to be an iPhone Safari browser).

---

## 3. Core Architectural Solution: Multi-Layered Risk Scoring

The golden rule here is: **Do not try to verify better; decide earlier.** 

Place a fast, computationally cheap **Risk Engine / Gatekeeper** in front of your expensive authentication service (`bcrypt`). Only spend CPU cycles on requests that pass initial scrutiny.

```
[Client] 
   │
   ▼
[Edge / API Gateway / WAF]  <-- Cheap Signal Extraction (TLS, IP Rep, Device)
   │
   ▼
[Real-Time Risk Scoring Engine] (Redis / In-Memory State)
   │
   ├──► Low Risk    ──► [Auth Service (bcrypt)] ──► Success/Fail
   ├──► Medium Risk ──► [Step-Up Challenge (CAPTCHA / MFA)] ──► [Auth Service]
   └──► High Risk   ──► [Drop / Silent Fail / Tarpit] (Never touches bcrypt!)
```

### Step 1: Gather Cheap Signals at the Edge
Extract metadata before the application layer processes the request body:
* **TLS Fingerprinting (e.g., JA3 / JA4):** During the TLS handshake, clients advertise supported cipher suites, TLS versions, and extensions in a specific order. A headless browser or Python `requests` library produces a drastically different TLS fingerprint than a genuine iOS app, even if the HTTP `User-Agent` header is spoofed.
* **Device & Browser Fingerprinting:** Canvas rendering, WebGL parameters, screen resolution, installed fonts, and subtle behavioral biometrics (mouse movement entropy, keystroke cadence).
* **Network Intelligence:** ASN (Autonomous System Number) reputation (is the IP from a known cloud provider like AWS/DigitalOcean, a Tor exit node, or a residential ISP?), geo-velocity (impossible travel).
* **Historical Telemetry:** Has this device token/cookie successfully logged into this specific account before?

### Step 2: Calculate a Real-Time Risk Score
Combine multiple weak signals into a composite risk score (e.g., $0$ to $100$) using a low-latency data store like **Redis** to track sliding-window counters (e.g., failure rate per TLS fingerprint or ASN).

### Step 3: Tiered Mitigation (Graduated Response)
* **Low Risk (Score 0–30):** Known device, clean ASN, matching TLS fingerprint. Route directly to the `bcrypt` authentication worker. Frictionless UX.
* **Medium Risk (Score 31–75):** New device, suspicious ASN, or slight anomaly. Serve a **Step-Up Challenge** (e.g., CAPTCHA, Proof-of-Work challenge, or Email/SMS OTP) *before* running `bcrypt`.
* **High Risk (Score 76–100):** Known malicious TLS signature, high failure velocity across the subnet. Drop the connection at the edge (HTTP `429` or `403`) or apply a tarpit.

---

## 4. Additional Things to Keep in Mind (Senior/Staff Level Depth)

To stand out in a system design interview, proactively discuss these trade-offs, operational realities, and architectural nuances:

### A. Resource Isolation (Bulkhead Pattern)
* **Separate Thread/Worker Pools:** Never run `bcrypt` on your main API event loop (especially critical in Node.js or Python async frameworks). Offload password hashing to a dedicated worker pool with a bounded queue.
* **Load Shedding:** If the `bcrypt` worker queue exceeds a safe latency threshold (e.g., $> 200\text{ms}$), immediately reject lowest-priority (highest risk score) requests to prevent cascading failure across the rest of your microservices.

### B. Security & Side-Channel Considerations
* **Timing Attacks:** Ensure your response times do not leak whether an email exists in the database. If an email does not exist, still run a dummy `bcrypt` hash (only for low-risk requests!) or ensure constant-time responses so attackers cannot enumerate valid user accounts.
* **Breached Password Checks (Pre-Auth):** Before hashing, check the incoming password (via k-Anonymity / partial SHA-1 prefix lookup against services like *Have I Been Pwned*) or block known globally breached passwords at the edge.
* **Cryptographic Proof-of-Work (PoW):** Instead of annoying CAPTCHAs, you can force suspicious clients to solve a small client-side cryptographic puzzle (like Hashcash). It takes a real user's phone $50\text{ms}$ (unnoticeable), but ruins the economics for a botnet trying to send millions of requests.

### C. Operational & Architectural Trade-Offs
* **False Positives vs. Security (UX Friction):** Aggressive rules will block legitimate users behind corporate VPNs, university NATs, or privacy-focused browsers (like Brave/Tor). Always include a graceful fallback (like MFA/OTP) rather than a hard block whenever possible.
* **Shadow Mode (Dark Launching):** When deploying new risk-scoring heuristics, run them in **Shadow Mode** first—log what *would* have been blocked without actually blocking traffic. Measure false-positive rates before enforcing.
* **Fail-Open vs. Fail-Closed:** What happens if your Redis risk-scoring cluster goes down?
  * *Fail-Open:* Allow traffic through so real users aren't locked out (risking CPU overload).
  * *Fail-Closed:* Block traffic (causing an immediate outage).
  * *Best Practice:* **Fail-Static / Degraded Mode**—fall back to local in-memory rate limiting at the API gateway and enable mandatory CAPTCHA for all unknown devices until Redis recovers.

### D. Privacy & Compliance (GDPR / CCPA)
* Collecting device fingerprints, IP addresses, and behavioral biometrics involves Personally Identifiable Information (PII). Mention that device tokens should be hashed/salted, stored with strict TTLs (Time-To-Live), and comply with regional privacy laws.

---

## 5. Summary Cheat Sheet for the Interview

| Dimension | Poor Answer | Strong System Design Answer |
| :--- | :--- | :--- |
| **Core Strategy** | Block IPs & lock accounts after 5 tries. | Pre-auth risk scoring at the edge to protect expensive CPU work (`bcrypt`). |
| **Signals Used** | IP address & `User-Agent` string. | TLS Fingerprints (JA3/JA4), ASN reputation, device history, failure velocity. |
| **Action Taken** | Binary (Allow or Block). | Tiered (Allow $\rightarrow$ Challenge/PoW/CAPTCHA $\rightarrow$ Drop). |
| **System Resilience** | Single monolithic auth server. | Bulkhead isolation for hashing workers, bounded queues, and load shedding. |
| **Failure Handling** | Not mentioned. | Shadow mode testing, fail-degraded fallback if the risk engine is unreachable. |