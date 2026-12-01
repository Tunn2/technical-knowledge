# gRPC

> **One-line mental model:** gRPC lets a service call a function on another
> machine as if it were a local method — the contract is a `.proto` file,
> the payload is Protobuf, and the transport is HTTP/2.

Related topics (planned):
RPC (`../rpc/`) · HTTP/2 (`../http2/`) · Protobuf (`../../backend/protobuf/`) ·
Serialization (`../../backend/serialization/`) · REST (`../../backend/rest/`) ·
[GraphQL](../../backend/graphql/en.md)

---

## 1. What is it?

gRPC is an open-source **RPC (Remote Procedure Call) framework**, originally
built at Google (from its internal system *Stubby*), open-sourced in 2015, and
now a CNCF project.

It is really four things bundled together:

| Layer              | What gRPC uses                          |
|--------------------|-----------------------------------------|
| Contract / IDL     | `.proto` files (Protocol Buffers IDL)   |
| Serialization      | Protobuf binary encoding (by default)   |
| Transport          | HTTP/2 (streams, frames, trailers)      |
| Code generation    | `protoc` + language plugins → client stubs and server interfaces |

Plus a runtime library per language that handles connections, deadlines,
cancellation, metadata, retries, load balancing, and status codes.

## 2. Why does it exist?

Inside a company with hundreds of services, service-to-service calls happen
millions of times per second. With hand-written JSON-over-HTTP/1.1 APIs you
repeatedly hit the same problems:

- **No enforced contract** — each client hand-writes request structs and URL
  strings; drift between client and server is found in production.
- **Text serialization cost** — JSON is verbose and slower to parse than a
  compact binary format.
- **HTTP/1.1 limitations** — one in-flight request per connection (pipelining
  is practically unused), so clients open many connections.
- **No standard for streaming, deadlines, cancellation, or error codes** —
  every team reinvents them.

gRPC standardizes all of this across languages.

## 3. What problem does it solve?

- **Typed, cross-language contracts**: define the API once in `.proto`,
  generate Go, Java, Node, Python, C#… clients and servers.
- **Efficient wire format**: small binary messages, fast encode/decode.
- **Multiplexing**: many concurrent calls on one TCP connection.
- **Streaming as a first-class feature**: server, client, and bidirectional.
- **Uniform semantics**: deadlines, cancellation, metadata, and a fixed set of
  status codes that every language understands the same way.

## 4. How does it work?

### 4.1 Simple mental model

```
Your code                                          Their code
─────────                                          ──────────
client.GetOrder({id})                       ┌──▶  getOrder(req) { return order }
      │                                     │
  generated stub                        generated server skeleton
      │  serialize (Protobuf)               ▲  deserialize
      ▼                                     │
  gRPC runtime ─── HTTP/2 stream over TCP/TLS ─── gRPC runtime
```

You call a method. The stub serializes the arguments, sends them, waits for
the result, deserializes it, and returns it (or raises an error with a status
code).

### 4.2 Actual mechanism — step by step (unary call)

1. **Contract**: you write `order.proto`.
2. **Codegen**: `protoc` produces a client stub and a server interface.
3. **Channel**: the client creates a *channel* to `orders.internal:50051`. The
   channel resolves DNS (or another resolver), picks backends via a load
   balancing policy, and maintains one or more HTTP/2 connections
   (*subchannels*).
4. **Call**: `GetOrder(req)` opens a **new HTTP/2 stream** on an existing
   connection (each RPC = one stream).
5. **Request headers** are sent as an HTTP/2 `HEADERS` frame.
6. **Request message** is Protobuf-encoded, wrapped in a 5-byte
   length prefix, and sent in `DATA` frames. The last one sets `END_STREAM`.
7. The server routes by `:path` (`/shop.v1.OrderService/GetOrder`), decodes,
   runs your handler.
8. **Response** = `HEADERS` (`:status 200`) → `DATA` (response message) →
   **trailers** (`HEADERS` with `grpc-status`, `grpc-message`, `END_STREAM`).
9. The client runtime reads `grpc-status` from the trailers. `0` → return the
   message; anything else → throw/return an error with that code.

### 4.3 What goes on the wire (from the gRPC HTTP/2 protocol spec)

Request:

