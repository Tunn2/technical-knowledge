# Idempotency (và Idempotency Key)

> **Mental model một dòng:** Một operation là idempotent nếu chạy nó 1 lần hay
> N lần thì state của hệ thống vẫn như nhau. Network có thể làm mất response,
> client sẽ retry — nên mọi thao tác write có thể bị retry đều phải idempotent
> sẵn, hoặc phải *được làm cho* idempotent, thường bằng một idempotency key
> mà server ghi nhớ.

Chủ đề liên quan:
[gRPC](../../networking/grpc/vi.md) (retry policy, `UNAVAILABLE` vs `DEADLINE_EXCEEDED`) ·
[Database Indexes](../../database/indexes/vi.md) (`UNIQUE` index là cách dedup rẻ nhất) ·
[GraphQL](../../backend/graphql/vi.md) (mutation mặc định không idempotent) ·
Delivery semantics: at-most-once / at-least-once / exactly-once (`../delivery-semantics/`, dự kiến) ·
Outbox pattern (`../outbox-pattern/`, dự kiến) ·
Database transaction (`../../database/transactions/`, dự kiến)

---

## 1. Nó là gì?

**Idempotency** là một tính chất của operation:

```
f(x) == f(f(x))        // định nghĩa toán học
```

Nói theo kiểu backend: **gửi cùng một request hai lần thì tác động lên state
của server giống hệt như gửi một lần.**

| Operation                                  | Idempotent? | Vì sao                                      |
|--------------------------------------------|-------------|---------------------------------------------|
| `SET balance = 100`                        | ✅ có       | Lần 2 ghi lại đúng giá trị cũ               |
| `SET balance = balance + 100`              | ❌ không    | Lần 2 cộng thêm 100 nữa                     |
| `DELETE FROM orders WHERE id = 42`         | ✅ có       | Lần 2 không xoá gì (đã mất rồi)             |
| `INSERT INTO orders (...) VALUES (...)`    | ❌ không    | Lần 2 tạo thêm một row trùng                |
| "Trừ thẻ $50"                              | ❌ không    | Khách bị trừ tiền hai lần                   |

Lưu ý: idempotency nói về **state**, không phải về **response**. `DELETE
/orders/42` lần đầu trả `204`, lần hai trả `404` — vẫn là idempotent, vì state
trên server (order 42 không tồn tại) là như nhau.

**Idempotency key** là một ID duy nhất do client tự sinh (thường là UUID), gửi
kèm request không idempotent, để server nhận ra đây là retry và trả lại kết quả
cũ thay vì thực thi lần nữa.

## 2. Tại sao nó tồn tại?

Vì trong hệ phân tán, **bạn không thể phân biệt "request bị fail" với "response
bị mất".**

```
Client                         Server                     DB
  │ POST /payments ─────────────▶│                          │
  │                              │── INSERT charge ────────▶│  ✅ đã commit
  │                              │◀─────────────────────────│
  │      ✖ timeout / TCP reset ◀─│  (mất response)          │
  │                              │                          │
  │  "Thành công chưa? Không biết."                         │
  │ POST /payments (retry) ─────▶│── INSERT charge ────────▶│  💥 trừ tiền 2 lần
```

Client chỉ có hai lựa chọn:

1. **Không retry** → có thể mất operation (at-most-once).
2. **Retry** → có thể làm hai lần (at-least-once).

Idempotency giúp chọn cách 2 một cách an toàn: retry bao nhiêu cũng được, tác
động chỉ xảy ra một lần. Đây chính là cách các hệ thống thực tế đạt được
"exactly-once về mặt hiệu quả": **at-least-once delivery + xử lý idempotent**.

## 3. Nó giải quyết vấn đề gì?

- **Thanh toán / order bị trùng** do client retry, user bấm hai lần, mobile app
  reconnect.
- **Side effect bị lặp từ message queue**: consumer của Kafka, SQS, RabbitMQ
  mặc định là at-least-once — crash sau khi xử lý nhưng trước khi ack/commit
  offset thì message sẽ được giao lại.
- **Retry tự động không an toàn** ở HTTP client, load balancer, service mesh,
  gRPC retry policy.
