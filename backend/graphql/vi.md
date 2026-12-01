# GraphQL

> **Mental model một dòng:** GraphQL đặt một graph có kiểu (*schema*) trước
> backend của bạn; client gửi một query có hình dạng giống hệt JSON nó muốn
> nhận, server đi theo hình dạng đó từng field một, gọi *resolver* cho mỗi
> field, rồi trả về đúng hình dạng đó.

Chủ đề liên quan:
[gRPC](../../networking/grpc/vi.md) ·
REST (`../rest/`, sẽ viết) · HTTP (`../../networking/http/`, sẽ viết) ·
Serialization (`../serialization/`, sẽ viết) ·
N+1 query problem (`../../database/n-plus-one/`, sẽ viết) ·
WebSockets (`../../networking/websockets/`, sẽ viết)

---

## 1. GraphQL là gì?

GraphQL là một **query language cho API** cộng với một **specification quy
định server thực thi query đó như thế nào** dựa trên một schema có kiểu.

Facebook xây dựng nó năm 2012 cho News Feed trên mobile, open-source năm 2015,
và từ 2018 được quản lý bởi GraphQL Foundation (thuộc Linux Foundation).
Spec nằm ở https://spec.graphql.org.

Thực chất nó gồm ba phần:

| Thành phần          | Là gì                                                            |
|---------------------|------------------------------------------------------------------|
| Type system (SDL)   | Ngôn ngữ mô tả schema: type, field, argument, quan hệ            |
| Query language      | Document `query`, `mutation`, `subscription` do client viết      |
| Execution semantics | Quy tắc parse, validate, execute một document → kết quả          |

GraphQL **không phải** là:

- Database hay ngôn ngữ query database (không liên quan tới SQL hay graph
  database như Neo4j).
- Transport. Spec chính không nhắc gì tới HTTP; việc dùng qua HTTP được định
  nghĩa trong một spec riêng *GraphQL over HTTP* (vẫn đang là draft).
- Một sản phẩm server. Apollo Server, GraphQL Yoga, Mercurius, graphql-java,
  gqlgen, Hot Chocolate... đều chỉ là *implementation*.

## 2. Tại sao nó ra đời?

App mobile của Facebook khi đó gọi các endpoint kiểu REST được thiết kế theo
resource phía server. Một màn hình (một story trên feed: tác giả, ảnh, comment,
số like, bạn bè đã like) cần:

- **rất nhiều round trip** (`/posts/1`, `/users/7`, `/posts/1/comments`...),
  mỗi cái đều tốn kém trên mạng di động năm 2012;
- **payload chứa nhiều field hơn màn hình cần**;
- **backend phải sửa liên tục** mỗi khi màn hình cần dữ liệu có hình dạng mới
  (endpoint mới, cờ `?include=`, version `/v2/`).

Ý tưởng: để **client tự mô tả dữ liệu nó cần**, trong một request, dựa trên
**một model có kiểu duy nhất** của mọi thứ backend cung cấp.

## 3. Nó giải quyết vấn đề gì?

| Vấn đề của endpoint cố định            | GraphQL xử lý thế nào                                 |
|----------------------------------------|-------------------------------------------------------|
| Over-fetching (thừa field)             | Client chọn chính xác field cần                       |
| Under-fetching (N round trip)          | Selection lồng nhau đi qua quan hệ trong 1 request    |
| Bùng nổ endpoint theo màn hình/client  | Một endpoint; mỗi client tự viết query riêng          |
| Contract lỏng lẻo, ngầm định           | Schema bắt buộc, có kiểu, introspect được             |
| Versioning (`/v1`, `/v2`)              | Tiến hoá kiểu thêm vào + `@deprecated` trên field     |
| Tài liệu lệch với code                 | Schema *chính là* tài liệu (introspection, tooling)   |

Cái giá phải trả: độ phức tạp chuyển từ "nhiều endpoint" sang **execution
engine của server** — performance (N+1), caching, security (query quá nặng) và
authorization giờ phải xử lý ở mức từng field.

## 4. Nó hoạt động như thế nào?

### 4.1 Mental model đơn giản

Hãy hình dung toàn bộ backend là một **graph các object**:

```
        Query (điểm vào)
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

Một query là **một đường đi trong graph đó**, viết theo hình dạng của câu trả lời:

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

Response phản chiếu đúng query. Không thừa, không thiếu.

### 4.2 Cơ chế thực tế — từng bước

Spec chia việc xử lý một request thành ba giai đoạn:

```
Client                                  GraphQL server
  │  POST /graphql                         │
  │  { query, variables, operationName }   │
  │───────────────────────────────────────►│
  │                                        │ 1. PARSE     text → AST (Document)
  │                                        │ 2. VALIDATE  AST so với schema
  │                                        │      - field có tồn tại trên type?
  │                                        │      - arg & variable đúng kiểu?
  │                                        │      - fragment hợp lệ, không vòng lặp?
  │                                        │    (lỗi → trả errors, không execute)
  │                                        │ 3. EXECUTE
  │                                        │      - coerce variables
  │                                        │      - chọn operation
  │                                        │      - resolve các root field
  │                                        │      - resolve đệ quy sub-selection
  │                                        │      - complete value (check kiểu, quy tắc null)
  │  { data, errors? }                     │
  │◄───────────────────────────────────────│
