# DNS and DNS resolution

> **DNS and DNS resolution** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
DNS maps human names to records like IP addresses (A/AAAA), aliases (CNAME), or service endpoints (SRV). DNS resolution is the process of querying caches/resolvers/authoritative servers to get that answer.

## Why you care (senior lens)
Every service call often starts with DNS. Stale caches, bad TTLs, missing records, or resolver outages can break everything even when services are healthy. Senior engineers treat DNS as a latency, availability, and traffic-control dependency.

## How it works, step by step
1. Client checks local cache/hosts.
2. Stub resolver asks recursive resolver (VPC/Corp DNS).
3. Recursive resolver checks cache; if miss, walks hierarchy: root -> TLD -> authoritative.
4. Authoritative returns record with TTL.
5. Resolver caches answer and returns to client.
6. Client connects to returned IP(s); may retry/failover based on policy.

## Picture the flow
```mermaid
flowchart TD
  Nd2a57dc1d8["app"]
  N3f8d00d883["/etc/hosts? no"]
  Ne01f09c0cb["recursive resolver"]
  N33ccd665ba["resolver cache miss"]
  N06b6411284["root(.)"]
  N9f86307a00[".com"]
  Nf2f4ba54ad["authoritative for api.example.com"]
  Nb27a286f2b["returns A 10.0.2.15 TTL=30"]
  N80e54ad79c["app connects to 10.0.2.15:443 (cached for 30s)"]
  Nd2a57dc1d8 --> N3f8d00d883
  N3f8d00d883 --> Nd2a57dc1d8
  Nd2a57dc1d8 --> Ne01f09c0cb
  Ne01f09c0cb --> N33ccd665ba
  N33ccd665ba --> N06b6411284
  N06b6411284 --> N9f86307a00
  N9f86307a00 --> Nf2f4ba54ad
  Nf2f4ba54ad --> Nb27a286f2b
  Nb27a286f2b --> N80e54ad79c
```

## A concrete example
During deploy, new pods got new IPs but clients kept using old IPs for 5 minutes due to TTL=300 and client-side caching. Traffic hit dead pods. Fix: lower TTL before migrations, use load balancers/service discovery, and ensure clients respect TTL.

## Design decisions and trade-offs
- Use low TTL for changing endpoints, higher for stable records.
- Prefer CNAME/alias to stable LBs over hard-coded A records.
- Run redundant resolvers; monitor SERVFAIL/NXDOMAIN spikes.
- Understand client-side caching (JVM, libc, sidecars) may ignore TTL.

## Common mistakes (and how to avoid them)
- Assuming TTL is always respected by apps/runtimes.
- Single resolver dependency.
- No health-aware DNS for failover or naive failover without capacity planning.
- Using CNAME at zone apex (not allowed).
- Forgetting negative caching (NXDOMAIN) effects.

## Production checklist
- Define SLOs/alerts for dns and dns resolution signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- DNS lookup latency p95/p99.
- NXDOMAIN/SERVFAIL/timeout rates.
- Cache hit ratio.
- Record change propagation time observed by clients.

## Senior-level interview answer
"DNS resolves names to records via cached recursive lookups. It's on the critical path and often cached at multiple layers. I design with appropriate TTLs, redundant resolvers, health-aware endpoints, and load balancers for churn. In incidents I check whether failure is lookup, stale answer, or downstream IP reachability."

## Quick self-check
- Can I draw the dns and dns resolution path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
