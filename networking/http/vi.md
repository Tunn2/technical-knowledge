# HTTP (HyperText Transfer Protocol)

> **Mental model một dòng:** HTTP là một protocol **request/response** không
> giữ trạng thái (stateless): client gửi *method* + *target* + *header* + *body*
> (tuỳ chọn), server trả về *status code* + *header* + *body* (tuỳ chọn). Hãy
> tách nó thành hai tầng trong đầu: **semantics** (method, status code, header
> *có nghĩa là gì*, giống nhau ở mọi version) và **wire format** (các message
> đó được đóng khung trên connection ra sao: text ở HTTP/1.1, binary frame ở
> HTTP/2 và HTTP/3).

Chủ đề liên quan:
[gRPC](../grpc/vi.md) (RPC framework chạy trên HTTP/2) ·
[GraphQL](../../backend/graphql/vi.md) (thường là một endpoint `POST /graphql` qua HTTP) ·
[Idempotency](../../distributed-systems/idempotency/vi.md) (method HTTP nào retry được an toàn) ·
[Event Loop](../../runtime/event-loop/vi.md) (Node.js phục vụ nhiều HTTP connection trên một thread thế nào) ·
[Connection Pooling](../../database/connection-pooling/vi.md) (cùng ý tưởng với HTTP keep-alive, nhưng cho DB connection) ·
TCP (`../tcp/`, dự kiến) · TLS / HTTPS (`../tls/`, dự kiến) · DNS (`../dns/`, dự kiến) ·
REST (`../../backend/rest/`, dự kiến) · HTTP caching (`../http-caching/`, dự kiến) ·
WebSockets (`../websockets/`, dự kiến)

---

## 1. Nó là gì?

HTTP là protocol tầng application mà gần như mọi backend đều nói: browser,
mobile app, service gọi service, webhook, load balancer, CDN, gRPC.

Một lượt trao đổi HTTP/1.1 hoàn chỉnh chỉ là text chạy trên một TCP
connection:

```
Request (client → server)                  Response (server → client)
──────────────────────────                 ──────────────────────────
GET /users/42 HTTP/1.1          ← request line    HTTP/1.1 200 OK               ← status line
Host: api.example.com           ← header          Content-Type: application/json
Accept: application/json                          Content-Length: 25
Authorization: Bearer eyJ...                      Cache-Control: no-cache
                                ← dòng trống                                    ← dòng trống
                                ← (không body)    {"id":42,"name":"Ada"}        ← body
```

Mọi HTTP message đều có cùng một hình dạng:

```
start line      (request line hoặc status line)
header field    (name: value, mỗi dòng một cái)
dòng trống      (CRLF)
body            (tuỳ chọn; độ dài phải xác định được, xem §4.3)
```

## 2. Tại sao nó tồn tại?

HTTP ra đời đầu những năm 1990 (Tim Berners-Lee ở CERN) để lấy các tài liệu
hypertext. Nó thắng thế vượt xa mục đích đó vì cho bạn miễn phí:

- Một **uniform interface**: cùng một nhóm method (`GET`, `POST`, `PUT`,
  `DELETE`, ...) dùng cho mọi resource, nên các công cụ chung (curl, browser,
  proxy, cache, load balancer, API gateway) làm việc được với *bất kỳ*
  service HTTP nào mà không cần biết business logic của nó.
- **Message tự mô tả**: header cho biết body là gì (`Content-Type`), dài bao
  nhiêu (`Content-Length`), có cache được không (`Cache-Control`), ai đang hỏi
  (`Authorization`).
- **Intermediary**: proxy, CDN, load balancer đứng ở giữa và hiểu đủ về
  message để route, cache, nén hay từ chối nó.

## 3. Nó giải quyết vấn đề gì?

TCP thuần chỉ cho bạn một **byte stream** tin cậy giữa hai máy, không hơn.
Nó không cho biết một message kết thúc ở đâu, message nghĩa là gì, có lỗi
không, hay có retry được an toàn không. Ứng dụng nào cũng sẽ phải tự chế
protocol riêng cho mấy chuyện đó.

HTTP chuẩn hoá các câu trả lời:

| Câu hỏi                                       | Câu trả lời của HTTP                                |
|-----------------------------------------------|-----------------------------------------------------|
| Message bắt đầu và kết thúc ở đâu?            | Start line + header + `Content-Length` / chunked    |
| Client muốn gì?                               | Method + target URI                                 |
| Có thành công không? Nếu không, lỗi của ai?   | Lớp status code (2xx / 4xx / 5xx)                   |
| Dữ liệu ở format gì?                          | `Content-Type`, content negotiation (`Accept`)      |
| Retry cái này có an toàn không?               | Semantics của method: safe / idempotent             |
| Dùng lại response này được không?             | Header caching (`Cache-Control`, `ETag`)            |
| Site nào trên IP này?                         | Header `Host` (virtual hosting)                     |

## 4. Nó hoạt động thế nào?

### 4.1 Mental model đơn giản

