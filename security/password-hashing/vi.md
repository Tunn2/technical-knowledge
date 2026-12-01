# Password Hashing

> **Mental model một dòng:** Đừng bao giờ lưu password. Hãy lưu một *"dấu vân
> tay" một chiều, có salt, và cố tình chậm* của nó. Khi login, bạn tính lại
> dấu vân tay từ cái user vừa gõ rồi so sánh. Vì hash được thiết kế để tốn
> tài nguyên, attacker lấy được database cũng chỉ đoán được vài password mỗi
> giây trên mỗi core, thay vì hàng tỷ.

Chủ đề liên quan:
[Event Loop](../../runtime/event-loop/vi.md) (hashing tốn CPU nên chạy trên libuv thread pool; chạy sync sẽ block loop) ·
[Database Indexes](../../database/indexes/vi.md) (tìm user bằng `email` có index, không bao giờ tìm bằng hash) ·
Encryption vs hashing (`../encryption/`, dự kiến) ·
JWT / session (`../authentication/`, dự kiến) ·
Rate limiting (`../../backend/rate-limiting/`, dự kiến)

---

## 1. Nó là gì?

**Password hashing** là biến password thành một giá trị kích thước cố định
bằng một **hàm một chiều (one-way function)**, rồi lưu *giá trị đó* thay vì
password.

```
"hunter2"  ──▶  argon2id(password, salt, cost)  ──▶  "$argon2id$v=19$m=19456,t=2,p=1$<salt>$<hash>"
```

- **Một chiều:** không thể lấy lại `"hunter2"` từ chuỗi đã lưu.
- **Tất định (với cùng salt và cost):** cùng input luôn ra cùng output. Nhờ
  vậy mới verify được.
- **Có salt:** mỗi user có một giá trị ngẫu nhiên riêng được trộn vào, nên
  hai user cùng password vẫn ra hai hash khác nhau.
- **Cố tình chậm:** hàm được *thiết kế* để tốn CPU và/hoặc memory thật sự.

Các thuật toán dành riêng cho việc này gọi là **password hashing function**
(hay key derivation function, KDF): **Argon2id**, **scrypt**, **bcrypt**,
**PBKDF2**.

## 2. Tại sao nó tồn tại?

Vì database sẽ bị lộ. SQL injection, bucket backup cấu hình sai, laptop chứa
bản dump production bị mất, người trong nội bộ... Hãy mặc định rằng bảng
`users` của bạn **sẽ** có lúc bị kẻ xấu đọc được.

Lúc đó, cách bạn lưu password quyết định vụ breach tệ đến mức nào:

| Cách lưu                     | Attacker có bản dump sẽ có được…                       |
| ---------------------------- | ------------------------------------------------------ |
| Plaintext                    | Toàn bộ password, ngay lập tức                         |
| Encrypt (AES)                | Toàn bộ password, ngay khi tìm thêm được key            |
| `sha256(password)`           | Phần lớn password trong vài giờ (GPU đoán hàng tỷ lần/giây) |
| `sha256(salt + password)`    | Tốc độ mỗi lần đoán y như cũ, nhưng phải crack từng user một |
| `argon2id` / `bcrypt`        | Vài lần đoán/giây/core, nên chỉ password yếu mới bị lộ |

Hơn nữa user **dùng lại password**. Leak từ app của bạn có thể thành quyền
truy cập vào email, ngân hàng của họ. Hash đúng cách là bảo vệ người dùng
ở cả những hệ thống khác.

## 3. Nó giải quyết vấn đề gì?

Câu hỏi: *"Làm sao kiểm tra user biết password, mà chính mình lại không đọc
được password?"*

Cụ thể, nó chống lại **tấn công brute-force / dictionary offline** sau khi bị breach:

- **Tấn công online:** attacker spam `POST /login`. Phòng thủ bằng rate
  limiting, khoá tài khoản, CAPTCHA, MFA. Hashing gần như không giúp ở đây.
- **Tấn công offline:** attacker có DB và đoán trên GPU của họ, không bị rate
  limit. **Hashing là lớp phòng thủ duy nhất ở đây.**

## 4. Nó hoạt động thế nào?

### 4.1 Mental model đơn giản

```
SIGNUP
  password ──┐
  salt ngẫu nhiên ──┼──▶ slow_hash() ──▶ lưu {salt, cost, hash}
  tham số cost ──┘

LOGIN
  password vừa gõ ──┐
  salt đã lưu ──────┼──▶ slow_hash() ──▶ candidate
  cost đã lưu ──────┘
  constant_time_equal(candidate, hash đã lưu) ? ✅ : ❌
```

Không có bước "decrypt". Bạn **hash lại rồi so sánh**.

### 4.2 Vì sao hash thông thường (SHA-256) là sai

SHA-256 là hash *mật mã học*, nhưng được thiết kế để **nhanh**. Rất tốt cho
checksum, chữ ký số, nhưng tệ cho password.

```
Vòng lặp của attacker (offline):
for guess in wordlist + biến thể:           # "password", "Password1!", "p@ssw0rd"...
    if sha256(guess) == stolen_hash: win
```

GPU hiện đại tính hàng tỷ SHA-256 mỗi giây. Wordlist chứa hàng tỷ password
thật đã bị leak thì có sẵn miễn phí. Hash nhanh nghĩa là crack nhanh.

### 4.3 Salt: vô hiệu hoá bảng tính sẵn và crack hàng loạt