```

**Execution là một phép duyệt cây.** Với mỗi field trong selection set, engine
gọi **resolver** của field đó, nhận về một giá trị, rồi:

- nếu type của field là **scalar/enum** → serialize, xong (lá);
- nếu là **object** → đi tiếp vào sub-selection, lấy giá trị này làm *parent* mới;
- nếu là **list** → làm như trên cho từng phần tử.

Duyệt ví dụ ở trên:

```
resolve Query.user(parent=root, args={id:"7"})         → {id:7, name:"Alice"}
  resolve User.name(parent={id:7,...})                 → "Alice"
  resolve User.posts(parent={id:7,...}, {first:2})     → [post10, post11]
    resolve Post.title(parent=post10)                  → "Hello GraphQL"
    resolve Post.title(parent=post11)                  → "N+1 in practice"
```

Phần lớn field lá dùng **default resolver**: trả về `parent[fieldName]`. Bạn
chỉ phải viết resolver ở chỗ thực sự cần fetch hoặc tính toán dữ liệu.

### 4.3 Signature của resolver (graphql-js)

```js
fieldResolver(parent, args, context, info)
```

| Tham số   | Ý nghĩa                                                             |
|-----------|---------------------------------------------------------------------|
| `parent`  | Giá trị mà resolver của field cha trả về (`root` ở tầng trên cùng)  |
| `args`    | Argument đã được coerce của field này (`{ id: "7" }`)               |
| `context` | Object theo từng request: user đã auth, DB handle, DataLoader       |
| `info`    | AST của field, path, schema, return type (dùng nâng cao)            |

Resolver có thể trả về giá trị thường **hoặc Promise**; engine sẽ await. Các
ngôn ngữ khác có khái niệm tương đương (ví dụ `DataFetcher` trong graphql-java,
resolver method do gqlgen generate).

### 4.4 Các quy tắc thứ tự quan trọng

- Root field của **query** *có thể* chạy song song (spec cho phép; các
  implementation JS khởi chạy chúng đồng thời).
- Root field của **mutation** chạy **tuần tự** theo thứ tự trong document. Vì
  vậy `mutation { a: createX, b: createY }` có thể dựa vào thứ tự.
- Sub-field của mọi operation đều có thể chạy song song.

### 4.5 Lỗi và null propagation

Một GraphQL response có dạng:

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

- **Thành công một phần là chuyện bình thường.** Nếu resolver của một field
  throw, field đó thành `null` và một entry được thêm vào `errors`; phần còn lại
  của `data` vẫn được trả về.
- **Lan truyền non-null (`!`):** nếu field kiểu `String!` resolve ra `null`
  hoặc throw, thì `null` không được phép ở đó, nên null **nổi lên field cha
  nullable gần nhất**. Nếu nổi tới root thì `data` là `null`.

```
type User { name: String!  email: String }
query { user(id: "7") { name email } }

email throw           → { "data": { "user": { "name": "Alice", "email": null } }, "errors": [...] }
name throw (String!)  → { "data": { "user": null }, "errors": [...] }   (nổi lên user)
```

Hệ quả khi thiết kế schema: dùng `!` có chủ đích. Lạm dụng non-null khiến một
lỗi nhỏ xoá sạch một phần lớn response.

### 4.6 Trên đường truyền (GraphQL over HTTP)

Spec chính không phụ thuộc transport. Quy ước phổ biến (được hệ thống hoá trong
draft spec *GraphQL over HTTP*):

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

Lưu ý:

- Một endpoint (`/graphql`) cho mọi thứ. Operation nằm trong body, không nằm
  ở URL hay HTTP method.
- `GET /graphql?query=...&variables=...` được phép **chỉ cho query** (không
  cho mutation) — hữu ích cho HTTP caching.
- Status code: với response type cũ `application/json`, server thường trả
  `200` kể cả khi có `errors`. Với `application/graphql-response+json`, draft
  spec dùng `4xx` cho request lỗi trước khi execute (lỗi parse/validate) và
  `200` khi đã bắt đầu execute, kể cả có field error. **Luôn kiểm tra `errors`
  trong body.**
- Subscription thường chạy qua WebSocket (subprotocol `graphql-transport-ws`
  của thư viện `graphql-ws`) hoặc Server-Sent Events.

## 5. Các khái niệm cốt lõi

### 5.1 Schema và SDL

```graphql
schema { query: Query  mutation: Mutation }   # không bắt buộc nếu dùng tên mặc định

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
  email: String            # nullable: có thể bị ẩn do auth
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

| Loại          | Ví dụ                           | Ghi chú                                         |
|---------------|---------------------------------|-------------------------------------------------|
| Scalar        | `Int String Float Boolean ID`   | Custom scalar: `DateTime`, `JSON`...            |
| Object        | `type User { ... }`             | Chỉ dùng cho output                              |
| Input object  | `input CreatePostInput { ... }` | Chỉ dùng cho input (arg); không dùng làm output |
| Enum          | `enum PostStatus`               |                                                  |
| Interface     | `interface Node { id: ID! }`    | Type `implements Node`                          |
| Union         | `union SearchResult = User \| Post` | Không cần field chung                       |
| List / NonNull| `[Post!]!`                      | Wrapper; xem bên dưới                            |

