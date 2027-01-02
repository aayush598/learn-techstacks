# CDN

> **CDN** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
A CDN (Content Delivery Network) caches and serves content from edge locations close to users. It reduces latency, offloads origin, and can absorb traffic spikes and some attacks.

## Why you care (senior lens)
For global systems, CDN improves user latency and origin stability. It is essential for static assets and useful for cacheable APIs/media. Misconfigured caching can serve stale or private data.

## How it works, step by step
1. User request hits nearest edge/POP via DNS/Anycast.
2. Edge checks cache for key (URL + headers/variants).
3. Cache hit: return immediately.
4. Cache miss: edge fetches from origin, stores per cache policy, returns response.
5. Invalidation/purge/TTL refresh updates content.
6. Optional edge features: TLS, WAF, compression, image optimization.

## Picture the flow
```mermaid
flowchart TD
  N694d0a1057["User (India)"]
  N513860ebb2["CDN edge (Mumbai) cache HIT"]
  N8516a91e2f["fast response"]
  N91f61a73c9["User (US)"]
  N2ab6cda859["CDN edge (Virginia) cache MISS"]
  N7c49b153d4["origin"]
  N0fea6a13c5["cache"]
  Nee11cbb190["user"]
  N018d8b8645["Origin sees fewer requests and lower latency variance"]
  N694d0a1057 --> N513860ebb2
  N513860ebb2 --> N8516a91e2f
  N8516a91e2f --> N91f61a73c9
  N91f61a73c9 --> N2ab6cda859
  N2ab6cda859 --> N7c49b153d4
  N7c49b153d4 --> N0fea6a13c5
  N0fea6a13c5 --> Nee11cbb190
  Nee11cbb190 --> N018d8b8645
```

## A concrete example
An ecommerce site serves product images and JS bundles via CDN. Origin CPU drops 70%. During sale, CDN absorbs burst. A bug: personalized page cached publicly; fix was `Cache-Control: private, no-store` for user-specific responses.

## Design decisions and trade-offs
- Cache only safe-to-cache content; explicit Cache-Control.
- Use versioned asset URLs for immutable caching.
- Protect origin with origin shield/authenticated origin pulls.
- Plan purge strategy and stale-while-revalidate where safe.

## Common mistakes (and how to avoid them)
- Caching personalized/private responses publicly.
- No cache-busting for static assets.
- Origin not protected; bypass allows origin overload.
- Long TTLs without purge plan for urgent fixes.
- Ignoring query/header cache key variance.

## Production checklist
- Define SLOs/alerts for cdn signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Cache hit ratio, origin offload.
- Edge vs origin latency.
- 4xx/5xx at edge/origin, purge/invalidation rate.
- Bandwidth egress and origin request rate.

## Senior-level interview answer
"A CDN moves content closer to users and shields origin. I use aggressive immutable caching for static assets and strict cache rules for dynamic content. Senior engineers focus on cache correctness, origin protection, and observability (hit ratio, origin load) because bad caching is a high-impact correctness bug."

## Quick self-check
- Can I draw the cdn path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
