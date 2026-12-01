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

## 12. Practice assignment

Goal: predict callback order, see the thread pool's limit of 4, block a real
HTTP server with one sync call and measure it, then fix it with the thread
pool, worker threads and chunking. Time: ~1–2 hours.

### Setup

Plain Node.js, no dependencies. Use Node 20 or newer (everything below was run
on Node 22 LTS).

```bash
mkdir event-loop-lab && cd event-loop-lab
node --version                          # v20+ (global fetch, libuv ≥ 1.45)
node -p "require('os').cpus().length"   # Task 2 assumes at least 4 cores
```

Timings below come from one machine (Apple M4 Pro, Node 22). Your absolute
numbers will differ. The *shape* (who waits for whom) is what matters. If
everything finishes too fast to see, raise the `1_000_000` iteration counts.

### Task 1 — Observe: predict the order (easy)

`order.js`:

```js
const fs = require('node:fs');

setTimeout(() => {
  console.log('A timeout 1');
  process.nextTick(() => console.log('B timeout 1 → nextTick'));
  Promise.resolve().then(() => console.log('C timeout 1 → promise'));
}, 0);
setTimeout(() => console.log('D timeout 2'), 0);

Promise.resolve()
  .then(() => {
    console.log('E promise 1');
    process.nextTick(() => console.log('F promise 1 → nextTick'));
  })
  .then(() => console.log('G promise 2'));

process.nextTick(() => {
  console.log('H nextTick');
  Promise.resolve().then(() => console.log('I nextTick → promise'));
});

(async () => {
  console.log('J async fn start');
  await null;
  console.log('K after await');
})();

fs.readFile(__filename, () => {
  setTimeout(() => console.log('L io → timeout'), 0);
  setImmediate(() => console.log('M io → immediate'));
});

console.log('N sync end');
```

Write down the 14 letters in order **before** running `node order.js`. Use
4.3 (nextTick vs promise queues, drained after every callback) and 6.1.

Then run this one 100 times and count which line comes first:

```js
// race.js
setTimeout(() => console.log('timeout'), 0);
setImmediate(() => console.log('immediate'));
```

```bash
for i in $(seq 100); do node race.js | head -1; done | sort | uniq -c
```

<details><summary>Expected result</summary>

```
J async fn start
N sync end
H nextTick
E promise 1
K after await
I nextTick → promise
G promise 2
F promise 1 → nextTick
A timeout 1
B timeout 1 → nextTick
C timeout 1 → promise
D timeout 2
M io → immediate
L io → timeout
```

- **J, N**: all sync code runs first. An `async` function runs synchronously up to its first `await`.
- **H** before **E**: the nextTick queue is drained before the promise queue.
- **E, K, I, G**: promise microtasks run FIFO. E and K were queued by the main script, I was queued while H ran, and G only got queued when E finished.
- **F** after G: a nextTick queued *from inside* a microtask waits until the microtask queue is empty, then Node goes back to the nextTick queue.
- **A, B, C, D**: since Node 11, both queues are drained after *each* timer callback, so B and C run before D.
- **M before L** is guaranteed: inside an I/O callback, the check phase comes before the loop wraps back to timers.

This order was identical in 200 runs. `race.js` is different: you should usually
see **both** orders across 100 runs, in a ratio that depends on your machine
(one run here gave 94 `immediate` / 6 `timeout`). Never rely on it.

</details>

### Task 2 — Observe: the thread pool has 4 threads (easy)

`pool.js`:

```js
const crypto = require('node:crypto');

const start = Date.now();
for (let i = 1; i <= 8; i++) {
  crypto.pbkdf2('secret', 'salt', 1_000_000, 64, 'sha512', () => {
    console.log(`hash ${i} done at ${Date.now() - start} ms`);
  });
}
```

Run `node pool.js`, then `UV_THREADPOOL_SIZE=8 node pool.js`. What pattern do
the timestamps show in each case?

<details><summary>Expected result</summary>

