# HTTP (HyperText Transfer Protocol)

> **One-line mental model:** HTTP is a stateless **request/response** protocol:
> a client sends a *method* + *target* + *headers* + optional *body*, and the
> server answers with a *status code* + *headers* + optional *body*. Split it
> into two layers in your head: **semantics** (what methods, status codes and
> headers *mean*, the same in every version) and **wire format** (how those
> messages are framed on the connection: text in HTTP/1.1, binary frames in
> HTTP/2 and HTTP/3).

Related topics:
[gRPC](../grpc/en.md) (an RPC framework built on HTTP/2) ·
[GraphQL](../../backend/graphql/en.md) (usually one `POST /graphql` endpoint over HTTP) ·
[Idempotency](../../distributed-systems/idempotency/en.md) (which HTTP methods are safe to retry) ·
[Event Loop](../../runtime/event-loop/en.md) (how Node.js serves many HTTP connections on one thread) ·
[Connection Pooling](../../database/connection-pooling/en.md) (same idea as HTTP keep-alive, for DB connections) ·
TCP (`../tcp/`, planned) · TLS / HTTPS (`../tls/`, planned) · DNS (`../dns/`, planned) ·
REST (`../../backend/rest/`, planned) · HTTP caching (`../http-caching/`, planned) ·
WebSockets (`../websockets/`, planned)

---

## 1. What is it?

HTTP is the application-layer protocol that almost every backend speaks:
browsers, mobile apps, service-to-service calls, webhooks, load balancers,
CDNs, gRPC.

A complete HTTP/1.1 exchange is just text over a TCP connection:

```
Request (client → server)                  Response (server → client)
──────────────────────────                 ──────────────────────────
GET /users/42 HTTP/1.1          ← request line    HTTP/1.1 200 OK               ← status line
Host: api.example.com           ← headers         Content-Type: application/json
Accept: application/json                          Content-Length: 25
Authorization: Bearer eyJ...                      Cache-Control: no-cache
                                ← empty line                                    ← empty line
                                ← (no body)       {"id":42,"name":"Ada"}        ← body
```

Every HTTP message has the same shape:

```
start line      (request line or status line)
header fields   (name: value, one per line)
empty line      (CRLF)
body            (optional; its length must be knowable, see §4.3)
```

## 2. Why does it exist?

HTTP was created in the early 1990s (Tim Berners-Lee at CERN) to fetch
hypertext documents. It won far beyond that because it gives you, for free:

- A **uniform interface**: the same handful of methods (`GET`, `POST`, `PUT`,
  `DELETE`, ...) works for every resource, so generic tools (curl, browsers,
  proxies, caches, load balancers, API gateways) can work with *any* HTTP
  service without knowing its business logic.
- **Self-describing messages**: headers say what the body is
  (`Content-Type`), how long it is (`Content-Length`), whether it can be
  cached (`Cache-Control`), who is asking (`Authorization`).
- **Intermediaries**: proxies, CDNs and load balancers can sit in the middle
  and understand enough of the message to route, cache, compress or reject it.

## 3. What problem does it solve?

Raw TCP gives you a reliable **byte stream** between two machines, nothing
more. It doesn't tell you where one message ends, what a message means,
whether it failed, or whether it's safe to retry. Every application would have
to invent its own protocol for that.

HTTP standardizes those answers:

| Question                                  | HTTP's answer                                     |
|-------------------------------------------|---------------------------------------------------|
| Where does a message start and end?       | Start line + headers + `Content-Length` / chunked |
| What does the client want?                | Method + target URI                               |
| Did it work? If not, whose fault?         | Status code class (2xx / 4xx / 5xx)               |
| What format is the data?                  | `Content-Type`, content negotiation (`Accept`)    |
| Can I retry this safely?                  | Method semantics: safe / idempotent               |
| Can I reuse this response?                | Caching headers (`Cache-Control`, `ETag`)         |
| Which site on this IP?                    | `Host` header (virtual hosting)                   |

