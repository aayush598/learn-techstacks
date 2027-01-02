# Internal DNS

> **Internal DNS** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Internal DNS resolves private service names inside an organization/cluster (e.g., `payments.svc.cluster.local`, `db.internal`). It is separate from public DNS and often integrated with service discovery.

## Why you care (senior lens)
Microservices depend on internal names for decoupling. Wrong internal DNS causes cascading failures across services. Senior engineers manage zones, TTLs, split-horizon, and resolver reliability.

## How it works, step by step
1. Service registers name with internal DNS (or platform does).
2. Client queries internal resolver (CoreDNS/VPC DNS).
3. Resolver returns private IP/record based on zone rules.
4. Split-horizon may return different answers internally vs publicly.
5. TTL/caching controls freshness; health-aware answers improve failover.

## Picture the flow
```mermaid
flowchart TD
  Ndcc0caa975["pod"]
  Nc12a5d6aa2["CoreDNS: payments.default.svc.cluster.local"]
  Nba44b45f0b["CoreDNS"]
  N661ff73042["returns ClusterIP 10.96.0.15"]
  Nbf3110fb30["pod connects to 10.96.0.15:443"]
  N6a8d26125e["Public DNS for payments.example.com is separate (external LB)"]
  Ndcc0caa975 --> Nc12a5d6aa2
  Nc12a5d6aa2 --> Nba44b45f0b
  Nba44b45f0b --> N661ff73042
  N661ff73042 --> Nbf3110fb30
  Nbf3110fb30 --> N6a8d26125e
```

## A concrete example
A service moved namespaces; old DNS name still cached by some clients. They used CNAME alias during migration, lowered TTL, and monitored NXDOMAIN. Split-horizon DNS gave internal clients private IP and public clients public LB.

## Design decisions and trade-offs
- Keep internal zones private and scoped.
- Use split-horizon when same name needs different internal/external answers.
- Automate records from service registry.
- Set TTLs appropriate to churn.

## Common mistakes (and how to avoid them)
- Mixing public/private records accidentally exposing internals.
- Stale records after migrations.
- Single DNS resolver dependency.
- No monitoring for internal NXDOMAIN/SERVFAIL.

## Production checklist
- Define SLOs/alerts for internal dns signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Internal DNS latency, SERVFAIL/NXDOMAIN.
- Cache hit rate, stale answer incidents.
- Resolver health/CPU/memory (CoreDNS).
- Record drift vs service registry.

## Senior-level interview answer
"Internal DNS provides private name resolution for services. I run redundant resolvers, automate records, use split-horizon where needed, and tune TTLs for change rate. Senior engineers treat DNS as critical infra with SLOs because every call depends on it."

## Quick self-check
- Can I draw the internal dns path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