```
HEADERS (flags = END_HEADERS)
  :method = POST
  :scheme = https
  :path = /shop.v1.OrderService/GetOrder
  :authority = orders.internal:50051
  content-type = application/grpc          # or application/grpc+proto
  te = trailers                            # required
  grpc-timeout = 1S                        # deadline, relative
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
  grpc-message = ...                         # only on error, percent-encoded
```

Important detail: **HTTP status is almost always 200**, even when the RPC
fails. The real outcome is `grpc-status` in the trailers. If the server fails
immediately, it can send a *Trailers-Only* response: a single `HEADERS` frame
that contains `:status 200` + `grpc-status` together, with no body.

### 4.4 Length-Prefixed-Message framing

Every message (request or response, streaming or not) is framed like this:

```
┌───────────────┬──────────────────────────┬─────────────────────┐
│ Compressed    │ Message-Length           │ Message             │
│ flag (1 byte) │ (4 bytes, big-endian)    │ (Length bytes)      │
└───────────────┴──────────────────────────┴─────────────────────┘
```

Concrete example. Given:

```proto
message GetOrderRequest { string order_id = 1; }
```

and `order_id = "A1"`:

```
Protobuf bytes:  0a 02 41 31
                 │  │  └──┴─ "A1"
                 │  └─ length = 2
                 └─ tag = (field 1 << 3) | wire type 2 (length-delimited)

gRPC frame:      00 | 00 00 00 04 | 0a 02 41 31
                 │    └ length 4    └ message
                 └ not compressed
```

Note: the field *name* `order_id` never appears on the wire — only the field
**number** `1`. That is why field numbers are the real contract.

This framing is what makes streaming natural: an HTTP/2 stream is just a
sequence of these frames in each direction; the receiver cuts messages using
the length prefix. HTTP/2 `DATA` frame boundaries do **not** need to align
with message boundaries.

## 5. Core concepts

### 5.1 The `.proto` contract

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
  reserved 5;             // field 5 was removed; never reuse the number
}

enum OrderState {
  ORDER_STATE_UNSPECIFIED = 0;
  ORDER_STATE_PENDING = 1;
  ORDER_STATE_PAID = 2;
}
```

### 5.2 Four RPC types

| Type              | Request      | Response     | Example use                         |
|-------------------|--------------|--------------|-------------------------------------|
| Unary             | 1 message    | 1 message    | GetUser, CreateOrder                |
| Server streaming  | 1 message    | N messages   | Watch status, stream search results |
| Client streaming  | N messages   | 1 message    | Upload metrics/chunks, then summary |
| Bidirectional     | N messages   | N messages   | Chat, real-time sync, game state    |

All four use the **same wire mechanism** — one HTTP/2 stream, length-prefixed
messages in both directions. "Unary" is simply the case where each side sends
exactly one message.

### 5.3 Channel, subchannel, stub

- **Stub**: the generated client object you call methods on.
- **Channel**: a logical connection to a *target* (e.g. `dns:///orders:50051`).
  Owns name resolution, load balancing, reconnection. Create it once and
  reuse it — it is expensive and designed to be long-lived.
- **Subchannel**: one actual connection to one backend address.

### 5.4 Deadlines and cancellation

- A client sets a **deadline** (absolute time). It is sent as `grpc-timeout`
  (relative, e.g. `100m` = 100 ms; units `H M S m u n`).
- When the deadline expires, the client gets `DEADLINE_EXCEEDED` and the stream
  is reset (`RST_STREAM`), so the server sees the call as cancelled.
- Servers should **propagate** the remaining deadline to downstream calls, so
  a whole call chain gives up together instead of doing wasted work.

gRPC has **no default deadline** in most implementations — a call with no
deadline can wait forever. Always set one.

### 5.5 Metadata

Key/value pairs, sent as HTTP/2 headers (and trailers from the server). Used
for auth tokens, request IDs, tracing context. Keys ending in `-bin` carry
binary values (base64-encoded on the wire). Keys starting with `grpc-` are
reserved.

### 5.6 Status codes