"Một lá thư và một lá thư trả lời." Client gửi thư (request) nói *muốn làm
gì* với *resource nào*. Server gửi lại thư trả lời (response) kèm *status
code* cho biết kết quả. Mỗi lá thư độc lập: server không nhớ các lá thư trước
(stateless), trừ khi chính lá thư mang theo lời nhắc (cookie hoặc token).

### 4.2 Cơ chế thực tế: một request trên HTTP/1.1

```
client                                                        server
  │ DNS: api.example.com → 93.184.216.34                         │
  │──── TCP handshake (SYN, SYN-ACK, ACK) ─────────────────────▶│  1 round trip
  │──── TLS handshake (chỉ HTTPS) ─────────────────────────────▶│  thêm 1 round trip (TLS 1.3)
  │──── "GET /users/42 HTTP/1.1\r\nHost: ...\r\n\r\n" ─────────▶│
  │                                       parse, route, handler │
  │◀─── "HTTP/1.1 200 OK\r\nContent-Length: 25\r\n\r\n{...}" ───│
  │                                                             │
  │  connection vẫn mở (keep-alive) cho request kế tiếp         │
```

Thiết lập connection tốn một hoặc vài round trip *trước khi* gửi được byte
HTTP nào. Đó là lý do việc tái sử dụng connection (§4.4) quan trọng đến vậy.

### 4.3 Cơ chế thực tế: đóng khung message (framing)

TCP là stream, nên bên nhận phải biết body kết thúc ở đâu. HTTP/1.1 có đúng
ba cách (RFC 9112 §6):

```
1. Content-Length: 25         → đọc đúng 25 BYTE sau dòng trống
2. Transfer-Encoding: chunked → đọc từng chunk "<size hex>\r\n<data>\r\n" tới chunk size 0
3. Không có cả hai (chỉ response) → đọc tới khi server đóng connection
```

- `Content-Length` đếm **byte**, không phải ký tự. `"xin chào"` có 8 ký tự
  nhưng 9 byte trong UTF-8. Đếm sai sẽ cắt cụt body và để lại byte thừa trên
  connection (Bài 3 của phần bài tập).
- **Chunked** cho phép server bắt đầu gửi trước khi biết tổng kích thước
  (streaming, export lớn, server-sent events).
- Framework thường tự tính giúp bạn. Bug xuất hiện khi bạn tự set
  `Content-Length` bằng tay.

### 4.4 Cơ chế thực tế: connection

```
HTTP/1.0 (mặc định)    HTTP/1.1 keep-alive         HTTP/2                   HTTP/3
mỗi conn một request   nhiều request, lần lượt     nhiều request cùng lúc,  như HTTP/2 nhưng chạy
                       từng cái, trên mỗi conn      ghép thành stream trên   trên QUIC (UDP), không TCP
                                                    MỘT TCP connection
conn: [req1/res1]      conn: [r1][r2][r3]           conn: [frame r1 r2 r3 xen kẽ]
conn: [req2/res2]
```

- **HTTP/1.1** mặc định giữ connection mở (persistent connection). Nhưng trên
  một connection, response trả về **theo thứ tự**, từng cái một: một response
  chậm chặn những cái phía sau (*head-of-line blocking*). Browser lách bằng
  cách mở nhiều connection tới một host (thường là 6).
- **HTTP/2** chia message thành binary frame có stream ID, nên nhiều request
  dùng chung một connection đồng thời. Header được nén (HPACK). Nhưng nó vẫn
  chạy trên TCP: mất một packet là *mọi* stream phải chờ tới khi packet đó
  được gửi lại (head-of-line blocking ở tầng TCP).
- **HTTP/3** chạy trên QUIC (trên UDP), nơi mỗi stream được giao độc lập, nên
  mất packet chỉ làm kẹt stream của chính nó. QUIC cũng gộp handshake của
  transport và TLS làm một.

### 4.5 Specification: semantics vs wire format

Từ 2022, bộ spec HTTP được tách đúng theo mental model ở trên:

| RFC      | Nội dung                                                                |
|----------|-------------------------------------------------------------------------|
| RFC 9110 | **HTTP Semantics**: method, status code, header, content negotiation, conditional request. Dùng chung cho mọi version. |
| RFC 9111 | HTTP Caching                                                            |
| RFC 9112 | Wire format của HTTP/1.1: cú pháp message, framing, connection          |
| RFC 9113 | HTTP/2                                                                  |
| RFC 9114 | HTTP/3                                                                  |

Vì vậy `404 Not Found` hay "PUT là idempotent" có cùng ý nghĩa ở HTTP/1.1, 2
và 3. Chỉ có byte trên đường truyền là khác. Code handler của bạn không đổi
khi load balancer nâng phía client lên HTTP/2.

## 5. Các khái niệm cốt lõi

### 5.1 Method

| Method    | Ý nghĩa (RFC 9110)                              | Safe | Idempotent | Body thường gặp |
|-----------|-------------------------------------------------|------|------------|-----------------|
| `GET`     | Lấy representation của resource                 | ✅   | ✅         | không           |
| `HEAD`    | Như GET, chỉ lấy header                         | ✅   | ✅         | không           |
| `OPTIONS` | Hỗ trợ method/option nào (CORS preflight)       | ✅   | ✅         | không           |
| `POST`    | Xử lý nội dung này (tạo mới, thực hiện action, ...) | ❌ | ❌       | có              |
| `PUT`     | Thay state của resource bằng cái này            | ❌   | ✅         | có              |
| `PATCH`   | Sửa một phần resource (RFC 5789)                | ❌   | ❌ (không đảm bảo) | có      |
| `DELETE`  | Xoá resource                                    | ❌   | ✅         | thường không    |

