# GraphQL

> **One-line mental model:** GraphQL puts a typed graph (the *schema*) in front
> of your backend; the client sends a query shaped like the JSON it wants, and
> the server walks that shape field by field, calling a *resolver* for each
> field, and returns exactly that shape.

Related topics:
[gRPC](../../networking/grpc/en.md) ·
REST (`../rest/`, planned) · HTTP (`../../networking/http/`, planned) ·
Serialization (`../serialization/`, planned) ·
N+1 query problem (`../../database/n-plus-one/`, planned) ·
WebSockets (`../../networking/websockets/`, planned)

---

## 1. What is it?

GraphQL is a **query language for APIs** plus a **specification for how a
server executes those queries** against a typed schema.

It was built at Facebook in 2012 for the mobile News Feed, open-sourced in
2015, and has been governed by the GraphQL Foundation (Linux Foundation) since
2018. The spec lives at https://spec.graphql.org.

It is really three things:

| Piece              | What it is                                                        |
|--------------------|-------------------------------------------------------------------|
| Type system (SDL)  | A schema language describing types, fields, arguments, relations  |
| Query language     | `query`, `mutation`, `subscription` documents written by clients  |
| Execution semantics| Rules for parsing, validating, and executing a document → result  |

What GraphQL is **not**:

- Not a database or a database query language (it has nothing to do with
  SQL or graph databases like Neo4j).
- Not a transport. The spec doesn't mention HTTP at all; HTTP usage is
  defined by a separate *GraphQL over HTTP* spec (still a draft).
- Not a server product. Apollo Server, GraphQL Yoga, Mercurius, graphql-java,
  gqlgen, Hot Chocolate, etc. are *implementations*.

## 2. Why does it exist?

Facebook's mobile apps were consuming REST-like endpoints designed around
server resources. A single screen (a feed story: author, photo, comments,
like counts, friends who liked it) needed:

- **many round trips** (`/posts/1`, `/users/7`, `/posts/1/comments`, ...), each
  costly on a 2012 mobile network, and
- **payloads with far more fields than the screen needed**, and
- **constant backend changes** whenever a screen needed a new shape
  (new endpoint, `?include=` flags, `/v2/` versions).

The idea: let the **client describe the data it needs**, in one request, against
a **single typed model** of everything the backend can provide.

## 3. What problem does it solve?

| Problem with fixed endpoints          | How GraphQL addresses it                               |
|---------------------------------------|--------------------------------------------------------|
| Over-fetching (too many fields)       | Client selects exactly the fields it wants             |
| Under-fetching (N round trips)        | Nested selections traverse relations in one request    |
| Endpoint explosion per screen/client  | One endpoint; each client writes its own query         |
| Weak/implicit contracts               | Mandatory, typed, introspectable schema                |
| Versioning (`/v1`, `/v2`)             | Additive evolution + `@deprecated` on fields           |
| Documentation drift                   | Schema *is* the documentation (introspection, tooling) |

The trade-off: complexity moves from "many endpoints" to **the server's
execution engine** — performance (N+1), caching, security (expensive queries),
and authorization now have to be handled per field.

## 4. How does it work?

### 4.1 Simple mental model

Think of your whole backend as a **graph of objects**:

```
        Query (entry point)
          │
          ├── user(id) ─────► User
          │                     ├── name
          │                     ├── email
          │                     └── posts(first) ──► [Post]
          │                                            ├── title
          │                                            └── comments ──► [Comment]
          │                                                               └── author ──► User
          └── post(id) ─────► Post
```

A query is a **path through that graph**, written in the shape of the answer:

```graphql
query {
  user(id: "7") {
    name
    posts(first: 2) {
      title
    }
  }
}
```

```json
{
  "data": {
    "user": {
      "name": "Alice",
      "posts": [
        { "title": "Hello GraphQL" },
        { "title": "N+1 in practice" }
      ]
    }
  }
}
```

The response mirrors the query. No more, no less.

### 4.2 Actual mechanism — step by step

The spec defines what happens to a request in three phases:

```
Client                                  GraphQL server
  │  POST /graphql                         │
  │  { query, variables, operationName }   │
  │───────────────────────────────────────►│
  │                                        │ 1. PARSE     text → AST (Document)
  │                                        │ 2. VALIDATE  AST vs schema
  │                                        │      - fields exist on types?
  │                                        │      - args & variables correctly typed?
  │                                        │      - fragments valid, no cycles?
  │                                        │    (fail → errors, no execution)
  │                                        │ 3. EXECUTE
  │                                        │      - coerce variables
  │                                        │      - pick operation
  │                                        │      - resolve root fields
  │                                        │      - recursively resolve sub-selections
  │                                        │      - complete values (type checks, null rules)
  │  { data, errors? }                     │
  │◄───────────────────────────────────────│
```

**Execution is a tree walk.** For each field in a selection set, the engine
calls that field's **resolver**, gets a value, and:

- if the field type is a **scalar/enum** → serialize it, done (leaf);
- if it is an **object** → recurse into the sub-selection with this value as
  the new *parent*;
