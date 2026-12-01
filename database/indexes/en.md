# Database Indexes

> **One-line mental model:** An index is a separate, sorted data structure
> (usually a B+tree) that maps column values → row locations, so the database
> can jump to matching rows in a few page reads instead of scanning the whole
> table — paid for with extra disk space and slower writes.

Related topics:
N+1 query problem (`../n-plus-one/`, planned) ·
Query planner / EXPLAIN (`../query-planning/`, planned) ·
[Database Transactions](../transactions/en.md) · MVCC (`../mvcc/`, planned) ·
[GraphQL](../../backend/graphql/en.md) (resolvers are a common source of unindexed lookups) ·
[Connection Pooling](../connection-pooling/en.md) (faster queries hold pooled connections for less time)

---

## 1. What is it?

A **database index** is an auxiliary data structure that the database keeps
in sync with a table, organized so that rows can be found by the values of
one or more columns **without reading every row**.

The book analogy is the classic one and it's accurate:

- The **table** is the book's pages, in whatever order things were written.
- The **index** is the alphabetical index at the back: `"MVCC" → p. 212, 318`.
- You look up the term (fast, because it's sorted), then go to the pages.

In most relational databases (PostgreSQL, MySQL/InnoDB, SQL Server, Oracle,
SQLite) the default index type is a **B-tree** — in practice a **B+tree**
variant, where all keys live in leaf pages that are linked together.

## 2. Why does it exist?

Without an index, the only way to answer

```sql
SELECT * FROM users WHERE email = 'alice@example.com';
```

is a **sequential scan** (full table scan): read every page of the table and
check every row. That's O(n). For 50 million users it means reading
gigabytes from disk/cache to return one row.

Databases store data in fixed-size **pages** (8 KB in PostgreSQL, 16 KB by
default in InnoDB). Disk and cache I/O happen per page, so the real cost of a
query is roughly *how many pages it touches*. An index exists to reduce that
number from "all of them" to "a handful".

## 3. What problem does it solve?

| Without index                          | With a suitable index                              |
|----------------------------------------|----------------------------------------------------|
| `WHERE col = ?` scans every row        | ~3–4 page reads to reach the matching leaf         |
| `ORDER BY col LIMIT 10` sorts all rows | Read the first 10 entries — already sorted         |
| Range `WHERE created_at > ?` scans all | Seek to start, walk leaf pages forward             |
| Uniqueness check on insert scans table | Unique index lookup (this is how `UNIQUE` works)   |
| Joins on `orders.user_id` scan per row | Index lookup per outer row (nested loop) is cheap  |

It also enforces constraints: `PRIMARY KEY` and `UNIQUE` are implemented
*with* unique indexes.

## 4. How does it work?

### 4.1 Simple mental model

A sorted list of `(value, pointer-to-row)` pairs. Because it's sorted, you
can binary-search it instead of scanning.

```
index on users(email)                 table (heap) — unordered
-------------------------             -----------------------------
alice@example.com  → row 7    ───►    row 7: id=7, alice@..., ...
bob@example.com    → row 2
carol@example.com  → row 9
...
```

### 4.2 Actual mechanism — the B+tree

A sorted array is great for reads but terrible for inserts (shifting
millions of entries). A **B+tree** keeps data sorted *and* cheap to update by
splitting it into pages arranged in a shallow, wide tree:

```
                       ┌───────────────────────┐
  root page            │   [ g ]     [ p ]     │
                       └──┬─────────┬──────┬───┘
                 < g      │  g..p   │      │  ≥ p
             ┌────────────┘         │      └────────────┐
             ▼                      ▼                   ▼
  internal  ┌──────────┐      ┌──────────┐       ┌──────────┐
  pages     │ [c] [e]  │      │ [j] [m]  │       │ [s] [v]  │
            └─┬──┬──┬──┘      └─┬──┬──┬──┘       └─┬──┬──┬──┘
              ▼  ▼  ▼           ▼  ▼  ▼            ▼  ▼  ▼
  leaf      [a b][c d][e f] ⇄ [g h i][j k l][m n o] ⇄ [p q r]...
  pages      each entry = (key, pointer to row)   leaves are a linked list
```

Key properties:

- **Wide fan-out.** Each 8–16 KB page holds hundreds of keys, so each level
  multiplies capacity by hundreds. A tree of height 3–4 can address hundreds
  of millions of rows. Lookup cost = height of the tree ≈ 3–4 page reads,
  and the upper levels are almost always cached in memory.
- **Balanced.** Every leaf is at the same depth. Inserts that overflow a
  page **split** it and push a separator key up; the tree grows from the root.
- **Linked leaves.** Range scans and `ORDER BY` find the first key, then walk
  sideways through leaves — no re-descending the tree.

### 4.3 Step by step: an indexed lookup

```sql
SELECT id, name FROM users WHERE email = 'kim@example.com';
```

1. **Planner** sees an index on `email`, estimates 1 matching row
   (from table statistics), and picks an *Index Scan*.
2. **Descend**: root page → compare `'kim…'` against separator keys → choose
   child → internal page → … → leaf page. (~3 page reads, usually cached.)
3. **Find entry** in the leaf: `('kim@example.com', TID (4521, 3))`
   — in PostgreSQL a TID is (heap page number, item slot).
4. **Fetch the row** from the table at that location (1 more page read),
   because the index only contains `email`, not `id` or `name`.
5. **Visibility check** (MVCC): is this row version visible to my
   transaction? If yes, return it.

Total: ~4–5 page reads instead of every page of the table.

### 4.4 Heap tables vs clustered indexes (implementation detail)

Where the index pointer points depends on the engine:

```
PostgreSQL (heap table)                     MySQL InnoDB (clustered index)
--------------------------                  ------------------------------
table = unordered heap pages                table IS the B+tree on PRIMARY KEY
every index → TID (physical location)       leaf pages of PK index hold full rows
                                            secondary index leaf → PK value
lookup by secondary index:                  lookup by secondary index:
  index → TID → heap page                     secondary index → PK value
                                              → descend PK index → row
```

Consequences in InnoDB:

- Primary key lookups are the fastest path (the row *is* in the leaf).
- Every secondary index stores a copy of the PK, so a wide PK
  (e.g. a long string) bloats every index.
- Random PKs (UUIDv4) insert all over the clustered tree, causing page splits
  and poor cache locality; sequential keys (auto-increment, UUIDv7) append at
  the right edge. This also matters, less dramatically, for PostgreSQL B-tree
  indexes on random values.

### 4.5 Writes: what an index costs

Every `INSERT` must add an entry to **every** index on the table. `DELETE`
and `UPDATE` must maintain them too (exact mechanics differ: PostgreSQL
creates new row versions and can skip index updates via **HOT updates** when
no indexed column changes and the page has free space).

So each index:

- uses disk and buffer-cache memory,
- adds write amplification (more pages dirtied, more WAL/redo log),
- adds work for `VACUUM` (PostgreSQL) / purge (InnoDB).

## 5. Core concepts

### 5.1 Selectivity and why the planner may ignore your index

**Selectivity** = fraction of rows a condition matches. Indexes win when it's
small. If `WHERE status = 'active'` matches 90% of rows, jumping between index
and table for each row (random I/O) is *slower* than one sequential scan, so
the cost-based planner chooses a Seq Scan. That's correct behavior, not a bug.

PostgreSQL also has a middle ground, **Bitmap Index Scan → Bitmap Heap Scan**:
collect all matching TIDs from the index, sort them by page, then read each
needed table page once.

### 5.2 Composite (multi-column) indexes and the leftmost-prefix rule

An index on `(a, b, c)` is sorted by `a`, then `b` within equal `a`, then `c`.
Like a phone book sorted by (last name, first name):

| Query condition                       | Uses index efficiently?                       |
|---------------------------------------|-----------------------------------------------|
| `a = 1`                               | ✅ prefix                                      |
| `a = 1 AND b = 2`                     | ✅ prefix                                      |
| `a = 1 AND b = 2 AND c > 5`           | ✅ equality on a,b then range on c             |
| `a = 1 AND c = 3`                     | ⚠️ seeks on `a`, filters `c` inside that range |
| `b = 2`                               | ❌ normally not (no leading column)            |
| `a > 1 AND b = 2`                     | ⚠️ range on `a` — `b` can't narrow the seek    |

Rule of thumb for column order: **equality columns first, then the range or
sort column**.

Caveat: some engines can do a **skip scan** when the leading column has few
distinct values (MySQL 8.0.13+, PostgreSQL 18+ for B-tree). Don't design
around it — treat it as a bonus.

### 5.3 Covering indexes / index-only scans

If the index contains every column the query needs, the database can skip the
table lookup entirely.

```sql
-- PostgreSQL 11+: INCLUDE adds non-key payload columns to leaf entries
CREATE INDEX orders_user_created_idx
  ON orders (user_id, created_at) INCLUDE (total);

SELECT created_at, total FROM orders WHERE user_id = 42;  -- Index Only Scan
```

In PostgreSQL an index-only scan still has to confirm visibility; it can skip
the heap only for pages marked all-visible in the **visibility map**
(maintained by VACUUM). In InnoDB, any secondary index implicitly "covers"
the PK columns.

### 5.4 Other index variants

| Variant              | Example                                                     | Use when                                  |
|----------------------|-------------------------------------------------------------|-------------------------------------------|
| Unique               | `CREATE UNIQUE INDEX ON users (email);`                     | Enforce uniqueness                         |
| Partial (PostgreSQL) | `... ON orders (created_at) WHERE status = 'pending';`      | Queries always target a small subset       |
| Expression           | `... ON users (lower(email));`                              | Query filters on a function of a column    |
| Descending / mixed   | `... ON posts (user_id, created_at DESC);`                  | Mixed-direction `ORDER BY`                 |

### 5.5 Other index types (beyond B-tree)

| Type          | Good for                                                | Example engine          |
|---------------|---------------------------------------------------------|-------------------------|
| B-tree        | `=`, `<`, `>`, `BETWEEN`, `ORDER BY`, prefix `LIKE 'x%'`| Everyone (default)      |
| Hash          | Equality only                                           | PostgreSQL, MySQL MEMORY|
| GIN           | "Contains": JSONB keys, arrays, full-text search        | PostgreSQL              |
| GiST / SP-GiST| Geometry, ranges, nearest-neighbor                      | PostgreSQL (PostGIS)    |
| BRIN          | Huge, naturally ordered tables (append-only time data)  | PostgreSQL              |
| LSM-tree      | Write-heavy workloads (structure of the whole store)    | RocksDB, Cassandra      |

## 6. Practical examples (PostgreSQL)

### 6.1 Before and after

```sql
CREATE TABLE orders (
  id          bigserial PRIMARY KEY,
  user_id     bigint      NOT NULL,
  status      text        NOT NULL,
  total       numeric     NOT NULL,
  created_at  timestamptz NOT NULL DEFAULT now()
);

EXPLAIN ANALYZE
SELECT * FROM orders WHERE user_id = 42 ORDER BY created_at DESC LIMIT 20;
```

Without an index (illustrative output, numbers vary):

```
Limit  (actual time=812.4..812.4 rows=20 loops=1)
  ->  Sort  (actual time=812.4..812.4 rows=20 loops=1)
        Sort Key: created_at DESC
        ->  Seq Scan on orders  (actual time=0.02..811.9 rows=57 loops=1)
              Filter: (user_id = 42)
              Rows Removed by Filter: 9999943
```

```sql
CREATE INDEX CONCURRENTLY orders_user_created_idx
  ON orders (user_id, created_at DESC);
```

After:

```
Limit  (actual time=0.04..0.09 rows=20 loops=1)
  ->  Index Scan using orders_user_created_idx on orders  (actual time=0.04..0.08 rows=20 loops=1)
        Index Cond: (user_id = 42)
```

No sort node: the index already returns rows in the requested order, and
`LIMIT` stops after 20 entries.

### 6.2 Queries that silently can't use the index

```sql
-- Index on users(email)

WHERE lower(email) = 'alice@x.com'   -- ❌ function applied to column
                                     --    fix: index ON users (lower(email))

WHERE email LIKE '%@gmail.com'       -- ❌ leading wildcard: no sorted prefix to seek
                                     --    fix: reverse() expression index, or pg_trgm + GIN

WHERE created_at::date = '2026-11-17'  -- ❌ cast on column
WHERE created_at >= '2026-11-17'       -- ✅ rewrite as a range
  AND created_at <  '2026-11-18'

WHERE user_id = '42'                 -- usually fine in PostgreSQL (literal is coerced);
                                     -- but in MySQL, comparing a VARCHAR column to a
                                     -- number forces conversion per row and skips the index
```

Note: in PostgreSQL, `LIKE 'abc%'` can use a B-tree only if the column uses
the `C` collation or the index uses `text_pattern_ops`.

### 6.3 From application code (Node.js)

```js
// A typical endpoint: list a user's recent orders.
// The query is only fast because orders(user_id, created_at DESC) exists.
const { rows } = await pool.query(
  `SELECT id, total, created_at
     FROM orders
    WHERE user_id = $1
    ORDER BY created_at DESC
    LIMIT 20`,
  [userId],
);
```

## 7. Real-world backend usage

- **Foreign keys.** PostgreSQL does **not** automatically index the
  referencing column (`orders.user_id`); InnoDB does. Missing FK indexes cause
  slow joins and slow `DELETE`s on the parent table (each delete checks the
  child table).
- **Keyset (cursor) pagination** relies on an index:
  `WHERE (created_at, id) < ($1, $2) ORDER BY created_at DESC, id DESC LIMIT 20`
  stays fast at page 10,000, unlike `OFFSET 200000`.
- **Unique business rules** ("one active subscription per user") →
  partial unique index:
  `CREATE UNIQUE INDEX ON subscriptions (user_id) WHERE status = 'active';`
- **Job queues in Postgres** (`SELECT ... FOR UPDATE SKIP LOCKED`) need an
  index on the "ready" condition, often partial.
- **Migrations on big tables.** Plain `CREATE INDEX` in PostgreSQL blocks
  writes for the duration; use `CREATE INDEX CONCURRENTLY` (slower, can't run
  inside a transaction, may leave an `INVALID` index if it fails).
- **Finding what to index:** `pg_stat_statements` for slowest queries,
  `pg_stat_user_indexes.idx_scan = 0` for unused indexes, MySQL slow query log.

## 8. Comparison with related concepts

| Concept                 | Relationship to indexes                                                 |
|-------------------------|-------------------------------------------------------------------------|
| Primary key             | A constraint; implemented with a unique index (clustered in InnoDB)     |
| Sorting / `ORDER BY`    | A matching index removes the sort step                                  |
| Caching (Redis)         | Avoids the query entirely; an index makes the query itself cheap        |
| Partitioning            | Splits the table so scans touch fewer partitions; complements indexes   |
| Materialized view       | Precomputes results of an expensive query; can itself be indexed        |
| Search engine (Elastic) | Inverted index for full-text relevance; B-tree is for exact/range keys  |
| Hash map                | O(1) equality, but no ordering or ranges — that's why B-tree is default |

## 9. Common misconceptions

- **"More indexes = faster."** Reads maybe; every write pays for every index,
  and unused indexes still cost memory, WAL, and vacuum time.
- **"Index every column separately."** `(a)` + `(b)` is not `(a, b)`.
  Engines can combine them (bitmap AND, index merge) but a composite index is
  usually far better for `WHERE a = ? AND b = ?`.
- **"If an index exists, the query uses it."** The planner chooses by
  estimated cost. Low selectivity, stale statistics (`ANALYZE`), functions on
  columns, or type mismatches all lead to a Seq Scan.
- **"Seq Scan in EXPLAIN = bad."** For small tables or queries returning a
  large fraction of rows, it's the right plan.
- **"Low-cardinality columns are never worth indexing."** A boolean index is
  useless if 50/50 but great if you always query the 0.1% (`WHERE
  is_flagged`) — and a partial index is even better.
- **"Index lookup is O(1)."** B-tree is O(log n) — but with fan-out in the
  hundreds, log n is ~3–4, so it *feels* constant.
- **"Column order in a composite index doesn't matter."** It matters a lot
  (see the leftmost-prefix rule).

## 10. Backend perspective

Practical checklist:

1. **Index for your queries, not your schema.** Start from actual
   `WHERE` / `JOIN` / `ORDER BY` patterns of hot endpoints.
2. **Always `EXPLAIN ANALYZE`** suspicious queries; look for Seq Scan on big
   tables, large "Rows Removed by Filter", and explicit Sort nodes.
3. **Composite order:** equality columns → range/sort column.
   Design one index that serves `WHERE user_id = ? ORDER BY created_at`.
4. **Index foreign key columns** in PostgreSQL.
5. **Keep queries sargable** — don't wrap indexed columns in functions/casts;
   rewrite as ranges or add an expression index.
6. **Watch write-heavy tables**; drop indexes with `idx_scan = 0` after
   verifying they're not backing constraints or replicas' queries.
7. **Use `CREATE INDEX CONCURRENTLY`** (Postgres) / online DDL (MySQL) in
   production migrations.
8. **Prefer sequential keys** (bigint identity, UUIDv7) for primary keys on
   high-insert tables, especially in InnoDB.

## 11. Summary / mental model

```
Simple mental model   : the index at the back of a book — sorted keys pointing to pages.
Actual mechanism      : a B+tree of fixed-size pages; descend root → leaf in ~3–4 page
                        reads, then fetch the row (unless the index covers the query);
                        leaves are linked, so ranges and ORDER BY are sequential walks.
Implementation detail : Postgres heap + TIDs, visibility map, HOT updates, bitmap scans;
                        InnoDB clustered PK, secondary indexes store PK values; page sizes
                        8 KB / 16 KB; planner picks plans by estimated cost.
Specification         : SQL standard defines constraints (PRIMARY KEY, UNIQUE) but not
                        CREATE INDEX — index types and syntax are vendor-specific.
```

Remember these three sentences:

1. **An index trades write cost and space for fewer pages read.**
2. **A B-tree is sorted, so it serves equality, ranges, and ordering — on a
   leftmost prefix of its columns.**
3. **The planner decides; verify with `EXPLAIN ANALYZE`, not intuition.**

## 12. Practice assignment

Goal: watch the planner switch between Seq Scan and index scans, reproduce
the index mistakes juniors make most often, and fix each one. Time: ~1–2 hours.

### Setup

```bash
# no -p flag needed: everything runs through docker exec
docker run --name idx-lab -e POSTGRES_PASSWORD=postgres -d postgres:17
docker exec -it idx-lab psql -U postgres
```

```sql
\timing on

CREATE TABLE users (
  id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email      text        NOT NULL,
  created_at timestamptz NOT NULL
);

CREATE TABLE orders (
  id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  user_id    bigint      NOT NULL REFERENCES users (id),
  status     text        NOT NULL,
  total      numeric     NOT NULL,
  created_at timestamptz NOT NULL
);

-- 100k users, mixed-case emails like real sign-up data
INSERT INTO users (email, created_at)
SELECT 'User' || i || '@Example.com', now() - random() * interval '730 days'
FROM generate_series(1, 100000) AS i;

-- 2M orders for users 1..90000 only (users 90001..100000 have no orders)
-- status: ~90% delivered, ~9% cancelled, ~1% pending
INSERT INTO orders (user_id, status, total, created_at)
SELECT 1 + floor(random() * 90000)::bigint,
       CASE WHEN r < 0.90 THEN 'delivered'
            WHEN r < 0.99 THEN 'cancelled'
            ELSE 'pending' END,
       round((random() * 500)::numeric, 2),
       now() - random() * interval '365 days'
FROM (SELECT random() AS r FROM generate_series(1, 2000000)) AS s;

VACUUM ANALYZE;   -- fresh statistics + visibility map; always do this after a bulk load
```

Loading takes a few seconds. `orders` is about 146 MB, or ~18,700 pages of
8 KB (`SELECT pg_relation_size('orders') / 8192;`). Keep that number in mind.

Throughout, use `EXPLAIN (ANALYZE, BUFFERS)`. Timings vary from machine to
machine, so judge by **plan node types** and **Buffers** (pages touched,
`shared hit` + `read`), not by milliseconds. Note that `EXPLAIN ANALYZE`
really executes the statement.

### Task 1 — Observe: Seq Scan vs index lookup (easy)

```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE user_id = 42;

CREATE INDEX orders_user_id_idx ON orders (user_id);

EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE user_id = 42;
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM orders WHERE user_id = 42 ORDER BY created_at DESC LIMIT 20;
```

For each plan, write down the scan node, the Buffers total, and whether
there is a `Sort` node.

<details><summary>Expected result</summary>

- Before the index: `Seq Scan` (usually `Parallel Seq Scan` under `Gather`) with `Filter: (user_id = 42)` and `Rows Removed by Filter` ≈ 667k per process (`loops=3`), so ~2M rows checked to return ~20. Buffers ≈ 18,700, which is the whole table.
- After: `Bitmap Heap Scan` on top of `Bitmap Index Scan on orders_user_id_idx` (an `Index Scan` is also possible) with `Index Cond: (user_id = 42)`. Buffers are in the **tens**: a few index pages plus about one heap page per matching row, because that user's ~20 orders are scattered across the table.
- The `ORDER BY ... LIMIT 20` query still has a **`Sort`** node. The index finds the rows, but it isn't sorted by `created_at` within a user. Task 3 fixes that.

</details>

### Task 2 — Observe: the planner ignores your index, and it's right (easy)

```sql
SELECT status, count(*) FROM orders GROUP BY status;
CREATE INDEX orders_status_idx ON orders (status);

EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE status = 'delivered';
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE status = 'pending';

SET enable_seqscan = off;   -- for experiments only, never in production
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE status = 'delivered';
RESET enable_seqscan;
```

Then build an index for the real use case, a "pending orders" queue, and
compare sizes:

```sql
CREATE INDEX orders_pending_idx ON orders (created_at) WHERE status = 'pending';
EXPLAIN SELECT * FROM orders WHERE status = 'pending' ORDER BY created_at LIMIT 50;
SELECT indexrelname, pg_size_pretty(pg_relation_size(indexrelid))
FROM pg_stat_user_indexes WHERE relname = 'orders';
```

<details><summary>Expected result</summary>

- `delivered` (~90% of rows) → `Seq Scan`, even though the index exists. This is low selectivity (5.1).
- `pending` (~1%) → `Index Scan` or `Bitmap Heap Scan` using `orders_status_idx`.
- When forced with `enable_seqscan = off`, the `delivered` query uses the index but is **not faster**: about the same or slower, with extra index pages on top of reading every heap page anyway. On a laptop where the whole table is cached the gap is small. On a table much bigger than RAM, random heap access makes it far worse.
- The queue query uses `Index Scan using orders_pending_idx` with no `Sort`. The partial index is a few hundred kB, while `orders_status_idx` is ~13 MB, because it only stores the 1% of rows you ever ask for.

Clean up: `DROP INDEX orders_status_idx, orders_pending_idx;`

</details>

### Task 3 — Break it: wrong column order in a composite index (medium)

A teammate wants to speed up the "recent orders of a user" endpoint (6.3)
and reasons, "the query is about time, so `created_at` goes first":

```sql
DROP INDEX orders_user_id_idx;
CREATE INDEX orders_created_user_idx ON orders (created_at, user_id);

EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM orders WHERE user_id = 42 ORDER BY created_at DESC LIMIT 20;
```

What does the plan look like? Why? Then fix it, and try **two** variants of
the fix: `(user_id, created_at)` and `(user_id, created_at DESC)`.

<details><summary>Solution</summary>

Broken: `Seq Scan` + `Sort`, with Buffers ≈ the whole table. There is no
`Index Cond: (user_id = 42)` anywhere. The index is sorted by `created_at`
first, so the entries for user 42 are spread across the entire index. With
no leading `user_id`, there's nothing to seek on (the leftmost-prefix rule,
5.2).