## 4. How does it work?

### 4.1 Simple mental model

"A letter and a reply." The client mails a letter (request) saying *what it
wants done* to *which resource*. The server mails back a reply (response) with
a *status code* that says how it went. Each letter is independent: the server
doesn't remember previous letters (stateless) unless the letter itself carries
a reminder (a cookie or token).

### 4.2 Actual mechanism: one request over HTTP/1.1

```
client                                                        server
  │ DNS: api.example.com → 93.184.216.34                         │
  │──── TCP handshake (SYN, SYN-ACK, ACK) ─────────────────────▶│  1 round trip
  │──── TLS handshake (HTTPS only) ────────────────────────────▶│  1 more round trip (TLS 1.3)
  │──── "GET /users/42 HTTP/1.1\r\nHost: ...\r\n\r\n" ─────────▶│
  │                                       parse, route, handler │
  │◀─── "HTTP/1.1 200 OK\r\nContent-Length: 25\r\n\r\n{...}" ───│
  │                                                             │
  │  connection stays open (keep-alive) for the next request    │
```

Setting up the connection costs one or more round trips *before* any HTTP
byte is sent. That's why connection reuse (§4.4) matters so much.

### 4.3 Actual mechanism: message framing

TCP is a stream, so the receiver must know where the body ends. HTTP/1.1 has
exactly three ways (RFC 9112 §6):

```
1. Content-Length: 25         → read exactly 25 BYTES after the empty line
2. Transfer-Encoding: chunked → read chunks "<hex size>\r\n<data>\r\n" until a 0-size chunk
3. Neither (responses only)   → read until the server closes the connection
```

- `Content-Length` counts **bytes**, not characters. `"xin chào"` is 8
  characters but 9 bytes in UTF-8. Getting this wrong truncates the body and
  leaves stray bytes on the connection (Task 3 of the practice assignment).
- **Chunked** encoding lets the server start sending before it knows the total
  size (streaming, large exports, server-sent events).
- Frameworks normally compute this for you. Bugs appear when you set
  `Content-Length` by hand.

### 4.4 Actual mechanism: connections

```
HTTP/1.0 (default)     HTTP/1.1 keep-alive         HTTP/2                   HTTP/3
one request per conn   many requests, one at a     many requests at once,   like HTTP/2 but over
                       time, per connection         multiplexed as streams   QUIC (UDP), no TCP
                                                    on ONE TCP connection
conn: [req1/res1]      conn: [r1][r2][r3]           conn: [r1 r2 r3 interleaved frames]
conn: [req2/res2]
```

- **HTTP/1.1** keeps connections open by default (persistent connections).
  But on one connection, responses come back **in order**, one at a time: a
  slow response blocks the ones behind it (*head-of-line blocking*). Browsers
  work around this by opening several connections per host (commonly 6).
- **HTTP/2** splits messages into binary frames with stream IDs, so many
  requests share one connection concurrently. Headers are compressed (HPACK).
  But it still runs on TCP: one lost packet stalls *all* streams until it's
  retransmitted (TCP-level head-of-line blocking).
- **HTTP/3** runs on QUIC (over UDP), where each stream is delivered
  independently, so a lost packet only stalls its own stream. QUIC also merges
  the transport and TLS handshakes.

### 4.5 Specification: semantics vs wire format

Since 2022 the HTTP specs are split exactly along the mental model above:

| RFC      | Covers                                                                 |
|----------|------------------------------------------------------------------------|
| RFC 9110 | **HTTP Semantics**: methods, status codes, headers, content negotiation, conditional requests. Shared by all versions. |
| RFC 9111 | HTTP Caching                                                           |
| RFC 9112 | HTTP/1.1 wire format: message syntax, framing, connections             |
| RFC 9113 | HTTP/2                                                                 |
| RFC 9114 | HTTP/3                                                                 |