- if it is a **list** → do the above for each item.

Walking the example above:

```
resolve Query.user(parent=root, args={id:"7"})         → {id:7, name:"Alice"}
  resolve User.name(parent={id:7,...})                 → "Alice"
  resolve User.posts(parent={id:7,...}, {first:2})     → [post10, post11]
    resolve Post.title(parent=post10)                  → "Hello GraphQL"
    resolve Post.title(parent=post11)                  → "N+1 in practice"
```

Most leaf fields use a **default resolver**: return `parent[fieldName]`. You
write resolvers only where data actually has to be fetched or computed.

### 4.3 The resolver signature (graphql-js)

```js
fieldResolver(parent, args, context, info)
```

| Parameter | Meaning                                                            |
|-----------|--------------------------------------------------------------------|
| `parent`  | Value returned by the parent field's resolver (`root` at the top)  |
| `args`    | Coerced arguments for this field (`{ id: "7" }`)                    |
| `context` | Per-request object: auth user, DB handles, DataLoaders            |
| `info`    | AST of the field, path, schema, return type (advanced use)         |

Resolvers may return plain values **or Promises**; the engine awaits them.
Other languages have equivalents (e.g. `DataFetcher` in graphql-java, resolver
methods generated by gqlgen).

### 4.4 Ordering rules that matter

- **Query** root fields *may* be executed in parallel (the spec allows it; JS
  implementations start them concurrently).
- **Mutation** root fields are executed **serially**, in document order. This
  is why `mutation { a: createX, b: createY }` is safe to depend on ordering.
- Sub-fields of any operation may run in parallel.

### 4.5 Errors and null propagation

A GraphQL response is:

```json
{
  "data": { ... } | null,
  "errors": [
    {
      "message": "Not authorized",
      "locations": [{ "line": 3, "column": 5 }],
      "path": ["user", "email"],
      "extensions": { "code": "FORBIDDEN" }
    }
  ]
}
```

- **Partial success is normal.** If one field's resolver throws, that field
  becomes `null` and an entry is added to `errors`; the rest of `data` is still
  returned.
- **Non-null (`!`) propagation:** if a field of type `String!` resolves to
  `null` or throws, `null` is not allowed there, so the null **bubbles up to the
  nearest nullable parent**. If that reaches the root, `data` is `null`.

```
type User { name: String!  email: String }
query { user(id: "7") { name email } }

email throws          → { "data": { "user": { "name": "Alice", "email": null } }, "errors": [...] }
name throws (String!) → { "data": { "user": null }, "errors": [...] }   (bubbled to user)
```

Schema design consequence: be deliberate with `!`. Over-using non-null makes a
single failure wipe out large parts of the response.

### 4.6 On the wire (GraphQL over HTTP)

The core spec is transport-agnostic. The common convention (codified in the
draft *GraphQL over HTTP* spec) is:

```http
POST /graphql HTTP/1.1
Content-Type: application/json
Accept: application/graphql-response+json, application/json

{
  "query": "query GetUser($id: ID!) { user(id: $id) { name } }",
  "operationName": "GetUser",
  "variables": { "id": "7" }
}
```

```http
HTTP/1.1 200 OK
Content-Type: application/graphql-response+json

{ "data": { "user": { "name": "Alice" } } }
```

Notes:

- One endpoint (`/graphql`) for everything. The operation is in the body, not
  the URL/method.
- `GET /graphql?query=...&variables=...` is allowed for **queries only** (not
  mutations) — useful for HTTP caching.
- Status codes: with the legacy `application/json` response type, servers
  typically return `200` even when `errors` is present. With
  `application/graphql-response+json`, the draft spec uses `4xx` for requests
  that fail before execution (parse/validation errors) and `200` once execution
  starts, even with field errors. **Always check `errors` in the body.**
- Subscriptions usually run over WebSockets (the `graphql-transport-ws`
  subprotocol from the `graphql-ws` library) or Server-Sent Events.

## 5. Core concepts

### 5.1 Schema and SDL

```graphql
schema { query: Query  mutation: Mutation }   # optional if names are default

type Query {
  user(id: ID!): User
  posts(first: Int = 10, after: String): PostConnection!
}

type Mutation {
  createPost(input: CreatePostInput!): CreatePostPayload!
}

type User {
  id: ID!
  name: String!
  email: String            # nullable: may be hidden by auth
  posts(first: Int = 10): [Post!]!
}

type Post {
  id: ID!
  title: String!
  author: User!
  status: PostStatus!
}

enum PostStatus { DRAFT PUBLISHED }

input CreatePostInput {
  title: String!
  body: String!
}

type CreatePostPayload {
  post: Post
  errors: [UserError!]!
}

type UserError { field: [String!]  message: String! }
```

### 5.2 Type system

