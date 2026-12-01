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

## 12. Bài tập thực hành

Mục tiêu: tận mắt thấy atomicity và isolation, tự tái hiện bug lost update,
rồi sửa nó theo ba cách. Thời gian: khoảng 1–2 giờ.

### Setup

```bash
# dùng port 5433 trên máy để không đụng Postgres local đang chạy ở 5432
docker run --name tx-lab -e POSTGRES_PASSWORD=postgres -p 5433:5432 -d postgres:17

# mở hai terminal, mỗi cái một phiên psql — gọi là T1 và T2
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

### Bài 1 — Quan sát atomicity (dễ)

Ở T1, chuyển **150** từ Alice sang Bob, cộng tiền cho Bob *trước*:

```sql
BEGIN;
UPDATE accounts SET balance = balance + 150 WHERE id = 2;  -- Bob
UPDATE accounts SET balance = balance - 150 WHERE id = 1;  -- Alice
SELECT * FROM accounts;
COMMIT;
SELECT * FROM accounts;
```

Đoán trước khi chạy: statement nào lỗi, câu `SELECT` bên trong transaction
in ra gì, `COMMIT` in ra gì, và cuối cùng Bob còn bao nhiêu tiền?

<details><summary>Kết quả mong đợi</summary>

- Câu update Alice lỗi: `new row for relation "accounts" violates check constraint`.
- Câu `SELECT` lỗi với `current transaction is aborted, commands ignored until end of transaction block`.
- `COMMIT` in ra **`ROLLBACK`**, vì PostgreSQL không commit một transaction đã bị abort.
- Bob vẫn là 50. Khoản +150 của Bob bị rollback cùng với mọi thứ khác.

</details>

### Bài 2 — Quan sát isolation level (dễ)

Reset trước: `UPDATE accounts SET balance = 100 WHERE id = 1;`

**2a. Không có dirty read.**

| Bước | T1                                           | T2                                                   |
|------|----------------------------------------------|------------------------------------------------------|
| 1    |                                              | `BEGIN; UPDATE accounts SET balance = 999 WHERE id = 1;` |
| 2    | `SELECT balance FROM accounts WHERE id = 1;` |                                                      |
| 3    |                                              | `ROLLBACK;`                                          |

**2b. Read Committed cho phép non-repeatable read.**

| Bước | T1                                                  | T2                                                 |
|------|-----------------------------------------------------|----------------------------------------------------|
| 1    | `BEGIN;` `SELECT balance FROM accounts WHERE id = 1;` |                                                    |
| 2    |                                                     | `UPDATE accounts SET balance = 200 WHERE id = 1;`  |
| 3    | `SELECT balance FROM accounts WHERE id = 1;` `COMMIT;` |                                                  |

**2c.** Làm lại 2b, nhưng T1 bắt đầu bằng
`BEGIN ISOLATION LEVEL REPEATABLE READ;` và T2 đổi balance thành 300.

<details><summary>Kết quả mong đợi</summary>

- 2a: T1 thấy 100, không phải 999, vì thay đổi của T2 chưa commit.
- 2b: T1 thấy 100 rồi **200** trong cùng một transaction, vì mỗi statement lấy một snapshot mới.
- 2c: T1 thấy 200 cả hai lần. Snapshot được lấy ở **statement đầu tiên** (không phải lúc `BEGIN`) và giữ nguyên cho cả transaction. Sau khi T1 commit, một câu `SELECT` mới sẽ thấy 300.

</details>

### Bài 3 — Làm hỏng nó: tái hiện lost update (trung bình)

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

// ❌ read-modify-write ngây thơ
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

Chạy `node lost-update.js`. Bạn sẽ thấy `finalStock` **cao hơn nhiều** so với
`expected`, nghĩa là shop đã bán những món hàng mà không trừ kho. Nếu tình
cờ hai số khớp nhau, hãy tăng 50 lên 200.

Sau đó tự giải thích bằng lời của bạn timeline nào đã gây ra kết quả này.

### Bài 4 — "Thêm transaction là xong" (trung bình)

Sửa `buy()` để checkout một client, bọc đúng câu SELECT và UPDATE đó trong
`BEGIN` / `COMMIT`, và gọi `ROLLBACK` khi lỗi (dùng pattern ở 6.2). Chạy lại.

1. Đã hết bug chưa? Tại sao?
2. Đổi `BEGIN` thành `BEGIN ISOLATION LEVEL REPEATABLE READ` rồi chạy lại. Lúc này `failed` và `finalStock` cho thấy gì? Mã lỗi là gì?

<details><summary>Kết quả mong đợi</summary>

1. Chưa hết. Ở Read Committed, mọi request vẫn đọc ra 100 (hoặc một giá trị cũ khác) rồi ghi một con số tuyệt đối. Bản thân transaction không ngăn được hai request đọc cùng một giá trị.
2. Lúc này `finalStock === expected`, nhưng nhiều request fail với `could not serialize access due to concurrent update` (SQLSTATE `40001`). Tính đúng đắn đã chuyển thành lỗi, nên bạn cần vòng retry (xem 6.3).

</details>

### Bài 5 — Sửa theo ba cách (trung bình)

Viết `buyAtomic`, `buyForUpdate` và `buyOptimistic` (cách cuối dùng cột
`version` và retry khi `rowCount === 0`). Chạy từng cách với 50 người mua đồng
thời, rồi với 150 người.

Với mỗi cách, kiểm tra rằng:

- `finalStock === 100 - sold`
- với 150 người mua, `sold === 100` và stock không bao giờ xuống dưới 0

Sau đó so sánh: cách nào tốn ít round trip nhất, và cách nào bắt các request
khác phải chờ?

<details><summary>Lời giải</summary>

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
    if (r.rowCount === 1) return true;   // người khác thắng; đọc lại và retry
  }
}
```

