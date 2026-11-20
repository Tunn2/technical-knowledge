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

## References

- RFC 9110 §9.2.2 Idempotent Methods: https://www.rfc-editor.org/rfc/rfc9110#section-9.2.2
- IETF draft — The Idempotency-Key HTTP Header Field: https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/
- Stripe — Idempotent requests: https://docs.stripe.com/api/idempotent_requests
- Brandur Leach — Implementing Stripe-like Idempotency Keys in Postgres: https://brandur.org/idempotency-keys
- Kafka producer config `enable.idempotence`: https://kafka.apache.org/documentation/#producerconfigs_enable.idempotence
- AWS — Ensuring idempotency (EC2): https://docs.aws.amazon.com/ec2/latest/devguide/ec2-api-idempotency.html
