# Service discovery mechanisms

> **Service discovery mechanisms** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Service discovery mechanisms are the concrete ways systems locate services: DNS-based, registry-based (Consul/Eureka), Kubernetes endpoints, or mesh control plane. Each has trade-offs in freshness, complexity, and failure modes.

## Why you care (senior lens)
Choosing a mechanism affects rollout safety, cache staleness, and client behavior. Senior engineers align mechanism with platform and consistency needs.

## How it works, step by step
1. DNS-based: client resolves name to IPs; simple, cache/TTL concerns.
2. Registry-based: services register; clients query or watch registry.
3. K8s native: Service DNS + EndpointSlices updated by control plane.
4. Sidecar/mesh: proxy gets xDS/route updates from control plane.
5. Client-side vs server-side discovery determines who balances.

## Picture the flow
```mermaid
flowchart TD
  N77287230ea["Client-side: app queries registry"]
  N2dae72b122["gets instances"]
  N505a3bde36["balances"]
  Ne687e924be["Server-side: app calls LB/DNS VIP"]
  N4d86a0c0ac["LB discovers backends"]
  N0a046a2a69["Mesh: app calls localhost sidecar"]
  N92537e2c3f["sidecar has discovery config"]
  N77287230ea --> N2dae72b122
  N2dae72b122 --> N505a3bde36
  N505a3bde36 --> Ne687e924be
  Ne687e924be --> N4d86a0c0ac
  N4d86a0c0ac --> N0a046a2a69
  N0a046a2a69 --> N92537e2c3f
```

## A concrete example
A VM-based platform used Consul DNS with short TTLs for quick failover. A Kubernetes platform used ClusterIP + CoreDNS and readiness-gated endpoints. Same goal, different mechanism aligned to platform primitives.

## Design decisions and trade-offs
- Prefer platform-native mechanism.
- For dynamic fleets, use health-aware discovery with watch updates.
- Understand cache behavior at every layer.
- Keep fallback for discovery outage.

## Common mistakes (and how to avoid them)
- Custom discovery when platform provides one.
- Ignoring TTL/cache staleness.
- No health gating.
- Registry as SPOF without HA.

## Production checklist
- Define SLOs/alerts for service discovery mechanisms signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Lookup latency/error, stale endpoint rate.
- Registry/endpoint update lag.
- Healthy endpoint counts.
- Client connection failures after scale events.

## Senior-level interview answer
"Discovery mechanisms include DNS, registries, K8s endpoints, and mesh xDS. I pick the simplest mechanism native to the platform and design for freshness and failure. Senior engineers care about update propagation lag and stale-cache behavior during deploys."

## Quick self-check
- Can I draw the service discovery mechanisms path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