```sql
DROP INDEX orders_created_user_idx;
CREATE INDEX orders_user_created_idx ON orders (user_id, created_at);
-- EXPLAIN again → Index Scan Backward using orders_user_created_idx
--                 Index Cond: (user_id = 42), no Sort, Buffers in the tens or fewer
```

- `(user_id, created_at)`: `Index Scan Backward`. A B-tree can be read in either direction, so an ascending index serves `ORDER BY created_at DESC` just fine.
- `(user_id, created_at DESC)`: a plain forward `Index Scan`. It performs the same here. `DESC` only matters for **mixed** directions, such as `ORDER BY a ASC, b DESC`.
- Bonus: `(user_id, created_at)` also serves `WHERE user_id = ?` alone, so a separate `(user_id)` index would now be redundant write overhead.

Keep `orders_user_created_idx` (drop the DESC variant if you created it).

</details>

### Task 4 — Break it: functions on an indexed column (medium)

**4a. Case-insensitive login.**

```sql
CREATE INDEX users_email_idx ON users (email);
EXPLAIN SELECT * FROM users WHERE lower(email) = 'user42@example.com';
-- "it's slow, let's drop lower()":
SELECT count(*) FROM users WHERE email = 'user42@example.com';
```

**4b. "Orders placed on a given day."**

