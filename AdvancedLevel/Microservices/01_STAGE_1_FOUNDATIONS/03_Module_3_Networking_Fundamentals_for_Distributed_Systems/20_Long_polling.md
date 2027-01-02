# Long polling

> **Long polling** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Long polling is a technique where the client makes an HTTP request and the server holds it open until data is available or timeout occurs, then the client immediately reconnects.

## Why you care (senior lens)
It simulates server push over plain HTTP and is simpler than WebSockets for some environments. It's less efficient at high scale due to repeated requests and held connections.

## How it works, step by step
1. Client sends HTTP request for updates.
2. Server waits until event occurs or timeout (e.g., 30s).
3. Server responds with new data or empty timeout response.
4. Client immediately issues next request.
5. Server tracks pending long-poll requests per client/resource.

## Picture the flow
```mermaid
flowchart TD
  N577d706882["Client"]
  Ndd1b41124b["GET /updates?since=100 (hangs)"]
  N91fbc54516["... event arrives ..."]
  N9aa1b03934["Server"]
  N421f2402b3["200 (events:(...), next=105)"]
  N9c77879c3e["GET /updates?since=105 (hangs again)"]
  N577d706882 --> Ndd1b41124b
  Ndd1b41124b --> N91fbc54516
  N91fbc54516 --> N9aa1b03934
  N9aa1b03934 --> N421f2402b3
  N421f2402b3 --> N577d706882
  N577d706882 --> N9c77879c3e
```

## A concrete example
A notification service supports browsers behind restrictive proxies that block WebSockets. Long polling delivers notifications within seconds. At scale they move to SSE/WebSockets, but long polling remains fallback.

## Design decisions and trade-offs
- Use as fallback when WebSockets/SSE unavailable.
- Set reasonable server timeout and client retry/backoff.
- Make responses idempotent using cursors/sequence IDs.
- Monitor held-connection load.

## Common mistakes (and how to avoid them)
- Holding connections without timeout limits.
- No cursor/offset causing duplicate or missed events.
- Thundering herd reconnects after timeout.
- Using for very high-frequency updates (inefficient).
- Ignoring proxy/load balancer idle timeout.

## Production checklist
- Define SLOs/alerts for long polling signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Held request count, request duration distribution.
- Reconnect rate, timeout rate.
- Event delivery latency.
- Server thread/connection saturation.

## Senior-level interview answer
"Long polling holds an HTTP request until data or timeout, then client reconnects. I use it as a compatibility fallback, with cursors, timeouts, and jittered reconnects. Senior engineers prefer SSE/WebSockets for sustained realtime but keep long polling pragmatic for constrained clients."

## Quick self-check
- Can I draw the long polling path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