Không có salt:
- `sha256("123456")` giống nhau với mọi user, mọi website, nên attacker dùng
  **bảng tính sẵn** (rainbow table) và chỉ việc tra.
- 10.000 user có cùng hash thì crack 1 lần là lộ cả 10.000.

Với **salt ngẫu nhiên riêng cho từng user** (thường 16 byte từ CSPRNG):
- Bảng tính sẵn vô dụng (phải có một bảng cho mỗi salt).
- Attacker buộc phải tấn công **từng user riêng lẻ**.

Salt **không phải bí mật**. Nó được lưu ngay cạnh hash. Nhiệm vụ của nó là
làm cho mỗi hash là duy nhất, chứ không phải che giấu.

### 4.4 Work factor: làm mỗi lần đoán trở nên đắt

Password hashing function có **cost** điều chỉnh được:

| Thuật toán | Các tham số cost                               | Làm tốn cái gì            |
| ---------- | ---------------------------------------------- | ------------------------- |
| PBKDF2     | iterations                                     | CPU                       |
| bcrypt     | cost (log2 số vòng, vd 12 → 2¹² vòng)          | CPU (và chút memory)      |
| scrypt     | N (CPU/memory), r (block size), p (parallelism) | CPU **và memory**         |
| Argon2id   | m (memory KiB), t (iterations), p (lanes)      | CPU **và memory**         |

**Vì sao memory quan trọng:** GPU/ASIC có rất nhiều core nhưng mỗi core ít
memory. Nếu mỗi lần đoán cần khoảng 19–64 MiB RAM, attacker không thể chạy
hàng nghìn lần đoán song song với chi phí rẻ. Đó là lý do các hàm
**memory-hard** (Argon2id, scrypt) được ưu tiên.

Đánh đổi: server của bạn cũng phải trả cái giá này mỗi lần login. Bạn tune
sao cho một lần login mất cỡ vài chục đến vài trăm millisecond trên phần
cứng của mình.

### 4.5 Chuỗi lưu trữ tự mô tả

Thư viện hiện đại trả về một chuỗi duy nhất (PHC / modular crypt format)
chứa đủ mọi thứ để verify:

```
bcrypt:
$2b$12$R9h/cIPz0gi.URNNX3kh2OPST9/PgBkqquzi.Ss7KIUgO2t0jWMUW
 │  │  └──── 22 ký tự salt ──────┘└──── 31 ký tự hash ─────┘
 │  └ cost = 12 (2^12 vòng)
 └ phiên bản thuật toán

argon2id:
$argon2id$v=19$m=19456,t=2,p=1$<salt base64>$<hash base64>
           │    └ tham số ────┘
           └ version
```

Vậy nên chỉ cần **một cột** (`password_hash TEXT`), không cần cột salt riêng.
Và vì tham số nằm trong chuỗi, bạn có thể **tăng cost về sau** mà vẫn verify
được hash cũ.

### 4.6 Specification và tham số khuyến nghị

- **Argon2** thắng Password Hashing Competition (2015), được đặc tả trong
  **RFC 9106**. Argon2id là biến thể lai, chống được cả side-channel lẫn GPU.
- **OWASP Password Storage Cheat Sheet** (khuyến nghị hiện tại, theo thứ tự ưu tiên):
  - **Argon2id**: tối thiểu `m=19 MiB (19456 KiB), t=2, p=1`
  - **scrypt**: tối thiểu `N=2^17, r=8, p=1`
  - **bcrypt**: work factor ≥ 10 (chỉ cho hệ thống legacy), và chú ý giới hạn 72 byte
  - **PBKDF2-HMAC-SHA256**: 600.000 iterations (dùng khi cần tuân thủ FIPS-140)

Kiểm tra lại cheat sheet trước khi chọn số. Các con số tăng dần theo tốc
độ phần cứng.

## 5. Các khái niệm cốt lõi

| Khái niệm               | Ý nghĩa                                                              |
| ----------------------- | -------------------------------------------------------------------- |
| **One-way function**    | Tính xuôi thì dễ, tính ngược thì không khả thi                       |
| **Salt**                | Giá trị ngẫu nhiên riêng cho mỗi password, lưu cùng hash; làm hash là duy nhất |
| **Pepper**              | Giá trị *bí mật* tuỳ chọn, lưu ngoài DB (KMS/secret manager); chỉ leak DB thì chưa crack được |
| **Work factor / cost**  | Tham số điều chỉnh để mỗi lần hash chậm                              |
| **Memory-hard**         | Mỗi lần hash cần nhiều RAM, vô hiệu hoá khả năng song song của GPU/ASIC |
| **Constant-time compare** | So sánh mất cùng thời gian dù byte khác nhau nằm ở đầu hay cuối (chống timing leak) |
| **Rehash on login**     | Khi tăng tham số, hash lại password của user ở lần login thành công kế tiếp |
| **Credential stuffing** | Attacker thử cặp email/password bị leak từ site *khác*; hashing không chặn được, MFA và kiểm tra breach thì chặn được |

## 6. Ví dụ thực tế

### 6.1 Node.js với Argon2id (package `argon2`)

```ts
import argon2 from "argon2";

// Signup
export async function hashPassword(plain: string): Promise<string> {
  return argon2.hash(plain, {
    type: argon2.argon2id,
    memoryCost: 19456, // KiB = 19 MiB
    timeCost: 2,
    parallelism: 1,
  }); // salt tự sinh; kết quả là chuỗi tự mô tả
}

// Login
export async function verifyPassword(stored: string, plain: string) {
  return argon2.verify(stored, plain); // hash lại với tham số trong `stored`, so sánh an toàn
}
```

