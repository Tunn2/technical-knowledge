# Connection Pooling

> **Mental model một câu:** Connection pool giữ sẵn một số lượng nhỏ, cố định
> các connection tới database đã mở sẵn, rồi cho request "mượn" trong lúc chạy
> một query hoặc một transaction. Request không phải trả chi phí mở connection
> mỗi lần, và database được bảo vệ khỏi việc có quá nhiều connection đồng thời.
> Cái giá phải trả: khi mọi connection đều đang bận, request phải **xếp hàng chờ**.

Chủ đề liên quan:
[Database Indexes](../indexes/vi.md) (query nhanh hơn = giữ connection ngắn hơn) ·
[Event Loop](../../runtime/event-loop/vi.md) (trong Node.js, pool size giới hạn số query chạy đồng thời) ·
[Idempotency](../../distributed-systems/idempotency/vi.md) (timeout của pool dẫn tới retry) ·
Database transaction & isolation (`../transactions/`, dự kiến) ·
N+1 query problem (`../n-plus-one/`, dự kiến)

---

## 1. Connection pooling là gì?

Một **database connection** là một phiên làm việc qua mạng, sống lâu và có
trạng thái, giữa ứng dụng và database server: một TCP socket (thường có TLS),
một user đã xác thực, một database đã chọn, và session state phía server.

**Connection pool** là một thành phần, thường là thư viện nằm trong app, làm
những việc sau:

1. Mở sẵn một số connection (hoặc mở dần khi cần, tới một giới hạn).
2. Đưa một connection ra khi code cần nói chuyện với database (**acquire** / **checkout** / **borrow**).
3. Nhận lại khi code dùng xong (**release** / **return**), **nhưng không đóng nó**.
4. Đưa chính connection đó cho người gọi tiếp theo.

```
               process ứng dụng của bạn
   ┌─────────────────────────────────────────────┐
   │  request A ──┐                              │
   │  request B ──┼─► acquire ─► ┌────────────┐  │         ┌──────────┐
   │  request C ──┤              │ Pool       │──┼── TCP ──│          │
   │  request D ──┘   (chờ)  ◄── │ conn1 bận  │──┼── TCP ──│ Database │
   │                             │ conn2 bận  │──┼── TCP ──│          │
   │                             │ conn3 rảnh │  │         └──────────┘
   │                             └────────────┘  │
   └─────────────────────────────────────────────┘
```

Có thể bạn đã dùng mà không để ý:

| Hệ sinh thái | Pool |
|--------------|------|
| Node.js + PostgreSQL | `pg.Pool` (node-postgres) |
| Java / Spring Boot | HikariCP (mặc định của Spring Boot) |
| Go | `database/sql` (bản thân `*sql.DB` *chính là* một pool) |
| Python | `QueuePool` của SQLAlchemy |
| ORM | Prisma, TypeORM, Sequelize đều bọc một pool bên trong |
| Nằm ngoài app | PgBouncer, Pgpool-II, AWS RDS Proxy, ProxySQL (MySQL) |

## 2. Tại sao nó ra đời?

Vì **mở connection rất tốn kém, và database chỉ chịu được một số lượng
connection có hạn.**

### 2.1 Mở connection thì chậm

Trước khi câu `SELECT` đầu tiên chạy được trên một connection PostgreSQL mới,
những bước sau phải xảy ra:

```
client                                            server
  │ ── TCP SYN ─────────────────────────────────► │
  │ ◄─ SYN-ACK ─────────────────────────────────  │   1 round trip
  │ ── ACK + SSLRequest ────────────────────────► │
  │ ◄─ 'S' ─────────────────────────────────────  │   1 round trip
  │ ══ TLS handshake ═══════════════════════════► │   1–2 round trip
  │ ── StartupMessage(user, database) ──────────► │
  │                       postmaster fork một backend process mới
  │ ◄─ AuthenticationSASL ──────────────────────  │
  │ ── SCRAM client-first ──────────────────────► │   ~2 round trip
  │ ◄─ ... SCRAM server-final, AuthenticationOk ─ │   (hash password
  │ ◄─ ParameterStatus..., ReadyForQuery ───────  │    ở cả hai phía)
  │                                               │
  │ ── Query("SELECT ...") ─────────────────────► │   ← thứ bạn thực sự cần
```

Tức là nhiều round trip mạng, cộng thêm fork một process, cộng thêm hash
password SCRAM. Chạy local có thể chỉ vài millisecond. Nhưng đi qua
availability zone khác và có TLS thì thường mất vài chục millisecond, có khi
còn lâu hơn chính câu query. Trả chi phí đó cho mỗi HTTP request là phí phạm.

### 2.2 Connection là tài nguyên khan hiếm của server

- **PostgreSQL** dùng mô hình **một process cho mỗi connection**. Mỗi
  connection là một OS process riêng với memory riêng (`work_mem` được cấp
  *cho mỗi thao tác sort/hash*, trên mỗi connection). `max_connections` mặc định
  là **100**.
- **MySQL** mặc định dùng **một thread cho mỗi connection**; `max_connections`
  mặc định là **151**.

Ngay cả connection đang rảnh cũng tốn memory và chi phí quản lý. Với
PostgreSQL, có nhiều connection rảnh còn làm việc tạo snapshot đắt hơn. PG 14
đã cải thiện điểm này nhưng không xoá hẳn. Vài nghìn connection trực tiếp sẽ
làm database khổ sở từ lâu trước khi CPU của nó bận thật sự.

Vậy pool giải quyết hai việc cùng lúc: **latency** (tái sử dụng thay vì
connect lại) và **bảo vệ** (giới hạn cứng mức concurrency).

## 3. Nó giải quyết vấn đề gì?

