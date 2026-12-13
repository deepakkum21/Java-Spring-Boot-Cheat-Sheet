# Kubernetes + HashiCorp Vault Integration

![hashicorp vault](./img/hashicorp-vault.png)

**Source:** (`https://www.youtube.com/shorts/H5NR9Ocqhvc`)

## 1. Why Not Plain Kubernetes Secrets or Static Passwords?

- **Kubernetes Secrets Are Encoded, Not Encrypted by Default:** Base64 encoding is reversible by anyone with read access to the secret.
- **No Extra Static Secret to Bootstrap Vault:** Instead of giving the app a separate static password/token for Vault, Vault can authenticate workloads using their existing Kubernetes identity.
- **Dynamic Credentials:** Vault can generate short-lived/temporary database credentials rather than relying on a single long-lived static password.

---

## 2. How Pod Authentication & Secret Delivery Work (Vault Agent Sidecar)

1. **Pod Identity (Service Account):** A pod (e.g., `payment-service`) is assigned a Kubernetes ServiceAccount, and Kubernetes mounts a service account token inside the pod to prove its identity.
2. **Auth Request to Vault:** A **Vault Agent** sidecar container running in the same pod reads the service account token and sends it to Vault along with a configured Vault role name.
3. **Token Validation:** Vault calls the Kubernetes API to verify the token and retrieve metadata such as the bound service account and namespace.
4. **Role & Policy Evaluation:** Vault checks that the authenticated service account/namespace matches the role and attaches policies granting access only to permitted paths (e.g., Postgres credentials, not other services' secrets).
5. **Vault Token & Secret Delivery:** If valid, Vault issues a short-lived Vault token to the agent, which fetches the secret and writes it to a file on a shared in-memory volume inside the pod for the application to read.

---

## 3. Scaling Across Many Services & Interview Takeaways

- **Per-Service Isolation at Scale:** For 100+ applications, each service gets its own Kubernetes ServiceAccount, Vault role, and least-privilege policy, with Vault Agent handling auth and secret rendering outside application code.
- **Division of Responsibilities:**
  - **Kubernetes:** Provides workload identity (ServiceAccount & mounted token).
  - **Vault:** Enforces identity verification, least-privilege policies, and secret issuance/rotation.
  - **Vault Agent:** Offloads authentication, token/secret retrieval, and file delivery so app code stays decoupled from Vault client logic.