### 6.2 Node.js với `crypto.scrypt` có sẵn (không cần dependency)

```ts
import { scrypt, randomBytes, timingSafeEqual } from "node:crypto";
import { promisify } from "node:util";

const scryptAsync = promisify(scrypt) as (
  pw: string, salt: Buffer, len: number, opts: object
) => Promise<Buffer>;

const PARAMS = { N: 2 ** 17, r: 8, p: 1, maxmem: 256 * 1024 * 1024 };
// N=2^17, r=8 cần ~128 MiB; maxmem mặc định (32 MiB) sẽ throw, nên phải nâng lên.

export async function hash(plain: string): Promise<string> {
  const salt = randomBytes(16);
  const key = await scryptAsync(plain, salt, 64, PARAMS);
  return `scrypt$${PARAMS.N}$${PARAMS.r}$${PARAMS.p}$${salt.toString("base64")}$${key.toString("base64")}`;
}

export async function verify(stored: string, plain: string): Promise<boolean> {
  const [, N, r, p, saltB64, keyB64] = stored.split("$");
  const expected = Buffer.from(keyB64, "base64");
  const actual = await scryptAsync(plain, Buffer.from(saltB64, "base64"), expected.length, {
    N: +N, r: +r, p: +p, maxmem: PARAMS.maxmem,
  });
  return timingSafeEqual(actual, expected); // KHÔNG dùng actual.equals(expected)
}
```

Tự chế format rất dễ sai. Nên dùng thư viện xuất ra chuỗi PHC, trừ khi có
lý do đặc biệt.

### 6.3 Login flow (kèm những chi tiết junior hay bỏ sót)

```ts
// Hash của một chuỗi ngẫu nhiên, để "không có user" tốn thời gian y như "sai password"
const DUMMY_HASH = await argon2.hash(randomBytes(16).toString("hex"));

app.post("/login", rateLimit({ perIp: 10, perAccount: 5 }), async (req, res) => {
  const { email, password } = req.body;
  const user = await db.users.findByEmail(email.toLowerCase()); // lookup có index

  // 1. Luôn chạy hash, kể cả khi user không tồn tại (tránh lộ user qua thời gian phản hồi)
  const ok = await argon2.verify(user?.password_hash ?? DUMMY_HASH, password);

  if (!user || !ok) {
    // 2. Cùng một thông báo chung cho cả hai trường hợp
    return res.status(401).json({ error: "Invalid email or password" });
  }

  // 3. Âm thầm nâng cấp hash cũ
  if (argon2.needsRehash(user.password_hash, CURRENT_PARAMS)) {
    await db.users.updateHash(user.id, await argon2.hash(password, CURRENT_PARAMS));
  }

  return startSession(res, user);
});
```

### 6.4 Schema

```sql
CREATE TABLE users (
  id            BIGSERIAL PRIMARY KEY,
  email         TEXT NOT NULL UNIQUE,     -- key để lookup (có index)
  password_hash TEXT NOT NULL             -- nguyên chuỗi "$argon2id$..."; không cần cột salt
);
```

## 7. Ứng dụng thực tế trong backend

- **Signup / login / reset password:** hash khi tạo và khi đổi; verify khi login.
- **Migrate hash cũ:** nếu thừa kế `md5(password)`, bạn không thể hash lại vì
  không có plaintext. Hai cách:
  1. **Bọc lại:** lưu ngay `argon2id(md5_hash)` cho mọi user, rồi chuyển sang
     `argon2id(password)` thuần ở lần login kế tiếp của từng người.
  2. **Chỉ nâng cấp khi login:** hash lại khi họ login, và bắt reset với các tài khoản lâu không dùng.
- **Kiểm tra password đã bị leak:** khi signup, đối chiếu với kho password bị
  leak (vd range API dạng k-anonymity của Have I Been Pwned) và từ chối.
  NIST SP 800-63B khuyến nghị việc này.
- **Capacity planning:** hash 50 ms nghĩa là một core xử lý ~20 login/giây.
  Một cơn bão login (hoặc attacker spam `/login`) trở thành **CPU DoS**, nên rate limiting là bắt buộc.
- **Riêng Node.js:** `argon2`, `bcrypt`, và `crypto.scrypt` (async) chạy trên
  **libuv thread pool** (mặc định 4 thread). Đừng bao giờ dùng `hashSync` /
  `scryptSync` trong request handler, vì sẽ block [event loop](../../runtime/event-loop/vi.md).
  Khi tải login cao, cân nhắc `UV_THREADPOOL_SIZE` hoặc tách auth service riêng.
- **Không cần thì đừng tự làm auth:** các identity provider (Auth0, Cognito,
  Keycloak...) đã lo hết những việc này.

## 8. So sánh với các khái niệm liên quan

| Khái niệm                  | Đảo ngược được? | Tốc độ     | Dùng cho                                       |
| -------------------------- | --------------- | ---------- | ---------------------------------------------- |
| **Password hashing** (Argon2id, bcrypt) | Không | Cố tình chậm | Lưu password                          |
| **Cryptographic hash** (SHA-256)        | Không | Nhanh      | Checksum, chữ ký số, content addressing        |
| **HMAC** (HMAC-SHA256)                  | Không | Nhanh      | Xác thực message bằng secret chung (webhook, JWT HS256) |
| **Encryption** (AES-GCM)                | Có, với key | Nhanh | Dữ liệu cần đọc lại (token gọi bên thứ ba, PII) |
| **Encoding** (Base64)                   | Có, dễ dàng | Nhanh | Chỉ là cách biểu diễn; **không bảo mật gì cả** |

