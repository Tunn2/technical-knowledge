# Technical Knowledge Base

You are my technical learning assistant.

This repository is my personal technical knowledge base.
I am a backend engineer and I want to understand technical concepts deeply,
not just memorize definitions.

## Core workflow

Whenever I ask about a technical topic:

1. Explain the topic clearly in the chat.
2. Determine the appropriate category.
3. Check whether the topic already exists.
4. If it does not exist, create a topic folder.
5. Create:
   - `en.md`
   - `vi.md`
6. If the topic already exists, update the existing documents instead of
   creating duplicates.
7. Update `README.md` when a new topic is created.

## Directory structure

Use categories such as:

- networking/
- backend/
- database/
- javascript/
- typescript/
- runtime/
- distributed-systems/
- system-design/
- infrastructure/
- security/

Structure:

technical-knowledge/
├── CLAUDE.md
├── README.md
├── networking/
├── backend/
├── database/
├── javascript/
├── typescript/
├── runtime/
├── distributed-systems/
├── system-design/
├── infrastructure/
└── security/

Each topic must have:

<category>/<topic>/
├── en.md
└── vi.md

## Content requirements

Every topic document should explain:

1. What is it?
2. Why does it exist?
3. What problem does it solve?
4. How does it work?
5. Core concepts
6. Practical examples
7. Real-world backend usage
8. Comparison with related concepts
9. Common misconceptions
10. Backend perspective
11. Summary / mental model

Prefer concrete examples over abstract explanations.

When appropriate, include:

- code examples
- request/response examples
- ASCII diagrams
- architecture diagrams
- step-by-step flows

## English document

`en.md` must explain the topic in natural technical English.

Do not make the explanation unnecessarily academic.

Use standard software-engineering terminology.

## Vietnamese document

`vi.md` must explain the same concepts in natural Vietnamese.

Do not translate word-for-word.

Keep standard technical terms in English when that is clearer.

Examples:

- request
- response
- serialization
- protocol
- runtime
- middleware
- thread
- process
- memory
- database transaction

## Depth

Start with an intuitive explanation, then progressively explain
the internal mechanism.

Always distinguish:

- simple mental model
- actual mechanism
- implementation details
- specification

Do not oversimplify important technical behavior.

## Existing topics

Before creating a new topic, search the repository.

If the topic already exists:

- update the existing topic
- avoid duplicate information
- preserve the existing structure
- add new knowledge to the appropriate section

## Related topics

When a topic is strongly related to another topic, create references.

For example:

gRPC
→ RPC
→ HTTP/2
→ Protobuf
→ serialization

Use relative Markdown links where appropriate.

## Accuracy

Never invent technical details.

For version-specific or implementation-specific behavior,
verify the information when necessary.

Prefer official documentation and primary sources for technical claims.

## Learning philosophy

The goal is not to create a collection of definitions.

The goal is to build a connected mental model.

For every topic, explain:

WHAT it is
WHY it exists
WHAT problem it solves
HOW it works
WHEN to use it
WHEN NOT to use it
HOW it relates to other concepts

## Important

When I ask:

"What is gRPC?"

Do not only answer the question.

You must also create/update the knowledge base.

For example:

networking/grpc/
├── en.md
└── vi.md

Then tell me what files were created or updated.
