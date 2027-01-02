# gRPC

> **gRPC** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
gRPC is a high-performance RPC framework built on HTTP/2 (and increasingly HTTP/3) using Protocol Buffers by default. It supports unary calls and streaming with strong contracts and code generation.

## Why you care (senior lens)
Microservices use gRPC for low-latency internal APIs, typed contracts, and streaming. It improves performance and consistency but requires tooling for debugging, load balancing, and browser compatibility.

## How it works, step by step
1. Define service and messages in .proto.
2. Generate client/server stubs.
3. Client opens HTTP/2 connection; multiplexes streams.
4. Request includes method path (/pkg.Service/Method), metadata, protobuf payload.
5. Server returns response/status (grpc-status) and trailers.
6. Supports unary, server-streaming, client-streaming, bidirectional streaming.

## Picture the flow
```mermaid
flowchart TD
  N964e53e782["client stub"]
  N6c719db22c["HTTP/2 stream"]
  Nd4df71d4c2[":method POST :path /payments.Payments/Charge"]
  Nbd1e25e491["metadata: authorization=..."]
  N1dc2a24209["payload: protobuf(ChargeRequest)"]
  N324fcc4120["&lt;- grpc-status 0 OK + protobuf(ChargeResponse)"]
  N964e53e782 --> N6c719db22c
  N6c719db22c --> Nd4df71d4c2
  Nd4df71d4c2 --> Nbd1e25e491
  Nbd1e25e491 --> N1dc2a24209
  N1dc2a24209 --> N324fcc4120
```

## A concrete example
Checkout calls Payments via gRPC unary for charge, and Inventory subscribes to stock updates via server streaming. They get strict schemas and smaller payloads than JSON. For web clients, they use gRPC-Web or an API gateway translating REST to gRPC.

## Design decisions and trade-offs
- Use gRPC for internal service-to-service; REST/JSON for public/browser as needed.
- Use deadlines/timeouts always; propagate metadata.
- Prefer L7 load balancing aware of HTTP/2 streams.
- Version protobuf fields backward-compatibly.

## Common mistakes (and how to avoid them)
- No deadlines causing hanging calls.
- L4 load balancing pinning all streams to one pod (HTTP/2).
- Breaking proto compatibility (reusing field numbers).
- Poor observability without grpc-status/trace metadata.
- Assuming gRPC is always better than REST.

## Production checklist
- Define SLOs/alerts for grpc signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- gRPC request rate, latency p95/p99 by method.
- grpc-status error codes (Unavailable, DeadlineExceeded).
- Stream count, message size, connection reuse.
- Retry rate and load balancer backend distribution.

## Senior-level interview answer
"gRPC is contract-first RPC over HTTP/2 with protobuf and streaming. I use it for internal low-latency typed APIs, enforce deadlines, propagate tracing metadata, and ensure L7 load balancing. Senior engineers manage schema evolution and observability because binary protocols fail opaquely without tooling."

## Quick self-check
- Can I draw the grpc path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