```
$ node pool.js                 $ UV_THREADPOOL_SIZE=8 node pool.js
hash 1 done at 204 ms          hash 2 done at 235 ms
hash 2 done at 223 ms          hash 4 done at 241 ms
hash 4 done at 227 ms          hash 5 done at 246 ms
hash 3 done at 230 ms          hash 3 done at 254 ms
hash 5 done at 406 ms          hash 1 done at 255 ms
hash 8 done at 448 ms          hash 7 done at 270 ms
hash 7 done at 476 ms          hash 8 done at 287 ms
hash 6 done at 484 ms          hash 6 done at 290 ms
```

- Default: **two waves of 4**. Hashes 5–8 wait in libuv's queue until a pool thread is free (4.4).
- With 8 threads: one wave, if you have at least 8 cores. With fewer cores, the threads compete for CPU and you gain less.
- The completion order inside a wave isn't fixed. The JS thread was idle the whole time; it only ran the callbacks.
- Note how long one hash takes on your machine (~200 ms here). You'll need it in Task 3.

</details>

### Task 3 — Break it: a sync hash in a request handler (medium)

This is a realistic bug: a login or signup handler that hashes with the
`*Sync` crypto API.

`server.js`:

```js
const http = require('node:http');
const crypto = require('node:crypto');
const { monitorEventLoopDelay } = require('node:perf_hooks');

const h = monitorEventLoopDelay({ resolution: 10 });
h.enable();
setInterval(() => {
  const ms = (ns) => (ns / 1e6).toFixed(1);
  console.log(`loop delay p50=${ms(h.percentile(50))}ms p99=${ms(h.percentile(99))}ms max=${ms(h.max)}ms`);
  h.reset();
}, 2000).unref();

function hashSync(password) {
  return crypto.pbkdf2Sync(password, 'salt', 1_000_000, 64, 'sha512').toString('hex');
}

http.createServer((req, res) => {
  if (req.url === '/hash') {
    const hash = hashSync('secret');          // ❌ blocks the JS thread
    return res.end(hash.slice(0, 16) + '\n');
  }
  if (req.url === '/ping') return res.end('pong\n');
  res.statusCode = 404;
  res.end();
}).listen(3000, () => console.log('listening on :3000'));
```

`load.js` is the client. It sends 8 `/hash` requests at once, and a `/ping`
every 100 ms while they run:

```js
const N = Number(process.argv[2] ?? 8);
const base = 'http://localhost:3000';

async function timed(path) {
  const t0 = performance.now();
  await (await fetch(base + path)).text();
  return performance.now() - t0;
}

async function main() {
  const t0 = performance.now();
  const hashes = Promise.all(Array.from({ length: N }, () => timed('/hash')));

  const pings = [];
  const timer = setInterval(() => timed('/ping').then((ms) => pings.push(ms)), 100);

  const hashTimes = await hashes;
  clearInterval(timer);
  await new Promise((r) => setTimeout(r, 200)); // let the last pings finish

  const max = (xs) => Math.max(...xs).toFixed(0);
  console.log(`total time:        ${(performance.now() - t0).toFixed(0)} ms`);
  console.log(`slowest /hash:     ${max(hashTimes)} ms`);
  console.log(`/ping count:       ${pings.length}`);
  console.log(`slowest /ping:     ${max(pings)} ms`);
}
main();
```

```bash
node server.js            # terminal 1
node load.js              # terminal 2
```

Before running: how long should the slowest `/ping` take? What will the
server's loop delay line show?

<details><summary>Expected result</summary>

```
# load.js                         # server.js
total time:        1805 ms        loop delay p50=11.0ms p99=1360.0ms max=1360.0ms
slowest /hash:     1571 ms        loop delay p50=11.1ms p99=11.3ms max=12.4ms
/ping count:       15
slowest /ping:     1473 ms
```