| Code | Name                | Typical meaning                          |
|------|---------------------|------------------------------------------|
| 0    | OK                  | Success                                   |
| 1    | CANCELLED           | Caller cancelled                          |
| 2    | UNKNOWN             | Unknown error (e.g. uncaught exception)   |
| 3    | INVALID_ARGUMENT    | Bad input (≈ HTTP 400)                    |
| 4    | DEADLINE_EXCEEDED   | Timed out                                 |
| 5    | NOT_FOUND           | ≈ 404                                     |
| 6    | ALREADY_EXISTS      | ≈ 409 on create                           |
| 7    | PERMISSION_DENIED   | ≈ 403                                     |
| 8    | RESOURCE_EXHAUSTED  | Quota / rate limit (≈ 429)                |
| 9    | FAILED_PRECONDITION | System not in required state              |
| 10   | ABORTED             | Concurrency conflict, retry at higher level |
| 11   | OUT_OF_RANGE        | Past valid range                          |
| 12   | UNIMPLEMENTED       | Method not implemented                    |
| 13   | INTERNAL            | Internal invariant broken                 |
| 14   | UNAVAILABLE         | Transient; usually safe to retry          |
| 15   | DATA_LOSS           | Unrecoverable data loss                   |
| 16   | UNAUTHENTICATED     | Missing/invalid credentials (≈ 401)       |

For richer errors, Google's `google.rpc.Status` model (with `details` such as
`BadRequest`, `RetryInfo`) is carried in the `grpc-status-details-bin`
trailer.

### 5.7 Interceptors

Middleware for RPCs, on both client and server: auth, logging, metrics,
tracing, retries. Equivalent to HTTP middleware, but aware of RPC semantics
(method name, status code, streaming).

### 5.8 Schema evolution rules (Protobuf)

- Adding a field is safe — old readers skip unknown fields.
- Never change a field's number or reuse a removed number (`reserved` it).
- Renaming a field is wire-compatible (names are not on the wire), but breaks
  JSON mapping and generated code.
- Changing a field's type is usually unsafe.

## 6. Practical example (Node.js with `@grpc/grpc-js`)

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
    call.on('cancelled', () => clearInterval(timer));  // client gave up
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
  { deadline: Date.now() + 500 },          // always set a deadline
  (err, order) => {
    if (err) return console.error(grpc.status[err.code], err.details);
    console.log(order);
  },
);
```

Calling it from the terminal (requires server reflection or the `.proto`):

```bash
grpcurl -plaintext -d '{"order_id":"A1"}' localhost:50051 shop.v1.OrderService/GetOrder
```

## 7. Real-world backend usage

- **Internal microservice communication** (east-west traffic) — the most
  common use. Public API stays REST/JSON; internal calls use gRPC.
- **Streaming pipelines**: telemetry ingestion, log shipping, event feeds.
- **Infrastructure APIs**: Kubernetes CRI (kubelet ↔ container runtime),
  etcd v3 API, Envoy's xDS control-plane API, many Google Cloud APIs.
- **Mobile ↔ backend** where bandwidth matters.

Typical architecture:

```
          Internet (REST/JSON, GraphQL)
                     │
              ┌──────▼──────┐
              │ API Gateway │   (may transcode JSON → gRPC)
              └──────┬──────┘
         gRPC        │         gRPC
     ┌───────────────┼───────────────┐
