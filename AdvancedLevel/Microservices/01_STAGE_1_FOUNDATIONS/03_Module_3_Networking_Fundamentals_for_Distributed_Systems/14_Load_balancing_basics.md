# Load balancing basics

> **Load balancing basics** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Load balancing distributes requests across multiple healthy backends to improve availability and scale. It can operate at L4 (TCP/UDP) or L7 (HTTP/gRPC) and should include health checks and failover.

## Why you care (senior lens)
A single instance is a single point of failure and a capacity limit. Load balancers enable horizontal scaling, rolling deploys, and resilience, but they add a critical component that must itself be reliable and observable.

## How it works, step by step
1. Clients send traffic to LB VIP/DNS.
2. LB maintains backend pool and health status.
3. It selects a backend (round robin, least connections, hash, weighted).
4. It forwards request (proxy) or redirects/returns (DNS-based).
5. Unhealthy backends are removed; healthy ones added back.
6. Metrics/logs capture latency, errors, backend health.

## Picture the flow
```mermaid
flowchart TD
  N0f558243fb["Clients"]
  N101f339c70["LB (vip.api.internal)"]
  N00ddfa983f["/health ok: (app-1, app-2, app-3)"]
  Ncd29d6027d["Request 1"]
  N5d24f63865["app-1"]
  Nb644a66f64["Request 2"]
  N8d1ca3632e["app-2"]
  N53abe3302c["app-3 fails health"]
  N27d4e1b7c1["removed from pool"]
  N0f558243fb --> N101f339c70
  N101f339c70 --> N00ddfa983f
  N00ddfa983f --> Ncd29d6027d
  Ncd29d6027d --> N5d24f63865
  N5d24f63865 --> Nb644a66f64
  Nb644a66f64 --> N8d1ca3632e
  N8d1ca3632e --> N53abe3302c
  N53abe3302c --> N27d4e1b7c1
```

## A concrete example
Three checkout instances sit behind an ALB. One instance starts returning 500 due to bad deploy. ALB health checks fail and stop routing to it; users see minimal errors during rollout. Without LB, the bad node would take full traffic.

## Design decisions and trade-offs
- Use health checks that reflect real readiness.
- L7 for routing/auth/header decisions; L4 for raw performance/protocols.
- Make LB highly available (multi-AZ) and monitor it.
- Combine with autoscaling and timeouts/retries.

## Common mistakes (and how to avoid them)
- Health checks too shallow (process up but dependency down) or too deep (flapping).
- No timeout/retry budget causing retry storms.
- Single LB zone/instance.
- Sticky sessions hiding imbalance/stateful bugs.
- Ignoring uneven load from hashing hot keys.

## Production checklist
- Define SLOs/alerts for load balancing basics signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Backend healthy/unhealthy count.
- LB 4xx/5xx, target 5xx, latency p95/p99.
- Active connections, request rate, spillover/rejects.
- Backend response time distribution.

## Senior-level interview answer
"Load balancing spreads traffic across healthy backends for scale and HA. I choose L4 vs L7 by need, use meaningful health checks, set timeouts, and monitor both LB and backend signals. Senior engineers treat LB as critical infra: multi-AZ, capacity-tested, and safe under deploys and failures."

## Quick self-check
- Can I draw the load balancing basics path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
