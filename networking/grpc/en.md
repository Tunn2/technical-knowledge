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

## References

- gRPC over HTTP/2 spec: https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md
- Status codes: https://grpc.io/docs/guides/status-codes/
- Core concepts: https://grpc.io/docs/what-is-grpc/core-concepts/
- Protobuf encoding: https://protobuf.dev/programming-guides/encoding/
- gRPC-Web protocol: https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-WEB.md
- Load balancing: https://grpc.io/blog/grpc-load-balancing/