So `404 Not Found` and "PUT is idempotent" mean the same thing in HTTP/1.1,
2 and 3. Only the bytes on the wire differ. Your handler code doesn't change
when the load balancer upgrades the client side to HTTP/2.

## 5. Core concepts

### 5.1 Methods

| Method    | Meaning (RFC 9110)                          | Safe | Idempotent | Typical body |
|-----------|---------------------------------------------|------|------------|--------------|
| `GET`     | Get a representation of the resource        | ✅   | ✅         | none         |
| `HEAD`    | Same as GET, headers only                   | ✅   | ✅         | none         |
| `OPTIONS` | Which methods/options are supported (CORS preflight) | ✅ | ✅ | none      |
| `POST`    | Process this content (create, action, ...)  | ❌   | ❌         | yes          |
| `PUT`     | Replace the resource's state with this      | ❌   | ✅         | yes          |
| `PATCH`   | Partially modify the resource (RFC 5789)    | ❌   | ❌ (not guaranteed) | yes |
| `DELETE`  | Remove the resource                         | ❌   | ✅         | usually none |

- **Safe** = the client isn't asking for a state change (read-only by
  contract). Crawlers, link prefetchers and caches assume safe methods can be
  called freely.
- **Idempotent** = sending it N times has the same intended effect as once.
  Clients, proxies and libraries may **automatically retry** idempotent
  requests after a network failure. See
  [Idempotency](../../distributed-systems/idempotency/en.md) for making
  `POST` safe to retry.

### 5.2 Status codes

| Class | Meaning                 | Common ones                                                                 |
|-------|-------------------------|-----------------------------------------------------------------------------|
| 1xx   | Informational           | `100 Continue`, `101 Switching Protocols` (WebSocket upgrade)               |
| 2xx   | Success                 | `200 OK`, `201 Created`, `202 Accepted`, `204 No Content`                   |
| 3xx   | Redirection / not modified | `301`/`308` permanent, `302`/`307` temporary, `304 Not Modified`         |
| 4xx   | **Client** error: don't retry the same request | `400`, `401` (not authenticated), `403` (not allowed), `404`, `409 Conflict`, `412 Precondition Failed`, `422`, `429 Too Many Requests` |
| 5xx   | **Server** error: may be worth retrying | `500`, `502 Bad Gateway`, `503 Service Unavailable`, `504 Gateway Timeout` |

The class is what machines act on: monitoring counts 5xx as errors, retry
policies retry 5xx/429 but not 4xx, `fetch()` sets `res.ok` only for 2xx,
`curl -f` fails on ≥ 400, load balancers mark backends unhealthy on 5xx.

### 5.3 Headers you'll meet every day

| Header                         | Purpose                                                       |
|--------------------------------|---------------------------------------------------------------|
| `Host`                         | Which site/domain; required in HTTP/1.1 (`:authority` in h2/h3) |
| `Content-Type`                 | Format of the body (`application/json; charset=utf-8`)        |
| `Content-Length` / `Transfer-Encoding` | Body framing (§4.3)                                   |
| `Accept`, `Accept-Encoding`    | What the client can handle (content negotiation, gzip/br)     |
| `Authorization`                | Credentials (`Bearer <token>`, `Basic ...`)                   |
| `Cookie` / `Set-Cookie`        | Client-side state the browser sends back automatically       |
| `Cache-Control`, `ETag`, `If-None-Match`, `If-Match` | Caching and conditional requests        |
| `Connection`, `Keep-Alive`     | HTTP/1.1 connection management (forbidden in HTTP/2)          |
| `Location`                     | Where the new resource is (`201`) or where to go (`3xx`)      |
| `Retry-After`                  | When to retry (`429`, `503`)                                  |
| `X-Forwarded-For` / `Forwarded`| Original client IP, added by proxies                          |

Header **names are case-insensitive** (`content-type` = `Content-Type`).
HTTP/2 and HTTP/3 send them in lowercase.

### 5.4 Statelessness