| Không có pool | Có pool |
|---------------|---------|
| Mỗi request trả TCP + TLS + auth + fork | Chi phí setup trả một lần cho mỗi connection, chia đều cho hàng nghìn query |
| Traffic tăng đột biến → 2.000 request → 2.000 connection → `FATAL: sorry, too many clients already` | Đột biến → 2.000 request **xếp hàng** cho 20 connection; tải lên DB vẫn có giới hạn |
| Database quá tải: context switching, tranh chấp lock, áp lực memory | Database chỉ chạy một số ít query cùng lúc, đúng kiểu nó làm tốt nhất |
| Code quản lý vòng đời connection rải rác khắp nơi | Tập trung một chỗ: timeout, health check, max lifetime, metrics |

Thay đổi quan trọng nhất: **pool biến quá tải thành xếp hàng**. Không có pool,
quá tải dồn thẳng vào database. Có pool, nó hiện ra dưới dạng thời gian chờ
trong app. Thứ này bạn đo được, đặt timeout được, và chủ động từ chối bớt được.

## 4. Nó hoạt động như thế nào?

### 4.1 Mental model đơn giản

Một thư viện có **N bản của một cuốn sách**. Người đọc mượn một bản, đọc xong
thì trả. Nếu cả N bản đều đã có người mượn, người tiếp theo phải xếp hàng.
Chờ lâu quá thì bỏ về (timeout). Nếu có người mượn mà không bao giờ trả, thư
viện coi như chỉ còn N−1 bản mãi mãi (đó là **leak**).

### 4.2 Cơ chế thực tế

Bên trong, một pool trông đại khái như sau:

```
state:
  idle    : danh sách connection đang mở, chưa ai dùng
  busy    : tập connection đang được cho mượn
  waiters : hàng đợi FIFO các caller đang chờ connection
  max     : giới hạn trên của idle + busy

acquire(timeout):
  nếu idle không rỗng:
      conn = idle.pop()
      (tuỳ chọn) kiểm tra conn còn sống
      busy.add(conn); return conn
  nếu idle + busy < max:
      conn = open_new_connection()        # phần đắt đỏ
      busy.add(conn); return conn
  đưa mình vào waiters
  chờ tới khi có conn được release HOẶC hết timeout
  hết timeout → throw "timeout acquiring connection"

release(conn):
  busy.remove(conn)
  nếu conn hỏng hoặc quá cũ: đóng nó (sẽ mở cái mới khi cần)
  ngược lại nếu waiters không rỗng: đưa thẳng conn cho waiter đầu tiên
  ngược lại: idle.push(conn); bắt đầu đếm idle timer
```

Thêm vào đó là các việc dọn dẹp chạy nền:

- **Idle timeout:** đóng connection rảnh quá lâu, thu nhỏ pool về mức `min`.
- **Max lifetime:** cho connection "nghỉ hưu" sau một thời gian cố định, kể cả
  khi nó vẫn khoẻ. Việc này tránh được memory phía server tăng dần, thay đổi
  DNS/failover, và các thiết bị mạng âm thầm cắt các TCP flow sống quá lâu.
- **Validation / keepalive:** kiểm tra connection còn dùng được trước khi đưa
  ra, hoặc ping định kỳ.

### 4.3 Từng bước: một HTTP request

```
1. HTTP request tới: GET /orders/42
2. Handler gọi pool.query("SELECT ... WHERE id = $1", [42])
3. Pool: có connection rảnh không? → có, conn #3 (không cần setup mạng!)
4. Query đi qua socket có sẵn của conn #3; kết quả trả về
5. Pool: release conn #3 → quay về idle (hoặc đưa thẳng cho một waiter)
6. Gửi HTTP response
```

Connection chỉ bị giữ trong bước 4, tính bằng micro tới millisecond, không phải
suốt cả HTTP request. **Giữ connection càng ngắn, một pool nhỏ càng phục vụ
được nhiều request.**

### 4.4 Chọn kích thước: Little's Law

Cần bao nhiêu connection? Dùng **Little's Law**:

```
số connection đang dùng  =  tốc độ query tới  ×  thời gian trung bình giữ connection

ví dụ:  1.000 query/giây × 5 ms mỗi query  =  trung bình 5 connection bận
```

Vậy 1.000 QPS query nhanh chỉ cần khoảng 5 tới 10 connection. Nếu thời gian
giữ tăng lên 200 ms (query chậm, hoặc transaction ngồi chờ một HTTP call), cùng
lượng traffic đó cần tới 200 connection. Cách sửa đúng là rút ngắn thời gian
giữ, không phải tăng pool.

Wiki của HikariCP ("About Pool Sizing") đưa ra một điểm xuất phát, gốc từ kinh
nghiệm cộng đồng PostgreSQL:

```
connections ≈ (core_count × 2) + effective_spindle_count
```

với số core là của **database server**. Đây là điểm bắt đầu để load test,
không phải định luật. Nhưng bài học phía sau thì đúng: một database 8 core
không thể chạy song song 500 query. Qua một ngưỡng, thêm connection chỉ làm
tăng tranh chấp và làm latency của mọi người *cao hơn*.

### 4.5 Con số thật sự quan trọng

Pool size được cấu hình **cho mỗi process của app**, nhưng database nhìn thấy
**tổng**:

```
tổng connection tới DB = pool max × số process mỗi instance × số instance

   10 (mặc định của pg.Pool) × 4 (Node cluster worker) × 6 (pod) = 240
   → vượt max_connections mặc định = 100 của PostgreSQL
```

Autoscaling làm chuyện này tệ hơn. Scale từ 6 lên 20 pod lúc traffic tăng làm
số connection nhân 3,3 lần, đúng vào lúc database đang bận nhất. Serverless
(AWS Lambda) là trường hợp cực đoan: mỗi function instance chạy đồng thời có
pool riêng, nên 1.000 invocation đồng thời có thể thành hơn 1.000 connection.
Đây là lý do chính khiến **external pooler** tồn tại (§5.4).

