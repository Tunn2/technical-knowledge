# Database Indexes

> **Mental model một dòng:** Index là một cấu trúc dữ liệu riêng, được sắp xếp
> sẵn (thường là B+tree), ánh xạ giá trị cột → vị trí row, giúp database nhảy
> thẳng tới các row cần tìm chỉ với vài lần đọc page thay vì quét cả table —
> đổi lại tốn thêm disk và làm write chậm hơn.

Chủ đề liên quan:
N+1 query problem (`../n-plus-one/`, dự kiến) ·
Query planner / EXPLAIN (`../query-planning/`, dự kiến) ·
[Database Transactions](../transactions/vi.md) · MVCC (`../mvcc/`, dự kiến) ·
[GraphQL](../../backend/graphql/vi.md) (resolver là nguồn phổ biến của các lookup không có index) ·
[Connection Pooling](../connection-pooling/vi.md) (query nhanh hơn thì giữ connection trong pool ngắn hơn)

---

## 1. Index là gì?

**Database index** là một cấu trúc dữ liệu phụ mà database tự đồng bộ với
table, được tổ chức sao cho có thể tìm row theo giá trị của một hoặc nhiều cột
**mà không phải đọc từng row**.

Ví dụ cuốn sách vẫn là cách hình dung chuẩn nhất:

- **Table** là các trang sách, nội dung nằm theo thứ tự được viết ra.
- **Index** là phần mục lục tra cứu ở cuối sách: `"MVCC" → tr. 212, 318`.
- Bạn tra từ khoá (nhanh vì đã sắp xếp), rồi lật tới đúng trang.

Ở hầu hết database quan hệ (PostgreSQL, MySQL/InnoDB, SQL Server, Oracle,
SQLite), loại index mặc định là **B-tree** — thực tế là biến thể **B+tree**,
trong đó mọi key nằm ở leaf page và các leaf được nối với nhau.

## 2. Tại sao nó ra đời?

Không có index, cách duy nhất để trả lời

```sql
SELECT * FROM users WHERE email = 'alice@example.com';
```

là **sequential scan** (full table scan): đọc mọi page của table, kiểm tra
mọi row. Độ phức tạp O(n). Với 50 triệu user, nghĩa là phải đọc hàng GB dữ
liệu chỉ để trả về một row.

Database lưu dữ liệu theo các **page** kích thước cố định (8 KB ở PostgreSQL,
mặc định 16 KB ở InnoDB). I/O với disk và cache diễn ra theo từng page, nên
chi phí thật của một query xấp xỉ *số page nó phải chạm vào*. Index sinh ra để
giảm con số đó từ "tất cả" xuống "vài cái".

## 3. Nó giải quyết vấn đề gì?

| Không có index                           | Có index phù hợp                                     |
|------------------------------------------|------------------------------------------------------|
| `WHERE col = ?` quét mọi row             | ~3–4 lần đọc page để tới đúng leaf                   |
| `ORDER BY col LIMIT 10` phải sort tất cả | Đọc 10 entry đầu — vốn đã sắp xếp                    |
| Range `WHERE created_at > ?` quét tất cả | Seek tới điểm bắt đầu, đi tiếp qua các leaf page     |
| Check unique khi insert phải quét table  | Lookup trên unique index (chính là cách `UNIQUE` chạy)|
| Join theo `orders.user_id` quét mỗi lần  | Mỗi row bên ngoài chỉ cần một index lookup rẻ        |

Index cũng dùng để enforce constraint: `PRIMARY KEY` và `UNIQUE` được hiện
thực *bằng* unique index.

## 4. Nó hoạt động như thế nào?

### 4.1 Mental model đơn giản

Một danh sách đã sắp xếp gồm các cặp `(giá trị, con trỏ tới row)`. Vì đã sắp
xếp nên có thể binary search thay vì quét tuần tự.

```
index trên users(email)               table (heap) — không theo thứ tự
-------------------------             -----------------------------
alice@example.com  → row 7    ───►    row 7: id=7, alice@..., ...
bob@example.com    → row 2
carol@example.com  → row 9
...
```

### 4.2 Cơ chế thực tế — B+tree

Mảng đã sắp xếp đọc thì tốt nhưng insert thì tệ (phải dời hàng triệu phần
tử). **B+tree** giữ dữ liệu luôn sắp xếp *và* update rẻ bằng cách chia thành
các page, xếp thành một cây thấp và rộng:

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
  pages      mỗi entry = (key, con trỏ tới row)   các leaf nối thành linked list