Each request must carry everything the server needs to understand it. The
server may *store* state (a DB, a session store), but the *protocol* doesn't
tie request 2 to request 1, even on the same connection. "Logged in" is
implemented by the client resending a cookie or token on every request. That
is what lets a load balancer send consecutive requests to different servers.

### 5.5 Conditional requests (ETag)

```
GET /profile                         → 200, ETag: "v1", body
GET /profile  If-None-Match: "v1"    → 304 Not Modified, no body   (saves bandwidth)
PUT /profile  If-Match: "v1"         → 200 if still v1, else 412   (prevents lost updates)
```

`If-Match` gives you **optimistic concurrency control** over HTTP: two
clients editing the same resource can't silently overwrite each other.

## 6. Practical examples

### 6.1 Speak HTTP by hand

```bash
# HTTP/1.1 is text: you can type it
printf 'GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n' | nc example.com 80

# curl -v shows both directions: "> " is what you sent, "< " is what came back
curl -v https://example.com/ -o /dev/null
```

### 6.2 A minimal correct JSON endpoint (Node.js, no framework)

```js
const http = require('node:http');

http.createServer((req, res) => {
  if (req.method === 'GET' && req.url === '/users/42') {
    const body = JSON.stringify({ id: 42, name: 'Ada' });
    res.writeHead(200, {
      'content-type': 'application/json; charset=utf-8',
      'content-length': Buffer.byteLength(body),   // bytes, not body.length
    });
    return res.end(body);
  }
  res.writeHead(404, { 'content-type': 'application/json' });
  res.end(JSON.stringify({ error: 'not found' }));
}).listen(3000);
```

### 6.3 Creating a resource

```http
POST /orders HTTP/1.1
Host: api.example.com
Content-Type: application/json
Idempotency-Key: 6f1c...                       ← see the Idempotency topic

{"sku":"book","qty":1}
```

```http
HTTP/1.1 201 Created
Location: /orders/981
Content-Type: application/json

{"id":981,"sku":"book","qty":1,"status":"pending"}
```

### 6.4 Error responses with a consistent body

RFC 9457 defines `application/problem+json`, a standard error body shape:

```http
HTTP/1.1 422 Unprocessable Content
Content-Type: application/problem+json

{"type":"https://example.com/errors/out-of-stock","title":"Out of stock",
 "status":422,"detail":"SKU 'book' has 0 units left"}
```

The status code tells machines *what kind* of failure it is; the body tells
humans the details.