## 5. Các khái niệm cốt lõi

### 5.1 Các tham số cấu hình pool

Tên gọi khác nhau tuỳ thư viện, nhưng khái niệm giống nhau:

| Khái niệm | node-postgres `pg.Pool` | HikariCP | Go `database/sql` |
|-----------|-------------------------|----------|-------------------|
| Số connection tối đa | `max` (mặc định 10) | `maximumPoolSize` (mặc định 10) | `SetMaxOpenConns` (mặc định 0 = không giới hạn!) |
| Số connection rảnh giữ lại | — | `minimumIdle` (mặc định bằng max) | `SetMaxIdleConns` (mặc định 2) |
| Timeout khi chờ acquire | `connectionTimeoutMillis` (mặc định 0 = chờ mãi) | `connectionTimeout` (mặc định 30 s) | qua deadline của `context` |
| Đóng connection rảnh sau | `idleTimeoutMillis` (mặc định 10 s) | `idleTimeout` (mặc định 10 phút) | `SetConnMaxIdleTime` |
| Tuổi thọ tối đa | `maxLifetimeSeconds` (mặc định 0 = tắt) | `maxLifetime` (mặc định 30 phút) | `SetConnMaxLifetime` |

Hai giá trị mặc định cần để ý: **node-postgres mặc định chờ mãi mãi** để có
connection rảnh, và **`database/sql` của Go mặc định không có giới hạn trên**.
Cả hai nên được set rõ ràng khi chạy production.

### 5.2 Thời gian giữ connection là tất cả

Một connection bị tính là "bận" từ lúc acquire tới lúc release, *bao gồm cả
thời gian code của bạn làm việc khác trong khi vẫn cầm nó*:

```ts
// ❌ Giữ connection (và một transaction đang mở, kèm row lock!)
//    trong suốt thời gian gọi HTTP tới bên thứ ba
await client.query("BEGIN");
await client.query("UPDATE orders SET status = 'paying' WHERE id = $1", [id]);
const res = await fetch("https://payments.example.com/charge", ...); // 800 ms
await client.query("UPDATE orders SET status = $2 WHERE id = $1", [id, res.status]);
await client.query("COMMIT");
```

Với pool 10 connection và mỗi request giữ 800 ms, throughput của endpoint này
chỉ tối đa khoảng **12 request/giây**. Hãy gọi external service *bên ngoài*
transaction.

### 5.3 Session state rò rỉ sang người mượn sau

Connection trong pool được tái sử dụng, nên **bất cứ thứ gì bạn thay đổi ở mức
session sẽ ở lại trên connection cho người mượn tiếp theo**:

- `SET search_path`, `SET statement_timeout`, `SET ROLE`, time zone
- Temporary table
- Advisory lock mức session (`pg_advisory_lock`)
- Đăng ký `LISTEN`
- Một **transaction chưa kết thúc**. Nếu bạn release client giữa chừng
  transaction, request tiếp theo sẽ chạy query *bên trong transaction của bạn*.

Nên dùng `SET LOCAL` (phạm vi transaction) hoặc setting theo từng query, và
luôn `COMMIT`/`ROLLBACK` trước khi release.

### 5.4 Pool trong app vs external pooler

```
Chỉ có pool trong app:                     Có external pooler (vd. PgBouncer):

 pod1 [pool 10] ─┐                          pod1 [pool 10] ─┐
 pod2 [pool 10] ─┼─► Postgres (60 conn)     pod2 [pool 10] ─┼─► PgBouncer ─► Postgres
 ...             │                          ...             │   (600 client   (20 server
 pod6 [pool 10] ─┘                          pod60[pool 10] ─┘    conn)         conn)
```

**External pooler** nằm giữa app và database, nói cùng wire protocol với
database. App kết nối tới nó như thể đó là database. Nó gộp (multiplex) rất
nhiều **client connection** rẻ lên một số ít **server connection** đắt.

PgBouncer có ba `pool_mode`:

| Mode | Server connection được gán cho client trong... | Đánh đổi |
|------|-----------------------------------------------|----------|
| `session` (mặc định) | toàn bộ client connection | An toàn với mọi tính năng; multiplex được rất ít |
| `transaction` | một transaction | Multiplex mạnh; **session state bị hỏng** (§5.3): `SET`, `LISTEN`, session advisory lock, temp table dùng qua nhiều transaction |
| `statement` | một statement | Không cho phép transaction nhiều statement |

Transaction mode là lựa chọn thường gặp khi cần scale. Named prepared statement
ở mức protocol từng là điểm không tương thích nổi tiếng. PgBouncer **1.21+**
đã theo dõi được chúng (`max_prepared_statements`), nhưng hãy kiểm tra version
và cách driver của bạn hoạt động.

Các dịch vụ managed tương đương: **AWS RDS Proxy**, **Supabase Supavisor**,
**PgBouncer tích hợp sẵn của Neon**, **PgBouncer tích hợp sẵn của Azure**. RDS
Proxy cũng có đánh đổi tương tự: dùng tính năng session state sẽ gây **pinning**,
tức client bị gắn cứng vào một server connection và mất lợi ích multiplex.

Thường bạn vẫn giữ một pool nhỏ trong app đứng trước external pooler, để tiết
kiệm chi phí kết nối từ app tới pooler.

### 5.5 Các kiểu lỗi thường gặp