| Kind          | Example                         | Notes                                      |
|---------------|---------------------------------|--------------------------------------------|
| Scalar        | `Int String Float Boolean ID`   | Custom scalars: `DateTime`, `JSON`, ...    |
| Object        | `type User { ... }`             | Output only                                 |
| Input object  | `input CreatePostInput { ... }` | Input only (args); can't be used as output |
| Enum          | `enum PostStatus`               |                                             |
| Interface     | `interface Node { id: ID! }`    | Types `implements Node`                    |
| Union         | `union SearchResult = User \| Post` | No shared fields required              |
| List / NonNull| `[Post!]!`                      | Wrappers; see below                         |

Reading list/non-null wrappers:

```
[Post]     list may be null, items may be null
[Post!]    list may be null, items never null
[Post]!    list never null, items may be null
[Post!]!   list never null, items never null  (most common for lists)
```

### 5.3 Operations: query, mutation, subscription

- **query** — read. Should be side-effect free.
- **mutation** — write. Root fields run serially. Convention: return a payload
  object so the client can re-select updated data.
- **subscription** — long-lived; the server pushes a result each time an
  event fires. The spec requires a subscription operation to have exactly one
  root field.

### 5.4 Variables, aliases, fragments, directives

```graphql
query Profile($id: ID!, $withPosts: Boolean!) {
  me: user(id: $id) {                 # alias: rename result key
    ...UserBasics                     # fragment spread
    posts(first: 3) @include(if: $withPosts) {   # directive
      title
    }
  }
  admin: user(id: "1") { ...UserBasics }        # same field twice via alias
}

fragment UserBasics on User {
  id
  name
}

# inline fragment on a union/interface
query Search { search(term: "gql") { __typename ... on User { name } ... on Post { title } } }
```

- **Variables** keep the query text static (cacheable, safe from string
  injection) and pass values separately.
- **Aliases** let you request the same field with different args.
- **Fragments** are reusable selections; client frameworks (Relay, Apollo)
  colocate them with UI components.
- **Directives** — built-in: `@include`, `@skip`, `@deprecated`,
  `@specifiedBy`; servers can define custom ones (e.g. `@auth`).

### 5.5 Introspection

The schema is queryable through GraphQL itself via `__schema`, `__type`, and
`__typename`:

```graphql
{ __type(name: "User") { fields { name type { name kind } } } }
```

This powers GraphiQL, IDE autocomplete, and code generation
(e.g. GraphQL Code Generator produces TypeScript types from the schema +
your queries).

### 5.6 Schema evolution

GraphQL favors **one evolving version** over `/v1` → `/v2`:

- Adding types/fields/optional args is safe — old queries don't ask for them.
- Removing or renaming a field, or adding a new *required* argument/input
  field, is breaking.
- Mark fields `@deprecated(reason: "Use fullName")`, monitor usage (field-level
  metrics), remove when traffic is zero.
- Changing an output field from `String` → `String!` is safe for clients;
  `String!` → `String` can break clients that assumed non-null.

### 5.7 Pagination (Relay connection convention)

Not in the core spec, but a widely-used convention (Relay Cursor Connections
spec):

```graphql
type PostConnection {
  edges: [PostEdge!]!
  pageInfo: PageInfo!
}
type PostEdge { node: Post!  cursor: String! }
type PageInfo { hasNextPage: Boolean!  endCursor: String }
```

```graphql
{ posts(first: 10, after: "Y3Vyc29yOjEw") { edges { node { title } } pageInfo { hasNextPage endCursor } } }
```

Cursor-based pagination maps naturally to keyset pagination in SQL
(`WHERE id > $cursor ORDER BY id LIMIT 10`).

## 6. Practical example (Node.js)

### 6.1 Minimal server with Apollo Server

```js
// npm i @apollo/server graphql
import { ApolloServer } from '@apollo/server';
import { startStandaloneServer } from '@apollo/server/standalone';

const typeDefs = `#graphql
  type Query {
    user(id: ID!): User
  }
  type User {
    id: ID!
    name: String!
    posts: [Post!]!
  }
  type Post {
    id: ID!
    title: String!
  }
`;

const users = [{ id: '7', name: 'Alice' }];
const posts = [
  { id: '10', title: 'Hello GraphQL', authorId: '7' },
  { id: '11', title: 'N+1 in practice', authorId: '7' },
];

const resolvers = {
  Query: {
    user: (_parent, { id }) => users.find(u => u.id === id),
  },
  User: {
    // User.id and User.name use the default resolver (parent.id, parent.name)
    posts: (user) => posts.filter(p => p.authorId === user.id),
  },
};

const server = new ApolloServer({ typeDefs, resolvers });
const { url } = await startStandaloneServer(server, {
  context: async ({ req }) => ({ userId: req.headers['x-user-id'] }),
  listen: { port: 4000 },
});
console.log(`GraphQL at ${url}`);
```

```bash
curl -s http://localhost:4000/ \
  -H 'content-type: application/json' \
  -d '{"query":"{ user(id:\"7\") { name posts { title } } }"}'
# {"data":{"user":{"name":"Alice","posts":[{"title":"Hello GraphQL"},{"title":"N+1 in practice"}]}}}
```

### 6.2 The N+1 problem and DataLoader

```graphql
{ posts(first: 50) { title author { name } } }
```