### 6.5 Rate limiting

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
```

A well-behaved client waits 30 seconds instead of hammering the server.

## 7. Real-world backend usage

- **Public and internal APIs** (REST-style JSON over HTTP), webhooks,
  OAuth flows: all HTTP semantics.
- **Load balancers / reverse proxies** (nginx, Envoy, AWS ALB) terminate TLS,
  read `Host` and the path to route, add `X-Forwarded-For`, health-check
  backends with HTTP requests, and count 5xx responses.
- **CDNs and caches** decide what to store based on method, status code and
  `Cache-Control` / `ETag`.
- **gRPC** is HTTP/2 underneath: each RPC is an HTTP/2 stream with
  `POST /package.Service/Method` and `content-type: application/grpc`.
- **Service-to-service clients** reuse connections through a pool/agent
  (Node's `http.Agent`, undici, Go's `http.Transport`, Java's `HttpClient`).
- **Observability:** access logs record method, path, status, latency; SLOs
  are typically "% of requests that are non-5xx and faster than X ms".

## 8. Comparison with related concepts

| Concept      | Relation to HTTP                                                                                     |
|--------------|------------------------------------------------------------------------------------------------------|
| TCP          | Transport under HTTP/1.1 and HTTP/2. Reliable byte stream; no message boundaries, no meaning.        |
| QUIC         | Transport under HTTP/3. Runs on UDP, independent streams, built-in TLS 1.3.                          |
| TLS / HTTPS  | HTTPS = HTTP over TLS. Same HTTP messages, encrypted connection. Not a different protocol.            |
| REST         | An *architectural style* that uses HTTP's uniform interface well. HTTP ≠ REST.                       |
| gRPC         | An RPC framework that uses HTTP/2 as its transport, with Protobuf bodies.                            |
| GraphQL      | A query language usually sent as `POST /graphql`. Uses little of HTTP's semantics (often 200 for everything). |
| WebSocket    | Starts as an HTTP request (`Upgrade`, `101 Switching Protocols`), then becomes a full-duplex message stream that is no longer HTTP. |
| Server-Sent Events | A long-lived HTTP response streaming `text/event-stream`. Server → client only.                |

## 9. Common misconceptions

- **"HTTP and REST are the same thing."** REST is a set of architectural
  constraints; HTTP is a protocol. Plenty of HTTP APIs aren't RESTful, and
  that's fine.
- **"Return 200 and put the error in the body."** Then `fetch().ok`,
  `curl -f`, retry policies, monitoring, load-balancer health metrics and
  caches all think the request **succeeded** (Task 2). Use the status code
  for the outcome; use the body for details.
- **"Stateless means the server has no state."** It means each *request* is
  self-contained. The server can still have a database and sessions.
- **"HTTPS is a different protocol from HTTP."** It's the same HTTP inside a
  TLS connection.
- **"HTTP/2 solved head-of-line blocking."** It solved it at the HTTP layer.
  On a lossy network, TCP itself still blocks all streams. That's why HTTP/3
  moved to QUIC.
- **"`Content-Length` is the string length."** It's the number of **bytes**
  after encoding (Task 3).
- **"A GET request can't have a body."** It *can* be sent, but RFC 9110 says
  content in a GET has no generally defined semantics, and many proxies,
  caches and libraries drop or reject it. Don't rely on it.
- **"401 means forbidden."** `401 Unauthorized` actually means
  *unauthenticated* (who are you?). `403 Forbidden` means *authenticated but
  not allowed*.
- **"PUT = update, POST = create."** The real difference is idempotency:
  `PUT` replaces the resource at a URI the client knows (idempotent);
  `POST` asks the server to process something (not idempotent). `PUT` can
  create; `POST` can update.

## 10. Backend perspective

- **Choose status codes for machines.** Retry logic, alerts and dashboards
  depend on them: 4xx = the caller must change something, 5xx = we failed
  (retry may help), 429/503 + `Retry-After` = back off.
- **Never expose a state change behind `GET`.** Prefetchers, crawlers and
  retrying proxies will trigger it.
- **Set timeouts on both sides.** Client: connect timeout + overall request
  timeout. Server: header and request timeouts (Node has
  `server.headersTimeout` and `server.requestTimeout`), otherwise slow clients
  can hold connections open forever.
- **Reuse connections for outgoing calls.** A new TCP + TLS handshake per call
  adds round trips of latency and CPU. In Node.js 19+, the global `http.Agent`
  uses keep-alive by default; `fetch` (undici) pools connections too.
- **Keep-alive timeouts behind a load balancer.** If the backend closes idle
  connections *before* the load balancer does, the LB can send a request on a
  connection the backend just closed, and the client sees an intermittent
  `502`. Rule: backend idle timeout > LB idle timeout. (Node's default
  `server.keepAliveTimeout` is 5 s; AWS ALB's default idle timeout is 60 s;
  check your versions and settings.)
- **Respect body limits.** Cap request body size, and stream large
  responses (chunked) instead of buffering them in memory.
- **Use `ETag` + `If-Match`** for resources edited by more than one client.
- **When NOT to use plain HTTP request/response:**
  - Server needs to push many messages to the client continuously → SSE or
    WebSocket.
  - Very high-throughput internal RPC with strict contracts → gRPC (still
    HTTP/2 underneath).
  - Fire-and-forget work that must survive the caller → a message queue.

## 11. Summary / mental model

```
Two layers:
  Semantics (RFC 9110, all versions): method + target + headers + body
                                      → status code + headers + body
  Wire format:  HTTP/1.1 = text over TCP, one response at a time per connection
                HTTP/2   = binary frames, multiplexed streams over one TCP conn
                HTTP/3   = same idea over QUIC/UDP, no TCP head-of-line blocking