| Triệu chứng | Nguyên nhân hay gặp |
|-------------|---------------------|
| `timeout exceeded when trying to connect` / `Connection is not available, request timed out after 30000ms` | Pool cạn: query chậm, transaction dài, leak, hoặc traffic quá nhiều |
| `FATAL: sorry, too many clients already` / `remaining connection slots are reserved` | Tổng tất cả pool > `max_connections` |
| Latency tăng dần trong vài giờ, rồi request treo | **Connection leak**: client đã acquire mà không bao giờ release (thường ở nhánh xử lý lỗi) |
| Thỉnh thoảng gặp `Connection terminated unexpectedly` / `ECONNRESET` sau một lúc rảnh | NAT, firewall hoặc load balancer âm thầm cắt TCP flow rảnh; pool đưa ra một connection đã chết |
| Mọi thứ treo khi tải cao, tự hồi phục khi tải giảm | **Pool deadlock**: mỗi request giữ một connection và chờ thêm connection thứ hai (§6.3) |

## 6. Ví dụ thực tế

### 6.1 Node.js (node-postgres)

```ts
import { Pool } from "pg";

export const pool = new Pool({
  host: process.env.PGHOST,
  max: 10,                        // cho mỗi process
  idleTimeoutMillis: 30_000,
  connectionTimeoutMillis: 2_000, // fail nhanh thay vì chờ mãi
  maxLifetimeSeconds: 1_800,
});

// Thiếu dòng này, lỗi trên một client *đang rảnh* (vd. DB restart) sẽ thành
// 'error' event không ai xử lý, và process sẽ crash.
pool.on("error", (err) => console.error("idle client error", err));

// ✅ Một query đơn lẻ: pool.query tự acquire + release giúp bạn.
const { rows } = await pool.query("SELECT * FROM orders WHERE id = $1", [42]);
```

Với **transaction**, mọi statement phải chạy trên *cùng một* connection, nên
bạn phải checkout một client rõ ràng và **luôn luôn** release nó:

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
    client.release();   // ← quên ở bất kỳ nhánh nào = leak
  }
}
```

Một bug hay gặp là gọi `pool.query("BEGIN")` rồi `pool.query("UPDATE ...")`.
Mỗi lần `pool.query` có thể chạy trên một **connection khác nhau**, nên
`BEGIN` và `UPDATE` không nằm trong cùng một transaction.

### 6.2 Nhìn thấy một leak

```ts
// ❌ Leak: release() bị bỏ qua khi query throw
const client = await pool.connect();
const r = await client.query("SELECT * FROM missing_table"); // throw
client.release();
```

Sau 10 lần lỗi, pool có 10 client bận và sẽ không bao giờ quay về. Mọi request
sau đó chờ hết `connectionTimeoutMillis` rồi lỗi, hoặc treo vĩnh viễn nếu giá
trị đó là 0. Bạn thấy được điều này qua các counter của pool:

```ts
setInterval(() => {
  console.log({ total: pool.totalCount, idle: pool.idleCount, waiting: pool.waitingCount });
}, 5_000);
// { total: 10, idle: 0, waiting: 37 }  ← pool đã cạn
```

HikariCP có `leakDetectionThreshold`: nếu một connection không được trả lại
trong N ms, nó log stack trace của chỗ đã acquire connection đó.

### 6.3 Pool deadlock

```ts
// Pool max = 10. Mười request tới cùng lúc.
const client = await pool.connect();       // mỗi request lấy 1 → pool hết sạch
await client.query("BEGIN");
await pool.query("INSERT INTO audit_log ...");  // cần connection thứ 2 → chờ mãi
```

Cả 10 request đều giữ một connection và chờ connection thứ 11, thứ sẽ không
bao giờ rảnh ra. Quy tắc: **trong một đơn vị công việc, dùng connection bạn
đang cầm.** Đừng bao giờ acquire thêm cái thứ hai.

### 6.4 Nhìn từ phía database (PostgreSQL)

```sql
-- Có bao nhiêu connection, và chúng đang làm gì?
SELECT state, count(*)
FROM pg_stat_activity
WHERE datname = 'app'
GROUP BY state;

