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

## 12. Bài tập thực hành

Mục tiêu: đoán đúng thứ tự callback, tận mắt thấy giới hạn 4 thread của
thread pool, làm đứng một HTTP server thật chỉ bằng một lời gọi sync rồi đo nó,
sau đó sửa bằng thread pool, worker thread và chia nhỏ (chunking). Thời gian:
khoảng 1–2 giờ.

### Setup

Chỉ cần Node.js, không cài dependency nào. Dùng Node 20 trở lên (mọi thứ bên
dưới đã chạy thử trên Node 22 LTS).

```bash
mkdir event-loop-lab && cd event-loop-lab
node --version                          # v20+ (global fetch, libuv ≥ 1.45)
node -p "require('os').cpus().length"   # Task 2 assumes at least 4 cores
```

Các số đo thời gian bên dưới lấy từ một máy (Apple M4 Pro, Node 22). Số tuyệt
đối trên máy bạn sẽ khác. Cái cần để ý là *hình dạng* của kết quả: ai phải chờ
ai. Nếu mọi thứ xong quá nhanh để quan sát, hãy tăng số vòng `1_000_000`.

### Bài 1 — Quan sát: đoán thứ tự (dễ)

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

Viết ra thứ tự 14 chữ cái **trước khi** chạy `node order.js`. Dựa vào 4.3
(hàng đợi nextTick và promise, được xả sau mỗi callback) và 6.1.

Sau đó chạy đoạn này 100 lần và đếm xem dòng nào in ra trước:

```js
// race.js
setTimeout(() => console.log('timeout'), 0);
setImmediate(() => console.log('immediate'));
```

```bash
for i in $(seq 100); do node race.js | head -1; done | sort | uniq -c
```

<details><summary>Kết quả mong đợi</summary>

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

- **J, N**: code sync luôn chạy trước hết. Hàm `async` chạy sync cho tới `await` đầu tiên.
- **H** trước **E**: hàng đợi nextTick được xả trước hàng đợi promise.
- **E, K, I, G**: promise microtask chạy theo FIFO. E và K được script chính đưa vào hàng đợi, I được đưa vào trong lúc H chạy, còn G chỉ vào hàng đợi khi E chạy xong.
- **F** sau G: một nextTick được tạo *bên trong* microtask phải chờ hàng đợi microtask rỗng, sau đó Node mới quay lại hàng đợi nextTick.
- **A, B, C, D**: từ Node 11, cả hai hàng đợi được xả sau *từng* callback timer, nên B và C chạy trước D.
- **M trước L** là được đảm bảo: trong callback I/O, phase check tới trước khi loop vòng lại phase timers.

Thứ tự này giống hệt nhau trong 200 lần chạy. `race.js` thì khác: qua 100 lần
chạy bạn thường sẽ thấy **cả hai** thứ tự, với tỉ lệ tuỳ máy (một lần chạy ở
đây ra 94 `immediate` / 6 `timeout`). Đừng bao giờ dựa vào nó.

</details>

### Bài 2 — Quan sát: thread pool có 4 thread (dễ)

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

Chạy `node pool.js`, rồi `UV_THREADPOOL_SIZE=8 node pool.js`. Các mốc thời gian
cho thấy pattern gì trong mỗi trường hợp?

<details><summary>Kết quả mong đợi</summary>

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

- Mặc định: **hai đợt, mỗi đợt 4 cái**. Hash 5–8 nằm chờ trong hàng đợi của libuv cho tới khi có thread trong pool rảnh (4.4).
- Với 8 thread: chỉ một đợt, nếu máy có ít nhất 8 core. Nếu ít core hơn, các thread tranh nhau CPU và bạn được lợi ít hơn.
- Thứ tự xong trong cùng một đợt không cố định. JS thread rảnh suốt thời gian đó, nó chỉ chạy các callback.
- Ghi lại một lần hash mất bao lâu trên máy bạn (ở đây ~200 ms). Bài 3 sẽ cần con số này.

</details>

### Bài 3 — Làm hỏng nó: hash sync trong request handler (trung bình)

Đây là một bug rất thực tế: handler login hay signup dùng API crypto dạng
`*Sync` để hash password.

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

