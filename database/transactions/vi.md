# Database Transactions & ACID

> **Mental model một dòng:** Transaction gom nhiều thao tác đọc/ghi thành một
> đơn vị **hoặc xảy ra trọn vẹn, hoặc coi như chưa từng xảy ra**, và được cô
> lập với các transaction chạy song song ở mức độ bạn chọn (*isolation
> level*). Atomicity thì dễ; isolation mới là chỗ bug thật sự nằm.

Chủ đề liên quan:
[Indexes](../indexes/vi.md) (MVCC visibility check, locking read dựa trên index) ·
[Connection Pooling](../connection-pooling/vi.md) (một transaction chiếm trọn một connection) ·
[Idempotency](../../distributed-systems/idempotency/vi.md) (transaction không vượt qua network; retry cần idempotency) ·
MVCC (`../mvcc/`, dự kiến) ·
Outbox pattern (`../../distributed-systems/outbox-pattern/`, dự kiến)

---

## 1. Transaction là gì?

**Database transaction** là một chuỗi thao tác được thực thi như một đơn vị
logic duy nhất:

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;  -- Alice
UPDATE accounts SET balance = balance + 100 WHERE id = 2;  -- Bob
COMMIT;
```

Hoặc cả hai update đều được lưu (`COMMIT`), hoặc không cái nào được lưu
(`ROLLBACK`, lỗi, hay crash trước khi commit). Không ai — dù là query khác
hay một lần crash — có thể thấy trạng thái "tiền đã rời Alice nhưng chưa tới
Bob".

Các đảm bảo này được gói gọn trong **ACID**:

| Chữ | Thuộc tính   | Nghĩa dễ hiểu                                                            |
|-----|--------------|--------------------------------------------------------------------------|
| A   | Atomicity    | Tất cả hoặc không gì cả. Lỗi giữa chừng → hoàn tác toàn bộ.              |
| C   | Consistency  | Constraint (FK, UNIQUE, CHECK) luôn đúng trước và sau transaction.       |
| I   | Isolation    | Transaction song song không thấy phần làm dở của nhau (mức độ cấu hình được). |
| D   | Durability   | Khi `COMMIT` trả về, dữ liệu vẫn còn dù crash hay mất điện.              |

## 2. Tại sao nó tồn tại?

Hệ thống thật luôn gặp hai vấn đề:

1. **Lỗi giữa chừng.** Process crash, mất mạng, constraint fail ở statement
   thứ 3/5. Không có transaction thì bạn sẽ có dữ liệu ghi dở và phải tự dọn.
2. **Concurrency.** Hàng trăm request cùng chạm vào một row. Không có
   isolation, hai request có thể cùng đọc một giá trị, cùng tính giá trị mới,
   và một bên âm thầm ghi đè bên kia.

Transaction chuyển cả hai vấn đề từ code ứng dụng xuống database — nơi có sẵn
log, lock và cơ chế recovery để giải quyết đúng.

## 3. Nó giải quyết vấn đề gì?

| Không có transaction                                   | Có transaction                                        |
|--------------------------------------------------------|-------------------------------------------------------|
| Crash sau khi trừ tiền, trước khi cộng → mất tiền      | Crash trước COMMIT → recovery rollback                |
| Đã insert `orders`, insert `order_items` lỗi           | Cả hai cùng bị rollback                               |
| Request khác đọc được trạng thái ghi dở                | Người khác vẫn thấy trạng thái cũ tới khi COMMIT      |
| Hai request cùng trừ stock → mất một lần trừ           | Lock / isolation bắt một bên phải chờ hoặc fail       |
| "Restart xong dữ liệu còn không?"                      | COMMIT đã trả về → còn (với cấu hình durability mặc định) |

## 4. Nó hoạt động như thế nào?

### 4.1 Mental model đơn giản

Bạn làm việc trên một bản nháp riêng. `COMMIT` publish bản nháp một lần duy
nhất. `ROLLBACK` vứt bản nháp đi. Trong lúc bạn sửa, người khác vẫn thấy
phiên bản đã publish gần nhất.

```
   Tx A (của bạn)                       Tx B (người khác)
   ──────────────                       ─────────────────
   BEGIN
   UPDATE balance 500 → 400   (nháp)
                                         SELECT balance  → 500  (thấy bản đã publish)
   COMMIT                     (publish)
                                         SELECT balance  → 400