- **Safe** = client không yêu cầu thay đổi state (chỉ đọc, theo hợp đồng).
  Crawler, link prefetcher và cache coi như method safe thì gọi thoải mái.
- **Idempotent** = gửi N lần có cùng hiệu ứng dự định như gửi một lần.
  Client, proxy và thư viện có thể **tự động retry** request idempotent sau
  lỗi network. Xem [Idempotency](../../distributed-systems/idempotency/vi.md)
  để biết cách làm `POST` retry được an toàn.

### 5.2 Status code

| Lớp | Ý nghĩa                 | Hay gặp                                                                     |
|-----|-------------------------|-----------------------------------------------------------------------------|
| 1xx | Thông tin               | `100 Continue`, `101 Switching Protocols` (upgrade lên WebSocket)           |
| 2xx | Thành công              | `200 OK`, `201 Created`, `202 Accepted`, `204 No Content`                   |
| 3xx | Chuyển hướng / không đổi | `301`/`308` vĩnh viễn, `302`/`307` tạm thời, `304 Not Modified`            |
| 4xx | Lỗi **phía client**: đừng retry y nguyên | `400`, `401` (chưa xác thực), `403` (không được phép), `404`, `409 Conflict`, `412 Precondition Failed`, `422`, `429 Too Many Requests` |
| 5xx | Lỗi **phía server**: có thể đáng retry | `500`, `502 Bad Gateway`, `503 Service Unavailable`, `504 Gateway Timeout` |

Máy móc hành động dựa trên lớp status: monitoring đếm 5xx là lỗi, retry
policy retry 5xx/429 nhưng không retry 4xx, `fetch()` chỉ set `res.ok` cho
2xx, `curl -f` fail khi ≥ 400, load balancer đánh dấu backend không khoẻ khi
gặp 5xx.

### 5.3 Header gặp hằng ngày

| Header                         | Mục đích                                                      |
|--------------------------------|---------------------------------------------------------------|
| `Host`                         | Site/domain nào; bắt buộc ở HTTP/1.1 (`:authority` ở h2/h3)   |
| `Content-Type`                 | Format của body (`application/json; charset=utf-8`)           |
| `Content-Length` / `Transfer-Encoding` | Framing của body (§4.3)                               |
| `Accept`, `Accept-Encoding`    | Client xử lý được gì (content negotiation, gzip/br)           |
| `Authorization`                | Credential (`Bearer <token>`, `Basic ...`)                    |
| `Cookie` / `Set-Cookie`        | State phía client mà browser tự động gửi lại                  |
| `Cache-Control`, `ETag`, `If-None-Match`, `If-Match` | Caching và conditional request          |
| `Connection`, `Keep-Alive`     | Quản lý connection ở HTTP/1.1 (bị cấm ở HTTP/2)               |
| `Location`                     | Resource mới nằm ở đâu (`201`) hoặc đi đâu (`3xx`)            |
| `Retry-After`                  | Khi nào retry (`429`, `503`)                                  |
| `X-Forwarded-For` / `Forwarded`| IP gốc của client, do proxy thêm vào                          |

**Tên header không phân biệt hoa thường** (`content-type` = `Content-Type`).
HTTP/2 và HTTP/3 gửi tên header ở dạng chữ thường.

### 5.4 Stateless

Mỗi request phải mang đủ mọi thứ server cần để hiểu nó. Server vẫn có thể
*lưu* state (DB, session store), nhưng *protocol* không gắn request 2 với
request 1, kể cả khi chung một connection. "Đã đăng nhập" được hiện thực bằng
việc client gửi lại cookie hoặc token trong mọi request. Nhờ vậy load balancer
mới gửi được các request liên tiếp tới các server khác nhau.

### 5.5 Conditional request (ETag)

```
GET /profile                         → 200, ETag: "v1", body
GET /profile  If-None-Match: "v1"    → 304 Not Modified, không body   (tiết kiệm băng thông)
PUT /profile  If-Match: "v1"         → 200 nếu vẫn là v1, ngược lại 412 (chống lost update)
```

`If-Match` cho bạn **optimistic concurrency control** ngay trên HTTP: hai
client cùng sửa một resource không thể âm thầm ghi đè lên nhau.

## 6. Ví dụ thực tế

### 6.1 Tự tay "nói" HTTP

```bash
# HTTP/1.1 là text: bạn gõ tay được
printf 'GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n' | nc example.com 80

# curl -v cho thấy cả hai chiều: "> " là cái bạn gửi, "< " là cái nhận về
curl -v https://example.com/ -o /dev/null
```

### 6.2 Một JSON endpoint tối thiểu mà đúng (Node.js, không framework)