┌────▼────┐     ┌────▼────┐     ┌────▼─────┐
│ Orders  │────▶│ Payment │     │ Inventory│
└─────────┘gRPC └─────────┘     └──────────┘
```

Operational concerns you *will* hit:

- **Load balancing**: HTTP/2 connections are long-lived and multiplex many
  RPCs. An L4 (TCP) load balancer balances *connections*, not *requests*, so
  one backend can get all the traffic from a client. Fixes: L7 proxy that
  understands HTTP/2 (Envoy, Linkerd, Istio, NGINX gRPC proxy), or client-side
  load balancing (`round_robin` policy, xDS). In Kubernetes, a normal
  `ClusterIP` Service is L4 — use a headless Service + client-side LB or a
  mesh.
- **Health checks**: standard `grpc.health.v1.Health` service.
- **Keepalive**: HTTP/2 `PING` frames detect dead connections; misconfigured
  keepalive gets connections closed by the server (`GOAWAY`,
  "too_many_pings").
- **Message size limits**: many implementations default to a 4 MB max receive
  message size. Large payloads → use streaming/chunking.
- **Retries**: configured via the *service config* (`retryPolicy` with
  `retryableStatusCodes`, e.g. `UNAVAILABLE`). Only retry idempotent methods.
- **Debugging**: binary payloads are not human-readable; use `grpcurl`,
  server reflection, and interceptor logging.

## 8. Comparison with related concepts

| Aspect             | gRPC                         | REST + JSON                    | GraphQL                   |
|--------------------|------------------------------|--------------------------------|---------------------------|
| Model              | Call methods (verbs)         | Manipulate resources (nouns)   | Query a graph              |
| Contract           | `.proto`, mandatory          | OpenAPI, optional              | Schema, mandatory          |
| Payload            | Binary Protobuf              | Text JSON                      | JSON                       |
| Transport          | HTTP/2 required              | Any HTTP version               | Usually HTTP/1.1 or 2      |
| Streaming          | Built-in, 4 modes            | SSE / chunked / WebSockets     | Subscriptions (extra)      |
| Browser support    | Needs gRPC-Web + proxy       | Native                         | Native                     |
| HTTP caching       | Not usable (all POST)        | Native (GET, ETag, CDN)        | Hard                       |
| Human debuggable   | Needs tools                  | `curl` and read it             | Fairly easy                |
| Best fit           | Internal service-to-service  | Public APIs                    | Flexible client-driven reads |

Other neighbors:

- **Thrift**: similar idea (IDL + binary + RPC) from Facebook; pluggable
  transports, not tied to HTTP/2.
- **WebSockets**: raw bidirectional byte/message channel; no contract, no
  typed RPC semantics.
- **Message queues (Kafka, RabbitMQ)**: asynchronous, decoupled in time.
  gRPC is synchronous request/response (even streaming requires both sides
  alive at the same time).
- **gRPC-Web / Connect**: browsers can't control HTTP/2 framing or read
  trailers reliably through `fetch`, so gRPC-Web encodes trailers into the
  body and usually needs a proxy (e.g. Envoy). Connect is a separate protocol
  (by Buf) that supports gRPC, gRPC-Web, and its own simpler HTTP protocol.

## 9. Common misconceptions

- **"gRPC is faster than REST, period."** The biggest wins are Protobuf vs
  JSON and connection multiplexing. For small, infrequent calls the
  difference is often negligible; database latency dominates.
- **"gRPC is a protocol separate from HTTP."** It *is* HTTP/2 — specific
  headers, POST requests, a body format, and trailers.
- **"HTTP 200 means success."** Check `grpc-status`, not `:status`.
- **"gRPC requires Protobuf."** Protobuf is the default and near-universal,
  but the framework is codec-pluggable (e.g. `application/grpc+json`).
- **"Streaming is free."** Long-lived streams pin to one backend, complicate
  load balancing, deploys (connections must drain), and retries.
- **"One connection is always enough."** HTTP/2 servers limit concurrent
  streams per connection (`SETTINGS_MAX_CONCURRENT_STREAMS`, commonly 100);
  beyond that, calls queue.
- **"The runtime sets a sensible default timeout."** Usually there is none.
- **"Renaming a field breaks clients."** Not on the binary wire (numbers
  matter), though it does break JSON transcoding and code.

## 10. Backend perspective

When to use gRPC:

- Internal, polyglot microservices where you control both ends.
- High call volume where serialization and connection overhead matter.
- You need streaming with clear contracts.
- You want a strictly enforced, versioned API contract.

When NOT to use it:

- Public APIs consumed by third parties or browsers directly.
- You need HTTP caching / CDNs.
- Your infrastructure (old LBs, proxies, firewalls) doesn't handle HTTP/2
  end-to-end.
- Async, fire-and-forget workflows — use a queue.

Checklist for production gRPC:

1. Set deadlines on every call; propagate them downstream.
2. Reuse channels; don't create one per request.
3. Solve L7 / client-side load balancing before going live.
4. Map domain errors to correct status codes (don't return everything as
   `UNKNOWN`/`INTERNAL`).
5. Version packages (`shop.v1`), `reserved` removed fields, and lint/diff
   schemas in CI (e.g. `buf breaking`).
6. Add interceptors for auth, logging, metrics, tracing.
7. Implement `grpc.health.v1` and enable reflection in non-prod.
8. Use TLS (or mTLS inside a mesh).

## 11. Summary / mental model

```
Simple mental model   : call a remote function like a local one, with a typed contract.
Actual mechanism      : each call = one HTTP/2 stream; POST /pkg.Service/Method;
                        body = length-prefixed Protobuf messages; outcome in trailers.