- **Atomic**: 1 round trip, không cần logic ở app. Các update đồng thời vẫn xếp hàng chờ row lock, nhưng mỗi lock chỉ giữ trong thời gian một statement. Dùng cách này khi quy tắc gói gọn được trong `WHERE`.
- **FOR UPDATE**: 4–5 round trip, row lock bị giữ suốt transaction nên người mua khác phải chờ. Dùng khi cần chạy logic ở app giữa lúc đọc và lúc ghi.
- **Optimistic**: không ai phải chờ, nhưng khi tranh chấp mạnh trên một row "nóng" thì tốn rất nhiều lần retry vô ích. Phù hợp nhất khi xung đột hiếm, ví dụ hai người cùng sửa một tài liệu.

</details>

### Bài 6 — Deadlock (trung bình)

| Bước | T1                                                          | T2                                                          |
|------|-------------------------------------------------------------|-------------------------------------------------------------|
| 1    | `BEGIN; UPDATE accounts SET balance = balance - 1 WHERE id = 1;` |                                                        |
| 2    |                                                             | `BEGIN; UPDATE accounts SET balance = balance - 1 WHERE id = 2;` |
| 3    | `UPDATE accounts SET balance = balance + 1 WHERE id = 2;`   |                                                             |
| 4    |                                                             | `UPDATE accounts SET balance = balance + 1 WHERE id = 1;`   |

Chuyện gì xảy ra ở bước 3 và bước 4? Bạn sẽ sửa code của hàm
`transfer(from, to)` thế nào để chuyện này không bao giờ xảy ra?

<details><summary>Kết quả mong đợi</summary>

- Bước 3: T1 bị chặn, chờ lock của T2 trên row 2.
- Bước 4: sau khoảng 1 giây (`deadlock_timeout`), một phiên nhận `ERROR: deadlock detected` (SQLSTATE `40P01`) và transaction của nó bị abort. Phiên còn lại chạy tiếp.
- Cách sửa: luôn lock/update row theo một thứ tự nhất quán, ví dụ `ORDER BY id`, bất kể chiều chuyển tiền. Đồng thời retry khi gặp `40P01`.

</details>

### Bài 7 — Nâng cao: write skew (khó)

```sql
CREATE TABLE doctors (name text PRIMARY KEY, on_call bool NOT NULL);
INSERT INTO doctors VALUES ('alice', true), ('bob', true);
```

Quy tắc là phải luôn có ít nhất một bác sĩ trực. Mỗi bác sĩ chạy logic:
"nếu đang có hơn một người trực thì tôi được nghỉ."

| Bước | T1 (alice)                                                     | T2 (bob)                                                     |
|------|----------------------------------------------------------------|--------------------------------------------------------------|
| 1    | `BEGIN ISOLATION LEVEL REPEATABLE READ;` `SELECT count(*) FROM doctors WHERE on_call;` |                          |
| 2    |                                                                | `BEGIN` + `SELECT` giống hệt                                 |
| 3    | `UPDATE doctors SET on_call = false WHERE name = 'alice';`     |                                                              |
| 4    |                                                                | `UPDATE doctors SET on_call = false WHERE name = 'bob';`     |
| 5    | `COMMIT;`                                                      | `COMMIT;`                                                    |

1. Sau đó còn bao nhiêu bác sĩ trực? Vì sao Repeatable Read không chặn được?
2. Reset rồi làm lại với `SERIALIZABLE`. Chuyện gì xảy ra?
3. Tìm một cách sửa chạy đúng ngay cả ở Read Committed.

