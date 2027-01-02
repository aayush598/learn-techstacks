# Redundant infrastructure

> **Redundant infrastructure** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
Redundant infrastructure is a fault-tolerance pattern used to keep a distributed system working when dependencies fail, slow down, or behave unpredictably. At senior level it is not a library feature—it is a capacity and blast-radius control.

## Why you care (senior lens)
Distributed systems fail partially: timeouts, overload, bad deploys, and network issues are normal. Redundant infrastructure limits cascading failure, protects critical user journeys, and gives the system a controlled degradation path instead of total outage.

## How it works, step by step
1. Identify the failure mode redundant infrastructure addresses (slow dependency, crash, overload, bad data, stale state).
2. Define redundant infrastructure trigger signals (error rate, timeout rate, latency, saturation, health checks).
3. Set safe thresholds and budgets for redundant infrastructure (timeout budget, retry limit, concurrency limit, fallback).
4. Apply redundant infrastructure at the right boundary (client, gateway, service, queue, DB).
5. Provide redundant infrastructure fallback/degraded behavior that preserves critical business actions.
6. Test redundant infrastructure with fault injection and verify metrics, alerts, and rollback behavior.

## Picture the flow
```mermaid
flowchart TD
  N15c2d85f1f["Request"]
  N36737896c2["dependency call"]
  N7a968ca735["normal: success"]
  Nd76fcf803e["failure signal (redundant infrastructure trigger)"]
  Nef8a837607["apply pattern"]
  Nf5c07438b0["fail fast / degrade / isolate / retry safely"]
  Nbf2ab13c07["protect upstream resources"]
  N80022ba8d0["recover when signal improves"]
  N15c2d85f1f --> N36737896c2
  N36737896c2 --> N7a968ca735
  N7a968ca735 --> Nd76fcf803e
  Nd76fcf803e --> Nef8a837607
  Nef8a837607 --> Nf5c07438b0
  Nf5c07438b0 --> Nbf2ab13c07
  Nbf2ab13c07 --> N80022ba8d0
```

## A concrete example
Checkout depends on recommendations. Recommendations slow down to 5s. With redundant infrastructure configured, checkout stops waiting/retrying uncontrollably, serves core checkout flow without recommendations, and alerts on dependency SLO breach. Without it, checkout threads exhaust and the whole site fails.

## Design decisions and trade-offs
- Resilience vs complexity in redundant infrastructure: extra mechanism prevents outages but adds tuning/operability work.
- Fast failure vs recovery chance in redundant infrastructure: aggressive limits protect callers but may reject recoverable requests.
- Consistency vs availability in redundant infrastructure: degraded fallback keeps system usable but may return partial/stale data.

## Common mistakes (and how to avoid them)
- Using redundant infrastructure without timeouts/budgets; slow failures still consume resources.
- Bad thresholds causing flapping or no protection for the pattern.
- No fallback UX/business rule for degraded mode when pattern activates.
- Not testing redundant infrastructure with fault injection.
- Missing metrics, so pattern activates silently or too late.

## Production checklist
- Define trigger metrics and thresholds.
- Pair with timeout budget, bounded retries, and backpressure.
- Provide fallback/degraded behavior for critical path.
- Add dashboards/alerts for pattern activation.
- Fault-inject and run game-day drills.

## What to watch (metrics)
- Trigger rate (opened/rejected/fallback/timeout) for the pattern.
- Downstream error/latency/saturation signals.
- Upstream resource protection (thread pool, queue depth, CPU).
- User-facing success rate for critical journey during degradation.

## Senior-level interview answer
"For redundant infrastructure, I start with failure mode and blast radius, then set measurable trigger thresholds and a clear fallback. Senior engineers combine it with timeouts, bounded retries, load shedding, and observability; a resilience pattern without tuning and drills is false confidence."

## Quick self-check
- What failure mode does this pattern stop?
- What signal triggers it and what is the fallback?
- How do we avoid flapping/over-triggering?
- Did we test it under real failure?
