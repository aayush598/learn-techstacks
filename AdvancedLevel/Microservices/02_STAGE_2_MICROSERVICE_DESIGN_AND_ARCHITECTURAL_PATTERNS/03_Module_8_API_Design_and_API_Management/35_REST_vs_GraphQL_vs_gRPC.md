# REST vs GraphQL vs gRPC

> **REST vs GraphQL vs gRPC** · Module 8 — API Design and API Management

## The idea in plain words
These are three ways to expose an API: REST uses resource URLs and HTTP verbs; GraphQL lets clients query exactly the fields they need through one endpoint; gRPC uses typed Protobuf schemas over HTTP/2 for fast internal RPC.

## Why you care
Choosing the right style affects latency, payload size, caching, client flexibility, and tooling. Each shines in a different place — mixing them across layers (gRPC internally, REST/GraphQL at the edge) is common and often ideal.

## Comparison
| Dimension | REST | GraphQL | gRPC |
| --- | --- | --- | --- |
| Model | Resources + verbs | Typed query language / graph | Typed RPC methods |
| Payload | Usually JSON | JSON, client-selected fields | Protobuf (binary) |
| Over/under-fetching | Common | Minimal | Minimal (fixed messages) |
| HTTP caching | Natural (URL + verbs) | Harder (POST, single endpoint) | Not HTTP-cacheable |
| Best for | Public CRUD, simple caching | Complex client-driven reads | Internal low-latency service RPC |
| Streaming | Limited (SSE/chunking) | Subscriptions | Native bidirectional |

## Picture the flow
```text
Public web CRUD -> REST (cacheable, familiar)
Complex multi-resource UI -> GraphQL (one query, exact fields)
Service-to-service -> gRPC (binary, HTTP/2, deadlines, streaming)
```

## A concrete example
An e-commerce system uses gRPC between order and inventory services, a GraphQL gateway for the web storefront's flexible product pages, and REST webhooks for partner integrations.

## Common mistakes
- Using gRPC as a public browser API without a gRPC-Web proxy.
- Using GraphQL for simple CRUD where REST caching is far cheaper.
- Ignoring GraphQL query complexity limits or gRPC schema compatibility rules.

## 30-second interview answer
"I pick REST for public resource APIs where HTTP caching shines, GraphQL when clients need flexible, exact-field reads across domains, and gRPC for internal low-latency typed RPC with streaming and deadlines. Many systems combine all three."
