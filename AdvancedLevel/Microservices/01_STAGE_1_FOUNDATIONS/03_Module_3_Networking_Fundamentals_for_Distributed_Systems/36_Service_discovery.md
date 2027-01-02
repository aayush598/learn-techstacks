# Service discovery

> **Service discovery** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Service discovery lets services find each other dynamically as instances scale, move, or restart. Instead of hardcoding IPs, clients query a registry/DNS/control plane for healthy endpoints.

## Why you care (senior lens)
In microservices and Kubernetes, instance IPs are ephemeral. Discovery prevents stale-endpoint failures and enables scaling, rolling deploys, and failover.

## How it works, step by step
1. Service instances register (self-register or platform registers).
2. Registry stores instance address/port/metadata/health.
3. Client queries registry/DNS or receives updates (watch/subscribe).
4. Client load balances across healthy instances.
5. Health checks remove unhealthy instances.
6. Deregistration/TTL cleans stale entries.

## Picture the flow
```mermaid
flowchart TD
  N4e8d35f083["service-a instances: 10.0.1.10:8080 healthy, 10.0.1.11:8080 healthy"]
  N79dc37c08a["registry/DNS"]
  N60d4308466["returns healthy endpoints"]
  N62608e08ad["client"]
  N693270446f["load balance"]
  N81cf5cca11["10.0.1.10"]
  N9a00a10e8d["10.0.1.11 fails health"]
  Nb07286ebbb["removed"]
  N4e8d35f083 --> N79dc37c08a
  N79dc37c08a --> N60d4308466
  N60d4308466 --> N62608e08ad
  N62608e08ad --> N693270446f
  N693270446f --> N81cf5cca11
  N81cf5cca11 --> N9a00a10e8d
  N9a00a10e8d --> Nb07286ebbb
```

## A concrete example
Kubernetes Services provide discovery via DNS (`payments.default.svc.cluster.local`) and endpoints. When a pod dies, endpoints update and traffic stops going to dead pod. Without this, clients would keep calling stale pod IPs.

## Design decisions and trade-offs
- Use platform-native discovery when possible (K8s DNS/Services).
- Health checks must reflect readiness.
- Prefer DNS+LB or mesh discovery over custom brittle logic.
- Handle stale cache with retries and short TTLs where needed.

## Common mistakes (and how to avoid them)
- Hardcoded IPs/endpoints.
- Stale discovery cache after scale-down.
- Health check not matching real readiness.
- No fallback when registry unavailable.

## Production checklist
- Define SLOs/alerts for service discovery signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Discovery lookup latency/errors.
- Number of healthy endpoints per service.
- Stale endpoint hit rate (5xx/connection refused).
- Registration/deregistration churn.

## Senior-level interview answer
"Service discovery maps logical service names to healthy dynamic endpoints. I rely on platform primitives (K8s DNS/endpoints) or mesh, ensure readiness-driven health, and monitor stale-endpoint errors. Senior engineers design for endpoint churn without client-visible outages."

## Quick self-check
- Can I draw the service discovery path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