- **Webhook gửi lại**: Stripe/GitHub/... sẽ gửi lại webhook cho tới khi bạn trả
  2xx; handler của bạn chắc chắn sẽ thấy cùng một event nhiều lần.

## 4. Nó hoạt động thế nào?

### 4.1 Ngữ nghĩa của HTTP method (specification)

RFC 9110 §9.2.2 định nghĩa method nào là idempotent:

| Method                         | Safe | Idempotent |
|--------------------------------|------|------------|
| GET, HEAD, OPTIONS, TRACE      | ✅   | ✅         |
| PUT, DELETE                    | ❌   | ✅         |
| POST, PATCH                    | ❌   | ❌         |

Đây là **contract**, protocol không tự ép buộc. Nếu handler `PUT` của bạn tăng
một counter thì nó sai — nhưng HTTP không cản bạn. Client và proxy *dựa vào*
contract này: chúng có thể tự động retry request idempotent khi connection lỗi
(RFC 9110 §9.2.2 cho phép rõ ràng điều này).

### 4.2 Làm POST thành idempotent: pattern idempotency key

```
POST /v1/payments
Idempotency-Key: 8e03978e-40d5-43e8-bc93-6894a57f9324
Content-Type: application/json

{ "amount": 5000, "currency": "usd", "customer": "cus_123" }
```

Flow phía server:

```
         ┌─────────────────────────────────────────────┐
request ─▶ tìm key trong idempotency store             │
         └───────────────┬─────────────────────────────┘
                         │
     ┌───────────────────┼─────────────────────────┐
     ▼                   ▼                         ▼
 không có           có, COMPLETED             có, IN_PROGRESS
     │                   │                         │
 insert key là      request hash giống?        409 Conflict
 IN_PROGRESS            │        │             (retry sau)
 (phải atomic!)       có       không
     │                  │        │
 thực thi op     trả lại response  422 — key bị dùng lại
     │           đã lưu            với payload khác
 lưu response,
 đánh dấu COMPLETED
     │
 trả response
```

Các nguyên tắc chính:

1. **Việc "giành" key phải atomic.** Hai retry chạy đồng thời không được cùng
   thấy "không có". Dùng `INSERT ... ON CONFLICT DO NOTHING`, `UNIQUE`
   constraint, hoặc Redis `SET key val NX`.
2. **Lưu fingerprint của request** (hash của method + path + body). Nếu cùng
   key mà payload khác → bug phía client → reject.
3. **Lưu response** (status + body) và trả lại khi có retry.
4. **Cho key hết hạn** sau một khoảng thời gian (Stripe ghi rằng key có thể bị
   xoá sau ít nhất 24 giờ).
5. Tốt nhất là **business write và việc "đánh dấu completed" nằm trong cùng một
   database transaction**, để không bao giờ có tình trạng "charge đã tạo nhưng
   key vẫn in-progress".

### 4.3 Nỗ lực chuẩn hoá

Nhóm IETF HTTPAPI có một draft *"The Idempotency-Key HTTP Header Field"*
(`draft-ietf-httpapi-idempotency-key-header`). Tại thời điểm viết, nó vẫn là
Internet-Draft, chưa phải RFC. Draft đề xuất:

- `400 Bad Request` khi bắt buộc có key mà client không gửi
- `409 Conflict` khi request cùng key vẫn đang được xử lý
- `422 Unprocessable Content` khi key bị dùng lại với payload khác

Stripe, Adyen, PayPal... đã dùng header kiểu này từ lâu (tên có thể khác, ví dụ
PayPal dùng `PayPal-Request-Id`).

## 5. Các khái niệm cốt lõi

- **Natural idempotency** — operation tự nó đã idempotent: ghi giá trị tuyệt
  đối (`SET x = 5`), upsert với key xác định, xoá theo ID.
- **Artificial idempotency** — operation không idempotent, nên phải thêm state
  để dedup (bảng idempotency key, bảng processed-message-ID).
- **Phạm vi dedup (scope)** — theo user? theo endpoint? toàn cục? Stripe scope
  key theo account. Làm sai thì key của hai user có thể đụng nhau.