`load.js` là client. Nó bắn cùng lúc 8 request `/hash`, và trong lúc chờ thì
cứ 100 ms gửi một `/ping`:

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

Đoán trước khi chạy: `/ping` chậm nhất sẽ mất bao lâu? Dòng loop delay của
server sẽ hiện gì?

<details><summary>Kết quả mong đợi</summary>

```
# load.js                         # server.js
total time:        1805 ms        loop delay p50=11.0ms p99=1360.0ms max=1360.0ms
slowest /hash:     1571 ms        loop delay p50=11.1ms p99=11.3ms max=12.4ms
/ping count:       15
slowest /ping:     1473 ms
```

- 8 lần hash chạy **lần lượt từng cái** trên JS thread (~8 × 200 ms), và `/ping`, vốn chẳng làm gì, phải đứng chờ sau chúng hơn một giây.
- Loop delay max nhảy từ ~11 ms lên hơn một giây. Khi server rảnh, các giá trị nằm ngay trên mức `resolution` (ở đây 10 ms), vì bộ đo tính khoảng thời gian giữa các lần timer của chính nó chạy. Hãy đọc các đỉnh so với mức nền đó.
- Một endpoint `/health` cũng sẽ y hệt `/ping`. Đó là cách liveness probe fail trên một pod chỉ "đang bận" (mục 7).

</details>

### Bài 4 — Sửa theo hai cách (trung bình)

Giữ nguyên `load.js`, chỉ sửa server:

- **Cách A**: dùng `crypto.pbkdf2` bản async, chạy trên thread pool của libuv.
- **Cách B**: chạy `pbkdf2Sync` trong một pool cố định gồm 4 worker thread (giống 6.4, nhưng dùng lại worker thay vì mỗi request tạo một cái mới).

Handler trở thành `async` và gọi `await hash('secret')`. Chạy `load.js` với
từng phiên bản. Rồi so sánh: `/ping` thay đổi thế nào, và vì sao tổng thời
gian cho 8 lần hash ở cả hai cách vẫn khoảng 2 × 200 ms?

<details><summary>Lời giải</summary>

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

Số đo trên cùng một máy:

| Phiên bản          | total   | slowest /hash | slowest /ping | loop delay max |
|--------------------|---------|---------------|---------------|----------------|
| `pbkdf2Sync`       | 1805 ms | 1571 ms       | 1473 ms       | 1360 ms        |
| A: `pbkdf2` async  | 713 ms  | 481 ms        | 6 ms          | 11.8 ms        |
| B: 4 worker        | 699 ms  | 467 ms        | 6 ms          | 11.6 ms        |

- `/ping` giảm từ ~1.5 s xuống vài ms, và loop delay đứng yên ở mức nền. JS thread đã được giải phóng.
- Cả hai vẫn chạy **hai đợt, mỗi đợt 4 cái**. Cách A bị giới hạn bởi 4 thread của pool, cách B bởi 4 worker. Đẩy việc ra khỏi loop không tự sinh thêm CPU. Song song thật sự vẫn bị giới hạn bởi số core.
- Ưu tiên **A** khi Node có sẵn bản async (`pbkdf2`, `scrypt`, `zlib`, `fs`). Cần đến **B** cho những việc CPU không có API async: `JSON.parse` cục lớn, xử lý ảnh bằng JS, thuật toán tự viết.

</details>

### Bài 5 — Làm hỏng rồi sửa: `async` không có nghĩa là non-blocking (trung bình)

`batch.js` trông thì async, nhưng `enrich` chẳng hề làm I/O nào:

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

1. Chạy thử. Heartbeat đầu tiên in ra lúc nào? Có tới 3 triệu lần `await`, vậy sao timer vẫn không được chạy?
2. Có người "sửa" bằng cách cứ 10,000 record thì nhường một lần với `await new Promise((r) => process.nextTick(r))`. Thử xem. Có đỡ không?
3. Đổi sang nhường bằng `setImmediate`. Rồi thử `setTimeout(r, 0)`. So sánh heartbeat và thời gian chạy job.

<details><summary>Kết quả mong đợi</summary>

```
# 1. naive                       # 3. setImmediate every 10k
job done in 1318 ms              heartbeat 1 at 101 ms
heartbeat 1 at 1320 ms           heartbeat 2 at 204 ms
heartbeat 2 at 1421 ms           ...
                                 job done in 1351 ms
```

