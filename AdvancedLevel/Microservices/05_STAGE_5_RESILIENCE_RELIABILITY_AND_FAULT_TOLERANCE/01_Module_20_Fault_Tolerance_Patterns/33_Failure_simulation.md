# Failure simulation

> **Failure simulation** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
Failure simulation is a fault-tolerance pattern used to keep a distributed system working when dependencies fail, slow down, or behave unpredictably. At senior level it is not a library feature—it is a capacity and blast-radius control.

## Why you care (senior lens)
Distributed systems fail partially: timeouts, overload, bad deploys, and network issues are normal. Failure simulation limits cascading failure, protects critical user journeys, and gives the system a controlled degradation path instead of total outage.

## How it works, step by step
1. Identify the failure mode failure simulation addresses (slow dependency, crash, overload, bad data, stale state).
2. Define failure simulation trigger signals (error rate, timeout rate, latency, saturation, health checks).
3. Set safe thresholds and budgets for failure simulation (timeout budget, retry limit, concurrency limit, fallback).
4. Apply failure simulation at the right boundary (client, gateway, service, queue, DB).
5. Provide failure simulation fallback/degraded behavior that preserves critical business actions.
6. Test failure simulation with fault injection and verify metrics, alerts, and rollback behavior.

## Picture the flow
```text
Request -> dependency call
  normal: success
  failure signal (failure simulation trigger) -> apply pattern
  -> fail fast / degrade / isolate / retry safely
  -> protect upstream resources
  -> recover when signal improves
```

## A concrete example
Checkout depends on recommendations. Recommendations slow down to 5s. With failure simulation configured, checkout stops waiting/retrying uncontrollably, serves core checkout flow without recommendations, and alerts on dependency SLO breach. Without it, checkout threads exhaust and the whole site fails.

## Design decisions and trade-offs
- Resilience vs complexity in failure simulation: extra mechanism prevents outages but adds tuning/operability work.
- Fast failure vs recovery chance in failure simulation: aggressive limits protect callers but may reject recoverable requests.
- Consistency vs availability in failure simulation: degraded fallback keeps system usable but may return partial/stale data.

## Common mistakes (and how to avoid them)
- Using failure simulation without timeouts/budgets; slow failures still consume resources.
- Bad thresholds causing flapping or no protection for the pattern.
- No fallback UX/business rule for degraded mode when pattern activates.
- Not testing failure simulation with fault injection.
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
"For failure simulation, I start with failure mode and blast radius, then set measurable trigger thresholds and a clear fallback. Senior engineers combine it with timeouts, bounded retries, load shedding, and observability; a resilience pattern without tuning and drills is false confidence."

## Quick self-check
- What failure mode does this pattern stop?
- What signal triggers it and what is the fallback?
- How do we avoid flapping/over-triggering?
- Did we test it under real failure?