- **Cửa sổ dedup (window)** — nhớ key bao lâu. Retry sau window sẽ bị coi là
  request mới.
- **Recovery point** — với operation nhiều bước (trừ thẻ → tạo order → gửi
  email), ghi lại bước nào đã xong để retry *tiếp tục* chứ không làm lại từ
  đầu. Đây là ý tưởng "atomic phases" nổi tiếng trong bài viết của Brandur Leach
  về API kiểu Stripe.
- **Deterministic ID** — sinh ID của resource từ key/event (ví dụ
  `order_id = hash(event_id)`), để insert trùng sẽ đụng primary key thay vì tạo
  row thứ hai.

## 6. Ví dụ thực tế

### 6.1 Bảng idempotency trên PostgreSQL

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

### 6.2 Handler (TypeScript / node-postgres, rút gọn)

```ts
async function createPayment(req, res) {
  const key = req.header("Idempotency-Key");
  if (!key) return res.status(400).json({ error: "Idempotency-Key required" });

  const hash = sha256(JSON.stringify(req.body));
  const client = await pool.connect();
  try {
    await client.query("BEGIN");

    // 1. Giành key một cách atomic
    const claim = await client.query(
      `INSERT INTO idempotency_keys (user_id, key, request_hash, status)
       VALUES ($1, $2, $3, 'in_progress')
       ON CONFLICT (user_id, key) DO NOTHING
       RETURNING key`,
      [req.user.id, key, hash],
    );

    if (claim.rowCount === 0) {
      // 2. Key đã tồn tại → kiểm tra
      await client.query("ROLLBACK");
      const { rows: [row] } = await pool.query(
        `SELECT * FROM idempotency_keys WHERE user_id = $1 AND key = $2`,
        [req.user.id, key],
      );
      if (row.request_hash !== hash) return res.status(422).json({ error: "key reused" });
      if (row.status === "in_progress") return res.status(409).json({ error: "in progress" });
      return res.status(row.response_code).json(row.response_body); // trả lại kết quả cũ
    }

    // 3. Business write trong CÙNG transaction
    const { rows: [payment] } = await client.query(
      `INSERT INTO payments (user_id, amount) VALUES ($1, $2) RETURNING *`,
      [req.user.id, req.body.amount],
    );

    // 4. Lưu response và commit cùng lúc
    await client.query(
      `UPDATE idempotency_keys
         SET status = 'completed', response_code = 201, response_body = $3
       WHERE user_id = $1 AND key = $2`,
      [req.user.id, key, payment],
    );
    await client.query("COMMIT");
    return res.status(201).json(payment);
  } catch (e) {
    await client.query("ROLLBACK"); // việc giành key cũng bị rollback → client retry được
    throw e;
  } finally {
    client.release();
  }
}
```

Vì việc giành key và business write nằm chung một transaction, crash giữa chừng
sẽ rollback cả hai — trong trường hợp đơn giản này sẽ không có row
`in_progress` bị kẹt. (Nhưng khi đã gọi một service *bên ngoài* — cổng thanh
toán, email provider — thì không rollback được nữa, lúc đó cần recovery point.)

### 6.3 Message consumer idempotent

```sql
CREATE TABLE processed_messages (message_id TEXT PRIMARY KEY);
```

```ts
await db.tx(async (t) => {
  const r = await t.query(
    `INSERT INTO processed_messages (message_id) VALUES ($1)
     ON CONFLICT DO NOTHING`, [msg.id]);
  if (r.rowCount === 0) return;          // trùng → bỏ qua
  await t.query(`UPDATE accounts SET balance = balance + $1 WHERE id = $2`,
                [msg.amount, msg.accountId]);
});
// chỉ ack / commit offset SAU KHI transaction đã commit
```

### 6.4 Biến update không idempotent thành idempotent

```sql
-- ❌ Không idempotent
UPDATE accounts SET balance = balance - 50 WHERE id = 1;

-- ✅ Idempotent nhờ ledger với transfer ID duy nhất
INSERT INTO ledger (transfer_id, account_id, delta)
VALUES ('tr_abc', 1, -50)
ON CONFLICT (transfer_id) DO NOTHING;
-- balance = SUM(delta) trên ledger
```