Methods:   safe (GET, HEAD) ⊂ idempotent (+ PUT, DELETE) ; POST/PATCH aren't
Status:    2xx ok · 3xx go elsewhere / unchanged · 4xx your fault · 5xx our fault
Framing:   Content-Length (bytes!) or chunked
Stateless: every request carries its own context (cookie / token)
```

Remember it as: **"HTTP is a letter with a standard envelope. The envelope
(method, status, headers) is what every proxy, cache and client reads, so
put the truth there, not only in the letter."**

## 12. Practice assignment

Goal: see raw HTTP messages with your own eyes, observe connection reuse,
then break two things that misunderstanding HTTP causes in real backends
(errors hidden behind `200`, wrong `Content-Length`), fix them, and use
`ETag`s to prevent lost updates. Time: ~1 hour.

### Setup

You need Node.js 18+, `curl`, and `nc` (netcat; preinstalled on macOS and
most Linux distros). No Docker needed.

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

Run `node server.js` in one terminal and use another for the commands. The
server logs the client's TCP port for every request, so you can tell whether
two requests shared a connection.

### Task 1 — Observe: HTTP is just text on a TCP connection (easy)

1. Send a request by hand:
   ```bash
   printf 'GET /hello HTTP/1.1\r\nHost: localhost\r\nConnection: close\r\n\r\n' | nc localhost 3300
   ```
2. Same request **without** the `Host` header. Then as HTTP/1.0 without `Host`:
   ```bash
   printf 'GET /hello HTTP/1.1\r\nConnection: close\r\n\r\n' | nc localhost 3300
   printf 'GET /hello HTTP/1.0\r\n\r\n' | nc localhost 3300
   ```
3. Two requests in one curl command, then look at the server log:
   ```bash
   curl -v http://localhost:3300/hello http://localhost:3300/hello
   ```
4. Streaming: `curl -v http://localhost:3300/stream`

<details><summary>Expected result</summary>

1. A status line, headers, an empty line, then the body:
   ```
   HTTP/1.1 200 OK
   content-type: text/plain
   Date: ...
   Connection: close
   Content-Length: 6

   hello
   ```
   `Content-Length: 6` = `hello` + `\n`. Node added `Date` and `Content-Length` for you.
2. HTTP/1.1 without `Host` → `HTTP/1.1 400 Bad Request`. RFC 9112 requires servers to reject an HTTP/1.1 request that has no `Host`. HTTP/1.0 didn't require it, so the second request gets `200`. (Version-specific: Node enforces this through the `requireHostHeader` server option, default `true` since Node 20. Tested on Node 22.)
3. curl prints `Re-using existing connection with host localhost` (exact wording depends on the curl version), and the server log shows the **same client port** for both requests: one TCP connection, two HTTP exchanges (keep-alive). Each separate `curl` command opens a new connection with a new port.
4. The response has `Transfer-Encoding: chunked` and no `Content-Length`; the three lines arrive ~300 ms apart. The server started answering before it knew the total size.

</details>

### Task 2 — Break: errors hidden behind `200` (easy)

`/v1/users/:id` returns `200` with `{"ok":false,...}` when the user doesn't
exist. Ask it the way different *machines* would:

```bash
curl -s -o /dev/null -w '%{http_code}\n' localhost:3300/v1/users/9
curl -sf localhost:3300/v1/users/9; echo " exit=$?"     # -f: fail on HTTP errors, like scripts/CI do
node -e "fetch('http://localhost:3300/v1/users/9').then(r => console.log('ok:', r.ok, r.status))"
```

Which of them notices the failure?

<details><summary>Expected result</summary>