```

Các tính chất quan trọng:

- **Fan-out rộng.** Mỗi page 8–16 KB chứa hàng trăm key, nên mỗi tầng nhân
  sức chứa lên hàng trăm lần. Cây cao 3–4 tầng đủ quản lý hàng trăm triệu
  row. Chi phí lookup = chiều cao cây ≈ 3–4 lần đọc page, và các tầng trên
  gần như luôn nằm sẵn trong memory.
- **Cân bằng.** Mọi leaf có cùng độ sâu. Insert làm tràn page sẽ **split**
  page đó và đẩy một separator key lên trên; cây lớn lên từ root.
- **Leaf được nối với nhau.** Range scan và `ORDER BY` chỉ cần tìm key đầu
  tiên rồi đi ngang qua các leaf — không phải đi lại từ root.

### 4.3 Từng bước: một lookup có dùng index

```sql
SELECT id, name FROM users WHERE email = 'kim@example.com';
```

1. **Planner** thấy có index trên `email`, ước tính có 1 row khớp (dựa vào
   statistics của table), và chọn *Index Scan*.
2. **Đi xuống cây**: root page → so sánh `'kim…'` với các separator key →
   chọn nhánh con → internal page → … → leaf page. (~3 lần đọc page, thường
   đã có trong cache.)
3. **Tìm entry** trong leaf: `('kim@example.com', TID (4521, 3))`
   — ở PostgreSQL, TID là (số heap page, slot của item).
4. **Lấy row** từ table tại vị trí đó (thêm 1 lần đọc page), vì index chỉ
   chứa `email`, không có `id` hay `name`.
5. **Kiểm tra visibility** (MVCC): row version này có visible với transaction
   của mình không? Nếu có thì trả về.

Tổng cộng: ~4–5 lần đọc page thay vì toàn bộ table.

### 4.4 Heap table vs clustered index (implementation detail)

Con trỏ trong index trỏ tới đâu phụ thuộc vào engine:

```
PostgreSQL (heap table)                     MySQL InnoDB (clustered index)
--------------------------                  ------------------------------
table = các heap page không thứ tự          table CHÍNH LÀ B+tree theo PRIMARY KEY
mọi index → TID (vị trí vật lý)             leaf của PK index chứa nguyên row
                                            leaf của secondary index → giá trị PK
lookup qua secondary index:                 lookup qua secondary index:
  index → TID → heap page                     secondary index → giá trị PK
                                              → đi xuống PK index → row
