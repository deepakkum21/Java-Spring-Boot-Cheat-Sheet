# System Design Interview: File Uploader (Google Drive / Dropbox Style)

> A structured, interview-ready guide covering direct-to-S3 uploads, chunking/resumability, checksums, client-side concurrency control, deduplication, and high-value follow-up cross-questions.

---

![](./img/file-uploader.png)

## 1. Problem Statement & Core Requirements

**Interview Prompt:**

> _"Design a scalable file uploader similar to Google Drive."_

**Clarifying Scale Numbers (from the scenario):**

- **Users:** 10 million users
- **Batch Upload:** Up to 100 files simultaneously per user
- **Max File Size:** Up to $10\text{ GB}$ per file

> **Interview Tip (Sanity-Check the Math):** Literally multiplying $10^7 \text{ users} \times 100 \text{ files} \times 10\text{ GB}$ equals **$10\text{ Exabytes}$** at once. Always clarify **Daily Active Users (DAU)** vs. **Peak Concurrent Uploaders** and **Average File Size** vs. **Max File Size** early in the interview.

---

## 2. Core Q&A Breakdown

| Interviewer Question                                          | Bottleneck / Failure Mode                                                                                                | Recommended Solution                                                                                                                                                      |
| :------------------------------------------------------------ | :----------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **How does the file reach storage?**                          | Thousands of users streaming $10\text{ GB}$ files _through_ your app server saturates server bandwidth, memory, and CPU. | Issue **Pre-signed URLs** from the backend so the client uploads **directly to Object Storage (S3)**.                                                                     |
| **What if internet drops at 90%?**                            | Restarting a $10\text{ GB}$ upload from 0% wastes bandwidth and ruins user experience.                                   | **Chunking / Multipart Upload:** Split the $10\text{ GB}$ file into **1,000 chunks of $10\text{ MB}$** each. If 900 succeed, resume by uploading only the remaining 100.  |
| **What if a chunk gets corrupted in transit?**                | Corrupted bytes are silently stored, breaking the final file.                                                            | Compute and send a **Checksum** per chunk. S3 recalculates and verifies it; on mismatch, retry **only that chunk**.                                                       |
| **Should the app upload all 100 files at once?**              | Saturates the client's network, drains battery, and exhausts sockets.                                                    | **Client-side Queue + Bounded Concurrency:** Upload at most **5 chunks in parallel**; keep remaining chunks/files queued on the device.                                   |
| **What if the user re-uploads the exact same file tomorrow?** | Wastes network bandwidth and duplicates storage costs.                                                                   | **Deduplication:** Stream-compute a cryptographic **Hash (e.g., `SHA-256`)** before uploading. If the hash already exists, skip the upload and immediately mark it saved. |

---

## 3. End-to-End Direct-to-S3 Multipart Upload Flow

1. **Client Pre-Flight:**
   - Stream-reads the file chunk-by-chunk (avoiding loading $10\text{ GB}$ into RAM) to compute its full **`SHA-256` hash**.
   - Splits the file into **$10\text{ MB}$ chunks** ($10\text{ GB} / 10\text{ MB} \approx 1{,}000\text{ chunks}$).
2. **`POST /uploads/init`:**
   - Server checks the hash in Metadata DB / Redis (deduplication check).
   - If new, server creates a metadata record (`status = UPLOADING`), calls S3 **`CreateMultipartUpload`** to get an `uploadId`, and returns a batch of **Pre-signed URLs** (e.g., 10–50 at a time to avoid expiration issues).
3. **Direct `PUT` to S3 (Bounded Queue):**
   - Client uploads **up to 5 chunks concurrently** directly to S3 with a per-chunk checksum header (e.g., `CRC32C` / `SHA-256`).
   - Upon success, S3 returns an **`ETag`**, which the client saves locally (SQLite/IndexedDB) and syncs with the backend.
   - On failure or network drop, retry failed chunks using **Exponential Backoff + Jitter**.