Cách đọc wrapper list/non-null:

```
[Post]     list có thể null, phần tử có thể null
[Post!]    list có thể null, phần tử không bao giờ null
[Post]!    list không bao giờ null, phần tử có thể null
[Post!]!   list và phần tử đều không null  (phổ biến nhất cho list)
```

### 5.3 Operation: query, mutation, subscription

- **query** — đọc. Không nên có side effect.
- **mutation** — ghi. Root field chạy tuần tự. Quy ước: trả về một payload
  object để client select lại dữ liệu vừa được cập nhật.
- **subscription** — tồn tại lâu dài; server push kết quả mỗi khi có event.
  Spec yêu cầu một subscription operation có đúng một root field.

### 5.4 Variable, alias, fragment, directive

```graphql
query Profile($id: ID!, $withPosts: Boolean!) {
  me: user(id: $id) {                 # alias: đổi tên key trong kết quả
    ...UserBasics                     # fragment spread
    posts(first: 3) @include(if: $withPosts) {   # directive
      title
    }
  }
  admin: user(id: "1") { ...UserBasics }        # cùng field hai lần nhờ alias
}

fragment UserBasics on User {
  id
  name
}

# inline fragment trên union/interface
query Search { search(term: "gql") { __typename ... on User { name } ... on Post { title } } }
```

- **Variable** giữ query text cố định (cache được, tránh injection kiểu nối
  chuỗi) và truyền giá trị riêng.
- **Alias** cho phép gọi cùng một field với các arg khác nhau.
- **Fragment** là selection tái sử dụng; framework client (Relay, Apollo) đặt
  chúng cạnh UI component.
- **Directive** — có sẵn: `@include`, `@skip`, `@deprecated`, `@specifiedBy`;
  server có thể tự định nghĩa thêm (ví dụ `@auth`).

### 5.5 Introspection

Bản thân schema có thể query được bằng GraphQL thông qua `__schema`, `__type`
và `__typename`:

```graphql
{ __type(name: "User") { fields { name type { name kind } } } }
```

Đây là thứ đứng sau GraphiQL, autocomplete trong IDE và code generation
(ví dụ GraphQL Code Generator sinh TypeScript type từ schema + query của bạn).

### 5.6 Schema evolution

GraphQL ưu tiên **một version liên tục tiến hoá** thay vì `/v1` → `/v2`:

- Thêm type/field/arg optional là an toàn — query cũ không hỏi tới chúng.
- Xoá hoặc đổi tên field, hoặc thêm argument/input field *bắt buộc* mới là
  breaking change.
- Đánh dấu `@deprecated(reason: "Use fullName")`, theo dõi mức sử dụng (metric
  theo field), xoá khi traffic về 0.
- Đổi output field từ `String` → `String!` an toàn với client;
  `String!` → `String` có thể làm hỏng client đang giả định non-null.

### 5.7 Pagination (quy ước Relay connection)

Không nằm trong spec chính, nhưng là quy ước được dùng rất rộng (Relay Cursor
Connections spec):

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

Pagination theo cursor ánh xạ rất tự nhiên sang keyset pagination trong SQL
(`WHERE id > $cursor ORDER BY id LIMIT 10`).

## 6. Ví dụ thực tế (Node.js)

### 6.1 Server tối giản với Apollo Server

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
    // User.id và User.name dùng default resolver (parent.id, parent.name)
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

### 6.2 Vấn đề N+1 và DataLoader

```graphql
{ posts(first: 50) { title author { name } } }
```

Resolver ngây thơ:

```js
Query: { posts: () => db.query('SELECT * FROM posts LIMIT 50') },       // 1 query
Post:  { author: (post) => db.query('SELECT * FROM users WHERE id=$1', [post.author_id]) } // 50 query
```

Kết quả là **1 + 50 query** — mỗi resolver `Post.author` chạy độc lập và không
biết gì về các "anh em" của nó.

**DataLoader** giải quyết bằng cách gom mọi lời gọi `.load(key)` xảy ra trong
cùng một tick của event loop rồi gọi batch function đúng một lần:

```js
import DataLoader from 'dataloader';

// tạo theo từng request (trong context) để cache không rò rỉ giữa các user
function createLoaders(db) {
  return {
    userById: new DataLoader(async (ids) => {
      const rows = await db.query('SELECT * FROM users WHERE id = ANY($1)', [ids]);
      const map = new Map(rows.map(r => [r.id, r]));
      return ids.map(id => map.get(id) ?? null);   // cùng thứ tự & độ dài với ids!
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
Không có DataLoader           Có DataLoader
SELECT posts        (1)       SELECT posts                          (1)
SELECT user id=1    (1)       SELECT users WHERE id = ANY([1,2,..]) (1)
SELECT user id=2    (1)
... ×50                       tổng: 2 query
```

## 7. Ứng dụng thực tế ở backend

### 7.1 GraphQL nằm ở đâu

```
 Web / iOS / Android
        │  mỗi màn hình một query
        ▼
 ┌──────────────────────┐
 │  GraphQL server/BFF  │  schema, auth, DataLoader, giới hạn cost
 └──────────────────────┘
    │        │         │
    ▼        ▼         ▼
 Users svc  Orders svc  Search      ← phía sau là REST / gRPC / DB
 (gRPC)     (REST)      (Elastic)
```