1. Không có heartbeat nào cho tới khi job xong. `await` một giá trị đã resolve thì phần tiếp theo chạy trong một **microtask**, mà hàng đợi microtask luôn được xả tới rỗng trước khi loop đi tiếp (4.3). Loop không bao giờ quay lại được phase timers.
2. Không thay đổi gì: heartbeat đầu tiên vẫn tới sau khi job xong (~1440 ms ở đây). Hàng đợi nextTick cũng được xả hết trước khi loop đi tiếp (6.5).
3. Với `setImmediate`, heartbeat đều đặn ~100 ms một lần và job chạy lâu gần như cũ (1351 so với 1318 ms ở đây). Mỗi chunk giờ kết thúc bằng một callback ở phase check, nên giữa hai chunk loop phải đi trọn một vòng (timers, poll).
   - `setTimeout(r, 0)` cũng được nhưng chậm hơn (1649 ms ở đây): mỗi lần trong 300 lần nhường phải chờ ít nhất ~1 ms (mục 9).
   - Kích thước chunk là một sự đánh đổi. Nhường sau mỗi 100 record thay vì mỗi 10,000 làm job chậm thêm ~400 ms ở đây. Hãy nhắm tới chunk chỉ tốn vài ms.

```js
for (let i = 0; i < records.length; i++) {
  records[i].emailHash = await enrich(records[i]);
  if (i % 10_000 === 0) await new Promise((r) => setImmediate(r));
}
```

Chunking giữ cho process phản hồi được, nhưng vẫn dùng đúng một JS thread đó.
Nếu job lớn hoặc chạy thường xuyên, hãy chuyển nó sang worker hoặc một
background job queue.

</details>

### Bài 6 — Nâng cao: thread pool bị bỏ đói (khó)

Cách A ở Bài 4 giải phóng loop, nhưng nó dời hàng đợi sang một chỗ bạn không
nhìn thấy. `starve.js`:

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

1. Chạy `node starve.js`. Đọc một file nhỏ xíu lẽ ra chỉ mất ~1 ms. Thực tế mất bao lâu, và vì sao timer lại *không* bị trễ?
2. Chạy `UV_THREADPOOL_SIZE=5 node starve.js`. Điều gì thay đổi?
3. Trong một service thật, những lời gọi thường ngày nào sẽ bị ảnh hưởng y như vậy khi lượng login tăng đột biến? Nêu hai cách sửa.

<details><summary>Kết quả mong đợi</summary>

```
$ node starve.js                     $ UV_THREADPOOL_SIZE=5 node starve.js
timer (1 ms) fired at 1 ms           timer (1 ms) fired at 0 ms
hash 4 done at 214 ms                readFile done at 1 ms
readFile done at 214 ms              hash 4 done at 216 ms
hash 2 done at 224 ms                hash 3 done at 216 ms
hash 3 done at 225 ms                hash 1 done at 223 ms
hash 1 done at 235 ms                hash 2 done at 230 ms
```

1. `readFile` phải chờ ~200 ms, cho tới khi có một lần hash xong và trả thread lại cho pool. Timer vẫn đúng giờ vì **loop không hề bị block**, chỉ có pool là đầy. Vì vậy chỉ nhìn event loop delay thì sẽ không thấy được vấn đề này.
2. Có thêm thread thứ 5, `readFile` có ngay thread rảnh và xong trong ~1 ms.
3. Mọi thứ chạy trên pool (4.4): `fs.*`, `dns.lookup()` (tức là mọi lời gọi ra ngoài kiểu `http.get('some-host')` cần resolve hostname), `zlib`, các hàm crypto async khác. Cách sửa: tăng `UV_THREADPOOL_SIZE` (phải set trước khi pool khởi động, ví dụ qua env var), chuyển việc hash sang các worker thread riêng (cách B gọi `pbkdf2Sync` bên trong worker, không dùng tới pool của libuv), cache DNS, hoặc rate-limit endpoint tốn kém đó.

</details>

### Tự kiểm tra hiểu biết