--  state               | count
-- ---------------------+------
--  active              |   4
--  idle                |  52
--  idle in transaction |   9    ← connection đang giữ transaction mở
--                                  (và có thể cả lock) mà không làm gì
SHOW max_connections;
```

Nhiều `idle in transaction` thường có nghĩa là code giữ transaction mở trong
lúc làm việc khác (§5.2), hoặc có client bị leak. Setting
`idle_in_transaction_session_timeout` có thể kill các session đó.

## 7. Ứng dụng thực tế ở backend

- **Mọi web framework** đều dùng pool mặc định thông qua ORM hoặc driver. Bạn
  cấu hình nó; hiếm khi phải tự viết.
- **Deploy trên Kubernetes:** tính ngân sách connection rõ ràng. Với
  `max_connections = 200`, trừ vài cái dành cho admin, migration và cron job,
  rồi chia cho số replica tối đa, bạn có pool size cho mỗi pod.
- **Serverless (Lambda, Vercel functions):** tạo pool *bên ngoài* handler để
  các lần gọi khi function còn "ấm" (warm) dùng lại được, để `max` ở mức 1–2,
  và đặt một external pooler (RDS Proxy, PgBouncer, Supavisor) trước database.
- **Read replica:** mỗi replica / primary có pool riêng.
- **Background worker:** cho chúng một pool riêng nhỏ hơn hoặc một database
  role riêng, để batch job không chiếm hết connection của API.
- **Monitoring:** export metrics của pool (active, idle, pending/waiting, thời
  gian acquire). *Thời gian acquire* tăng trong khi thời gian query không đổi
  là dấu hiệu đặc trưng của pool bị cạn.
- **HTTP client cũng dùng cùng ý tưởng:** `http.Agent({ keepAlive: true })`
  trong Node.js, `requests.Session` trong Python, và `http.Transport` của Go
  đều pool các TCP/TLS connection tới upstream service.

## 8. So sánh với các khái niệm liên quan

| Khái niệm | Thứ được pool | Tại sao | Quan hệ |
|-----------|---------------|---------|---------|
| **DB connection pool** | Các DB session đang mở | Tránh chi phí setup, giới hạn concurrency lên DB | Chủ đề này |
| **External pooler** (PgBouncer, RDS Proxy) | Server connection phía DB, dùng chung cho nhiều pool của app | Giới hạn *tổng* connection của cả fleet | Một lớp đứng trước DB; bổ sung cho pool trong app |
| **Thread pool** (Java executor, threadpool của libuv) | OS thread | Tránh chi phí tạo thread, giới hạn song song trên CPU | Cùng pattern, khác tài nguyên. Ở stack blocking (JDBC), nếu số request thread > số DB connection thì thread sẽ block chờ connection |
| **HTTP keep-alive / agent pool** | TCP/TLS connection tới HTTP server | Tránh handshake mỗi request | Cùng ý tưởng ở tầng HTTP |
| **Object pool** (tổng quát) | Bất kỳ object nào tạo ra tốn kém | Tái sử dụng | DB pooling là ví dụ nổi tiếng nhất |
| **Caching** | *Kết quả* | Khỏi phải làm việc đó luôn | Cache hit không cần connection; pooling làm việc rẻ hơn, caching thì bỏ qua luôn |
| **Rate limiting** | — | Giới hạn request đi vào | Pool là giới hạn concurrency *bên trong*; rate limiting nằm ở biên |

## 9. Những hiểu lầm phổ biến

1. **"Pool càng lớn thì throughput càng cao."** Chỉ đúng tới mức song song
   thật sự của database (core, disk). Vượt qua đó bạn sẽ gặp tranh chấp lock,
   context switching, cache thrashing, và latency *tăng lên*. Nhiều hệ thống
   production chạy tốt với pool 10–30 connection cho mỗi database.
2. **"Pool size là cho mỗi database."** Nó là cho mỗi **process**. Hãy nhân
   với số worker, số pod, và mức autoscaling tối đa.
3. **"Node.js single-threaded nên pool size không quan trọng."** Event loop
   có thể có nhiều query đang chạy cùng lúc. `max` của `pg.Pool` chính là giới
   hạn số query đồng thời trên mỗi process. Một `pg.Client` đơn lẻ chỉ chạy
   từng query một trên connection của nó.
4. **"Các lời gọi `pool.query` liên tiếp dùng chung một transaction."** Chúng
   có thể chạy trên các connection khác nhau. Transaction cần một client đã
   checkout.
5. **"Release connection là nó được reset."** Đa số driver mặc định không
   reset session state. `SET`, temp table, transaction đang mở đi theo
   connection sang người mượn tiếp theo. (Một số có reset: PgBouncer có
   `server_reset_query` cho session mode; HikariCP reset các thuộc tính JDBC
   như autocommit hay isolation level mà nó biết đã bị thay đổi.)
6. **"Connection rảnh thì không tốn gì."** Trong PostgreSQL mỗi connection là
   một process có memory riêng. Nhiều connection rảnh vẫn tốn RAM và chi phí
   tạo snapshot.
7. **"Có PgBouncer thì không cần pool trong app."** Nó chỉ dời nút thắt sang
   đoạn PgBouncer → Postgres. App vẫn được lợi khi tái sử dụng connection của
   chính nó tới PgBouncer.
8. **"Lỗi connection timeout nghĩa là database chết."** Thường thì database
   vẫn ổn, chỉ là *pool của bạn* đã cạn. Hãy xem metrics của pool và
   `pg_stat_activity` trước khi đổ lỗi cho DB.

## 10. Góc nhìn backend

Khi review code hoặc thiết kế một service, hãy tự hỏi:

- **Ngân sách connection của mình là bao nhiêu?** `max_connections` trừ phần
  dự phòng, chia cho các service × số replica tối đa × số worker. Hãy ghi rõ ra.
- **Mình giữ connection bao lâu?** Query nhanh có index
  ([indexes](../indexes/vi.md)) và transaction ngắn giúp một pool nhỏ phục vụ
  được rất nhiều. Đừng bao giờ giữ connection qua network call, sleep, hay
  thời gian chờ người dùng thao tác.
- **Mọi lần checkout có được release trên mọi nhánh code không?** Dùng
  `try/finally`, hoặc các helper như `pool.query` và wrapper transaction của
  ORM (`prisma.$transaction`, `knex.transaction`) vốn tự release giúp bạn.
- **Fail nhanh.** Đặt timeout cho acquire (vài trăm ms tới vài giây) và
  `statement_timeout` phía DB, để quá tải biến thành lỗi rõ ràng thay vì một
  đống request treo. Client retry các lỗi đó thì nên gọi vào endpoint
  [idempotent](../../distributed-systems/idempotency/vi.md).
- **Đặt `maxLifetime` ngắn hơn mọi mức cắt idle của hạ tầng** (cloud NAT,
  load balancer, timeout của chính DB), để pool chủ động cho connection nghỉ
  trước khi mạng âm thầm giết nó.
- **Tách pool cho các loại workload khác nhau** (API vs batch, primary vs replica).
- **Theo dõi:** thời gian chờ của pool, số waiting, các state trong
  `pg_stat_activity`, và lỗi "too many clients".

## 11. Tóm tắt / mental model

```
Mental model đơn giản : thư viện có N bản của một cuốn sách — mượn, dùng, trả;
                        hết bản thì xếp hàng; mượn không trả = leak.
Cơ chế thực tế        : một cấu trúc trong process gồm connection idle + busy và
                        một hàng đợi FIFO; acquire dùng lại cái idle, mở mới nếu
                        chưa tới max, không thì chờ tới khi có release hoặc
                        timeout; việc dọn dẹp nền đóng connection rảnh/cũ/hỏng.
