# Database Transactions & ACID

> **One-line mental model:** A transaction groups several reads and writes
> into one unit that either **fully happens or doesn't happen at all**, and
> that is isolated from other concurrent units to a degree you choose (the
> *isolation level*). Atomicity is easy to get right; isolation is where
> real bugs live.

Related topics:
[Indexes](../indexes/en.md) (MVCC visibility checks, locking reads use indexes) ·
[Connection Pooling](../connection-pooling/en.md) (a transaction pins one connection) ·
[Idempotency](../../distributed-systems/idempotency/en.md) (transactions don't span the network; retries need idempotency) ·
MVCC (`../mvcc/`, planned) ·
Outbox pattern (`../../distributed-systems/outbox-pattern/`, planned)

---

## 1. What is it?

A **database transaction** is a sequence of operations executed as a single
logical unit:

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;  -- Alice
UPDATE accounts SET balance = balance + 100 WHERE id = 2;  -- Bob
COMMIT;
```

Either both updates are saved (`COMMIT`), or neither is (`ROLLBACK`, an
error, or a crash before commit). Nobody — not another query, not a crash —
can observe "money left Alice but never reached Bob".

The guarantees are summarized by **ACID**:

| Letter | Property     | Plain meaning                                                         |
|--------|--------------|-----------------------------------------------------------------------|
| A      | Atomicity    | All or nothing. A failure midway undoes everything.                   |
| C      | Consistency  | Constraints (FK, UNIQUE, CHECK) hold before and after.                |
| I      | Isolation    | Concurrent transactions don't see each other's half-done work (how much is configurable). |
| D      | Durability   | Once `COMMIT` returns, the data survives a crash / power loss.        |

## 2. Why does it exist?

Two things go wrong in real systems:

1. **Failures in the middle.** The process crashes, the network drops, a
   constraint fails on statement 3 of 5. Without transactions you'd have
   partial writes and need to clean them up by hand.
2. **Concurrency.** Hundreds of requests touch the same rows at the same
   time. Without isolation, two requests can read the same value, both
   compute a new one, and one silently overwrites the other.

Transactions move both problems from your application code into the
database, which has the logs, locks, and recovery machinery to solve them
correctly.

## 3. What problem does it solve?

| Without transactions                                | With transactions                                     |
|-----------------------------------------------------|-------------------------------------------------------|
| Crash after debit, before credit → money vanishes   | Crash before COMMIT → recovery rolls it back          |
| Order row inserted, order_items insert fails        | Both rolled back together                             |
| Another request reads a half-written state          | Others see the old state until COMMIT                 |
| Two requests decrement stock → one decrement lost   | Locks / isolation make one wait or fail               |
| "Did my write survive the restart?"                 | COMMIT returned → yes (with default durability settings) |

## 4. How does it work?

### 4.1 Simple mental model

You work on a private draft. `COMMIT` publishes the draft atomically.
`ROLLBACK` throws it away. Other people keep seeing the last published
version while you edit.

```
   Tx A (yours)                         Tx B (someone else)
   ───────────                          ───────────────────
   BEGIN
   UPDATE balance 500 → 400   (draft)
                                         SELECT balance  → 500  (sees published)
   COMMIT                     (publish)
                                         SELECT balance  → 400
```

### 4.2 Actual mechanism

**Atomicity + durability → write-ahead log (WAL).**
Before changing data pages, the database appends a description of the change
to a sequential log. On `COMMIT` it writes a commit record and **flushes
(fsyncs) the log to disk** — that's the moment the transaction becomes
durable. The data pages themselves can be written later.

```
  UPDATE ...  ──►  WAL buffer:  [Tx42 update page 17 ...]
  UPDATE ...  ──►  WAL buffer:  [Tx42 update page 93 ...]
  COMMIT      ──►  WAL buffer:  [Tx42 COMMIT]  ──fsync──►  disk   ✅ return to client
                                                     (data pages flushed later by checkpoint)

  Crash & restart:
    replay WAL → Tx42 has COMMIT record → its changes are applied
                 Tx43 has no COMMIT     → its changes are treated as never happened
```

- PostgreSQL: the WAL; uncommitted row versions are simply never visible
  (the transaction is marked aborted in the commit log).
- MySQL InnoDB: **redo log** (replay committed changes) + **undo log**
  (roll back uncommitted changes, and serve old versions for reads).

**Isolation → MVCC + locks.**
Most modern databases use **MVCC (multi-version concurrency control)**: an
update creates a *new version* of the row instead of overwriting it in
place. Each transaction reads from a **snapshot** — the set of versions
committed as of a certain moment — so readers don't block writers and
writers don't block readers.

```
 row id=1:   v1 balance=500 (created by Tx10, committed)
             v2 balance=400 (created by Tx42, not yet committed)

 Tx50 reads id=1 → snapshot says Tx42 is not committed → sees v1 (500)
```

Writers still conflict with writers: two transactions updating the same row
take a **row lock**; the second waits until the first commits or rolls back.

**Consistency** is partly the database (constraints are checked; violation
→ error → rollback) and partly *your* job: the database can't know that
"total of all balances must stay constant" unless you encode it.

### 4.3 Step by step: a transfer in PostgreSQL

1. `BEGIN` — server assigns a transaction context (a txid is assigned lazily
   on the first write).
2. `UPDATE ... id = 1` — finds the row (via index), takes a row lock, writes a
   new row version + WAL record.
3. `UPDATE ... id = 2` — same.
4. `COMMIT` — writes a commit record to WAL, flushes WAL to disk
   (`synchronous_commit = on` by default), marks the txid committed, releases
   row locks. New snapshots now see the new versions.
5. Later: `VACUUM` removes the old row versions no snapshot needs anymore.

### 4.4 Autocommit (implementation detail that surprises people)

If you never write `BEGIN`, each statement runs in **its own transaction**
(autocommit). That's why a single `UPDATE` is atomic on its own — but two
separate statements are *not* atomic together.

## 5. Core concepts

### 5.1 Isolation anomalies

The SQL standard defines isolation levels by which anomalies they allow:

| Anomaly                 | What happens                                                                 |
|-------------------------|------------------------------------------------------------------------------|
| Dirty read              | You read another transaction's **uncommitted** data (which may roll back).   |
| Non-repeatable read     | You read a row twice in one transaction and get different values.           |
| Phantom read            | You run the same `WHERE` twice and get a different **set** of rows.         |

Not in the standard's table, but the ones that bite backends most:

| Anomaly        | What happens                                                                                     |
|----------------|--------------------------------------------------------------------------------------------------|
| Lost update    | Two transactions read X, both write X+something; one write is silently overwritten.             |
| Write skew     | Two transactions read overlapping data, each writes a *different* row, together they break a rule (e.g. "at least one doctor on call"). |

### 5.2 Isolation levels

| Level              | Dirty read | Non-repeatable | Phantom (standard) | Notes                                    |
|--------------------|-----------|----------------|--------------------|------------------------------------------|
| Read Uncommitted   | allowed   | allowed        | allowed            | PostgreSQL treats it as Read Committed   |
| Read Committed     | ✗         | allowed        | allowed            | **PostgreSQL default**                   |
| Repeatable Read    | ✗         | ✗              | allowed by standard| **MySQL InnoDB default**                 |
| Serializable       | ✗         | ✗              | ✗                  | Result equals *some* serial order        |

Implementation reality (this is where "the standard" and "what your database
does" differ):

- **PostgreSQL Read Committed**: each *statement* gets a fresh snapshot. Two
  `SELECT`s in the same transaction can see different data.
- **PostgreSQL Repeatable Read**: one snapshot for the whole transaction
  (snapshot isolation). Also prevents phantoms. If you try to update a row
  that a concurrent transaction changed and committed, you get
  `ERROR: could not serialize access due to concurrent update` — you must
  retry. Write skew is still possible.
- **PostgreSQL Serializable**: Serializable Snapshot Isolation (SSI). Detects
  dangerous read/write patterns and aborts one transaction with SQLSTATE
  `40001`. Prevents write skew. **You must retry on 40001.**
- **MySQL InnoDB Repeatable Read**: plain `SELECT` reads from a snapshot,
  but `UPDATE` / `SELECT ... FOR UPDATE` read the **latest committed** row
  and use next-key (gap) locks. It does *not* abort on concurrent updates the
  way PostgreSQL does, so read-then-write logic can still lose updates unless
  you use locking reads.

### 5.3 Locking reads

When you read a row *in order to* update it, tell the database:

```sql
SELECT stock FROM products WHERE id = 7 FOR UPDATE;   -- lock the row until COMMIT
```

Other transactions trying to `FOR UPDATE` or update that row wait. Variants:
`FOR SHARE` (others can read-lock too), `NOWAIT` (error instead of wait),
`SKIP LOCKED` (skip locked rows — the basis of Postgres job queues).

### 5.4 Deadlocks

```
Tx A: lock row 1 ...... wants row 2 ──┐
Tx B: lock row 2 ...... wants row 1 ◄─┘   both wait forever
```

The database detects the cycle and aborts one transaction (PostgreSQL:
SQLSTATE `40P01`; MySQL: error 1213). Fix: lock rows in a **consistent
order** (e.g. by id ascending), keep transactions short, and retry.

### 5.5 Savepoints

Partial rollback inside a transaction:

```sql
BEGIN;
INSERT INTO orders ...;
SAVEPOINT before_coupon;
UPDATE coupons SET used = true WHERE code = 'X';   -- fails
ROLLBACK TO SAVEPOINT before_coupon;               -- order insert is kept
COMMIT;
```

ORMs often implement "nested transactions" with savepoints.

## 6. Practical examples

### 6.1 The lost update bug (most common junior bug)

```js
// ❌ Read-modify-write in application code
const { rows } = await db.query('SELECT stock FROM products WHERE id = $1', [id]);
if (rows[0].stock < qty) throw new Error('out of stock');
await db.query('UPDATE products SET stock = $1 WHERE id = $2', [rows[0].stock - qty, id]);
```

```
Request A: SELECT stock → 10
Request B: SELECT stock → 10
Request A: UPDATE stock = 9
Request B: UPDATE stock = 9      ← should be 8; one sale disappeared
```

Wrapping it in `BEGIN/COMMIT` at Read Committed does **not** fix it. Three
real fixes:

```sql
-- Fix 1: atomic conditional update (best when it fits — no extra round trip)
UPDATE products SET stock = stock - $2
 WHERE id = $1 AND stock >= $2;
-- rowCount = 0 → out of stock
```

In PostgreSQL Read Committed, if the row is locked by another transaction,
this `UPDATE` waits, then **re-checks the WHERE against the newly committed
version** — so it's correct under concurrency.

```sql
-- Fix 2: pessimistic lock
BEGIN;
SELECT stock FROM products WHERE id = $1 FOR UPDATE;   -- B waits here
-- check in app, then
UPDATE products SET stock = stock - $2 WHERE id = $1;
COMMIT;
```

```sql
-- Fix 3: optimistic lock with a version column
UPDATE products SET stock = $2, version = version + 1
 WHERE id = $1 AND version = $3;
-- rowCount = 0 → someone changed it; reload and retry
```

### 6.2 Transactions with a connection pool (Node.js `pg`)

```js
// ❌ WRONG: pool.query() may use a different connection each call.
await pool.query('BEGIN');
await pool.query('UPDATE accounts ...');   // maybe another connection!
await pool.query('COMMIT');

// ✅ RIGHT: check out ONE client, run the whole transaction on it.
const client = await pool.connect();
try {
  await client.query('BEGIN');
  await client.query('UPDATE accounts SET balance = balance - $1 WHERE id = $2', [100, 1]);
  await client.query('UPDATE accounts SET balance = balance + $1 WHERE id = $2', [100, 2]);
  await client.query('COMMIT');
} catch (err) {
  await client.query('ROLLBACK');
  throw err;
} finally {
  client.release();   // forgetting this leaks the connection
}
```

A transaction lives on a **connection**, not on your code — see
[Connection Pooling](../connection-pooling/en.md).

### 6.3 Retrying serialization failures

```js
async function withRetry(fn, attempts = 3) {
  for (let i = 1; ; i++) {
    try {
      return await fn();
    } catch (err) {
      const retryable = err.code === '40001' || err.code === '40P01';
      if (!retryable || i >= attempts) throw err;
    }
  }
}
```

The whole transaction (from `BEGIN`) must be re-run, not just the failed
statement.

## 7. Real-world backend usage

- **Create aggregate together:** `orders` + `order_items` + `payments` row
  in one transaction.
- **Balance / inventory changes:** atomic conditional `UPDATE` or
  `SELECT ... FOR UPDATE`.
- **Idempotency keys:** insert the key and the business row in the same
  transaction, so "key stored" and "effect applied" can't diverge (see
  [Idempotency](../../distributed-systems/idempotency/en.md)).
- **Outbox pattern:** write the business row *and* an `outbox` event row in
  one transaction; a separate worker publishes to Kafka/RabbitMQ. Solves "DB
  committed but message never sent".
- **Job queues on Postgres:** `SELECT ... FOR UPDATE SKIP LOCKED LIMIT 10`
  inside a transaction.
- **Migrations:** PostgreSQL supports transactional DDL (a failed migration
  rolls back cleanly); MySQL DDL causes an implicit commit.

## 8. Comparison with related concepts

| Concept                    | Relationship                                                                   |
|----------------------------|--------------------------------------------------------------------------------|
| Mutex / lock in app code   | Only protects one process; DB locks work across all app instances             |
| Distributed transaction (2PC) | Atomic across multiple databases/services; slow, fragile, rarely used in microservices |
| Saga                       | Sequence of local transactions + compensating actions; eventual consistency   |
| Idempotency                | Makes retries safe *across* the network; transactions are local to one DB      |
| CAP "Consistency"          | Means linearizability across replicas — **not** the C in ACID                  |
| Redis `MULTI/EXEC`         | Commands run in sequence without interleaving, but no rollback on command errors |

## 9. Common misconceptions

- **"Wrapping code in a transaction makes it race-free."** Not at Read
  Committed. Read-then-write logic still loses updates; use atomic updates,
  `FOR UPDATE`, or Serializable + retry.
- **"Serializable means no errors."** It means the database *aborts* you
  instead of allowing an anomaly. You must catch `40001` and retry.
- **"C in ACID = C in CAP."** Different concepts entirely.
- **"A transaction can include the HTTP call to Stripe."** The database can
  roll back its rows; it cannot un-send the HTTP request or email. External
  side effects need idempotency / outbox / sagas.
- **"Errors inside a transaction just skip that statement."** In
  PostgreSQL, after any error the transaction is aborted:
  `current transaction is aborted, commands ignored until end of transaction block`.
  You must `ROLLBACK` (or roll back to a savepoint).
- **"Long transactions are fine, they're just slow."** They hold row locks
  (blocking others), pin a pooled connection, and in PostgreSQL prevent
  `VACUUM` from cleaning old row versions (table bloat).
- **"Both databases' Repeatable Read behave the same."** PostgreSQL and
  MySQL differ significantly (see 5.2).

## 10. Backend perspective

Practical checklist:

1. **Know your default isolation level** (Postgres: Read Committed, MySQL:
   Repeatable Read) and what it does *not* protect.
2. **Prefer atomic SQL** (`SET x = x - 1 WHERE x >= 1`) over read-modify-write
   in application code.
3. **When you must read then write, use `FOR UPDATE`** or optimistic
   versioning.
4. **Keep transactions short.** No network calls, no user input, no
   `sleep` inside `BEGIN ... COMMIT`.
5. **One connection per transaction**; always `ROLLBACK` on error and release
   the connection in `finally`.
6. **Retry on `40001` / `40P01`**, re-running the whole transaction.
7. **Lock rows in a consistent order** to avoid deadlocks.
8. **Don't pretend the DB transaction covers external systems** — use
   outbox / idempotency.

## 11. Summary / mental model

```
Simple mental model   : private draft → COMMIT publishes everything at once, ROLLBACK discards it;
                        others see the last published version.
Actual mechanism      : WAL/redo log flushed on COMMIT gives atomicity + durability;
                        MVCC snapshots give readers a consistent view; row locks serialize
                        writers; isolation level decides snapshot scope and conflict handling.
Implementation detail : Postgres default Read Committed (per-statement snapshot), RR = snapshot
                        isolation that aborts on concurrent update, Serializable = SSI (40001);
                        InnoDB default RR with undo log, next-key locks, current-read on UPDATE.
Specification         : SQL standard defines BEGIN/COMMIT/ROLLBACK, SAVEPOINT, and the four
                        isolation levels via dirty/non-repeatable/phantom reads.
```

Remember these three sentences:

1. **Atomicity is free once you use `BEGIN/COMMIT`; isolation is a
   trade-off you must choose and understand.**
2. **Read-then-write in app code is a race unless you lock, version, or use
   an atomic `UPDATE`.**
3. **A transaction lives on one connection in one database — anything
   outside it (HTTP, queues, email) is not rolled back.**

## 12. Practice assignment

Goal: see atomicity and isolation with your own eyes, reproduce the lost
update bug, and fix it three ways. Time: ~1–2 hours.

### Setup

```bash
# host port 5433 so it does not clash with a local Postgres on 5432
docker run --name tx-lab -e POSTGRES_PASSWORD=postgres -p 5433:5432 -d postgres:17

# open two terminals, each with a psql session — call them T1 and T2
docker exec -it tx-lab psql -U postgres
```

```sql
CREATE TABLE accounts (
  id      int PRIMARY KEY,
  name    text NOT NULL,
  balance int  NOT NULL CHECK (balance >= 0)
);
INSERT INTO accounts VALUES (1, 'alice', 100), (2, 'bob', 50);

CREATE TABLE products (
  id      int PRIMARY KEY,
  stock   int NOT NULL,
  version int NOT NULL DEFAULT 0
);
INSERT INTO products VALUES (1, 100, 0);
```

### Task 1 — Observe atomicity (easy)

In T1, transfer **150** from Alice to Bob, crediting Bob *first*:

```sql
BEGIN;
UPDATE accounts SET balance = balance + 150 WHERE id = 2;  -- Bob
UPDATE accounts SET balance = balance - 150 WHERE id = 1;  -- Alice
SELECT * FROM accounts;
COMMIT;
SELECT * FROM accounts;
```

Answer before looking: which statement fails, what does the `SELECT` inside
the transaction print, what does `COMMIT` print, and what is Bob's balance
at the end?

<details><summary>Expected result</summary>

- The Alice update fails: `new row for relation "accounts" violates check constraint`.
- The `SELECT` fails with `current transaction is aborted, commands ignored until end of transaction block`.
- `COMMIT` prints **`ROLLBACK`**. PostgreSQL won't commit an aborted transaction.
- Bob is still at 50. His +150 was rolled back together with everything else.

</details>

### Task 2 — Observe isolation levels (easy)

Reset first: `UPDATE accounts SET balance = 100 WHERE id = 1;`

**2a. No dirty reads.**

| Step | T1                                           | T2                                                   |
|------|----------------------------------------------|------------------------------------------------------|
| 1    |                                              | `BEGIN; UPDATE accounts SET balance = 999 WHERE id = 1;` |
| 2    | `SELECT balance FROM accounts WHERE id = 1;` |                                                      |
| 3    |                                              | `ROLLBACK;`                                          |

**2b. Read Committed allows a non-repeatable read.**

| Step | T1                                                  | T2                                                 |
|------|-----------------------------------------------------|----------------------------------------------------|
| 1    | `BEGIN;` `SELECT balance FROM accounts WHERE id = 1;` |                                                    |
| 2    |                                                     | `UPDATE accounts SET balance = 200 WHERE id = 1;`  |
| 3    | `SELECT balance FROM accounts WHERE id = 1;` `COMMIT;` |                                                  |

**2c.** Do 2b again, but start T1 with
`BEGIN ISOLATION LEVEL REPEATABLE READ;` and have T2 set the balance to 300.

<details><summary>Expected result</summary>

- 2a: T1 sees 100, not 999. T2's change hasn't been committed.
- 2b: T1 sees 100 and then **200** inside the same transaction, because each statement gets a new snapshot.
- 2c: T1 sees 200 both times. The snapshot is taken at the **first statement** (not at `BEGIN`) and kept for the whole transaction. After T1 commits, a new `SELECT` shows 300.

</details>

### Task 3 — Break it: reproduce the lost update (medium)

```bash
mkdir tx-lab && cd tx-lab && npm init -y && npm i pg
```

`lost-update.js`:

```js
const { Pool } = require('pg');
const pool = new Pool({
  connectionString: 'postgres://postgres:postgres@localhost:5433/postgres',
  max: 20,
});

// ❌ naive read-modify-write
async function buy(productId) {
  const { rows } = await pool.query('SELECT stock FROM products WHERE id = $1', [productId]);
  const stock = rows[0].stock;
  if (stock < 1) return false;
  await pool.query('UPDATE products SET stock = $1 WHERE id = $2', [stock - 1, productId]);
  return true;
}

async function main() {
  await pool.query('UPDATE products SET stock = 100, version = 0 WHERE id = 1');
  const results = await Promise.allSettled(Array.from({ length: 50 }, () => buy(1)));
  const sold = results.filter((r) => r.status === 'fulfilled' && r.value).length;
  const failed = results.filter((r) => r.status === 'rejected').length;
  const { rows } = await pool.query('SELECT stock FROM products WHERE id = 1');
  console.log({ sold, failed, finalStock: rows[0].stock, expected: 100 - sold });
  await pool.end();
}
main();
```

Run `node lost-update.js`. You should see `finalStock` **much higher** than
`expected`, which means the shop sold items it never took out of stock. If
the numbers happen to match, raise the 50 to 200.

Then explain the timeline that caused it, in your own words.

### Task 4 — "Just add a transaction" (medium)

Change `buy()` so it checks out one client, wraps the same SELECT and UPDATE
in `BEGIN` / `COMMIT`, and calls `ROLLBACK` on error (use the pattern from
6.2). Run it again.

1. Is it fixed? Why or why not?
2. Change `BEGIN` to `BEGIN ISOLATION LEVEL REPEATABLE READ`. Run it again. What do `failed` and `finalStock` show now? What is the error code?

<details><summary>Expected result</summary>

1. Not fixed. At Read Committed every request still reads 100, or some other stale value, and then writes an absolute number. A transaction alone doesn't stop two requests from reading the same value.
2. `finalStock === expected` now, but many requests fail with `could not serialize access due to concurrent update` (SQLSTATE `40001`). Correctness has turned into errors, so you need a retry loop (see 6.3).

</details>

### Task 5 — Fix it three ways (medium)

Write `buyAtomic`, `buyForUpdate` and `buyOptimistic` (the last one uses the
`version` column and retries when `rowCount === 0`). Run each one with 50,
and then with 150 concurrent buyers.

For every version, check that:

- `finalStock === 100 - sold`
- with 150 buyers, `sold === 100` and the stock never goes below 0

Then compare them: which one makes the fewest round trips, and which one
makes other requests wait?

<details><summary>Solution</summary>

```js
async function buyAtomic(id) {
  const r = await pool.query(
    'UPDATE products SET stock = stock - 1 WHERE id = $1 AND stock >= 1', [id]);
  return r.rowCount === 1;
}

async function buyForUpdate(id) {
  const c = await pool.connect();
  try {
    await c.query('BEGIN');
    const { rows } = await c.query('SELECT stock FROM products WHERE id = $1 FOR UPDATE', [id]);
    if (rows[0].stock < 1) { await c.query('ROLLBACK'); return false; }
    await c.query('UPDATE products SET stock = stock - 1 WHERE id = $1', [id]);
    await c.query('COMMIT');
    return true;
  } catch (e) {
    await c.query('ROLLBACK');
    throw e;
  } finally {
    c.release();
  }
}

async function buyOptimistic(id) {
  for (;;) {
    const { rows } = await pool.query('SELECT stock, version FROM products WHERE id = $1', [id]);
    const { stock, version } = rows[0];
    if (stock < 1) return false;
    const r = await pool.query(
      'UPDATE products SET stock = $1, version = version + 1 WHERE id = $2 AND version = $3',
      [stock - 1, id, version]);
    if (r.rowCount === 1) return true;   // someone else won; read again and retry
  }
}
```

- **Atomic**: 1 round trip and no app-side logic. Concurrent updates still queue on the row lock, but each lock is held only for the length of one statement. Use it whenever the rule fits in a `WHERE`.
- **FOR UPDATE**: 4–5 round trips, and the row lock is held for the whole transaction. Other buyers wait. Use it when you need app logic between the read and the write.
- **Optimistic**: nobody waits, but under heavy contention on a single hot row there are lots of wasted retries. It's best when conflicts are rare, for example two people editing the same document.

</details>

### Task 6 — Deadlock (medium)

| Step | T1                                                          | T2                                                          |
|------|-------------------------------------------------------------|-------------------------------------------------------------|
| 1    | `BEGIN; UPDATE accounts SET balance = balance - 1 WHERE id = 1;` |                                                        |
| 2    |                                                             | `BEGIN; UPDATE accounts SET balance = balance - 1 WHERE id = 2;` |
| 3    | `UPDATE accounts SET balance = balance + 1 WHERE id = 2;`   |                                                             |
| 4    |                                                             | `UPDATE accounts SET balance = balance + 1 WHERE id = 1;`   |

What happens at step 3 and step 4? How would you change the code of a
`transfer(from, to)` function so this can never happen?

<details><summary>Expected result</summary>

- Step 3: T1 blocks, waiting for T2's lock on row 2.
- Step 4: after about 1 second (`deadlock_timeout`), one session gets `ERROR: deadlock detected` (SQLSTATE `40P01`) and its transaction is aborted. The other one continues.
- Fix: always lock or update rows in a consistent order, such as `ORDER BY id`, whatever the direction of the transfer. Also retry on `40P01`.

</details>

### Task 7 — Stretch: write skew (hard)

```sql
CREATE TABLE doctors (name text PRIMARY KEY, on_call bool NOT NULL);
INSERT INTO doctors VALUES ('alice', true), ('bob', true);
```

The rule is that at least one doctor must stay on call. Each doctor runs:
"if more than one doctor is on call, I can go off call."

| Step | T1 (alice)                                                     | T2 (bob)                                                     |
|------|----------------------------------------------------------------|--------------------------------------------------------------|
| 1    | `BEGIN ISOLATION LEVEL REPEATABLE READ;` `SELECT count(*) FROM doctors WHERE on_call;` |                          |
| 2    |                                                                | same `BEGIN` + `SELECT`                                      |
| 3    | `UPDATE doctors SET on_call = false WHERE name = 'alice';`     |                                                              |
| 4    |                                                                | `UPDATE doctors SET on_call = false WHERE name = 'bob';`     |
| 5    | `COMMIT;`                                                      | `COMMIT;`                                                    |

1. How many doctors are on call afterwards? Why didn't Repeatable Read stop it?
2. Reset, then do it again with `SERIALIZABLE`. What happens?
3. Find a fix that works even at Read Committed.

<details><summary>Expected result</summary>

1. Zero. Each transaction updated a **different** row, so there was no write-write conflict to detect. Each one decided based on a snapshot that went stale. That is write skew.
2. One transaction fails with `could not serialize access due to read/write dependencies among transactions` (SQLSTATE `40001`), either at the `UPDATE` or at `COMMIT`. Retrying it makes the check see count = 1, so that doctor stays on call.
3. Lock the rows the decision depends on: `SELECT ... FROM doctors WHERE on_call FOR UPDATE;`. The second transaction then waits, and because the query is re-evaluated against the latest committed rows, it sees only 1 doctor on call.

</details>

### Check your understanding

1. Why doesn't `BEGIN`/`COMMIT` around a read-modify-write fix lost updates at Read Committed?
2. Two requests run `UPDATE products SET stock = stock - 1 WHERE id = 1 AND stock >= 1` at the same time, with stock = 1. Walk through what PostgreSQL does with the second one.
3. Your code runs `BEGIN`, charges the card through Stripe, and then the `INSERT INTO orders` fails and rolls back. What state is the system in now? How would you redesign it?
4. Why can one transaction left open for hours in PostgreSQL make other tables slower?
5. Why is `await pool.query('BEGIN')` followed by more `pool.query(...)` calls a bug?
6. When would you *not* use `SERIALIZABLE` everywhere?

<details><summary>Answers</summary>

1. Read Committed only guarantees that you read committed data. It doesn't stop two transactions from reading the same committed value and then both writing an absolute result based on it. Nothing in that pattern ever conflicts.
2. The second `UPDATE` blocks on the row lock. When the first one commits, PostgreSQL re-reads the **latest** version of the row (stock = 0) and checks the `WHERE` again. It no longer matches, so `rowCount = 0`.
3. The customer was charged but has no order. The database can't roll back an HTTP call. Instead, create a `pending` order in a transaction, call Stripe with an idempotency key, and then mark the order paid in another transaction (or use an outbox or a reconciliation job). Never hold a transaction open across a network call.
4. `VACUUM` can't remove dead row versions that the old transaction's snapshot might still need. That holds back cleanup across the whole database, so tables and indexes bloat. The open transaction also keeps its row locks and its pooled connection the whole time.
5. A pool may give each `query()` call a different connection. `BEGIN` opens a transaction on connection A, the `UPDATE`s run with autocommit on B and C, and the `COMMIT` lands on some other connection. Use `pool.connect()` and run everything on that one client.
6. With heavy write contention you get many `40001` aborts. Every write path then needs retries, and throughput and latency get worse. A targeted fix, such as an atomic update or `FOR UPDATE` on the right rows, is often simpler and faster.

</details>

## References

- PostgreSQL — Transactions tutorial: https://www.postgresql.org/docs/current/tutorial-transactions.html
- PostgreSQL — Transaction isolation: https://www.postgresql.org/docs/current/transaction-iso.html
- PostgreSQL — Explicit locking: https://www.postgresql.org/docs/current/explicit-locking.html
- PostgreSQL — WAL: https://www.postgresql.org/docs/current/wal-intro.html
- MySQL — InnoDB transaction isolation levels: https://dev.mysql.com/doc/refman/8.0/en/innodb-transaction-isolation-levels.html
- MySQL — Consistent nonlocking reads: https://dev.mysql.com/doc/refman/8.0/en/innodb-consistent-read.html
- node-postgres — Transactions: https://node-postgres.com/features/transactions
- Martin Kleppmann, *Designing Data-Intensive Applications*, ch. 7 "Transactions"