```sql
CREATE INDEX orders_created_at_idx ON orders (created_at);
EXPLAIN SELECT count(*) FROM orders WHERE created_at::date = current_date - 7;
```

Explain both plans, then fix each one. For 4b, also try
`CREATE INDEX ON orders ((created_at::date));`. What happens, and why?

<details><summary>Solution</summary>

- 4a: `Seq Scan on users` with `Filter: (lower(email) = ...)`. The index stores `'User42@Example.com'`, not `lower(...)` of it. Dropping `lower()` gives an Index Scan and **0 rows**, which is fast but wrong.
  - Fix 1, expression index: `CREATE INDEX users_lower_email_idx ON users (lower(email));`, then `ANALYZE users;`. The plan becomes `Index Scan using users_lower_email_idx`. Before `ANALYZE` the row estimate is a generic guess (we saw `rows=500`). Afterwards it's ~1, because statistics on index expressions are only gathered by `ANALYZE`.
  - Fix 2, normalize on write: store `lower(email)` when inserting and query with a plain `email = $1` on the normal index. That's simpler, but it needs a data migration and every write path must normalize the same way.
- 4b: `Seq Scan` with `Filter: ((created_at)::date = ...)` (5.2/6.2: the cast is on the column).
  - Fix, rewrite as a half-open range: `WHERE created_at >= current_date - 7 AND created_at < current_date - 6` gives a `Bitmap Index Scan` / `Index Scan` (or `Index Only Scan`) on `orders_created_at_idx`.
  - The expression index fails with `ERROR: functions in index expression must be marked IMMUTABLE`. Converting `timestamptz` to `date` depends on the session's `TimeZone` setting, so the same row could map to different dates. An index can't store a value that changes with a session setting. The range rewrite has the same timezone semantics and needs no extra index.

