# Idempotency (and Idempotency Keys)

> **One-line mental model:** An operation is idempotent if doing it once or
> doing it N times leaves the system in the same state. Networks lose
> responses, clients retry, so every write that can be retried must either be
> naturally idempotent or be *made* idempotent — usually with an idempotency
> key the server remembers.

Related topics:
[gRPC](../../networking/grpc/en.md) (retry policies, `UNAVAILABLE` vs `DEADLINE_EXCEEDED`) ·
[Database Indexes](../../database/indexes/en.md) (a `UNIQUE` index is the cheapest dedup mechanism) ·
[GraphQL](../../backend/graphql/en.md) (mutations are not idempotent by default) ·
Delivery semantics: at-most-once / at-least-once / exactly-once (`../delivery-semantics/`, planned) ·
Outbox pattern (`../outbox-pattern/`, planned) ·
Database transactions (`../../database/transactions/`, planned)

---

## 1. What is it?

**Idempotency** is a property of an operation:

```
f(x) == f(f(x))        // math definition
```

In backend terms: **sending the same request twice has the same effect on the
server's state as sending it once.**

| Operation                                  | Idempotent? | Why                                        |
|--------------------------------------------|-------------|--------------------------------------------|
| `SET balance = 100`                        | ✅ yes      | Second run writes the same value           |
| `SET balance = balance + 100`              | ❌ no       | Second run adds another 100                |
| `DELETE FROM orders WHERE id = 42`         | ✅ yes      | Second run deletes nothing (already gone)  |
| `INSERT INTO orders (...) VALUES (...)`    | ❌ no       | Second run creates a duplicate row         |
| "Charge card $50"                          | ❌ no       | Customer gets charged twice                |

Note: idempotency is about **state**, not about the **response**. `DELETE
/orders/42` may return `204` the first time and `404` the second time — that's
still idempotent, because the server state (order 42 does not exist) is the
same.

An **idempotency key** is a unique client-generated ID (usually a UUID) sent
with a non-idempotent request so the server can recognize a retry and return
the original result instead of executing again.

## 2. Why does it exist?

Because in a distributed system **you cannot tell the difference between "the
request failed" and "the response got lost".**

```
Client                         Server                     DB
  │ POST /payments ─────────────▶│                          │
  │                              │── INSERT charge ────────▶│  ✅ committed
  │                              │◀─────────────────────────│
  │      ✖ timeout / TCP reset ◀─│  (response lost)         │
  │                              │                          │
  │  "Did it work? I don't know."│                          │
  │ POST /payments (retry) ─────▶│── INSERT charge ────────▶│  💥 charged twice
```

The client has exactly two choices:

1. **Don't retry** → risk losing the operation (at-most-once).
2. **Retry** → risk doing it twice (at-least-once).

Idempotency lets you pick option 2 safely: retry as much as you want, the
effect happens once. That's how real systems get "effectively exactly-once"
behavior: **at-least-once delivery + idempotent processing**.

## 3. What problem does it solve?

- **Duplicate payments / orders** from client retries, double-clicks, mobile
  apps reconnecting.
- **Duplicate side effects from message queues**: Kafka, SQS, RabbitMQ
  consumers are at-least-once by default — a crash after processing but before
  ack/commit means the message is redelivered.
- **Unsafe automatic retries** in HTTP clients, load balancers, service
  meshes, gRPC retry policies.
- **Webhook redelivery**: Stripe/GitHub/etc. resend webhooks until you return
  2xx; your handler will see the same event more than once.

## 4. How does it work?

### 4.1 HTTP method semantics (the specification)

RFC 9110 §9.2.2 defines which methods are idempotent:

| Method                         | Safe | Idempotent |
|--------------------------------|------|------------|
| GET, HEAD, OPTIONS, TRACE      | ✅   | ✅         |
| PUT, DELETE                    | ❌   | ✅         |
| POST, PATCH                    | ❌   | ❌         |

This is a **contract**, not something the protocol enforces. If your `PUT`
handler increments a counter, it's broken — but HTTP won't stop you. Clients
and proxies *rely* on this contract: they may automatically retry idempotent
requests after a connection failure (RFC 9110 §9.2.2 explicitly allows this).

### 4.2 Making POST idempotent: the idempotency key pattern

```
POST /v1/payments
Idempotency-Key: 8e03978e-40d5-43e8-bc93-6894a57f9324
Content-Type: application/json

{ "amount": 5000, "currency": "usd", "customer": "cus_123" }
```

Server-side flow:

```
         ┌─────────────────────────────────────────────┐
request ─▶ look up key in idempotency store            │
         └───────────────┬─────────────────────────────┘
                         │
     ┌───────────────────┼─────────────────────────┐
     ▼                   ▼                         ▼
 not found          found, COMPLETED          found, IN_PROGRESS
     │                   │                         │
 insert key as      same request hash?         409 Conflict
 IN_PROGRESS            │        │             (retry later)
 (atomic!)            yes        no
     │                  │        │
 execute op      return stored   422 — key reused
     │           response        with different payload
 store response,
 mark COMPLETED
     │
 return response
```

Key rules:

1. **Claiming the key must be atomic.** Two concurrent retries must not both
   see "not found". Use `INSERT ... ON CONFLICT DO NOTHING`, a `UNIQUE`
   constraint, or Redis `SET key val NX`.
2. **Store a fingerprint of the request** (hash of method + path + body). If
   the same key arrives with a different payload, it's a client bug → reject.
3. **Store the response** (status + body) and replay it on retries.
4. **Expire keys** after a window (Stripe documents keys being eligible for
   removal after at least 24 hours).
5. Ideally, **the business write and the "mark completed" write are in the
   same database transaction**, so you can't end up with "charge exists but
   key says in-progress".

### 4.3 The standardization effort

The IETF HTTPAPI working group has a draft, *"The Idempotency-Key HTTP Header
Field"* (`draft-ietf-httpapi-idempotency-key-header`). As of this writing it is
still an Internet-Draft, not an RFC. It proposes:

- `400 Bad Request` when the key is required but missing
- `409 Conflict` when a request with the same key is still being processed
- `422 Unprocessable Content` when a key is reused with a different payload

Stripe, Adyen, PayPal and others already use a header like this (names vary,
e.g. PayPal uses `PayPal-Request-Id`).

## 5. Core concepts

- **Natural idempotency** — operation is idempotent by design: absolute
  writes (`SET x = 5`), upserts with a deterministic key, deletes by ID.
- **Artificial idempotency** — operation isn't idempotent, so you add dedup
  state (idempotency key table, processed-message-ID table).
- **Dedup scope** — per user? per endpoint? globally? Stripe scopes keys per
  account. Get this wrong and two users' keys collide.
- **Dedup window** — how long you remember keys. Retries after the window
  are treated as new requests.
- **Recovery point** — for multi-step operations (charge card → create order
  → send email), record which steps finished so a retry resumes rather than
  restarts. This is how Brandur Leach's well-known "atomic phases" design for
  Stripe-style APIs works.
- **Deterministic IDs** — derive the resource ID from the key/event (e.g.
  `order_id = hash(event_id)`), so a duplicate insert hits a primary-key
  conflict instead of creating a second row.

## 6. Practical examples

### 6.1 PostgreSQL idempotency table

```sql
CREATE TABLE idempotency_keys (
  user_id        BIGINT      NOT NULL,
  key            TEXT        NOT NULL,
  request_hash   TEXT        NOT NULL,
  status         TEXT        NOT NULL,  -- 'in_progress' | 'completed'
  response_code  INT,
  response_body  JSONB,
  created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (user_id, key)
);
```

### 6.2 Handler (TypeScript / node-postgres, simplified)

```ts
async function createPayment(req, res) {
  const key = req.header("Idempotency-Key");
  if (!key) return res.status(400).json({ error: "Idempotency-Key required" });

  const hash = sha256(JSON.stringify(req.body));
  const client = await pool.connect();
  try {
    await client.query("BEGIN");

    // 1. Atomically claim the key
    const claim = await client.query(
      `INSERT INTO idempotency_keys (user_id, key, request_hash, status)
       VALUES ($1, $2, $3, 'in_progress')
       ON CONFLICT (user_id, key) DO NOTHING
       RETURNING key`,
      [req.user.id, key, hash],
    );

    if (claim.rowCount === 0) {
      // 2. Key already exists → inspect it
      await client.query("ROLLBACK");
      const { rows: [row] } = await pool.query(
        `SELECT * FROM idempotency_keys WHERE user_id = $1 AND key = $2`,
        [req.user.id, key],
      );
      if (row.request_hash !== hash) return res.status(422).json({ error: "key reused" });
      if (row.status === "in_progress") return res.status(409).json({ error: "in progress" });
      return res.status(row.response_code).json(row.response_body); // replay
    }

    // 3. Do the business write in the SAME transaction
    const { rows: [payment] } = await client.query(
      `INSERT INTO payments (user_id, amount) VALUES ($1, $2) RETURNING *`,
      [req.user.id, req.body.amount],
    );

    // 4. Save the response and commit together
    await client.query(
      `UPDATE idempotency_keys
         SET status = 'completed', response_code = 201, response_body = $3
       WHERE user_id = $1 AND key = $2`,
      [req.user.id, key, payment],
    );
    await client.query("COMMIT");
    return res.status(201).json(payment);
  } catch (e) {
    await client.query("ROLLBACK"); // key claim is rolled back too → client can retry
    throw e;
  } finally {
    client.release();
  }
}
```