Mô hình phổ biến nhất: GraphQL làm **aggregation layer / BFF** trước các service
nội bộ (thường nói chuyện bằng gRPC hoặc REST). GitHub, Shopify và nhiều công ty
khác cung cấp public GraphQL API.

### 7.2 Federation / ghép nhiều graph

Khi nhiều team sở hữu các phần khác nhau của graph, một **gateway/router** ghép
nhiều subgraph schema thành một supergraph (Apollo Federation, GraphQL Mesh,
schema stitching). Ví dụ: team Users sở hữu `User`, team Orders thêm
`User.orders` trong subgraph của mình; router lập kế hoạch và tách query.

### 7.3 Các mối lo khi chạy production

- **Giới hạn cost của query:** client có thể viết
  `{ users(first:1000) { friends(first:1000) { friends(first:1000) { name } } } }`.
  Phòng thủ bằng giới hạn depth, phân tích complexity/cost (trọng số mỗi field ×
  arg pagination), timeout, và rate limit theo cost chứ không theo số request.
- **Persisted query / allow-list:** client gửi hash (hoặc ID) của một query đã
  đăng ký trước thay vì gửi text. Request nhỏ hơn, cho phép dùng GET + CDN cache,
  và (nếu allow-list chặt) chặn query tuỳ ý. *Automatic Persisted Queries* của
  Apollo dùng hash SHA-256.
- **Caching:** HTTP caching không hợp với `POST /graphql`. Các lựa chọn:
  GET + persisted query ở CDN, response cache theo cache hint, cache theo
  resolver, và **normalized cache phía client** (Apollo Client, Relay, urql)
  dùng key `__typename` + `id`.
- **Authorization theo field/object**, không theo endpoint — đặt nó trong
  business layer mà resolver gọi tới để mọi đường dẫn tới dữ liệu đều được bảo vệ.
- **Observability:** "POST /graphql 200, 350ms" không nói lên gì cả. Log/trace
  theo `operationName` và thời gian từng resolver.
- **Introspection:** thường tắt ở production với API private (giảm khả năng
  dò schema), nhưng nó không phải ranh giới bảo mật — hãy dựa vào auth và giới
  hạn cost.
- **Batching attack:** alias và request dạng mảng cho phép client chạy, ví dụ,
  1000 mutation `login` trong một HTTP request; hãy giới hạn số alias/operation.

## 8. So sánh với các khái niệm liên quan

| Khía cạnh          | GraphQL                          | REST + JSON                    | gRPC                           |
|--------------------|----------------------------------|--------------------------------|--------------------------------|
| Model              | Query một graph có kiểu          | Resource (danh từ) + HTTP verb | Gọi method                     |
| Ai quyết định shape| Client                           | Server                         | Server (message type)          |
| Endpoint           | Một (`/graphql`)                 | Nhiều URL                      | Một path cho mỗi method        |
| Contract           | Schema, bắt buộc, introspect được| OpenAPI, không bắt buộc        | `.proto`, bắt buộc             |
| Payload            | JSON (text)                      | JSON (text), gì cũng được      | Protobuf (binary)              |
| HTTP caching       | Khó (cần GET/persisted)          | Có sẵn (GET, ETag, CDN)        | Không dùng được                |
| Lỗi                | Mảng `errors`, thường 200        | HTTP status code               | `grpc-status` trong trailers   |
| Real-time          | Subscription (WS/SSE)            | SSE / WebSocket (tự làm)       | Streaming có sẵn               |
| Versioning         | Tiến hoá + `@deprecated`         | Thường `/v1`, `/v2`            | Version package, field number  |
| Phù hợp nhất       | Nhiều client, nhu cầu dữ liệu đa dạng | CRUD public/đơn giản, cache được | Service-to-service nội bộ |

Xem thêm [gRPC](../../networking/grpc/vi.md) — một cặp rất hay gặp là GraphQL
ở edge và gRPC giữa các service nội bộ.

Các "hàng xóm" khác:

- **OData / JSON:API sparse fieldsets (`?fields=`)**: cách REST giải quyết
  over-fetching; kém linh hoạt hơn nhưng giữ được HTTP caching.
- **tRPC**: type end-to-end bằng TypeScript mà không cần schema language; chỉ
  dùng được khi client và server chung code TypeScript.
- **SQL**: GraphQL không phải "SQL qua HTTP" — không có join, filter hay
  aggregation trừ khi *bạn* thiết kế field/argument cho chúng.

## 9. Những hiểu lầm phổ biến

- **"GraphQL là database / graph database."** Nó là một API layer. Resolver có
  thể gọi Postgres, Redis, REST, gRPC, bất cứ thứ gì.
- **"GraphQL nhanh hơn REST."** Nó có thể giảm round trip và số byte, nhưng một
  server viết ngây thơ thường *chậm hơn* (N+1, không có HTTP cache, tốn chi phí
  parse/validate).
- **"GraphQL nghĩa là client query được mọi thứ."** Client chỉ query được những
  gì schema expose, với những argument bạn định nghĩa.
- **"HTTP 200 nghĩa là thành công."** Phải kiểm tra mảng `errors`; dữ liệu một
  phần là bình thường.
- **"Một endpoint nên auth đơn giản hơn."** Ngược lại: auth phải enforce theo
  field/object, vì query nào cũng có thể chạm tới node nào.