```js
const http = require('node:http');

http.createServer((req, res) => {
  if (req.method === 'GET' && req.url === '/users/42') {
    const body = JSON.stringify({ id: 42, name: 'Ada' });
    res.writeHead(200, {
      'content-type': 'application/json; charset=utf-8',
      'content-length': Buffer.byteLength(body),   // đếm byte, không phải body.length
    });
    return res.end(body);
  }
  res.writeHead(404, { 'content-type': 'application/json' });
  res.end(JSON.stringify({ error: 'not found' }));
}).listen(3000);
```

### 6.3 Tạo một resource

```http
POST /orders HTTP/1.1
Host: api.example.com
Content-Type: application/json
Idempotency-Key: 6f1c...                       ← xem topic Idempotency

{"sku":"book","qty":1}
```

```http
HTTP/1.1 201 Created
Location: /orders/981
Content-Type: application/json

{"id":981,"sku":"book","qty":1,"status":"pending"}
```

### 6.4 Error response với body nhất quán

RFC 9457 định nghĩa `application/problem+json`, một dạng body lỗi chuẩn:

```http
HTTP/1.1 422 Unprocessable Content
Content-Type: application/problem+json

{"type":"https://example.com/errors/out-of-stock","title":"Out of stock",
 "status":422,"detail":"SKU 'book' has 0 units left"}
```

Status code cho máy biết *loại* lỗi; body cho người đọc biết chi tiết.

### 6.5 Rate limiting

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
```

Một client tử tế sẽ chờ 30 giây thay vì tiếp tục dội request vào server.

## 7. Ứng dụng thực tế trong backend

- **API public và nội bộ** (JSON kiểu REST qua HTTP), webhook, OAuth flow:
  tất cả đều là semantics của HTTP.
- **Load balancer / reverse proxy** (nginx, Envoy, AWS ALB) terminate TLS,
  đọc `Host` và path để route, thêm `X-Forwarded-For`, health-check backend
  bằng HTTP request, và đếm response 5xx.
- **CDN và cache** quyết định lưu gì dựa trên method, status code và
  `Cache-Control` / `ETag`.
- **gRPC** bên dưới là HTTP/2: mỗi RPC là một HTTP/2 stream với
  `POST /package.Service/Method` và `content-type: application/grpc`.
- **Client gọi service-to-service** tái sử dụng connection qua pool/agent
  (`http.Agent` của Node, undici, `http.Transport` của Go, `HttpClient` của
  Java).
- **Observability:** access log ghi method, path, status, latency; SLO thường
  là "% request không phải 5xx và nhanh hơn X ms".

## 8. So sánh với các khái niệm liên quan

| Khái niệm    | Quan hệ với HTTP                                                                                     |
|--------------|------------------------------------------------------------------------------------------------------|
| TCP          | Transport dưới HTTP/1.1 và HTTP/2. Byte stream tin cậy; không có ranh giới message, không có ý nghĩa. |
| QUIC         | Transport dưới HTTP/3. Chạy trên UDP, stream độc lập, TLS 1.3 tích hợp sẵn.                           |
| TLS / HTTPS  | HTTPS = HTTP chạy trong TLS. Cùng message HTTP, connection được mã hoá. Không phải protocol khác.     |
| REST         | Một *phong cách kiến trúc* tận dụng tốt uniform interface của HTTP. HTTP ≠ REST.                     |
| gRPC         | RPC framework dùng HTTP/2 làm transport, body là Protobuf.                                           |
| GraphQL      | Ngôn ngữ query thường gửi qua `POST /graphql`. Dùng rất ít semantics của HTTP (hay trả 200 cho mọi thứ). |
| WebSocket    | Bắt đầu bằng một HTTP request (`Upgrade`, `101 Switching Protocols`), sau đó thành message stream hai chiều, không còn là HTTP. |
| Server-Sent Events | Một HTTP response sống lâu, stream `text/event-stream`. Chỉ server → client.                   |

## 9. Hiểu lầm thường gặp

- **"HTTP và REST là một."** REST là tập ràng buộc kiến trúc; HTTP là
  protocol. Rất nhiều API HTTP không RESTful, và vậy cũng không sao.
- **"Cứ trả 200 rồi để lỗi trong body."** Khi đó `fetch().ok`, `curl -f`,
  retry policy, monitoring, health metric của load balancer và cache đều
  nghĩ request **thành công** (Bài 2). Dùng status code cho kết quả; dùng
  body cho chi tiết.
- **"Stateless nghĩa là server không có state."** Nó nghĩa là mỗi *request*
  tự đầy đủ. Server vẫn có database và session.
- **"HTTPS là protocol khác HTTP."** Nó là chính HTTP, chạy bên trong một TLS
  connection.
- **"HTTP/2 đã giải quyết head-of-line blocking."** Nó giải quyết ở tầng HTTP.
  Trên mạng hay mất packet, chính TCP vẫn chặn mọi stream. Đó là lý do HTTP/3
  chuyển sang QUIC.
- **"`Content-Length` là độ dài chuỗi."** Nó là số **byte** sau khi encode
  (Bài 3).
- **"GET không được có body."** Gửi thì *được*, nhưng RFC 9110 nói nội dung
  trong GET không có semantics được định nghĩa chung, và nhiều proxy, cache,
  thư viện sẽ bỏ hoặc từ chối nó. Đừng dựa vào nó.
- **"401 nghĩa là bị cấm."** `401 Unauthorized` thực ra là *chưa xác thực*
  (bạn là ai?). `403 Forbidden` mới là *đã xác thực nhưng không được phép*.
- **"PUT = update, POST = create."** Khác biệt thật sự là idempotency: `PUT`
  thay resource tại một URI mà client biết (idempotent); `POST` nhờ server
  xử lý gì đó (không idempotent). `PUT` vẫn tạo mới được; `POST` vẫn update
  được.

## 10. Góc nhìn backend

- **Chọn status code cho máy đọc.** Retry logic, alert và dashboard phụ thuộc
  vào nó: 4xx = bên gọi phải sửa gì đó, 5xx = chúng ta lỗi (retry có thể
  giúp), 429/503 + `Retry-After` = lùi lại.
- **Không bao giờ để thay đổi state nằm sau `GET`.** Prefetcher, crawler và
  proxy có retry sẽ kích hoạt nó.
- **Set timeout ở cả hai phía.** Client: connect timeout + timeout tổng cho
  request. Server: timeout cho header và cho request (Node có
  `server.headersTimeout` và `server.requestTimeout`), nếu không client chậm
  có thể giữ connection mãi.
- **Tái sử dụng connection cho các call đi ra.** Mỗi call một lần handshake
  TCP + TLS mới là thêm round trip latency và CPU. Từ Node.js 19+, `http.Agent`
  global dùng keep-alive mặc định; `fetch` (undici) cũng có pool connection.
- **Keep-alive timeout sau load balancer.** Nếu backend đóng connection rảnh
  *trước* load balancer, LB có thể gửi request lên đúng connection backend
  vừa đóng, và client thấy `502` lúc có lúc không. Quy tắc: idle timeout của
  backend > idle timeout của LB. (Mặc định `server.keepAliveTimeout` của Node
  là 5 s; idle timeout mặc định của AWS ALB là 60 s; hãy kiểm tra version và
  cấu hình của bạn.)
- **Giới hạn kích thước body.** Chặn kích thước request body, và stream
  response lớn (chunked) thay vì buffer hết vào memory.
- **Dùng `ETag` + `If-Match`** cho resource được nhiều client cùng sửa.
- **Khi nào KHÔNG nên dùng request/response HTTP thuần:**
  - Server cần đẩy nhiều message cho client liên tục → SSE hoặc WebSocket.
  - RPC nội bộ throughput rất cao, contract chặt → gRPC (vẫn là HTTP/2 bên
    dưới).
  - Việc fire-and-forget cần sống sót kể cả khi bên gọi chết → message queue.

## 11. Tóm tắt / mental model

```
Hai tầng:
  Semantics (RFC 9110, mọi version): method + target + header + body
                                     → status code + header + body
  Wire format:  HTTP/1.1 = text trên TCP, mỗi connection trả từng response một
                HTTP/2   = binary frame, nhiều stream ghép trên một TCP conn
                HTTP/3   = cùng ý tưởng trên QUIC/UDP, hết HOL blocking của TCP

