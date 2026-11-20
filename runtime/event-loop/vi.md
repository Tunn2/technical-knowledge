# Event Loop (Node.js)

> **Mental model một dòng:** Node chạy JavaScript của bạn trên **một thread**.
> Event loop là một vòng `while (còn việc)`: hỏi OS "I/O nào sẵn sàng rồi?",
> rồi chạy lần lượt từng callback tương ứng. Nó nhanh vì không bao giờ *ngồi
> chờ* I/O, và nó sập khi có một callback chiếm CPU quá lâu, vì lúc đó không
> gì khác chạy được.

Chủ đề liên quan:
[Idempotency](../../distributed-systems/idempotency/vi.md) (loop bị block → timeout → client retry) ·
[gRPC](../../networking/grpc/vi.md) (gRPC server trên Node chạy handler trên chính loop này) ·
[Database Indexes](../../database/indexes/vi.md) (query chậm không block loop, nhưng làm request chờ dồn lại) ·
Promise / async-await (`../../javascript/promises/`, dự kiến) ·
Worker threads (`../worker-threads/`, dự kiến) ·
epoll / kqueue / I/O multiplexing (`../../networking/io-multiplexing/`, dự kiến)

---

## 1. Nó là gì?

**Event loop** là cơ chế giúp một runtime single-thread xử lý hàng nghìn
operation cùng lúc. Nó giữ một tập công việc đang chờ (timer, socket, thao tác
file), đợi đến khi có cái sẵn sàng, rồi chạy callback của từng cái **lần lượt,
chạy hết mới sang cái khác**.

Trong Node.js, loop được hiện thực bởi **libuv**, một thư viện C. V8 lo thực thi
JavaScript, còn libuv quản lý loop, timer, việc polling OS và một thread pool
nhỏ.

```
┌──────────────────────────── Node.js process ───────────────────────────┐
│                                                                        │
│   JS thread (V8)  ◀── chạy từng callback một ──────  libuv event loop  │
│                                                          │       │     │
│                                                          ▼       ▼     │
│                                     OS async I/O (epoll/kqueue/IOCP)   │
│                                     socket, pipe, timer                │
│                                                                  │     │
│                                     libuv thread pool (mặc định 4)     │
│                                     fs, dns.lookup, crypto, zlib       │
└────────────────────────────────────────────────────────────────────────┘
```

Browser cũng có event loop (được định nghĩa trong HTML spec) nhưng cấu trúc
khác: task, microtask, các bước rendering. Tài liệu này nói về Node.

## 2. Tại sao nó tồn tại?

Mô hình server truyền thống là **mỗi connection một thread**:

```
conn 1 → thread 1:  đọc request… [block chờ DB 20ms]… ghi response
conn 2 → thread 2:  đọc request… [block chờ DB 20ms]… ghi response
...
conn 10k → thread 10k   ← mỗi thread tốn memory + context switch
```

Phần lớn thời gian của backend là **chờ** database, service khác, network,
chứ không phải tính toán. Thread đang bị block vì I/O vẫn giữ stack và vẫn tốn
công của scheduler. Đây chính là giới hạn trong "bài toán C10k" kinh điển.

Mô hình event loop nói rằng: **đừng block thread để chờ. Đăng ký quan tâm tới
I/O, đi làm việc khác, khi OS báo sẵn sàng thì quay lại.**

## 3. Nó giải quyết vấn đề gì?

- **Concurrency cao cho workload nặng I/O** chỉ với một thread: API gateway,
  proxy, BFF, websocket server, CRUD service.
- **Không cần lock cho state JS.** Mỗi lúc chỉ một callback chạy, nên không
  bao giờ có hai callback đụng cùng một object đồng thời. JS thuần không có
  data race, nhưng vẫn có thể có race về logic giữa các điểm `await`.
- **Mỗi connection tốn ít memory.** Một request đang chờ chỉ là một object nhỏ
  cộng một file descriptor đã đăng ký, không phải nguyên một thread stack.

Thứ nó **không** giải quyết được là việc nặng CPU. Việc đó cần bao nhiêu thời
gian CPU thì vẫn tốn bấy nhiêu, và nếu chạy trên JS thread thì nó block tất cả
mọi thứ khác.

## 4. Nó hoạt động thế nào?

### 4.1 Mental model đơn giản

```
while (loop còn việc) {
  readyEvents = chờOS(timeout = tới timer gần nhất)
  for (event of readyEvents) chạyCallback(event)   // từng cái một
  chạyTimerĐãHết()
}
```

### 4.2 Cơ chế thật: các phase của libuv