None of them:
```
200
{"ok":false,"error":"user not found"} exit=0
ok: true 200
```
Everything that reads only the HTTP envelope thinks it succeeded. The same applies to your access-log error rate, your SLO dashboard, a load balancer's 5xx counter, a client's retry policy, and any cache that stores `200` responses. Only code that parses this particular body format knows it failed.

</details>

### Task 3 — Break: a wrong `Content-Length` (medium)

`/bad-length` sets `Content-Length` to `body.length`.

```bash
curl -s localhost:3300/bad-length; echo
curl -v localhost:3300/bad-length localhost:3300/hello 2>&1 | grep -E 'content-length|Excess|Closing|Re-using|Connected'
printf 'GET /bad-length HTTP/1.1\r\nHost: x\r\n\r\nGET /hello HTTP/1.1\r\nHost: x\r\nConnection: close\r\n\r\n' | nc localhost 3300
node -e "fetch('http://localhost:3300/bad-length').then(r => r.json()).then(console.log, e => console.log('error:', e.message))"
```

Why is the body cut off? Where did the missing byte go?

<details><summary>Expected result</summary>

- curl prints `{"msg":"xin chào"`, with the closing `}` missing.
- `body.length` is 18 (characters) but the UTF-8 body is 19 **bytes** (`à` takes 2 bytes). The client reads exactly 18 bytes and stops.
- In the `nc` output, the leftover `}` sits right before the next status line: `...chào"}HTTP/1.1 200 OK`. On a keep-alive connection, the next response no longer starts where the client expects it. curl detects this (`Excess found ... Closing connection`) and opens a new connection for the second URL instead of reusing it. Undici (`fetch`) also opened a new connection in testing. A naive client or proxy can misparse the next response.
- `fetch` fails with a JSON `SyntaxError`, which looks like an application bug, not an HTTP bug. That makes this class of bug hard to debug.

</details>

### Task 4 — Fix both bugs (medium)