Naive resolvers:

```js
Query: { posts: () => db.query('SELECT * FROM posts LIMIT 50') },       // 1 query
Post:  { author: (post) => db.query('SELECT * FROM users WHERE id=$1', [post.author_id]) } // 50 queries
```

That is **1 + 50 queries** — each `Post.author` resolver runs independently
and knows nothing about its siblings.

**DataLoader** fixes it by collecting all `.load(key)` calls made in the same
tick of the event loop and calling a batch function once:

```js
import DataLoader from 'dataloader';

// create per request (inside context) so the cache never leaks between users
function createLoaders(db) {
  return {
    userById: new DataLoader(async (ids) => {
      const rows = await db.query('SELECT * FROM users WHERE id = ANY($1)', [ids]);
      const map = new Map(rows.map(r => [r.id, r]));
      return ids.map(id => map.get(id) ?? null);   // same order & length as ids!
    }),
  };
}

const resolvers = {
  Post: {
    author: (post, _args, ctx) => ctx.loaders.userById.load(post.author_id),
  },
};
```

```
Without DataLoader            With DataLoader
SELECT posts        (1)       SELECT posts                          (1)
SELECT user id=1    (1)       SELECT users WHERE id = ANY([1,2,..]) (1)
SELECT user id=2    (1)
... ×50                       total: 2 queries
```

## 7. Real-world backend usage

### 7.1 Where GraphQL sits

```
 Web / iOS / Android
        │  one query per screen
        ▼
 ┌──────────────────────┐
 │  GraphQL server/BFF  │  schema, auth, DataLoaders, cost limits
 └──────────────────────┘
    │        │         │
    ▼        ▼         ▼
 Users svc  Orders svc  Search      ← REST / gRPC / DB behind it
 (gRPC)     (REST)      (Elastic)
```

The most common shape: GraphQL as an **aggregation layer / BFF** in front of
internal services (which often speak gRPC or REST). GitHub, Shopify, and many
others expose public GraphQL APIs.

### 7.2 Federation / composing multiple graphs

When many teams own parts of the graph, a **gateway/router** composes several
subgraph schemas into one supergraph (Apollo Federation, GraphQL Mesh, schema
stitching). Example: the Users team owns `User`, the Orders team adds
`User.orders` in its own subgraph; the router plans and splits the query.

### 7.3 Production concerns

- **Query cost limits:** a client can write
  `{ users(first:1000) { friends(first:1000) { friends(first:1000) { name } } } }`.
  Defend with max depth, complexity/cost analysis (weight per field ×
  pagination args), timeouts, and rate limiting by cost, not by request.
- **Persisted queries / allow-listing:** clients send a hash (or ID) of a
  pre-registered query instead of the text. Smaller requests, enables GET +
  CDN caching, and (with strict allow-listing) blocks arbitrary queries.
  Apollo's *Automatic Persisted Queries* uses a SHA-256 hash.
- **Caching:** HTTP caching doesn't work well with `POST /graphql`. Options:
  GET + persisted queries at the CDN, response caching with cache hints,
  per-resolver caching, and **normalized client caches** (Apollo Client,
  Relay, urql) keyed by `__typename` + `id`.
- **Authorization per field/object**, not per endpoint — enforce it in the
  business layer called by resolvers so every path to the data is protected.
- **Observability:** "POST /graphql 200, 350ms" tells you nothing. Log/trace
  by `operationName` and per-resolver timings.
- **Introspection:** often disabled for private production APIs (reduces
  discovery), but it's not a security boundary — rely on auth and cost limits.
- **Batching attacks:** aliases and array-batched requests let a client run
  e.g. 1000 `login` mutations in one HTTP request; limit aliases/operations.

## 8. Comparison with related concepts

| Aspect             | GraphQL                         | REST + JSON                    | gRPC                          |
|--------------------|---------------------------------|--------------------------------|-------------------------------|
| Model              | Query a typed graph             | Resources (nouns) + HTTP verbs | Call methods                  |
| Who shapes response| Client                          | Server                         | Server (message type)         |
| Endpoints          | One (`/graphql`)                | Many URLs                      | One path per method           |
| Contract           | Schema, mandatory, introspectable| OpenAPI, optional             | `.proto`, mandatory           |
| Payload            | JSON (text)                     | JSON (text), anything          | Protobuf (binary)             |
| HTTP caching       | Hard (needs GET/persisted)      | Native (GET, ETag, CDN)        | Not usable                    |
| Errors             | `errors` array, often 200       | HTTP status codes              | `grpc-status` in trailers     |
| Real-time          | Subscriptions (WS/SSE)          | SSE / WebSockets (ad hoc)      | Built-in streaming            |
| Versioning         | Evolve + `@deprecated`          | Often `/v1`, `/v2`             | Package versions, field numbers |
| Best fit           | Many clients, varied data needs | Public/simple CRUD, cacheable  | Internal service-to-service   |

See also [gRPC](../../networking/grpc/en.md) — a very common pairing is
GraphQL at the edge and gRPC between internal services.