**Argon2id vs bcrypt vs scrypt vs PBKDF2:**

| | Argon2id | scrypt | bcrypt | PBKDF2 |
|---|---|---|---|---|
| Memory-hard | ✅ | ✅ | ❌ (4 KiB) | ❌ |
| Input tối đa | rất lớn | rất lớn | **72 byte** (cắt bớt) | rất lớn |
| Chuẩn | RFC 9106 | RFC 7914 | de facto (1999) | RFC 8018, được FIPS chấp thuận |
| Chọn khi | mặc định | không có Argon2 | hệ thống legacy | bắt buộc tuân thủ FIPS |

**API key / token ngẫu nhiên thì khác:** token ngẫu nhiên 256-bit không có
dictionary nào để đoán, nên lưu bằng `sha256(token)` nhanh là đủ. Hash chậm
tồn tại vì password *do con người chọn* có entropy thấp.

## 9. Hiểu lầm thường gặp

- **"Mình encrypt password để support xem lại được."** Bạn decrypt được thì
  attacker tìm ra key cũng decrypt được. Không hệ thống nào nên có khả năng
  cho ai biết password của user.
- **"SHA-256 có salt là an toàn."** Salt chặn rainbow table, nhưng mỗi lần đoán
  vẫn chỉ mất vài nanosecond. Vấn đề nằm ở tốc độ.
- **"Salt phải giữ bí mật."** Không. Nó lưu cùng hash. *Pepper* mới là cái bí mật.
- **"Tự viết vòng lặp SHA-256 nhiều lần là được."** Đó là PBKDF2 tự chế mà
  chưa ai review. Hãy dùng thư viện đã được kiểm chứng.
- **"`hash === storedHash` là ổn."** So sánh chuỗi có thể dừng sớm ở byte khác
  đầu tiên. Dùng `verify()` của thư viện hoặc `crypto.timingSafeEqual`.
  (Hàm `verify()` của thư viện đã lo việc này.)
- **"bcrypt xử lý password dài bao nhiêu cũng được."** Nó âm thầm bỏ qua mọi
  byte sau byte thứ 72. Passphrase dài (hoặc chuỗi UTF-8 nhiều byte, như
  tiếng Việt có dấu) có thể trùng nhau ở phần đuôi.
- **"Hashing chống được credential stuffing."** Không. Attacker đã có password
  thật từ site khác. Thứ chặn được là MFA, kiểm tra password bị leak, và rate limiting.
- **"Bắt user đổi password mỗi 90 ngày."** NIST SP 800-63B khuyên *không* nên
  bắt đổi định kỳ khi không có dấu hiệu bị lộ.

## 10. Góc nhìn backend

Checklist khi bạn phụ trách endpoint login:

1. **Thuật toán:** Argon2id qua thư viện được maintain (dự phòng: scrypt → bcrypt → PBKDF2).
2. **Tham số:** tối thiểu theo OWASP; benchmark trên phần cứng production.
3. **Lưu trữ:** một cột `TEXT` chứa nguyên chuỗi tự mô tả.
4. **Verify:** dùng `verify()` của thư viện (constant-time), không dùng `===`.
5. **Chỉ dùng async:** không block event loop / request thread.
6. **Rehash on login** khi đổi tham số.
7. **Lỗi đồng nhất:** cùng message và thời gian tương đương cho "không có user" và "sai password".
8. **Rate limit** theo IP và theo tài khoản; bật MFA cho thứ gì quan trọng.
9. **Không log** body của `/login`, `/signup`, `/reset-password`.
10. **Giới hạn input:** giới hạn độ dài password (vd cho phép 64–128+ ký tự,
    nhưng từ chối input cỡ megabyte vì tốn công hash); chuẩn hoá Unicode nhất quán.

## 11. Tóm tắt / mental model

```
            hash nhanh (SHA-256)          hash chậm có salt (Argon2id)
attacker:   hàng tỷ lần đoán/giây    vs   vài lần đoán/giây/core
            crack mọi user một lượt       phải crack từng user một
```

- **CÁI GÌ:** phép biến đổi một chiều, có salt, cố tình chậm áp lên password.
- **TẠI SAO:** DB rồi sẽ có ngày bị leak; user dùng lại password.
- **THẾ NÀO:** salt ngẫu nhiên cho từng user + cost CPU/memory điều chỉnh được;
  lưu một chuỗi tự mô tả; verify bằng cách hash lại và so sánh constant-time.
- **KHI NÀO DÙNG:** mỗi khi lưu một bí mật do con người chọn.
- **KHI NÀO KHÔNG:** token ngẫu nhiên entropy cao (SHA-256 nhanh là đủ), hoặc
  dữ liệu cần đọc lại (dùng encryption).
- **LIÊN QUAN:** encryption (đảo ngược được, việc khác), HMAC (hash nhanh có key),
  rate limiting & MFA (chống tấn công online), event loop (việc nặng CPU chạy trên thread pool).

## 12. Bài tập thực hành

Mục tiêu: tận mắt thấy vì sao hash nhanh không có salt lại thất bại, salt và
cost thực sự mang lại gì, rồi tự xây một login flow không làm lộ thông tin,
không block event loop và tự nâng cấp hash cũ. Thời gian: khoảng 1–2 giờ.