4. **Resuming Interrupted Uploads:**
   - When connectivity returns, the client queries completed `partNumber`s (`ListParts` or Metadata DB) and uploads **only the missing chunks**.
5. **`POST /uploads/complete`:**
   - Server calls S3 **`CompleteMultipartUpload`** with the ordered list of `(partNumber, ETag)`, updates file status to `READY`, and emits an async event to **Kafka / SQS** for downstream processing.

---

## 4. High-Level Architecture

```text
[Mobile / Web Client]
   │  • Chunking (10 MB) + Stream SHA-256 + Local Queue (5 concurrent)
   │
   ├── 1. POST /uploads/init (hash check, uploadId, batch pre-signed URLs)
   ├── 3. POST /uploads/complete (partNumber + ETag list)
   ▼
[API Gateway / Upload Service] ◄──► [Metadata DB (files, parts, ref_count)]
   │                                       │
   │  2. Direct PUT (chunk + checksum)     ▼ (cache hot hashes)
   ▼                                   [Redis]
[Object Storage (S3 Multipart)]
   │
   │  4. Upload-Complete Event
   ▼
[SQS / Kafka] ──► [Async Workers: Virus Scan, Thumbnails, Indexing]
```

---

## 5. High-Value Interview Follow-Up Questions

### Q1: What if an upload takes 3 hours and the Pre-signed URL expires in 1 hour?

- On receiving `403 Expired`, the client calls `POST /uploads/refresh-urls` with `uploadId` and the remaining `partNumber`s.
- The backend validates authorization and issues fresh Pre-signed URLs—already-uploaded chunks do **not** need to be re-uploaded.

### Q2: How do you clean up abandoned incomplete uploads (e.g., user uploads 500 chunks and uninstalls the app)?

- Configure an S3 **Lifecycle Rule (`AbortIncompleteMultipartUpload`)** to automatically purge orphaned multipart chunks after a window (e.g., 24–72 hours or 7 days).
- Run a background job marking stale `UPLOADING` rows in the Metadata DB as `EXPIRED`.

### Q3: What are the security & deletion traps with global deduplication?

- **Hash Oracle Privacy Leak:** Returning _"file already exists"_ for a global hash lets an attacker probe whether another user has uploaded a specific sensitive file.
  - _Fix:_ Scope deduplication **per-user / per-tenant**, or require **Proof of Ownership** (challenging the client for hashes of random chunks) before instant-linking globally.
- **Safe Deletion (`ref_count`):** Never delete the S3 object when User A deletes a deduplicated file if User B still references it. Track a **`ref_count`** in the Metadata DB (or use mark-and-sweep garbage collection) and delete from S3 only when `ref_count == 0`.

### Q4: How would you handle a tiny 1 KB edit inside a 10 GB file?

- Use **Block-level / Content-Defined Chunking (Delta Sync)**—only modified chunks are uploaded, and the Metadata DB stores the new file version as an ordered list of existing + new chunk IDs.

### Q5: When should virus scanning, thumbnail generation, and search indexing run?

- **Never block the upload path.** Trigger them asynchronously via S3 event notifications pushed to **Kafka / SQS**. Keep the file in a `PENDING_SCAN` quarantine state until virus scanning passes before allowing sharing or downloads.

---

## 6. Quick Summary Cheat Sheet

- **Upload Path:** Direct-to-S3 via **Pre-signed URLs** (never proxy $10\text{ GB}$ through app servers).
- **Resumability:** **$10\text{ MB}$ Multipart Chunks** (S3 supports $5\text{ MB}$–$5\text{ GB}$ per part, up to $10{,}000$ parts).
- **Integrity:** Per-chunk **Checksum** (`CRC32C` / `SHA-256`) + retry only corrupted chunks.
- **Client Throttling:** Queue on device, **5 concurrent chunks** max (adaptive to network + exponential backoff).
- **Deduplication:** Stream-computed **`SHA-256` hash** + `ref_count` + per-tenant privacy protection.