Other neighbors:

- **OData / JSON:API sparse fieldsets (`?fields=`)**: REST-side answers to
  over-fetching; less expressive but keep HTTP caching.
- **tRPC**: end-to-end TypeScript types without a schema language; only works
  when client and server share TypeScript code.
- **SQL**: GraphQL is not "SQL over HTTP" — there are no joins, filters, or
  aggregations unless *you* design fields/arguments for them.

## 9. Common misconceptions

- **"GraphQL is a database / graph database."** It's an API layer. Resolvers
  can hit Postgres, Redis, REST, gRPC, anything.
- **"GraphQL is faster than REST."** It can reduce round trips and bytes, but
  a naive server is often *slower* (N+1, no HTTP cache, parse/validate cost).
- **"GraphQL means the client can query anything."** It can only query what
  the schema exposes, with the arguments you define.
- **"HTTP 200 means success."** Check the `errors` array; partial data is normal.
- **"One endpoint means auth is simpler."** It's the opposite: auth must be
  enforced per field/object, since any query can reach any node.
- **"GraphQL needs HTTP / needs Apollo."** The spec is transport-agnostic and
  has many implementations; Apollo is one vendor.
- **"No versioning ever."** You still manage breaking changes — through
  deprecation and usage monitoring instead of URL versions.
- **"Mutations are special in the engine."** Mostly they're just fields on the
  `Mutation` type; the only execution difference is serial root fields.

## 10. Backend perspective

When to use GraphQL:

- Multiple clients (web, mobile, partners) with different data needs over the
  same domain.
- Screens that aggregate data from many services — GraphQL as a BFF/gateway.
- Rich, relational domain models where clients traverse relations.
- You want a strongly typed contract with great tooling and codegen.

When NOT to use it:

- Simple CRUD service with one client — REST is less machinery.
- Heavily cacheable public read APIs where CDN/HTTP caching is the main win.
- Internal service-to-service calls — gRPC fits better.
- File uploads/downloads and large binary streams (possible via extensions,
  but awkward).
- Teams not ready to own query cost control, DataLoaders, and field-level auth.

Checklist for a production GraphQL server:

1. Use DataLoader (or equivalent batching) for every relation; create loaders
   per request.
2. Enforce depth, complexity/cost, alias limits and timeouts.
3. Put authorization in the domain/service layer, not only in the gateway.
4. Design nullability deliberately; return domain errors in payload types
   (`CreatePostPayload.errors`) and unexpected ones in `errors[]` with
   `extensions.code`.
5. Use Relay-style cursor pagination; cap `first`/`last`.
6. Require `operationName`; trace and measure per operation and per resolver.
7. Use persisted queries for first-party clients.
8. Run schema checks (breaking-change detection) in CI.

## 11. Summary / mental model

```
Simple mental model   : the client sends the shape of the JSON it wants; the server fills it in.
Actual mechanism      : parse → validate against the schema → execute: walk the selection
                        tree, calling a resolver per field (parent, args, context, info),
                        completing values and propagating nulls; return { data, errors }.
Implementation detail : default resolvers, parallel query fields vs serial mutation fields,
                        DataLoader batching per tick, cost analysis, persisted queries,
                        normalized client caches, federation routers.
Specification         : GraphQL spec (spec.graphql.org) — type system, validation,
                        execution, response format; GraphQL over HTTP (draft);
                        Relay Cursor Connections (convention).
```

Remember these three sentences:

1. **The schema is the contract; the query is the shape of the answer.**
2. **Execution = a tree walk calling one resolver per field — which is exactly
   why N+1 and expensive queries happen.**
3. **Always read `errors`, batch with DataLoader, and limit query cost.**

## 12. Practice assignment

Goal: see the parse → validate → execute pipeline and partial errors with
your own eyes, reproduce the N+1 problem, fix it two ways, and break
DataLoader the way people usually do. Time: ~1–2 hours. No database needed:
a fake in-memory "DB" prints one `SQL:` line per call, so you can count the
queries.

### Setup

Needs Node.js 20+ (Apollo Server 5 requirement). Tested with
`@apollo/server` 5.x, `graphql` 16.x, `dataloader` 2.x.

```bash
mkdir gql-lab && cd gql-lab && npm init -y && npm pkg set type=module
npm i @apollo/server@5 graphql@16 dataloader@2
```

`server.js`:

```js
import { ApolloServer } from '@apollo/server';
import { startStandaloneServer } from '@apollo/server/standalone';
import DataLoader from 'dataloader';

const typeDefs = `#graphql
  type Query {
    user(id: ID!): User
    posts(first: Int = 10): [Post!]!
    wait(ms: Int!): Int!
  }
  type Mutation {
    renameUser(id: ID!, name: String!): User
    wait(ms: Int!): Int!
  }
  type User {
    id: ID!
    name: String!
    email: String
    posts: [Post!]!
  }
  type Post {
    id: ID!
    title: String!
    author: User!
  }