Mọi thứ chạy local bằng Node.js. Wordlist rất nhỏ và tự bịa ra. Thời gian đo
bên dưới lấy từ một chiếc laptop (Node 22, `argon2` 0.45, `bcryptjs` 3.0).
Máy bạn sẽ ra số khác; hãy nhìn vào **tỉ lệ**, đừng nhìn con số tuyệt đối.

### Setup

```bash
mkdir pw-lab && cd pw-lab && npm init -y && npm i argon2 bcryptjs
```

`argon2` là native addon có sẵn prebuilt binary; `bcryptjs` viết bằng JS thuần
và cũng bị giới hạn 72 byte như `bcrypt` native. Đặt tên file là `.mjs` để
dùng được top-level `await`.

### Bài 1 — Quan sát: SHA-256 không salt thua một bảng tra cứu (dễ)

`1-unsalted.mjs`:

```js
import { createHash } from "node:crypto";

const sha256 = (s) => createHash("sha256").update(s).digest("hex");

// Pretend this is your leaked `users` table
const users = [
  { email: "alice@example.com", password: "123456" },
  { email: "bob@example.com",   password: "sunshine" },
  { email: "carol@example.com", password: "123456" },
  { email: "dave@example.com",  password: "x9#Lq!v2@Tz" },
];
const leaked = users.map((u) => ({ email: u.email, hash: sha256(u.password) }));
console.table(leaked.map((u) => ({ email: u.email, hash: u.hash.slice(0, 16) + "…" })));

// Attacker: build a lookup table ONCE from a tiny wordlist (real ones have billions of entries)
const wordlist = ["password", "123456", "qwerty", "sunshine", "letmein", "iloveyou"];
const table = new Map(wordlist.map((w) => [sha256(w), w]));

for (const u of leaked) {
  console.log(u.email.padEnd(20), "→", table.get(u.hash) ?? "(not cracked)");
}
```

Đoán trước khi chạy: những dòng nào trông giống hệt nhau, và user nào bị crack?

<details><summary>Kết quả mong đợi</summary>

- Alice và Carol có **cùng một hash** (`8d969eef6ecad3c2…`). Ai đọc được bản dump cũng biết hai người dùng chung password mà chẳng cần crack gì.
- Alice, Bob và Carol bị crack, mỗi người chỉ tốn một lần `Map.get`. Một bảng dùng được cho mọi user, và cho mọi site khác cũng lưu `sha256` trần.
- Dave thoát chỉ vì password của anh ấy không có trong wordlist. Đó là do wordlist của attacker nhỏ, chứ không phải do cách lưu của bạn an toàn.

</details>

### Bài 2 — Quan sát: salt chặn được bảng tra, nhưng không chặn được việc đoán (dễ)

`2-salt-and-speed.mjs`:

```js
import { createHash, randomBytes, scrypt } from "node:crypto";
import { promisify } from "node:util";
import argon2 from "argon2";

const sha256 = (s) => createHash("sha256").update(s).digest("hex");
const scryptAsync = promisify(scrypt);

// --- Part A: salted SHA-256 ---
const salted = (pw) => {
  const salt = randomBytes(16).toString("hex");
  return { salt, hash: sha256(salt + pw) };
};
const alice = salted("123456");
const carol = salted("123456");
console.log("alice:", alice.hash.slice(0, 16), " carol:", carol.hash.slice(0, 16));

const wordlist = ["password", "123456", "qwerty", "sunshine", "letmein", "iloveyou"];
const table = new Map(wordlist.map((w) => [sha256(w), w]));
console.log("precomputed table hit for alice?", table.has(alice.hash));

// Per-user attack: the salt is right there in the dump, so just include it
const crack = (u) => wordlist.find((w) => sha256(u.salt + w) === u.hash);
console.log("per-user attack on alice →", crack(alice));

// --- Part B: how many guesses per second? ---
async function rate(name, fn, ms = 2000) {
  let n = 0;
  const end = Date.now() + ms;
  while (Date.now() < end) { await fn("guess" + n); n++; }
  console.log(name.padEnd(34), Math.round(n / (ms / 1000)).toLocaleString("en-US"), "guesses/s");
}
const salt = randomBytes(16);
await rate("sha256(salt+pw)", async (g) => sha256(salt.toString("hex") + g));
await rate("scrypt N=2^17 r=8 p=1", (g) =>
  scryptAsync(g, salt, 64, { N: 2 ** 17, r: 8, p: 1, maxmem: 256 * 1024 * 1024 }));
await rate("argon2id m=19456 t=2 p=1", (g) =>
  argon2.hash(g, { type: argon2.argon2id, memoryCost: 19456, timeCost: 2, parallelism: 1 }));
```

<details><summary>Kết quả mong đợi</summary>

- Giờ Alice và Carol có hash **khác nhau**, và bảng tính sẵn không tìm thấy (`false`).
- Nhưng tấn công từng user vẫn tìm ra `123456` ngay lập tức. Salt nằm ngay cạnh hash, attacker chỉ việc trộn nó vào. Salt buộc attacker phải "đánh từng người một", chứ không làm mỗi lần đoán tốn kém hơn (mục 4.3).
- Part B trên một laptop: SHA-256 khoảng 2 triệu lần đoán/giây **bằng JS đơn luồng** (GPU làm được hàng tỷ), argon2id ở mức tối thiểu của OWASP khoảng 85 lần/giây, scrypt với `N=2^17` khoảng 5 lần/giây. Khoảng cách 4–6 bậc độ lớn đó chính là toàn bộ ý nghĩa của mục 4.4.