Implementation detail : Postgres = process mỗi connection (max_connections 100);
                        MySQL = thread mỗi connection (151); pg.Pool max 10 và
                        mặc định chờ mãi; HikariCP max 10, acquire timeout 30 s,
                        maxLifetime 30 phút; Go database/sql mặc định không giới
                        hạn; PgBouncer có mode session/transaction/statement.
Specification         : không có chuẩn nào định nghĩa pooling — đây là pattern
                        ở phía client/thư viện; interface DataSource/
                        PooledConnection của JDBC là thứ gần nhất với một spec
                        (chỉ cho Java).
```

Nhớ ba câu này:

1. **Pool đổi "connect mỗi request" lấy "xếp hàng chờ": tái sử dụng thì nhanh,
   còn hàng đợi bảo vệ database.**
2. **Số connection cần ≈ query/giây × thời gian giữ, nên hãy rút ngắn thời
   gian giữ trước khi tăng pool.**
3. **Database nhìn thấy tổng của mọi pool; hãy tính ngân sách connection trên
   mọi process, pod, và function.**

## 12. Bài tập thực hành

Mục tiêu: tự đo xem pool giúp tiết kiệm được bao nhiêu, tận mắt thấy request
xếp hàng, rồi tái hiện các bug kinh điển của pool (không dùng pool, leak, quá
nhiều pool, giữ connection quá lâu) và sửa chúng. Thời gian: khoảng 1–2 giờ.

### Setup

Cố tình dùng một server nhỏ (`max_connections = 20`) để giới hạn lộ ra nhanh:

```bash
# host port 5433, so it can't collide with a local PostgreSQL on 5432
docker run --name pool-lab -e POSTGRES_PASSWORD=postgres -p 5433:5432 \
  -d postgres:17 -c max_connections=20

mkdir pool-lab && cd pool-lab && npm init -y && npm i pg

# a psql session for watching the server side (it uses 1 of the 20 slots)
docker exec -it pool-lab psql -U postgres
```

Container được publish ra host port 5433 để không đụng với PostgreSQL có thể
đang chạy sẵn trên máy ở port 5432. Lưu ý phiên psql cũng chiếm 1 trong 20 slot.

```sql
CREATE TABLE orders (id int PRIMARY KEY, status text NOT NULL);
INSERT INTO orders SELECT g, 'new' FROM generate_series(1, 50) g;
```

`lab.js`, helper nhỏ dùng chung cho các script bên dưới:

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

`application_name` giúp bạn lọc `pg_stat_activity` theo `'pool-lab'`; `burst`
chạy `fn` n lần đồng thời rồi in ra thời gian và số lần lỗi.

### Bài 1 — Quan sát chi phí mở connection (dễ)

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

Bạn đoán cách nào nhanh hơn, và nhanh hơn khoảng bao nhiêu? Chạy thử.

<details><summary>Kết quả mong đợi</summary>

Bản dùng pool **nhanh hơn trên 10 lần**. Trên laptop, `new Client` thường mất
vài ms mỗi query (qua Docker Desktop thì lâu hơn), còn `pool.query` dưới 1 ms
khá xa. Cả hai đều chạy cùng một câu `SELECT 1`. Toàn bộ chênh lệch nằm ở
phần thiết lập connection trong §2.1: handshake, xác thực SCRAM, và PostgreSQL
fork một backend process. Khi có TLS và đi qua nhiều availability zone,
khoảng cách này còn lớn hơn nhiều.

</details>

### Bài 2 — Quan sát hàng đợi (dễ)

`queue.js`: một pool 5 connection nhận cùng lúc 50 query, mỗi query chạy 1 giây.

```js
const { makePool, burst } = require('./lab');
const pool = makePool({ max: 5 });

const timer = setInterval(() => console.log(
  { total: pool.totalCount, idle: pool.idleCount, waiting: pool.waitingCount }), 1000);

burst(50, () => pool.query('SELECT pg_sleep(1)'))
  .then(() => { clearInterval(timer); return pool.end(); });
