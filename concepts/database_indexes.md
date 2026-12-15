# Database Indexes — Interview Study Guide

![](./img/db-index1.png)

![](./img/db-index2.png)

## 1. What Is a Database Index & Why Do We Need It?

- **Core Concept:** An index is a separate data structure (most commonly a **B+ Tree**) that stores a sorted copy of selected column(s) along with pointers to the corresponding full table rows.
- **Without an Index (Full Table Scan — $O(N)$):** The database must read data pages sequentially from start to finish to find matching rows. On a table with tens or hundreds of millions of rows, this causes heavy disk I/O and high query latency.
- **With a B+ Tree Index ($O(\log N)$):** The database traverses a shallow, balanced tree (typically 3–4 levels even for millions of rows) directly to the target leaf node and jumps to the matching row(s).
- **Linked Leaf Nodes:** In a **B+ Tree**, all values live in the leaf nodes, and leaf nodes are linked sequentially—making both **point lookups** (`=`) and **range scans** (`BETWEEN`, `>`, `<`, `ORDER BY`) fast.

```
Without Index: Full Table Scan O(N)
[Row 1] -> [Row 2] -> [Row 3] -> ... -> [Row 42] -> ... -> [Row 300,000,000]

With B+ Tree Index: O(log N)
                [ 25 | 50 | 75 ]             (Root Node)
                 /            \
       [ 35 | 45 ]            [ ... ]        (Internal Branch Nodes)
          /
[ 41 | 42 | 43 | 44 ] <--> [ 45 | 46 ... ]   (Linked Sorted Leaf Nodes)
       │
       ▼ (Direct Pointer Jump)
[ Table Row 42: ID=42, Name=Alice, ... ]
```

---

## 2. Clustered vs. Non-Clustered (Secondary) Indexes

| Feature                | Clustered Index                                                                                      | Non-Clustered (Secondary) Index                                                                                                  |
| :--------------------- | :--------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------- |
| **How Data Is Stored** | Determines the **physical sort order** of actual table rows on disk; leaf nodes _are_ the data rows. | Stored separately from the table; leaf nodes contain indexed key(s) + a **pointer** (Primary Key or Row ID).                     |
| **Count per Table**    | **At most 1** per table (usually the Primary Key).                                                   | **Multiple** allowed per table.                                                                                                  |
| **Lookup Cost**        | Single tree traversal returns the entire row directly.                                               | Traverses the secondary index, then performs a second lookup (**Key/RID Lookup**) into the table/clustered index unless covered. |

- **Covering Index (Index-Only Scan):** If a non-clustered index already includes every column required by a `SELECT` query (e.g., `CREATE INDEX idx_user_email_name ON users(email) INCLUDE (name)`), the database satisfies the query directly from the index leaf nodes without touching the main table.

---

## 3. Composite Indexes & The Leftmost Prefix Rule

A **composite (multi-column) index** orders rows lexicographically by the columns in the exact order defined: e.g., `INDEX (last_name, first_name, age)`.

- **The Leftmost Prefix Rule:** The database can use the index only when the query filters from the **leftmost column** without skipping leading columns:
  - `WHERE last_name = 'Smith'` $\rightarrow$ **Uses index**
  - `WHERE last_name = 'Smith' AND first_name = 'Alan'` $\rightarrow$ **Uses index**
  - `WHERE last_name = 'Smith' AND first_name = 'Alan' AND age = 30` $\rightarrow$ **Uses index**
  - `WHERE first_name = 'Alan'` $\rightarrow$ **Cannot use index** (skips `last_name`)
  - `WHERE last_name = 'Smith' AND age = 30` $\rightarrow$ **Partially uses index** (uses `last_name` only; `age` cannot use tree ordering because `first_name` was skipped)
- **Column Ordering Heuristic:** Put **equality predicates (`=`) first**, followed by **range/sort predicates (`>`, `<`, `BETWEEN`, `ORDER BY`)**, and place **high-selectivity** columns earlier when filtering together.

---

## 4. Common Index Types & When to Use Them

| Index Type               | Underlying Structure                    | Best For                                                                                                | Limitations                                                                 |
| :----------------------- | :-------------------------------------- | :------------------------------------------------------------------------------------------------------ | :-------------------------------------------------------------------------- |
| **B-Tree / B+ Tree**     | Balanced multi-way search tree          | Default general-purpose index; `=`, `<`, `<=`, `>`, `>=`, `BETWEEN`, prefix `LIKE 'abc%'`, `ORDER BY`.  | Cannot use tree order for leading-wildcard `LIKE '%abc'`.                   |
| **Hash Index**           | Hash table buckets                      | Fast $O(1)$ exact-match equality lookups (`=`).                                                         | Does **not** support range queries (`>`, `<`), prefix searches, or sorting. |
| **GIN / Inverted Index** | Token/element-to-document posting lists | Full-text search, JSONB keys/values, arrays.                                                            | Higher write amplification and index size.                                  |
| **Bitmap Index**         | Bit arrays per distinct value           | Low-cardinality columns (e.g., `status`, `boolean`, `gender`) in read-heavy analytical/OLAP warehouses. | Poor concurrency under frequent OLTP row updates (locking).                 |

---

## 5. Why Indexes Can Hurt Performance (Write & Storage Overhead)

Indexes are **not free**—every index trades write speed and disk space for faster reads:

1. **Slower Writes (`INSERT`, `UPDATE`, `DELETE`):** Every write that affects indexed columns must update the table _and_ keep every secondary index tree balanced (causing page splits and extra I/O).
2. **Storage & Memory Pressure:** Indexes consume disk space and compete for RAM in the database buffer pool/cache.
3. **Low Selectivity / Cardinality:** Indexing a column with very few distinct values (e.g., `is_active` boolean where 95% of rows are `true`) often leads the query optimizer to ignore the index and perform a sequential scan anyway.

---

## 6. Common Reasons an Index Is Ignored (Interview Pitfalls)

- **Wrapping an indexed column in a function or expression:** `WHERE LOWER(email) = 'a@b.com'` or `WHERE YEAR(created_at) = 2026` bypasses a standard index on `email` / `created_at` (fix with functional/expression indexes or sargable range predicates like `created_at >= '2026-01-01' AND created_at < '2027-01-01'`).
- **Leading wildcard in `LIKE`:** `WHERE name LIKE '%son'` prevents B-Tree traversal (use full-text/trigram indexes instead).
- **Implicit type conversion:** Comparing a `VARCHAR` indexed column to an integer (`WHERE phone_number = 12345`) forces a cast on every row.
- **Violating the Leftmost Prefix Rule:** Filtering on non-leading columns of a composite index.
- **Small tables or low selectivity:** When a query returns a large percentage of the table (e.g., >15–20%), sequential I/O is faster than random I/O from index lookups.

---

## 7. Quick Interview Cheat Sheet

- **How do you diagnose a slow query?** Run `EXPLAIN` / `EXPLAIN ANALYZE` to check whether the query planner chooses `Index Scan` / `Index Only Scan` vs. `Seq Scan` (Full Table Scan) and inspect row estimates vs. actual rows.
- **How do you add an index safely in production?** Build it **concurrently / online** (`CREATE INDEX CONCURRENTLY` in PostgreSQL or `ALGORITHM=INPLACE, LOCK=NONE` in MySQL) so live reads and writes are not blocked by table locks.
- **Golden Rule:** Index for your **critical read query patterns** (via `WHERE`, `JOIN`, `ORDER BY`), keep composite column order aligned with equality-before-range and leftmost prefix rules, and prune unused indexes to protect write throughput.