- The 8 hashes run **one after another** on the JS thread (~8 × 200 ms), and `/ping`, which does nothing, waits behind them for well over a second.
- Loop delay max jumps from ~11 ms to over a second. On an idle server the values sit just above the `resolution` (10 ms here), because the sampler measures the time between its own timer ticks. Read spikes relative to that baseline.
- A `/health` endpoint would behave exactly like `/ping`. That's how a liveness probe ends up failing on a pod that is "only busy" (section 7).

</details>

### Task 4 — Fix it two ways (medium)

Keep `load.js` and change only the server:

- **Fix A**: use the async `crypto.pbkdf2`, which runs on the libuv thread pool.
- **Fix B**: run `pbkdf2Sync` in a small, fixed pool of 4 worker threads (6.4, but reuse the workers instead of creating one per request).

The handler becomes `async` and does `await hash('secret')`. Run `load.js`
against each version. Then compare: what happened to `/ping`, and why is the
total time for 8 hashes still around 2 × 200 ms in both?

<details><summary>Solution</summary>

```js
// Fix A: async API → libuv thread pool
const { promisify } = require('node:util');
const pbkdf2 = promisify(crypto.pbkdf2);

async function hashAsync(password) {
  return (await pbkdf2(password, 'salt', 1_000_000, 64, 'sha512')).toString('hex');
}
```

```js
// hash-worker.js
const { parentPort } = require('node:worker_threads');
const crypto = require('node:crypto');

parentPort.on('message', (password) => {
  // Sync is fine here: this is its own thread with its own event loop.
  const hash = crypto.pbkdf2Sync(password, 'salt', 1_000_000, 64, 'sha512').toString('hex');
  parentPort.postMessage(hash);
});
```

```js
// Fix B, in server.js: a tiny worker pool (no error handling; use piscina in production)
const path = require('node:path');
const { Worker } = require('node:worker_threads');

const idle = [];
const waiting = [];
for (let i = 0; i < 4; i++) idle.push(new Worker(path.join(__dirname, 'hash-worker.js')));

function hashInWorker(password) {
  return new Promise((resolve) => {
    const run = (w) => {
      w.once('message', (hash) => {
        resolve(hash);
        const next = waiting.shift();
        next ? next(w) : idle.push(w);
      });
      w.postMessage(password);
    };
    const w = idle.pop();
    w ? run(w) : waiting.push(run);
  });
}
```

```js
http.createServer(async (req, res) => {
  if (req.url === '/hash') return res.end((await hashAsync('secret')).slice(0, 16) + '\n');
  // ... (swap in hashInWorker for Fix B)
});
```

Measured on the same machine:

| Version            | total   | slowest /hash | slowest /ping | loop delay max |
|--------------------|---------|---------------|---------------|----------------|
| `pbkdf2Sync`       | 1805 ms | 1571 ms       | 1473 ms       | 1360 ms        |
| A: async `pbkdf2`  | 713 ms  | 481 ms        | 6 ms          | 11.8 ms        |
| B: 4 workers       | 699 ms  | 467 ms        | 6 ms          | 11.6 ms        |

- `/ping` goes from ~1.5 s to single-digit ms, and loop delay stays at its baseline. The JS thread is free again.
- Both still run in **two waves of 4**. Fix A is capped by the 4 pool threads, Fix B by the 4 workers. Offloading moves the work off the loop, but it doesn't create CPU. Real parallelism is limited by cores.
- Prefer **A** when Node has an async version (`pbkdf2`, `scrypt`, `zlib`, `fs`). You need **B** for CPU work that has no async API: a big `JSON.parse`, image processing in JS, your own algorithms.

</details>

### Task 5 — Break and fix: `async` is not non-blocking (medium)

`batch.js` looks async, but `enrich` never does any I/O:

```js
// A "background" job processes 3M records. A heartbeat should print every 100 ms.
const crypto = require('node:crypto');
const records = Array.from({ length: 3_000_000 }, (_, i) => ({ id: i, email: `user${i}@example.com` }));

async function enrich(r) {
  // async keyword, but no real I/O inside: just sync CPU work
  return crypto.createHash('sha256').update(r.email).digest('hex');
}

async function runJob() {
  const t0 = Date.now();
  for (let i = 0; i < records.length; i++) {
    records[i].emailHash = await enrich(records[i]);
  }
  console.log(`job done in ${Date.now() - t0} ms`);
}

const start = Date.now();
let beats = 0;
const hb = setInterval(() => console.log(`heartbeat ${++beats} at ${Date.now() - start} ms`), 100);

runJob().then(() => setTimeout(() => clearInterval(hb), 250));
```

1. Run it. When does the first heartbeat print? There are 3 million `await`s. Why don't they let the timer run?
2. Someone "fixes" it by yielding every 10,000 records with `await new Promise((r) => process.nextTick(r))`. Try it. Does it help?
3. Yield with `setImmediate` instead. Then try `setTimeout(r, 0)`. Compare the heartbeats and the job time.

<details><summary>Expected result</summary>

```
# 1. naive                       # 3. setImmediate every 10k
job done in 1318 ms              heartbeat 1 at 101 ms
heartbeat 1 at 1320 ms           heartbeat 2 at 204 ms
heartbeat 2 at 1421 ms           ...
                                 job done in 1351 ms
```

1. No heartbeat until the job ends. `await` on an already resolved value continues in a **microtask**, and the microtask queue is drained to empty before the loop moves on (4.3). The loop never gets back to the timers phase.
2. No change: the first heartbeat still arrives after the job (~1440 ms here). The nextTick queue is also drained before the loop continues (6.5).
3. With `setImmediate` the heartbeat ticks every ~100 ms and the job takes about the same time (1351 vs 1318 ms here). Each chunk now ends in a check-phase callback, so the loop goes through a full iteration (timers, poll) between chunks.
   - `setTimeout(r, 0)` also works but is slower (1649 ms here): each of the 300 yields waits at least ~1 ms (section 9).
   - Chunk size is a trade-off. Yielding every 100 records instead of every 10,000 cost ~400 ms extra here. Aim for chunks of a few ms of work.

```js
for (let i = 0; i < records.length; i++) {
  records[i].emailHash = await enrich(records[i]);
  if (i % 10_000 === 0) await new Promise((r) => setImmediate(r));
}
```

Chunking keeps the process responsive, but it still uses the one JS thread.
If the job is big or runs often, move it to a worker or a background job queue.

</details>

### Task 6 — Stretch: thread pool starvation (hard)

Fix A from Task 4 frees the loop, but it moves the queue somewhere you can't
see. `starve.js`:

```js
const crypto = require('node:crypto');
const fs = require('node:fs');

const start = Date.now();
for (let i = 1; i <= 4; i++) {
  crypto.pbkdf2('secret', 'salt', 1_000_000, 64, 'sha512', () =>
    console.log(`hash ${i} done at ${Date.now() - start} ms`));
}

fs.readFile(__filename, () => console.log(`readFile done at ${Date.now() - start} ms`));
setTimeout(() => console.log(`timer (1 ms) fired at ${Date.now() - start} ms`), 1);
```

1. Run `node starve.js`. Reading a tiny file should take ~1 ms. How long does it take, and why is the timer *not* delayed?
2. Run `UV_THREADPOOL_SIZE=5 node starve.js`. What changes?
3. In a real service, which everyday calls would suffer the same way during a login spike? Name two fixes.

<details><summary>Expected result</summary>

```
$ node starve.js                     $ UV_THREADPOOL_SIZE=5 node starve.js
timer (1 ms) fired at 1 ms           timer (1 ms) fired at 0 ms
hash 4 done at 214 ms                readFile done at 1 ms
readFile done at 214 ms              hash 4 done at 216 ms
hash 2 done at 224 ms                hash 3 done at 216 ms
hash 3 done at 225 ms                hash 1 done at 223 ms
hash 1 done at 235 ms                hash 2 done at 230 ms
```