</details>

### Bài 3 — Quan sát: điều chỉnh cost (dễ)

`3-cost.mjs`:

```js
import argon2 from "argon2";
import bcrypt from "bcryptjs";

async function time(label, fn) {
  const t0 = performance.now();
  const out = await fn();
  console.log(label.padEnd(30), `${(performance.now() - t0).toFixed(0).padStart(5)} ms`, out.slice(0, 32));
}

for (const memoryCost of [19456, 65536]) {
  for (const timeCost of [1, 2, 4]) {
    await time(`argon2id m=${memoryCost} t=${timeCost}`, () =>
      argon2.hash("hunter2", { type: argon2.argon2id, memoryCost, timeCost, parallelism: 1 }));
  }
}
for (const cost of [10, 11, 12, 13]) {
  await time(`bcrypt cost=${cost}`, () => bcrypt.hash("hunter2", cost));
}
```

Đoán trước: thời gian tăng thế nào theo `t`, theo `m`, và theo `cost` của
bcrypt? Tham số được lưu ở đâu?

<details><summary>Kết quả mong đợi</summary>

- Argon2id tăng gần như **tuyến tính** theo `t` và theo `m` (trên một laptop: ~7 → 11 → 22 ms ở 19 MiB, ~27 → 47 → 94 ms ở 64 MiB).
- bcrypt **tăng gấp đôi** mỗi khi cost +1, vì cost là log2 của số round (~58 → 107 → 218 → 400 ms).
- Tham số nằm ngay trong output (`$argon2id$v=19$m=19456,t=2,p=1$…`, `$2b$12$…`). Nhờ vậy sau này mới nâng cấp được (mục 4.5).
- Chọn mức cao nhất mà vẫn giữ một lần login trong khoảng vài chục đến vài trăm ms **trên phần cứng production**, không phải trên laptop của bạn.

</details>

### Bài 4 — Làm hỏng nó: login làm lộ email nào đã đăng ký (trung bình)

`4-naive-login.mjs`:

```js
import argon2 from "argon2";

const PARAMS = { type: argon2.argon2id, memoryCost: 19456, timeCost: 2, parallelism: 1 };
const db = new Map(); // email -> password_hash
db.set("alice@example.com", await argon2.hash("correct horse battery staple", PARAMS));

// ❌ looks fine, but leaks which emails exist
async function login(email, password) {
  const hash = db.get(email);
  if (!hash) return { status: 401, error: "Invalid email or password" };
  const ok = await argon2.verify(hash, password);
  return ok ? { status: 200 } : { status: 401, error: "Invalid email or password" };
}

async function avgMs(fn, n = 20) {
  const t0 = performance.now();
  for (let i = 0; i < n; i++) await fn();
  return ((performance.now() - t0) / n).toFixed(2);
}
console.log("existing user, wrong pw :", await avgMs(() => login("alice@example.com", "nope")), "ms");
console.log("unknown user            :", await avgMs(() => login("mallory@example.com", "nope")), "ms");
console.log(await login("alice@example.com", "nope"), await login("mallory@example.com", "nope"));
```

Message lỗi giống hệt nhau. Vậy đã đủ chưa?

<details><summary>Kết quả mong đợi</summary>

- Hai response có cùng body `401`, nhưng thời gian thì không: khoảng 11 ms với email có tồn tại, so với khoảng 0 ms với email không tồn tại.
- Attacker có thể liệt kê email đã đăng ký chỉ bằng cách đo thời gian `/login`, rồi nhắm đúng những tài khoản đó để credential stuffing. Hash chậm còn làm lỗ hổng này *rõ hơn*, vì độ chênh giờ bằng nguyên chi phí của một lần hash.

</details>

### Bài 5 — Sửa nó: signup / login / rehash bằng argon2id (trung bình)

Viết `5-auth.mjs` với `signup(email, password)` và `login(email, password)` sao cho:

1. hash bằng argon2id với `m=19456, t=2, p=1`;
2. trường hợp "không có user" và "sai password" tốn thời gian xấp xỉ nhau;
3. sau khi đổi tham số thành `m=65536, t=3`, hash của Alice được nâng cấp ở
   lần login **thành công** tiếp theo, và chỉ một lần.

In chuỗi đang lưu trước và sau, rồi đo thời gian hai trường hợp lỗi giống như Bài 4.

<details><summary>Lời giải</summary>

