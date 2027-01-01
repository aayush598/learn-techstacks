# Gateway bottlenecks

> **Gateway bottlenecks** · Module 8 — API Design and API Management

## The idea in plain words
Gateway bottlenecks are the limits that cap gateway throughput or inflate latency — CPU (TLS/JSON), connection limits, synchronous auth calls, rate-limit store latency, or oversized payloads.

## Why you care
Because every request crosses the gateway, a small per-request overhead becomes a fleet-wide ceiling at scale. Identifying the bottleneck tells you whether to tune, scale, or offload.

## Common bottlenecks
1. **TLS handshakes:** CPU-heavy; mitigate with connection reuse, session resumption, and hardware/accelerated TLS.
2. **JSON parsing / transformations:** expensive at high RPS; keep transformations minimal or offload.
3. **Synchronous AuthN/quota calls:** per-request Redis/JWKS calls add RTT; cache locally with bounded staleness.
4. **Connection/pool limits:** too-small upstream or client connection pools queue requests.
5. **Payload size:** large bodies consume memory and bandwidth (enforce limits, stream).
6. **Single-threaded event loop / thread pool exhaustion** under blocking work.

## Picture the flow
```text
Profile gateway: TLS CPU | transform CPU | auth RTT | pool wait | memory/conns
   -> relieve: reuse/cache/scale/bound payloads -> re-measure p99 + max RPS
```

## A concrete example
A gateway caps at 20k RPS because each request makes a synchronous Redis call for rate limiting; local in-memory quota caching with periodic sync raises capacity to 80k RPS.

## Common mistakes
- Scaling gateway replicas without fixing a shared downstream bottleneck (Redis, DB).
- Doing heavy body transformations inline at high RPS.
- Ignoring connection pool sizing to upstreams, causing queueing under bursts.

## What to watch (metrics)
- CPU by phase (TLS, parse, policy), auth/quota latency, pool wait time, max RPS, p99 latency.

## 30-second interview answer
"I profile the gateway by phase — TLS, transforms, auth/quota calls, pool wait, memory — then relieve the true cap with connection reuse, local auth/quota caches, bounded payloads, and horizontal scaling, watching p99 as I go."