- **"GraphQL cần HTTP / cần Apollo."** Spec không phụ thuộc transport và có rất
  nhiều implementation; Apollo chỉ là một vendor.
- **"Không bao giờ phải versioning."** Bạn vẫn phải quản lý breaking change —
  bằng deprecation và theo dõi mức sử dụng thay vì version trong URL.
- **"Mutation là thứ đặc biệt trong engine."** Về cơ bản chúng chỉ là field
  trên type `Mutation`; khác biệt duy nhất khi execute là root field chạy tuần tự.

## 10. Góc nhìn backend

Khi nào nên dùng GraphQL:

- Nhiều client (web, mobile, partner) với nhu cầu dữ liệu khác nhau trên cùng
  một domain.
- Màn hình tổng hợp dữ liệu từ nhiều service — GraphQL làm BFF/gateway.
- Domain model giàu quan hệ, client cần đi qua các quan hệ đó.
- Bạn muốn một contract có kiểu chặt chẽ với tooling và codegen tốt.

Khi nào KHÔNG nên dùng:

- Service CRUD đơn giản với một client — REST ít "máy móc" hơn.
- Public read API cần cache mạnh, nơi CDN/HTTP caching là lợi ích chính.
- Gọi service-to-service nội bộ — gRPC hợp hơn.
- Upload/download file và stream binary lớn (làm được qua extension nhưng vụng).
- Team chưa sẵn sàng tự lo kiểm soát cost query, DataLoader và auth theo field.

Checklist cho GraphQL server production:

1. Dùng DataLoader (hoặc cơ chế batching tương đương) cho mọi quan hệ; tạo
   loader theo từng request.
2. Enforce giới hạn depth, complexity/cost, số alias và timeout.
3. Đặt authorization ở domain/service layer, không chỉ ở gateway.
4. Thiết kế nullability có chủ đích; trả lỗi nghiệp vụ trong payload type
   (`CreatePostPayload.errors`) và lỗi bất ngờ trong `errors[]` kèm
   `extensions.code`.
5. Dùng cursor pagination kiểu Relay; giới hạn `first`/`last`.
6. Bắt buộc `operationName`; trace và đo theo operation và theo resolver.
7. Dùng persisted query cho client first-party.
8. Chạy schema check (phát hiện breaking change) trong CI.

## 11. Tóm tắt / mental model

```
Mental model đơn giản : client gửi hình dạng JSON nó muốn; server điền dữ liệu vào.
Cơ chế thực tế        : parse → validate theo schema → execute: duyệt cây selection,
                        gọi resolver cho mỗi field (parent, args, context, info),
                        complete value và lan truyền null; trả về { data, errors }.
Chi tiết implementation: default resolver, query field song song vs mutation field tuần tự,
                        DataLoader batching theo tick, cost analysis, persisted query,
                        normalized client cache, federation router.
Specification         : GraphQL spec (spec.graphql.org) — type system, validation,
                        execution, response format; GraphQL over HTTP (draft);
                        Relay Cursor Connections (quy ước).
```

Nhớ ba câu này:

1. **Schema là contract; query là hình dạng của câu trả lời.**
2. **Execution = duyệt cây, gọi một resolver cho mỗi field — đó chính là lý do
   N+1 và query quá nặng xảy ra.**
3. **Luôn đọc `errors`, batch bằng DataLoader, và giới hạn cost của query.**

## 12. Bài tập thực hành

Mục tiêu: tận mắt thấy pipeline parse → validate → execute và partial error,
tái hiện vấn đề N+1, sửa nó bằng hai cách, rồi làm hỏng DataLoader theo đúng
kiểu mà người ta hay làm. Thời gian: khoảng 1–2 giờ. Không cần database thật:
một "DB" giả trong memory in ra một dòng `SQL:` cho mỗi lần gọi, nhờ vậy bạn
đếm được số query.

### Setup

Cần Node.js 20+ (yêu cầu của Apollo Server 5). Đã chạy thử với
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

// ---- database giả: 10 user, 100 post ----
const users = Array.from({ length: 10 }, (_, i) => ({
  id: String(i + 1), name: `user${i + 1}`, email: `user${i + 1}@example.com`,
}));
const posts = Array.from({ length: 100 }, (_, i) => ({
  id: String(i + 1), title: `Post ${i + 1}`, authorId: String(10 - (i % 10)), // post 1 → user 10
}));

let dbQueries = 0;
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
const query = async (sql, rows) => {          // giả lập một round trip tới DB
  dbQueries++; console.log(`  SQL: ${sql}`);
  await sleep(5); return rows;
};
const clone = (u) => (u ? { ...u } : null);   // DB thật luôn trả về object mới
const db = {
  posts: (n) => query(`SELECT * FROM posts LIMIT ${n}`, posts.slice(0, n)),
  userById: (id) => query(`SELECT * FROM users WHERE id = ${id}`,
    clone(users.find((u) => u.id === id))),
  postsByAuthor: (id) => query(`SELECT * FROM posts WHERE author_id = ${id}`,
    posts.filter((p) => p.authorId === id)),
  usersByIds: (ids) => query(`SELECT * FROM users WHERE id = ANY([${ids}])`,
    users.filter((u) => ids.includes(u.id)).map(clone)),  // theo thứ tự trong bảng, giống SQL!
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
    author: (post) => db.userById(post.authorId), // ❌ mỗi post một query
  },
};