Because the claim and the business write share one transaction, a crash
mid-way rolls back both — no stuck `in_progress` rows in this simple case.
(Once you call an *external* service — a card network, an email provider —
you can't roll that back, which is where recovery points come in.)

### 6.3 Idempotent message consumer

```sql
CREATE TABLE processed_messages (message_id TEXT PRIMARY KEY);
```

```ts
await db.tx(async (t) => {
  const r = await t.query(
    `INSERT INTO processed_messages (message_id) VALUES ($1)
     ON CONFLICT DO NOTHING`, [msg.id]);
  if (r.rowCount === 0) return;          // duplicate → skip
  await t.query(`UPDATE accounts SET balance = balance + $1 WHERE id = $2`,
                [msg.amount, msg.accountId]);
});
// ack / commit offset only AFTER the transaction commits
```

### 6.4 Turning a non-idempotent update into an idempotent one

```sql
-- ❌ Not idempotent
UPDATE accounts SET balance = balance - 50 WHERE id = 1;

-- ✅ Idempotent via a ledger with a unique transfer ID
INSERT INTO ledger (transfer_id, account_id, delta)
VALUES ('tr_abc', 1, -50)
ON CONFLICT (transfer_id) DO NOTHING;
-- balance = SUM(delta) over ledger
```

## 7. Real-world backend usage

- **Stripe API** — `Idempotency-Key` header on POST requests. Stripe stores the
  status and body of the first response for a key (including 500s) and replays
  it; reusing a key with different parameters returns an error.
- **AWS APIs** — many take a `ClientToken` (e.g. EC2 `RunInstances`) so retries
  don't launch extra instances.
- **Kafka idempotent producer** — `enable.idempotence=true` (default since
  Kafka 3.0): the broker tracks a producer ID + per-partition sequence number
  and drops duplicate batches caused by producer retries. This dedups *producer
  → broker* only; your consumer still needs its own idempotency.
- **Webhook handlers** — store the provider's event ID; skip if already seen.
- **Kubernetes** — `kubectl apply` is declarative: "make the state look like
  this", which is idempotent by design.
- **Infrastructure as code** — Terraform/Ansible are built around idempotent
  "desired state" operations.

## 8. Comparison with related concepts

| Concept                     | What it means                                         | Relation                                                 |
|-----------------------------|-------------------------------------------------------|----------------------------------------------------------|
| **Safe** method             | Doesn't change server state (GET)                     | All safe methods are idempotent; not vice versa          |
| **Idempotent**              | N calls = 1 call in effect                            | —                                                        |
| **At-least-once delivery**  | Messages may be delivered more than once              | Requires idempotent consumers                            |
| **Exactly-once processing** | Effect happens exactly once                           | In practice = at-least-once + idempotency (or transactions) |
| **Deduplication**           | Detect & drop repeated messages                       | A *technique* to achieve idempotency                     |
| **Optimistic locking**      | Reject writes based on stale version (`If-Match`)     | Prevents lost updates; also makes conditional writes safe to retry |
| **Retry**                   | Re-send after failure                                 | Only safe when the operation is idempotent               |

## 9. Common misconceptions

- **"POST can never be idempotent."** — POST isn't idempotent *by default*;
  with an idempotency key it can be.
- **"Idempotent means same response."** — No, same *state*. `DELETE` → `204`
  then `404` is fine.
- **"Check-then-insert is enough."** — `SELECT` key → if missing `INSERT` is a
  race. Two concurrent retries both pass the check. Use a unique constraint
  or atomic `SET NX`.
- **"Kafka exactly-once means my consumer is idempotent."** — Kafka EOS covers
  Kafka-to-Kafka (read-process-write with transactions). Once you write to an
  external DB or call an API, you need your own idempotency.
- **"Store the key in Redis, write the data in Postgres — done."** — Those are
  two systems with no shared transaction. A crash between them leaves them
  inconsistent. Keep the key in the same DB as the business data when possible.
- **"Generate the idempotency key on the server."** — Useless: each retry would
  get a new key. The **client** must generate it once and reuse it on retries.

## 10. Backend perspective

When you design any write endpoint or consumer, ask:

1. **Can this be retried?** (By a client, LB, mesh, queue, cron re-run?)
   Almost always yes.
2. **Is it naturally idempotent?** Prefer designs that are: `PUT` with a
   client-chosen ID, upserts, absolute values, ledgers with unique IDs.
3. **If not, where is the dedup state, and is it updated atomically with the
   business data?**
4. **What's the scope and TTL of keys?**
5. **What happens with external side effects** (payment gateway, email)?
   Pass your idempotency key *downstream* too (most payment providers accept
   one), and record progress so a retry resumes.
6. **Only ack/commit a message after the effect is durably recorded.**

Cheap win: a `UNIQUE` constraint on a natural business key (e.g.
`(merchant_id, external_order_id)`) catches a huge class of duplicates for free.

## 11. Summary / mental model

```
     unreliable network
            │
            ▼
   clients MUST retry ──▶ duplicates are inevitable
            │
            ▼
   make the operation idempotent
   ├── naturally   (PUT, upsert, SET, delete-by-id, deterministic IDs)
   └── artificially (idempotency key / processed-ID table,
                     claimed atomically, same txn as the write)
            │
            ▼
   at-least-once delivery + idempotency ≈ exactly-once effect
```

1. **You can't distinguish "failed" from "response lost" — so retries are
   mandatory, and duplicates are inevitable.**
2. **Idempotency = same final state, not same response.**
3. **Dedup must be atomic and live next to the data it protects.**

**When to use:** any retried write — payments, orders, webhooks, queue
consumers, job runners.
**When not to bother:** pure reads (already safe), or writes that are
naturally idempotent by construction.

## 12. Practice assignment

Goal: watch a client retry turn into a double charge, see why "check, then
insert" doesn't fix it, then fix it two ways and handle the edge cases
(concurrent duplicates, reused keys, replays). Time: ~1–2 hours.

### Setup

You need Docker and Node.js 18+ (the client uses the built-in `fetch`).

```bash
# host port 5433, so it doesn't clash with a local PostgreSQL on 5432
docker run --name idem-lab -e POSTGRES_PASSWORD=postgres -p 5433:5432 -d postgres:17

mkdir idem-lab && cd idem-lab && npm init -y && npm i pg
```

`schema.sql` (load it with `docker exec -i idem-lab psql -U postgres < schema.sql`):

```sql
CREATE TABLE payments (
  id              bigserial   PRIMARY KEY,
  user_id         bigint      NOT NULL,
  amount          int         NOT NULL,
  currency        text        NOT NULL,
  idempotency_key text,                       -- only used in Task 4b
  created_at      timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE idempotency_keys (               -- same table as section 6.1
  user_id        bigint      NOT NULL,
  key            text        NOT NULL,
  request_hash   text        NOT NULL,
  status         text        NOT NULL,      -- 'in_progress' | 'completed'
  response_code  int,
  response_body  jsonb,
  created_at     timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (user_id, key)
);

-- for the Stretch task
CREATE TABLE accounts (id int PRIMARY KEY, balance int NOT NULL);
INSERT INTO accounts VALUES (1, 0);
CREATE TABLE processed_messages (message_id text PRIMARY KEY);
```

`server.js`: a tiny payments API. `SLOW_MS` (default 1500) simulates a slow
card network, so the client gives up before the server answers.

```js
const http = require('node:http');
const crypto = require('node:crypto');
const { Pool } = require('pg');

const pool = new Pool({ connectionString: 'postgres://postgres:postgres@localhost:5433/postgres' });
const SLOW_MS = Number(process.env.SLOW_MS ?? 1500);
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
const sha256 = (s) => crypto.createHash('sha256').update(s).digest('hex');

function send(res, status, body) {
  res.writeHead(status, { 'content-type': 'application/json' });
  res.end(JSON.stringify(body));
}

// v1: no protection at all
async function v1(res, userId, body) {
  const { rows: [p] } = await pool.query(
    'INSERT INTO payments (user_id, amount, currency) VALUES ($1, $2, $3) RETURNING *',
    [userId, body.amount, body.currency]);
  await sleep(SLOW_MS);            // slow server: the client gives up before we answer
  send(res, 201, p);
}

// v2: "check, then insert" (looks idempotent, isn't)
async function v2(res, userId, body, key) {
  const { rows: [seen] } = await pool.query(
    'SELECT response_body FROM idempotency_keys WHERE user_id = $1 AND key = $2', [userId, key]);
  if (seen) return send(res, 200, seen.response_body);

  const { rows: [p] } = await pool.query(
    'INSERT INTO payments (user_id, amount, currency) VALUES ($1, $2, $3) RETURNING *',
    [userId, body.amount, body.currency]);
  await sleep(SLOW_MS);            // e.g. calling the card network
  await pool.query(
    `INSERT INTO idempotency_keys (user_id, key, request_hash, status, response_code, response_body)
     VALUES ($1, $2, $3, 'completed', 201, $4)`,
    [userId, key, sha256(JSON.stringify(body)), p]);
  send(res, 201, p);
}

const routes = { '/v1/payments': v1, '/v2/payments': v2 /* , '/v3/payments': v3 */ };

http.createServer(async (req, res) => {
  const handler = req.method === 'POST' && routes[req.url];
  if (!handler) return send(res, 404, { error: 'not found' });
  let raw = '';
  for await (const chunk of req) raw += chunk;
  const userId = Number(req.headers['x-user-id'] ?? 1);
  try {
    await handler(res, userId, JSON.parse(raw), req.headers['idempotency-key']);
  } catch (e) {
    console.error(req.url, e.message);
    send(res, 500, { error: e.message });
  }
}).listen(3100, () => console.log(`listening on :3100, SLOW_MS=${SLOW_MS}`));
```

`client.js`: `retry` mode behaves like an SDK (1 s timeout, up to 3 attempts,
**same key** every time). `burst` mode fires N identical requests at once,
like a double-click. `KEY` and `AMOUNT` env vars override the defaults.

```js
const crypto = require('node:crypto');
const [mode = 'retry', version = 'v1', n = '2'] = process.argv.slice(2);
const key = process.env.KEY ?? crypto.randomUUID();   // generated ONCE per logical payment
const amount = Number(process.env.AMOUNT ?? 5000);
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

const pay = (timeoutMs) => fetch(`http://localhost:3100/${version}/payments`, {
  method: 'POST',
  headers: { 'content-type': 'application/json', 'idempotency-key': key, 'x-user-id': '1' },
  body: JSON.stringify({ amount, currency: 'usd' }),
  signal: timeoutMs ? AbortSignal.timeout(timeoutMs) : undefined,
});

