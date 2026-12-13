# Bloom Filters: System Design Study Notes

- **Source:** [KodeKloud YouTube Short](https://www.youtube.com/shorts/h7YBjUVZ_9Q)

## 1. The Interview Problem

**Question:** How do you instantly check if a new username is taken among **200 million users**?

- **Why "just query the database" fails:** High latency on every signup/username check and heavy load on primary storage for millions of lookups.
- **The Solution:** Use a **Bloom filter** as a fast, memory-efficient pre-check in front of the database.

---

## 2. How a Bloom Filter Works

A Bloom filter consists of:

1. A **bit array** of size $m$ bits, all initialized to `0`.
2. **$k$ independent hash functions**, each mapping an input string (like a username) to an array index between `0` and $m - 1$.

### Step-by-Step Example

#### A. Inserting an Existing User (`"rohit"`)

1. Hash `"rohit"` with 3 hash functions $\rightarrow$ suppose we get indices `5`, `20`, and `30`.
2. Set bits at indices `5`, `20`, and `30` to `1`.
3. Repeat this for all 200 million existing users. _(Actual usernames are not stored in the bit array.)_

#### B. Checking a New User — Definitely Not Present (`"mohit"`)

1. Hash `"mohit"` $\rightarrow$ suppose we get indices `5`, `20`, and `35`.
2. Check the array:
   - Index `5` is `1`
   - Index `20` is `1`
   - Index `35` is `0`
3. Because **at least one bit is `0`**, `"mohit"` **cannot** possibly have been inserted earlier.
4. **Result:** **100% definitely not taken** — allow signup immediately without touching the database.

#### C. Checking a New User — False Positive (`"rohan"`)

1. Suppose `"rohan"` is brand new, and hashing gives indices `40`, `50`, and `60`.
2. Suppose `40` was set by `"karan"`, `50` by `"arjun"`, and `60` by `"rahul"`.
3. All three positions happen to be `1` even though `"rohan"` never signed up.
4. **Result:** **Possibly taken (False Positive)** — fall back to querying the database to confirm whether `"rohan"` actually exists.

---

## 3. Key Properties: False Positives vs. False Negatives

| Outcome            | Bloom Filter Says | Reality                                    | Action Needed                    |
| :----------------- | :---------------- | :----------------------------------------- | :------------------------------- |
| **Zero found**     | Not in set        | **Always** not in set (no false negatives) | Accept immediately; skip DB      |
| **All ones found** | Probably in set   | May be in set **or** a false positive      | Check the database to be certain |

- **No False Negatives:** If a username was inserted, every one of its $k$ bits was set to `1` (and nothing resets bits to `0` in a standard Bloom filter). Thus, a `0` guarantees absence.
- **False Positives Are Possible:** Bits set by other users can collide and make a new username look present.

---

## 4. Sizing & Math (200 Million Users)

Given:

- Number of items: $n = 200,000,000$
- Target false positive rate: $p = 0.01$ ($1\%$, or 1 in 100)

Standard formulas:

- Optimal bit array size:
  $$m = -\frac{n \ln p}{(\ln 2)^2}$$
- Optimal number of hash functions:
  $$k = \frac{m}{n} \ln 2$$

### Calculation

- With $n = 200\text{M}$ and $p = 1\%$:
  - Bits per element: $\frac{m}{n} \approx 9.58$ bits (around **10 bits per username** in practical sizing).
  - Total array size: $\approx 1.92\text{ billion bits}$ (around **2 billion bits**, or roughly **230–240 MB** of RAM, compared to several GBs for full username records/indexes in a database).
  - Number of hash functions: $k \approx 6.64 \rightarrow$ **7 hash functions**.

---

## 5. Practical Implementation & Caveats

- **Redis / RedisBloom:** In production, teams often use Redis with the **RedisBloom** module (`BF.ADD`, `BF.EXISTS`, `BF.MADD`, `BF.MEXISTS`) instead of rolling their own bit array from scratch.
- **No Deletions in Standard Bloom Filters:** You cannot simply clear a bit to `0` when deleting a user because other users might share that bit. (If deletions are required, look into **Counting Bloom Filters** or **Cuckoo Filters**.)
- **Tune for Trade-offs:** Lowering the false positive rate $p$ increases memory usage ($m$) and hash work ($k$); raising $p$ saves memory at the cost of more database fallback queries.

---

## 6. Quick Interview Summary (30-Second Answer)

> "To check if a username exists among 200 million users with low latency, I'd use a Bloom filter ahead of the database. It uses a bit array and multiple hash functions to mark positions as `1` on signup. If any bit is `0`, the username is guaranteed available without a DB hit. If all bits are `1`, it might be a false positive, so we verify against the database. For 200M users at a 1% false positive rate, it takes roughly ~10 bits per user (~2 billion bits / ~240 MB) and ~7 hash functions—easily fitting in memory or RedisBloom."