1. Ở Bài 3, `/ping` không làm gì cả. Vậy sao nó mất hơn một giây? Một liveness probe của Kubernetes gọi vào `/health` sẽ dẫn tới chuyện gì?
2. Vì sao `await` một giá trị đã resolve không bao giờ cho request khác cơ hội chạy, còn `await db.query(...)` thì có?
3. p99 latency tăng gấp đôi, nhưng p99 event loop delay vẫn ở mức nền. Nêu hai nguyên nhân có thể.
4. Một đồng nghiệp viết `return new Promise((resolve) => resolve(JSON.parse(hugeBody)))` và nói việc parse giờ đã async. Đúng không? Với một body 200 MB thì bạn sẽ làm gì?
5. Bạn set `UV_THREADPOOL_SIZE=128` trên một pod 4 core. Nó sửa được gì, và không sửa được gì?
6. Khi nào bạn *không* nên chuyển việc CPU sang worker thread?

<details><summary>Đáp án</summary>

1. Mọi callback đều chạy tới khi xong trên một JS thread duy nhất. Callback của `/ping` xếp hàng sau 8 lần hash sync nên phải chờ hết cả 8. Handler `/health` cũng bị kẹt y như vậy, probe sẽ timeout, và Kubernetes restart một pod chỉ đang bận chứ không hề hỏng, có khi ngay giữa sự cố.
2. `await` luôn chạy phần tiếp theo trong một microtask, và microtask được xả hết trước khi loop đi tiếp. Nếu giá trị đã resolve sẵn, code chạy tiếp ngay và loop không bao giờ tới được phase poll. `await db.query()` chỉ resolve khi response của database về tới socket, và việc đó được phát hiện ở phase poll. Trong lúc chờ, JS thread rảnh để chạy các callback khác.
3. (a) Downstream chậm (database, service khác): request chờ I/O trong khi loop rảnh. (b) Thread pool bị đầy (Bài 6): các lời gọi `fs`, `dns.lookup` hay crypto xếp hàng chờ 4 thread của pool trong khi bản thân loop vẫn phản hồi tốt. Một nguyên nhân hay gặp nữa là chờ connection rảnh trong connection pool của DB.
4. Không. Hàm executor chạy sync, nên `JSON.parse` vẫn block thread y như trước (mục 9). Các lựa chọn: giới hạn kích thước body, dùng streaming parser, hoặc parse trong worker thread. Lưu ý gửi dữ liệu sang worker là copy nó (structured clone), trừ khi bạn transfer một `ArrayBuffer`, nên với payload khổng lồ thì chi phí copy đó cũng phải tính vào.
5. Nó sửa được chuyện xếp hàng: các task nhanh trên pool như `fs` hay `dns.lookup` không còn phải chờ sau những lần hash chậm. Nó không tạo thêm CPU. 4 core vẫn hash được tổng lượng như cũ mỗi giây; nhiều thread hơn thì mỗi lần hash chỉ lâu hơn vì phải chia core. Nhiều thread cũng tốn thêm memory và context switch. Việc CPU vượt quá số core vẫn cần thêm process hoặc thêm máy.
6. Khi việc quá nhỏ, chi phí `postMessage` cộng với copy dữ liệu còn lớn hơn bản thân việc đó. Khi đã có sẵn API async chạy trên thread pool (`crypto.scrypt`, `zlib`). Khi việc là I/O-bound (worker không làm việc chờ nhanh hơn). Và khi việc nặng và kéo dài, như encode video hay xuất báo cáo lớn: một queue với các worker process riêng hoặc một service riêng sẽ scale và fail độc lập với API.

</details>

## Tài liệu tham khảo

- Node.js — The Node.js Event Loop: https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick
- Node.js — Don't Block the Event Loop (or the Worker Pool): https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop
- Node.js — `perf_hooks.monitorEventLoopDelay`: https://nodejs.org/api/perf_hooks.html#perf_hooksmonitoreventloopdelayoptions
- Node.js — Worker threads: https://nodejs.org/api/worker_threads.html
- Node.js — `UV_THREADPOOL_SIZE`: https://nodejs.org/api/cli.html#uv_threadpool_sizesize
- libuv — Design overview: https://docs.libuv.org/en/v1.x/design.html
- HTML Standard — Event loops (browser model): https://html.spec.whatwg.org/multipage/webappapis.html#event-loops
