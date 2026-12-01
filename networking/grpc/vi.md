# gRPC

> **Mental model một dòng:** gRPC cho phép một service gọi function trên máy
> khác như thể gọi method local — contract là file `.proto`, payload là
> Protobuf, transport là HTTP/2.

Chủ đề liên quan (sẽ viết):
RPC (`../rpc/`) · HTTP/2 (`../http2/`) · Protobuf (`../../backend/protobuf/`) ·
Serialization (`../../backend/serialization/`) · REST (`../../backend/rest/`) ·
[GraphQL](../../backend/graphql/vi.md)

---

## 1. gRPC là gì?

gRPC là một **RPC (Remote Procedure Call) framework** mã nguồn mở, được Google
xây dựng (kế thừa từ hệ thống nội bộ *Stubby*), open-source năm 2015, hiện là
project của CNCF.

Thực chất gRPC là bốn thứ gộp lại:

| Tầng               | gRPC dùng gì                             |
|--------------------|------------------------------------------|
| Contract / IDL     | File `.proto` (IDL của Protocol Buffers) |
| Serialization      | Protobuf binary (mặc định)               |
| Transport          | HTTP/2 (stream, frame, trailers)         |
| Code generation    | `protoc` + plugin → client stub và server interface |

Cộng thêm một runtime library cho mỗi ngôn ngữ, lo các việc: quản lý
connection, deadline, cancellation, metadata, retry, load balancing và status
code.

## 2. Tại sao gRPC ra đời?

Trong một công ty có hàng trăm service, các lời gọi service-to-service xảy ra
hàng triệu lần mỗi giây. Nếu tự viết API JSON trên HTTP/1.1, bạn sẽ gặp đi gặp
lại những vấn đề:

- **Không có contract bắt buộc** — mỗi client tự định nghĩa struct và URL; lệch
  giữa client và server chỉ lộ ra trên production.
- **Chi phí serialization dạng text** — JSON dài dòng và parse chậm hơn format
  binary gọn nhẹ.
- **Giới hạn của HTTP/1.1** — mỗi connection chỉ xử lý một request tại một thời
  điểm (pipelining gần như không ai dùng), nên client phải mở nhiều connection.
- **Không có chuẩn chung cho streaming, deadline, cancellation, error code** —
  team nào cũng tự làm lại.

gRPC chuẩn hóa tất cả những thứ đó, xuyên suốt mọi ngôn ngữ.

## 3. gRPC giải quyết vấn đề gì?

- **Contract có kiểu, dùng được đa ngôn ngữ**: định nghĩa API một lần trong
  `.proto`, generate client/server cho Go, Java, Node, Python, C#…
- **Wire format hiệu quả**: message binary nhỏ, encode/decode nhanh.
- **Multiplexing**: nhiều call đồng thời trên một TCP connection.
- **Streaming là tính năng chính thức**: server, client và bidirectional.
- **Semantics thống nhất**: deadline, cancellation, metadata và một bộ status
  code cố định mà mọi ngôn ngữ đều hiểu giống nhau.

## 4. gRPC hoạt động như thế nào?

### 4.1 Mental model đơn giản

```
Code của bạn                                       Code service khác
────────────                                       ─────────────────
client.GetOrder({id})                       ┌──▶  getOrder(req) { return order }
      │                                     │
  generated stub                        generated server skeleton
      │  serialize (Protobuf)               ▲  deserialize
      ▼                                     │
  gRPC runtime ─── HTTP/2 stream trên TCP/TLS ─── gRPC runtime
```

Bạn gọi một method. Stub serialize tham số, gửi đi, chờ kết quả, deserialize
rồi trả về (hoặc ném ra error kèm status code).

### 4.2 Cơ chế thực tế — từng bước (unary call)

1. **Contract**: bạn viết `order.proto`.
2. **Codegen**: `protoc` sinh ra client stub và server interface.
3. **Channel**: client tạo một *channel* tới `orders.internal:50051`. Channel
   resolve DNS (hoặc resolver khác), chọn backend theo load balancing policy,
   và duy trì một hoặc nhiều HTTP/2 connection (*subchannel*).
4. **Call**: `GetOrder(req)` mở một **HTTP/2 stream mới** trên connection có
   sẵn (mỗi RPC = một stream).
5. **Request headers** được gửi bằng frame `HEADERS` của HTTP/2.
6. **Request message** được encode bằng Protobuf, bọc trong 5 byte length
   prefix, gửi trong các frame `DATA`. Frame cuối có cờ `END_STREAM`.
7. Server route theo `:path` (`/shop.v1.OrderService/GetOrder`), decode, chạy
   handler của bạn.
8. **Response** = `HEADERS` (`:status 200`) → `DATA` (response message) →
   **trailers** (`HEADERS` chứa `grpc-status`, `grpc-message`, `END_STREAM`).
9. Client runtime đọc `grpc-status` trong trailers. `0` → trả message; khác
   `0` → trả error kèm code tương ứng.

### 4.3 Thực sự cái gì chạy trên đường truyền (theo spec gRPC over HTTP/2)

Request:

```
HEADERS (flags = END_HEADERS)
  :method = POST
  :scheme = https
  :path = /shop.v1.OrderService/GetOrder
  :authority = orders.internal:50051
  content-type = application/grpc          # hoặc application/grpc+proto
  te = trailers                            # bắt buộc
  grpc-timeout = 1S                        # deadline, dạng tương đối
  grpc-accept-encoding = gzip
  authorization = Bearer eyJ...            # custom metadata
DATA (flags = END_STREAM)
  <Length-Prefixed-Message>
```

Response:

```
HEADERS (flags = END_HEADERS)
  :status = 200
  content-type = application/grpc
DATA
  <Length-Prefixed-Message>
HEADERS (flags = END_STREAM, END_HEADERS)    # trailers
  grpc-status = 0
  grpc-message = ...                         # chỉ có khi lỗi, percent-encoded
```

Chi tiết quan trọng: **HTTP status gần như luôn là 200**, kể cả khi RPC lỗi.
Kết quả thật nằm ở `grpc-status` trong trailers. Nếu server lỗi ngay lập tức,
nó có thể gửi response dạng *Trailers-Only*: chỉ một frame `HEADERS` chứa cả
`:status 200` lẫn `grpc-status`, không có body.

### 4.4 Framing Length-Prefixed-Message

Mọi message (request hay response, streaming hay không) đều được đóng khung
như sau:

```
┌───────────────┬──────────────────────────┬─────────────────────┐
│ Compressed    │ Message-Length           │ Message             │
│ flag (1 byte) │ (4 byte, big-endian)     │ (Length byte)       │
└───────────────┴──────────────────────────┴─────────────────────┘
```

Ví dụ cụ thể. Với:

```proto
message GetOrderRequest { string order_id = 1; }
```

và `order_id = "A1"`:

```
Protobuf bytes:  0a 02 41 31
                 │  │  └──┴─ "A1"
                 │  └─ length = 2
                 └─ tag = (field 1 << 3) | wire type 2 (length-delimited)

gRPC frame:      00 | 00 00 00 04 | 0a 02 41 31
                 │    └ length 4    └ message
                 └ không nén
```

Để ý: *tên* field `order_id` không hề xuất hiện trên đường truyền — chỉ có
**số** field `1`. Đó là lý do field number mới là contract thật sự.

Chính framing này làm streaming trở nên tự nhiên: một HTTP/2 stream chỉ là một
chuỗi các frame như trên theo mỗi chiều; bên nhận cắt message dựa vào length
prefix. Ranh giới frame `DATA` của HTTP/2 **không** cần trùng với ranh giới
message.

## 5. Các khái niệm cốt lõi

### 5.1 Contract `.proto`

```proto
syntax = "proto3";

package shop.v1;

service OrderService {
  // Unary
  rpc GetOrder(GetOrderRequest) returns (Order);
  // Server streaming
  rpc WatchOrderStatus(WatchRequest) returns (stream OrderStatus);
  // Client streaming
  rpc UploadLineItems(stream LineItem) returns (UploadSummary);
  // Bidirectional streaming
  rpc Chat(stream ChatMessage) returns (stream ChatMessage);
}

message GetOrderRequest { string order_id = 1; }

message Order {
  string id = 1;
  string customer_id = 2;
  int64 total_cents = 3;
  OrderState state = 4;
  reserved 5;             // field 5 đã bị xóa; không bao giờ dùng lại số này
}

enum OrderState {
  ORDER_STATE_UNSPECIFIED = 0;
  ORDER_STATE_PENDING = 1;
  ORDER_STATE_PAID = 2;
}
```

### 5.2 Bốn kiểu RPC

| Kiểu              | Request      | Response     | Ví dụ                                   |
|-------------------|--------------|--------------|-----------------------------------------|
| Unary             | 1 message    | 1 message    | GetUser, CreateOrder                    |
| Server streaming  | 1 message    | N message    | Theo dõi trạng thái, trả kết quả search dần |
| Client streaming  | N message    | 1 message    | Upload metrics/chunk rồi nhận summary   |
| Bidirectional     | N message    | N message    | Chat, đồng bộ real-time, game state     |

Cả bốn đều dùng **cùng một cơ chế** — một HTTP/2 stream, các message có length
prefix chạy theo cả hai chiều. "Unary" chỉ đơn giản là trường hợp mỗi bên gửi
đúng một message.

### 5.3 Channel, subchannel, stub

- **Stub**: object client được generate, bạn gọi method trên nó.
- **Channel**: connection logic tới một *target* (vd `dns:///orders:50051`).
  Chịu trách nhiệm name resolution, load balancing, reconnect. Tạo một lần và
  dùng lại — nó tốn kém và được thiết kế để sống lâu.
- **Subchannel**: một connection thật tới một địa chỉ backend.

### 5.4 Deadline và cancellation

- Client đặt **deadline** (thời điểm tuyệt đối). Nó được gửi đi dưới dạng
  `grpc-timeout` (tương đối, vd `100m` = 100 ms; đơn vị `H M S m u n`).
- Khi hết deadline, client nhận `DEADLINE_EXCEEDED` và stream bị reset
  (`RST_STREAM`), nên phía server thấy call đã bị cancel.
- Server nên **propagate** phần deadline còn lại cho các call downstream, để cả
  chuỗi call cùng dừng thay vì làm việc vô ích.

Hầu hết implementation của gRPC **không có deadline mặc định** — call không có
deadline có thể chờ mãi mãi. Luôn luôn đặt deadline.

### 5.5 Metadata

Các cặp key/value, gửi dưới dạng HTTP/2 headers (và trailers từ phía server).
Dùng cho auth token, request ID, tracing context. Key kết thúc bằng `-bin`
mang giá trị binary (base64 trên đường truyền). Key bắt đầu bằng `grpc-` là
reserved.

### 5.6 Status code