async function retry() {
  for (let attempt = 1; attempt <= 3; attempt++) {
    try {
      const res = await pay(1000);            // 1 s client timeout
      return console.log(`attempt ${attempt}: ${res.status} ${await res.text()}`);
    } catch (e) {
      console.log(`attempt ${attempt}: ${e.name}`);
      await sleep(200);
    }
  }
  console.log('gave up: the user sees "payment failed"');
}

async function burst() {
  const results = await Promise.all(Array.from({ length: Number(n) }, async () => {
    const res = await pay();
    return `${res.status} ${await res.text()}`;
  }));
  results.forEach((r) => console.log(r));
}

console.log(`key=${key}`);
(mode === 'burst' ? burst : retry)();
```

Keep a psql session open to inspect state: `docker exec -it idem-lab psql -U postgres`.
Reset between tasks with `TRUNCATE payments, idempotency_keys;`.

### Task 1 — Observe: a retry becomes a double charge (easy)

Start `node server.js` in one terminal, then run `node client.js retry v1`.
Afterwards run `SELECT count(*) FROM payments;`.

Then restart the server with `SLOW_MS=0 node server.js`, truncate, and run
the client again.

<details><summary>Expected result</summary>

- With the slow server: `attempt 1: TimeoutError`, `attempt 2: TimeoutError`, `attempt 3: TimeoutError`, `gave up`. The count is **3**. The user was told the payment failed and was charged three times.
- With `SLOW_MS=0`: `attempt 1: 201 {...}` and the count is 1.
- This is the diagram in section 2: the client can't tell "failed" from "response lost". A timeout says nothing about whether the effect happened.

</details>

### Task 2 — Observe the building block: `ON CONFLICT DO NOTHING` (easy)

In psql, run this twice:

```sql
INSERT INTO idempotency_keys (user_id, key, request_hash, status)
VALUES (1, 'demo', 'h', 'in_progress')
ON CONFLICT (user_id, key) DO NOTHING;
```

Now open a second psql session (T2) and race two inserts of a new key:

| Step | T1                                             | T2                                  |
|------|------------------------------------------------|-------------------------------------|
| 1    | `BEGIN;` + the same `INSERT` with key `'race'` |                                     |
| 2    |                                                | the same `INSERT` with key `'race'` |
| 3    | `COMMIT;`                                      |                                     |

Repeat with key `'race2'` and `ROLLBACK;` at step 3.

<details><summary>Expected result</summary>

- First run prints `INSERT 0 1`, second prints `INSERT 0 0`. No error, just zero rows: this is the `rowCount === 0` that section 6.2 checks.
- Step 2: T2 **blocks**. PostgreSQL can't decide whether there's a conflict until T1's uncommitted row either commits or rolls back.
- After `COMMIT`: T2 prints `INSERT 0 0`. After `ROLLBACK`: T2 prints `INSERT 0 1`, so T2 now owns the key.
- Exactly one session wins, whatever the timing. That's what makes the claim atomic (rule 1 in section 4.2).

</details>

### Task 3 — Break: "check, then insert" (medium)

With `SLOW_MS=1500`, run `node client.js retry v2`, then
`node client.js burst v2 2`. Count payments after each, and watch the server log.

<details><summary>Expected result</summary>

- `retry`: two timeouts, then `attempt 3: 200 {...}`. The client thinks everything is fine, but there are **2** payments, and the server logged `duplicate key value violates unique constraint "idempotency_keys_pkey"`.
- `burst`: one `201` and one `500` with the same duplicate-key error. Again **2** payments.
- Why: attempt 2 ran its `SELECT` while attempt 1 was still sleeping, so the key wasn't there yet. Both inserted a payment. The primary key only caught the second **key** insert, after the payment was already written by a separate autocommit statement. That's two mistakes from section 9: check-then-insert is a race, and the key isn't in the same transaction as the effect.

</details>

### Task 4 — Fix it two ways (medium)

**4a.** Write `v3` following section 6.2: one transaction that claims the
key with `INSERT ... ON CONFLICT DO NOTHING`, inserts the payment, sleeps
`SLOW_MS` (inside the transaction), stores the response and commits. On
conflict, return 422 for a different payload, 409 for `in_progress`, or
replay the stored response. Register it in `routes`, then run
`node client.js retry v3` and `node client.js burst v3 10`.

**4b.** Write `v4` with no key table at all: run
`CREATE UNIQUE INDEX ON payments (user_id, idempotency_key);`, then
`INSERT ... ON CONFLICT (user_id, idempotency_key) DO NOTHING RETURNING *`,
and if no row comes back, `SELECT` the existing payment.

Check for both: one payment per key, and every response shows the same `id`.

<details><summary>Solution</summary>

```js
// v3: claim the key + do the effect + store the response in ONE transaction
async function v3(res, userId, body, key) {
  if (!key) return send(res, 400, { error: 'Idempotency-Key required' });
  const hash = sha256(JSON.stringify(body));
  const client = await pool.connect();
  try {
    await client.query('BEGIN');
    const claim = await client.query(
      `INSERT INTO idempotency_keys (user_id, key, request_hash, status)
       VALUES ($1, $2, $3, 'in_progress')
       ON CONFLICT (user_id, key) DO NOTHING`,
      [userId, key, hash]);

    if (claim.rowCount === 0) {               // someone already owns this key
      await client.query('ROLLBACK');
      const { rows: [row] } = await pool.query(
        'SELECT * FROM idempotency_keys WHERE user_id = $1 AND key = $2', [userId, key]);
      if (row.request_hash !== hash) return send(res, 422, { error: 'key reused with a different payload' });
      if (row.status === 'in_progress') return send(res, 409, { error: 'request in progress' });
      return send(res, row.response_code, row.response_body);   // replay
    }

    const { rows: [p] } = await client.query(
      'INSERT INTO payments (user_id, amount, currency) VALUES ($1, $2, $3) RETURNING *',
      [userId, body.amount, body.currency]);
    await sleep(SLOW_MS);                     // still slow, but now INSIDE the transaction
    await client.query(
      `UPDATE idempotency_keys
          SET status = 'completed', response_code = 201, response_body = $3
        WHERE user_id = $1 AND key = $2`,
      [userId, key, p]);
    await client.query('COMMIT');
    send(res, 201, p);
  } catch (e) {
    await client.query('ROLLBACK');
    throw e;
  } finally {
    client.release();
  }
}