1. Fix Task 2 by using the status code (that's what `/v2/users/:id` does). Rerun the three commands against `/v2/users/9` and `/v2/users/1`.
2. Fix `/bad-length` in **two** different ways, and confirm with `curl -v` that the full body arrives and the connection is reused:
   - (a) compute the length correctly,
   - (b) don't set `Content-Length` at all.

   Compare the response headers of (a) and (b).

<details><summary>Solution</summary>

1. `/v2/users/9` → `404`, `curl -f` exits with `22`, `fetch` gives `ok: false 404`. `/v2/users/1` → `200` with the user. Machines now see the failure without parsing the body.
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
   (a) sends `Content-Length: 19`. (b) sends `Transfer-Encoding: chunked` instead: `writeHead()` commits the headers before Node has seen the body, so it can't know the length and falls back to chunked framing, as in `/stream`. (If you use `res.setHeader()` + `res.end(body)` without `writeHead()`, like `/hello`, Node still has the whole body when it writes the headers and adds a correct `Content-Length` itself.) Either way, curl now prints the full JSON and reuses the connection. Lesson: let the framework frame the message; if you must set `Content-Length`, count bytes. (Behavior verified on Node 22.)

</details>

### Task 5 — Stretch: `ETag`, `304`, and lost updates (hard)

1. Get the profile and its ETag, then ask again with `If-None-Match`:
   ```bash
   curl -si localhost:3300/profile
   E=$(curl -si localhost:3300/profile | awk -F': ' 'tolower($1)=="etag"{print $2}' | tr -d '\r')
   echo "$E"
   curl -si -H "If-None-Match: $E" localhost:3300/profile
   ```
2. Simulate two people editing the profile. Both loaded it when its ETag was `$E`:
   ```bash
   curl -si -X PUT -H "If-Match: $E" -d '{"bio":"edited by A"}' localhost:3300/profile | head -1
   curl -si -X PUT -H "If-Match: $E" -d '{"bio":"edited by B"}' localhost:3300/profile | head -1
   ```
3. Repeat step 2 **without** `If-Match` (restart the server first). What does the profile end up as, and what did A lose?

<details><summary>Expected result</summary>

1. The first response is `200` with an `etag: "..."` header and the JSON. The conditional request returns `HTTP/1.1 304 Not Modified` with **no body**: the client's copy is still current, so nothing is resent.
2. A gets `HTTP/1.1 200 OK`. B gets `HTTP/1.1 412 Precondition Failed`, because the profile changed since B loaded it. B must re-fetch, see A's change, and decide what to do.
3. Both PUTs return `200`, and the profile ends up with `"bio":"edited by B"`. A's edit was silently overwritten (the *lost update* problem). `If-Match` is optimistic concurrency control, the HTTP version of `UPDATE ... WHERE version = $expected` (see [Transactions](../../database/transactions/en.md)).

</details>

### Check your understanding

1. Why does HTTP/1.1 require the `Host` header, when the client already connected to a specific IP address?
2. A proxy retries a request after the connection drops. For which methods is that safe, and why?
3. Your API returns `200 {"error": "..."}` for failures. Name three systems that will now behave incorrectly.
4. What does `Content-Length` protect against, and why can't a server just "end the message" on a keep-alive connection by closing it?
5. HTTP/2 multiplexes requests on one connection. Why can a single lost packet still slow down *all* of them, and what did HTTP/3 change?
6. When is a plain HTTP request/response the wrong tool?

<details><summary>Answers</summary>

1. One IP address (one server, one load balancer) usually serves many domains (virtual hosting). The TCP connection only identifies an IP and port; `Host` tells the server which site the request is for. For HTTPS, the TLS SNI extension carries the name during the handshake, and the `Host` header still carries it at the HTTP layer.
2. Safe to retry: idempotent methods (`GET`, `HEAD`, `OPTIONS`, `PUT`, `DELETE`), because repeating them has the same intended effect as sending them once. `POST` and `PATCH` aren't idempotent, so a retry may apply the change twice, unless you add an idempotency key.
3. For example: `fetch().ok` / `curl -f` / HTTP client error handling, retry policies (won't retry a 5xx that's been disguised), monitoring and SLO error rates, load balancer health and outlier detection, and caches/CDNs that store `200` responses.
4. It tells the receiver exactly where the body ends, so the next message on the same connection can start right after it. Closing the connection would also end the body, but then the connection can't be reused for the next request, which loses keep-alive's benefit. A wrong length truncates or overruns the body and desynchronizes the connection.
5. HTTP/2 streams are multiplexed over one **TCP** byte stream, and TCP delivers bytes strictly in order. A lost packet blocks delivery of everything after it, including data for other streams, until it's retransmitted. HTTP/3 uses QUIC, where each stream is ordered independently, so a loss only stalls the stream it belongs to.
6. When the server must push many messages over time (SSE / WebSocket), when work must survive the caller and be retried independently (message queue), or when you need very high-throughput internal RPC with strict schemas (gRPC, which still uses HTTP/2 underneath).

</details>

## References

- RFC 9110 — HTTP Semantics: https://www.rfc-editor.org/rfc/rfc9110
- RFC 9111 — HTTP Caching: https://www.rfc-editor.org/rfc/rfc9111
- RFC 9112 — HTTP/1.1 (message syntax, framing, `Host` requirement in §3.2): https://www.rfc-editor.org/rfc/rfc9112
- RFC 9113 — HTTP/2: https://www.rfc-editor.org/rfc/rfc9113
- RFC 9114 — HTTP/3: https://www.rfc-editor.org/rfc/rfc9114
- RFC 9457 — Problem Details for HTTP APIs: https://www.rfc-editor.org/rfc/rfc9457
- RFC 5789 — PATCH Method: https://www.rfc-editor.org/rfc/rfc5789
- MDN — HTTP overview: https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview
- Node.js — `http` module (`requireHostHeader`, `keepAliveTimeout`, `headersTimeout`, `requestTimeout`): https://nodejs.org/api/http.html
