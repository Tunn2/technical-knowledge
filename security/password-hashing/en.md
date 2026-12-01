# Password Hashing

> **One-line mental model:** Never store passwords, store a *slow, salted,
> one-way fingerprint* of them. At login you re-compute the fingerprint from
> what the user typed and compare. Because the hash is deliberately expensive
> to compute, an attacker who steals your database can only guess a handful
> of passwords per second per core instead of billions.

Related topics:
[Event Loop](../../runtime/event-loop/en.md) (hashing is CPU-heavy, so it runs on the libuv thread pool, and doing it synchronously blocks the loop) ·
[Database Indexes](../../database/indexes/en.md) (you look users up by an indexed `email`, never by hash) ·
Encryption vs hashing (`../encryption/`, planned) ·
JWT / sessions (`../authentication/`, planned) ·
Rate limiting (`../../backend/rate-limiting/`, planned)

---

## 1. What is it?

**Password hashing** means turning a password into a fixed-size value with
a **one-way function** and storing *that* value instead of the password.

```
"hunter2"  ──▶  argon2id(password, salt, cost)  ──▶  "$argon2id$v=19$m=19456,t=2,p=1$<salt>$<hash>"
```

- **One-way:** you can't get `"hunter2"` back from the stored string.
- **Deterministic (given the same salt and cost):** the same input always
  produces the same output, which is what makes verification possible.
- **Salted:** a random value is mixed in per user, so two users with the
  same password get different hashes.
- **Deliberately slow:** the function is *designed* to cost real CPU time
  and/or memory.

The algorithms built for this are called **password hashing functions** (or
key derivation functions, KDFs): **Argon2id**, **scrypt**, **bcrypt**, and
**PBKDF2**.

## 2. Why does it exist?

Because databases leak. SQL injection, a misconfigured backup bucket, a
stolen laptop with a prod dump, an insider. You should assume your `users`
table **will** be read by someone hostile at some point.

When that happens, how you stored passwords decides how bad the breach is:

| Storage                      | Attacker with the DB dump gets…                          |
| ---------------------------- | -------------------------------------------------------- |
| Plaintext                    | Every password, instantly                                |
| Encrypted (AES)              | Every password, as soon as they also find the key        |
| `sha256(password)`           | Most passwords within hours (GPUs do billions of guesses/s) |
| `sha256(salt + password)`    | Same speed per guess, but they have to crack each user separately |
| `argon2id` / `bcrypt`        | A few guesses per second per core, so only weak passwords fall |

And users **reuse passwords**. A leak from your app becomes access to their
email, bank, etc. Hashing well protects people beyond your own system.

## 3. What problem does it solve?

It solves this: *"How can I check that the user knows their password,
without being able to read the password myself?"*

Specifically, it defends against **offline brute-force / dictionary
attacks** after a data breach:

- **Online attack:** attacker hits `POST /login` repeatedly. You defend this
  with rate limiting, lockouts, CAPTCHA, and MFA. Hashing doesn't help much here.
- **Offline attack:** attacker has your DB and guesses on their own GPUs with
  no rate limit. **Hashing is the only defense here.**

## 4. How does it work?

### 4.1 Simple mental model

```
SIGNUP
  password ──┐
  random salt ──┼──▶ slow_hash() ──▶ store {salt, cost, hash}
  cost params ──┘

LOGIN
  typed password ──┐
  stored salt ─────┼──▶ slow_hash() ──▶ candidate
  stored cost ─────┘
  constant_time_equal(candidate, stored hash) ? ✅ : ❌
```

You never "decrypt." You **re-hash and compare**.

### 4.2 Why a normal hash (SHA-256) is wrong

SHA-256 is a *cryptographic* hash, but it's designed to be **fast**. That's
great for checksums and signatures and terrible for passwords.

```
Attacker's loop (offline):
for guess in wordlist + mutations:          # "password", "Password1!", "p@ssw0rd"...
    if sha256(guess) == stolen_hash: win
```

A modern GPU computes billions of SHA-256 hashes per second. A wordlist of
billions of leaked real-world passwords is freely available. Fast hash
means fast cracking.

### 4.3 Salt: kills precomputation and batch cracking

Without salt:
- `sha256("123456")` is the same for every user and every website, so attackers
  use **precomputed tables** (rainbow tables) and just look it up.
- If 10,000 users have the same hash, cracking it once cracks all 10,000.

