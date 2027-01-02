# Service endpoints

> **Service endpoints** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Service endpoints are the network address/URL where a service is reachable (IP:port, DNS name, URL, VIP). In Kubernetes, Endpoints/EndpointSlices track ready pod IPs behind a Service.

## Why you care (senior lens)
Stable endpoints decouple clients from changing instance IPs. Incorrect endpoint management causes traffic to dead pods or blackholes.

## How it works, step by step
1. Service gets stable endpoint (ClusterIP/DNS/VIP).
2. Backend instances register/deregister.
3. Health/readiness gates endpoint membership.
4. Client resolves endpoint and connects.
5. Load balancing distributes across endpoints.

## Picture the flow
```mermaid
flowchart TD
  N4bfb7f6fa1["K8s Service payments"]
  N857637ba8b["ClusterIP 10.96.0.20:80"]
  Ne82bebb5fa["EndpointSlice: 10.244.1.5:8080 ready, 10.244.2.6:8080 ready"]
  Nd581829f5c["Pod not ready removed from endpoints automatically"]
  N4bfb7f6fa1 --> N857637ba8b
  N857637ba8b --> Ne82bebb5fa
  Ne82bebb5fa --> Nd581829f5c
```

## A concrete example
During rollout, new pods became ready and were added to endpoints; old pods removed after termination. A bad readiness probe removed a healthy pod, causing capacity drop. Monitoring endpoint count caught it.

## Design decisions and trade-offs
- Use stable DNS/VIP endpoints for clients.
- Gate endpoints by readiness.
- Monitor endpoint count vs desired replicas.
- Support graceful deregistration.

## Common mistakes (and how to avoid them)
- Clients caching stale endpoints.
- No readiness gating.
- Manual endpoint updates without automation.
- Exposing unstable pod IPs directly.

## Production checklist
- Define SLOs/alerts for service endpoints signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Ready endpoint count, changes/churn.
- Requests to dead endpoints (connect refused).
- DNS resolution for service endpoints.
- Endpoint update latency.

## Senior-level interview answer
"Service endpoints are stable access points backed by dynamic healthy instances. I rely on platform endpoint controllers and readiness gates, and monitor endpoint churn/count. Senior engineers ensure clients handle endpoint refresh gracefully."

## Quick self-check
- Can I draw the service endpoints path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
