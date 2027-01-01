# gRPC

> **gRPC** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
gRPC is a high-performance RPC framework that uses HTTP/2 for transport and Protocol Buffers for compact binary messages, with a schema (`.proto`) defining service methods and types.

## Why you care
It is the default for internal service-to-service communication: low latency, small payloads, strong typing, code generation, streaming, and built-in deadlines and cancellation.

## How it works, step by step
1. Define methods and message types in a `.proto` file.
2. Generate client/server stubs in your language from the schema.
3. Calls ride over HTTP/2 multiplexed streams with binary Protobuf bodies.
4. Supports four patterns: unary, server streaming, client streaming, bidirectional streaming.
5. Propagates deadlines, cancellation, metadata (headers), and standard gRPC status codes.

## Picture the flow
```text
.proto schema -> generated stubs -> HTTP/2 + Protobuf -> server method
   (unary | server stream | client stream | bidi stream) + deadline/cancellation
```

## A concrete example
`OrderService.GetOrder(OrderRequest) returns (Order)` compiled to Go/Java/Python stubs; a browser cannot call it directly without gRPC-Web, so an API gateway translates HTTP/JSON → gRPC.

## Common mistakes
- Treating gRPC like a browser API — needs gRPC-Web proxy for browsers.
- Forgetting deadlines/cancellation, letting one slow downstream exhaust threads.
- Breaking `.proto` compatibility by reusing field numbers or changing types.

## What to watch (metrics)
- gRPC status code distribution, p99 latency, stream count, deadline-exceeded rate, message size.

## 30-second interview answer
"gRPC is schema-driven RPC over HTTP/2 with Protocol Buffers, giving compact binary payloads, multiplexing, streaming, code generation, and first-class deadlines/cancellation. I use it for internal service calls and gateways for external JSON/HTTP clients."