With a **unique random salt per user** (typically 16 bytes from a CSPRNG):
- Precomputed tables are useless (they'd need a table per salt).
- The attacker must attack **each user separately**.

The salt is **not secret**. It's stored right next to the hash. Its job is
uniqueness, not secrecy.

### 4.4 Work factor: makes every guess expensive

Password hashing functions have a tunable **cost**:

| Algorithm  | Cost knobs                                    | What it makes expensive          |
| ---------- | --------------------------------------------- | -------------------------------- |
| PBKDF2     | iterations                                    | CPU                              |
| bcrypt     | cost (log2 of rounds, e.g. 12 → 2¹² rounds)    | CPU (and a little memory)        |
| scrypt     | N (CPU/memory), r (block size), p (parallelism) | CPU **and memory**               |
| Argon2id   | m (memory KiB), t (iterations), p (lanes)     | CPU **and memory**               |

**Why memory matters:** GPUs and ASICs have huge numbers of cores but little
memory per core. If each guess needs ~19–64 MiB of RAM, an attacker can't
run thousands of guesses in parallel cheaply. That's why **memory-hard**
functions (Argon2id, scrypt) are preferred.

The trade-off: your server also pays this cost on every login. You tune it
so a login takes on the order of tens to a few hundred milliseconds on your
hardware.

### 4.5 The stored string is self-describing

Modern libraries output a single string (PHC / modular crypt format) that
contains everything needed to verify:

```
bcrypt:
$2b$12$R9h/cIPz0gi.URNNX3kh2OPST9/PgBkqquzi.Ss7KIUgO2t0jWMUW
 │  │  └──── 22 chars salt ──────┘└──── 31 chars hash ─────┘
 │  └ cost = 12 (2^12 rounds)
 └ algorithm version

argon2id:
$argon2id$v=19$m=19456,t=2,p=1$<base64 salt>$<base64 hash>
           │    └ params ─────┘
           └ version
```

So you store **one column** (`password_hash TEXT`). No separate salt column.
And because params are inside the string, you can **raise the cost later**
and still verify old hashes.

### 4.6 Specification and recommended parameters

- **Argon2** won the Password Hashing Competition (2015) and is specified in
  **RFC 9106**. Argon2id is the hybrid variant that resists both side-channel
  and GPU attacks.
- **OWASP Password Storage Cheat Sheet** (current recommendations, in order
  of preference):
  - **Argon2id**: minimum `m=19 MiB (19456 KiB), t=2, p=1`
  - **scrypt**: minimum `N=2^17, r=8, p=1`
  - **bcrypt**: work factor ≥ 10 (only for legacy systems), and mind the 72-byte limit
  - **PBKDF2-HMAC-SHA256**: 600,000 iterations (use when FIPS-140 compliance is required)

Check the current cheat sheet before choosing numbers. They rise as
hardware gets faster.

## 5. Core concepts

| Concept                 | Meaning                                                                 |
| ----------------------- | ----------------------------------------------------------------------- |
| **One-way function**    | Easy to compute forward, infeasible to invert                          |
| **Salt**                | Random per-password value stored with the hash; makes hashes unique   |
| **Pepper**              | Optional *secret* value (stored outside the DB, e.g. in a KMS/secret manager) mixed in; a DB-only leak isn't enough to crack |
| **Work factor / cost**  | Tunable parameters that make each hash slow                           |
| **Memory-hard**         | Each hash needs lots of RAM, which defeats GPU/ASIC parallelism        |
| **Constant-time compare** | Comparison that takes the same time whether the first or last byte differs (prevents timing leaks) |
| **Rehash on login**     | When params get stronger, re-hash the user's password at their next successful login |
| **Credential stuffing** | Attacker tries email/password pairs leaked from *other* sites; hashing doesn't stop this, MFA and breach checks do |

## 6. Practical examples

### 6.1 Node.js with Argon2id (`argon2` npm package)

```ts
import argon2 from "argon2";

// Signup
export async function hashPassword(plain: string): Promise<string> {
  return argon2.hash(plain, {
    type: argon2.argon2id,
    memoryCost: 19456, // KiB = 19 MiB
    timeCost: 2,
    parallelism: 1,
  }); // salt is generated for you; result is a self-describing string
}

// Login
export async function verifyPassword(stored: string, plain: string) {
  return argon2.verify(stored, plain); // re-hashes with params from `stored`, compares safely
}
```

### 6.2 Node.js with built-in `crypto.scrypt` (no dependency)

```ts
import { scrypt, randomBytes, timingSafeEqual } from "node:crypto";
import { promisify } from "node:util";

const scryptAsync = promisify(scrypt) as (
  pw: string, salt: Buffer, len: number, opts: object
) => Promise<Buffer>;

const PARAMS = { N: 2 ** 17, r: 8, p: 1, maxmem: 256 * 1024 * 1024 };
// N=2^17, r=8 needs ~128 MiB; default maxmem (32 MiB) would throw, so raise it.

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
  return timingSafeEqual(actual, expected); // NOT actual.equals(expected)
}
```

Hand-rolling the format is error-prone. Prefer a library that emits the PHC
string unless you have a reason not to.

### 6.3 Login flow (with the details juniors miss)

```ts
// A precomputed hash of a random string, so "user not found" costs the same time as "wrong password"
const DUMMY_HASH = await argon2.hash(randomBytes(16).toString("hex"));

app.post("/login", rateLimit({ perIp: 10, perAccount: 5 }), async (req, res) => {
  const { email, password } = req.body;
  const user = await db.users.findByEmail(email.toLowerCase()); // indexed lookup

  // 1. Always run a hash, even if the user doesn't exist (avoid timing-based user enumeration)
  const ok = await argon2.verify(user?.password_hash ?? DUMMY_HASH, password);

  if (!user || !ok) {
    // 2. Same generic message for both cases
    return res.status(401).json({ error: "Invalid email or password" });
  }

  // 3. Upgrade old hashes transparently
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
  email         TEXT NOT NULL UNIQUE,     -- lookup key (index)
  password_hash TEXT NOT NULL             -- full "$argon2id$..." string; no separate salt column
);
```

## 7. Real-world backend usage

- **Signup / login / password reset:** hash on create and on change; verify on login.
- **Migrating legacy hashes:** if you inherited `md5(password)`, you can't
  re-hash without the plaintext. Two options:
  1. **Wrap:** store `argon2id(md5_hash)` for everyone immediately, then
     switch to plain `argon2id(password)` at each user's next login.
  2. **Upgrade on login only:** re-hash when they log in and force resets for dormant accounts.
- **Breached-password checks:** at signup, check the password against a known
  breach corpus (e.g. Have I Been Pwned's k-anonymity range API) and reject it.
  NIST SP 800-63B recommends this.
- **Capacity planning:** a 50 ms hash means one core does ~20 logins/s. A login storm
  (or an attacker spamming `/login`) is a **CPU DoS** vector, so rate limiting is mandatory.
- **Node.js specifics:** `argon2`, `bcrypt`, and `crypto.scrypt` (async) run on the
  **libuv thread pool** (default 4 threads). Never use `hashSync` / `scryptSync` in a
  request handler, because that blocks the [event loop](../../runtime/event-loop/en.md). Under heavy
  login load, consider `UV_THREADPOOL_SIZE` or a dedicated auth service.
- **Don't roll your own auth if you don't have to:** identity providers
  (Auth0, Cognito, Keycloak, etc.) do all of this for you.

## 8. Comparison with related concepts

| Concept                    | Reversible? | Speed      | Use for                                        |
| -------------------------- | ----------- | ---------- | ---------------------------------------------- |
| **Password hashing** (Argon2id, bcrypt) | No | Slow on purpose | Storing passwords                     |
| **Cryptographic hash** (SHA-256)        | No | Fast       | Checksums, signatures, content addressing      |
| **HMAC** (HMAC-SHA256)                  | No | Fast       | Message authenticity with a shared secret (webhooks, JWT HS256) |
| **Encryption** (AES-GCM)                | Yes, with key | Fast | Data you need to read back (API tokens to third parties, PII) |
| **Encoding** (Base64)                   | Yes, trivially | Fast | Representation only; **zero security**    |

**Argon2id vs bcrypt vs scrypt vs PBKDF2:**

| | Argon2id | scrypt | bcrypt | PBKDF2 |
|---|---|---|---|---|
| Memory-hard | ✅ | ✅ | ❌ (4 KiB) | ❌ |
| Max input | very large | very large | **72 bytes** (truncates) | very large |
| Standard | RFC 9106 | RFC 7914 | de facto (1999) | RFC 8018, FIPS-approved |
| Pick when | default choice | Argon2 unavailable | legacy systems | FIPS compliance required |

**API keys / random tokens are different:** a 256-bit random token has no
dictionary to guess from, so a fast `sha256(token)` is fine for storing it.
Slow hashing exists because *human-chosen* passwords are low-entropy.

## 9. Common misconceptions

- **"I'll encrypt passwords so I can show them to support staff."** If you can
  decrypt them, so can the attacker who finds the key. No system should ever
  be able to tell anyone a user's password.
- **"SHA-256 with a salt is secure."** Salt stops rainbow tables but each guess is
  still nanoseconds. Speed is the problem.
- **"The salt must be kept secret."** No. It's stored with the hash. A *pepper* is the secret one.
- **"More hashing rounds of SHA-256 in a loop I wrote is fine."** That's a homemade
  PBKDF2 with none of its review. Use a vetted library.
- **"`hash === storedHash` is fine."** String compare can short-circuit at the first
  differing byte. Use the library's `verify()` or `crypto.timingSafeEqual`.
  (Library `verify()` functions handle this for you.)
- **"bcrypt handles any length password."** It silently ignores bytes after the 72nd.
  Long passphrases (or multi-byte UTF-8 text) can collide in their tail.
- **"Hashing protects against credential stuffing."** It doesn't. The attacker
  already has the real password from another site. MFA, breach-password
  checks, and rate limiting do.
- **"Force users to change passwords every 90 days."** NIST SP 800-63B advises
  *against* periodic forced rotation without evidence of compromise.

## 10. Backend perspective

Checklist when you own a login endpoint:

1. **Algorithm:** Argon2id via a maintained library (fallback: scrypt → bcrypt → PBKDF2).
2. **Params:** at least the OWASP minimums; benchmark on prod hardware.
3. **Storage:** one `TEXT` column with the full self-describing string.
4. **Verify:** library `verify()` (constant-time), never `===`.
5. **Async only:** never block the event loop / request thread.
6. **Rehash on login** when params change.
7. **Uniform failures:** same error message and similar timing for "no such user" and "wrong password".
8. **Rate limit** per IP and per account; add MFA for anything that matters.
9. **Never log** request bodies of `/login`, `/signup`, `/reset-password`.
10. **Input limits:** cap password length (e.g. 64–128+ chars allowed, but reject
    megabyte-sized inputs that would be expensive to hash); normalize Unicode consistently.

## 11. Summary / mental model

```
            fast hash (SHA-256)          slow salted hash (Argon2id)
attacker:   billions of guesses/s   vs   a few guesses/s per core
            crack all users at once      crack one user at a time
```

- **WHAT:** a slow, salted, one-way transform of a password.
- **WHY:** your DB will leak someday; users reuse passwords.
- **HOW:** random salt per user + tunable CPU/memory cost; store one
  self-describing string; verify by re-hashing and comparing in constant time.
- **WHEN:** any time you store a human-chosen secret.
- **WHEN NOT:** high-entropy random tokens (fast SHA-256 is fine), or data you
  need to read back (use encryption).
- **RELATES TO:** encryption (reversible, different job), HMAC (keyed fast hash),
  rate limiting & MFA (online-attack defense), the event loop (CPU-heavy work
  goes on the thread pool).

## 12. Practice assignment

Goal: see with your own eyes why fast unsalted hashes fail, what salt and
cost actually buy you, then build a login flow that doesn't leak, doesn't
block the event loop, and upgrades old hashes. Time: ~1–2 hours.

Everything runs locally with Node.js. The wordlists are tiny and made up.
Timings below were measured on one laptop (Node 22, `argon2` 0.45, `bcryptjs` 3.0).
Yours will differ; look at the **ratios**, not the absolute numbers.

### Setup

```bash
mkdir pw-lab && cd pw-lab && npm init -y && npm i argon2 bcryptjs
```

`argon2` is a native addon with prebuilt binaries; `bcryptjs` is pure JS
with the same 72-byte limit as native `bcrypt`. Use `.mjs` files (top-level `await`).

### Task 1 — Observe: unsalted SHA-256 falls to a lookup table (easy)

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

Before running: which rows will look identical, and which users get cracked?

<details><summary>Expected result</summary>

- Alice and Carol have the **same hash** (`8d969eef6ecad3c2…`). Anyone reading the dump knows they share a password without cracking anything.
- Alice, Bob and Carol are cracked with a single `Map.get` each. One table works for every user, and for every other site that used plain `sha256`.
- Dave survives only because his password isn't in the wordlist. That's the attacker's wordlist being small, not your storage being safe.

</details>

### Task 2 — Observe: salt stops the table, not the guessing (easy)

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

<details><summary>Expected result</summary>

- Alice and Carol now have **different** hashes, and the precomputed table misses (`false`).
- But the per-user attack still finds `123456` instantly. The salt is stored next to the hash, so the attacker just mixes it in. Salt forces "one user at a time", it doesn't make a guess expensive (section 4.3).
- Part B on one laptop: SHA-256 ~2 million guesses/s **in single-threaded JS** (a GPU does billions), argon2id at the OWASP minimum ~85/s, scrypt at `N=2^17` ~5/s. That gap of 4–6 orders of magnitude is the whole point of section 4.4.

</details>

### Task 3 — Observe: tune the cost (easy)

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

Predict: how does time grow with `t`, with `m`, and with bcrypt's `cost`?
Where are the parameters stored?

<details><summary>Expected result</summary>

- Argon2id grows roughly **linearly** with `t` and with `m` (one laptop: ~7 → 11 → 22 ms at 19 MiB, ~27 → 47 → 94 ms at 64 MiB).
- bcrypt **doubles** with each +1 of cost, because cost is log2 of the rounds (~58 → 107 → 218 → 400 ms).
- The params are inside the output (`$argon2id$v=19$m=19456,t=2,p=1$…`, `$2b$12$…`). That's what makes later upgrades possible (section 4.5).
- Pick the highest setting that keeps a login in the tens-to-hundreds of ms **on your production hardware**, not on your laptop.

</details>

### Task 4 — Break it: a login that leaks which emails exist (medium)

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

The error messages are identical. Is that enough?

<details><summary>Expected result</summary>

- Both responses are the same `401` body, but the timings aren't: ~11 ms for an existing email versus ~0 ms for an unknown one.
- An attacker can enumerate registered emails just by timing `/login`, and then target exactly those accounts with credential stuffing. Slow hashing made this leak *bigger*, because the gap is now the full cost of one hash.

</details>

### Task 5 — Fix it: signup / login / rehash with argon2id (medium)

Write `5-auth.mjs` with `signup(email, password)` and `login(email, password)` that:

1. hashes with argon2id at `m=19456, t=2, p=1`;
2. takes about the same time for "unknown user" and "wrong password";
3. after you change the params to `m=65536, t=3`, upgrades Alice's stored
   hash on her next **successful** login, and only once.

Print the stored string before and after, and time both failure cases the same way as Task 4.

<details><summary>Solution</summary>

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

What you should see:

- The stored string starts with `$argon2id$v=19$m=19456,t=2,p=1$`. There's no separate salt anywhere.
- Both failure cases take about the same time (~11 ms each on one laptop).
- After the bump, the first successful login prints `↻ rehashed`, and the stored string now starts with `$argon2id$v=19$m=65536,t=3,p=1$`. The second login doesn't rehash.

Notes:

- You can only rehash at login, because that's the only moment you have the plaintext.
- `needsRehash` compares against **its own defaults** (`t=3, m=65536, p=4` in `argon2` 0.45) if you don't pass options. Always pass your current params.
- `argon2.verify` does the constant-time comparison for you. Never compare two hash strings with `===`.

</details>

### Task 6 — Break & fix: hashing on the event loop (medium)

`6-event-loop.mjs` simulates 20 logins while a 10 ms "health check" timer runs:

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

Run:

```bash
node 6-event-loop.mjs sync
node 6-event-loop.mjs async
UV_THREADPOOL_SIZE=1 node 6-event-loop.mjs async
UV_THREADPOOL_SIZE=8 node 6-event-loop.mjs async
```

<details><summary>Expected result</summary>

One laptop:

| Run | Total | Worst lag |
|---|---|---|
| `sync` | ~460 ms | ~425 ms (the timer never got to run) |
| `async` (default 4 threads) | ~150 ms | ~1 ms |
| `async`, pool size 1 | ~460 ms | ~2 ms |
| `async`, pool size 8 | ~100 ms | ~2 ms |

- `scryptSync` freezes the whole process. Every other request, timer and health check waits (see [Event Loop](../../runtime/event-loop/en.md)).
- The async version keeps the loop free. Throughput is limited by the **libuv thread pool** size, which is why heavy login traffic is a capacity problem (section 7).
- Pool size 1 is as slow as sync in total but still doesn't block the loop. "Not blocking" and "fast" are different things.

</details>

### Task 7 — Stretch: bcrypt's 72 bytes and `timingSafeEqual` (hard)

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

Then, in a REPL, try `crypto.timingSafeEqual` on equal, different, and
different-length buffers.

1. Why do both `compare` calls return what they return?
2. Do the same experiment with `argon2.hash` / `argon2.verify`. What changes?
3. What happens when you pass `timingSafeEqual` buffers of different lengths, and what does that mean for the hand-written `verify()` in section 6.2?
4. If you're stuck with bcrypt, how do you protect long passwords?

<details><summary>Expected result</summary>

1. Both print `true`. bcrypt only uses the first 72 bytes, so everything after `"a".repeat(72)` is ignored. The Vietnamese sentence is 63 characters but **87 bytes** in UTF-8, so `truncates()` is `true` even though it "looks" shorter than 72.
2. With argon2 the different-tail verify returns `false`. It uses the whole input.
3. Equal → `true`, different → `false`, different lengths → it **throws** `RangeError` (`ERR_CRYPTO_TIMING_SAFE_EQUAL_LENGTH`). In section 6.2 the length comes from the stored hash (`expected.length`), so lengths always match. If you compare user-supplied values (e.g. an API token), check the length first or compare fixed-length digests.
4. Best: move to argon2id (with rehash on login); or reject passwords where `bcrypt.truncates()` is true. Pre-hashing before bcrypt is possible but has known pitfalls (see the OWASP cheat sheet), so don't improvise it.

</details>

### Check your understanding

1. Salt is public and stored right next to the hash. Then what exactly does it protect against?
2. Why is a fast `sha256(token)` fine for a 256-bit random API key, but not for a password?
3. You bump Argon2 params in a deploy. Why can't you rehash every user right away with a migration script? What do you do about accounts that never log in again?
4. In Task 5, `DUMMY_HASH` was created with the *old* params. What happens to the timing difference after you bump `CURRENT_PARAMS`, and how would you fix it?
5. Your login endpoint now takes ~50 ms of CPU per request. What new risk did that create, and what's the defense?
6. When would you *not* pick Argon2id?

<details><summary>Answers</summary>

1. Against **precomputation and batch cracking**: one rainbow table no longer works for everyone, identical passwords no longer look identical, and each guess only tests one user. It does nothing to slow a single guess. That's the work factor's job.
2. A random 256-bit key has no dictionary and no human patterns, so even billions of guesses per second never get close. Passwords are low-entropy and appear in wordlists, so each guess has to be made expensive.
3. You don't have the plaintext. Only the user's next successful login gives it to you. For dormant accounts, either wrap the old hash (`argon2id(old_hash)`, section 7) or expire them and force a reset.
4. Unknown-user requests verify against the cheaper old params (~11 ms) while upgraded users cost noticeably more, so the timing leak returns. Recompute `DUMMY_HASH` whenever the params change (for example, derive it from `CURRENT_PARAMS` at startup).
5. CPU exhaustion: a flood of `/login` requests saturates the thread pool and real users time out. Defend with rate limiting per IP and per account, input length limits, and capacity planning (or a separate auth service).
6. When you must be FIPS-140 compliant (use PBKDF2 with OWASP's iteration count), when the platform has no maintained Argon2 library (use scrypt, then bcrypt), or when you shouldn't be storing passwords at all and an identity provider can do it for you.

</details>

## References

- OWASP Password Storage Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
- RFC 9106 — Argon2: https://www.rfc-editor.org/rfc/rfc9106
- RFC 7914 — scrypt: https://www.rfc-editor.org/rfc/rfc7914
- RFC 8018 — PKCS #5 / PBKDF2: https://www.rfc-editor.org/rfc/rfc8018
- NIST SP 800-63B — Digital Identity Guidelines (authentication): https://pages.nist.gov/800-63-4/sp800-63b.html
- Node.js `crypto.scrypt`: https://nodejs.org/api/crypto.html#cryptoscryptpassword-salt-keylen-options-callback
- `argon2` npm package: https://github.com/ranisalt/node-argon2
