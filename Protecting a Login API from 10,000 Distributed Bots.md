# Protecting a Login API from 10,000 Distributed Bots

> **Source:** YouTube Short, “How to Stop 10,000 Bots Attacking Your Login API (System Design Interview)”  
> **Source URL:** https://www.youtube.com/shorts/ipImiS-hOug  
> **Purpose:** Study notes covering the problem, the proposed solution, the reasoning behind it, and additional concepts to remember for system-design interviews.

---

## 1. Problem Statement

Imagine that **10,000 bots are sending login requests** to your application.

Your challenge is to stop the automated traffic **without locking out legitimate users**.

At first glance, blocking suspicious IP addresses or limiting login attempts may seem sufficient. However, the attack is distributed:

- Requests originate from thousands of different IP addresses.
- Each IP sends only a small number of requests.
- Each account may receive only one or two login attempts.
- Attackers may use email/password combinations leaked from other websites, hoping that users have reused their credentials.

This makes simple IP-based blocking and per-account attempt limits less effective.

## 2. Why Is This Attack Expensive?

A login request can be computationally expensive because password verification commonly uses a deliberately slow password-hashing algorithm such as **bcrypt**.

Bcrypt is designed to make password guessing more expensive for attackers. However, that cost also affects the application server:

1. A login request reaches the application.
2. The application performs password verification.
3. Password hashing consumes CPU resources.
4. A large volume of fake login requests can consume significant CPU capacity.
5. The service may become slow or unavailable to legitimate users.

**Key point:** The objective is not only to identify incorrect credentials. It is to avoid spending expensive CPU resources on requests that are likely to be automated.

## 3. Why the Obvious Solutions Are Not Enough

### 3.1 Blocking IP addresses

**Why it fails in this scenario:**

- The traffic comes from thousands of IP addresses.
- Each IP sends only a few requests.
- No individual IP necessarily generates enough traffic to look suspicious.

IP-based controls can still be useful as one signal, but they should not be the only defence.

### 3.2 Limiting attempts per account

For example, an application might allow five failed login attempts before taking action.

**Why it fails in this scenario:**

- The attacker may try only one or two passwords per account.
- The configured threshold is never reached.
- The attack can continue across many accounts.

### 3.3 Locking accounts after failed attempts

**Why it can create another problem:**

- An attacker can deliberately trigger failed attempts against a legitimate user's account.
- The real user may then be locked out.
- The defence itself becomes a way to deny legitimate users access.

**Design lesson:** Avoid relying on permanent or aggressive account lockouts as the primary protection against distributed login attacks.

---

## 4. Proposed Solution: Perform a Cheap Risk Check Before Password Verification

The central idea is:

> **Decide whether a request looks trustworthy before performing the expensive password-verification step.**

Place a lightweight risk-assessment layer in front of bcrypt.

The application should collect multiple signals, combine them into a risk assessment, and choose an appropriate action.

### 4.1 Signals mentioned in the video

#### A. TLS/client fingerprint

When a client establishes a secure connection, it provides information about the TLS connection, including:

- Supported cipher suites.
- The order in which cipher suites are presented.
- Supported TLS extensions.

Different client implementations can produce different connection fingerprints.

For example, a genuine mobile application and a script may produce different fingerprints, even if both claim to be using the same type of device.

**Important:** A fingerprint is only a signal. A determined bot may imitate or manipulate it, so it should not be treated as definitive proof that a client is genuine.

#### B. Failed login attempts

Consider how many login attempts from the client have failed.

A pattern of repeated failures may increase the request's risk score.

#### C. Previously seen device

Check whether the device or client has been seen before.

A previously observed device may provide useful context, while an unfamiliar device may contribute to a higher risk assessment.

The video recommends combining these signals rather than relying on any one of them.

### 4.2 Risk-based decisions

The video describes three broad risk levels:

| Risk level | Action                         | Reason                                                        |
| ---------- | ------------------------------ | ------------------------------------------------------------- |
| Low        | Allow the request to proceed   | The request appears sufficiently trustworthy                  |
| Medium     | Present a CAPTCHA challenge    | Additional verification is appropriate                        |
| High       | Drop the request before bcrypt | Avoid spending expensive CPU resources on a high-risk request |

The important design choice is that high-risk traffic is filtered **before password verification**.

---

## 5. High-Level Request Flow

```text
                 Login Request
                       |
                       v
             Lightweight Risk Check
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Low Risk    Medium Risk   High Risk
          |            |            |
          v            v            v
     Password       CAPTCHA       Drop Request
    Verification   Challenge     (before bcrypt)
          |
          v
     Login Result
```

### Step-by-step explanation

1. A client sends a login request.
2. The request first passes through a lightweight risk-assessment layer.
3. The layer evaluates available signals, such as:
   - Client/TLS fingerprint.
   - Failed-attempt history.
   - Whether the device has been seen before.
4. The system determines the request's risk level.
5. The system applies the corresponding action:
   - **Low risk:** Continue to password verification.
   - **Medium risk:** Require a CAPTCHA.
   - **High risk:** Drop the request before bcrypt.
6. Only requests that pass the required checks reach the expensive password-verification stage.

---

## 6. Why This Approach Is Better

### Protects CPU resources

High-risk requests are rejected before reaching bcrypt. This reduces unnecessary password-verification work.

### Handles distributed traffic better

The decision is based on multiple signals, not only the number of requests from one IP address.

### Reduces unnecessary friction for legitimate users

Low-risk requests can continue without an additional challenge. CAPTCHA is reserved for requests assessed as medium risk.

### Avoids relying entirely on account lockouts

The design does not make account lockout the main defence, reducing the opportunity for attackers to disrupt legitimate users by intentionally triggering failed attempts.

### Uses layered decision-making

No single signal is assumed to be perfect. Combining signals gives the system more context.

---

## 7. Additional Things to Keep in Mind

The following are **additional learning considerations** to help understand and discuss the design. They are useful extensions of the video's core idea, not details explicitly specified in the video.

### 7.1 Risk scoring should be explainable and configurable

A risk engine should make it possible to understand why a request was classified as low, medium, or high risk.

For example, the system may record which signals contributed to the decision. Thresholds should be configurable so they can be adjusted as attack patterns and legitimate traffic change.

Avoid treating a single unusual signal as automatic proof of malicious activity.

### 7.2 Fingerprinting has limitations

Client fingerprints can change because of:

- Browser or application updates.
- Operating-system updates.
- Network or TLS-library changes.
- Privacy features that reduce fingerprint stability.

Fingerprints can also be imitated. Therefore:

- Do not use fingerprinting as the only authentication factor.
- Do not assume that a familiar fingerprint guarantees a safe request.
- Combine it with other signals and monitor false positives.

### 7.3 CAPTCHA should be applied selectively

CAPTCHA introduces friction and can affect accessibility and user experience.

Use it when the risk assessment justifies the extra step. Also consider how the application handles users who cannot complete a particular CAPTCHA challenge.

### 7.4 Be careful with account lockouts

An aggressive lockout policy can be abused to prevent legitimate users from signing in.

Consider risk-based challenges and carefully designed recovery mechanisms rather than making account lockout the only response to failed attempts.

### 7.5 Keep the risk check lightweight

The risk-assessment layer is intended to protect an expensive operation.

If the risk check itself performs expensive database queries or complex processing for every request, it may become another bottleneck.

Keep the pre-check efficient and design its dependencies to handle high request volumes.

### 7.6 Measure both security and user experience

Useful metrics to consider include:

- Login request volume.
- Number of requests rejected before password verification.
- Number of CAPTCHA challenges presented.
- CAPTCHA completion rate.
- Failed-login rate.
- CPU usage associated with password verification.
- Login latency.
- Legitimate-user challenge and rejection rates.

A defence is not successful if it blocks bots but also prevents a large number of legitimate users from signing in.

### 7.7 Use defence in depth

The risk-based approach should be considered one layer of login protection, not the entire security design.

