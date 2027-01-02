# Anycast

> **Anycast** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Anycast announces the same IP address from multiple locations. The network routes a client to the 'nearest' (best route) location advertising that IP.

## Why you care (senior lens)
Anycast is used for DNS, CDNs, and global edge services to reduce latency and absorb DDoS. It improves availability but makes debugging location-specific behavior trickier.

## How it works, step by step
1. Multiple PoPs announce same IP prefix via BGP.
2. Internet routing selects path based on BGP attributes/topology.
3. Client traffic reaches nearest PoP.
4. If a PoP fails, route withdrawal shifts traffic to other PoPs.
5. Stateful services need care because path can change.

## Picture the flow
```mermaid
flowchart TD
  Nf78f1bd436["Same IP 1.1.1.1 announced by PoPs in Mumbai, Frankfurt, Virginia"]
  N2296c7b17f["User in India"]
  N39d49bc9de["BGP path"]
  Nd7f8f78ae7["Mumbai PoP"]
  Nfd929d69bd["Mumbai outage"]
  Na42aeb84a6["BGP withdraw"]
  N4f79356331["user reroutes to Frankfurt"]
  Nf78f1bd436 --> N2296c7b17f
  N2296c7b17f --> N39d49bc9de
  N39d49bc9de --> Nd7f8f78ae7
  Nd7f8f78ae7 --> Nfd929d69bd
  Nfd929d69bd --> Na42aeb84a6
  Na42aeb84a6 --> N4f79356331
```

## A concrete example
A DNS provider uses anycast so queries hit nearest resolver. During DDoS on one region, traffic is distributed globally and unhealthy PoP is withdrawn. For stateful TCP apps, they use anycast mainly at edge/L4 with resilient backends.

## Design decisions and trade-offs
- Great for stateless/edge services (DNS, CDN, WAF).
- Be careful with long-lived stateful connections across route shifts.
- Monitor per-PoP traffic/health and BGP announcements.
- Use traffic draining before PoP maintenance.

## Common mistakes (and how to avoid them)
- Assuming anycast gives perfect geographic latency for all ISPs.
- Stateful session breakage on route change.
- No per-PoP observability.
- BGP misannouncement causing global outage.

## Production checklist
- Define SLOs/alerts for anycast signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Per-PoP traffic, latency, error rate.
- BGP route/withdraw events.
- Catchment shifts during incidents.
- DDoS volume absorbed per PoP.

## Senior-level interview answer
"Anycast routes one IP to the nearest announcing location via BGP. I use it for global DNS/CDN edge to improve latency and resilience. Senior engineers monitor catchment, drain before maintenance, and avoid assuming anycast alone solves stateful failover."

## Quick self-check
- Can I draw the anycast path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