```

### 4.2 Cơ chế thực tế

**Atomicity + durability → write-ahead log (WAL).**
Trước khi sửa data page, database ghi mô tả thay đổi vào một log tuần tự.
Khi `COMMIT`, nó ghi commit record và **flush (fsync) log xuống disk** — đó
chính là thời điểm transaction trở nên durable. Bản thân data page có thể
được ghi xuống sau.

```
  UPDATE ...  ──►  WAL buffer:  [Tx42 update page 17 ...]
  UPDATE ...  ──►  WAL buffer:  [Tx42 update page 93 ...]
  COMMIT      ──►  WAL buffer:  [Tx42 COMMIT]  ──fsync──►  disk   ✅ trả về client
                                                     (data page được flush sau, lúc checkpoint)

  Crash & restart:
    replay WAL → Tx42 có COMMIT record  → áp dụng thay đổi
                 Tx43 không có COMMIT   → coi như chưa từng xảy ra
```

- PostgreSQL: WAL; row version chưa commit đơn giản là không bao giờ visible
  (transaction bị đánh dấu aborted trong commit log).
- MySQL InnoDB: **redo log** (replay thay đổi đã commit) + **undo log**
  (rollback thay đổi chưa commit, đồng thời cung cấp version cũ cho việc đọc).

**Isolation → MVCC + lock.**
Phần lớn database hiện đại dùng **MVCC (multi-version concurrency
control)**: update tạo ra *version mới* của row thay vì ghi đè tại chỗ. Mỗi
transaction đọc từ một **snapshot** — tập các version đã commit tính tới một
thời điểm — nên reader không chặn writer và writer không chặn reader.

```
 row id=1:   v1 balance=500 (tạo bởi Tx10, đã commit)
             v2 balance=400 (tạo bởi Tx42, chưa commit)

 Tx50 đọc id=1 → snapshot cho biết Tx42 chưa commit → thấy v1 (500)
