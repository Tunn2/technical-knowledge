# The Event Loop (Node.js)

> **One-line mental model:** Node runs your JavaScript on **one thread**. The
> event loop is a `while (there's work)` loop that asks the OS "which I/O is
> ready?", then runs the matching callbacks one at a time. It's fast because
> it never *waits* for I/O. It breaks down when one callback hogs the CPU,
> because then nothing else can run.

Related topics:
[Idempotency](../../distributed-systems/idempotency/en.md) (a blocked loop → timeouts → client retries) ·
[gRPC](../../networking/grpc/en.md) (a Node gRPC server runs its handlers on this loop) ·
[Database Indexes](../../database/indexes/en.md) (slow queries don't block the loop, but they pile up pending requests) ·
Promises / async-await (`../../javascript/promises/`, planned) ·
Worker threads (`../worker-threads/`, planned) ·
epoll / kqueue / I/O multiplexing (`../../networking/io-multiplexing/`, planned)

---

## 1. What is it?

The **event loop** is how a single-threaded runtime handles thousands of
concurrent operations. It keeps a set of pending work (timers, sockets, file
operations), waits until some of it is ready, and runs the callback for each
ready item **one at a time, to completion**.

In Node.js the loop is implemented by **libuv**, a C library. V8 executes the
JavaScript, and libuv owns the loop, the timers, the OS polling and a small
thread pool.

```
┌──────────────────────────── Node.js process ───────────────────────────┐
│                                                                        │
│   JS thread (V8)  ◀── runs one callback at a time ──  libuv event loop │
│                                                          │       │     │
│                                                          ▼       ▼     │
│                                     OS async I/O (epoll/kqueue/IOCP)   │
│                                     sockets, pipes, timers             │
│                                                                  │     │
│                                     libuv thread pool (default 4)      │
│                                     fs, dns.lookup, crypto, zlib       │
└────────────────────────────────────────────────────────────────────────┘
```

Browsers have an event loop too (defined in the HTML spec), with a different
structure: tasks, microtasks and rendering steps. This doc covers Node.

## 2. Why does it exist?

The classic server model is **one thread per connection**:

```
conn 1 → thread 1:  read request… [blocked on DB 20ms]… write response
conn 2 → thread 2:  read request… [blocked on DB 20ms]… write response
...
conn 10k → thread 10k   ← every thread costs memory plus context switches
```

Most backend time goes to **waiting** for the database, other services or the
network, not to computing. A thread that is blocked on I/O still holds its
stack and still costs the scheduler work. This scaling limit is the old
"C10k problem".

The event-loop model says: **don't block a thread to wait. Register interest
in the I/O, go do other work, and come back when the OS says it's ready.**

## 3. What problem does it solve?

- **High concurrency for I/O-bound workloads** on one thread: API gateways,
  proxies, BFFs, websocket servers, CRUD services.
- **No locks around JS state.** Only one callback runs at a time, so two
  callbacks never touch the same object simultaneously. Plain JS has no data
  races, though logical races between `await` points can still happen.
- **Low memory per connection.** A pending request is a small object and a
  registered file descriptor, not a full thread stack.

What it does **not** solve: CPU-heavy work. That still takes the CPU time it
takes, and on the JS thread it blocks everything else.

## 4. How does it work?

### 4.1 Simple mental model

```
while (loop has pending work) {
  readyEvents = waitForOS(timeout = until next timer)
  for (event of readyEvents) runCallback(event)   // one at a time
  runExpiredTimers()
}
```

### 4.2 Actual mechanism: libuv phases

Each turn of the loop (a "tick") goes through phases in a fixed order, and
each phase has its own FIFO queue of callbacks:

```
   ┌───────────────────────────┐
┌─▶│          timers           │  setTimeout / setInterval callbacks whose time has passed
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │     pending callbacks     │  some deferred system callbacks (e.g. certain TCP errors)
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │       idle, prepare       │  internal use only
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │           poll            │  ask the OS for ready I/O; run I/O callbacks;
│  │                           │  may BLOCK here waiting if nothing else is due
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │           check           │  setImmediate callbacks
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
└──┤      close callbacks      │  e.g. socket.on('close')
   └───────────────────────────┘
```

**The poll phase is the heart of the loop.** It calls `epoll_wait` (Linux),
`kevent` (macOS/BSD) or the IOCP equivalent (Windows) with a timeout. The
timeout is computed from the nearest timer, so the process sleeps in the
kernel and burns no CPU until a socket is readable, a timer is due, or a
thread-pool job finishes.

Implementation note: the Node.js docs say that starting with libuv 1.45.0
(Node.js 20), timers run only **after** the poll phase, instead of both before
and after it as in earlier versions. The phase diagram above is the one the
Node docs still use for teaching. Don't write code that depends on fine-grained
ordering across phases.

### 4.3 Microtasks: the queues that run *between* callbacks

These two queues are not libuv phases. Node drains them **after every single
callback**, before moving on to the next one:

1. **`process.nextTick` queue** is drained first, completely.
2. **Promise microtask queue** comes next (`.then`, `await` continuations,
   `queueMicrotask`).

```
run callback ─▶ drain nextTick queue ─▶ drain promise microtasks ─▶ next callback
```

Since Node 11 this happens after each individual `setTimeout` and
`setImmediate` callback too, which matches browser behavior. Before Node 11 it
happened only between phases.

⚠️ Because these queues are drained to empty, a microtask that keeps scheduling
microtasks **starves the loop**: I/O never gets polled.

### 4.4 The thread pool

Not all async work can use OS readiness notifications. Regular file I/O on
Linux, for example, isn't pollable through epoll. libuv runs these operations
on a **thread pool** and posts the result back to the loop:

| Uses the thread pool                                    | Uses the OS directly (no pool)    |
|---------------------------------------------------------|-----------------------------------|
| `fs.*` (async)                                          | TCP/UDP sockets, HTTP             |
| `dns.lookup()` (this is what `http.get('host')` uses)   | `dns.resolve*()` (uses c-ares)    |
| `crypto.pbkdf2`, `scrypt`, `randomBytes` (async forms)  | pipes, TTYs, signals              |
| `zlib` (async)                                          | timers                            |

The default pool size is **4**. You can change it with the
`UV_THREADPOOL_SIZE` env var, which has to be set before the pool first starts.
Four parallel `bcrypt`/`pbkdf2` hashes can therefore make every `fs.readFile`
wait in line.

## 5. Core concepts

- **Run-to-completion:** once a callback starts, nothing interrupts it. No
  other JS runs until it returns or hits an `await`.
- **Blocking the loop:** any long synchronous work (`JSON.parse` of a 50 MB
  body, a sync crypto call, a catastrophic regex, `fs.readFileSync` inside a
  request handler, a big `for` loop) freezes every connection in the process.
- **`await` is not a thread:** `await` splits a function into callbacks. The
  code after `await` is a microtask that runs later on the **same** thread.
- **Concurrency ≠ parallelism:** the loop gives you concurrency (many
  operations in flight). Parallel *JS* execution needs `worker_threads` or
  more processes (cluster, multiple pods).
- **Event loop lag/delay:** the gap between when a callback *should* run and
  when it actually runs. This is the key health metric.
- **Back-pressure:** the loop accepts work faster than downstream can handle
  it. Streams use `highWaterMark` and `write()` returning `false` to push back.

## 6. Practical examples

### 6.1 Ordering puzzle

```js
const fs = require("fs");

console.log("1 sync");
setTimeout(() => console.log("timeout"), 0);
setImmediate(() => console.log("immediate"));
Promise.resolve().then(() => console.log("promise"));
process.nextTick(() => console.log("nextTick"));
console.log("2 sync");

fs.readFile(__filename, () => {
  setTimeout(() => console.log("io → timeout"), 0);
  setImmediate(() => console.log("io → immediate"));
});
```

Output:

```
1 sync
2 sync
nextTick          ← nextTick queue drained before promises
promise
timeout           ┐ order of these two is NOT guaranteed in the main module
immediate         ┘ (depends on process timing / 1ms timer granularity)
io → immediate    ← guaranteed: inside an I/O callback, check phase comes
io → timeout        before the loop wraps back to timers
```

### 6.2 Blocking the loop (and proving it)

```js
const http = require("http");

http.createServer((req, res) => {
  if (req.url === "/block") {
    const end = Date.now() + 5000;
    while (Date.now() < end) {}          // 5s of sync CPU
    return res.end("done\n");
  }
  res.end("fast\n");
}).listen(3000);
```

```bash
curl localhost:3000/block &   # starts blocking
curl localhost:3000/          # waits ~5s, even though it's "fast"
```

### 6.3 Measuring event loop delay

```js
const { monitorEventLoopDelay } = require("perf_hooks");
const h = monitorEventLoopDelay({ resolution: 20 });
h.enable();
setInterval(() => {
  console.log(`p99 loop delay: ${(h.percentile(99) / 1e6).toFixed(1)} ms`);
  h.reset();
}, 5000);
```

### 6.4 Fixing CPU work: offload to a worker thread

```js
// main.js
const { Worker } = require("worker_threads");
function hashInWorker(data) {
  return new Promise((resolve, reject) => {
    const w = new Worker("./hash-worker.js", { workerData: data });
    w.once("message", resolve);
    w.once("error", reject);
  });
}
```

```js
// hash-worker.js
const { parentPort, workerData } = require("worker_threads");
parentPort.postMessage(expensiveHash(workerData)); // runs on a separate thread with its own event loop
```

In production you'd use a pool, for example `piscina`, instead of spawning a
worker per call.

### 6.5 Starvation with recursive nextTick

```js
function spin() { process.nextTick(spin); }
spin();
setTimeout(() => console.log("never printed"), 0);  // loop never reaches timers
```

## 7. Real-world backend usage

- **Node API servers** (Express, Fastify, NestJS): each request is a chain of
  callbacks on one loop. Scale out with multiple processes, using `cluster`,
  PM2 or K8s replicas (roughly one process per core).
- **Health checks lie when the loop is blocked:** the `/health` handler can't
  run either, so K8s liveness probes fail and the pod restarts mid-incident.
- **Observability:** export event loop delay (`perf_hooks`, or
  `prom-client`'s default metrics) next to CPU. High loop delay with low I/O
  means sync CPU work. High latency with low loop delay means a slow
  downstream (DB, other service).
- **Password hashing:** `bcrypt` and `crypto.scrypt` run on the thread pool.
  Under login spikes they compete with `fs` and `dns.lookup` for 4 threads.
- **Same idea elsewhere:** Nginx (event loop per worker), Redis
  (single-threaded command execution), Python `asyncio`, Netty and Vert.x
  (Java), and Go's netpoller, which hides the event loop behind goroutines.

## 8. Comparison with related concepts

| Model                          | How concurrency works                           | Cost of a waiting request | CPU-bound work                 |
|--------------------------------|-------------------------------------------------|---------------------------|--------------------------------|
| Thread-per-request (classic Java Servlet, Rails/Puma threads) | OS thread blocks on I/O | A whole thread (stack + scheduling) | Runs in parallel across cores  |
| **Event loop** (Node, Nginx, asyncio) | One thread + OS readiness notifications | A small callback object | Blocks everyone on that loop   |
| Goroutines (Go)                | M:N green threads; runtime netpoller under the hood | A small, growable stack | Runtime preempts; uses all cores |
| Java virtual threads (21+)     | Virtual threads unmount from carrier threads on blocking I/O | Small heap-allocated stack | Spread across carrier threads |

Event loop vs **multithreading** isn't either/or. Node itself uses threads
(the libuv pool and V8's GC/compiler threads). What's single-threaded is
**your JavaScript**.

## 9. Common misconceptions

- **"Node is single-threaded."** Only your JS execution is. libuv's pool, V8's
  background threads and worker threads are real OS threads.
- **"`async` functions run in the background."** An `async` function runs
  synchronously until its first `await`. A CPU loop inside `async` blocks
  just the same.
- **"Wrapping CPU work in a Promise makes it non-blocking."**
  `new Promise(r => r(heavy()))` runs `heavy()` right away, on the JS thread.
- **"`setTimeout(fn, 0)` runs immediately."** It runs no earlier than the
  next timers phase. Node clamps the delay to at least 1 ms, and a busy loop
  can push it much later.
- **"`setImmediate` runs before `setTimeout(0)`."** Only guaranteed inside an
  I/O callback. In the main module the order is nondeterministic.
- **"All async I/O uses the thread pool."** Network I/O doesn't. It uses
  epoll/kqueue/IOCP directly. That's why a single Node process can hold tens of
  thousands of sockets.
- **"`process.nextTick` is the next loop tick."** The name is misleading: it
  runs *before* the loop continues, ahead of promises and I/O.

## 10. Backend perspective

Rules of thumb for Node services:

1. **Never do sync I/O or unbounded CPU work in a request path.** No `*Sync`
   fs calls after startup, no huge `JSON.parse`/`JSON.stringify` without a
   size limit, no untrusted regex input (ReDoS).
2. **Bound the size of everything:** request body limits, pagination, batch
   sizes. A loop over 1M items is a blocking operation.
3. **Offload CPU work** to worker threads (a pool), a separate service, or a
   queue with background workers.
4. **Monitor event loop delay**, alert on p99, and correlate it with latency.
5. **Know your thread pool:** heavy crypto/zlib/fs plus `dns.lookup` can
   saturate 4 threads. Raise `UV_THREADPOOL_SIZE` or cache DNS.
6. **Chunk long loops** if you must do them inline: yield with
   `await new Promise(setImmediate)` every N items so I/O can run.
7. **Scale horizontally**, since one process uses one core for JS.

## 11. Summary / mental model

```
            your JS (1 thread)
                  ▲
                  │ one callback at a time,
                  │ microtasks drained after each
                  │
   ┌──────── libuv event loop ────────┐
   │ timers → pending → poll → check → close │
   └──────────────┬───────────────────┘
          ┌───────┴────────┐
          ▼                ▼
   OS async I/O       thread pool (4)
   (sockets)          (fs, dns.lookup, crypto, zlib)
```

1. **The loop never waits for I/O; it waits for *events*.** That's why one
   thread can serve thousands of connections.
2. **Every callback runs to completion.** A slow callback is a slow
   *everything*.
3. **I/O-bound work is the event loop's sweet spot. CPU-bound work belongs on
   workers or other processes.**

**When to use the event-loop model:** I/O-heavy services, proxies, realtime
(websockets), glue/BFF layers.
**When not to:** CPU-heavy work (image/video processing, big data
transformation, ML inference) unless it's offloaded.

## References

- Node.js — The Node.js Event Loop: https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick
- Node.js — Don't Block the Event Loop (or the Worker Pool): https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop
- Node.js — `perf_hooks.monitorEventLoopDelay`: https://nodejs.org/api/perf_hooks.html#perf_hooksmonitoreventloopdelayoptions
- Node.js — Worker threads: https://nodejs.org/api/worker_threads.html
- Node.js — `UV_THREADPOOL_SIZE`: https://nodejs.org/api/cli.html#uv_threadpool_sizesize
- libuv — Design overview: https://docs.libuv.org/en/v1.x/design.html
- HTML Standard — Event loops (browser model): https://html.spec.whatwg.org/multipage/webappapis.html#event-loops