<details><summary>Kết quả mong đợi</summary>

1. Không còn ai. Mỗi transaction update một row **khác nhau**, nên không có xung đột write-write nào để phát hiện. Mỗi bên quyết định dựa trên một snapshot đã cũ. Đó chính là write skew.
2. Một transaction fail với `could not serialize access due to read/write dependencies among transactions` (SQLSTATE `40001`), ở câu `UPDATE` hoặc lúc `COMMIT`. Khi retry, câu kiểm tra sẽ thấy count = 1, nên bác sĩ đó tiếp tục trực.
3. Lock các row mà quyết định dựa vào: `SELECT ... FROM doctors WHERE on_call FOR UPDATE;`. Transaction thứ hai sẽ phải chờ, và vì query được đánh giá lại trên các row mới nhất đã commit, nó chỉ thấy 1 bác sĩ đang trực.

</details>

### Tự kiểm tra hiểu biết

1. Vì sao bọc `BEGIN`/`COMMIT` quanh read-modify-write không sửa được lost update ở Read Committed?
2. Hai request cùng chạy `UPDATE products SET stock = stock - 1 WHERE id = 1 AND stock >= 1` khi stock = 1. Mô tả từng bước PostgreSQL xử lý request thứ hai.
3. Code của bạn chạy `BEGIN`, gọi Stripe trừ tiền thẻ, rồi câu `INSERT INTO orders` lỗi và rollback. Hệ thống đang ở trạng thái nào? Bạn sẽ thiết kế lại ra sao?
4. Vì sao một transaction bị bỏ mở hàng giờ trong PostgreSQL có thể làm các table khác chậm đi?
5. Vì sao `await pool.query('BEGIN')` rồi gọi tiếp các `pool.query(...)` khác là bug?
6. Khi nào bạn *không* nên dùng `SERIALIZABLE` ở mọi nơi?

<details><summary>Đáp án</summary>

1. Read Committed chỉ đảm bảo bạn đọc dữ liệu đã commit. Nó không ngăn hai transaction cùng đọc một giá trị đã commit rồi cùng ghi một kết quả tuyệt đối dựa trên giá trị đó. Trong pattern này không có gì xung đột cả.
2. `UPDATE` thứ hai bị chặn bởi row lock. Khi cái thứ nhất commit, PostgreSQL đọc lại version **mới nhất** của row (stock = 0) và kiểm tra lại `WHERE`. Điều kiện không còn khớp nên `rowCount = 0`.
3. Khách đã bị trừ tiền nhưng không có order. Database không rollback được một HTTP call. Thay vào đó, hãy tạo order `pending` trong một transaction, gọi Stripe kèm idempotency key, rồi đánh dấu order đã thanh toán trong một transaction khác (hoặc dùng outbox / job đối soát). Không bao giờ giữ transaction mở trong lúc gọi network.
4. `VACUUM` không thể xoá những row version cũ mà snapshot của transaction đó có thể còn cần. Điều này kìm việc dọn dẹp trên toàn database, nên table và index bị bloat. Transaction đó cũng giữ row lock và connection trong pool suốt thời gian mở.
5. Pool có thể đưa cho mỗi lần gọi `query()` một connection khác nhau. `BEGIN` mở transaction trên connection A, các câu `UPDATE` chạy autocommit trên B và C, còn `COMMIT` rơi vào một connection nào đó khác. Hãy dùng `pool.connect()` và chạy mọi thứ trên đúng client đó.
6. Khi tranh chấp ghi cao, bạn sẽ gặp rất nhiều lỗi abort `40001`. Mọi luồng ghi đều phải có retry, throughput và latency đều tệ đi. Một cách sửa có chủ đích, như atomic update hay `FOR UPDATE` đúng row, thường đơn giản và nhanh hơn.

</details>

## Tài liệu tham khảo

- PostgreSQL — Transactions tutorial: https://www.postgresql.org/docs/current/tutorial-transactions.html
- PostgreSQL — Transaction isolation: https://www.postgresql.org/docs/current/transaction-iso.html
- PostgreSQL — Explicit locking: https://www.postgresql.org/docs/current/explicit-locking.html
- PostgreSQL — WAL: https://www.postgresql.org/docs/current/wal-intro.html
- MySQL — InnoDB transaction isolation levels: https://dev.mysql.com/doc/refman/8.0/en/innodb-transaction-isolation-levels.html
- MySQL — Consistent nonlocking reads: https://dev.mysql.com/doc/refman/8.0/en/innodb-consistent-read.html
- node-postgres — Transactions: https://node-postgres.com/features/transactions
- Martin Kleppmann, *Designing Data-Intensive Applications*, chương 7 "Transactions"