`;

// ---- fake database: 10 users, 100 posts ----
const users = Array.from({ length: 10 }, (_, i) => ({
  id: String(i + 1), name: `user${i + 1}`, email: `user${i + 1}@example.com`,
}));
const posts = Array.from({ length: 100 }, (_, i) => ({
  id: String(i + 1), title: `Post ${i + 1}`, authorId: String(10 - (i % 10)), // post 1 → user 10
}));

let dbQueries = 0;
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
const query = async (sql, rows) => {          // simulate one DB round trip
  dbQueries++; console.log(`  SQL: ${sql}`);
  await sleep(5); return rows;
};
const clone = (u) => (u ? { ...u } : null);   // a real DB returns fresh objects
const db = {
  posts: (n) => query(`SELECT * FROM posts LIMIT ${n}`, posts.slice(0, n)),
  userById: (id) => query(`SELECT * FROM users WHERE id = ${id}`,
    clone(users.find((u) => u.id === id))),
  postsByAuthor: (id) => query(`SELECT * FROM posts WHERE author_id = ${id}`,
    posts.filter((p) => p.authorId === id)),
  usersByIds: (ids) => query(`SELECT * FROM users WHERE id = ANY([${ids}])`,
    users.filter((u) => ids.includes(u.id)).map(clone)),  // table order, like SQL!
};

// ---- resolvers ----
const resolvers = {
  Query: {
    user: (_p, { id }) => db.userById(id),
    posts: (_p, { first }) => db.posts(first),
    wait: async (_p, { ms }) => { await sleep(ms); return ms; },
  },
  Mutation: {
    renameUser: (_p, { id, name }) => {
      const u = users.find((x) => x.id === id);
      if (u) u.name = name;
      return u ?? null;
    },
    wait: async (_p, { ms }) => { await sleep(ms); return ms; },
  },
  User: {
    posts: (user) => db.postsByAuthor(user.id),
  },
  Post: {
    author: (post) => db.userById(post.authorId), // ❌ one query per post
  },
};

// ---- print the number of DB queries per request ----
const countQueries = {
  async requestDidStart() {
    dbQueries = 0;
    return {
      async willSendResponse() { console.log(`-- ${dbQueries} DB queries`); },
    };
  },
};

const server = new ApolloServer({
  typeDefs,
  resolvers,
  plugins: [countQueries],
  includeStacktraceInErrorResponses: false, // keep curl output readable
});
const { url } = await startStandaloneServer(server, {
  context: async () => ({}),
  listen: { port: 4000 },
});
console.log(`GraphQL at ${url}`);
```

Run `node server.js` in one terminal (restart it after every code change).
In another terminal, define a helper:

```bash
gql() { curl -s -w '\nHTTP %{http_code}\n' http://localhost:4000/ -H 'content-type: application/json' -d "$1"; }
```

### Task 1 — Observe the pipeline (easy)

```bash
gql '{"query":"{ user(id:\"1\") { name } }"}'
gql '{"query":"{ user(id:\"1\") { name age } }"}'
gql '{"query":"{ user(id:\"1\") { name "}'
```

For each request: what HTTP status do you get, what is `extensions.code`,
and does the server terminal print any `SQL:` line? Map each one to the
phase in 4.2 where it stopped.

<details><summary>Expected result</summary>

- 1st: `{"data":{"user":{"name":"user1"}}}`, `HTTP 200`, one `SQL:` line. The response has exactly the shape of the query.
- 2nd: `Cannot query field "age" on type "User". Did you mean "name"?`, code `GRAPHQL_VALIDATION_FAILED`, `HTTP 400`, **`-- 0 DB queries`**. Validation failed, so no resolver ran.
- 3rd: `Syntax Error: Expected Name, found <EOF>.`, code `GRAPHQL_PARSE_FAILED`, `HTTP 400`, 0 DB queries. It never got past parsing.
- The 400s are Apollo Server's choice for errors that happen before execution. Other servers may answer 200 here (see 4.6).

</details>

### Task 2 — Observe partial errors and null propagation (easy)

Query used for all three steps: `gql '{"query":"{ user(id:\"1\") { name email } }"}'`

1. Add `email: () => { throw new Error('Not authorized'); }` to the `User` resolvers.
2. Remove it and make `name` throw `new Error('boom')` instead.
3. Keep step 2 and change the schema to `user(id: ID!): User!`.

Predict `data`, `errors[].path` and the HTTP status each time. Undo all of it afterwards.

<details><summary>Expected result</summary>

1. `"data":{"user":{"name":"user1","email":null}}` plus an error with `"path":["user","email"]`. `email` is nullable, so only that field becomes null.
2. `"data":{"user":null}`. `name` is `String!`, so the null bubbles up to the nearest nullable parent, `user`.
3. `"data":null`. Now `user` is non-null too, so the null reaches the root.
- All three return **`HTTP 200`**, which is why you must read `errors` (4.5, 9).

</details>

### Task 3 — Observe query vs mutation execution order (easy)

```bash
time gql '{"query":"{ a: wait(ms: 1000) b: wait(ms: 1000) }"}'
time gql '{"query":"mutation { a: wait(ms: 1000) b: wait(ms: 1000) }"}'
```

