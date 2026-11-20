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

## References

- GraphQL specification: https://spec.graphql.org/
- Learn GraphQL (official): https://graphql.org/learn/
- Execution: https://graphql.org/learn/execution/
- GraphQL over HTTP (draft): https://graphql.github.io/graphql-over-http/draft/
- Relay Cursor Connections: https://relay.dev/graphql/connections.htm
- DataLoader: https://github.com/graphql/dataloader
- graphql-ws protocol: https://github.com/enisdenjo/graphql-ws/blob/master/PROTOCOL.md
- Security guidance: https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html