Method:    safe (GET, HEAD) ⊂ idempotent (+ PUT, DELETE) ; POST/PATCH thì không
Status:    2xx ok · 3xx đi chỗ khác / không đổi · 4xx lỗi của bạn · 5xx lỗi của tôi
Framing:   Content-Length (đếm byte!) hoặc chunked
Stateless: mỗi request tự mang context của nó (cookie / token)
```

Nhớ một câu: **"HTTP là lá thư có phong bì chuẩn. Phong bì (method, status,
header) là thứ mọi proxy, cache và client đọc, nên hãy ghi sự thật lên phong
bì, đừng chỉ để trong thư."**

## 12. Bài tập thực hành

Mục tiêu: tận mắt thấy message HTTP thô, quan sát việc tái sử dụng connection,
rồi làm hỏng hai thứ mà việc hiểu sai HTTP gây ra trong backend thật (lỗi bị
giấu sau `200`, `Content-Length` sai), sửa chúng, và dùng `ETag` để chống lost
update. Thời gian: khoảng 1 giờ.

### Setup

Cần Node.js 18+, `curl`, và `nc` (netcat; có sẵn trên macOS và đa số bản
Linux). Không cần Docker.

```bash
mkdir http-lab && cd http-lab
```

`server.js`:

```js
const http = require('node:http');
const crypto = require('node:crypto');
const users = { 1: { id: 1, name: 'Ada' } };
let profile = { name: 'Ada', bio: 'hello' };
const etagOf = (s) => `"${crypto.createHash('sha1').update(s).digest('hex').slice(0, 16)}"`;