```

Writer vẫn xung đột với writer: hai transaction cùng update một row sẽ lấy
**row lock**; bên thứ hai phải chờ bên thứ nhất commit hoặc rollback.

**Consistency** một phần do database (constraint được kiểm tra; vi phạm →
lỗi → rollback), một phần là việc của *bạn*: database không thể biết "tổng
balance phải không đổi" nếu bạn không mã hoá quy tắc đó.

### 4.3 Từng bước: chuyển tiền trong PostgreSQL

1. `BEGIN` — server tạo transaction context (txid chỉ được cấp khi có lần
   ghi đầu tiên).
2. `UPDATE ... id = 1` — tìm row (qua index), lấy row lock, ghi row version
   mới + WAL record.
3. `UPDATE ... id = 2` — tương tự.
4. `COMMIT` — ghi commit record vào WAL, flush WAL xuống disk
   (`synchronous_commit = on` mặc định), đánh dấu txid đã commit, nhả row
   lock. Snapshot mới từ giờ sẽ thấy version mới.
5. Sau đó: `VACUUM` dọn các row version cũ không còn snapshot nào cần.

### 4.4 Autocommit (chi tiết implementation hay gây bất ngờ)

Nếu bạn không viết `BEGIN`, mỗi statement chạy trong **transaction riêng của
nó** (autocommit). Vì vậy một câu `UPDATE` đơn lẻ tự nó đã atomic — nhưng hai
statement tách rời thì *không* atomic với nhau.

## 5. Khái niệm cốt lõi

### 5.1 Các anomaly về isolation

SQL standard định nghĩa isolation level dựa trên các anomaly được phép xảy
ra:

| Anomaly              | Chuyện gì xảy ra                                                           |
|----------------------|----------------------------------------------------------------------------|
| Dirty read           | Đọc được dữ liệu **chưa commit** của transaction khác (có thể bị rollback). |
| Non-repeatable read  | Đọc một row hai lần trong cùng transaction, ra hai giá trị khác nhau.      |
| Phantom read         | Chạy cùng một `WHERE` hai lần, ra **tập row** khác nhau.                   |

Không có trong bảng của standard, nhưng lại là thứ hay "cắn" backend nhất:

| Anomaly       | Chuyện gì xảy ra                                                                                   |
|---------------|----------------------------------------------------------------------------------------------------|
| Lost update   | Hai transaction cùng đọc X, cùng ghi X+gì đó; một lần ghi bị đè mất mà không ai biết.             |
| Write skew    | Hai transaction đọc dữ liệu chồng lấn, mỗi bên ghi một row *khác nhau*, gộp lại thì phá quy tắc (vd: "phải có ít nhất một bác sĩ trực"). |

### 5.2 Isolation level

| Level              | Dirty read | Non-repeatable | Phantom (standard)  | Ghi chú                                 |
|--------------------|-----------|----------------|---------------------|-----------------------------------------|
| Read Uncommitted   | cho phép  | cho phép       | cho phép            | PostgreSQL xử lý như Read Committed     |
| Read Committed     | ✗         | cho phép       | cho phép            | **Mặc định của PostgreSQL**             |
| Repeatable Read    | ✗         | ✗              | standard cho phép   | **Mặc định của MySQL InnoDB**           |
| Serializable       | ✗         | ✗              | ✗                   | Kết quả tương đương *một* thứ tự chạy tuần tự nào đó |

Thực tế implementation (chỗ "standard" và "database của bạn" khác nhau):

- **PostgreSQL Read Committed**: mỗi *statement* lấy một snapshot mới. Hai
  câu `SELECT` trong cùng transaction có thể thấy dữ liệu khác nhau.
- **PostgreSQL Repeatable Read**: một snapshot cho cả transaction (snapshot
  isolation). Chặn luôn phantom. Nếu bạn update một row mà transaction khác
  đã sửa và commit, bạn nhận
  `ERROR: could not serialize access due to concurrent update` — phải retry.
  Write skew vẫn có thể xảy ra.
- **PostgreSQL Serializable**: Serializable Snapshot Isolation (SSI). Phát
  hiện pattern đọc/ghi nguy hiểm và abort một transaction với SQLSTATE
  `40001`. Chặn được write skew. **Bắt buộc phải retry khi gặp 40001.**
- **MySQL InnoDB Repeatable Read**: `SELECT` thường đọc từ snapshot, nhưng
  `UPDATE` / `SELECT ... FOR UPDATE` đọc row **mới nhất đã commit** và dùng
  next-key (gap) lock. Nó *không* abort khi có concurrent update như
  PostgreSQL, nên logic đọc-rồi-ghi vẫn có thể lost update nếu không dùng
  locking read.

### 5.3 Locking read

Khi bạn đọc một row *để* update nó, hãy nói cho database biết:

```sql
SELECT stock FROM products WHERE id = 7 FOR UPDATE;   -- khoá row tới khi COMMIT
```

Transaction khác muốn `FOR UPDATE` hoặc update row đó sẽ phải chờ. Biến thể:
`FOR SHARE` (người khác vẫn read-lock được), `NOWAIT` (báo lỗi thay vì chờ),
`SKIP LOCKED` (bỏ qua row đang bị khoá — nền tảng của job queue trên Postgres).

### 5.4 Deadlock

```
Tx A: khoá row 1 ...... muốn row 2 ──┐
Tx B: khoá row 2 ...... muốn row 1 ◄─┘   cả hai chờ nhau mãi mãi
```

Database phát hiện vòng chờ và abort một transaction (PostgreSQL: SQLSTATE
`40P01`; MySQL: error 1213). Cách xử lý: khoá row theo **thứ tự nhất quán**
(vd: id tăng dần), giữ transaction ngắn, và retry.

### 5.5 Savepoint

Rollback một phần bên trong transaction:

```sql
BEGIN;
INSERT INTO orders ...;
SAVEPOINT before_coupon;
UPDATE coupons SET used = true WHERE code = 'X';   -- lỗi
ROLLBACK TO SAVEPOINT before_coupon;               -- insert order vẫn giữ
COMMIT;
```

ORM thường hiện thực "nested transaction" bằng savepoint.

## 6. Ví dụ thực tế

### 6.1 Bug lost update (bug junior hay gặp nhất)

```js
// ❌ Read-modify-write trong code ứng dụng
const { rows } = await db.query('SELECT stock FROM products WHERE id = $1', [id]);
if (rows[0].stock < qty) throw new Error('out of stock');
await db.query('UPDATE products SET stock = $1 WHERE id = $2', [rows[0].stock - qty, id]);
```

```
Request A: SELECT stock → 10
Request B: SELECT stock → 10
Request A: UPDATE stock = 9
Request B: UPDATE stock = 9      ← lẽ ra là 8; mất một đơn hàng
```

Bọc đoạn này trong `BEGIN/COMMIT` ở Read Committed **không** sửa được bug.
Ba cách sửa thật sự:

```sql
-- Cách 1: atomic conditional update (tốt nhất khi dùng được — không thêm round trip)
UPDATE products SET stock = stock - $2
 WHERE id = $1 AND stock >= $2;