```

Hệ quả ở InnoDB:

- Lookup theo primary key là đường nhanh nhất (row nằm ngay trong leaf).
- Mọi secondary index đều lưu một bản sao của PK, nên PK "to" (ví dụ chuỗi
  dài) làm phình tất cả các index.
- PK ngẫu nhiên (UUIDv4) insert rải rác khắp clustered tree, gây page split
  và cache locality kém; key tăng dần (auto-increment, UUIDv7) chỉ append vào
  mép phải. Điều này cũng ảnh hưởng tới B-tree index trên giá trị ngẫu nhiên
  ở PostgreSQL, dù nhẹ hơn.

### 4.5 Write: cái giá của index

Mỗi `INSERT` phải thêm entry vào **mọi** index của table. `DELETE` và
`UPDATE` cũng phải bảo trì chúng (chi tiết khác nhau theo engine: PostgreSQL
tạo row version mới và có thể bỏ qua việc update index nhờ **HOT update** khi
không cột nào có index bị đổi và page còn chỗ trống).

Vậy mỗi index sẽ:

- tốn disk và memory của buffer cache,
- tăng write amplification (nhiều page bị dirty hơn, nhiều WAL/redo log hơn),
- tăng việc cho `VACUUM` (PostgreSQL) / purge (InnoDB).

## 5. Các khái niệm cốt lõi

### 5.1 Selectivity và tại sao planner có thể bỏ qua index của bạn

**Selectivity** = tỉ lệ row mà điều kiện khớp. Index thắng khi tỉ lệ này
nhỏ. Nếu `WHERE status = 'active'` khớp 90% số row, việc nhảy qua lại giữa
index và table cho từng row (random I/O) *chậm hơn* một lần sequential scan,
nên cost-based planner chọn Seq Scan. Đó là hành vi đúng, không phải bug.

PostgreSQL còn có phương án ở giữa, **Bitmap Index Scan → Bitmap Heap Scan**:
gom tất cả TID khớp từ index, sắp xếp theo page, rồi đọc mỗi page cần thiết
đúng một lần.

### 5.2 Composite index (nhiều cột) và quy tắc leftmost prefix

Index trên `(a, b, c)` được sắp theo `a`, rồi `b` trong cùng giá trị `a`, rồi
`c`. Giống danh bạ sắp theo (họ, tên):

| Điều kiện query                       | Dùng index hiệu quả không?                     |
|---------------------------------------|------------------------------------------------|
| `a = 1`                               | ✅ prefix                                       |
| `a = 1 AND b = 2`                     | ✅ prefix                                       |
| `a = 1 AND b = 2 AND c > 5`           | ✅ equality trên a,b rồi range trên c           |
| `a = 1 AND c = 3`                     | ⚠️ seek theo `a`, lọc `c` trong khoảng đó       |
| `b = 2`                               | ❌ thường là không (thiếu cột đầu)              |
| `a > 1 AND b = 2`                     | ⚠️ range trên `a` — `b` không thu hẹp được seek |

Quy tắc chọn thứ tự cột: **cột so sánh bằng (equality) trước, rồi tới cột
range hoặc cột sort**.

Lưu ý: một số engine có **skip scan** khi cột đầu có ít giá trị phân biệt
(MySQL 8.0.13+, PostgreSQL 18+ với B-tree). Đừng thiết kế dựa vào nó — coi
như điểm cộng thôi.

### 5.3 Covering index / index-only scan

Nếu index chứa mọi cột mà query cần, database có thể bỏ qua bước lookup vào
table.

```sql
-- PostgreSQL 11+: INCLUDE thêm các cột payload (không phải key) vào leaf
CREATE INDEX orders_user_created_idx
  ON orders (user_id, created_at) INCLUDE (total);

SELECT created_at, total FROM orders WHERE user_id = 42;  -- Index Only Scan
```

Ở PostgreSQL, index-only scan vẫn phải xác nhận visibility; nó chỉ bỏ qua
heap được với các page được đánh dấu all-visible trong **visibility map**
(do VACUUM duy trì). Ở InnoDB, mọi secondary index đều ngầm "cover" các cột PK.

### 5.4 Các biến thể index khác

| Biến thể             | Ví dụ                                                       | Dùng khi                                  |
|----------------------|-------------------------------------------------------------|-------------------------------------------|
| Unique               | `CREATE UNIQUE INDEX ON users (email);`                     | Enforce tính duy nhất                      |
| Partial (PostgreSQL) | `... ON orders (created_at) WHERE status = 'pending';`      | Query luôn nhắm vào một tập con nhỏ        |
| Expression           | `... ON users (lower(email));`                              | Query lọc theo hàm của một cột             |
| Descending / hỗn hợp | `... ON posts (user_id, created_at DESC);`                  | `ORDER BY` với chiều sort khác nhau        |

### 5.5 Các loại index khác (ngoài B-tree)

| Loại          | Phù hợp cho                                              | Engine ví dụ            |
|---------------|----------------------------------------------------------|-------------------------|
| B-tree        | `=`, `<`, `>`, `BETWEEN`, `ORDER BY`, `LIKE 'x%'`        | Mọi nơi (mặc định)      |
| Hash          | Chỉ equality                                             | PostgreSQL, MySQL MEMORY|
| GIN           | "Chứa": key của JSONB, array, full-text search           | PostgreSQL              |
| GiST / SP-GiST| Hình học, range, nearest-neighbor                        | PostgreSQL (PostGIS)    |
| BRIN          | Table cực lớn, có thứ tự tự nhiên (dữ liệu time append-only) | PostgreSQL          |
| LSM-tree      | Workload ghi nhiều (là cấu trúc của cả storage)          | RocksDB, Cassandra      |

## 6. Ví dụ thực tế (PostgreSQL)

### 6.1 Trước và sau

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

Khi chưa có index (output minh hoạ, số liệu sẽ khác):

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

Sau khi có index:

```
Limit  (actual time=0.04..0.09 rows=20 loops=1)
  ->  Index Scan using orders_user_created_idx on orders  (actual time=0.04..0.08 rows=20 loops=1)
        Index Cond: (user_id = 42)