| Code | Tên                 | Ý nghĩa thường gặp                         |
|------|---------------------|--------------------------------------------|
| 0    | OK                  | Thành công                                  |
| 1    | CANCELLED           | Caller đã cancel                            |
| 2    | UNKNOWN             | Lỗi không xác định (vd exception không bắt) |
| 3    | INVALID_ARGUMENT    | Input sai (≈ HTTP 400)                      |
| 4    | DEADLINE_EXCEEDED   | Timeout                                     |
| 5    | NOT_FOUND           | ≈ 404                                       |
| 6    | ALREADY_EXISTS      | ≈ 409 khi create                            |
| 7    | PERMISSION_DENIED   | ≈ 403                                       |
| 8    | RESOURCE_EXHAUSTED  | Hết quota / bị rate limit (≈ 429)           |
| 9    | FAILED_PRECONDITION | Hệ thống không ở trạng thái yêu cầu         |
| 10   | ABORTED             | Xung đột concurrency, retry ở tầng cao hơn  |
| 11   | OUT_OF_RANGE        | Vượt phạm vi hợp lệ                         |
| 12   | UNIMPLEMENTED       | Method chưa được implement                  |
| 13   | INTERNAL            | Lỗi nội bộ, invariant bị phá                |
| 14   | UNAVAILABLE         | Lỗi tạm thời; thường retry được             |
| 15   | DATA_LOSS           | Mất dữ liệu không khôi phục được            |
| 16   | UNAUTHENTICATED     | Thiếu/sai credentials (≈ 401)               |

Muốn error chi tiết hơn, dùng model `google.rpc.Status` của Google (với
`details` như `BadRequest`, `RetryInfo`), được gửi trong trailer
`grpc-status-details-bin`.

### 5.7 Interceptor

Middleware cho RPC, có ở cả client và server: auth, logging, metrics, tracing,
retry. Tương tự HTTP middleware nhưng hiểu semantics của RPC (tên method,
status code, streaming).

### 5.8 Quy tắc tiến hóa schema (Protobuf)

- Thêm field mới là an toàn — reader cũ sẽ bỏ qua field không biết.
- Không bao giờ đổi số field hay dùng lại số đã xóa (hãy `reserved` nó).
- Đổi tên field vẫn tương thích trên binary wire (tên không có trên wire),
  nhưng làm hỏng JSON mapping và code đã generate.
- Đổi kiểu dữ liệu của field thường là không an toàn.

## 6. Ví dụ thực tế (Node.js với `@grpc/grpc-js`)

Server:

```js
const grpc = require('@grpc/grpc-js');
const protoLoader = require('@grpc/proto-loader');

const def = protoLoader.loadSync('order.proto', {
  keepCase: true, longs: String, enums: String, defaults: true,
});
const shop = grpc.loadPackageDefinition(def).shop.v1;

const orders = new Map([['A1', { id: 'A1', customer_id: 'C9', total_cents: 4200, state: 'ORDER_STATE_PAID' }]]);

const server = new grpc.Server();
server.addService(shop.OrderService.service, {
  GetOrder(call, callback) {
    const order = orders.get(call.request.order_id);
    if (!order) {
      return callback({ code: grpc.status.NOT_FOUND, message: 'order not found' });
    }
    callback(null, order);
  },

  WatchOrderStatus(call) {           // server streaming
    let n = 0;
    const timer = setInterval(() => {
      call.write({ order_id: call.request.order_id, state: 'ORDER_STATE_PENDING' });
      if (++n === 3) { clearInterval(timer); call.end(); }
    }, 1000);
    call.on('cancelled', () => clearInterval(timer));  // client đã bỏ cuộc
  },
});

server.bindAsync('0.0.0.0:50051', grpc.ServerCredentials.createInsecure(), (err, port) => {
  if (err) throw err;
  console.log(`listening on ${port}`);
});
```

Client:

```js
const client = new shop.OrderService('localhost:50051', grpc.credentials.createInsecure());

client.GetOrder(
  { order_id: 'A1' },
  { deadline: Date.now() + 500 },          // luôn đặt deadline
  (err, order) => {
    if (err) return console.error(grpc.status[err.code], err.details);
    console.log(order);
  },
);
```

Gọi từ terminal (cần server reflection hoặc file `.proto`):

```bash
grpcurl -plaintext -d '{"order_id":"A1"}' localhost:50051 shop.v1.OrderService/GetOrder
```

## 7. Ứng dụng thực tế trong backend

- **Giao tiếp nội bộ giữa các microservice** (east-west traffic) — use case phổ
  biến nhất. Public API vẫn là REST/JSON; call nội bộ dùng gRPC.
- **Streaming pipeline**: thu thập telemetry, đẩy log, event feed.
- **API của hạ tầng**: Kubernetes CRI (kubelet ↔ container runtime), etcd v3
  API, xDS API của Envoy, nhiều API của Google Cloud.
- **Mobile ↔ backend** khi băng thông quan trọng.

Kiến trúc điển hình:

```
          Internet (REST/JSON, GraphQL)
                     │
              ┌──────▼──────┐
              │ API Gateway │   (có thể transcode JSON → gRPC)
              └──────┬──────┘
         gRPC        │         gRPC
     ┌───────────────┼───────────────┐
┌────▼────┐     ┌────▼────┐     ┌────▼─────┐
│ Orders  │────▶│ Payment │     │ Inventory│
└─────────┘gRPC └─────────┘     └──────────┘
```

Những vấn đề vận hành bạn *chắc chắn* sẽ gặp:

- **Load balancing**: HTTP/2 connection sống lâu và multiplex nhiều RPC. Load
  balancer L4 (TCP) cân bằng theo *connection*, không phải theo *request*, nên
  một backend có thể nhận toàn bộ traffic từ một client. Cách xử lý: dùng L7
  proxy hiểu HTTP/2 (Envoy, Linkerd, Istio, NGINX gRPC proxy), hoặc client-side
  load balancing (policy `round_robin`, xDS). Trong Kubernetes, Service
  `ClusterIP` thông thường là L4 — hãy dùng headless Service + client-side LB,
  hoặc service mesh.