Clean up: `DROP INDEX users_email_idx, orders_created_at_idx;`

</details>

### Task 5 — Break it: missing index on a foreign key (medium)

Remove every index that starts with `user_id`, then delete 100 users who
have **no** orders. Wrap it in a transaction so you can undo it:

```sql
DROP INDEX orders_user_created_idx;

BEGIN;
EXPLAIN (ANALYZE) DELETE FROM users WHERE id > 99900;
ROLLBACK;
```

Look at the last lines of the output. Then add an index and run it again.

<details><summary>Solution</summary>

- Broken: the `Delete` itself is fast (`Index Scan using users_pkey`), but there is a line like `Trigger for constraint orders_user_id_fkey: time=5000 calls=100`, which means **seconds**. For each deleted user, PostgreSQL must check that no order still references it, and without an index on `orders.user_id` every check is a full scan of 2M rows. The plan of that internal check doesn't appear in the output. Only the trigger time does.
- Fix: `CREATE INDEX orders_user_created_idx ON orders (user_id, created_at);` (or a plain `(user_id)` index), then rerun. The trigger time drops to around a millisecond. Any index whose **leading** column is `user_id` works.
- Why it matters: PostgreSQL does not index the referencing column for you (7). This exact plan is what makes "delete account" endpoints or cleanup jobs time out, and while they run they hold row locks.

