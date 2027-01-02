# Connection pools

> **Connection pools** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
A connection pool keeps a set of open connections ready for reuse instead of creating a new connection per request. It reduces handshake overhead and controls resource usage.

## Why you care (senior lens)
In distributed systems, connection setup (TCP/TLS/auth) is expensive and connection limits are real (DBs, proxies, kernels). Poor pool settings cause latency spikes, exhaustion, or overload.

## How it works, step by step
1. App asks pool for connection.
2. If idle connection available, reuse it.
3. If none and under max, create new connection (TCP/TLS/auth).
4. If at max, wait up to timeout or fail fast.
5. After use, return connection to pool; validate/evict stale ones.
6. Health checks/idle timeouts keep pool clean.

## Picture the flow
```mermaid
flowchart TD
  Nb134a801a1["Requests"]
  N27f92fa2a3["Pool(max=50)"]
  N08f162f1e4["idle: 10 conns"]
  N9505fbee4d["reuse immediately"]
  N111668def5["burst: create up to 50"]
  N60dfd28702["&gt;50: queue (bounded)"]
  Ne8caf4f5d1["timeout if wait too long"]
  Na736266279["DB/proxy sees stable 0-50 connections, not 1000/sec new handshakes"]
  Nb134a801a1 --> N27f92fa2a3
  N27f92fa2a3 --> N08f162f1e4
  N08f162f1e4 --> N9505fbee4d
  N9505fbee4d --> N111668def5
  N111668def5 --> N60dfd28702
  N60dfd28702 --> Ne8caf4f5d1
  Ne8caf4f5d1 --> Na736266279
```

## A concrete example
A service without pooling opened a new TLS connection per request, adding 40ms and exhausting ephemeral ports. Adding an HTTP client pool and DB pool capped connections at 100, cut p99 latency, and prevented DB overload. They also set idle timeout below NAT/LB timeout.

## Design decisions and trade-offs
- Size pools based on backend capacity (Little's Law).
- Set acquire timeout, idle timeout, max lifetime.
- Validate connections before use ('test on borrow' where cheap).
- Use separate pools per backend/priority.

## Common mistakes (and how to avoid them)
- Unbounded pools overwhelming backends.
- Max too small causing queueing/timeouts under load.
- Idle timeout higher than LB/NAT causing stale connections.
- No metrics on pool wait/saturation.
- Sharing one pool for critical and bulk traffic.

## Production checklist
- Define SLOs/alerts for connection pools signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Pool active/idle/waiting counts.
- Connection acquire time, acquire timeouts.
- Connection create/close rate, errors.
- Backend connection saturation/rejections.

## Senior-level interview answer
"Connection pools amortize connection setup and cap concurrency. I size them from backend limits and latency math, set acquire/idle/max-life timeouts, and monitor waiting. Senior engineers treat pool sizing as backpressure: too big melts dependencies, too small self-inflicts queues."

## Quick self-check
- Can I draw the connection pools path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