- **Health check**: service chuẩn `grpc.health.v1.Health`.
- **Keepalive**: frame `PING` của HTTP/2 phát hiện connection chết; cấu hình
  keepalive sai sẽ bị server đóng connection (`GOAWAY`, "too_many_pings").
- **Giới hạn kích thước message**: nhiều implementation mặc định giới hạn nhận
  4 MB. Payload lớn → dùng streaming/chia chunk.
- **Retry**: cấu hình qua *service config* (`retryPolicy` với
  `retryableStatusCodes`, vd `UNAVAILABLE`). Chỉ retry method idempotent.
- **Debug**: payload binary không đọc được bằng mắt; dùng `grpcurl`, server
  reflection và logging qua interceptor.

## 8. So sánh với các khái niệm liên quan

| Khía cạnh          | gRPC                         | REST + JSON                    | GraphQL                    |
|--------------------|------------------------------|--------------------------------|----------------------------|
| Model              | Gọi method (động từ)         | Thao tác resource (danh từ)    | Query một graph            |
| Contract           | `.proto`, bắt buộc           | OpenAPI, tùy chọn              | Schema, bắt buộc           |
| Payload            | Protobuf binary              | JSON text                      | JSON                       |
| Transport          | Bắt buộc HTTP/2              | Mọi phiên bản HTTP             | Thường HTTP/1.1 hoặc 2     |
| Streaming          | Có sẵn, 4 kiểu               | SSE / chunked / WebSocket      | Subscription (thêm vào)    |
| Browser            | Cần gRPC-Web + proxy         | Native                         | Native                     |
| HTTP caching       | Không dùng được (toàn POST)  | Native (GET, ETag, CDN)        | Khó                        |
| Dễ debug           | Cần tool                     | `curl` là đọc được             | Khá dễ                     |
| Phù hợp nhất       | Service-to-service nội bộ    | Public API                     | Client tự chọn dữ liệu cần đọc |

Các "hàng xóm" khác:

- **Thrift**: cùng ý tưởng (IDL + binary + RPC) từ Facebook; transport có thể
  thay đổi, không gắn với HTTP/2.
- **WebSocket**: kênh hai chiều thô cho byte/message; không có contract, không
  có semantics RPC có kiểu.
- **Message queue (Kafka, RabbitMQ)**: bất đồng bộ, tách rời về thời gian.
  gRPC là request/response đồng bộ (kể cả streaming cũng cần cả hai bên cùng
  sống tại một thời điểm).
- **gRPC-Web / Connect**: browser không kiểm soát được HTTP/2 framing và không
  đọc trailers một cách đáng tin qua `fetch`, nên gRPC-Web nhét trailers vào
  body và thường cần proxy (vd Envoy). Connect là một protocol riêng (của Buf),
  hỗ trợ gRPC, gRPC-Web và protocol HTTP đơn giản của riêng nó.

## 9. Những hiểu lầm phổ biến

- **"gRPC luôn nhanh hơn REST."** Lợi ích lớn nhất đến từ Protobuf so với JSON
  và việc multiplex connection. Với call nhỏ, không thường xuyên, khác biệt
  thường không đáng kể; latency của database mới là phần chính.
- **"gRPC là protocol tách biệt khỏi HTTP."** Nó *chính là* HTTP/2 — với các
  header cụ thể, request POST, format body riêng và trailers.
- **"HTTP 200 nghĩa là thành công."** Hãy kiểm tra `grpc-status`, không phải
  `:status`.
- **"gRPC bắt buộc dùng Protobuf."** Protobuf là mặc định và gần như ai cũng
  dùng, nhưng framework cho phép thay codec (vd `application/grpc+json`).
- **"Streaming là miễn phí."** Stream sống lâu bị gắn chặt vào một backend, làm
  phức tạp load balancing, deploy (phải drain connection) và retry.
- **"Một connection là luôn đủ."** HTTP/2 server giới hạn số stream đồng thời
  trên mỗi connection (`SETTINGS_MAX_CONCURRENT_STREAMS`, thường là 100); vượt
  quá thì call phải xếp hàng.
- **"Runtime có sẵn timeout mặc định hợp lý."** Thường là không có.
- **"Đổi tên field sẽ làm hỏng client."** Không hỏng trên binary wire (chỉ số
  field quan trọng), nhưng sẽ hỏng JSON transcoding và code.

## 10. Góc nhìn backend

Khi nào nên dùng gRPC:

- Microservice nội bộ, đa ngôn ngữ, bạn kiểm soát cả hai phía.
- Lượng call lớn, nơi chi phí serialization và connection có ý nghĩa.
- Cần streaming với contract rõ ràng.
- Muốn API contract được enforce chặt và có version.

Khi nào KHÔNG nên dùng:

- Public API cho bên thứ ba hoặc browser gọi trực tiếp.
- Cần HTTP caching / CDN.
- Hạ tầng (LB cũ, proxy, firewall) không hỗ trợ HTTP/2 end-to-end.
- Workflow bất đồng bộ, fire-and-forget — hãy dùng queue.

Checklist khi đưa gRPC lên production:

1. Đặt deadline cho mọi call; propagate xuống downstream.
2. Tái sử dụng channel; đừng tạo mới mỗi request.
3. Giải quyết L7 / client-side load balancing trước khi go-live.
4. Map lỗi nghiệp vụ sang đúng status code (đừng trả mọi thứ là
   `UNKNOWN`/`INTERNAL`).
5. Version package (`shop.v1`), `reserved` field đã xóa, và lint/diff schema
   trong CI (vd `buf breaking`).
6. Thêm interceptor cho auth, logging, metrics, tracing.
7. Implement `grpc.health.v1` và bật reflection ở môi trường non-prod.
8. Dùng TLS (hoặc mTLS trong service mesh).

## 11. Tóm tắt / mental model