</details>

### Task 6 — Stretch: index-only scans and the visibility map (hard)

Make sure `orders_user_created_idx` from the Task 5 fix exists.

```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT created_at, total FROM orders WHERE user_id = 42;

CREATE INDEX orders_user_created_cov_idx
  ON orders (user_id, created_at) INCLUDE (total);
EXPLAIN (ANALYZE, BUFFERS) SELECT created_at, total FROM orders WHERE user_id = 42;

UPDATE orders SET total = total + 1 WHERE user_id = 42;
EXPLAIN (ANALYZE, BUFFERS) SELECT created_at, total FROM orders WHERE user_id = 42;

VACUUM orders;
EXPLAIN (ANALYZE, BUFFERS) SELECT created_at, total FROM orders WHERE user_id = 42;
```

Track `Heap Fetches` and Buffers across the four runs.

<details><summary>Expected result</summary>

1. Without `INCLUDE`: `Bitmap Heap Scan` / `Index Scan`. `total` isn't in the index, so it has to visit about one heap page per row.
2. With the covering index: `Index Only Scan`, `Heap Fetches: 0`, and only a handful of buffers.
3. After the `UPDATE`: still `Index Only Scan`, but `Heap Fetches` > 0. The updated pages are no longer marked all-visible, so PostgreSQL has to visit the heap to check visibility (5.3). The old row versions' index entries are also still there until vacuum.
4. After `VACUUM`: `Heap Fetches: 0` again.