## 7. Ứng dụng thực tế trong backend

- **Stripe API** — header `Idempotency-Key` cho POST. Stripe lưu status và body
  của response đầu tiên ứng với key (kể cả lỗi 500) và trả lại y hệt; dùng lại
  key với tham số khác sẽ bị báo lỗi.
- **AWS API** — nhiều API nhận `ClientToken` (ví dụ EC2 `RunInstances`) để
  retry không tạo thêm instance.
- **Kafka idempotent producer** — `enable.idempotence=true` (mặc định từ Kafka
  3.0): broker theo dõi producer ID + sequence number theo từng partition và
  bỏ các batch trùng do producer retry. Cơ chế này chỉ dedup chặng *producer →
  broker*; consumer của bạn vẫn phải tự idempotent.
- **Webhook handler** — lưu event ID của provider; đã thấy rồi thì bỏ qua.
- **Kubernetes** — `kubectl apply` là declarative: "làm cho state giống thế
  này", nên idempotent sẵn.
- **Infrastructure as code** — Terraform/Ansible được thiết kế quanh các
  operation "desired state" idempotent.

## 8. So sánh với các khái niệm liên quan

| Khái niệm                   | Ý nghĩa                                               | Liên hệ                                                  |
|-----------------------------|-------------------------------------------------------|----------------------------------------------------------|
| Method **safe**             | Không thay đổi state server (GET)                     | Mọi method safe đều idempotent; chiều ngược lại thì không |
| **Idempotent**              | Gọi N lần = gọi 1 lần về mặt tác động                 | —                                                        |
| **At-least-once delivery**  | Message có thể được giao nhiều lần                    | Đòi hỏi consumer idempotent                              |
| **Exactly-once processing** | Tác động xảy ra đúng một lần                          | Thực tế = at-least-once + idempotency (hoặc transaction) |
| **Deduplication**           | Phát hiện & bỏ message lặp                            | Một *kỹ thuật* để đạt idempotency                        |
| **Optimistic locking**      | Từ chối write dựa trên version cũ (`If-Match`)        | Chống lost update; cũng làm conditional write retry an toàn |
| **Retry**                   | Gửi lại sau khi lỗi                                   | Chỉ an toàn khi operation idempotent                     |

## 9. Hiểu lầm thường gặp

- **"POST không bao giờ idempotent được."** — POST *mặc định* không idempotent;
  có idempotency key thì được.
- **"Idempotent nghĩa là response giống nhau."** — Không, là *state* giống
  nhau. `DELETE` → `204` rồi `404` vẫn ổn.
- **"Check rồi insert là đủ."** — `SELECT` key → nếu không có thì `INSERT` là
  race condition. Hai retry đồng thời đều qua được bước check. Phải dùng unique
  constraint hoặc `SET NX` atomic.
- **"Kafka exactly-once nghĩa là consumer của tôi idempotent."** — Kafka EOS
  chỉ bao Kafka-to-Kafka (read-process-write với transaction). Khi ghi ra DB
  ngoài hoặc gọi API, bạn phải tự lo idempotency.
- **"Lưu key ở Redis, ghi data ở Postgres — xong."** — Đó là hai hệ thống không
  chung transaction. Crash ở giữa là lệch nhau. Nên giữ key trong cùng DB với
  business data khi có thể.
- **"Server tự sinh idempotency key."** — Vô dụng: mỗi lần retry lại ra key mới.
  **Client** phải sinh key một lần và dùng lại khi retry.

## 10. Góc nhìn backend

Khi thiết kế bất kỳ write endpoint hay consumer nào, hãy hỏi:

1. **Cái này có bị retry không?** (Bởi client, LB, mesh, queue, cron chạy
   lại?) Gần như luôn là có.
2. **Nó có idempotent sẵn không?** Ưu tiên thiết kế idempotent tự nhiên: `PUT`
   với ID do client chọn, upsert, giá trị tuyệt đối, ledger với ID duy nhất.