// v4: no key table, a unique constraint on the business row itself
async function v4(res, userId, body, key) {
  if (!key) return send(res, 400, { error: 'Idempotency-Key required' });
  const ins = await pool.query(
    `INSERT INTO payments (user_id, amount, currency, idempotency_key) VALUES ($1, $2, $3, $4)
     ON CONFLICT (user_id, idempotency_key) DO NOTHING RETURNING *`,
    [userId, body.amount, body.currency, key]);
  if (ins.rowCount === 1) {
    await sleep(SLOW_MS);
    return send(res, 201, ins.rows[0]);
  }
  const { rows: [p] } = await pool.query(
    'SELECT * FROM payments WHERE user_id = $1 AND idempotency_key = $2', [userId, key]);
  send(res, 200, p);
}
```

What you should see:

- `retry v3`: `attempt 1: TimeoutError`, then `attempt 2: 201` with the **same** payment. Attempt 2 doesn't fail fast: its claim blocks on attempt 1's uncommitted key row (Task 2) and returns as soon as attempt 1 commits. One payment.
- `burst v3 10`: ten `201`s with one `id`, about 1.5 s in total, one payment. Nine requests waited on the claim and then replayed.
- The replayed bodies have their keys in a different order (`{"id":..,"amount":..,"user_id":..}`), because `jsonb` doesn't preserve key order. Same data, different bytes, which is why section 1 says idempotency is about state, not identical responses.
- `v4`: also one payment per key. A burst may leave gaps in `payments.id`, because a sequence value used by a conflicting insert isn't given back.

| | v3 (key table) | v4 (unique business column) |
|---|---|---|
| Round trips | 5–6 | 1–2 |
| Detects a reused key with another payload | yes (422) | no |
| Replays the exact stored response (including errors) | yes | no, it re-reads current state |
| Works for effects that aren't one row | yes | no |

v4 is the "cheap win" from section 10. v3 is what a public API like Stripe needs.

</details>

### Task 5 — Edge cases (medium)

**5a. Same key, different payload.** Run `KEY=abc node client.js retry v3`
twice, then `KEY=abc AMOUNT=9999 node client.js retry v3`. Do the same
against `v4` with `KEY=def`.

**5b. When does 409 happen?** You never saw it in Task 4. Make it happen.
The hash of the default body is:

```bash
echo -n '{"amount":5000,"currency":"usd"}' | shasum -a 256
# a83fe2ed3e1061e675a6c7853233413cadf2d1e71a9aaeb92797f4850fe18060
```

In psql, `BEGIN;` and insert an `in_progress` row for user 1, key `stuck`,
with that hash. Then run `KEY=stuck node client.js burst v3 1` and `COMMIT;`
in psql after a few seconds. Delete the row and repeat with `ROLLBACK;`.

<details><summary>Expected result</summary>

- 5a: `v3` returns the first payment on the second run (no timeout this time, because the key is already completed) and `422 {"error":"key reused with a different payload"}` on the third. `v4` returns `200` with the **old 5000** payment for the 9999 request, so the client bug goes unnoticed.
- 5b: first, why you never saw 409: `SELECT status FROM idempotency_keys;` shows only `completed`. v3 inserts and updates `in_progress` in one transaction, so nobody outside ever sees it. In the experiment, the request hangs until psql ends the transaction. After `COMMIT` it gets `409 {"error":"request in progress"}`. After `ROLLBACK` it claims the key itself and gets `201`.
- So in v3's design, 409 is reachable only when an `in_progress` row is **committed** on its own. That happens in a multi-phase design (section 5, "recovery point"), where you must commit before calling an external API you can't roll back.

</details>

### Task 6 — Stretch: an at-least-once consumer (hard)

No broker needed. `consumer.js` simulates one: a message stays at the head of
the queue until it's acked, and the process "crashes" once after processing
`evt_1` but before acking it.

```js
const { Pool } = require('pg');
const pool = new Pool({ connectionString: 'postgres://postgres:postgres@localhost:5433/postgres' });