-- rowCount = 0 → hết hàng
```

Ở PostgreSQL Read Committed, nếu row đang bị transaction khác khoá, câu
`UPDATE` này chờ, rồi **kiểm tra lại WHERE trên version mới vừa commit** —
nên vẫn đúng khi chạy song song.

```sql
-- Cách 2: pessimistic lock
BEGIN;
SELECT stock FROM products WHERE id = $1 FOR UPDATE;   -- B chờ ở đây
-- kiểm tra trong app, rồi
UPDATE products SET stock = stock - $2 WHERE id = $1;
COMMIT;
```

```sql
-- Cách 3: optimistic lock với cột version
UPDATE products SET stock = $2, version = version + 1
 WHERE id = $1 AND version = $3;
-- rowCount = 0 → có người đã sửa; load lại và retry
```

### 6.2 Transaction với connection pool (Node.js `pg`)

```js
// ❌ SAI: pool.query() mỗi lần có thể dùng một connection khác.
await pool.query('BEGIN');
await pool.query('UPDATE accounts ...');   // có thể là connection khác!
await pool.query('COMMIT');

// ✅ ĐÚNG: checkout MỘT client, chạy toàn bộ transaction trên nó.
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
  client.release();   // quên dòng này là leak connection
}
```

Transaction sống trên **connection**, không phải trên code của bạn — xem
[Connection Pooling](../connection-pooling/vi.md).

### 6.3 Retry khi gặp serialization failure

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

Phải chạy lại cả transaction (từ `BEGIN`), không phải chỉ statement bị lỗi.

## 7. Ứng dụng thực tế trong backend

- **Tạo aggregate cùng lúc:** `orders` + `order_items` + `payments` trong một
  transaction.
- **Thay đổi số dư / tồn kho:** atomic conditional `UPDATE` hoặc
  `SELECT ... FOR UPDATE`.
- **Idempotency key:** insert key và row nghiệp vụ trong cùng transaction,
  để "đã lưu key" và "đã áp dụng thay đổi" không bao giờ lệch nhau (xem
  [Idempotency](../../distributed-systems/idempotency/vi.md)).
- **Outbox pattern:** ghi row nghiệp vụ *và* row event vào bảng `outbox`
  trong một transaction; một worker riêng publish lên Kafka/RabbitMQ. Giải
  quyết chuyện "DB đã commit nhưng message không được gửi".
- **Job queue trên Postgres:** `SELECT ... FOR UPDATE SKIP LOCKED LIMIT 10`
  bên trong transaction.
- **Migration:** PostgreSQL hỗ trợ transactional DDL (migration lỗi thì
  rollback sạch); DDL trên MySQL gây implicit commit.

## 8. So sánh với các khái niệm liên quan

| Khái niệm                     | Mối liên hệ                                                                     |
|-------------------------------|---------------------------------------------------------------------------------|
| Mutex / lock trong app        | Chỉ bảo vệ trong một process; lock của DB có hiệu lực với mọi instance app      |
| Distributed transaction (2PC) | Atomic qua nhiều database/service; chậm, dễ vỡ, hiếm dùng trong microservices   |
| Saga                          | Chuỗi local transaction + compensating action; eventual consistency             |
| Idempotency                   | Giúp retry an toàn *qua network*; transaction chỉ nằm trong một DB              |
| "Consistency" trong CAP       | Nghĩa là linearizability giữa các replica — **không phải** chữ C trong ACID     |
| Redis `MULTI/EXEC`            | Các lệnh chạy liền mạch không bị xen, nhưng không rollback khi một lệnh lỗi     |

## 9. Những hiểu lầm phổ biến

- **"Bọc code trong transaction là hết race condition."** Không đúng ở Read
  Committed. Logic đọc-rồi-ghi vẫn lost update; hãy dùng atomic update,
  `FOR UPDATE`, hoặc Serializable + retry.
- **"Serializable thì không bao giờ lỗi."** Nó nghĩa là database sẽ *abort*
  bạn thay vì để anomaly xảy ra. Bạn phải bắt `40001` và retry.
- **"C trong ACID = C trong CAP."** Hai khái niệm hoàn toàn khác nhau.
- **"Có thể gọi API Stripe bên trong transaction."** Database rollback được
  row của nó, nhưng không "thu hồi" được HTTP request hay email đã gửi. Side
  effect bên ngoài cần idempotency / outbox / saga.
- **"Lỗi trong transaction thì chỉ bỏ qua statement đó."** Ở PostgreSQL,
  sau bất kỳ lỗi nào transaction đã bị abort:
  `current transaction is aborted, commands ignored until end of transaction block`.
  Bạn phải `ROLLBACK` (hoặc rollback về savepoint).
- **"Transaction dài thì chỉ chậm thôi."** Nó giữ row lock (chặn người khác),
  chiếm một connection trong pool, và ở PostgreSQL còn cản `VACUUM` dọn row
  version cũ (table bloat).
- **"Repeatable Read của hai database giống nhau."** PostgreSQL và MySQL khác
  nhau đáng kể (xem 5.2).

## 10. Góc nhìn backend

Checklist thực tế:

1. **Biết isolation level mặc định** (Postgres: Read Committed, MySQL:
   Repeatable Read) và những gì nó *không* bảo vệ.
2. **Ưu tiên SQL atomic** (`SET x = x - 1 WHERE x >= 1`) thay vì
   read-modify-write trong code.
3. **Khi buộc phải đọc rồi ghi, dùng `FOR UPDATE`** hoặc optimistic version.
4. **Giữ transaction ngắn.** Không gọi network, không chờ user input, không
   `sleep` giữa `BEGIN ... COMMIT`.
5. **Một connection cho một transaction**; luôn `ROLLBACK` khi lỗi và release
   connection trong `finally`.
6. **Retry khi gặp `40001` / `40P01`**, chạy lại toàn bộ transaction.
7. **Khoá row theo thứ tự nhất quán** để tránh deadlock.
8. **Đừng nghĩ transaction của DB bao luôn hệ thống bên ngoài** — dùng
   outbox / idempotency.

## 11. Tóm tắt / mental model

```
Mental model đơn giản : bản nháp riêng → COMMIT publish tất cả một lần, ROLLBACK vứt bỏ;
                        người khác thấy phiên bản publish gần nhất.