3. **Nếu không, state dedup nằm ở đâu, và có được cập nhật atomic cùng
   business data không?**
4. **Scope và TTL của key là gì?**
5. **Side effect bên ngoài thì sao** (payment gateway, email)? Truyền
   idempotency key *xuống downstream* (đa số payment provider đều nhận), và ghi
   lại tiến độ để retry thì tiếp tục được.
6. **Chỉ ack/commit message sau khi tác động đã được ghi bền vững.**

Mẹo rẻ: một `UNIQUE` constraint trên business key tự nhiên (ví dụ
`(merchant_id, external_order_id)`) chặn được rất nhiều loại trùng lặp mà gần
như không tốn gì.

## 11. Tóm tắt / mental model

```
     network không đáng tin
            │
            ▼
   client BẮT BUỘC retry ──▶ trùng lặp là không tránh được
            │
            ▼
   làm operation thành idempotent
   ├── tự nhiên   (PUT, upsert, SET, delete theo id, deterministic ID)
   └── nhân tạo   (idempotency key / bảng processed-ID,
                   giành atomic, chung transaction với write)
            │
            ▼
   at-least-once delivery + idempotency ≈ tác động exactly-once
```

1. **Không phân biệt được "fail" với "mất response" — nên retry là bắt buộc,
   và trùng lặp là chắc chắn xảy ra.**
2. **Idempotency = cùng state cuối, không phải cùng response.**
3. **Dedup phải atomic và nằm cạnh dữ liệu mà nó bảo vệ.**

**Khi nào dùng:** mọi write có thể bị retry — thanh toán, order, webhook, queue
consumer, job runner.
**Khi nào không cần:** read thuần (đã safe sẵn), hoặc write vốn đã idempotent
theo thiết kế.

## 12. Bài tập thực hành

Mục tiêu: tận mắt thấy một lần retry của client biến thành charge hai lần,
hiểu vì sao "check rồi mới insert" không cứu được, rồi sửa theo hai cách và
xử lý các edge case (duplicate đồng thời, dùng lại key, replay response).
Thời gian: khoảng 1–2 giờ.

### Setup

Cần Docker và Node.js 18+ (client dùng `fetch` có sẵn).

```bash
# host port 5433 để không đụng PostgreSQL local đang chạy ở 5432
docker run --name idem-lab -e POSTGRES_PASSWORD=postgres -p 5433:5432 -d postgres:17

mkdir idem-lab && cd idem-lab && npm init -y && npm i pg
```

`schema.sql` (load bằng `docker exec -i idem-lab psql -U postgres < schema.sql`):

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

`server.js`: một payments API nhỏ xíu. `SLOW_MS` (mặc định 1500) giả lập
card network chậm, để client bỏ cuộc trước khi server kịp trả lời.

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

`client.js`: mode `retry` hành xử giống một SDK (timeout 1 s, tối đa 3 lần
thử, **cùng một key** cho mọi lần). Mode `burst` bắn N request giống hệt nhau
cùng lúc, giống user double-click. Biến môi trường `KEY` và `AMOUNT` dùng để
ghi đè giá trị mặc định.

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

Mở sẵn một phiên psql để xem state: `docker exec -it idem-lab psql -U postgres`.
Reset giữa các bài bằng `TRUNCATE payments, idempotency_keys;`.

### Bài 1 — Quan sát: retry biến thành charge hai lần (dễ)

Chạy `node server.js` ở một terminal, rồi chạy `node client.js retry v1`.
Sau đó chạy `SELECT count(*) FROM payments;`.

Tiếp theo, restart server bằng `SLOW_MS=0 node server.js`, truncate, rồi chạy
lại client.

<details><summary>Kết quả mong đợi</summary>

- Với server chậm: `attempt 1: TimeoutError`, `attempt 2: TimeoutError`, `attempt 3: TimeoutError`, `gave up`. Count là **3**. User được báo thanh toán thất bại, nhưng thực tế bị trừ tiền ba lần.
- Với `SLOW_MS=0`: `attempt 1: 201 {...}` và count là 1.
- Đây chính là sơ đồ ở mục 2: client không phân biệt được "fail" với "mất response". Một cái timeout không cho bạn biết tác động đã xảy ra hay chưa.

