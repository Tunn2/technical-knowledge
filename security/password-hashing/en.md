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

## References

- OWASP Password Storage Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
- RFC 9106 — Argon2: https://www.rfc-editor.org/rfc/rfc9106
- RFC 7914 — scrypt: https://www.rfc-editor.org/rfc/rfc7914
- RFC 8018 — PKCS #5 / PBKDF2: https://www.rfc-editor.org/rfc/rfc8018
- NIST SP 800-63B — Digital Identity Guidelines (authentication): https://pages.nist.gov/800-63-4/sp800-63b.html
- Node.js `crypto.scrypt`: https://nodejs.org/api/crypto.html#cryptoscryptpassword-salt-keylen-options-callback
- `argon2` npm package: https://github.com/ranisalt/node-argon2