```

Không còn node Sort: index đã trả row theo đúng thứ tự cần, và `LIMIT` dừng
sau 20 entry.

### 6.2 Những query âm thầm không dùng được index

```sql
-- Có index trên users(email)

WHERE lower(email) = 'alice@x.com'   -- ❌ áp hàm lên cột
                                     --    sửa: index ON users (lower(email))

WHERE email LIKE '%@gmail.com'       -- ❌ wildcard ở đầu: không có prefix để seek
                                     --    sửa: expression index với reverse(), hoặc pg_trgm + GIN

WHERE created_at::date = '2026-11-17'  -- ❌ cast trên cột
WHERE created_at >= '2026-11-17'       -- ✅ viết lại thành range
  AND created_at <  '2026-11-18'

WHERE user_id = '42'                 -- ở PostgreSQL thường ổn (literal được ép kiểu);
                                     -- nhưng ở MySQL, so cột VARCHAR với số sẽ phải convert
                                     -- từng row và bỏ qua index
```

Lưu ý: ở PostgreSQL, `LIKE 'abc%'` chỉ dùng được B-tree nếu cột dùng
collation `C` hoặc index dùng `text_pattern_ops`.

### 6.3 Từ code ứng dụng (Node.js)

```js
// Endpoint điển hình: liệt kê đơn hàng gần đây của một user.
// Query này nhanh chỉ vì có index orders(user_id, created_at DESC).
const { rows } = await pool.query(
  `SELECT id, total, created_at
     FROM orders
    WHERE user_id = $1
    ORDER BY created_at DESC
    LIMIT 20`,
  [userId],
);
```

## 7. Ứng dụng thực tế ở backend

- **Foreign key.** PostgreSQL **không** tự tạo index cho cột tham chiếu
  (`orders.user_id`); InnoDB thì có. Thiếu index trên FK làm join chậm và
  `DELETE` ở bảng cha chậm (mỗi lần delete phải kiểm tra bảng con).
- **Keyset (cursor) pagination** dựa vào index:
  `WHERE (created_at, id) < ($1, $2) ORDER BY created_at DESC, id DESC LIMIT 20`
  vẫn nhanh ở trang 10.000, khác hẳn `OFFSET 200000`.
- **Business rule về tính duy nhất** ("mỗi user chỉ có một subscription
  active") → partial unique index:
  `CREATE UNIQUE INDEX ON subscriptions (user_id) WHERE status = 'active';`
- **Job queue trên Postgres** (`SELECT ... FOR UPDATE SKIP LOCKED`) cần index
  trên điều kiện "ready", thường là partial index.
- **Migration trên table lớn.** `CREATE INDEX` thông thường ở PostgreSQL chặn
  write suốt thời gian build; hãy dùng `CREATE INDEX CONCURRENTLY` (chậm hơn,
  không chạy được trong transaction, có thể để lại index `INVALID` nếu lỗi).
- **Tìm chỗ cần index:** `pg_stat_statements` để tìm query chậm nhất,
  `pg_stat_user_indexes.idx_scan = 0` để tìm index không dùng, MySQL slow
  query log.

## 8. So sánh với các khái niệm liên quan

| Khái niệm               | Quan hệ với index                                                       |
|-------------------------|-------------------------------------------------------------------------|
| Primary key             | Là constraint; được hiện thực bằng unique index (clustered ở InnoDB)    |
| Sort / `ORDER BY`       | Index phù hợp giúp bỏ bước sort                                         |
| Cache (Redis)           | Tránh luôn việc chạy query; index làm bản thân query rẻ                 |
| Partitioning            | Chia table để scan chạm ít partition hơn; bổ trợ cho index              |
| Materialized view       | Tính trước kết quả query nặng; bản thân nó cũng có thể đánh index       |
| Search engine (Elastic) | Inverted index cho full-text relevance; B-tree dành cho key chính xác/range |
| Hash map                | Equality O(1) nhưng không có thứ tự/range — lý do B-tree là mặc định    |

## 9. Những hiểu lầm phổ biến

- **"Càng nhiều index càng nhanh."** Read có thể nhanh hơn; nhưng mọi write
  phải trả giá cho mọi index, và index không dùng vẫn tốn memory, WAL, thời
  gian vacuum.
- **"Đánh index riêng cho từng cột."** `(a)` + `(b)` không phải `(a, b)`.
  Engine có thể kết hợp chúng (bitmap AND, index merge) nhưng composite index
  thường tốt hơn nhiều cho `WHERE a = ? AND b = ?`.
- **"Có index thì query sẽ dùng."** Planner chọn theo chi phí ước tính.
  Selectivity thấp, statistics cũ (`ANALYZE`), hàm trên cột, hoặc lệch kiểu
  dữ liệu đều dẫn tới Seq Scan.
- **"Thấy Seq Scan trong EXPLAIN là xấu."** Với table nhỏ hoặc query trả về
  phần lớn số row, đó là plan đúng.
- **"Cột ít giá trị phân biệt thì không đáng đánh index."** Index trên cột
  boolean vô dụng nếu tỉ lệ 50/50, nhưng rất tốt nếu bạn luôn query 0,1% còn
  lại (`WHERE is_flagged`) — và partial index còn tốt hơn nữa.
- **"Lookup qua index là O(1)."** B-tree là O(log n) — nhưng fan-out hàng
  trăm nên log n chỉ khoảng 3–4, *cảm giác* như hằng số.
- **"Thứ tự cột trong composite index không quan trọng."** Rất quan trọng
  (xem quy tắc leftmost prefix).

## 10. Góc nhìn backend

Checklist thực tế:

1. **Đánh index theo query, không theo schema.** Bắt đầu từ các pattern
   `WHERE` / `JOIN` / `ORDER BY` thật của các endpoint nóng.
2. **Luôn `EXPLAIN ANALYZE`** query đáng ngờ; tìm Seq Scan trên table lớn,
   "Rows Removed by Filter" lớn, và node Sort.
3. **Thứ tự composite:** cột equality → cột range/sort.
   Thiết kế một index phục vụ được `WHERE user_id = ? ORDER BY created_at`.
4. **Đánh index cho cột foreign key** ở PostgreSQL.
5. **Giữ query sargable** — đừng bọc cột có index trong hàm/cast; viết lại
   thành range hoặc tạo expression index.
6. **Để ý các table ghi nhiều**; drop index có `idx_scan = 0` sau khi chắc
   chắn chúng không đứng sau constraint hay phục vụ query trên replica.
7. **Dùng `CREATE INDEX CONCURRENTLY`** (Postgres) / online DDL (MySQL) trong
   migration production.
8. **Ưu tiên key tăng dần** (bigint identity, UUIDv7) làm primary key cho
   table insert nhiều, nhất là ở InnoDB.

## 11. Tóm tắt / mental model

```
Mental model đơn giản : mục lục tra cứu cuối sách — key đã sắp xếp trỏ tới trang.
Cơ chế thực tế        : B+tree gồm các page kích thước cố định; đi từ root → leaf mất
                        ~3–4 lần đọc page, rồi lấy row (trừ khi index cover query);
                        leaf được nối với nhau nên range và ORDER BY là đi tuần tự.
