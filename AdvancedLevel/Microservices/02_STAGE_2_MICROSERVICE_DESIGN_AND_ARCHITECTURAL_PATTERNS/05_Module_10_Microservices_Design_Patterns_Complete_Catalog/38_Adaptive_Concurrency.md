# Adaptive Concurrency Limits — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Continuously adjust the allowed number of in-flight requests from measured round-trip time so capacity tracks real-time load and downstream health.

## Plain-English explanation (read this first)
A fixed concurrency limit is either too low (wasting capacity) or too high (letting a slow dependency drown you in queued requests). Adaptive concurrency watches round-trip latency and automatically lowers the permitted in-flight count when RTT climbs, then grows it cautiously once healthy. It is a throttle that learns the safe speed of the road.

## How it works — step by step
1. Measure unloaded minimum RTT and current smoothed RTT.
2. Compute target concurrency ≈ current limit × minRTT / RTT.
3. Reduce sharply on congestion (multiplicative decrease); increase slowly when healthy (additive increase).
4. Combine with deadlines and per-call timeouts.
5. Bound min/max limits and watch for oscillation.

## Picture
```plaintext
Measure minRTT (baseline) and current RTT of completed requests
  gradient = minRTT / currentRTT (or queueing delay = RTT - minRTT)
  if RTT near minRTT: increase limit (probe for more capacity)
  if RTT grows / queueing delay > target: decrease limit (shed admission)
  admit request only if in_flight < limit (else fail fast)
```
```mermaid
flowchart LR
  R[Request] --> AC{Adaptive Limit
in_flight < limit?}
  AC -->|no| SHED[Fail Fast / Shed]
  AC -->|yes| EX[Execute + Measure RTT]
  EX --> CTRL[Controller
minRTT vs currentRTT]
  CTRL -->|adjust limit up/down| AC
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Concurrency limit | Maximum number of in-flight requests allowed. |
| In-flight request | A call started but not yet finished. |
| RTT | Round-trip time of a request. |
| minRTT | Observed latency with essentially no queueing. |
| Gradient limit | Adjusts limit from the minRTT/RTT ratio. |
| AIMD | Additive Increase, Multiplicative Decrease. |
| Queueing delay | Extra latency caused by waiting behind other work. |
| Little's Law | Concurrency ≈ throughput × latency. |
| Congestion signal | Rising RTT that indicates saturation. |
| Limit oscillation | Limit jittering up and down too aggressively. |

## Quick comparison

| Approach | Static Concurrency Limit | Adaptive Concurrency Limit | Principal call |
|---|---|---|---|
| Capacity tracking | Fixed guess; drifts with traffic mix | Tracks real-time capacity via RTT | Adaptive for variable workloads |
| Overload detection | Only after limit is hit/queues grow | Leading signal (RTT gradient) | Faster, less queueing |
| Tuning | Manual load-test sizing per endpoint | minRTT window + target latency | Less per-service hand-tuning |
| Risk | Too high → overload; too low → underuse | Bad minRTT/noisy RTT → oscillation | Damp + bound + monitor |

## Rules you must not break
- Admission is bounded by a dynamically adjusted in-flight limit.
- Limit decreases promptly as queueing delay (RTT - minRTT) grows.
- Limit is bounded [floor, ceiling] and damped to prevent oscillation.

## Numbers and limits to remember
- Target: keep RTT close to minRTT (e.g. queueing delay <20-30% of minRTT) so admitted requests meet the latency SLO.
- Netflix concurrency-limits (Gradient2) and Envoy adaptive concurrency are production implementations; typical extra-load budget for retries/hedges <=10% while the limit adapts.
- minRTT window: track a rolling minimum over minutes so transient idle periods do not set an unrealistically low baseline that throttles normal load.

## What breaks in production (and the fix)
- **Oscillating limits:** Noisy RTT or aggressive growth/shrink causes repeated admission waves. *Fix:* Smooth RTT/limit updates, use AIMD/gradient damping, and set minimum dwell times between downward/upward moves.
- **Stale minRTT baseline:** minRTT from an idle period or after deployment shift is wrong, making the controller misjudge queueing delay. *Fix:* Rolling minRTT window with reset on deployment/topology change and sanity bounds.
- **Retry amplification defeating the limit:** Retried attempts bypass the limiter or are not counted, saturating the dependency despite admission control. *Fix:* Count every attempt toward the in-flight limit and enforce an end-to-end retry budget.

## What to measure
- adaptive_limit_current, min_rtt_ms, current_rtt_ms, and queueing_delay_ms.
- admission_rejection_rate and limit_change_rate (oscillation detector).
- latency_p99 vs target (the controller's effectiveness SLI).
- in_flight_count including retries/hedges.

## Security and privacy in plain words
- Adaptive admission provides automatic protection against sudden abusive traffic spikes or noisy tenants by shrinking the limit as RTT grows, complementing per-tenant quotas.
- Ensure priority classes can still reserve capacity when the adaptive limit shrinks so critical traffic is not starved by low-priority load.

## Real-world examples
1. Netflix's concurrency-limits library (Vegas/Gradient2) uses RTT gradients to protect services from overload without hand-tuned static limits, and is integrated into their resilience stack.
2. Envoy's adaptive concurrency filter implements gradient-based limits at the proxy/data plane for upstream protection.

## Fast interview answers

### Q1. How does adaptive concurrency detect overload before queues grow?

**Answer:** It compares current round-trip time to a learned minimum RTT (the unloaded baseline). As soon as queueing begins, RTT rises above minRTT — a leading signal — and the controller reduces the in-flight limit so new requests are shed instead of queuing. Static limits only react after the fixed limit is reached.

### Q2. What are the failure modes of adaptive concurrency?

**Answer:** Oscillation from noisy RTT or overly aggressive tuning, a stale/incorrect minRTT baseline (e.g. after a deploy or idle period), and retries bypassing the limiter. Mitigations are smoothing/damping with AIMD or gradient control, rolling minRTT windows with deploy resets, bounds [floor, ceiling], and counting every attempt toward the limit.

### Q3. Does adaptive concurrency replace bulkheads and circuit breakers?

**Answer:** No — they operate at different layers. Adaptive limits regulate overall admission using latency signals; bulkheads partition capacity per dependency/tenant so one bad path cannot consume all slots; circuit breakers stop calling a persistently failing dependency. Together they provide layered overload protection.

## Mistakes to avoid
- No bounds or damping, causing limit oscillation.
- Ignoring retries/hedges in the in-flight count.
- Trusting a single static minRTT forever across deployments and traffic shifts.

## 1-minute sign-off checklist
- [ ] minRTT/current RTT controller implemented with bounded [floor, ceiling].
- [ ] Damping/hysteresis and rolling minRTT window with deploy reset.
- [ ] All attempts (retries/hedges) counted toward the limit.
- [ ] Integrated with priority shedding, timeouts, and circuit breakers.
- [ ] limit, minRTT, RTT, queueing_delay, and rejection_rate instrumented.
