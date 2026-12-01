# Connection Pooling

> **One-line mental model:** A connection pool keeps a small, fixed set of
> already-open database connections and lends them out to requests for the
> duration of a query or transaction. Requests pay the expensive connection
> setup once instead of every time, and the database is protected from more
> concurrent connections than it can handle. The cost is that requests now
> have to **wait in a queue** when every connection is in use.

Related topics:
[Database Indexes](../indexes/en.md) (shorter queries = connections held for less time) ·
[Event Loop](../../runtime/event-loop/en.md) (in Node.js, pool size caps query concurrency) ·
[Idempotency](../../distributed-systems/idempotency/en.md) (pool timeouts lead to retries) ·
Database transactions & isolation (`../transactions/`, planned) ·
N+1 query problem (`../n-plus-one/`, planned)

---

## 1. What is it?

A **database connection** is a long-lived, stateful network session between
your application and the database server: a TCP socket (often TLS), an
authenticated user, a selected database, and server-side session state.

A **connection pool** is a component, usually a library inside your app, that:

1. Opens some connections ahead of time (or lazily, up to a limit).
2. Hands one out when code needs to talk to the database (**acquire** / **checkout** / **borrow**).
3. Takes it back when the code is done (**release** / **return**), **without closing it**.
4. Gives the same connection to the next caller.

```
               your application process
   ┌─────────────────────────────────────────────┐
   │  request A ──┐                              │
   │  request B ──┼─► acquire ─► ┌────────────┐  │         ┌──────────┐
   │  request C ──┤              │ Pool       │──┼── TCP ──│          │
   │  request D ──┘   (waits) ◄──│ conn1 busy │──┼── TCP ──│ Database │
   │                             │ conn2 busy │──┼── TCP ──│          │
   │                             │ conn3 idle │  │         └──────────┘
   │                             └────────────┘  │
   └─────────────────────────────────────────────┘
```

Examples you've probably used without noticing:

| Ecosystem | Pool |
|-----------|------|
| Node.js + PostgreSQL | `pg.Pool` (node-postgres) |
| Java / Spring Boot | HikariCP (Spring Boot's default) |
| Go | `database/sql` (the `*sql.DB` handle *is* a pool) |
| Python | SQLAlchemy's `QueuePool` |
| ORMs | Prisma, TypeORM, Sequelize all wrap a pool |
| Outside the app | PgBouncer, Pgpool-II, AWS RDS Proxy, ProxySQL (MySQL) |

## 2. Why does it exist?

Because **opening a connection is expensive and the database can only hold
a limited number of them.**

### 2.1 Opening a connection is slow

Before your first `SELECT` can run on a new PostgreSQL connection, this has
to happen:

```
client                                            server
  │ ── TCP SYN ─────────────────────────────────► │
  │ ◄─ SYN-ACK ─────────────────────────────────  │   1 round trip
  │ ── ACK + SSLRequest ────────────────────────► │
  │ ◄─ 'S' ─────────────────────────────────────  │   1 round trip
  │ ══ TLS handshake ═══════════════════════════► │   1–2 round trips
  │ ── StartupMessage(user, database) ──────────► │
  │                       postmaster forks a new backend process
  │ ◄─ AuthenticationSASL ──────────────────────  │
  │ ── SCRAM client-first ──────────────────────► │   ~2 round trips
  │ ◄─ ... SCRAM server-final, AuthenticationOk ─ │   (password hashing
  │ ◄─ ParameterStatus..., ReadyForQuery ───────  │    on both sides)
  │                                               │
  │ ── Query("SELECT ...") ─────────────────────► │   ← what you wanted
```

That's several network round trips plus a process fork plus SCRAM password
hashing. Locally that may be a few milliseconds. Across availability zones
with TLS it is often tens of milliseconds, which can be longer than the query
itself. Paying it on every HTTP request is wasteful.

### 2.2 Connections are a scarce server resource

- **PostgreSQL** uses a **process per connection**. Each connection is a
  separate OS process with its own memory (`work_mem` is allocated *per sort or
  hash operation*, per connection). `max_connections` defaults to **100**.
- **MySQL** uses a **thread per connection** by default; `max_connections`
  defaults to **151**.

Even idle connections cost memory and add bookkeeping. In PostgreSQL, a lot
of mostly-idle connections also make snapshot creation more expensive, which
was improved in PG 14 but not eliminated. Thousands of
direct connections will hurt a database long before its CPU is busy.

So a pool solves two problems at once: **latency** (reuse instead of
reconnect) and **protection** (a hard upper bound on concurrency).

## 3. What problem does it solve?

| Without a pool | With a pool |
|----------------|-------------|
| Every request pays TCP + TLS + auth + fork | Setup paid once per connection, amortized over thousands of queries |
| Traffic spike → 2,000 requests → 2,000 connections → `FATAL: sorry, too many clients already` | Spike → 2,000 requests **queue** for 20 connections; DB load stays bounded |
| Database thrashes: context switching, lock contention, memory pressure | Database runs a small number of queries at once, which is what it's good at |
| Connection lifecycle code scattered everywhere | Centralized: timeouts, health checks, max lifetime, metrics |

The key change is that a **pool turns overload into queueing**. Without one,
overload hits the database. With one, it shows up as waiting time inside your
app, which you can measure, time out, and shed.

## 4. How does it work?

### 4.1 Simple mental model

A library with **N copies of a book**. Readers borrow a copy, read, and
return it. If all N copies are out, the next reader waits in line. If they
wait too long, they give up (timeout). If a reader never returns their copy,
the library effectively has N−1 copies forever (a **leak**).

### 4.2 Actual mechanism

Internally, a pool is roughly:

```
state:
  idle    : list of open, unused connections
  busy    : set of connections currently lent out
  waiters : FIFO queue of callers waiting for a connection
  max     : upper bound on idle + busy

acquire(timeout):
  if idle not empty:
      conn = idle.pop()
      (optionally) validate conn is still alive
      busy.add(conn); return conn
  if idle + busy < max:
      conn = open_new_connection()        # the expensive part
      busy.add(conn); return conn
  enqueue self in waiters
  wait until a conn is released OR timeout
  on timeout → throw "timeout acquiring connection"

release(conn):
  busy.remove(conn)
  if conn is broken or too old: close it (a new one is opened on demand)
  elif waiters not empty: hand conn directly to the first waiter
  else: idle.push(conn); start idle timer
```

Plus background housekeeping:

- **Idle timeout:** close connections that have been idle too long, shrinking
  back toward `min`.
- **Max lifetime:** retire connections after a fixed age, even if healthy.
  This avoids problems with server-side memory growth, DNS/failover changes,
  and network devices that silently drop long-lived TCP flows.
- **Validation / keepalive:** check that a connection still works before
  handing it out, or ping it periodically.

### 4.3 Step by step: one HTTP request

```
1. HTTP request arrives: GET /orders/42
2. Handler calls pool.query("SELECT ... WHERE id = $1", [42])
3. Pool: idle connection available? → yes, conn #3 (no network setup!)
4. Query sent over conn #3's existing socket; result returned
5. Pool: conn #3 released → back to idle (or straight to a waiter)
6. HTTP response sent
```

The connection is held only for step 4: microseconds to milliseconds, not
for the whole HTTP request. **The shorter you hold connections, the more
requests a small pool can serve.**

### 4.4 Sizing: Little's Law

How many connections do you need? Use **Little's Law**:

```
connections in use  =  query arrival rate  ×  average time a connection is held

e.g.  1,000 queries/sec × 5 ms per query  =  5 connections busy on average
```

So 1,000 QPS of fast queries needs only around 5 to 10 connections. If the
hold time grows to 200 ms (a slow query, or a transaction that waits on an HTTP
call), the same traffic needs 200 connections. The fix there is to shorten
the hold time, not to grow the pool.

The HikariCP wiki ("About Pool Sizing") gives a starting point that originally
comes from PostgreSQL folklore:

```
connections ≈ (core_count × 2) + effective_spindle_count
```

for the **database server's** cores. It is a starting point to load-test
from, not a law. The lesson behind it holds: a database with 8 cores cannot
run 500 queries in parallel. Past a point, more connections mean more
contention and *higher* latency for everyone.

### 4.5 The number that actually matters

Pool size is configured **per app process**, but the database sees the
**sum**:

```
total DB connections = pool max × processes per instance × instances

   10 (pg.Pool default) × 4 (Node cluster workers) × 6 (pods) = 240
   → exceeds PostgreSQL's default max_connections = 100
```

Autoscaling makes this worse. Scaling from 6 to 20 pods during a spike
multiplies connections by 3.3× right when the database is busiest. Serverless
(AWS Lambda) is the extreme case: every concurrent function instance has its
own pool, so 1,000 concurrent invocations can mean 1,000+ connections. This is
the main reason **external poolers** exist (§5.4).

## 5. Core concepts

### 5.1 Pool configuration knobs

Names differ by library, but the concepts are the same:

| Concept | node-postgres `pg.Pool` | HikariCP | Go `database/sql` |
|---------|-------------------------|----------|-------------------|
| Max connections | `max` (default 10) | `maximumPoolSize` (default 10) | `SetMaxOpenConns` (default 0 = unlimited!) |
| Min / idle kept | — | `minimumIdle` (defaults to max) | `SetMaxIdleConns` (default 2) |
| Wait timeout for acquire | `connectionTimeoutMillis` (default 0 = wait forever) | `connectionTimeout` (default 30 s) | via `context` deadline |
| Close idle after | `idleTimeoutMillis` (default 10 s) | `idleTimeout` (default 10 min) | `SetConnMaxIdleTime` |
| Max lifetime | `maxLifetimeSeconds` (default 0 = off) | `maxLifetime` (default 30 min) | `SetConnMaxLifetime` |

Two defaults to watch for: **node-postgres waits forever by default** for a
free connection, and **Go's `database/sql` has no upper bound by default**.
Both are worth setting explicitly in production.

### 5.2 Hold time is everything

A connection is "busy" from acquire to release, *including time your code
spends doing anything else while holding it*:

```ts
// ❌ Holds a connection (and an open transaction, with row locks!)
//    for the duration of a third-party HTTP call
await client.query("BEGIN");
await client.query("UPDATE orders SET status = 'paying' WHERE id = $1", [id]);
const res = await fetch("https://payments.example.com/charge", ...); // 800 ms
await client.query("UPDATE orders SET status = $2 WHERE id = $1", [id, res.status]);
await client.query("COMMIT");
```

With a pool of 10 and 800 ms per request, throughput tops out around
**12 requests/sec** for this endpoint. Do the external call *outside* the
transaction.

### 5.3 Session state leaks across borrowers

A pooled connection is reused, so **anything you change at the session
level stays on the connection for the next borrower**:

- `SET search_path`, `SET statement_timeout`, `SET ROLE`, time zone
- Temporary tables
- Session-level advisory locks (`pg_advisory_lock`)
- `LISTEN` registrations
- An **unfinished transaction**. If you release a client mid-transaction, the
  next request runs its queries *inside your transaction*.

Prefer `SET LOCAL` (transaction-scoped) or per-query settings, and always
`COMMIT`/`ROLLBACK` before release.

### 5.4 In-app pool vs external pooler

```
In-app pools only:                         With an external pooler (e.g. PgBouncer):

 pod1 [pool 10] ─┐                          pod1 [pool 10] ─┐
 pod2 [pool 10] ─┼─► Postgres (60 conns)    pod2 [pool 10] ─┼─► PgBouncer ─► Postgres
 ...             │                          ...             │   (600 client   (20 server
 pod6 [pool 10] ─┘                          pod60[pool 10] ─┘    conns)        conns)
```

An **external pooler** sits between apps and the database and speaks the
database's wire protocol. Apps connect to it as if it were the database. It
multiplexes many cheap **client connections** onto few expensive **server
connections**.

PgBouncer has three `pool_mode`s:

| Mode | Server connection is assigned to a client for... | Trade-off |
|------|--------------------------------------------------|-----------|
| `session` (default) | the whole client connection | Safe for all features; little multiplexing |
| `transaction` | one transaction | Strong multiplexing; **session state breaks** (§5.3): `SET`, `LISTEN`, session advisory locks, temp tables across transactions |
| `statement` | one statement | Multi-statement transactions are disallowed |

Transaction mode is the usual choice for scale. Protocol-level named prepared
statements used to be a well-known incompatibility. PgBouncer **1.21+** can
track them (`max_prepared_statements`), but check your version and your
driver's behavior.

Managed equivalents: **AWS RDS Proxy**, **Supabase Supavisor**, **Neon's
built-in PgBouncer**, **Azure's built-in PgBouncer**. RDS Proxy has the same
trade-off: session-state features cause **pinning**, where a client is stuck
to one server connection and loses the multiplexing benefit.

You usually still keep a small in-app pool in front of the external pooler.
It saves the app-to-pooler connection cost.

### 5.5 Failure modes

| Symptom | Likely cause |
|---------|--------------|
| `timeout exceeded when trying to connect` / `Connection is not available, request timed out after 30000ms` | Pool exhausted: slow queries, long transactions, leaks, or too much traffic |
| `FATAL: sorry, too many clients already` / `remaining connection slots are reserved` | Sum of all pools > `max_connections` |
| Latency climbs over hours, then requests hang | **Connection leak**: an acquired client is never released (usually on an error path) |
| Random `Connection terminated unexpectedly` / `ECONNRESET` after idle periods | A NAT, firewall, or load balancer silently dropped idle TCP flows; pool handed out a dead connection |
| Everything hangs under load, recovers when load drops | **Pool deadlock**: each request holds one connection and waits for a second one (§6.3) |

## 6. Practical examples

### 6.1 Node.js (node-postgres)

```ts
import { Pool } from "pg";

export const pool = new Pool({
  host: process.env.PGHOST,
  max: 10,                        // per process
  idleTimeoutMillis: 30_000,
  connectionTimeoutMillis: 2_000, // fail fast instead of waiting forever
  maxLifetimeSeconds: 1_800,
});

// Without this, an error on an *idle* client (e.g. DB restart) is an
// unhandled 'error' event, which crashes the process.
pool.on("error", (err) => console.error("idle client error", err));

// ✅ Single query: pool.query acquires + releases for you.
const { rows } = await pool.query("SELECT * FROM orders WHERE id = $1", [42]);
```

For a **transaction** you need the *same* connection for every statement, so
check one out explicitly and **always** release it:

```ts
async function transfer(from: number, to: number, amount: number) {
  const client = await pool.connect();
  try {
    await client.query("BEGIN");
    await client.query("UPDATE accounts SET balance = balance - $1 WHERE id = $2", [amount, from]);
    await client.query("UPDATE accounts SET balance = balance + $1 WHERE id = $2", [amount, to]);
    await client.query("COMMIT");
  } catch (err) {
    await client.query("ROLLBACK");
    throw err;
  } finally {
    client.release();   // ← forget this on any path = leak
  }
}
```

A common bug is to use `pool.query("BEGIN")` and then `pool.query("UPDATE ...")`.
Each `pool.query` may run on a **different connection**, so the `BEGIN` and
the `UPDATE` are not in the same transaction.

### 6.2 Seeing a leak

```ts
// ❌ Leak: release() is skipped when the query throws
const client = await pool.connect();
const r = await client.query("SELECT * FROM missing_table"); // throws
client.release();
```

After 10 failures, the pool has 10 busy clients that will never come back.
Every later request waits `connectionTimeoutMillis` and fails, or hangs
forever if that is 0. You can see it in the pool's counters:

```ts
setInterval(() => {
  console.log({ total: pool.totalCount, idle: pool.idleCount, waiting: pool.waitingCount });
}, 5_000);
// { total: 10, idle: 0, waiting: 37 }  ← exhausted
```

HikariCP has `leakDetectionThreshold`, which logs a stack trace of where a
connection was acquired if it hasn't been returned within N ms.

### 6.3 Pool deadlock

```ts
// Pool max = 10. Ten requests arrive at once.
const client = await pool.connect();       // each request takes 1 → pool empty
await client.query("BEGIN");
await pool.query("INSERT INTO audit_log ...");  // needs a 2nd connection → waits forever
```

All 10 requests hold one connection each and wait for an eleventh that will
never free up. Rule: **inside a unit of work, use the connection you already
hold.** Never acquire a second one.

### 6.4 Looking at it from the database side (PostgreSQL)

```sql
-- How many connections, and what are they doing?
SELECT state, count(*)
FROM pg_stat_activity
WHERE datname = 'app'
GROUP BY state;

--  state               | count
-- ---------------------+------
--  active              |   4
--  idle                |  52
--  idle in transaction |   9    ← connections holding a transaction open
--                                  (and possibly locks) while doing nothing
SHOW max_connections;
```

Lots of `idle in transaction` usually points to app code holding a
transaction open while doing something else (§5.2), or a leaked client. The
`idle_in_transaction_session_timeout` setting can kill those sessions.

## 7. Real-world backend usage

- **Every web framework** uses a pool by default through its ORM or driver.
  You configure it; you rarely build one.
- **Kubernetes deployments:** budget connections explicitly. With
  `max_connections = 200`, minus a few reserved for admin, migrations, and
  cron jobs, divided by max replicas, you get the per-pod pool size.
- **Serverless (Lambda, Vercel functions):** create the pool *outside* the
  handler so warm invocations reuse it, keep `max` at 1–2, and put an
  external pooler (RDS Proxy, PgBouncer, Supavisor) in front of the database.
- **Read replicas:** a separate pool per replica / primary.
- **Background workers:** give them a separate, smaller pool or database role
  so a batch job can't starve the API of connections.
- **Monitoring:** export pool metrics (active, idle, pending/waiting, acquire
  time). Rising *acquire time* with flat query time is the signature of pool
  exhaustion.
- **HTTP clients use the same idea:** `http.Agent({ keepAlive: true })` in
  Node.js, `requests.Session` in Python, and Go's `http.Transport` pool TCP/TLS
  connections to upstream services.

## 8. Comparison with related concepts

| Concept | What's pooled | Why | Relation |
|---------|---------------|-----|----------|
| **DB connection pool** | Open DB sessions | Avoid setup cost, bound DB concurrency | This topic |
| **External pooler** (PgBouncer, RDS Proxy) | Server-side DB connections, shared by many app pools | Bound *total* connections across a fleet | Layer in front of the DB; complements in-app pools |
| **Thread pool** (Java executors, libuv's threadpool) | OS threads | Avoid thread creation cost, bound CPU parallelism | Same pattern, different resource. In blocking stacks (JDBC), request threads > DB connections means threads block waiting for a connection |
| **HTTP keep-alive / agent pool** | TCP/TLS connections to an HTTP server | Avoid handshakes per request | Same idea at the HTTP layer |
| **Object pool** (generic) | Any expensive-to-create object | Reuse | DB pooling is the most famous instance |
| **Caching** | *Results* | Avoid doing the work at all | A cache hit needs no connection; pooling makes the work cheaper, caching skips it |
| **Rate limiting** | — | Bound incoming requests | Pool is an *internal* concurrency limit; rate limiting is at the edge |

## 9. Common misconceptions

1. **"Bigger pool = more throughput."** Only up to the database's real
   parallelism (cores, disks). Beyond that you get lock contention, context
   switching, and cache thrashing, and latency goes *up*. Many production
   systems run well on pools of 10–30 per database.
2. **"Pool size is per database."** It's per **process**. Multiply by workers,
   pods, and autoscaling max.
3. **"Node.js is single-threaded so pool size doesn't matter."** The event loop
   can have many queries in flight at once. `pg.Pool`'s `max` is exactly the
   cap on concurrent queries per process. A single `pg.Client` runs queries
   one at a time on its connection.
4. **"`pool.query` calls in a row share a transaction."** They may run on
   different connections. Transactions need one checked-out client.
5. **"Releasing a connection resets it."** Most drivers don't reset session
   state by default. `SET`, temp tables, and open transactions follow the
   connection to the next borrower. (Some do: PgBouncer has `server_reset_query`
   for session mode; HikariCP resets JDBC properties like autocommit and
   isolation level it knows were changed.)
6. **"Idle connections are free."** In PostgreSQL each one is a process with
   memory. Many idle connections still cost RAM and snapshot overhead.
7. **"PgBouncer removes the need for an app pool."** It moves the bottleneck
   to the PgBouncer → Postgres side. The app still benefits from reusing its
   own connections to PgBouncer.
8. **"Connection timeout errors mean the database is down."** More often the
   database is fine and *your pool* is exhausted. Check pool metrics and
   `pg_stat_activity` before blaming the DB.

## 10. Backend perspective

When reviewing code or designing a service, ask:

- **What's my connection budget?** `max_connections` − reserved, split across
  services × max replicas × workers. Write it down.
- **What's my hold time?** Fast indexed queries ([indexes](../indexes/en.md))
  and short transactions let a small pool go a long way. Never hold a
  connection across network calls, sleeps, or user think time.
- **Is every checkout paired with a release on every path?** Use
  `try/finally`, or helpers like `pool.query` and ORM transaction wrappers
  (`prisma.$transaction`, `knex.transaction`) that release for you.
- **Fail fast.** Set an acquire timeout (hundreds of ms to a few seconds) and
  a DB-side `statement_timeout`, so overload becomes clear errors instead of
  a pile-up of hung requests. Clients retrying those errors should hit
  [idempotent](../../distributed-systems/idempotency/en.md) endpoints.
- **Set `maxLifetime` shorter than any infrastructure idle cutoff** (cloud
  NAT, load balancers, the DB's own timeouts) so the pool retires connections
  before the network silently kills them.
- **Separate pools for separate workloads** (API vs batch, primary vs replica).
- **Watch:** pool wait time, waiting count, `pg_stat_activity` states, and
  "too many clients" errors.

## 11. Summary / mental model

```
Simple mental model   : a library with N copies of a book — borrow, use, return;
                        if all are out, wait in line; never returned = leak.
Actual mechanism      : an in-process structure of idle + busy connections and a
                        FIFO of waiters; acquire reuses idle, opens new up to max,
                        else waits until release or timeout; housekeeping closes
                        idle/old/broken connections.
Implementation detail : Postgres = process per connection (max_connections 100);
                        MySQL = thread per connection (151); pg.Pool max 10 & waits
                        forever by default; HikariCP max 10, 30 s acquire timeout,
                        30 min maxLifetime; Go database/sql unlimited by default;
                        PgBouncer session/transaction/statement modes.
Specification         : no standard defines pooling — it's a client/library
                        pattern; JDBC's DataSource/PooledConnection interfaces are
                        the closest thing to a spec (Java only).
```

Remember these three sentences:

1. **A pool trades "connect per request" for "wait in line": reuse is fast,
   and the queue protects the database.**
2. **Connections needed ≈ queries/sec × hold time, so shrink hold time before
   growing the pool.**
3. **The database sees the sum of all pools; budget connections across every
   process, pod, and function.**

## 12. Practice assignment

Goal: measure what a pool saves you, watch requests queue, then reproduce
the classic pool bugs (no pool, leak, too many pools, long hold time) and
fix them. Time: ~1–2 hours.

### Setup

A deliberately small server (`max_connections = 20`) so the limits show up fast:

```bash
# host port 5433, so it can't collide with a local PostgreSQL on 5432
docker run --name pool-lab -e POSTGRES_PASSWORD=postgres -p 5433:5432 \
  -d postgres:17 -c max_connections=20

mkdir pool-lab && cd pool-lab && npm init -y && npm i pg

# a psql session for watching the server side (it uses 1 of the 20 slots)
docker exec -it pool-lab psql -U postgres
```

```sql
CREATE TABLE orders (id int PRIMARY KEY, status text NOT NULL);
INSERT INTO orders SELECT g, 'new' FROM generate_series(1, 50) g;
```

`lab.js`, a small helper shared by the scripts below:

```js
const { Pool } = require('pg');
const URL = 'postgres://postgres:postgres@localhost:5433/postgres';

// application_name lets you filter pg_stat_activity on 'pool-lab'
const makePool = (opts) => new Pool({ connectionString: URL, application_name: 'pool-lab', ...opts });

// run fn(1..n) concurrently, then print duration and failures
async function burst(n, fn) {
  const start = Date.now();
  const results = await Promise.allSettled(Array.from({ length: n }, (_, i) => fn(i + 1)));
  const failed = results.filter((r) => r.status === 'rejected');
  console.log(`${n} calls: ${((Date.now() - start) / 1000).toFixed(1)} s, ` +
    `ok=${n - failed.length}, failed=${failed.length}`, failed[0]?.reason.message ?? '');
}

module.exports = { URL, makePool, burst };
```

### Task 1 — Observe the cost of connecting (easy)

`connect-cost.js`:

```js
const { Client } = require('pg');
const { URL, makePool } = require('./lab');
const N = 200;

async function measure(label, fn) {
  const start = performance.now();
  for (let i = 0; i < N; i++) await fn();
  console.log(`${label}: ${((performance.now() - start) / N).toFixed(2)} ms per query`);
}

(async () => {
  await measure('new Client per query', async () => {
    const client = new Client({ connectionString: URL });
    await client.connect();            // TCP + startup + SCRAM auth + backend fork
    await client.query('SELECT 1');
    await client.end();
  });
  const pool = makePool({ max: 1 });
  await measure('pool.query          ', () => pool.query('SELECT 1'));  // same open connection
  await pool.end();
})();
```

Which one do you expect to be faster, and by roughly how much? Run it.

<details><summary>Expected result</summary>

The pooled version is **more than 10× faster**. On a laptop you'll typically
see a few ms per query for `new Client` (more through Docker Desktop) and well
under 1 ms for `pool.query`. Both run the same `SELECT 1`. The difference is
all connection setup from §2.1: the handshake, SCRAM authentication, and
PostgreSQL forking a backend process. With TLS across availability zones the
gap is much bigger.

</details>

### Task 2 — Observe the queue (easy)

`queue.js`: a pool of 5 receives 50 one-second queries at once.

```js
const { makePool, burst } = require('./lab');
const pool = makePool({ max: 5 });

const timer = setInterval(() => console.log(
  { total: pool.totalCount, idle: pool.idleCount, waiting: pool.waitingCount }), 1000);

burst(50, () => pool.query('SELECT pg_sleep(1)'))
  .then(() => { clearInterval(timer); return pool.end(); });
```

While it runs, execute this in psql twice, a second or two apart:

```sql
SELECT pid, state, query FROM pg_stat_activity WHERE application_name = 'pool-lab';
```

Predict the total time and the counters before you run it.

<details><summary>Expected result</summary>

- Counters: `{ total: 5, idle: 0, waiting: 45 }`, then `waiting` drops by 5 every second down to 0.
- Total time is about **10 s**: 50 queries × 1 s ÷ 5 connections. That is Little's Law (§4.4) in action.
- psql shows exactly **5** rows, all `active`, running `SELECT pg_sleep(1)`. The `pid`s are the **same** both times: the same 5 backend processes serve all 50 queries.
- The other 45 queries are not on the database at all. They wait inside your Node.js process. This is "overload becomes queueing" from §3.

</details>

### Task 3 — Break it: no pool (easy)

`no-pool.js`: the "connect per request" anti-pattern under a burst of 50 requests.

```js
const { Client } = require('pg');
const { URL, burst } = require('./lab');

burst(50, async () => {              // ❌ every request opens its own connection
  const client = new Client({ connectionString: URL });
  await client.connect();
  try {
    await client.query('SELECT pg_sleep(1)');
  } finally {
    await client.end();
  }
});
```

<details><summary>Expected result</summary>

```
50 calls: 1.0 s, ok=19, failed=31 sorry, too many clients already
```

`ok` is 20 minus whatever else is connected (19 with your psql session open).
The server refuses every connection above `max_connections` (the error's
`code` is SQLSTATE `53300`, `too_many_connections`). Fix: share one `Pool`
(`max: 5`) and use `pool.query`. All 50 succeed in about 10 s, as in Task 2.

The lab connects as the superuser `postgres`. A normal application role is
refused earlier, because `superuser_reserved_connections` (default 3) keeps
the last slots for superusers.

</details>

### Task 4 — Break it: a connection leak (medium)

`leak.js`:

```js
const { makePool } = require('./lab');
const pool = makePool({ max: 5, connectionTimeoutMillis: 1000 });

// ❌ release() is skipped whenever the query throws
async function getReport() {
  const client = await pool.connect();
  const { rows } = await client.query('SELECT * FROM reports_typo');  // table does not exist
  client.release();
  return rows;
}

(async () => {
  for (let i = 1; i <= 7; i++) {
    try { await getReport(); } catch (err) {
      console.log(`call ${i}: ${err.message}`, { total: pool.totalCount, idle: pool.idleCount });
    }
  }
  try { await pool.query('SELECT 1'); console.log('healthy query OK'); }
  catch (err) { console.log(`healthy query: ${err.message}`); }
  setTimeout(() => process.exit(0), 30_000);   // stay alive so you can inspect it
})();
```

1. What do calls 6 and 7, and the healthy `SELECT 1`, print?
2. While it's still running, what `state` does `pg_stat_activity` show for the `pool-lab` connections? Why doesn't the database "see" the leak?
3. Fix it in two ways.

<details><summary>Expected result & solution</summary>

1. Calls 1–5 fail with `relation "reports_typo" does not exist`, and `total` climbs from 1 to 5 while `idle` stays 0. Calls 6, 7 and the healthy query fail after 1 s with **`timeout exceeded when trying to connect`**. One bug in one endpoint has now broken every endpoint in the process. With the default `connectionTimeoutMillis: 0` they would hang forever instead.
2. Five rows, all `idle`. From the database's point of view these sessions finished their last statement and are waiting for the next one. Only the pool knows they were never returned, which is why pool metrics (`idleCount`, `waitingCount`, acquire time) are what catch leaks.
3. Two fixes:

```js
// (a) release on every path
async function getReport() {
  const client = await pool.connect();
  try {
    return (await client.query('SELECT * FROM reports_typo')).rows;
  } finally {
    client.release();
  }
}

// (b) for a single query, don't check out a client at all
const getReport = async () => (await pool.query('SELECT * FROM reports_typo')).rows;
```

Both print the "does not exist" error 7 times, then `healthy query OK`.
Prefer (b) when you don't need a transaction, and (a) when you do (§6.1,
and the [transactions assignment](../transactions/en.md#12-practice-assignment)).

</details>

### Task 5 — Break it: pool size × replicas (medium)

`replica.js` stands in for one app instance getting a burst of 10 concurrent queries:

```js
const { makePool, burst } = require('./lab');
const pool = makePool({ max: Number(process.env.POOL_MAX || 10), connectionTimeoutMillis: 5000 });

burst(10, () => pool.query('SELECT pg_sleep(1)')).then(() => pool.end());
```

Run three "replicas" at the same time, each with the default-sized pool:

```bash
for i in 1 2 3; do node replica.js & done; wait
```

Each replica is fine on its own. What happens when they run together? Pick a
`POOL_MAX` that fixes it, and explain the formula.

<details><summary>Expected result & solution</summary>

- With `max` 10 the replicas ask for 30 connections, but only 20 exist (19 with psql open). Every run has failures with `sorry, too many clients already`. The split between replicas changes from run to run, and one replica may even get through cleanly. It's the bug that appears only after you scale out (§4.5).
- Budget: `(max_connections − reserve for psql/admin/migrations) ÷ replicas` = `(20 − 5) ÷ 3` = **5**.

```bash
for i in 1 2 3; do POOL_MAX=5 node replica.js & done; wait
```

All 30 queries succeed in about **2 s** instead of ~1 s, because each replica
now queues 10 queries on 5 connections. The pool turned a hard failure into a
little waiting. In production, divide by the autoscaling *maximum*, not the
current replica count. Past a point, add an external pooler (§5.4).

</details>

### Task 6 — Break it: holding a connection during slow work (medium)

`hold-time.js` is the §5.2 example made runnable. Fifty different orders
check out at once, and each one waits 500 ms on a fake payment API while
holding a connection and an open transaction:

```js
const { makePool, burst } = require('./lab');
const pool = makePool({ max: Number(process.env.POOL_MAX || 5) });
const chargeCard = () => new Promise((r) => setTimeout(r, 500));   // fake HTTP call

async function checkout(orderId) {     // ❌ connection held across the HTTP call
  const client = await pool.connect();
  try {
    await client.query('BEGIN');
    await client.query("UPDATE orders SET status = 'paying' WHERE id = $1", [orderId]);
    await chargeCard();
    await client.query("UPDATE orders SET status = 'paid' WHERE id = $1", [orderId]);
    await client.query('COMMIT');
  } catch (err) {
    await client.query('ROLLBACK');
    throw err;
  } finally {
    client.release();
  }
}

burst(50, checkout).then(() => pool.end());
```

1. Run it. During the run, check `SELECT state, count(*) FROM pg_stat_activity WHERE application_name = 'pool-lab' GROUP BY state;`.
2. Fix attempt A: `POOL_MAX=50 node hold-time.js`.
3. Fix attempt B: move `chargeCard()` out of the transaction and keep `max` at 5.

Compare the time and failures of all three.

<details><summary>Expected result & solution</summary>

1. About **5.0 s**, `failed=0`. psql shows **5 `idle in transaction`** sessions: checked out, but the database is doing nothing for them. Little's Law: 50 × 0.5 s ÷ 5 = 5 s.
2. About 0.5 s, but `failed=30` (31 with psql open) with `sorry, too many clients already`. A bigger pool only moves the bottleneck to `max_connections`, and in production the extra connections would also hold row locks longer.
3. About **0.5 s**, `failed=0`, still with only 5 connections:

```js
async function checkout(orderId) {
  await pool.query("UPDATE orders SET status = 'paying' WHERE id = $1", [orderId]);
  await chargeCard();       // no connection held while we wait
  await pool.query("UPDATE orders SET status = 'paid' WHERE id = $1", [orderId]);
}
```

Hold time dropped from ~500 ms to about a millisecond per statement, so 5
connections easily serve 50 concurrent checkouts. Shorten the hold time
before you grow the pool. (A real checkout also needs a `pending` state and an
idempotency key. See question 3 of the transactions assignment.)

</details>

### Task 7 — Stretch: two bugs that exist only because of pooling (hard)

**7a. Pool deadlock (§6.3).** With `max: 5` and `connectionTimeoutMillis: 3000`,
start 5 concurrent calls of a function that does `pool.connect()` → `BEGIN` →
`UPDATE orders ...` → waits 100 ms → `pool.query('SELECT 1')` → `COMMIT`.
What happens, and how long does it take?

**7b. Session state leak (§5.3).** With `max: 1`, request A does
`pool.connect()`, `SET statement_timeout = '50ms'`, `release()`. Then request B
runs `pool.query('SELECT pg_sleep(0.2)')`. What does B get? How do you fix A?

<details><summary>Expected result</summary>

- **7a:** after ~3 s, all 5 calls fail with `timeout exceeded when trying to connect`. Each holds 1 connection and waits for a 6th that never comes. With the default timeout of 0 the process would hang forever. Fix: run the second query on `client`, the connection you already hold.
- **7b:** B fails with `canceling statement due to statement timeout`, even though B never set a timeout. The setting stayed on the connection. Fixes: `BEGIN; SET LOCAL statement_timeout = '50ms'; ... COMMIT;` (it resets when the transaction ends), or `client.release(true)`, which destroys the connection instead of returning it. If you wanted one timeout everywhere, set the `statement_timeout` option in the `Pool` config instead of per request.

</details>

### Check your understanding

1. In Task 2 the database ran only 5 queries at a time, yet nothing failed. Where were the other 45, and what limits how long they can stay there?
2. An endpoint does 2,000 queries/sec with an average hold time of 20 ms. How many connections does it keep busy on average? If that's too many, what do you change first?
3. Why is the default `connectionTimeoutMillis: 0` in node-postgres risky in production?
4. A leak and a slow query both end in `timeout exceeded when trying to connect`. How do you tell them apart with `pg_stat_activity`?
5. You move to AWS Lambda with `max: 10` and get 300 concurrent invocations. What happens, and what do you change?
6. When would you *not* take a connection from the shared pool?

<details><summary>Answers</summary>

1. In the pool's waiting queue (`waitingCount`): inside your Node.js process, not on the database. They wait until a connection is released or `connectionTimeoutMillis` runs out. In practice the caller's own HTTP timeout limits them too.
2. Little's Law: 2,000 × 0.020 s = **40** connections. Shorten the hold time first: add indexes, trim transactions, move network calls out of transactions. Grow the pool only if the database really has spare capacity.
3. When the pool is exhausted, every request waits forever. A leak or a spike then makes requests hang instead of failing fast: no error, no quick `503`, and requests piling up in memory. Set a timeout of a few hundred ms to a few seconds.
4. Slow queries show up as `active` sessions with a large `now() - query_start`. A leak shows `idle` sessions (or `idle in transaction` if it leaked mid-transaction) whose `state_change` is old, while the pool's `idleCount` stays 0.
5. Every instance has its own pool, so you can reach 300 × 10 = 3,000 connections against a `max_connections` of a few hundred, and you get `too many clients`. Set `max` to 1–2, create the pool outside the handler, and put RDS Proxy or PgBouncer in front of the database (§7).
6. For `LISTEN` (it needs one long-lived session that keeps its registration), for session-level advisory locks, and for one-off scripts or migrations that run a few statements and exit. Use a dedicated `Client` and close it when you're done. And never take a second pooled connection inside a unit of work that already holds one (Task 7a).

</details>

## References

- PostgreSQL — Connection settings (`max_connections`): https://www.postgresql.org/docs/current/runtime-config-connection.html
- PostgreSQL — How connections are established (process per connection): https://www.postgresql.org/docs/current/connect-estab.html
- PostgreSQL — Frontend/backend protocol, start-up flow: https://www.postgresql.org/docs/current/protocol-flow.html
- MySQL — `max_connections`: https://dev.mysql.com/doc/refman/8.0/en/server-system-variables.html#sysvar_max_connections
- node-postgres — Pooling: https://node-postgres.com/features/pooling · API: https://node-postgres.com/apis/pool
- HikariCP — Configuration: https://github.com/brettwooldridge/HikariCP#gear-configuration-knobs-baby
- HikariCP — About Pool Sizing: https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing
- Go — `database/sql` connection management: https://go.dev/doc/database/manage-connections
- PgBouncer — Configuration (`pool_mode`, `max_prepared_statements`): https://www.pgbouncer.org/config.html · Features/limitations: https://www.pgbouncer.org/features.html
- AWS — RDS Proxy pinning: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy-pinning.html
