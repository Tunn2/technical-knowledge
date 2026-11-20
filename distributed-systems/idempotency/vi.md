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

## Tài liệu tham khảo

- RFC 9110 §9.2.2 Idempotent Methods: https://www.rfc-editor.org/rfc/rfc9110#section-9.2.2
- IETF draft — The Idempotency-Key HTTP Header Field: https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/
- Stripe — Idempotent requests: https://docs.stripe.com/api/idempotent_requests
- Brandur Leach — Implementing Stripe-like Idempotency Keys in Postgres: https://brandur.org/idempotency-keys
- Kafka producer config `enable.idempotence`: https://kafka.apache.org/documentation/#producerconfigs_enable.idempotence
- AWS — Ensuring idempotency (EC2): https://docs.aws.amazon.com/ec2/latest/devguide/ec2-api-idempotency.html