Other controls may be relevant depending on the application, such as network-level traffic controls, monitoring, alerting, secure credential handling, and incident-response procedures.

---

## 8. Important Terms to Understand

| Term                | Simple explanation                                                                                     |
| ------------------- | ------------------------------------------------------------------------------------------------------ |
| Distributed attack  | An attack in which requests come from many different sources                                           |
| Credential stuffing | Trying username/password combinations exposed in previous data breaches on other services              |
| Bcrypt              | A deliberately computationally expensive password-hashing algorithm                                    |
| CPU exhaustion      | Using so much processing capacity that normal application work becomes slow or unavailable             |
| TLS fingerprint     | A set of characteristics of a client's TLS connection that can help distinguish client implementations |
| Risk scoring        | Combining signals to estimate how risky a request may be                                               |
| CAPTCHA             | A challenge used to help distinguish human users from automated traffic                                |
| False positive      | A legitimate request incorrectly classified as suspicious                                              |
| Account lockout     | Temporarily or permanently preventing an account from signing in after specified conditions            |

---

## 9. System Design Interview: How to Structure the Answer

When asked this question in an interview, explain the solution in the following order:

1. **Clarify the attack:** Traffic is distributed across thousands of IPs, with only a few attempts per source and account.
2. **Explain the bottleneck:** Password verification with bcrypt is deliberately expensive and can consume CPU.
3. **Reject simplistic approaches:** IP blocking, fixed per-account limits, and aggressive account lockouts are insufficient or can harm legitimate users.
4. **Introduce the design:** Add a cheap risk-assessment layer before password verification.
5. **Explain the signals:** Combine TLS/client fingerprint, failed-attempt history, and previously seen-device information.
6. **Explain the actions:** Low risk proceeds, medium risk receives CAPTCHA, and high risk is dropped before bcrypt.
7. **Discuss trade-offs:** Fingerprints can be imitated, CAPTCHA adds friction, and false positives must be monitored.

### Sample concise interview answer

“I would put a lightweight risk-assessment layer in front of password verification. IP-based rate limiting alone is insufficient because the traffic is distributed across thousands of IPs, and per-account limits may not trigger when attackers make only one or two attempts per account. Since bcrypt verification is CPU-intensive, I would avoid sending every request through it. I would combine signals such as the TLS/client fingerprint, failed-attempt history, and whether the device has been seen before. Low-risk requests would proceed, medium-risk requests would receive a CAPTCHA challenge, and high-risk requests would be rejected before bcrypt. I would also monitor false positives so that legitimate users are not unnecessarily blocked.”

---

## 10. Quick Revision Notes

Remember these five points:

1. **The attack is distributed:** Blocking individual IPs is not enough.
2. **The expensive operation is bcrypt:** Every unnecessary verification consumes CPU.
3. **Assess risk early:** Put a cheap check before password verification.
4. **Combine signals:** Fingerprint, failed attempts, and device history are more useful together than individually.
5. **Apply different actions:** Low risk proceeds, medium risk gets CAPTCHA, and high risk is dropped before bcrypt.

## 11. Self-Assessment Questions

Try answering these without looking at the notes:

1. Why does IP-based rate limiting fail to fully address this attack?
2. Why can bcrypt become a bottleneck during a distributed login attack?
3. Why might a limit of five failed attempts per account not stop credential stuffing?
4. How can account lockout be abused against legitimate users?
5. What information can contribute to a TLS/client fingerprint?
6. Why should a fingerprint not be treated as definitive proof of a genuine client?
7. What action should the system take for low-, medium-, and high-risk requests?
8. Why should risk assessment happen before bcrypt?
9. What is a false positive in this context?
10. Which metrics would help determine whether the protection is working?

---

## 12. Final Takeaway

The key lesson is **to protect expensive operations with inexpensive checks**.

```txt
Do not send every login request directly to password verification. First assess the request using multiple lightweight signals, then apply a risk-appropriate action. The goal is to reduce automated traffic and protect server resources while keeping the login experience usable for legitimate customers.
```