Mỗi vòng loop (một "tick") đi qua các phase theo thứ tự cố định, và mỗi phase
có một hàng đợi FIFO callback riêng:

```
   ┌───────────────────────────┐
┌─▶│          timers           │  callback setTimeout / setInterval đã tới giờ
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │     pending callbacks     │  một số callback hệ thống bị hoãn (vd. vài lỗi TCP)
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │       idle, prepare       │  chỉ dùng nội bộ
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │           poll            │  hỏi OS I/O nào sẵn sàng; chạy callback I/O;
│  │                           │  có thể BLOCK ở đây chờ nếu không có gì khác tới hạn
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │           check           │  callback setImmediate
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
└──┤      close callbacks      │  vd. socket.on('close')
   └───────────────────────────┘
```

**Phase poll là trái tim của loop.** Nó gọi `epoll_wait` (Linux), `kevent`
(macOS/BSD) hoặc cơ chế tương đương của IOCP (Windows) kèm một timeout. Timeout
được tính theo timer gần nhất, nên process ngủ trong kernel, không tốn CPU, cho
tới khi có socket readable, timer tới hạn, hoặc job trong thread pool xong.

Chi tiết hiện thực: theo tài liệu Node.js, từ libuv 1.45.0 (Node.js 20) timer
chỉ chạy **sau** phase poll, thay vì cả trước lẫn sau như các bản cũ. Sơ đồ
phase ở trên là sơ đồ mà tài liệu Node vẫn dùng để giảng giải. Đừng viết code
phụ thuộc vào thứ tự chi tiết giữa các phase.

### 4.3 Microtask: các hàng đợi chạy *xen giữa* các callback

Hai hàng đợi này không phải phase của libuv. Node xả cạn chúng **sau mỗi
callback**, trước khi chuyển sang callback tiếp theo:

1. **Hàng đợi `process.nextTick`** được xả trước, xả hết.
2. **Hàng đợi Promise microtask** xả kế tiếp (`.then`, phần tiếp theo sau
   `await`, `queueMicrotask`).

```
chạy callback ─▶ xả nextTick ─▶ xả promise microtask ─▶ callback tiếp theo
```

Từ Node 11, việc này xảy ra cả sau từng callback `setTimeout` và `setImmediate`
riêng lẻ, giống với hành vi của browser. Trước Node 11 nó chỉ xảy ra giữa các
phase.

⚠️ Vì các hàng đợi này luôn được xả tới rỗng, một microtask liên tục sinh thêm
microtask sẽ **bỏ đói loop**: I/O không bao giờ được poll.

### 4.4 Thread pool

Không phải async work nào cũng dùng được cơ chế báo sẵn sàng của OS. Ví dụ file
I/O thường trên Linux không poll được bằng epoll. libuv chạy những operation này
trên một **thread pool** rồi gửi kết quả về loop:

| Dùng thread pool                                        | Dùng OS trực tiếp (không qua pool) |
|---------------------------------------------------------|-----------------------------------|
| `fs.*` (async)                                          | TCP/UDP socket, HTTP              |
| `dns.lookup()` (`http.get('host')` dùng cái này)        | `dns.resolve*()` (dùng c-ares)    |
| `crypto.pbkdf2`, `scrypt`, `randomBytes` (bản async)    | pipe, TTY, signal                 |
| `zlib` (async)                                          | timer                             |

Kích thước pool mặc định là **4**. Có thể đổi bằng env var `UV_THREADPOOL_SIZE`,
và phải set trước khi pool khởi động lần đầu. Vì vậy chỉ cần 4 lần hash
`bcrypt`/`pbkdf2` song song là mọi `fs.readFile` phải xếp hàng chờ.

## 5. Các khái niệm cốt lõi

- **Run-to-completion:** callback đã bắt đầu thì không bị ngắt. Không có JS nào
  khác chạy cho tới khi nó return hoặc gặp `await`.
- **Block loop:** bất kỳ việc sync nào kéo dài (`JSON.parse` một body 50 MB,
  crypto sync, regex thảm hoạ, `fs.readFileSync` trong request handler, vòng
  `for` lớn) đều làm đứng mọi connection trong process.
- **`await` không phải thread:** `await` cắt một function thành nhiều callback.
  Đoạn code sau `await` là một microtask chạy sau đó, trên **cùng** thread.
- **Concurrency ≠ parallelism:** loop cho bạn concurrency (nhiều operation
  đang dở dang cùng lúc). Muốn chạy *JS* song song thật thì phải dùng
  `worker_threads` hoặc nhiều process (cluster, nhiều pod).
