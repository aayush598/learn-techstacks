# Rate limiting

> **Rate limiting** · Module 8 — API Design and API Management

## The idea in plain words
Rate limiting caps how many requests a client, tenant, or IP can make in a time window, protecting the system from overload and enforcing fair use and quotas.

## Why you care
Without limits, one buggy client, runaway retry loop, or malicious actor can exhausting shared capacity and take down the API for everyone. Rate limiting is a core availability and monetization control.

## Common algorithms
| Algorithm | How | Trade-off |
| --- | --- | --- |
| Fixed window | Count per minute bucket | Simple; boundary bursts (2× in 1s across boundary) |
| Sliding window log | Timestamps in last window | Accurate; memory heavy |
| Sliding window counter | Weighted blend of current+prev | Accurate + cheap |
| Token bucket | Refill tokens at rate R, cap B | Allows controlled bursts; standard for APIs |
| Leaky bucket | Constant drain rate | Smooth output, no bursts |

## Picture the flow
```text
Request -> identify key (API key / tenant / IP) -> counter/token check in Redis
   -> allowed: forward | exceeded: 429 + Retry-After
```

## A concrete example
A token bucket of 100 tokens refilling at 10/s lets a tenant burst 100 requests then sustain 10 rps; excess gets `429 Too Many Requests` with `Retry-After`.

## Common mistakes
- Single global counter with no per-tenant key (one noisy neighbor throttles everyone).
- Non-atomic counters across multiple gateway instances (limits bypassed).
- Returning 429 without `Retry-After`, causing clients to retry immediately.

## What to watch (metrics)
- 429 rate by key, near-limit utilization, Redis latency, uneven distribution/skew.

## 30-second interview answer
"I use per-tenant token-bucket rate limiting backed by an atomic store (Redis/Lua or local+global hybrid), returning 429 with Retry-After. Keying per client avoids noisy-neighbor throttling, and I watch 429 rates to tune quotas."
