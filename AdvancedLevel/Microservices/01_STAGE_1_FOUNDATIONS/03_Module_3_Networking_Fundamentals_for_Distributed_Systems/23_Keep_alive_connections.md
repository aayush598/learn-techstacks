# Keep alive connections

> **Keep alive connections** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Keep-alive reuses an existing connection for multiple requests/messages instead of closing it after one exchange. It can mean HTTP keep-alive, TCP keepalive probes, or application-level heartbeats.

## Why you care (senior lens)
Without keep-alive, systems pay repeated handshake costs and create connection churn. With it, they must manage idle timeouts, stale connections, and load balancer behavior.

## How it works, step by step
1. HTTP keep-alive: after response, connection remains open for next request (default in HTTP/1.1).
2. Client/server set idle timeout and max requests.
3. TCP keepalive: kernel sends probes on idle TCP connections to detect dead peers/NAT traversal.
4. Load balancers also have idle timeouts; shortest timeout wins.
5. Pools and proxies must align timeouts to avoid 'connection reset by peer'.

## Picture the flow
```text
HTTP/1.1 keep-alive:
Req1 -> Resp1 (connection open)
Req2 -> Resp2 (same connection)
... idle 60s > LB timeout 55s ...
LB closes silently -> next req gets reset -> client retries
```

## A concrete example
A service behind an AWS ALB saw intermittent 502s. ALB idle timeout was 60s; app keep-alive was 60s too. Race condition closed connections. Fix: set app keep-alive > LB timeout (e.g., 65s), enable retries for idempotent requests, and monitor resets.

## Design decisions and trade-offs
- Set app keep-alive idle > upstream LB idle timeout.
- Enable TCP keepalive for long-idle but important connections.
- Use connection pools with max lifetime.
- Monitor resets/timeouts by hop.

## Common mistakes (and how to avoid them)
- Mismatched timeouts causing random resets.
- Assuming keep-alive means healthy; dead peer may be half-open.
- Too many idle connections consuming memory/FDs.
- Disabling keep-alive and causing handshake storms.

## Production checklist
- Define SLOs/alerts for keep alive connections signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Connection reuse %, requests per connection.
- Connection resets/timeouts, 502/499 rates.
- Idle connection count, FD usage.
- Handshake rate (should be low relative to requests).

## Senior-level interview answer
"Keep-alive reuses connections to cut latency and churn. The senior detail is timeout alignment across client, proxy, LB, and server; misalignment causes flaky resets. I also use TCP keepalive/heartbeats for dead-peer detection and monitor reuse/reset rates."

## Quick self-check
- Can I draw the keep alive connections path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