```

Trong lúc script chạy, chạy câu này trong psql hai lần, cách nhau một hai giây:

```sql
SELECT pid, state, query FROM pg_stat_activity WHERE application_name = 'pool-lab';
```

Đoán trước tổng thời gian và các con số counter rồi mới chạy.

<details><summary>Kết quả mong đợi</summary>

- Counter: `{ total: 5, idle: 0, waiting: 45 }`, sau đó `waiting` giảm 5 mỗi giây cho tới 0.
- Tổng thời gian khoảng **10 s**: 50 query × 1 s ÷ 5 connection. Đó chính là Little's Law (§4.4).
- psql hiện đúng **5** dòng, tất cả `active`, đang chạy `SELECT pg_sleep(1)`. Các `pid` **giống hệt nhau** ở cả hai lần: cùng 5 backend process phục vụ cả 50 query.
- 45 query còn lại hoàn toàn chưa tới database. Chúng đang chờ bên trong process Node.js của bạn. Đây là ý "quá tải biến thành xếp hàng" ở §3.

</details>

### Bài 3 — Làm hỏng nó: không dùng pool (dễ)

`no-pool.js`: anti-pattern "mỗi request mở một connection" khi có 50 request ập tới cùng lúc.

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

<details><summary>Kết quả mong đợi</summary>

```
50 calls: 1.0 s, ok=19, failed=31 sorry, too many clients already
```

`ok` bằng 20 trừ đi những gì đang kết nối sẵn (19 nếu phiên psql đang mở).
Server từ chối mọi connection vượt quá `max_connections` (`code` của lỗi là
SQLSTATE `53300`, `too_many_connections`). Cách sửa: dùng chung một `Pool`
(`max: 5`) và gọi `pool.query`. Cả 50 request đều thành công trong khoảng 10 s,
giống Bài 2.

Bài lab kết nối bằng superuser `postgres`. Một role ứng dụng bình thường sẽ bị
từ chối sớm hơn, vì `superuser_reserved_connections` (mặc định 3) giữ lại mấy
slot cuối cho superuser.

</details>

### Bài 4 — Làm hỏng nó: connection leak (trung bình)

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

1. Lần gọi 6, 7 và câu `SELECT 1` "khoẻ mạnh" in ra gì?
2. Trong lúc script vẫn chạy, `pg_stat_activity` hiện `state` gì cho các connection `pool-lab`? Vì sao database không "thấy" được leak?
3. Sửa theo hai cách.

<details><summary>Kết quả mong đợi & lời giải</summary>

1. Lần 1–5 lỗi `relation "reports_typo" does not exist`, `total` tăng từ 1 lên 5 trong khi `idle` vẫn là 0. Lần 6, 7 và câu query khoẻ mạnh đều lỗi sau 1 s với **`timeout exceeded when trying to connect`**. Một bug ở một endpoint đã kéo sập mọi endpoint trong process. Nếu để mặc định `connectionTimeoutMillis: 0` thì chúng sẽ treo mãi thay vì lỗi.
2. Năm dòng, tất cả `idle`. Theo góc nhìn của database, các session này đã chạy xong statement cuối và đang chờ statement tiếp theo. Chỉ pool biết chúng không bao giờ được trả lại, nên phải nhìn metrics của pool (`idleCount`, `waitingCount`, thời gian acquire) mới bắt được leak.
3. Hai cách sửa:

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

Cả hai đều in lỗi "does not exist" 7 lần, rồi `healthy query OK`. Ưu tiên (b)
khi không cần transaction, còn khi cần transaction thì dùng (a) (§6.1, và
[bài tập transactions](../transactions/vi.md#12-bài-tập-thực-hành)).

</details>

### Bài 5 — Làm hỏng nó: pool size × số replica (trung bình)

`replica.js` đóng vai một instance của app nhận 10 query đồng thời:

```js
const { makePool, burst } = require('./lab');
const pool = makePool({ max: Number(process.env.POOL_MAX || 10), connectionTimeoutMillis: 5000 });