Implementation detail : channels, subchannels, name resolution, LB policies,
                        interceptors, keepalive, max message size (often 4 MB).
Specification         : gRPC over HTTP/2 protocol spec (PROTOCOL-HTTP2.md),
                        status codes spec, Protobuf language/encoding spec.
```

Remember these three sentences:

1. **The `.proto` file is the API; field numbers are the real contract.**
2. **One RPC = one HTTP/2 stream; the result is in the trailers.**
3. **Always set deadlines, and plan for request-level (L7) load balancing.**

## 12. Practice assignment

Goal: see a gRPC call on the wire with your own eyes, then reproduce the
classic gRPC bugs (no deadline, wasted work after the client gave up, wrong
status codes, "cleaning up" a `.proto`) and fix them. Time: ~1–2 hours.

Tested with Node.js 22, `@grpc/grpc-js` 1.14 and `@grpc/proto-loader` 0.8.
Error texts quoted below come from `@grpc/grpc-js`; other languages word
them differently, but the status codes are the same.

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

`load.js` (shared loader, same options as section 6):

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

`client.js` (usage: `node client.js <order_id> [deadline_ms]`):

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

Run `node server.js` in terminal 1 and keep it open (restart it whenever you
edit it). Use terminal 2 for everything else.

### Task 1 — Observe a unary call on the wire (easy)

```bash
node client.js A1
node client.js NOPE
```

Now bypass the gRPC library and speak raw HTTP/2 with `curl` (the macOS
system curl supports `--http2-prior-knowledge`). Build the request frame by
hand. These are exactly the bytes from section 4.4:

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

Answer before looking: what HTTP status does the "ZZ" (not found) call get?
Where is `grpc-status`? Then decode `a1.out` byte by byte. Finally, call
`/shop.v1.OrderService/Nope` the same way and note the `grpc-status`.

<details><summary>Expected result</summary>

- `node client.js A1` prints the order (`total_cents: '4200'` is a string because of `longs: String`). `NOPE` prints `NOT_FOUND 5 order not found`.
- Both curl calls get **`HTTP/2 200`**.
- A1: response headers, then the body, then trailers `grpc-status: 0` (grpc-js also sends `grpc-message: OK`).
- ZZ: a **Trailers-Only** response. `grpc-status: 5` and `grpc-message: order%20not%20found` (percent-encoded) sit in the same header block as `:status 200`, and there is no body (`xxd` prints nothing).
- `a1.out` is `00 | 00 00 00 0d | 0a 02 41 31 12 02 43 39 18 e8 20 20 02`: not compressed, 13-byte message; field 1 = "A1", field 2 = "C9", field 3 = varint `e8 20` = 4200, field 4 = 2 (`ORDER_STATE_PAID`). `note` is empty, so proto3 doesn't send it at all.
- `Nope` returns `grpc-status: 12` (`UNIMPLEMENTED`), again with HTTP 200.

</details>

### Task 2 — Observe streaming and cancellation (easy)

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

Run `node watch.js`, then `node watch.js 1` (cancel after the first
message). Compare the client output and the server log. Bonus: call
`WatchOrderStatus` with the curl command from Task 1 and `xxd` the output.

<details><summary>Expected result</summary>

- `node watch.js`: three `data` lines about 1 s apart, then `status OK`, `end`.
- `node watch.js 1`: one `data` line, then `error CANCELLED Cancelled on client`, `status CANCELLED`, `end`. The server log shows only `sending #1`, then `stream: client cancelled`. The cancellation (`RST_STREAM`) reached the server and the timer stopped.
- In grpc-js 1.14 the server's `'cancelled'` event also fires when the stream closes after a normal finish, so you may see `client cancelled` after `#3` too. The real difference is that `#2` and `#3` are never sent.
- With curl, the body is three length-prefixed messages back to back (`00 00000006 0a024131 1001` three times) on **one** HTTP/2 stream, followed by `grpc-status: 0`. Same framing as unary, just more messages (section 5.2).

</details>

### Task 3 — Break it: the call that never returns (medium)

```bash
node client.js X9
```