```
Mental model đơn giản : gọi function từ xa như gọi local, có contract kiểu rõ ràng.
Cơ chế thực tế        : mỗi call = một HTTP/2 stream; POST /pkg.Service/Method;
                        body = các message Protobuf có length prefix; kết quả nằm trong trailers.
Chi tiết implement    : channel, subchannel, name resolution, LB policy,
                        interceptor, keepalive, max message size (thường 4 MB).
Specification         : spec gRPC over HTTP/2 (PROTOCOL-HTTP2.md),
                        spec status code, spec ngôn ngữ/encoding của Protobuf.
```

Nhớ ba câu này:

1. **File `.proto` chính là API; field number mới là contract thật.**
2. **Một RPC = một HTTP/2 stream; kết quả nằm trong trailers.**
3. **Luôn đặt deadline, và lên kế hoạch load balancing theo request (L7).**

## 12. Bài tập thực hành

Mục tiêu: tận mắt nhìn một gRPC call trên wire, rồi tự tái hiện những bug
gRPC kinh điển (không có deadline, client bỏ đi mà server vẫn làm tiếp, sai
status code, "dọn dẹp" file `.proto`) và sửa chúng. Thời gian: khoảng 1–2 giờ.

Đã chạy thử với Node.js 22, `@grpc/grpc-js` 1.14 và `@grpc/proto-loader` 0.8.
Các câu báo lỗi trích bên dưới là của `@grpc/grpc-js`; ngôn ngữ khác sẽ viết
khác đi, nhưng status code thì giống nhau.

### Setup

```bash
mkdir grpc-lab && cd grpc-lab && npm init -y && npm i @grpc/grpc-js @grpc/proto-loader
```

`order.proto`:

```proto
syntax = "proto3";

package shop.v1;

service OrderService {
  rpc GetOrder(GetOrderRequest) returns (Order);
  rpc WatchOrderStatus(WatchRequest) returns (stream OrderStatus);
}

message GetOrderRequest { string order_id = 1; }
message WatchRequest    { string order_id = 1; }

message Order {
  string id = 1;
  string customer_id = 2;
  int64 total_cents = 3;
  OrderState state = 4;
  string note = 6;
}

message OrderStatus {
  string order_id = 1;
  OrderState state = 2;
}

enum OrderState {
  ORDER_STATE_UNSPECIFIED = 0;
  ORDER_STATE_PENDING = 1;
  ORDER_STATE_PAID = 2;
  ORDER_STATE_CANCELLED = 3;
}
```

`load.js` (loader dùng chung, cùng option với mục 6):

```js
const grpc = require('@grpc/grpc-js');
const protoLoader = require('@grpc/proto-loader');
function load(file = 'order.proto') {
  const def = protoLoader.loadSync(file, { keepCase: true, longs: String, enums: String, defaults: true });
  return grpc.loadPackageDefinition(def).shop.v1;
}
module.exports = { grpc, load };
```

`server.js`:

```js
const { grpc, load } = require('./load');
const shop = load();

const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
const orders = new Map([
  ['A1',  { id: 'A1',  customer_id: 'C9', total_cents: 4200, state: 'ORDER_STATE_PAID' }],
  ['X9',  { id: 'X9',  customer_id: 'C7', total_cents: 990,  state: 'ORDER_STATE_CANCELLED' }],
  ['BIG', { id: 'BIG', customer_id: 'C1', total_cents: 1,    state: 'ORDER_STATE_PAID', note: 'x'.repeat(5 * 1024 * 1024) }],
]);

const server = new grpc.Server();
server.addService(shop.OrderService.service, {
  async GetOrder(call, callback) {
    const id = call.request.order_id;
    console.log(`GetOrder(${JSON.stringify(id)})`);
    if (id === 'SLOW') {
      await sleep(3000);                       // pretend: slow DB query
      console.log(`SLOW done, cancelled=${call.cancelled}, sending response`);
      return callback(null, orders.get('A1'));
    }
    const order = orders.get(id);
    if (!order) {
      return callback({ code: grpc.status.NOT_FOUND, message: 'order not found' });
    }
    if (order.state === 'ORDER_STATE_CANCELLED') {
      console.log('order is cancelled, hiding it');
      return;
    }
    callback(null, order);
  },

  WatchOrderStatus(call) {
    let n = 0;
    const timer = setInterval(() => {
      console.log(`stream: sending #${n + 1}`);
      call.write({ order_id: call.request.order_id, state: 'ORDER_STATE_PENDING' });
      if (++n === 3) { clearInterval(timer); call.end(); }
    }, 1000);
    call.on('cancelled', () => { console.log('stream: client cancelled'); clearInterval(timer); });
  },
});

server.bindAsync('0.0.0.0:50051', grpc.ServerCredentials.createInsecure(), (err, port) => {
  if (err) throw err;
  console.log(`listening on ${port}`);
});
```

`client.js` (cách dùng: `node client.js <order_id> [deadline_ms]`):

```js
const { grpc, load } = require('./load');
const shop = load();
const client = new shop.OrderService(process.env.TARGET ?? 'localhost:50051', grpc.credentials.createInsecure());

const id = process.argv[2] ?? 'A1';
const deadlineMs = process.argv[3] ? Number(process.argv[3]) : undefined;
const options = deadlineMs ? { deadline: Date.now() + deadlineMs } : {};

