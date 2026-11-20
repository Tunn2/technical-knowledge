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

## Tài liệu tham khảo

- Spec gRPC over HTTP/2: https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md
- Status codes: https://grpc.io/docs/guides/status-codes/
- Core concepts: https://grpc.io/docs/what-is-grpc/core-concepts/
- Protobuf encoding: https://protobuf.dev/programming-guides/encoding/
- Protocol gRPC-Web: https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-WEB.md
- Load balancing: https://grpc.io/blog/grpc-load-balancing/
