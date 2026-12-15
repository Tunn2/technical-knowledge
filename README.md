# Technical Knowledge

Personal technical knowledge base.

## Networking

- HTTP — [EN](networking/http/en.md) · [VI](networking/http/vi.md) — stateless request/response: semantics (methods, status codes, headers) vs wire format (HTTP/1.1 text, HTTP/2 frames, HTTP/3 over QUIC)
- gRPC — [EN](networking/grpc/en.md) · [VI](networking/grpc/vi.md) — RPC framework: `.proto` contracts, Protobuf payloads, HTTP/2 transport

## Backend

- GraphQL — [EN](backend/graphql/en.md) · [VI](backend/graphql/vi.md) — API query language: typed schema, client-shaped queries, per-field resolvers

## Database

- Connection Pooling — [EN](database/connection-pooling/en.md) · [VI](database/connection-pooling/vi.md) — reuse a bounded set of open DB connections: amortize setup, turn overload into queueing, budget across all pods
- Indexes — [EN](database/indexes/en.md) · [VI](database/indexes/vi.md) — B+tree lookups: sorted keys → row locations, leftmost-prefix rule, write cost
- Transactions & ACID — [EN](database/transactions/en.md) · [VI](database/transactions/vi.md) — all-or-nothing units of work: WAL for atomicity/durability, MVCC + locks for isolation, know your isolation level

## JavaScript

## TypeScript

## Runtime

- Event Loop — [EN](runtime/event-loop/en.md) · [VI](runtime/event-loop/vi.md) — Node.js/libuv: one JS thread, OS readiness polling, phases + microtasks, don't block it

## Distributed Systems

- Idempotency — [EN](distributed-systems/idempotency/en.md) · [VI](distributed-systems/idempotency/vi.md) — same effect on 1 or N calls: retries are inevitable, idempotency keys make them safe

## System Design

## Infrastructure

## Security

- Password Hashing — [EN](security/password-hashing/en.md) · [VI](security/password-hashing/vi.md) — slow salted one-way hash (Argon2id/bcrypt): makes offline cracking after a DB leak expensive