Takeaway: on a table with lots of updates, an "index-only" scan can quietly
behave like a normal index scan if vacuum falls behind.

</details>

### Task 7 — Stretch: what indexes cost on writes (medium)

```sql
CREATE TABLE orders_bare  (LIKE orders);
CREATE TABLE orders_heavy (LIKE orders);
CREATE INDEX ON orders_heavy (user_id);
CREATE INDEX ON orders_heavy (user_id, created_at);
CREATE INDEX ON orders_heavy (status);
CREATE INDEX ON orders_heavy (created_at);
CREATE INDEX ON orders_heavy (total);

INSERT INTO orders_bare  SELECT * FROM orders LIMIT 500000;
INSERT INTO orders_heavy SELECT * FROM orders LIMIT 500000;

SELECT relname, pg_size_pretty(pg_table_size(oid))   AS table_size,
                pg_size_pretty(pg_indexes_size(oid)) AS index_size
FROM pg_class WHERE relname IN ('orders_bare', 'orders_heavy');
```

<details><summary>Expected result</summary>

The insert into `orders_heavy` is **several times slower** (in one test,
~0.5 s vs ~4.5 s; your numbers will differ), and its five indexes take more
space than the table itself (~59 MB of indexes vs ~37 MB of table). Every
row is one heap write plus five B-tree inserts, each with its own WAL (4.5).
Before adding an index, ask which query it serves. To find indexes nobody
uses, check `pg_stat_user_indexes.idx_scan` after the workload has run for
a while.

