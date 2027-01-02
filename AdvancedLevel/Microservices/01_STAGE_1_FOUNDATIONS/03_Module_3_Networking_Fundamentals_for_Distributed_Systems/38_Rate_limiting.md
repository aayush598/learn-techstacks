# Rate limiting

> **Rate limiting** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Rate limiting restricts how many requests a client/user/IP/service can make in a time window. It protects systems from abuse, bugs, and overload.

## Why you care (senior lens)
Without rate limits, one noisy client or retry storm can exhaust shared resources. Rate limits enforce fairness and provide predictable failure (429) instead of collapse.

## How it works, step by step
1. Identify limit key (user, API key, IP, tenant, route).
2. Choose algorithm: fixed window, sliding window, token bucket, leaky bucket.
3. On request, increment/check counter or tokens.
4. If within limit, allow; else reject with 429 and Retry-After.
5. Distribute limits across nodes using Redis/shared store when needed.
6. Log and alert on limit hits.

## Picture the flow
```mermaid
flowchart TD
  N99a7083062["Token bucket: capacity 100, refill 10/sec"]
  N8b8ab17208["Burst of 80"]
  N21eccaf994["allowed (20 left)"]
  N7613f0afec["Burst of 30 more"]
  N8d7fd18f5a["20 allowed, 10 rejected 429"]
  N7c0142d4fd["After 1s refill"]
  N55c51bcdbb["10 tokens available"]
  N99a7083062 --> N8b8ab17208
  N8b8ab17208 --> N21eccaf994
  N21eccaf994 --> N7613f0afec
  N7613f0afec --> N8d7fd18f5a
  N8d7fd18f5a --> N7c0142d4fd
  N7c0142d4fd --> N55c51bcdbb
```

## A concrete example
A buggy client retried in a tight loop, sending 10k rps to login API. Gateway rate limit of 50 rps per IP returned 429 and protected auth DB. They also added per-user and global limits and monitored 429 spikes as abuse signal.

## Design decisions and trade-offs
- Use token/leaky bucket for burst + steady control.
- Return 429 with Retry-After; clients should backoff.
- Apply at edge and per-service as needed.
- Use fair per-tenant limits in multi-tenant systems.

## Common mistakes (and how to avoid them)
- Only global limit; one tenant can still starve others.
- No distributed coordination causing uneven limits.
- Hard drops without client guidance.
- Rate limiting internal critical control-plane incorrectly.

## Production checklist
- Define SLOs/alerts for rate limiting signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- 429 rate by key/route/tenant.
- Allowed vs throttled requests.
- Backend load reduction when throttling active.
- Top offending clients/keys.

## Senior-level interview answer
"Rate limiting caps request rates to protect availability and fairness. I use token-bucket style limits at gateway and service layers, key by tenant/user/IP, and return clear 429s. Senior engineers design limits with business tiers and ensure limits themselves are highly available and observable."

## Quick self-check
- Can I draw the rate limiting path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