Wait 30 seconds. What happens? Read the handler: what is wrong? Then run
`node client.js X9 1000`.

<details><summary>Expected result</summary>

- Without a deadline, the client **hangs forever**. The handler hits the cancelled-order branch, logs, and `return`s without calling `callback`. Nothing ever closes the stream, and gRPC has no default deadline (section 5.4). In production that is a request, a stream slot and maybe a user, all waiting forever.
- With a deadline: `~1000ms DEADLINE_EXCEEDED 4 Deadline exceeded after 1.00…s,…` (grpc-js appends timing details to the message).
- Two fixes, and you need both: (1) every handler path must finish the call, here `return callback({ code: grpc.status.NOT_FOUND, message: 'order not found' })`; (2) every client call sets a deadline, so a server bug can't hang the caller.

</details>

### Task 4 — Break it: the client gave up, the server didn't (medium)

```bash
node client.js SLOW 500
```

Watch the server log for the next 3 seconds. Then change the `SLOW` branch
so the server stops working as soon as the client goes away.

<details><summary>Solution</summary>

The client gets `DEADLINE_EXCEEDED` after ~500 ms, but 3 s later the server
still logs `SLOW done, cancelled=true, sending response`. It finished the
"query" for nobody. The runtime knew (`call.cancelled` is `true`), but your
code never checked.

Fix: turn the `'cancelled'` event into an `AbortSignal` and pass it to the
slow work. Many real clients accept a signal too, e.g. `fetch(url, { signal })`.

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

The server now logs `SLOW aborted early` right after the deadline. For
cheaper cases, checking `if (call.cancelled) return;` between steps is
enough.

</details>

### Task 5 — Break it: everything is `UNKNOWN` (medium)

In `server.js`, replace the not-found line with the "obvious" version a
Node developer would write, restart the server, and run
`node client.js NOPE`. Then try a plain `throw` (version B), restart, and run
`node client.js NOPE` followed by `node client.js A1`.

```js
if (!order) return callback(new Error('order not found'));   // version A
if (!order) throw new Error('order not found');              // version B
```

What does the client get each time? What happened to the server in B? Why
does the status code matter beyond the log line?

<details><summary>Expected result</summary>

- Version A: `UNKNOWN 2 order not found`. An `Error` without a `code` becomes `UNKNOWN`.
- Version B: `UNAVAILABLE 14 Connection dropped`, and the **server process dies**. `GetOrder` is `async`, so the `throw` becomes a rejected promise that nobody handles, and Node exits on unhandled rejections by default (since Node 15). The next call (`A1`) fails with `UNAVAILABLE … ECONNREFUSED`. One bad order ID took the service down for everyone. (In a non-`async` handler, grpc-js 1.14 catches a synchronous `throw` and returns `UNKNOWN 2 Unknown error`. You lose your message, but the server survives.)
- Why the code matters: callers branch on the **code**, not the text. A gateway can't map `UNKNOWN` to HTTP 404, alerts fire on "server errors" that are really client mistakes, and a retry policy can't tell "retry" (`UNAVAILABLE`) from "never retry" (`NOT_FOUND`, `INVALID_ARGUMENT`). Map domain errors to the right code (sections 5.6 and 10), and wrap `async` handlers in a `try/catch` that calls `callback` with a proper status.

</details>

### Task 6 — Break it: "cleaning up" the `.proto` (medium)

A teammate edits the client's copy of the contract. Make two copies:

```bash
sed 's/message GetOrderRequest { string order_id = 1; }/message GetOrderRequest { string order_id = 2; }/' order.proto > renumbered.proto
sed 's/message GetOrderRequest { string order_id = 1; }/message GetOrderRequest { string id = 1; }/' order.proto > renamed.proto
```

In `client.js`, change `load()` to `load('renumbered.proto')` and run
`node client.js A1`. Then use `load('renamed.proto')` and send
`{ id: id }` instead of `{ order_id: id }`. Predict each result first.

<details><summary>Expected result</summary>

- Renumbered: `NOT_FOUND 5 order not found`, and the server logs `GetOrder("")`. The client sent field **2**. The server only knows field 1, skips 2 as an unknown field, and sees the default empty string. No decode error, just silently wrong data.
- Renamed: works and returns order A1. Names are not on the wire, only the number `1` (section 4.4).
- Lesson: field numbers are the contract. Never change or reuse them, `reserved` removed ones, and let CI catch it (`buf breaking`).

