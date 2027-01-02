# HTTP and HTTPS

> **HTTP and HTTPS** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
HTTP is an application protocol for request/response semantics (method, path, headers, status, body). HTTPS is HTTP over TLS, providing encryption, integrity, and server authentication (and optionally client auth).

## Why you care (senior lens)
Microservices APIs, gateways, browsers, and health checks all speak HTTP(S). Understanding status codes, headers, timeouts, TLS, and connection reuse is essential for reliability and security at scale.

## How it works, step by step
1. Client resolves host and opens TCP (and TLS for HTTPS).
2. Client sends request: method, path, headers, body.
3. Server processes and returns status, headers, body.
4. HTTP/1.1 reuses keep-alive connections; HTTP/2 multiplexes streams; HTTP/3 uses QUIC.
5. HTTPS: TLS handshake verifies cert, negotiates cipher, establishes keys before HTTP data.
6. Caching/compression/content negotiation happen via headers.

## Picture the flow
```mermaid
flowchart TD
  Ne1323c0e3c["GET /v1/orders/42 HTTP/2"]
  N042efe319c["Host: api.internal"]
  N751dc024e4["Authorization: Bearer ..."]
  N3c3f2943d4["200 OK"]
  N8ac9fa6f68["content-type: application/json"]
  N99b947c87a["('id':42,'status':'paid')"]
  N748045bd70["Over HTTPS: cert validates api.internal; payload encrypted on wire"]
  Ne1323c0e3c --> N042efe319c
  N042efe319c --> N751dc024e4
  N751dc024e4 --> N3c3f2943d4
  N3c3f2943d4 --> N8ac9fa6f68
  N8ac9fa6f68 --> N99b947c87a
  N99b947c87a --> N748045bd70
```

## A concrete example
A service returned 200 with HTML error page due to misroute, breaking JSON clients. Another incident: TLS cert expired, causing all HTTPS calls to fail. Fix: strict content-type checks, cert expiry monitoring, SLOs by status code class, and automated cert rotation.

## Design decisions and trade-offs
- Use HTTPS everywhere; HSTS at edge.
- Set explicit timeouts, retries with idempotency, and bounded payloads.
- Use correct status codes and idempotent methods.
- Prefer HTTP/2/gRPC for internal multiplexing where appropriate.

## Common mistakes (and how to avoid them)
- Treating all 200s as success without schema validation.
- No timeouts causing thread/connection exhaustion.
- Retrying non-idempotent POSTs blindly.
- TLS cert expiry/untrusted CA surprises.
- Mixing HTTP/1.1 assumptions with HTTP/2/3 behavior.

## Production checklist
- Define SLOs/alerts for http and https signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Request rate, latency p50/p95/p99.
- 2xx/4xx/5xx rates by route.
- TLS handshake failures, cert expiry days.
- Connection reuse rate, request/response size.

## Senior-level interview answer
"HTTP defines web semantics; HTTPS protects them with TLS. At senior level I focus on clear API contracts, correct status semantics, strict timeouts, safe retries, observability per route, and automated cert management. Most outages are timeout/misconfigured status/cert issues, not 'HTTP itself'."

## Quick self-check
- Can I draw the http and https path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
