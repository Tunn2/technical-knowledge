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

## Tài liệu tham khảo

- OWASP Password Storage Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
- RFC 9106 — Argon2: https://www.rfc-editor.org/rfc/rfc9106
- RFC 7914 — scrypt: https://www.rfc-editor.org/rfc/rfc7914
- RFC 8018 — PKCS #5 / PBKDF2: https://www.rfc-editor.org/rfc/rfc8018
- NIST SP 800-63B — Digital Identity Guidelines (authentication): https://pages.nist.gov/800-63-4/sp800-63b.html
- Node.js `crypto.scrypt`: https://nodejs.org/api/crypto.html#cryptoscryptpassword-salt-keylen-options-callback
- Package npm `argon2`: https://github.com/ranisalt/node-argon2