burst(10, () => pool.query('SELECT pg_sleep(1)')).then(() => pool.end());
```

Chạy ba "replica" cùng lúc, mỗi cái dùng pool kích thước mặc định:

```bash
for i in 1 2 3; do node replica.js & done; wait
```

Chạy riêng từng replica thì không sao. Chạy chung thì chuyện gì xảy ra? Chọn
một giá trị `POOL_MAX` để sửa, và giải thích công thức.

<details><summary>Kết quả mong đợi & lời giải</summary>

- Với `max` 10, ba replica đòi 30 connection, nhưng chỉ có 20 (19 nếu psql đang mở). Lần chạy nào cũng có lỗi `sorry, too many clients already`. Lỗi chia cho các replica khác nhau mỗi lần chạy, có khi một replica còn chạy trót lọt. Đây là loại bug chỉ xuất hiện sau khi bạn scale out (§4.5).
- Ngân sách: `(max_connections − phần dự phòng cho psql/admin/migration) ÷ số replica` = `(20 − 5) ÷ 3` = **5**.

```bash
for i in 1 2 3; do POOL_MAX=5 node replica.js & done; wait
```

Cả 30 query đều thành công, mất khoảng **2 s** thay vì ~1 s, vì mỗi replica
giờ xếp 10 query lên 5 connection. Pool đã biến một lỗi cứng thành một chút
thời gian chờ. Trên production, hãy chia cho số replica *tối đa* của
autoscaling, không phải số replica hiện tại. Quá một mức nào đó thì thêm
external pooler (§5.4).

</details>

### Bài 6 — Làm hỏng nó: giữ connection trong lúc làm việc chậm (trung bình)

`hold-time.js` là ví dụ ở §5.2 viết thành bản chạy được. Năm mươi order khác
nhau cùng checkout một lúc, và mỗi request chờ 500 ms ở một payment API giả
trong khi vẫn giữ connection và một transaction đang mở:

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

1. Chạy script. Trong lúc chạy, kiểm tra `SELECT state, count(*) FROM pg_stat_activity WHERE application_name = 'pool-lab' GROUP BY state;`.
2. Thử sửa cách A: `POOL_MAX=50 node hold-time.js`.
3. Thử sửa cách B: đưa `chargeCard()` ra khỏi transaction, giữ `max` là 5.

So sánh thời gian và số lỗi của cả ba lần.

<details><summary>Kết quả mong đợi & lời giải</summary>

1. Khoảng **5.0 s**, `failed=0`. psql hiện **5 session `idle in transaction`**: đã được checkout, nhưng database không làm gì cho chúng cả. Little's Law: 50 × 0.5 s ÷ 5 = 5 s.
2. Khoảng 0.5 s, nhưng `failed=30` (31 nếu psql đang mở) với `sorry, too many clients already`. Pool to hơn chỉ dời nút thắt sang `max_connections`, và trên production các connection thừa đó còn giữ row lock lâu hơn.
3. Khoảng **0.5 s**, `failed=0`, vẫn chỉ với 5 connection:

```js
async function checkout(orderId) {
  await pool.query("UPDATE orders SET status = 'paying' WHERE id = $1", [orderId]);
  await chargeCard();       // no connection held while we wait
  await pool.query("UPDATE orders SET status = 'paid' WHERE id = $1", [orderId]);
}
```

Thời gian giữ connection giảm từ ~500 ms xuống khoảng một mili giây mỗi
statement, nên 5 connection phục vụ 50 checkout đồng thời dễ dàng. Hãy rút
ngắn thời gian giữ trước khi tăng pool. (Một luồng checkout thật còn cần trạng
thái `pending` và idempotency key. Xem câu hỏi 3 của bài tập transactions.)

</details>

### Bài 7 — Nâng cao: hai bug chỉ tồn tại vì có pool (khó)

**7a. Pool deadlock (§6.3).** Với `max: 5` và `connectionTimeoutMillis: 3000`,
gọi đồng thời 5 lần một hàm làm lần lượt `pool.connect()` → `BEGIN` →
`UPDATE orders ...` → chờ 100 ms → `pool.query('SELECT 1')` → `COMMIT`.
Chuyện gì xảy ra, và mất bao lâu?

**7b. Rò rỉ session state (§5.3).** Với `max: 1`, request A làm
`pool.connect()`, `SET statement_timeout = '50ms'`, `release()`. Sau đó request B
chạy `pool.query('SELECT pg_sleep(0.2)')`. B nhận được gì? Sửa A thế nào?

<details><summary>Kết quả mong đợi</summary>

- **7a:** sau ~3 s, cả 5 lần gọi đều lỗi `timeout exceeded when trying to connect`. Mỗi request giữ 1 connection và chờ connection thứ 6 không bao giờ tới. Với timeout mặc định là 0 thì process treo vĩnh viễn. Cách sửa: chạy query thứ hai trên `client`, tức connection bạn đang giữ.
- **7b:** B lỗi `canceling statement due to statement timeout`, dù B chưa hề đặt timeout. Setting đó đã ở lại trên connection. Cách sửa: `BEGIN; SET LOCAL statement_timeout = '50ms'; ... COMMIT;` (tự reset khi transaction kết thúc), hoặc `client.release(true)` để huỷ hẳn connection thay vì trả về pool. Nếu bạn muốn một timeout chung cho mọi nơi, hãy đặt option `statement_timeout` trong config của `Pool` một lần thay vì set theo từng request.

</details>

### Tự kiểm tra hiểu biết

1. Ở Bài 2, database chỉ chạy 5 query cùng lúc, vậy mà không có gì lỗi. 45 query còn lại nằm ở đâu, và điều gì giới hạn thời gian chúng được nằm đó?
2. Một endpoint chạy 2,000 query/giây, thời gian giữ connection trung bình 20 ms. Trung bình nó chiếm bao nhiêu connection? Nếu con số đó quá lớn, bạn sửa gì trước?
3. Vì sao giá trị mặc định `connectionTimeoutMillis: 0` của node-postgres là rủi ro trên production?
4. Leak và query chậm đều dẫn tới `timeout exceeded when trying to connect`. Làm sao phân biệt hai trường hợp bằng `pg_stat_activity`?
5. Bạn chuyển sang AWS Lambda với `max: 10` và có 300 invocation đồng thời. Chuyện gì xảy ra, và bạn thay đổi gì?
6. Khi nào bạn *không* nên lấy connection từ pool dùng chung?

<details><summary>Đáp án</summary>

1. Trong hàng đợi của pool (`waitingCount`), tức là bên trong process Node.js chứ không phải trên database. Chúng chờ tới khi có connection được release hoặc hết `connectionTimeoutMillis`. Trên thực tế, timeout HTTP của phía gọi cũng giới hạn chúng.
2. Little's Law: 2,000 × 0.020 s = **40** connection. Hãy rút ngắn thời gian giữ trước: thêm index, làm transaction gọn lại, đưa network call ra khỏi transaction. Chỉ tăng pool khi database thật sự còn dư năng lực.
3. Khi pool cạn, mọi request đều chờ mãi mãi. Một leak hay một đợt traffic tăng vọt sẽ làm request treo thay vì fail nhanh: không có lỗi, không có `503` sớm, và request dồn đống trong memory. Hãy đặt timeout từ vài trăm ms tới vài giây.
4. Query chậm hiện ra dưới dạng session `active` với `now() - query_start` lớn. Leak hiện ra dưới dạng session `idle` (hoặc `idle in transaction` nếu leak giữa chừng transaction) có `state_change` đã cũ, trong khi `idleCount` của pool vẫn là 0.
5. Mỗi instance có pool riêng, nên có thể lên tới 300 × 10 = 3,000 connection trong khi `max_connections` chỉ vài trăm, và bạn gặp lỗi `too many clients`. Đặt `max` là 1–2, tạo pool bên ngoài handler, và đặt RDS Proxy hoặc PgBouncer trước database (§7).
6. Với `LISTEN` (cần một session sống lâu giữ nguyên đăng ký), với advisory lock mức session, và với script chạy một lần hoặc migration chỉ chạy vài statement rồi thoát. Hãy dùng một `Client` riêng và đóng nó khi xong. Và đừng bao giờ lấy thêm connection thứ hai từ pool bên trong một unit of work đang giữ sẵn một connection (Bài 7a).

</details>

## Tài liệu tham khảo

- PostgreSQL — Connection settings (`max_connections`): https://www.postgresql.org/docs/current/runtime-config-connection.html
- PostgreSQL — Cách connection được thiết lập (process mỗi connection): https://www.postgresql.org/docs/current/connect-estab.html
- PostgreSQL — Frontend/backend protocol, luồng start-up: https://www.postgresql.org/docs/current/protocol-flow.html
- MySQL — `max_connections`: https://dev.mysql.com/doc/refman/8.0/en/server-system-variables.html#sysvar_max_connections
- node-postgres — Pooling: https://node-postgres.com/features/pooling · API: https://node-postgres.com/apis/pool
- HikariCP — Configuration: https://github.com/brettwooldridge/HikariCP#gear-configuration-knobs-baby
- HikariCP — About Pool Sizing: https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing
- Go — Quản lý connection trong `database/sql`: https://go.dev/doc/database/manage-connections
- PgBouncer — Configuration (`pool_mode`, `max_prepared_statements`): https://www.pgbouncer.org/config.html · Features/limitations: https://www.pgbouncer.org/features.html
- AWS — RDS Proxy pinning: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy-pinning.html