</details>

### Bài 2 — Quan sát viên gạch nền: `ON CONFLICT DO NOTHING` (dễ)

Trong psql, chạy câu này hai lần:

```sql
INSERT INTO idempotency_keys (user_id, key, request_hash, status)
VALUES (1, 'demo', 'h', 'in_progress')
ON CONFLICT (user_id, key) DO NOTHING;
```

Giờ mở thêm một phiên psql thứ hai (T2) và cho hai lệnh insert một key mới
đua nhau:

| Bước | T1                                               | T2                                  |
|------|--------------------------------------------------|-------------------------------------|
| 1    | `BEGIN;` + cùng câu `INSERT` đó với key `'race'` |                                     |
| 2    |                                                  | cùng câu `INSERT` đó với key `'race'` |
| 3    | `COMMIT;`                                        |                                     |

Làm lại với key `'race2'` và `ROLLBACK;` ở bước 3.

<details><summary>Kết quả mong đợi</summary>

- Lần đầu in `INSERT 0 1`, lần hai in `INSERT 0 0`. Không có lỗi, chỉ là 0 row: đây chính là `rowCount === 0` mà mục 6.2 kiểm tra.
- Bước 2: T2 **bị block**. PostgreSQL chưa thể biết có conflict hay không cho đến khi row chưa commit của T1 được commit hoặc rollback.
- Sau `COMMIT`: T2 in `INSERT 0 0`. Sau `ROLLBACK`: T2 in `INSERT 0 1`, tức là T2 giờ sở hữu key.
- Dù timing thế nào, đúng một phiên thắng. Đó là thứ làm cho việc giành key trở nên atomic (quy tắc 1 ở mục 4.2).

</details>

### Bài 3 — Làm hỏng nó: "check rồi mới insert" (trung bình)

Với `SLOW_MS=1500`, chạy `node client.js retry v2`, rồi
`node client.js burst v2 2`. Đếm payments sau mỗi lần và để ý log của server.

<details><summary>Kết quả mong đợi</summary>

- `retry`: hai lần timeout, rồi `attempt 3: 200 {...}`. Client tưởng mọi thứ ổn, nhưng có **2** payment, và server log ra `duplicate key value violates unique constraint "idempotency_keys_pkey"`.
- `burst`: một `201` và một `500` với cùng lỗi duplicate key. Lại **2** payment.
- Lý do: attempt 2 chạy `SELECT` trong lúc attempt 1 vẫn đang sleep, nên key chưa có. Cả hai đều insert payment. Primary key chỉ chặn được lần insert **key** thứ hai, khi payment đã được ghi bởi một statement autocommit riêng. Đây là hai lỗi trong mục 9: check-then-insert là race condition, và key không nằm chung transaction với tác động.

</details>

### Bài 4 — Sửa theo hai cách (trung bình)

**4a.** Viết `v3` theo mục 6.2: một transaction giành key bằng
`INSERT ... ON CONFLICT DO NOTHING`, insert payment, sleep `SLOW_MS` (bên
trong transaction), lưu response rồi commit. Khi conflict thì trả 422 nếu
payload khác, 409 nếu đang `in_progress`, còn lại thì replay response đã lưu.
Đăng ký nó vào `routes`, rồi chạy `node client.js retry v3` và
`node client.js burst v3 10`.

**4b.** Viết `v4` không cần bảng key: chạy
`CREATE UNIQUE INDEX ON payments (user_id, idempotency_key);`, rồi
`INSERT ... ON CONFLICT (user_id, idempotency_key) DO NOTHING RETURNING *`,
và nếu không có row nào trả về thì `SELECT` payment đã có.

Kiểm tra cho cả hai: mỗi key chỉ có một payment, và mọi response đều có cùng `id`.

<details><summary>Lời giải</summary>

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

Bạn sẽ thấy:

- `retry v3`: `attempt 1: TimeoutError`, rồi `attempt 2: 201` với **cùng** payment đó. Attempt 2 không fail ngay: lệnh giành key của nó bị block bởi row key chưa commit của attempt 1 (Bài 2), và trả về ngay khi attempt 1 commit. Một payment.
- `burst v3 10`: mười cái `201` cùng một `id`, tổng cộng khoảng 1.5 s, một payment. Chín request đã chờ ở bước giành key rồi replay.
- Body được replay có thứ tự key khác (`{"id":..,"amount":..,"user_id":..}`), vì `jsonb` không giữ thứ tự key. Cùng dữ liệu, khác byte, đó là lý do mục 1 nói idempotency là về state chứ không phải response giống hệt.
- `v4`: cũng một payment mỗi key. Một burst có thể để lại khoảng trống trong `payments.id`, vì giá trị sequence đã bị một insert conflict lấy thì không được trả lại.

| | v3 (bảng key) | v4 (cột unique trên business row) |
|---|---|---|
| Số round trip | 5–6 | 1–2 |
| Phát hiện key bị dùng lại với payload khác | có (422) | không |
| Replay đúng response đã lưu (kể cả lỗi) | có | không, nó đọc lại state hiện tại |
| Dùng được khi tác động không chỉ là một row | có | không |

v4 là "mẹo rẻ" ở mục 10. v3 là thứ một public API như Stripe cần.

</details>

### Bài 5 — Edge case (trung bình)

**5a. Cùng key, khác payload.** Chạy `KEY=abc node client.js retry v3`
hai lần, rồi `KEY=abc AMOUNT=9999 node client.js retry v3`. Làm tương tự với
`v4`, dùng `KEY=def`.

**5b. Khi nào thì có 409?** Bạn chưa thấy nó lần nào ở Bài 4. Hãy làm cho nó
xảy ra. Hash của body mặc định là:

```bash
echo -n '{"amount":5000,"currency":"usd"}' | shasum -a 256
# a83fe2ed3e1061e675a6c7853233413cadf2d1e71a9aaeb92797f4850fe18060
```

Trong psql, `BEGIN;` rồi insert một row `in_progress` cho user 1, key `stuck`,
với hash đó. Sau đó chạy `KEY=stuck node client.js burst v3 1`, và vài giây
sau thì `COMMIT;` trong psql. Xóa row đi rồi làm lại với `ROLLBACK;`.

<details><summary>Kết quả mong đợi</summary>

- 5a: `v3` trả về payment đầu tiên ở lần chạy thứ hai (lần này không timeout, vì key đã completed) và `422 {"error":"key reused with a different payload"}` ở lần thứ ba. `v4` trả `200` với payment **cũ 5000** cho request 9999, nên bug của client bị lọt qua mà không ai biết.
- 5b: trước hết, vì sao bạn chưa từng thấy 409: `SELECT status FROM idempotency_keys;` chỉ có `completed`. v3 insert và update `in_progress` trong cùng một transaction, nên bên ngoài không ai thấy được trạng thái đó. Trong thí nghiệm, request bị treo cho đến khi psql kết thúc transaction. Sau `COMMIT` nó nhận `409 {"error":"request in progress"}`. Sau `ROLLBACK` nó tự giành được key và nhận `201`.
- Vậy với thiết kế của v3, 409 chỉ xảy ra khi một row `in_progress` được **commit** riêng. Điều đó xảy ra trong thiết kế nhiều phase (mục 5, "recovery point"), khi bạn buộc phải commit trước khi gọi một API bên ngoài không rollback được.

</details>

### Bài 6 — Nâng cao: consumer at-least-once (khó)

Không cần broker thật. `consumer.js` tự giả lập một broker: message nằm ở đầu
queue cho đến khi được ack, và process "crash" một lần sau khi xử lý `evt_1`
nhưng trước khi ack.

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

1. Chạy `node consumer.js`. Balance là bao nhiêu?
2. Implement `handleDedup` (mục 6.3) rồi chạy `node consumer.js dedup`.
3. Nếu chuyển `queue.shift()` (lệnh ack) lên *trước* handler thì sao?

<details><summary>Lời giải</summary>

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