const server = http.createServer((req, res) => {
  const { pathname } = new URL(req.url, 'http://x');
  console.log(`${req.method} ${req.url}  (client port ${req.socket.remotePort})`);

  if (pathname === '/hello') {
    res.setHeader('content-type', 'text/plain');
    return res.end('hello\n');
  }

  // v1: "always 200, put errors in the body"
  if (pathname.startsWith('/v1/users/')) {
    const u = users[pathname.split('/')[3]];
    res.setHeader('content-type', 'application/json');
    return res.end(JSON.stringify(u ? { ok: true, data: u } : { ok: false, error: 'user not found' }));
  }

  // v2: the status code carries the outcome (Task 2 fix)
  if (pathname.startsWith('/v2/users/')) {
    const u = users[pathname.split('/')[3]];
    res.setHeader('content-type', 'application/json');
    res.statusCode = u ? 200 : 404;
    return res.end(JSON.stringify(u ?? { error: 'user not found' }));
  }

  // framing bug: hand-written Content-Length
  if (pathname === '/bad-length') {
    const body = JSON.stringify({ msg: 'xin chào' });
    res.writeHead(200, { 'content-type': 'application/json', 'content-length': body.length });
    return res.end(body);
  }

  // streaming: the server doesn't know the total size up front
  if (pathname === '/stream') {
    res.setHeader('content-type', 'text/plain');
    let i = 0;
    const t = setInterval(() => {
      res.write(`chunk ${++i}\n`);
      if (i === 3) { clearInterval(t); res.end(); }
    }, 300);
    return;
  }

  // conditional requests (Task 5)
  if (pathname === '/profile') {
    const body = JSON.stringify(profile);
    const etag = etagOf(body);
    res.setHeader('etag', etag);
    res.setHeader('cache-control', 'no-cache');
    if (req.method === 'GET' && req.headers['if-none-match'] === etag) {
      res.statusCode = 304;
      return res.end();
    }
    if (req.method === 'PUT') {
      if (req.headers['if-match'] && req.headers['if-match'] !== etag) {
        res.statusCode = 412;
        return res.end();
      }
      let raw = '';
      req.on('data', (c) => (raw += c));
      req.on('end', () => {
        profile = { ...profile, ...JSON.parse(raw) };
        const b = JSON.stringify(profile);
        res.setHeader('etag', etagOf(b));
        res.setHeader('content-type', 'application/json');
        res.end(b);
      });
      return;
    }
    res.setHeader('content-type', 'application/json');
    return res.end(body);
  }

  res.statusCode = 404;
  res.end();
});
server.listen(3300, () => console.log('listening on :3300'));
```

Chạy `node server.js` ở một terminal, dùng terminal khác để gõ lệnh. Server
log port TCP của client cho mỗi request, nhờ vậy bạn biết hai request có dùng
chung connection hay không.

### Bài 1 — Quan sát: HTTP chỉ là text trên một TCP connection (dễ)

1. Tự tay gửi một request:
   ```bash
   printf 'GET /hello HTTP/1.1\r\nHost: localhost\r\nConnection: close\r\n\r\n' | nc localhost 3300
   ```
2. Cùng request đó nhưng **không có** header `Host`. Rồi gửi dạng HTTP/1.0 không có `Host`:
   ```bash
   printf 'GET /hello HTTP/1.1\r\nConnection: close\r\n\r\n' | nc localhost 3300
   printf 'GET /hello HTTP/1.0\r\n\r\n' | nc localhost 3300
   ```
3. Hai request trong một lệnh curl, rồi xem log của server:
   ```bash
   curl -v http://localhost:3300/hello http://localhost:3300/hello
   ```
4. Streaming: `curl -v http://localhost:3300/stream`

<details><summary>Kết quả mong đợi</summary>

1. Một status line, các header, một dòng trống, rồi body:
   ```
   HTTP/1.1 200 OK
   content-type: text/plain
   Date: ...
   Connection: close
   Content-Length: 6

   hello
   ```
   `Content-Length: 6` = `hello` + `\n`. Node tự thêm `Date` và `Content-Length`.
2. HTTP/1.1 không có `Host` → `HTTP/1.1 400 Bad Request`. RFC 9112 yêu cầu server từ chối request HTTP/1.1 thiếu `Host`. HTTP/1.0 không bắt buộc, nên request thứ hai nhận `200`. (Phụ thuộc version: Node áp dụng điều này qua option `requireHostHeader` của server, mặc định `true` từ Node 20. Đã test trên Node 22.)
3. curl in `Re-using existing connection with host localhost` (câu chữ chính xác tuỳ version curl), và log server cho thấy **cùng một port client** cho cả hai request: một TCP connection, hai lượt trao đổi HTTP (keep-alive). Mỗi lệnh `curl` riêng biệt sẽ mở connection mới với port mới.
4. Response có `Transfer-Encoding: chunked` và không có `Content-Length`; ba dòng đến cách nhau ~300 ms. Server bắt đầu trả lời trước khi biết tổng kích thước.

</details>

### Bài 2 — Làm hỏng: lỗi bị giấu sau `200` (dễ)

`/v1/users/:id` trả `200` kèm `{"ok":false,...}` khi user không tồn tại. Hỏi
nó theo cách các *cỗ máy* khác nhau sẽ hỏi:

```bash
curl -s -o /dev/null -w '%{http_code}\n' localhost:3300/v1/users/9
curl -sf localhost:3300/v1/users/9; echo " exit=$?"     # -f: fail khi có lỗi HTTP, như script/CI hay dùng
node -e "fetch('http://localhost:3300/v1/users/9').then(r => console.log('ok:', r.ok, r.status))"
```

