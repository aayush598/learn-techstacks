# Circuit Breaker — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Stop calling a failing dependency for a bounded cooling-off period after its failure rate crosses a threshold, and probe cautiously for recovery.

## Plain-English explanation (read this first)
If a dependency is failing and you keep calling it, you burn threads and timeouts until your own service collapses. A circuit breaker is like an electrical fuse: after enough failures it 'opens' and rejects calls immediately (or serves a fallback). After a cooldown it lets a few 'half-open' test requests through; if those succeed, it closes again.

## How it works — step by step
1. Wrap every dependency in its own breaker with a sliding-window metric.
2. Open when failure rate or slow-call rate crosses threshold with enough request volume.
3. While open, fail fast or use a fallback — never queue waiting requests.
4. After the cooldown, allow limited half-open probes with jitter so recovery is not synchronized.
5. Close on probe success, reopen on failure; alert on every state transition.

## Picture
```plaintext
CLOSED --failureRate > threshold (minCalls met)--> OPEN
  ^                                                   |
  | success in HALF_OPEN                    waitDurationInOpenState
  |                                                   v
  +-------------- HALF_OPEN <-------------------------+
         (bounded trial requests; any failure -> OPEN)
Call path: Request -> Timeout -> Breaker -> Bulkhead -> Dependency (else fallback)
```
```mermaid
flowchart LR
  R[Request] --> B{Circuit Breaker
State}
  B -->|CLOSED / HALF_OPEN probe| D[Dependency Call]
  B -->|OPEN or not permitted| F[Bounded Fallback]
  D -->|failure / slow| M[Sliding Window Metrics]
  M -->|threshold breached| B
  D -->|probe success| B
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Closed state | Normal traffic flows; failures are counted. |
| Open state | Calls are rejected immediately for a cooldown. |
| Half-open state | A few probe requests test recovery. |
| Failure threshold | Failure/slow-call rate that trips the breaker. |
| Minimum request volume | Avoids tripping on 2 failures out of 3 requests. |
| Sliding window | Count-based (last N calls) or time-based (last T seconds). |
| Slow-call threshold | Trips on latency, not just errors. |
| Fallback | The safe answer served when the circuit is open. |
| Per-dependency breaker | Isolation so one bad upstream trips only itself. |
| Recovery thundering herd | All clients closing circuits at once and overwhelming recovery. |

## Quick comparison

| Design choice | Local breaker | Shared breaker (Redis) | Principal call |
|---|---|---|---|
| Reaction speed | Immediate per instance | Global but slower | Local by default for resilience |
| Failure mode | Partitioned shedding; some instances still call | Redis outage breaks the breaker itself | Avoid making resilience depend on shared infra |
| State accuracy | Approximate globally | Consistent globally | Shared only when global shedding is worth the risk |
| Recovery | Each instance probes independently | One global probe | Bounded half-open permits either way |

## Rules you must not break
- Breaker state transitions are bounded and observable (state gauge + transition events).
- Business/validation errors never trip the breaker; only dependency-health failures count.
- Half-open probes are bounded; opening fails fast with a safe, bounded fallback.

## Numbers and limits to remember
- Typical starting settings (Resilience4j/Hystrix-class): slidingWindowSize 20-100, minimumNumberOfCalls 10-20, failureRateThreshold 50%, waitDurationInOpenState 5-30s, permittedNumberOfCallsInHalfOpenState 3-10.
- Compound retry amplification: (1 + caller_retries) × callers × half_open_probes — measure and cap the end-to-end retry budget (<=10% extra traffic).
- Netflix reported Hystrix protecting tens of billions of dependency calls/day — at that scale, local breakers plus concurrency limits were essential to avoid shared-state cascades.

## What breaks in production (and the fix)
- **Breaker flapping:** Thresholds too sensitive or no minimum-call guard causes rapid OPEN/CLOSED oscillation, destabilizing both caller and dependency. *Fix:* Raise minimumNumberOfCalls, use time-based windows, add exponential backoff on open duration.
- **Breaker masks a data bug:** A fallback returns stale cached data with HTTP 200 while the dependency is actually returning corrupt results. *Fix:* Fallbacks must have an explicit freshness contract and UI indicator; never mask integrity failures.
- **Recovery stampede:** All instances exit OPEN simultaneously and flood the still-recovering dependency. *Fix:* Jittered open durations and bounded, distributed half-open probe permits.

## What to measure
- circuit_breaker_state gauge and state_transition_total by dependency (page on sustained OPEN, not single transitions).
- failure_rate, slow_call_rate, not_permitted_calls_total, and fallback_success_rate.
- half_open_probe_success_rate and open_duration_seconds.
- retry_amplification_ratio across the call chain.

## Security and privacy in plain words
- A fallback that bypasses authorization or serves another tenant's cached data is a confidentiality breach — enforce tenant scoping on all fallback paths.
- Do not let breaker/open-state endpoints become unauthenticated admin controls; state overrides require authenticated, audited operations.

## Real-world examples
1. Netflix Hystrix (now Resilience4j/Sentinel for modern stacks) made circuit breakers a default dependency-protection mechanism; the key lesson was local state plus bulkheads and concurrency limits.
2. Michael Nygard's Release It! popularized the pattern from production outages where unbounded retries and slow dependencies exhausted connection pools.

## Fast interview answers

### Q1. How do you configure a circuit breaker for a low-traffic endpoint that fails occasionally?

**Answer:** Use a minimumNumberOfCalls warm-up guard and prefer a time-based window so a single failure cannot trip it; set failureRateThreshold high enough (e.g. 50% over >=10-20 calls or a time window) that random noise does not flap. Pair it with strict timeouts and an explicit fallback; do not tune the breaker in isolation from retry policy.

### Q2. Should breaker state be shared across instances via Redis?

**Answer:** Usually no. Shared state makes the resilience mechanism depend on another system — if Redis is unavailable, the breaker's behavior becomes part of the outage. Local breakers react faster and contain failure domains; the cost is some instances shedding while others still call. I only accept shared state when global shedding accuracy is worth that dependency and the shared store is independently highly available.

### Q3. How do circuit breakers and retries interact to cause outages?

**Answer:** Retries multiply attempts before the breaker sees the aggregate failure rate, and when the breaker opens, retries can hammer half-open probes. I set a single end-to-end retry budget with full jitter, count timeout/latency-budget breaches as failures, cap half-open probes, and measure the compound amplification factor (1+retries)×callers×probes under chaos tests.

## Mistakes to avoid
- Counting 4xx/business validation errors as dependency failures.
- No minimum-call guard or jitter, causing flapping and synchronized recovery stampedes.
- Making the breaker depend on a shared Redis cluster for its state.

## 1-minute sign-off checklist
- [ ] Window type/size, minimum calls, and failure classification documented.
- [ ] Local state preferred; half-open probe count bounded and jittered.
- [ ] Failure behavior (timeout + bulkhead + bounded fallback) defined per dependency.
- [ ] State transitions, failure rate, and not-permitted calls instrumented.
- [ ] Retry budget coordinated with breaker settings; chaos-tested.