Same resolver, same aliases. How long does each take, and why?

<details><summary>Expected result</summary>

The query takes about **1 s**, the mutation about **2 s**. graphql-js starts query root fields concurrently, while mutation root fields run serially in document order (4.4). Aliases (5.4) are what let you call the same field twice.

</details>

### Task 4 — Break it: the N+1 problem (medium)

```bash
gql '{"query":"{ posts(first: 50) { title author { name } } }"}'
```

Count the `SQL:` lines. How many distinct authors are there? Why can't the
`Post.author` resolver just "notice" that its siblings need the same users?

<details><summary>Expected result</summary>

`-- 51 DB queries`: 1 for posts and 50 `SELECT * FROM users WHERE id = ...`, even though there are only **10** distinct authors. Each `Post.author` call only gets its own `parent` (one post). Execution is a tree walk, one resolver call per field per item (4.2), so no resolver sees the whole list.

</details>

### Task 5 — Fix it two ways (medium)

**5a. DataLoader.** Add a `createLoaders()` function, return
`{ loaders: createLoaders() }` from the `context` function, and change
`Post.author` to `(post, _args, ctx) => ctx.loaders.userById.load(post.authorId)`.
For the batch function, first write the "obvious" version:

```js
userById: new DataLoader((ids) => db.usersByIds(ids)),
```

Run the Task 4 query. Check the count **and** check who the author of
"Post 1" is (it should be `user10`). Then fix the batch function.

**5b. Eager loading.** Revert to the naive `Post.author`, and instead make
`Query.posts` fetch all the authors it needs with one `usersByIds` call and
attach `author` to each post. `Post.author` becomes
`(post) => post.author ?? db.userById(post.authorId)`.

Compare 5a and 5b using these three queries:
`{ posts(first: 50) { title author { name } } }`,
`{ posts(first: 50) { title } }` and
`{ user(id: "10") { posts { author { name } } } }`.

<details><summary>Solution</summary>

```js
// 5a
function createLoaders() {
  return {
    userById: new DataLoader(async (ids) => {
      const rows = await db.usersByIds(ids);
      const byId = new Map(rows.map((u) => [u.id, u]));
      return ids.map((id) => byId.get(id) ?? null);   // same length & order as ids
    }),
  };
}

// 5b
posts: async (_p, { first }) => {
  const rows = await db.posts(first);
  const authors = await db.usersByIds([...new Set(rows.map((p) => p.authorId))]);
  const byId = new Map(authors.map((u) => [u.id, u]));
  return rows.map((p) => ({ ...p, author: byId.get(p.authorId) }));
},
```

- The "obvious" batch function gives **2 queries but wrong data**: "Post 1" shows `user1`. The DB returns rows in table order (`1..10`), DataLoader asked for `[10,9,...,1]`, and DataLoader matches results to keys **by position**. No error, just silently wrong authors.
- 5a fixed: `-- 2 DB queries`, `ANY([10,9,8,7,6,5,4,3,2,1])`. The 50 loads are deduplicated to 10 keys and batched into one call.
- 5b: 2 queries for the first query too, but **2 queries for `{ posts { title } }`**, where it fetches authors nobody asked for, and **12 queries** for `user(id:"10") { posts { author } }`, because that path doesn't go through `Query.posts`, so it's still N+1.
- Takeaway: DataLoader fixes the problem at the **field** level, so every path to `Post.author` is batched. Eager loading only fixes one entry point. It's fine when one query shape dominates (often combined with `info` lookahead, so it only loads when the field is selected).

</details>

### Task 6 — Break it: a shared DataLoader (medium)

A teammate "optimizes" 5a: create the loaders once at module level
(`const sharedLoaders = createLoaders();`) and return `{ loaders: sharedLoaders }`
from `context`. Restart, then run:

```bash
gql '{"query":"{ posts(first: 1) { author { id name } } }"}'
gql '{"query":"mutation { renameUser(id:\"10\", name:\"Alice\") { name } }"}'
gql '{"query":"{ posts(first: 1) { author { id name } } }"}'
```

What name does the third request show, and how many queries does it make?
Undo the change and run the three requests again.

<details><summary>Expected result</summary>

- Shared loader: the third request still shows `"name":"user10"` and logs `-- 1 DB queries`, with no `users` query at all. DataLoader's cache is a memoization cache with no TTL. Nothing clears it unless you call `clear(key)` / `clearAll()`, so it serves the old row for the whole life of the process.
- Per-request loader: the third request shows `"Alice"` and runs 2 queries.
- It's worse with auth: if the batch function filters by the current user's permissions, a shared cache serves one user's data to another. That's why 6.2 creates loaders **per request**.

</details>

### Task 7 — Stretch: a missing row meets `!` (hard)

With the fixed 5a loader, add `posts[0].authorId = '99';` (a deleted user)
and run `{ posts(first: 3) { title author { name } } }`.

1. What happens to the other two posts? Why?
2. Which one schema change keeps the other posts visible?