- **Event loop lag/delay:** khoảng trễ giữa lúc callback *đáng lẽ* chạy và lúc
  nó thật sự chạy. Đây là metric sức khoẻ quan trọng nhất.
- **Back-pressure:** loop nhận việc nhanh hơn downstream xử lý được. Stream
  dùng `highWaterMark` và việc `write()` trả về `false` để đẩy ngược lại.

## 6. Ví dụ thực tế

### 6.1 Câu đố thứ tự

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
nextTick          ← nextTick được xả trước promise
promise
timeout           ┐ thứ tự hai dòng này KHÔNG được đảm bảo ở main module
immediate         ┘ (phụ thuộc timing của process / độ phân giải timer 1ms)
io → immediate    ← được đảm bảo: trong callback I/O, phase check tới trước
io → timeout        khi loop vòng lại phase timers
```

### 6.2 Block loop (và chứng minh)

```js
const http = require("http");

http.createServer((req, res) => {
  if (req.url === "/block") {
    const end = Date.now() + 5000;
    while (Date.now() < end) {}          // 5s CPU sync
    return res.end("done\n");
  }
  res.end("fast\n");
}).listen(3000);
```

```bash
curl localhost:3000/block &   # bắt đầu block
curl localhost:3000/          # phải chờ ~5s dù endpoint này "nhanh"
```

### 6.3 Đo event loop delay

```js
const { monitorEventLoopDelay } = require("perf_hooks");
const h = monitorEventLoopDelay({ resolution: 20 });
h.enable();
setInterval(() => {
  console.log(`p99 loop delay: ${(h.percentile(99) / 1e6).toFixed(1)} ms`);
  h.reset();
}, 5000);
```

### 6.4 Xử lý việc nặng CPU: đẩy sang worker thread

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
parentPort.postMessage(expensiveHash(workerData)); // chạy trên thread riêng, có event loop riêng
```

Trên production nên dùng pool, ví dụ `piscina`, thay vì mỗi lần gọi lại tạo một
worker mới.

### 6.5 Bỏ đói loop bằng nextTick đệ quy

```js
function spin() { process.nextTick(spin); }
spin();
setTimeout(() => console.log("không bao giờ in"), 0);  // loop không bao giờ tới phase timers
```

## 7. Ứng dụng thực tế trong backend

- **API server Node** (Express, Fastify, NestJS): mỗi request là một chuỗi
  callback trên cùng một loop. Scale ra bằng nhiều process, dùng `cluster`, PM2
  hoặc replica K8s (khoảng mỗi core một process).
- **Health check nói dối khi loop bị block:** handler `/health` cũng không chạy
  được, nên liveness probe của K8s fail và pod bị restart ngay giữa sự cố.
- **Observability:** export event loop delay (`perf_hooks`, hoặc default
  metrics của `prom-client`) cạnh CPU. Loop delay cao mà I/O thấp là do việc
  CPU sync. Latency cao mà loop delay thấp là do downstream chậm (DB, service
  khác).
- **Hash password:** `bcrypt` và `crypto.scrypt` chạy trên thread pool. Lúc
  login tăng đột biến, chúng tranh 4 thread với `fs` và `dns.lookup`.
- **Cùng ý tưởng ở nơi khác:** Nginx (mỗi worker một event loop), Redis (thực
  thi command single-thread), Python `asyncio`, Netty và Vert.x (Java), và
  netpoller của Go, vốn giấu event loop phía sau goroutine.

## 8. So sánh với các khái niệm liên quan

| Mô hình                        | Concurrency hoạt động thế nào                    | Chi phí 1 request đang chờ | Việc nặng CPU                  |
|--------------------------------|--------------------------------------------------|----------------------------|--------------------------------|
| Thread-per-request (Java Servlet cổ điển, Rails/Puma thread) | OS thread block khi chờ I/O | Nguyên một thread (stack + scheduling) | Chạy song song trên nhiều core |
| **Event loop** (Node, Nginx, asyncio) | Một thread + thông báo sẵn sàng từ OS | Một object callback nhỏ | Block mọi thứ trên loop đó     |
| Goroutine (Go)                 | Green thread M:N; bên dưới runtime dùng netpoller | Stack nhỏ, tự giãn        | Runtime preempt; dùng hết core |
| Java virtual thread (21+)      | Virtual thread rời carrier thread khi block I/O  | Stack nhỏ trên heap        | Rải trên các carrier thread    |

Event loop với **multithreading** không loại trừ nhau. Bản thân Node vẫn dùng
thread (pool của libuv, thread GC/compiler của V8). Cái single-thread là
**code JavaScript của bạn**.