Cái nào nhận ra là có lỗi?

<details><summary>Kết quả mong đợi</summary>

Không cái nào cả:
```
200
{"ok":false,"error":"user not found"} exit=0
ok: true 200
```
Mọi thứ chỉ đọc phong bì HTTP đều nghĩ là thành công. Tương tự với tỉ lệ lỗi trong access log, dashboard SLO, bộ đếm 5xx của load balancer, retry policy của client, và mọi cache lưu response `200`. Chỉ code parse đúng cái format body riêng này mới biết là lỗi.

</details>

### Bài 3 — Làm hỏng: `Content-Length` sai (trung bình)

`/bad-length` set `Content-Length` bằng `body.length`.

```bash
curl -s localhost:3300/bad-length; echo
curl -v localhost:3300/bad-length localhost:3300/hello 2>&1 | grep -E 'content-length|Excess|Closing|Re-using|Connected'
printf 'GET /bad-length HTTP/1.1\r\nHost: x\r\n\r\nGET /hello HTTP/1.1\r\nHost: x\r\nConnection: close\r\n\r\n' | nc localhost 3300
node -e "fetch('http://localhost:3300/bad-length').then(r => r.json()).then(console.log, e => console.log('error:', e.message))"
```

Vì sao body bị cụt? Byte bị thiếu đã đi đâu?

<details><summary>Kết quả mong đợi</summary>

- curl in `{"msg":"xin chào"`, thiếu dấu `}` đóng.
- `body.length` là 18 (ký tự) nhưng body UTF-8 dài 19 **byte** (`à` chiếm 2 byte). Client đọc đúng 18 byte rồi dừng.
- Trong output của `nc`, dấu `}` thừa nằm ngay trước status line tiếp theo: `...chào"}HTTP/1.1 200 OK`. Trên một connection keep-alive, response kế tiếp không còn bắt đầu ở chỗ client mong đợi. curl phát hiện ra (`Excess found ... Closing connection`) và mở connection mới cho URL thứ hai thay vì tái sử dụng. Undici (`fetch`) cũng mở connection mới khi test. Một client hay proxy ngây thơ có thể parse sai response kế tiếp.
- `fetch` lỗi với `SyntaxError` của JSON, trông như bug của application chứ không phải bug HTTP. Vì vậy loại bug này rất khó debug.

</details>

### Bài 4 — Sửa cả hai bug (trung bình)

1. Sửa Bài 2 bằng cách dùng status code (đó là việc `/v2/users/:id` làm). Chạy lại ba lệnh trên với `/v2/users/9` và `/v2/users/1`.
2. Sửa `/bad-length` theo **hai** cách khác nhau, và xác nhận bằng `curl -v` rằng body đến đầy đủ và connection được tái sử dụng:
   - (a) tính độ dài cho đúng,
   - (b) hoàn toàn không set `Content-Length`.

   So sánh response header của (a) và (b).

<details><summary>Lời giải</summary>

1. `/v2/users/9` → `404`, `curl -f` thoát với mã `22`, `fetch` cho `ok: false 404`. `/v2/users/1` → `200` kèm user. Giờ máy móc thấy được lỗi mà không cần parse body.
2. (a)
   ```js
   res.writeHead(200, { 'content-type': 'application/json',
                        'content-length': Buffer.byteLength(body) });   // 19
   res.end(body);
   ```
   (b)
   ```js
   res.writeHead(200, { 'content-type': 'application/json' });
   res.end(body);
   ```
   (a) gửi `Content-Length: 19`. (b) thì gửi `Transfer-Encoding: chunked`: `writeHead()` chốt header trước khi Node thấy body, nên nó không biết độ dài và chuyển sang framing chunked, giống `/stream`. (Nếu bạn dùng `res.setHeader()` + `res.end(body)` mà không gọi `writeHead()`, như `/hello`, thì lúc ghi header Node đã có toàn bộ body và tự thêm `Content-Length` đúng.) Cách nào thì curl cũng in đủ JSON và tái sử dụng connection. Bài học: để framework lo framing cho message; nếu buộc phải set `Content-Length`, hãy đếm byte. (Hành vi đã kiểm chứng trên Node 22.)

</details>

### Bài 5 — Nâng cao: `ETag`, `304`, và lost update (khó)

1. Lấy profile và ETag của nó, rồi hỏi lại kèm `If-None-Match`:
   ```bash
   curl -si localhost:3300/profile
   E=$(curl -si localhost:3300/profile | awk -F': ' 'tolower($1)=="etag"{print $2}' | tr -d '\r')
   echo "$E"
   curl -si -H "If-None-Match: $E" localhost:3300/profile
   ```
2. Giả lập hai người cùng sửa profile. Cả hai đã load nó khi ETag còn là `$E`:
   ```bash
   curl -si -X PUT -H "If-Match: $E" -d '{"bio":"edited by A"}' localhost:3300/profile | head -1
   curl -si -X PUT -H "If-Match: $E" -d '{"bio":"edited by B"}' localhost:3300/profile | head -1
   ```