</details>

### Check your understanding

1. In Task 1, why did the indexed lookup touch about one heap page per matching row instead of one page in total? What would change if the table were physically ordered by `user_id`?
2. With an index on `(user_id, created_at)`, which of these can seek on the index: `WHERE created_at > now() - interval '1 day'`, `WHERE user_id = 7 AND status = 'pending'`, and `WHERE user_id = 7 ORDER BY created_at LIMIT 10`?
3. Why can a `Seq Scan` be the *correct* plan for a table that has an index on the filtered column?
4. You bulk-load 10M rows into a new table and immediately run a query. The plan looks absurd. What's the first thing you check?
5. A migration adds `CREATE INDEX ON orders (user_id)` to a production table with 500M rows. What happens to the app while it runs, and what would you write instead?
6. When would you *not* add an index, even though a query filters on that column?

<details><summary>Answers</summary>

1. The index only stores pointers (TIDs). Rows for one user were inserted at random times, so they sit on different heap pages and each needs its own page read. If the table were physically ordered by `user_id` (high correlation, which `CLUSTER` can produce once), a user's rows would share a few pages. This is also why the planner tracks per-column correlation in its statistics.
2. Only the 2nd and 3rd. The 2nd seeks on `user_id` and filters `status` inside that range. The 3rd seeks on `user_id` and reads entries already sorted by `created_at`, so there's no Sort. The 1st has no condition on the leading column, so it can't seek. (PostgreSQL 18's skip scan can sometimes help when the leading column has few distinct values. `user_id` doesn't.)
3. When the filter matches a large fraction of rows, or the table is small, reading every page sequentially once is cheaper than an index walk plus a heap page visit per row. The planner compares estimated costs, and an index is just one option it can choose.
4. Statistics. Run `ANALYZE` (or `VACUUM ANALYZE`), because the planner may be estimating row counts from nothing. Autovacuum will analyze eventually, but not necessarily before your first query.
5. Plain `CREATE INDEX` blocks writes (`INSERT`/`UPDATE`/`DELETE`) to the table for the whole build, possibly minutes to hours, so write requests pile up and time out. Use `CREATE INDEX CONCURRENTLY` outside a transaction block, and check for an `INVALID` index if it fails (7).
6. When the column has low selectivity for the values you query, the table is tiny, the table is write-heavy and the query is rare or offline (an analytics job can scan), or an existing composite index already covers it as a leftmost prefix. Every index is paid for on every write (Task 7).

</details>

Clean up when you're done: `docker rm -f idx-lab`.

## References

- PostgreSQL — Indexes: https://www.postgresql.org/docs/current/indexes.html
- PostgreSQL — B-tree implementation: https://www.postgresql.org/docs/current/btree.html
- PostgreSQL — Index-only scans: https://www.postgresql.org/docs/current/indexes-index-only-scans.html
- PostgreSQL — Using EXPLAIN: https://www.postgresql.org/docs/current/using-explain.html
- MySQL — Clustered and secondary indexes: https://dev.mysql.com/doc/refman/8.0/en/innodb-index-types.html
- MySQL — How MySQL uses indexes: https://dev.mysql.com/doc/refman/8.0/en/mysql-indexes.html
- Use The Index, Luke (Markus Winand): https://use-the-index-luke.com/