</details>

### Task 7 — Stretch: deadline propagation (hard)

Use the original `SLOW` branch from Setup (without the Task 4 fix) so the
difference is easy to see. Add a gateway on port 50052 that forwards
`GetOrder` to the orders service.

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

Run `node gateway.js` in a third terminal, then
`TARGET=localhost:50052 node client.js SLOW 500`. Restart the gateway with
`PROPAGATE=1 node gateway.js` and repeat. Compare the logs of all three
processes.

<details><summary>Expected result</summary>

- Without propagation: the client fails at ~500 ms, but the gateway's downstream call has **no deadline**. The orders server logs `SLOW done, cancelled=false`, and the gateway logs `downstream answered after ~3000ms OK`. Every hop keeps working for a caller who left long ago.
- With `PROPAGATE=1`: `call.getDeadline()` hands the client's absolute deadline to the downstream call. The gateway logs `downstream answered after ~490ms DEADLINE_EXCEEDED`, and the orders server now logs `cancelled=true`. The whole chain gives up together (section 5.4).
- In real services, keep a little of the budget for your own work, and never *extend* the deadline you received.

</details>

### Task 8 — Stretch: the 4 MB limit (easy)

Run `node client.js BIG`. Its `note` field is 5 MiB.

<details><summary>Expected result</summary>

`RESOURCE_EXHAUSTED 8 Received message larger than max (5242898 vs 4194304)`.
The server sent it happily, but the **receiver** rejected it: grpc-js
defaults to a 4 MiB max receive size (section 7). You *can* raise it with the
client channel option `'grpc.max_receive_message_length'`, but the better fix
for big payloads is paging or a streaming RPC that sends chunks.

</details>

### Check your understanding

1. A monitoring dashboard counts HTTP 5xx responses from your gRPC services and shows 0 errors. Why is that number meaningless?
2. A `CreateOrder` call fails with `DEADLINE_EXCEEDED`. Was the order created? What does that mean for retries?
3. Renaming a field was fine in Task 6. Why is reusing the number of a removed field dangerous, even with the same type?
4. You run 3 replicas behind a Kubernetes `ClusterIP` Service, and one pod gets almost all the gRPC traffic. Why?
5. Why is creating a new client (channel) for every incoming request a bad idea?
6. When would you *not* choose gRPC for a new API?

<details><summary>Answers</summary>

1. gRPC failures normally travel as HTTP 200 with a non-zero `grpc-status` in the trailers (Task 1). Count `grpc-status` (e.g. from interceptor metrics), not `:status`.
2. You don't know. The deadline only means the client stopped waiting. The server may have committed the order just before or after, or not at all. Blind retries can create duplicates, so make the method idempotent (e.g. a client-generated request ID, see [Idempotency](../../distributed-systems/idempotency/en.md)) before you retry it.
3. Old clients and stored messages still use that number with the old meaning. A new reader decodes them into the new field without any error, which gives you silently wrong data. That's why removed numbers are `reserved`.
4. `ClusterIP` balances at L4: it picks a pod per TCP **connection**. A gRPC client keeps one long-lived HTTP/2 connection and multiplexes every RPC over it, so all of that client's requests land on one pod. Use client-side LB with a headless Service, or an L7 proxy or mesh (section 7).
5. A channel does name resolution, TCP (and TLS) handshakes and HTTP/2 setup, and it is designed to be long-lived and shared (section 5.3). One per request adds latency and connection churn and throws away multiplexing. Create it once at startup and reuse it.
6. When the consumers are browsers or third parties (they'd need gRPC-Web plus a proxy), when you want HTTP caching or a CDN, when some hop doesn't support HTTP/2 end to end, or when the work is fire-and-forget and a queue fits better (section 10).

</details>

## References

- gRPC over HTTP/2 spec: https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md
- Status codes: https://grpc.io/docs/guides/status-codes/
- Core concepts: https://grpc.io/docs/what-is-grpc/core-concepts/
- Protobuf encoding: https://protobuf.dev/programming-guides/encoding/
- gRPC-Web protocol: https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-WEB.md
- Load balancing: https://grpc.io/blog/grpc-load-balancing/
