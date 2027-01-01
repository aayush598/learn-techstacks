# Rate Limiter — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Cap the rate of requests from a client, tenant, or to a dependency using algorithms like token bucket or sliding window, rejecting excess with 429.

## Plain-English explanation (read this first)
Rate limiting caps how many requests a client, API key, or tenant may make in a time window. Excess calls get HTTP 429 with a `Retry-After` hint. It protects shared capacity from abuse and noisy neighbors — unlike load shedding, which protects a server that is already overloaded right now.

## How it works — step by step
1. Choose the identity key: IP, API key, user, tenant, or endpoint.
2. Pick an algorithm: token bucket for controlled bursts, sliding window for smoother limits.
3. Enforce client quotas at the edge and adaptive capacity limits inside services.
4. Return 429 with Retry-After and expose rate-limit headers.
5. Use atomic Redis/Lua counters across instances; document fail-open vs fail-closed.

## Picture
```plaintext
Client requests -> [Rate Limiter: token bucket per client/API key]
   tokens refill at r/sec, bucket capacity b (burst)
   token available -> allow; empty -> 429 + Retry-After
   External: Gateway quota | Internal: per-tenant + per-dependency budget
```
```mermaid
flowchart LR
  C[Client / Tenant] --> RL{Rate Limiter
Token Bucket}
  RL -->|token available| S[Protected Service]
  RL -->|empty| R[429 Too Many Requests
+ Retry-After]
  RL -.->|atomic state| ST[(Redis Lua / local quota)]
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Token bucket | Tokens refill at a fixed rate; requests spend tokens; allows bursts. |
| Leaky bucket | Queues requests and drains them at a fixed rate. |
| Fixed window | N requests per calendar minute; boundary burst problem. |
| Sliding window log | Stores timestamps for exact recent-window counting. |
| Sliding window counter | Weighted approximation of previous + current window. |
| Burst capacity | Bucket size — how big a short spike is allowed. |
| Refill rate | Sustained requests/second permitted. |
| 429 Too Many Requests | Standard response for quota/throttle rejection. |
| Distributed counter | Shared atomic counter (e.g. Redis) across gateways. |
| Quota vs throttling | Business contract vs transient protection. |

## Quick comparison

| Algorithm | Token Bucket | Fixed Window | Sliding Window Log/Counter | Principal call |
|---|---|---|---|---|
| Burst | Controlled (capacity b) | 2x at boundaries | Smooth | Token bucket for API quotas |
| Memory | O(keys) | O(keys) | O(keys × requests) for log | Counter for approximate sliding |
| Accuracy | Exact average + burst | Approximate at edges | High | Choose by quota strictness |

## Rules you must not break
- Excess requests are rejected deterministically with 429 + Retry-After, never silently queued indefinitely.
- Limiter failure mode is deliberate (fail-open for availability vs fail-closed for strict quota/billing).
- Limits are keyed on authenticated identity where available, not just IP.

## Numbers and limits to remember
- Token bucket example: r=100 req/s, b=200 → sustained 100 RPS with up to 200-request burst; refill continuously rather than resetting at minute boundaries.
- Distributed limiter overhead: Redis Lua round trip ~0.5-2ms intra-AZ; local token bucket adds <0.1ms but permits up to N_instances × burst.
- Layered quotas: external client limit 1000 RPS → gateway total 50k RPS → per-tenant internal budget 200 RPS → per-dependency concurrency cap.

## What breaks in production (and the fix)
- **Limiter becomes a SPOF:** Every request calls Redis for quota; a Redis outage either blocks all traffic (fail-closed) or removes all limits (fail-open). *Fix:* Decide fail-open vs fail-closed per quota type; use local fallback buckets with synced rates and multi-AZ Redis.
- **Boundary burst:** Fixed-window counters reset at :00, doubling traffic for a second and stressing the backend. *Fix:* Token bucket or sliding-window counter instead of fixed window.
- **Wrong key = unfairness:** Limiting by NAT IP blocks all users behind one corporate proxy, or a single authenticated tenant bypasses limits by rotating IPs. *Fix:* Key on authenticated principal/tenant/API key first; IP only as unauthenticated fallback.

## What to measure
- rate_limit_rejections_total and rejected_ratio by client/key/route.
- token_bucket_available_tokens (detects chronic saturation).
- limiter_backend_latency_p99 and limiter_fail_open_total.
- protected_resource_utilization during rejection events (proves limits protect capacity).

## Security and privacy in plain words
- Rate limiting is the primary defense against credential stuffing, scraping, brute-force auth, and application-layer DoS — apply strict limits on login, token refresh, and expensive endpoints.
- Never trust client-supplied identifiers for quota keys; derive them from verified authentication to prevent quota evasion.

## Real-world examples
1. Kong, Envoy, and AWS API Gateway implement token-bucket/sliding-window quotas at the edge; Redis + Lua scripts are the standard exact distributed counter pattern.
2. GitHub, Stripe, and Twilio expose per-key rate limits with `Retry-After`/rate-limit headers so clients can self-throttle, while enforcing stricter internal budgets on expensive operations.

## Fast interview answers

### Q1. How is rate limiting different from load shedding and bulkheads?

**Answer:** A rate limiter caps requests per unit time (long-term arrival rate, often per client/quota). A bulkhead caps concurrent in-flight work (resource protection per dependency). Load shedding drops low-priority work when the *server* is already overloaded. They complement each other: quota at the edge, bulkheads for dependencies, adaptive shedding under stress.

### Q2. How do you implement exact distributed rate limiting without making Redis a SPOF?

**Answer:** Use an atomic Redis Lua script (check + decrement in one operation) across a multi-AZ Redis cluster with a bounded timeout; on Redis unavailability, fall back to per-instance local token buckets at rate/N so limits degrade gracefully instead of blocking or vanishing entirely. Choose fail-closed only for billing/quota contracts where over-serving is unacceptable.

### Q3. Why is token bucket usually preferred over fixed window?

**Answer:** Fixed window allows nearly 2× the limit across a window boundary (end of one minute + start of the next), which can spike backend load. Token bucket refills continuously with a bounded burst capacity b, giving predictable average rate and controlled bursts — better aligned with both API quotas and backend protection.

## Mistakes to avoid
- Fixed-window counters causing boundary bursts.
- Keying limits on IP for authenticated traffic or trusting client-supplied IDs.
- Letting the limiter's shared store hard-block all traffic when it fails.

## 1-minute sign-off checklist
- [ ] Algorithm chosen (token bucket default) with rate and burst capacity defined.
- [ ] Keys derived from verified identity/tenant; weighted cost for expensive ops.
- [ ] Distributed atomicity approach and fail-open/closed behavior documented.
- [ ] 429 + Retry-After returned; quota vs shedding distinguished.
- [ ] Rejection ratio, token availability, and limiter latency instrumented.