```js
import argon2 from "argon2";
import { randomBytes } from "node:crypto";

const OLD_PARAMS = { type: argon2.argon2id, memoryCost: 19456, timeCost: 2, parallelism: 1 };
let CURRENT_PARAMS = OLD_PARAMS;

const db = new Map(); // email -> password_hash
const DUMMY_HASH = await argon2.hash(randomBytes(16).toString("hex"), CURRENT_PARAMS);

async function signup(email, password) {
  db.set(email, await argon2.hash(password, CURRENT_PARAMS));
}

async function login(email, password) {
  const stored = db.get(email);
  const ok = await argon2.verify(stored ?? DUMMY_HASH, password); // always pay the hash cost
  if (!stored || !ok) return { status: 401, error: "Invalid email or password" };

  if (argon2.needsRehash(stored, CURRENT_PARAMS)) {
    db.set(email, await argon2.hash(password, CURRENT_PARAMS));
    console.log("  ↻ rehashed", email);
  }
  return { status: 200 };
}

// paste avgMs() from Task 4 here

await signup("alice@example.com", "correct horse battery staple");
console.log("stored:", db.get("alice@example.com"));
console.log(await login("alice@example.com", "correct horse battery staple")); // 200
console.log("existing user, wrong pw :", await avgMs(() => login("alice@example.com", "nope")), "ms");
console.log("unknown user            :", await avgMs(() => login("mallory@example.com", "nope")), "ms");

// Security team raises the bar
CURRENT_PARAMS = { ...OLD_PARAMS, memoryCost: 65536, timeCost: 3 };
console.log("after param bump, login:");
console.log(await login("alice@example.com", "correct horse battery staple"));
console.log("stored:", db.get("alice@example.com"));
console.log(await login("alice@example.com", "correct horse battery staple")); // no rehash this time
```

Bạn sẽ thấy:

- Chuỗi lưu trữ bắt đầu bằng `$argon2id$v=19$m=19456,t=2,p=1$`. Không có cột salt riêng ở đâu cả.
- Hai trường hợp lỗi tốn thời gian gần bằng nhau (khoảng 11 ms mỗi cái trên một laptop).
- Sau khi nâng tham số, lần login thành công đầu tiên in ra `↻ rehashed`, và chuỗi lưu trữ giờ bắt đầu bằng `$argon2id$v=19$m=65536,t=3,p=1$`. Lần login thứ hai không rehash nữa.

Ghi chú:

- Chỉ rehash được lúc login, vì đó là thời điểm duy nhất bạn có plaintext.
- Nếu không truyền options, `needsRehash` so với **default của chính nó** (`t=3, m=65536, p=4` trong `argon2` 0.45). Luôn truyền tham số hiện tại của bạn vào.
- `argon2.verify` đã lo phần so sánh constant-time. Đừng bao giờ so hai chuỗi hash bằng `===`.

</details>

### Bài 6 — Làm hỏng rồi sửa: hash trên event loop (trung bình)

`6-event-loop.mjs` giả lập 20 lần login trong khi một timer "health check" 10 ms đang chạy:

```js
import { scrypt, scryptSync, randomBytes } from "node:crypto";
import { promisify } from "node:util";

const scryptAsync = promisify(scrypt);
const OPTS = { N: 2 ** 14, r: 8, p: 1 }; // ~16 MiB, fits the default maxmem
const salt = randomBytes(16);

// A "health check" that should fire every 10 ms
function watchLag() {
  let last = performance.now(), worst = 0;
  const t = setInterval(() => {
    const now = performance.now();
    worst = Math.max(worst, now - last - 10);
    last = now;
  }, 10);
  return () => { clearInterval(t); return worst.toFixed(0); };
}

const mode = process.argv[2] ?? "sync";
const stop = watchLag();
const t0 = performance.now();
if (mode === "sync") {
  for (let i = 0; i < 20; i++) scryptSync("pw" + i, salt, 64, OPTS);         // ❌ main thread
} else {
  await Promise.all(Array.from({ length: 20 }, (_, i) => scryptAsync("pw" + i, salt, 64, OPTS))); // ✅ thread pool
}
await new Promise((r) => setTimeout(r, 20)); // let the interval tick once more
console.log(`${mode}: total ${(performance.now() - t0).toFixed(0)} ms, worst event-loop lag ${stop()} ms`);
```

Chạy:

```bash
node 6-event-loop.mjs sync
node 6-event-loop.mjs async
UV_THREADPOOL_SIZE=1 node 6-event-loop.mjs async
UV_THREADPOOL_SIZE=8 node 6-event-loop.mjs async
```

<details><summary>Kết quả mong đợi</summary>

Trên một laptop:

| Lần chạy | Tổng thời gian | Lag tệ nhất |
|---|---|---|
| `sync` | ~460 ms | ~425 ms (timer không có cơ hội chạy) |
| `async` (mặc định 4 thread) | ~150 ms | ~1 ms |
| `async`, pool size 1 | ~460 ms | ~2 ms |
| `async`, pool size 8 | ~100 ms | ~2 ms |

- `scryptSync` làm đứng cả process. Mọi request, timer và health check khác đều phải chờ (xem [Event Loop](../../runtime/event-loop/vi.md)).
- Bản async giữ cho event loop rảnh. Throughput bị giới hạn bởi kích thước **libuv thread pool**, nên traffic login lớn là bài toán capacity (mục 7).
- Pool size 1 có tổng thời gian chậm ngang bản sync nhưng vẫn không block event loop. "Không block" và "nhanh" là hai chuyện khác nhau.

</details>

### Bài 7 — Nâng cao: giới hạn 72 byte của bcrypt và `timingSafeEqual` (khó)

`7-bcrypt-72.mjs`:

```js
import bcrypt from "bcryptjs";

const base = "a".repeat(72);
const hash = await bcrypt.hash(base + "-my-real-secret-suffix", 10);
console.log("verify with a different tail:", await bcrypt.compare(base + "-totally-different", hash));
console.log("verify with only 72 bytes   :", await bcrypt.compare(base, hash));

// Multi-byte UTF-8: count bytes, not characters
const vi = "mật khẩu của tôi là một câu tiếng Việt khá dài nhưng vẫn dễ nhớ";
console.log("chars:", vi.length, "bytes:", Buffer.byteLength(vi, "utf8"), "truncates?", bcrypt.truncates(vi));
```