// ---- in ra số DB query của mỗi request ----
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
  includeStacktraceInErrorResponses: false, // cho output của curl dễ đọc
});
const { url } = await startStandaloneServer(server, {
  context: async () => ({}),
  listen: { port: 4000 },
});
console.log(`GraphQL at ${url}`);
```

Chạy `node server.js` ở một terminal (sửa code xong thì nhớ restart). Ở
terminal còn lại, tạo một hàm tiện ích:

```bash
gql() { curl -s -w '\nHTTP %{http_code}\n' http://localhost:4000/ -H 'content-type: application/json' -d "$1"; }
```

### Bài 1 — Quan sát pipeline (dễ)

```bash
gql '{"query":"{ user(id:\"1\") { name } }"}'
gql '{"query":"{ user(id:\"1\") { name age } }"}'
gql '{"query":"{ user(id:\"1\") { name "}'
```

Với mỗi request: HTTP status là gì, `extensions.code` là gì, và terminal của
server có in dòng `SQL:` nào không? Đối chiếu xem mỗi request dừng ở phase
nào trong mục 4.2.

<details><summary>Kết quả mong đợi</summary>

- Request 1: `{"data":{"user":{"name":"user1"}}}`, `HTTP 200`, một dòng `SQL:`. Response có đúng hình dạng của query.
- Request 2: `Cannot query field "age" on type "User". Did you mean "name"?`, code `GRAPHQL_VALIDATION_FAILED`, `HTTP 400`, **`-- 0 DB queries`**. Validate thất bại nên không resolver nào được chạy.
- Request 3: `Syntax Error: Expected Name, found <EOF>.`, code `GRAPHQL_PARSE_FAILED`, `HTTP 400`, 0 DB query. Nó còn chưa qua được bước parse.
- Mã 400 là lựa chọn của Apollo Server cho các lỗi xảy ra trước khi execute. Server khác có thể trả 200 ở đây (xem 4.6).

</details>

### Bài 2 — Quan sát partial error và null propagation (dễ)

Cả ba bước đều dùng query này: `gql '{"query":"{ user(id:\"1\") { name email } }"}'`

1. Thêm `email: () => { throw new Error('Not authorized'); }` vào resolver của `User`.
2. Bỏ dòng đó đi, thay vào đó cho `name` throw `new Error('boom')`.
3. Giữ nguyên bước 2 và sửa schema thành `user(id: ID!): User!`.

Mỗi lần, hãy đoán trước `data`, `errors[].path` và HTTP status. Làm xong thì
trả mọi thứ về như cũ.

<details><summary>Kết quả mong đợi</summary>

1. `"data":{"user":{"name":"user1","email":null}}` kèm một error có `"path":["user","email"]`. `email` là nullable nên chỉ riêng field đó thành null.
2. `"data":{"user":null}`. `name` là `String!`, nên null nổi lên parent nullable gần nhất là `user`.
3. `"data":null`. Giờ `user` cũng non-null, nên null nổi lên tận root.
- Cả ba đều trả **`HTTP 200`**. Đó là lý do bạn bắt buộc phải đọc `errors` (4.5, 9).

</details>

### Bài 3 — Quan sát thứ tự thực thi của query và mutation (dễ)

```bash
time gql '{"query":"{ a: wait(ms: 1000) b: wait(ms: 1000) }"}'
time gql '{"query":"mutation { a: wait(ms: 1000) b: wait(ms: 1000) }"}'
```

Cùng một resolver, cùng alias. Mỗi request mất bao lâu, và tại sao?

<details><summary>Kết quả mong đợi</summary>

Query mất khoảng **1 s**, mutation khoảng **2 s**. graphql-js khởi chạy các root field của query đồng thời, còn root field của mutation chạy tuần tự theo thứ tự trong document (4.4). Chính alias (5.4) cho phép bạn gọi cùng một field hai lần.

</details>

### Bài 4 — Làm hỏng: vấn đề N+1 (trung bình)

```bash
gql '{"query":"{ posts(first: 50) { title author { name } } }"}'
```

Đếm số dòng `SQL:`. Có bao nhiêu author khác nhau? Vì sao resolver
`Post.author` không thể tự "nhận ra" là các anh em của nó cũng cần đúng
những user đó?

<details><summary>Kết quả mong đợi</summary>

`-- 51 DB queries`: 1 query lấy post và 50 câu `SELECT * FROM users WHERE id = ...`, dù chỉ có **10** author khác nhau. Mỗi lần gọi `Post.author` chỉ nhận được `parent` của riêng nó (một post). Execution là một lần duyệt cây, mỗi field của mỗi item gọi resolver một lần (4.2), nên không resolver nào nhìn thấy cả danh sách.

</details>

### Bài 5 — Sửa bằng hai cách (trung bình)

**5a. DataLoader.** Viết hàm `createLoaders()`, trả về
`{ loaders: createLoaders() }` từ hàm `context`, và đổi `Post.author` thành
`(post, _args, ctx) => ctx.loaders.userById.load(post.authorId)`.
Với batch function, trước tiên hãy viết phiên bản "hiển nhiên":

```js
userById: new DataLoader((ids) => db.usersByIds(ids)),
```

Chạy lại query ở Bài 4. Kiểm tra số query, **và** kiểm tra xem author của
"Post 1" là ai (đúng ra phải là `user10`). Sau đó sửa lại batch function.

**5b. Eager loading.** Trả `Post.author` về bản ngây thơ, thay vào đó cho
`Query.posts` lấy hết các author cần dùng bằng một lần gọi `usersByIds` rồi
gắn `author` vào từng post. `Post.author` đổi thành
`(post) => post.author ?? db.userById(post.authorId)`.

So sánh 5a và 5b bằng ba query sau:
`{ posts(first: 50) { title author { name } } }`,
`{ posts(first: 50) { title } }` và
`{ user(id: "10") { posts { author { name } } } }`.

<details><summary>Lời giải</summary>

```js
// 5a
function createLoaders() {
  return {
    userById: new DataLoader(async (ids) => {
      const rows = await db.usersByIds(ids);
      const byId = new Map(rows.map((u) => [u.id, u]));
      return ids.map((id) => byId.get(id) ?? null);   // cùng độ dài & thứ tự với ids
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

- Batch function "hiển nhiên" cho ra **2 query nhưng dữ liệu sai**: "Post 1" hiện `user1`. DB trả row theo thứ tự trong bảng (`1..10`), trong khi DataLoader hỏi `[10,9,...,1]`, và DataLoader ghép kết quả với key **theo vị trí**. Không có lỗi gì cả, chỉ là author bị sai một cách âm thầm.
- 5a đã sửa đúng: `-- 2 DB queries`, `ANY([10,9,8,7,6,5,4,3,2,1])`. 50 lần `load` được loại trùng còn 10 key và gom vào một lần gọi.
- 5b: query đầu cũng chỉ 2 query, nhưng **`{ posts { title } }` cũng tốn 2 query** vì nó lấy cả author dù không ai cần, và `user(id:"10") { posts { author } }` tốn **12 query**, vì đường đi đó không qua `Query.posts`, nên vẫn bị N+1.
- Bài học: DataLoader sửa vấn đề ở mức **field**, nên mọi đường dẫn tới `Post.author` đều được batch. Eager loading chỉ sửa được một entry point. Nó vẫn ổn khi có một kiểu query chiếm đa số (thường kết hợp với việc nhìn trước `info`, để chỉ load khi field đó thực sự được chọn).

</details>

### Bài 6 — Làm hỏng: DataLoader dùng chung (trung bình)

Một đồng nghiệp "tối ưu" 5a: tạo loader một lần duy nhất ở cấp module
(`const sharedLoaders = createLoaders();`) rồi trả `{ loaders: sharedLoaders }`
từ `context`. Restart server rồi chạy:

```bash
gql '{"query":"{ posts(first: 1) { author { id name } } }"}'
gql '{"query":"mutation { renameUser(id:\"10\", name:\"Alice\") { name } }"}'
gql '{"query":"{ posts(first: 1) { author { id name } } }"}'
```

Request thứ ba hiện tên gì, và chạy bao nhiêu query? Hoàn tác thay đổi rồi
chạy lại ba request đó.

<details><summary>Kết quả mong đợi</summary>

- Loader dùng chung: request thứ ba vẫn hiện `"name":"user10"` và log `-- 1 DB queries`, không hề có query nào vào `users`. Cache của DataLoader là cache memoization, không có TTL. Không có gì xoá nó trừ khi bạn gọi `clear(key)` / `clearAll()`, nên nó cứ trả row cũ suốt vòng đời của process.
- Loader theo request: request thứ ba hiện `"Alice"` và chạy 2 query.
- Có auth thì còn tệ hơn: nếu batch function lọc theo quyền của user hiện tại, cache dùng chung sẽ đưa dữ liệu của user này cho user khác. Vì vậy mục 6.2 tạo loader **theo từng request**.

</details>

### Bài 7 — Nâng cao: row bị thiếu gặp `!` (khó)

Với loader 5a đã sửa đúng, thêm `posts[0].authorId = '99';` (một user đã bị
xoá) rồi chạy `{ posts(first: 3) { title author { name } } }`.

1. Hai post còn lại bị sao? Tại sao?
2. Sửa đúng một chỗ nào trong schema để các post khác vẫn hiện ra?

<details><summary>Kết quả mong đợi</summary>

1. `"data":null` với lỗi `Cannot return null for non-nullable field Post.author.` tại path `["posts",0,"author"]`. `author: User!` không được null, nên null nổi lên post. Post là một item `Post!`, nên null nổi tiếp lên list, mà `posts: [Post!]!` lại non-null, nên nó lên tới root. Một row hỏng xoá sạch toàn bộ response.
2. Đổi thành `author: User` (nullable). Khi đó post 1 có `"author":null` còn các post khác vẫn trả về bình thường. Đây chính là lời khuyên "dùng `!` có chủ đích" ở 4.5. (Cách này chạy được vì batch function 5a trả `null` cho id không tồn tại. Nếu chỉ trả về những row tìm thấy, bạn sẽ gặp lỗi "same length as the Array of keys" của DataLoader.)

</details>

### Bài 8 — Nâng cao: giới hạn độ sâu của query (khó)

`User.posts` và `Post.author` tạo thành một vòng, nên client có thể lồng
chúng sâu bao nhiêu tuỳ thích. Thêm validation rule sau:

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

Thử các query sau:

```bash
gql '{"query":"{ posts(first: 2) { author { posts { author { posts { title } } } } } }"}'
gql '{"query":"{ posts(first: 2) { ...A } } fragment A on Post { author { posts { ...B } } } fragment B on Post { author { posts { title } } }"}'
```

Khi chưa có rule, query đầu chạy cả chục query (`User.posts` là một chỗ N+1
thứ hai, chưa được batch). Có rule rồi thì sao? Vì sao query thứ hai lọt
qua được? Chỉ giới hạn độ sâu thôi thì đã đủ an toàn chưa?

<details><summary>Kết quả mong đợi</summary>

- Query 1: `HTTP 400`, `Query is too deep (max 4)`, code `GRAPHQL_VALIDATION_FAILED`, 0 DB query. Nó bị chặn ngay ở phase validate, trước khi resolver nào chạy.
- Query 2: chạy thành công (24 DB query khi đã có loader 5a), dù sâu y như query 1. Visitor duyệt từng **định nghĩa** fragment một cách riêng rẽ, nên bên trong `A` và `B` độ sâu lại bắt đầu từ 0. Một rule thật sự phải đi theo các fragment spread, và đó là một lý do nên dùng thư viện được maintain thay vì tự viết.
- Độ sâu không phải là cost: `{ posts(first: 100000) { title } }` chỉ sâu 2. Bạn vẫn cần giới hạn `first`, cost analysis, giới hạn alias và timeout (7.3).

</details>

### Tự kiểm tra hiểu biết

1. Ở Bài 1, một field không tồn tại tốn 0 DB query, nhưng ở Bài 2, resolver throw lỗi mà vẫn trả về partial data. Hai kiểu lỗi này khác nhau ở đâu?
2. Vì sao batch function của DataLoader phải trả về mảng cùng độ dài và cùng thứ tự với `keys`? Không làm vậy thì chuyện gì xảy ra?
3. Nêu hai lý do DataLoader phải được tạo theo từng request.
4. Dashboard cho thấy `POST /graphql` trả HTTP 200 100% thời gian. Vì sao điều đó không có nghĩa là mọi thứ ổn, và bạn nên theo dõi gì thay thế?
5. Vì sao DataLoader chỉ batch những lần load xảy ra "cùng lúc", và vì sao điều đó khớp với cách GraphQL thực thi một list?
6. Service của bạn chỉ được gọi bởi một backend service khác, với ba kiểu request cố định. Bạn có dùng GraphQL không? Tại sao?

<details><summary>Đáp án</summary>

1. Field không tồn tại là lỗi **validation**: cả document bị từ chối trước khi execute, nên không có `data` và không resolver nào chạy. Resolver throw là lỗi **execution**: chỉ field đó thành null (rồi lan lên parent nullable gần nhất), mọi field khác vẫn được resolve bình thường.
2. DataLoader resolve promise của key thứ `i` bằng giá trị thứ `i`. Sai thứ tự thì caller âm thầm nhận dữ liệu sai (Bài 5). Sai độ dài thì mọi lần load trong batch đó đều bị reject. SQL `WHERE id = ANY(...)` không đảm bảo thứ tự, cũng không trả row cho id không tồn tại, nên luôn phải map các row ngược lại theo `keys`.
3. (a) Cache không bao giờ tự được xoá, nên một loader sống lâu sẽ trả dữ liệu cũ sau khi có ghi (Bài 6). (b) Kết quả thường phụ thuộc vào ai đang hỏi (authorization), nên cache dùng chung có thể làm lộ dữ liệu của user này cho user khác. Tạo theo request thì cache chỉ sống trong một response.
4. GraphQL thường trả 200 ngay cả khi có `errors` hoặc `data` là null (Bài 2). Hãy theo dõi mảng `errors` (theo `extensions.code` và `path`), latency và tỉ lệ lỗi theo `operationName`, và thời gian của từng resolver.
5. DataLoader gom các lời gọi `load()` xảy ra trong cùng một tick của event loop (6.2) rồi gọi batch function một lần. Khi engine complete một list, nó gọi resolver con cho từng item liên tiếp nhau mà không chờ giữa chừng, nên mọi lần load `Post.author` của cùng một list rơi vào cùng một batch.
6. Có lẽ là không. Chỉ có một consumer đã biết trước và các kiểu request cố định, thì sự linh hoạt của GraphQL không mang lại gì, mà bạn vẫn phải trả giá cho schema, xử lý N+1 và giới hạn cost. gRPC hoặc REST đơn giản hơn (mục 10).

</details>

## Tài liệu tham khảo

- GraphQL specification: https://spec.graphql.org/
- Learn GraphQL (chính thức): https://graphql.org/learn/
- Execution: https://graphql.org/learn/execution/
- GraphQL over HTTP (draft): https://graphql.github.io/graphql-over-http/draft/
- Relay Cursor Connections: https://relay.dev/graphql/connections.htm
- DataLoader: https://github.com/graphql/dataloader
- Giao thức graphql-ws: https://github.com/enisdenjo/graphql-ws/blob/master/PROTOCOL.md
- Hướng dẫn bảo mật: https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html