Cơ chế thực tế        : WAL/redo log được flush khi COMMIT → atomicity + durability;
                        MVCC snapshot cho reader một góc nhìn nhất quán; row lock tuần tự hoá
                        writer; isolation level quyết định phạm vi snapshot và cách xử lý xung đột.
Chi tiết implementation: Postgres mặc định Read Committed (snapshot theo statement), RR = snapshot
                        isolation, abort khi concurrent update, Serializable = SSI (40001);
                        InnoDB mặc định RR với undo log, next-key lock, current-read khi UPDATE.
Specification         : SQL standard định nghĩa BEGIN/COMMIT/ROLLBACK, SAVEPOINT và bốn isolation
                        level dựa trên dirty / non-repeatable / phantom read.
```

Nhớ ba câu này:

1. **Atomicity có sẵn khi dùng `BEGIN/COMMIT`; isolation là trade-off bạn
   phải chọn và hiểu.**
2. **Đọc-rồi-ghi trong code là race condition, trừ khi bạn lock, dùng version,
   hoặc dùng `UPDATE` atomic.**
3. **Transaction sống trên một connection trong một database — mọi thứ bên
   ngoài (HTTP, queue, email) không được rollback.**

## Tài liệu tham khảo

- PostgreSQL — Transactions tutorial: https://www.postgresql.org/docs/current/tutorial-transactions.html
- PostgreSQL — Transaction isolation: https://www.postgresql.org/docs/current/transaction-iso.html
- PostgreSQL — Explicit locking: https://www.postgresql.org/docs/current/explicit-locking.html
- PostgreSQL — WAL: https://www.postgresql.org/docs/current/wal-intro.html
- MySQL — InnoDB transaction isolation levels: https://dev.mysql.com/doc/refman/8.0/en/innodb-transaction-isolation-levels.html
- MySQL — Consistent nonlocking reads: https://dev.mysql.com/doc/refman/8.0/en/innodb-consistent-read.html
- node-postgres — Transactions: https://node-postgres.com/features/transactions
- Martin Kleppmann, *Designing Data-Intensive Applications*, chương 7 "Transactions"