1. `readFile` waits ~200 ms, until a hash frees a pool thread. The timer is on time because **the loop isn't blocked**: only the pool is full. That's why event loop delay alone won't reveal this problem.
2. With a 5th thread, `readFile` gets a free thread and finishes in ~1 ms.
3. Anything on the pool (4.4): `fs.*`, `dns.lookup()` (so every outgoing `http.get('some-host')` that resolves a hostname), `zlib`, other async crypto. Fixes: raise `UV_THREADPOOL_SIZE` (it must be set before the pool starts, e.g. as an env var), move hashing to dedicated worker threads (Fix B calls `pbkdf2Sync` inside the worker, which doesn't use the libuv pool), cache DNS, or rate-limit the expensive endpoint.

</details>

### Check your understanding

1. In Task 3, `/ping` does no work at all. Why did it take over a second? What would a Kubernetes liveness probe on `/health` have done?
2. Why does `await` on an already resolved value never let other requests run, while `await db.query(...)` does?
3. Your p99 latency doubles, but event loop delay p99 stays at its baseline. Name two possible causes.
4. A teammate writes `return new Promise((resolve) => resolve(JSON.parse(hugeBody)))` and says the parse is now async. Is it? What would you do with a 200 MB body instead?
5. You set `UV_THREADPOOL_SIZE=128` on a 4-core pod. What does it fix, and what doesn't it fix?
6. When would you *not* move CPU work into a worker thread?

<details><summary>Answers</summary>

1. Every callback runs to completion on the single JS thread. `/ping`'s callback was queued behind 8 sync hashes, so it waited for all of them. The `/health` handler would be stuck the same way, the probe would time out, and Kubernetes would restart a pod that was busy rather than broken, possibly in the middle of an incident.
2. `await` always continues in a microtask, and microtasks are drained before the loop moves on. If the value is already resolved, the code continues straight away and the loop never reaches the poll phase. `await db.query()` resolves only when the database's response arrives on the socket, which is noticed in the poll phase. Until then the JS thread is free for other callbacks.
3. (a) A slow downstream (database, another service): requests wait on I/O while the loop is idle. (b) Thread pool saturation (Task 6): `fs`, `dns.lookup` or crypto calls queue for the 4 pool threads while the loop itself stays responsive. A third common one is waiting for a free connection in a DB connection pool.
4. No. The executor function runs synchronously, so `JSON.parse` blocks the thread exactly as before (section 9). Options: enforce a body size limit, use a streaming parser, or parse in a worker thread. Sending data to a worker copies it (structured clone) unless you transfer an `ArrayBuffer`, so for huge payloads that copy is part of the cost.
5. It fixes queueing: quick pool tasks like `fs` or `dns.lookup` no longer wait behind slow hashes. It doesn't add CPU. 4 cores still do the same total amount of hashing per second; with many threads each hash just takes longer because they share the cores. More threads also mean more memory and context switching. CPU work beyond your core count needs more processes or machines.
6. When the work is tiny, so the cost of `postMessage` plus copying the data outweighs it. When an async thread-pool API already exists (`crypto.scrypt`, `zlib`). When the work is I/O-bound (a worker doesn't make waiting faster). And when it's heavy and sustained, such as video encoding or large reports: a queue with separate worker processes or a separate service scales and fails independently of the API.

</details>

## References

- Node.js — The Node.js Event Loop: https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick
- Node.js — Don't Block the Event Loop (or the Worker Pool): https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop
- Node.js — `perf_hooks.monitorEventLoopDelay`: https://nodejs.org/api/perf_hooks.html#perf_hooksmonitoreventloopdelayoptions
- Node.js — Worker threads: https://nodejs.org/api/worker_threads.html
- Node.js — `UV_THREADPOOL_SIZE`: https://nodejs.org/api/cli.html#uv_threadpool_sizesize
- libuv — Design overview: https://docs.libuv.org/en/v1.x/design.html
- HTML Standard — Event loops (browser model): https://html.spec.whatwg.org/multipage/webappapis.html#event-loops