## 9. Hiểu lầm thường gặp

- **"Node là single-threaded."** Chỉ phần thực thi JS của bạn là vậy. Pool của
  libuv, background thread của V8 và worker thread đều là OS thread thật.
- **"Hàm `async` chạy ở background."** Hàm `async` chạy sync cho tới `await`
  đầu tiên. Một vòng lặp CPU trong hàm `async` vẫn block như thường.
- **"Bọc việc CPU vào Promise là thành non-blocking."**
  `new Promise(r => r(heavy()))` chạy `heavy()` ngay lập tức, trên JS thread.
- **"`setTimeout(fn, 0)` chạy ngay."** Sớm nhất nó cũng phải chờ tới phase
  timers kế tiếp. Node làm tròn delay lên ít nhất 1 ms, và nếu loop đang bận
  thì có thể trễ hơn nhiều.
- **"`setImmediate` luôn chạy trước `setTimeout(0)`."** Chỉ được đảm bảo khi ở
  trong callback I/O. Ở main module thì thứ tự không xác định.
- **"Mọi async I/O đều dùng thread pool."** Network I/O thì không. Nó dùng
  thẳng epoll/kqueue/IOCP, nên một process Node mới giữ được hàng chục nghìn
  socket.
- **"`process.nextTick` là tick sau của loop."** Cái tên gây hiểu lầm: nó chạy
  *trước* khi loop đi tiếp, trước cả promise và I/O.

## 10. Góc nhìn backend

Nguyên tắc cho service Node:

1. **Không bao giờ làm sync I/O hay việc CPU không giới hạn trong luồng xử lý
   request.** Không dùng `*Sync` của fs sau khi khởi động, không
   `JSON.parse`/`JSON.stringify` cục lớn mà không giới hạn kích thước, không
   đưa input không tin cậy vào regex (ReDoS).
2. **Giới hạn kích thước mọi thứ:** body limit, pagination, batch size. Lặp qua
   1 triệu phần tử chính là một operation blocking.
3. **Đẩy việc CPU ra ngoài:** worker thread (dùng pool), service riêng, hoặc
   queue với background worker.
4. **Monitor event loop delay**, alert theo p99, đối chiếu với latency.
5. **Hiểu thread pool của bạn:** crypto/zlib/fs nặng cộng thêm `dns.lookup` có
   thể làm nghẽn 4 thread. Tăng `UV_THREADPOOL_SIZE` hoặc cache DNS.
6. **Chia nhỏ vòng lặp dài** nếu buộc phải chạy inline: cứ N phần tử thì nhường
   bằng `await new Promise(setImmediate)` để I/O được chạy.
7. **Scale ngang**, vì một process chỉ dùng một core cho JS.

## 11. Tóm tắt / mental model

```
            JS của bạn (1 thread)
                  ▲
                  │ mỗi lần một callback,
                  │ xả microtask sau mỗi callback
                  │
   ┌──────── libuv event loop ────────┐
   │ timers → pending → poll → check → close │
   └──────────────┬───────────────────┘
          ┌───────┴────────┐
          ▼                ▼
   OS async I/O       thread pool (4)
   (socket)           (fs, dns.lookup, crypto, zlib)
```

1. **Loop không chờ I/O; nó chờ *event*.** Nhờ vậy một thread phục vụ được
   hàng nghìn connection.
2. **Mọi callback đều chạy tới khi xong.** Một callback chậm là *mọi thứ* chậm.
3. **Việc nặng I/O là thế mạnh của event loop. Việc nặng CPU nên chuyển sang
   worker hoặc process khác.**

**Khi nào dùng mô hình event loop:** service nặng I/O, proxy, realtime
(websocket), lớp glue/BFF.
**Khi nào không:** việc nặng CPU (xử lý ảnh/video, biến đổi dữ liệu lớn, ML
inference), trừ khi đẩy nó ra ngoài.

## Tài liệu tham khảo

- Node.js — The Node.js Event Loop: https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick
- Node.js — Don't Block the Event Loop (or the Worker Pool): https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop
- Node.js — `perf_hooks.monitorEventLoopDelay`: https://nodejs.org/api/perf_hooks.html#perf_hooksmonitoreventloopdelayoptions
- Node.js — Worker threads: https://nodejs.org/api/worker_threads.html
- Node.js — `UV_THREADPOOL_SIZE`: https://nodejs.org/api/cli.html#uv_threadpool_sizesize
- libuv — Design overview: https://docs.libuv.org/en/v1.x/design.html
- HTML Standard — Event loops (browser model): https://html.spec.whatwg.org/multipage/webappapis.html#event-loops