1. `{ balance: 250, expected: 150 }`. `evt_1` bị áp dụng hai lần.
2. `duplicate evt_1, skipping` và `{ balance: 150, expected: 150 }`.
3. Ack trước biến consumer thành at-most-once: crash giữa lúc ack và lúc commit là mất message vĩnh viễn. Thứ tự an toàn là: xử lý và ghi lại ID trong một transaction, commit, *rồi mới* ack (mục 10, ý 6).

</details>

### Tự kiểm tra hiểu biết

1. Trong v3, vì sao việc giành key và insert payment phải nằm chung một transaction? Nếu commit việc giành key trước và server crash trước khi insert payment thì hỏng chỗ nào?
2. Một client sinh `crypto.randomUUID()` *bên trong* vòng retry thay vì sinh một lần. Với v3 thì chuyện gì xảy ra?
3. Server hash `JSON.stringify(req.body)`. Một client retry với cùng các field nhưng thứ tự khác. Nó nhận được gì, và bạn sửa thế nào?
4. Bạn xóa key sau 24 giờ. Một client retry payment sau 30 giờ với cùng key. Chuyện gì xảy ra, và bạn chọn window thế nào?
5. Một retry tới khi request đầu vẫn đang chạy. Cho nó chờ (như v3 ở Bài 4) hay trả 409 ngay thì tốt hơn? Mỗi cách tốn gì?
6. Khi nào bạn *không* cần xây bảng idempotency key?

<details><summary>Đáp án</summary>

1. Chung transaction thì chúng commit hoặc rollback như một khối: hoặc có cả key lẫn payment, hoặc không có gì. Nếu việc giành key commit riêng rồi server crash, key bị kẹt ở `in_progress` mà không có payment. Mọi retry sẽ nhận 409 mãi mãi, trừ khi bạn thêm logic recovery phân biệt được "vẫn đang chạy" với "đã chết".
2. Mỗi lần thử có một key mới, nên server coi đó là các payment độc lập. Bạn quay lại đúng cảnh charge hai lần ở Bài 1. Key phải đại diện cho *operation logic*, nên nó được sinh một lần và dùng lại cho mọi lần retry (mục 9).
3. Hash khác nhau, nên nó nhận 422, dù request mang cùng ý nghĩa. Hãy hash một dạng chuẩn hóa: sort key, hoặc chỉ hash những field quan trọng (`amount`, `currency`, ...).
4. Key đã mất, nên request được coi là mới và khách bị trừ tiền lần nữa. Window phải dài hơn khoảng thời gian lâu nhất mà client còn có thể retry. Stripe ghi rằng key có thể bị xóa sau ít nhất 24 giờ, nên client phải ngừng retry từ trước mốc đó khá lâu.
5. Chờ thì giữ một DB connection và một transaction mở suốt thời gian request đầu chạy: ổn nếu chỉ vài millisecond, nguy hiểm nếu vài giây khi tải cao. Trả 409 thì giải phóng tài nguyên ngay nhưng đẩy logic retry về phía client. Bản draft chuẩn (mục 4.3) dùng 409 cho trường hợp này.
6. Khi operation vốn đã idempotent tự nhiên: `PUT` với ID do client chọn, upsert, `SET` giá trị tuyệt đối, delete theo ID. Hoặc khi một unique constraint trên business key (v4, hay `(merchant_id, external_order_id)`) đã chặn được duplicate và bạn không cần kiểm tra payload hay replay response. Read thì không bao giờ cần.

</details>

## Tài liệu tham khảo

- RFC 9110 §9.2.2 Idempotent Methods: https://www.rfc-editor.org/rfc/rfc9110#section-9.2.2
- IETF draft — The Idempotency-Key HTTP Header Field: https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/
- Stripe — Idempotent requests: https://docs.stripe.com/api/idempotent_requests
- Brandur Leach — Implementing Stripe-like Idempotency Keys in Postgres: https://brandur.org/idempotency-keys
- Kafka producer config `enable.idempotence`: https://kafka.apache.org/documentation/#producerconfigs_enable.idempotence
- AWS — Ensuring idempotency (EC2): https://docs.aws.amazon.com/ec2/latest/devguide/ec2-api-idempotency.html
