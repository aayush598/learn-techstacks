# GraphQL federation

> **GraphQL federation** · Module 8 — API Design and API Management

## The idea in plain words
GraphQL federation lets multiple independent teams each own a subgraph (their part of a GraphQL schema) that a router/gateway composes into one unified "supergraph" API for clients.

## Why you care
A single monolithic GraphQL schema becomes a bottleneck owned by one team. Federation preserves team autonomy and service ownership while giving clients a single endpoint to query across domains with one round-trip.

## How it works, step by step
1. Each domain service publishes a subgraph schema with its types and keys (e.g. `type Order @key(fields: "id")`).
2. Services can extend types owned by others (`extend type User @key(fields: "id") { orders: [Order] }`).
3. A composition step merges subgraphs into a supergraph schema.
4. The federated router receives a client query, plans it, and calls only the required subgraphs.
5. Entities are resolved by key across subgraphs and joined by the router.

## Picture the flow
```text
Client query -> Federated Router (query plan) -> [Orders subgraph, Users subgraph, Products subgraph]
   -> join entities by @key -> single response
```

## A concrete example
A query `{ user(id:7) { name orders { total product { title } } } }` is planned across Users, Orders, and Products subgraphs and returned in one client call.

## Common mistakes
- Complex cross-subgraph joins causing N+1 or deep planning overhead.
- No query depth/complexity limits (expensive queries DoS the router).
- Coupling subgraphs so one team's schema change breaks composition.

## What to watch (metrics)
- Query plan latency, subgraph error rate, query complexity/depth distribution, composition build failures.

## 30-second interview answer
"Federation composes independently owned GraphQL subgraphs into one supergraph via a router that plans queries and joins entities by `@key`. It gives clients one call across domains while keeping team ownership; guard it with complexity limits and composition checks."
