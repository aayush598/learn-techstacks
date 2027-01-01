# Fault tolerance fundamentals

> **Fault tolerance fundamentals** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
Fault tolerance is the ability of a system to keep serving (possibly degraded) when components fail — by anticipating failure, bounding its impact, and recovering automatically.

## Why you care
In distributed systems, failures are normal, not exceptional: networks partition, disks fill, instances die, deploys break. Designing for failure up front is what separates a fragile demo from a reliable production service.

## Core building blocks
1. **Redundancy:** more than one instance/region so a single failure isn't fatal.
2. **Failure detection:** timeouts and health checks to notice failure quickly.
3. **Containment:** bulkheads, circuit breakers, load shedding to limit blast radius.
4. **Recovery:** retries with backoff, failover, replication, self-healing.
5. **Graceful degradation:** fallbacks that preserve core functionality.
6. **Testing:** chaos/fault injection to prove resilience before real incidents.

## Key terms
- **Fault:** a defect or failure (a crashed node, a dropped packet).
- **Error:** a fault's visible symptom (a failed request).
- **Failure:** service-level impact (SLO breach) when errors aren't contained.
- **Availability:** fraction of time the system serves valid responses (e.g. 99.9% ≈ 8.76 h/year downtime).

## Picture the flow
```text
Fault occurs -> detect (timeout/health) -> contain (breaker/bulkhead)
   -> recover (retry/failover) -> degrade gracefully if needed -> alert & learn
```

## A concrete example
A 3-instance service loses one node; health checks drop it within seconds, the load balancer routes to the other two, retries cover in-flight requests, and no user sees an error.

## Common mistakes
- Treating failure as an exception instead of an expected condition (no timeouts, no retries, no redundancy).
- Retrying everything indiscriminately, amplifying load during outages.
- Only testing happy paths; resilience claims untested under real failure.

## What to watch (metrics)
- Availability/SLO compliance, MTTR, error budget burn, failure-detection time, fallback rate.

## 30-second interview answer
"Fault tolerance means a system keeps serving when parts fail, via redundancy, fast detection, containment (timeouts, bulkheads, breakers), bounded recovery (retries, failover), and graceful degradation — all validated with fault injection."