const started = Date.now();
client.GetOrder({ order_id: id }, options, (err, order) => {
  const ms = Date.now() - started;
  if (err) console.error(`${ms}ms`, grpc.status[err.code], err.code, err.details);
  else console.log(`${ms}ms`, { ...order, note: `${order.note.length} chars` });
  client.close();
});
```

Chạy `node server.js` ở terminal 1 và để nguyên đó (mỗi lần sửa code thì
restart lại). Mọi thứ còn lại làm ở terminal 2.

### Task 1 — Quan sát một unary call trên wire (dễ)

```bash
node client.js A1
node client.js NOPE
```

Giờ bỏ qua thư viện gRPC, nói chuyện HTTP/2 trực tiếp bằng `curl` (curl có
sẵn trên macOS hỗ trợ `--http2-prior-knowledge`). Tự tay ghép request frame,
đúng y các byte ở mục 4.4:

```bash
printf '\x00\x00\x00\x00\x04\x0a\x02\x41\x31' > a1.bin   # order_id = "A1"
printf '\x00\x00\x00\x00\x04\x0a\x02\x5a\x5a' > zz.bin   # order_id = "ZZ"

for f in a1 zz; do
  curl -sv --http2-prior-knowledge -H 'content-type: application/grpc' -H 'te: trailers' \
    --data-binary @$f.bin http://localhost:50051/shop.v1.OrderService/GetOrder \
    -o $f.out 2>&1 | grep '^<'
  xxd $f.out
done
```

Đoán trước khi xem: call "ZZ" (không tồn tại) nhận HTTP status gì?
`grpc-status` nằm ở đâu? Sau đó giải mã `a1.out` từng byte một. Cuối cùng,
gọi `/shop.v1.OrderService/Nope` theo cùng cách và ghi lại `grpc-status`.

<details><summary>Kết quả mong đợi</summary>

- `node client.js A1` in ra order (`total_cents: '4200'` là string vì option `longs: String`). `NOPE` in ra `NOT_FOUND 5 order not found`.
- Cả hai lệnh curl đều nhận **`HTTP/2 200`**.
- A1: response headers, rồi body, rồi trailers `grpc-status: 0` (grpc-js gửi kèm cả `grpc-message: OK`).
- ZZ: một response **Trailers-Only**. `grpc-status: 5` và `grpc-message: order%20not%20found` (đã percent-encode) nằm chung một header block với `:status 200`, không có body (`xxd` không in gì).
- `a1.out` là `00 | 00 00 00 0d | 0a 02 41 31 12 02 43 39 18 e8 20 20 02`: không nén, message dài 13 byte; field 1 = "A1", field 2 = "C9", field 3 = varint `e8 20` = 4200, field 4 = 2 (`ORDER_STATE_PAID`). `note` rỗng nên proto3 không gửi field đó luôn.
- `Nope` trả về `grpc-status: 12` (`UNIMPLEMENTED`), vẫn với HTTP 200.

</details>

### Task 2 — Quan sát streaming và cancellation (dễ)

`watch.js`:

```js
const { grpc, load } = require('./load');
const shop = load();
const client = new shop.OrderService('localhost:50051', grpc.credentials.createInsecure());

const cancelAfter = Number(process.argv[2] ?? 0);   // 0 = don't cancel
const started = Date.now();
const call = client.WatchOrderStatus({ order_id: 'A1' });
call.on('data', (msg) => {
  console.log(`${Date.now() - started}ms data`, msg);
  if (cancelAfter && Date.now() - started >= cancelAfter) call.cancel();
});
call.on('error', (err) => console.log('error', grpc.status[err.code], err.details));
call.on('status', (s) => console.log('status', grpc.status[s.code]));
call.on('end', () => { console.log('end'); client.close(); });
```

Chạy `node watch.js`, rồi `node watch.js 1` (cancel sau message đầu tiên).
So sánh output của client với log của server. Thêm: gọi `WatchOrderStatus`
bằng lệnh curl ở Task 1 rồi `xxd` output.

<details><summary>Kết quả mong đợi</summary>

- `node watch.js`: ba dòng `data` cách nhau khoảng 1 giây, rồi `status OK`, `end`.
- `node watch.js 1`: một dòng `data`, rồi `error CANCELLED Cancelled on client`, `status CANCELLED`, `end`. Log server chỉ có `sending #1`, rồi `stream: client cancelled`. Tín hiệu cancel (`RST_STREAM`) đã tới server và timer dừng lại.
- Ở grpc-js 1.14, event `'cancelled'` phía server cũng bắn ra khi stream đóng sau khi kết thúc bình thường, nên có thể bạn thấy `client cancelled` cả sau `#3`. Khác biệt thật sự là `#2` và `#3` không bao giờ được gửi.
- Với curl, body là ba message có length prefix nối liền nhau (`00 00000006 0a024131 1001` ba lần) trên **một** HTTP/2 stream, theo sau là `grpc-status: 0`. Framing y như unary, chỉ là nhiều message hơn (mục 5.2).

</details>

### Task 3 — Làm hỏng: call không bao giờ trả về (trung bình)

```bash
node client.js X9
```

Chờ 30 giây. Chuyện gì xảy ra? Đọc lại handler: sai ở đâu? Sau đó chạy
`node client.js X9 1000`.

<details><summary>Kết quả mong đợi</summary>

- Không có deadline, client **treo mãi mãi**. Handler rơi vào nhánh order đã huỷ, log ra rồi `return` mà không gọi `callback`. Không ai đóng stream cả, và gRPC không có deadline mặc định (mục 5.4). Trên production, đó là một request, một stream slot và có thể cả một user ngồi chờ mãi.
- Có deadline: `~1000ms DEADLINE_EXCEEDED 4 Deadline exceeded after 1.00…s,…` (grpc-js nối thêm thông tin timing vào message).
- Cần cả hai cách sửa: (1) mọi nhánh của handler đều phải kết thúc call, ở đây là `return callback({ code: grpc.status.NOT_FOUND, message: 'order not found' })`; (2) mọi call phía client đều đặt deadline, để bug phía server không làm treo bên gọi.