Sau đó mở REPL và thử `crypto.timingSafeEqual` với các buffer giống nhau,
khác nhau, và khác độ dài.

1. Vì sao hai lần `compare` trả về kết quả như vậy?
2. Làm lại thí nghiệm với `argon2.hash` / `argon2.verify`. Có gì thay đổi?
3. Chuyện gì xảy ra khi truyền vào `timingSafeEqual` hai buffer khác độ dài, và điều đó có ý nghĩa gì với hàm `verify()` tự viết ở mục 6.2?
4. Nếu buộc phải dùng bcrypt, bạn bảo vệ password dài thế nào?

<details><summary>Kết quả mong đợi</summary>

1. Cả hai đều in `true`. bcrypt chỉ dùng 72 byte đầu, nên mọi thứ sau `"a".repeat(72)` bị bỏ qua. Câu tiếng Việt có 63 ký tự nhưng tới **87 byte** UTF-8, nên `truncates()` là `true` dù nhìn qua có vẻ ngắn hơn 72.
2. Với argon2, verify với phần đuôi khác trả về `false`. Nó dùng toàn bộ input.
3. Giống nhau → `true`, khác nhau → `false`, khác độ dài → **throw** `RangeError` (`ERR_CRYPTO_TIMING_SAFE_EQUAL_LENGTH`). Ở mục 6.2, độ dài lấy từ hash đã lưu (`expected.length`) nên luôn khớp. Nếu so sánh giá trị do user gửi lên (vd API token), hãy kiểm tra độ dài trước hoặc so sánh hai digest có độ dài cố định.
4. Tốt nhất: chuyển sang argon2id (kèm rehash on login); hoặc từ chối password mà `bcrypt.truncates()` trả về true. Pre-hash trước khi đưa vào bcrypt là có thể nhưng có những cạm bẫy đã biết (xem OWASP cheat sheet), nên đừng tự chế.

</details>

### Tự kiểm tra hiểu biết

1. Salt là công khai và nằm ngay cạnh hash. Vậy chính xác thì nó bảo vệ chống lại cái gì?
2. Vì sao `sha256(token)` nhanh lại ổn với API key ngẫu nhiên 256-bit, nhưng không ổn với password?
3. Bạn nâng tham số Argon2 trong một lần deploy. Vì sao không thể viết migration script để rehash toàn bộ user ngay? Còn những tài khoản không bao giờ login lại thì sao?
4. Ở Bài 5, `DUMMY_HASH` được tạo bằng tham số *cũ*. Sau khi nâng `CURRENT_PARAMS`, độ chênh thời gian sẽ ra sao, và sửa thế nào?
5. Endpoint login của bạn giờ tốn khoảng 50 ms CPU mỗi request. Điều đó sinh ra rủi ro mới nào, và phòng thủ ra sao?
6. Khi nào bạn *không* chọn Argon2id?

<details><summary>Đáp án</summary>

1. Chống **tính trước và crack hàng loạt**: một rainbow table không còn dùng được cho mọi người, password giống nhau không còn trông giống nhau, và mỗi lần đoán chỉ thử được cho một user. Nó không làm chậm từng lần đoán. Đó là việc của work factor.
2. Key ngẫu nhiên 256-bit không có dictionary, không có pattern của con người, nên dù đoán hàng tỷ lần mỗi giây cũng không bao giờ tới gần. Password thì entropy thấp và nằm trong wordlist, nên phải làm cho mỗi lần đoán thật đắt.
3. Bạn không có plaintext. Chỉ lần login thành công tiếp theo của user mới đưa nó cho bạn. Với tài khoản không hoạt động, hoặc wrap hash cũ (`argon2id(old_hash)`, mục 7), hoặc cho hết hạn và bắt reset password.
4. Request với user không tồn tại verify bằng tham số cũ rẻ hơn (~11 ms), trong khi user đã nâng cấp tốn nhiều hơn hẳn, nên lỗ hổng timing quay lại. Tính lại `DUMMY_HASH` mỗi khi đổi tham số (ví dụ tạo nó từ `CURRENT_PARAMS` lúc khởi động).
5. Cạn CPU: một loạt request `/login` dồn dập làm đầy thread pool và user thật bị timeout. Phòng thủ bằng rate limiting theo IP và theo tài khoản, giới hạn độ dài input, và capacity planning (hoặc tách riêng một auth service).
6. Khi bắt buộc tuân thủ FIPS-140 (dùng PBKDF2 với số iteration theo OWASP), khi nền tảng không có thư viện Argon2 được maintain (dùng scrypt, rồi tới bcrypt), hoặc khi bạn không nên tự lưu password và một identity provider có thể làm thay.

</details>

## Tài liệu tham khảo

- OWASP Password Storage Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
- RFC 9106 — Argon2: https://www.rfc-editor.org/rfc/rfc9106
- RFC 7914 — scrypt: https://www.rfc-editor.org/rfc/rfc7914
- RFC 8018 — PKCS #5 / PBKDF2: https://www.rfc-editor.org/rfc/rfc8018
- NIST SP 800-63B — Digital Identity Guidelines (authentication): https://pages.nist.gov/800-63-4/sp800-63b.html
- Node.js `crypto.scrypt`: https://nodejs.org/api/crypto.html#cryptoscryptpassword-salt-keylen-options-callback
- Package npm `argon2`: https://github.com/ranisalt/node-argon2