3. Làm lại bước 2 **không có** `If-Match` (restart server trước). Profile cuối cùng ra sao, và A đã mất gì?

<details><summary>Kết quả mong đợi</summary>

1. Response đầu tiên là `200` kèm header `etag: "..."` và JSON. Conditional request trả `HTTP/1.1 304 Not Modified` **không có body**: bản client đang giữ vẫn mới nhất, nên không cần gửi lại.
2. A nhận `HTTP/1.1 200 OK`. B nhận `HTTP/1.1 412 Precondition Failed`, vì profile đã đổi kể từ lúc B load. B phải fetch lại, thấy thay đổi của A, rồi quyết định làm gì.
3. Cả hai PUT đều trả `200`, và profile cuối cùng có `"bio":"edited by B"`. Sửa đổi của A bị ghi đè âm thầm (vấn đề *lost update*). `If-Match` là optimistic concurrency control, phiên bản HTTP của `UPDATE ... WHERE version = $expected` (xem [Transactions](../../database/transactions/vi.md)).

</details>

### Tự kiểm tra hiểu biết

1. Vì sao HTTP/1.1 bắt buộc header `Host`, trong khi client đã kết nối tới một địa chỉ IP cụ thể rồi?
2. Một proxy retry request sau khi connection bị đứt. Với method nào thì việc đó an toàn, và vì sao?
3. API của bạn trả `200 {"error": "..."}` khi lỗi. Kể ba hệ thống sẽ hành xử sai vì vậy.
4. `Content-Length` bảo vệ khỏi điều gì, và vì sao trên connection keep-alive server không thể cứ "kết thúc message" bằng cách đóng connection?
5. HTTP/2 ghép nhiều request trên một connection. Vì sao mất một packet vẫn có thể làm chậm *tất cả* chúng, và HTTP/3 đã thay đổi gì?
6. Khi nào request/response HTTP thuần là công cụ sai?

<details><summary>Đáp án</summary>

1. Một địa chỉ IP (một server, một load balancer) thường phục vụ nhiều domain (virtual hosting). TCP connection chỉ xác định IP và port; `Host` cho server biết request dành cho site nào. Với HTTPS, extension SNI của TLS mang tên domain trong lúc handshake, và header `Host` vẫn mang nó ở tầng HTTP.
2. An toàn khi retry: các method idempotent (`GET`, `HEAD`, `OPTIONS`, `PUT`, `DELETE`), vì lặp lại chúng cho cùng hiệu ứng dự định như gửi một lần. `POST` và `PATCH` không idempotent, nên retry có thể áp dụng thay đổi hai lần, trừ khi bạn thêm idempotency key.
3. Ví dụ: `fetch().ok` / `curl -f` / phần xử lý lỗi của HTTP client, retry policy (sẽ không retry một lỗi 5xx đã bị nguỵ trang), monitoring và tỉ lệ lỗi SLO, health check và outlier detection của load balancer, cache/CDN lưu response `200`.
4. Nó cho bên nhận biết chính xác body kết thúc ở đâu, để message tiếp theo trên cùng connection bắt đầu ngay sau đó. Đóng connection cũng kết thúc được body, nhưng khi đó connection không dùng lại được cho request sau, mất lợi ích của keep-alive. Độ dài sai sẽ làm cụt hoặc tràn body và làm lệch nhịp cả connection.
5. Các stream HTTP/2 được ghép trên một byte stream **TCP**, và TCP giao byte đúng thứ tự tuyệt đối. Mất một packet sẽ chặn việc giao mọi thứ phía sau nó, kể cả dữ liệu của stream khác, cho tới khi packet được gửi lại. HTTP/3 dùng QUIC, nơi mỗi stream được sắp thứ tự độc lập, nên mất packet chỉ làm kẹt stream chứa nó.
6. Khi server phải đẩy nhiều message theo thời gian (SSE / WebSocket), khi công việc phải sống sót sau khi bên gọi chết và được retry độc lập (message queue), hoặc khi cần RPC nội bộ throughput rất cao với schema chặt (gRPC, vẫn dùng HTTP/2 bên dưới).

</details>

## Tài liệu tham khảo

- RFC 9110 — HTTP Semantics: https://www.rfc-editor.org/rfc/rfc9110
- RFC 9111 — HTTP Caching: https://www.rfc-editor.org/rfc/rfc9111
- RFC 9112 — HTTP/1.1 (cú pháp message, framing, yêu cầu `Host` ở §3.2): https://www.rfc-editor.org/rfc/rfc9112
- RFC 9113 — HTTP/2: https://www.rfc-editor.org/rfc/rfc9113
- RFC 9114 — HTTP/3: https://www.rfc-editor.org/rfc/rfc9114
- RFC 9457 — Problem Details for HTTP APIs: https://www.rfc-editor.org/rfc/rfc9457
- RFC 5789 — PATCH Method: https://www.rfc-editor.org/rfc/rfc5789
- MDN — Tổng quan HTTP: https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview
- Node.js — module `http` (`requireHostHeader`, `keepAliveTimeout`, `headersTimeout`, `requestTimeout`): https://nodejs.org/api/http.html