Implementation detail : Postgres: heap + TID, visibility map, HOT update, bitmap scan;
                        InnoDB: clustered PK, secondary index lưu giá trị PK; page
                        8 KB / 16 KB; planner chọn plan theo chi phí ước tính.
Specification         : SQL standard định nghĩa constraint (PRIMARY KEY, UNIQUE) nhưng
                        không định nghĩa CREATE INDEX — loại index và cú pháp tuỳ vendor.
```

Nhớ ba câu này:

1. **Index đổi chi phí write và dung lượng lấy việc đọc ít page hơn.**
2. **B-tree được sắp xếp, nên phục vụ equality, range và ordering — trên
   leftmost prefix của các cột.**
3. **Planner mới là người quyết định; kiểm chứng bằng `EXPLAIN ANALYZE`,
   đừng dựa vào cảm giác.**

## Tài liệu tham khảo

- PostgreSQL — Indexes: https://www.postgresql.org/docs/current/indexes.html
- PostgreSQL — B-tree implementation: https://www.postgresql.org/docs/current/btree.html
- PostgreSQL — Index-only scans: https://www.postgresql.org/docs/current/indexes-index-only-scans.html
- PostgreSQL — Using EXPLAIN: https://www.postgresql.org/docs/current/using-explain.html
- MySQL — Clustered and secondary indexes: https://dev.mysql.com/doc/refman/8.0/en/innodb-index-types.html
- MySQL — How MySQL uses indexes: https://dev.mysql.com/doc/refman/8.0/en/mysql-indexes.html
- Use The Index, Luke (Markus Winand): https://use-the-index-luke.com/