</details>

### Task 4 — Làm hỏng: client bỏ cuộc, server thì không (trung bình)

```bash
node client.js SLOW 500
```

Theo dõi log server trong 3 giây tiếp theo. Sau đó sửa nhánh `SLOW` để
server dừng việc ngay khi client bỏ đi.

<details><summary>Lời giải</summary>

Client nhận `DEADLINE_EXCEEDED` sau khoảng 500 ms, nhưng 3 giây sau server
vẫn log `SLOW done, cancelled=true, sending response`. Nó chạy xong "query"
cho… không ai cả. Runtime biết rõ (`call.cancelled` là `true`), chỉ là code
của bạn không hề kiểm tra.

Cách sửa: biến event `'cancelled'` thành một `AbortSignal` rồi truyền xuống
phần việc chậm. Nhiều client thật cũng nhận signal, ví dụ `fetch(url, { signal })`.

```js
const { setTimeout: sleep } = require('node:timers/promises');
// ...
if (id === 'SLOW') {
  const ac = new AbortController();
  call.on('cancelled', () => ac.abort());
  try {
    await sleep(3000, undefined, { signal: ac.signal });
  } catch (e) {
    if (e.name === 'AbortError') return console.log('SLOW aborted early');
    throw e;
  }
  return callback(null, orders.get('A1'));
}
```

Giờ server log `SLOW aborted early` ngay sau deadline. Với những việc nhẹ
hơn, chỉ cần kiểm tra `if (call.cancelled) return;` giữa các bước là đủ.

</details>

### Task 5 — Làm hỏng: cái gì cũng thành `UNKNOWN` (trung bình)

Trong `server.js`, thay dòng not-found bằng phiên bản "hiển nhiên" mà dev
Node hay viết, restart server rồi chạy `node client.js NOPE`. Sau đó thử
`throw` thẳng (phiên bản B), restart, chạy `node client.js NOPE` rồi
`node client.js A1`.

```js
if (!order) return callback(new Error('order not found'));   // version A
if (!order) throw new Error('order not found');              // version B
```

Mỗi lần client nhận được gì? Server ở phiên bản B bị sao? Vì sao status code
quan trọng hơn chỉ một dòng log?

<details><summary>Kết quả mong đợi</summary>

- Phiên bản A: `UNKNOWN 2 order not found`. Một `Error` không có `code` sẽ thành `UNKNOWN`.
- Phiên bản B: `UNAVAILABLE 14 Connection dropped`, và **process server chết luôn**. `GetOrder` là hàm `async`, nên `throw` biến thành một promise bị reject mà không ai handle, và mặc định Node thoát khi có unhandled rejection (từ Node 15). Call tiếp theo (`A1`) fail với `UNAVAILABLE … ECONNREFUSED`. Chỉ một order ID sai đã đánh sập service cho tất cả mọi người. (Trong handler không phải `async`, grpc-js 1.14 bắt được `throw` đồng bộ và trả về `UNKNOWN 2 Unknown error`. Mất message của bạn, nhưng server sống.)
- Vì sao code quan trọng: bên gọi rẽ nhánh theo **code**, không theo text. Gateway không thể map `UNKNOWN` sang HTTP 404, alert bắn ra vì "lỗi server" mà thật ra là lỗi của client, và retry policy không phân biệt được "nên retry" (`UNAVAILABLE`) với "đừng bao giờ retry" (`NOT_FOUND`, `INVALID_ARGUMENT`). Hãy map lỗi nghiệp vụ sang đúng code (mục 5.6 và 10), và bọc handler `async` trong `try/catch` gọi `callback` với status phù hợp.

</details>

### Task 6 — Làm hỏng: "dọn dẹp" file `.proto` (trung bình)

Một đồng đội sửa bản contract phía client. Tạo hai bản:

```bash
sed 's/message GetOrderRequest { string order_id = 1; }/message GetOrderRequest { string order_id = 2; }/' order.proto > renumbered.proto
sed 's/message GetOrderRequest { string order_id = 1; }/message GetOrderRequest { string id = 1; }/' order.proto > renamed.proto
```

Trong `client.js`, đổi `load()` thành `load('renumbered.proto')` rồi chạy
`node client.js A1`. Sau đó dùng `load('renamed.proto')` và gửi `{ id: id }`
thay cho `{ order_id: id }`. Đoán kết quả trước khi chạy.

<details><summary>Kết quả mong đợi</summary>

- Renumbered: `NOT_FOUND 5 order not found`, và server log `GetOrder("")`. Client gửi field **2**. Server chỉ biết field 1, bỏ qua field 2 như một unknown field, và thấy giá trị mặc định là string rỗng. Không có lỗi decode nào, chỉ có dữ liệu sai một cách âm thầm.
- Renamed: chạy bình thường, trả về order A1. Tên field không có trên wire, chỉ có số `1` (mục 4.4).
- Bài học: field number mới là contract. Đừng bao giờ đổi hay dùng lại chúng, `reserved` những số đã xoá, và để CI bắt lỗi (`buf breaking`).

</details>

### Task 7 — Nâng cao: truyền deadline xuống downstream (khó)

Dùng nhánh `SLOW` gốc trong Setup (chưa áp dụng cách sửa ở Task 4) để dễ
thấy khác biệt. Thêm một gateway ở port 50052, forward `GetOrder` sang
orders service.

`gateway.js`:

```js
const { grpc, load } = require('./load');
const shop = load();
const orders = new shop.OrderService('localhost:50051', grpc.credentials.createInsecure());
const PROPAGATE = process.env.PROPAGATE === '1';

const server = new grpc.Server();
server.addService(shop.OrderService.service, {
  GetOrder(call, callback) {
    const started = Date.now();
    const opts = PROPAGATE ? { deadline: call.getDeadline() } : {};
    orders.GetOrder(call.request, opts, (err, order) => {
      console.log(`gateway: downstream answered after ${Date.now() - started}ms`, err ? grpc.status[err.code] : 'OK');
      callback(err, order);
    });
  },
  WatchOrderStatus(call) { call.end(); },
});
server.bindAsync('0.0.0.0:50052', grpc.ServerCredentials.createInsecure(), (err) => {
  if (err) throw err;
  console.log(`gateway on 50052, PROPAGATE=${PROPAGATE}`);
});
```

Chạy `node gateway.js` ở terminal thứ ba, rồi
`TARGET=localhost:50052 node client.js SLOW 500`. Restart gateway với
`PROPAGATE=1 node gateway.js` và làm lại. So sánh log của cả ba process.

<details><summary>Kết quả mong đợi</summary>

- Không propagate: client fail ở khoảng 500 ms, nhưng call xuống downstream của gateway **không có deadline**. Orders server log `SLOW done, cancelled=false`, còn gateway log `downstream answered after ~3000ms OK`. Mọi hop vẫn cặm cụi làm cho một caller đã bỏ đi từ lâu.
- Với `PROPAGATE=1`: `call.getDeadline()` chuyển deadline tuyệt đối của client xuống call downstream. Gateway log `downstream answered after ~490ms DEADLINE_EXCEEDED`, và orders server giờ log `cancelled=true`. Cả chuỗi cùng bỏ cuộc một lúc (mục 5.4).
- Trong service thật, hãy chừa lại một ít thời gian cho phần việc của chính mình, và đừng bao giờ *kéo dài* deadline nhận được.

</details>

### Task 8 — Nâng cao: giới hạn 4 MB (dễ)

Chạy `node client.js BIG`. Field `note` của nó dài 5 MiB.

<details><summary>Kết quả mong đợi</summary>

`RESOURCE_EXHAUSTED 8 Received message larger than max (5242898 vs 4194304)`.
Server gửi đi vô tư, nhưng **bên nhận** từ chối: grpc-js mặc định giới hạn
receive message ở 4 MiB (mục 7). Bạn *có thể* nâng giới hạn bằng channel
option `'grpc.max_receive_message_length'` phía client, nhưng với payload lớn
thì cách sửa tốt hơn là phân trang hoặc dùng streaming RPC gửi từng chunk.

</details>

### Tự kiểm tra hiểu biết

1. Dashboard monitoring đếm số response HTTP 5xx từ các gRPC service và hiển thị 0 lỗi. Vì sao con số đó vô nghĩa?
2. Một call `CreateOrder` fail với `DEADLINE_EXCEEDED`. Order đã được tạo chưa? Điều đó ảnh hưởng gì tới việc retry?
3. Đổi tên field ở Task 6 thì không sao. Vì sao dùng lại number của một field đã xoá lại nguy hiểm, kể cả khi cùng kiểu dữ liệu?
4. Bạn chạy 3 replica sau một Kubernetes Service kiểu `ClusterIP`, và một pod nhận gần như toàn bộ traffic gRPC. Vì sao?
5. Vì sao tạo client (channel) mới cho mỗi request đến là ý tưởng tồi?
6. Khi nào bạn *không* nên chọn gRPC cho một API mới?

<details><summary>Đáp án</summary>

1. Lỗi gRPC thường đi dưới dạng HTTP 200 kèm `grpc-status` khác 0 trong trailers (Task 1). Phải đếm `grpc-status` (ví dụ từ metrics của interceptor), không phải `:status`.
2. Không biết được. Deadline chỉ có nghĩa là client đã thôi chờ. Server có thể đã commit order ngay trước hoặc ngay sau đó, hoặc chưa hề. Retry mù quáng có thể tạo order trùng, nên hãy làm method idempotent (ví dụ request ID do client sinh ra, xem [Idempotency](../../distributed-systems/idempotency/vi.md)) trước khi retry.
3. Client cũ và các message đã lưu vẫn dùng number đó với ý nghĩa cũ. Reader mới decode chúng vào field mới mà không báo lỗi gì, nên bạn nhận dữ liệu sai một cách âm thầm. Đó là lý do các number đã xoá phải được `reserved`.
4. `ClusterIP` cân bằng tải ở L4: nó chọn pod theo từng **connection** TCP. Một gRPC client giữ một HTTP/2 connection sống lâu và multiplex mọi RPC lên đó, nên toàn bộ request của client đó dồn vào một pod. Dùng client-side LB với headless Service, hoặc L7 proxy hay service mesh (mục 7).
5. Một channel phải làm name resolution, handshake TCP (và TLS), setup HTTP/2, và nó được thiết kế để sống lâu và dùng chung (mục 5.3). Tạo mới cho mỗi request làm tăng latency, tạo connection liên tục và bỏ phí multiplexing. Hãy tạo một lần lúc khởi động rồi dùng lại.
6. Khi bên dùng là browser hoặc bên thứ ba (họ sẽ cần gRPC-Web cộng thêm proxy), khi bạn cần HTTP caching hoặc CDN, khi có một hop nào đó không hỗ trợ HTTP/2 end to end, hoặc khi công việc kiểu fire-and-forget mà queue hợp hơn (mục 10).

</details>

## Tài liệu tham khảo

- Spec gRPC over HTTP/2: https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md
- Status codes: https://grpc.io/docs/guides/status-codes/
- Core concepts: https://grpc.io/docs/what-is-grpc/core-concepts/
- Protobuf encoding: https://protobuf.dev/programming-guides/encoding/
- Protocol gRPC-Web: https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-WEB.md
- Load balancing: https://grpc.io/blog/grpc-load-balancing/