const queue = [{ id: 'evt_1', accountId: 1, amount: 100 }, { id: 'evt_2', accountId: 1, amount: 50 }];
let crashed = false;

async function handleNaive(msg) {
  await pool.query('UPDATE accounts SET balance = balance + $1 WHERE id = $2', [msg.amount, msg.accountId]);
}
async function handleDedup(msg) { throw new Error('TODO: safe to run twice for the same msg.id'); }

async function main(handler) {
  await pool.query('UPDATE accounts SET balance = 0 WHERE id = 1');
  await pool.query('TRUNCATE processed_messages');
  while (queue.length > 0) {
    const msg = queue[0];                 // receive (still in the queue)
    await handler(msg);                   // process
    if (msg.id === 'evt_1' && !crashed) { // crash after processing, before the ack
      crashed = true;
      console.log(`crash before ack -> ${msg.id} will be redelivered`);
      continue;
    }
    queue.shift();                        // ack
    console.log(`acked ${msg.id}`);
  }
  const { rows } = await pool.query('SELECT balance FROM accounts WHERE id = 1');
  console.log({ balance: rows[0].balance, expected: 150 });
  await pool.end();
}
main(process.argv[2] === 'dedup' ? handleDedup : handleNaive);
```

1. Run `node consumer.js`. What's the balance?
2. Implement `handleDedup` (section 6.3) and run `node consumer.js dedup`.
3. What if you moved `queue.shift()` (the ack) to *before* the handler?

<details><summary>Solution</summary>

```js
async function handleDedup(msg) {
  const client = await pool.connect();
  try {
    await client.query('BEGIN');
    const r = await client.query(
      'INSERT INTO processed_messages (message_id) VALUES ($1) ON CONFLICT DO NOTHING', [msg.id]);
    if (r.rowCount === 1) {
      await client.query('UPDATE accounts SET balance = balance + $1 WHERE id = $2',
        [msg.amount, msg.accountId]);
    } else {
      console.log(`duplicate ${msg.id}, skipping`);
    }
    await client.query('COMMIT');
  } catch (e) {
    await client.query('ROLLBACK');
    throw e;
  } finally {
    client.release();
  }
}
```

1. `{ balance: 250, expected: 150 }`. `evt_1` was applied twice.
2. `duplicate evt_1, skipping` and `{ balance: 150, expected: 150 }`.
3. Acking first turns the consumer into at-most-once: a crash between the ack and the commit loses the message for good. The safe order is: process and record the ID in one transaction, commit, *then* ack (section 10, point 6).

</details>

### Check your understanding

1. In v3, why must the key claim and the payment insert be in the same transaction? What breaks if you commit the claim first and the server crashes before inserting the payment?
2. A client generates `crypto.randomUUID()` *inside* the retry loop instead of once. What happens with v3?
3. The server hashes `JSON.stringify(req.body)`. A client retries with the same fields in a different order. What does it get, and how would you fix it?
4. You delete keys after 24 hours. A client retries a payment 30 hours later with the same key. What happens, and how do you choose the window?
5. A retry arrives while the first request is still running. Is it better for it to wait (v3 in Task 4) or to get a 409 right away? What does each cost?
6. When would you *not* build an idempotency-key table at all?

<details><summary>Answers</summary>

1. Together they commit or roll back as one unit: either both the key and the payment exist, or neither does. If the claim commits alone and the server crashes, the key is stuck `in_progress` with no payment. Every retry gets 409 forever, unless you add recovery logic that can tell "still running" from "dead".
2. Every attempt has a new key, so the server sees independent payments. You're back to Task 1's double charge. The key has to identify the *logical operation*, so it's generated once and reused on every retry (section 9).
3. The hash is different, so it gets a 422, even though the request means the same thing. Hash a canonical form instead: sorted keys, or only the fields that matter (`amount`, `currency`, ...).
4. The key is gone, so the request is treated as new and the customer is charged again. The window must be longer than the longest time any client could still be retrying. Stripe documents keys being eligible for removal after at least 24 hours, so a client's retries have to stop well before that.
5. Waiting holds a DB connection and a transaction open for the whole duration of the first request, which is fine for milliseconds and dangerous for seconds under load. A 409 frees resources immediately but pushes retry logic onto the client. The draft standard (section 4.3) uses 409 for this case.
6. When the operation is already naturally idempotent: `PUT` with a client-chosen ID, an upsert, an absolute `SET`, a delete by ID. Also when a unique constraint on a business key (v4, or `(merchant_id, external_order_id)`) already catches duplicates and you don't need payload checks or response replay. Reads never need it.

</details>

## References

- RFC 9110 §9.2.2 Idempotent Methods: https://www.rfc-editor.org/rfc/rfc9110#section-9.2.2
- IETF draft — The Idempotency-Key HTTP Header Field: https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/
- Stripe — Idempotent requests: https://docs.stripe.com/api/idempotent_requests
- Brandur Leach — Implementing Stripe-like Idempotency Keys in Postgres: https://brandur.org/idempotency-keys
- Kafka producer config `enable.idempotence`: https://kafka.apache.org/documentation/#producerconfigs_enable.idempotence
- AWS — Ensuring idempotency (EC2): https://docs.aws.amazon.com/ec2/latest/devguide/ec2-api-idempotency.html