<details><summary>Expected result</summary>

1. `"data":null` with `Cannot return null for non-nullable field Post.author.` at path `["posts",0,"author"]`. `author: User!` can't be null, so the null bubbles to the post. The post is a `Post!` item, so it bubbles to the list, and `posts: [Post!]!` is non-null, so it reaches the root. One bad row wipes out the whole response.
2. Make it `author: User` (nullable). Then post 1 gets `"author":null` and the other posts come back normally. This is the "be deliberate with `!`" advice from 4.5. (It works because the 5a batch function returns `null` for missing ids. Returning only the rows found would give DataLoader's "same length as the Array of keys" error instead.)

</details>

### Task 8 — Stretch: limit query depth (hard)

`User.posts` and `Post.author` form a cycle, so a client can nest them as
deep as it likes. Add this validation rule:

```js
import { GraphQLError } from 'graphql';

const depthLimit = (max) => (context) => {
  let depth = 0;
  return {
    Field: {
      enter(node) {
        depth++;
        if (depth > max) {
          context.reportError(new GraphQLError(`Query is too deep (max ${max})`, { nodes: [node] }));
        }
      },
      leave() { depth--; },
    },
  };
};
// new ApolloServer({ ..., validationRules: [depthLimit(4)] })
```

Try these:

```bash
gql '{"query":"{ posts(first: 2) { author { posts { author { posts { title } } } } } }"}'
gql '{"query":"{ posts(first: 2) { ...A } } fragment A on Post { author { posts { ...B } } } fragment B on Post { author { posts { title } } }"}'
```

Without the rule, the first query runs dozens of queries (`User.posts` is a
second, unbatched N+1). What happens with the rule? Why does the second
query get through? Does a depth limit alone protect you?

<details><summary>Expected result</summary>

- 1st: `HTTP 400`, `Query is too deep (max 4)`, code `GRAPHQL_VALIDATION_FAILED`, 0 DB queries. It's rejected in the validate phase, before any resolver runs.
- 2nd: it succeeds (24 DB queries with the 5a loader in place), even though it's just as deep. The visitor walks each fragment **definition** separately, so depth restarts at 0 inside `A` and `B`. A real rule has to follow fragment spreads, which is one reason to use a maintained library instead of writing your own.
- Depth isn't cost: `{ posts(first: 100000) { title } }` is only depth 2. You also need caps on `first`, cost analysis, alias limits and timeouts (7.3).

</details>

### Check your understanding

1. In Task 1 an unknown field cost 0 DB queries, but in Task 2 a throwing resolver still returned partial data. What's the difference between the two failures?
2. Why must a DataLoader batch function return an array with the same length and order as `keys`? What happens if it doesn't?
3. Give two reasons DataLoaders must be created per request.
4. Your dashboard shows 100% HTTP 200 for `POST /graphql`. Why doesn't that mean everything is fine, and what would you monitor instead?
5. Why does DataLoader only batch loads made "at the same time", and why does that fit how GraphQL executes a list?
6. Your service is only called by one other backend service, with three fixed request shapes. Would you use GraphQL? Why or why not?

<details><summary>Answers</summary>

1. An unknown field fails **validation**: the whole document is rejected before execution, so there is no `data` and no resolver runs. A throwing resolver is an **execution** error: only that field becomes null (propagating up to the nearest nullable parent), and every other field is still resolved.
2. DataLoader resolves the `i`-th key's promise with the `i`-th value. Wrong order silently gives callers the wrong data (Task 5). A different length makes every load in that batch reject. SQL `WHERE id = ANY(...)` guarantees neither order nor a row for missing ids, so always map the rows back onto `keys`.
3. (a) The cache is never cleared automatically, so a long-lived loader serves stale data after writes (Task 6). (b) Results often depend on who is asking (authorization), so a shared cache can leak one user's data to another. Per request, the cache lives only as long as one response.
4. GraphQL usually answers 200 even when `errors` is present or `data` is null (Task 2). Monitor the `errors` array (by `extensions.code` and `path`), latency and error rate per `operationName`, and resolver timings.
5. DataLoader collects the `load()` calls made in the same tick of the event loop (6.2) and then calls the batch function once. When the engine completes a list, it calls the child resolver for every item one after another without waiting in between, so all the `Post.author` loads for one list land in the same batch.
6. Probably not. With one known consumer and fixed shapes, GraphQL's flexibility buys nothing, and you still pay for the schema, N+1 handling and cost limits. gRPC or plain REST is simpler (section 10).

</details>

## References

- GraphQL specification: https://spec.graphql.org/
- Learn GraphQL (official): https://graphql.org/learn/
- Execution: https://graphql.org/learn/execution/
- GraphQL over HTTP (draft): https://graphql.github.io/graphql-over-http/draft/
- Relay Cursor Connections: https://relay.dev/graphql/connections.htm
- DataLoader: https://github.com/graphql/dataloader
- graphql-ws protocol: https://github.com/enisdenjo/graphql-ws/blob/master/PROTOCOL.md
- Security guidance: https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html
