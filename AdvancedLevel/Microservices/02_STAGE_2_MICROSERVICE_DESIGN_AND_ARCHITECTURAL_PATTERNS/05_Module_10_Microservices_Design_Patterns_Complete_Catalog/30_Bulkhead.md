# Bulkhead — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Partition resources (thread pools, connection pools, concurrency quotas) per dependency or tenant so one saturated path cannot exhaust all capacity.

## Plain-English explanation (read this first)
Ships use watertight compartments so one leak does not sink the whole vessel. A bulkhead does that for resources: give each dependency or tenant its own thread pool, connection pool, or concurrency quota. If the payment dependency hangs, only the payment pool fills; product browsing keeps working normally.

## How it works — step by step
1. Identify dependencies and tenants that must not starve each other.
2. Size separate pools using Little's Law: concurrency ≈ RPS × p99 latency + headroom.
3. Use tiny or zero waiting queues and reject fast when a pool is full.
4. Pair every pool with timeouts and a circuit breaker.
5. Alert on saturation and rejection rate even during normal load.

## Picture
```plaintext
Shared pool (bad):  all calls -> [one 200-thread pool] -> X hangs => all 200 blocked
Bulkhead (good):
  Calls to X -> [pool X: 40 slots]  -> X (full -> reject fast)
  Calls to Y -> [pool Y: 40 slots]  -> Y (healthy, unaffected)
  Calls to Z -> [pool Z: 40 slots]  -> Z (healthy, unaffected)
```
```mermaid
flowchart LR
  R[Incoming Requests] --> S{By Dependency}
  S --> PX[Bounded Pool X]
  S --> PY[Bounded Pool Y]
  S --> PZ[Bounded Pool Z]
  PX --> DX[Dependency X
degraded]
  PY --> DY[Dependency Y
healthy]
  PZ --> DZ[Dependency Z
healthy]
  PX -->|pool full| REJ[Fail Fast / Shed]
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Bulkhead | A resource compartment that isolates failures. |
| Thread pool | A bounded set of worker threads. |
| Semaphore | A lightweight concurrency counter/permit. |
| Connection pool | Bounded DB or HTTP connections per dependency. |
| Cell-based isolation | Splitting users into independent small cells. |
| Tenant isolation | Preventing one customer from consuming all capacity. |
| Queue bound | Limiting how many calls may wait for a pool. |
| Little's Law | Concurrency = arrival rate × average time in system. |
| Saturation | How full a resource pool is. |
| Rejection vs queueing | Fail fast vs silently growing latency. |

## Quick comparison

| Isolation mechanism | Thread pool | Semaphore / connection pool | Separate service/cell | Principal call |
|---|---|---|---|---|
| Isolation strength | Strong (bound threads) | Medium (bound concurrency) | Strongest (process/failure domain) | Match isolation to blast radius |
| Overhead | High (threads, context switch) | Low | High (ops + infra) | Prefer semaphores for many deps |
| Timeout enforcement | Interruptible work | Caller must cancel | Independent lifecycle | Combine with timeouts regardless |

## Rules you must not break
- Each isolated path has a bounded concurrency/queue capacity.
- Saturation of one bulkhead cannot consume the capacity of another.
- Full bulkheads fail fast within the caller's deadline, never queue unboundedly.

## Numbers and limits to remember
- Little's Law sizing: 500 RPS × 0.2s p99 = 100 concurrent calls needed; set pool to ~120-150 with a tiny/zero queue, and reject overflow.
- Cell-based isolation example: 100 cells of ~1% traffic each caps a bad deploy or hot-tenant failure to ~1% of users (Netflix/Amazon style).
- Idle-capacity tax: N equal pools sized for peak each require ~N× headroom; use shared spare capacity with strict borrowing limits when cost matters.

## What breaks in production (and the fix)
- **Shared pool still exists:** A team adds a new dependency call on the shared HTTP client pool; one hung dependency fills it and takes down everything. *Fix:* Generate per-dependency clients/pools from config and reject unpartitioned dependencies in architecture review.
- **Pool sized too small:** Normal peak traffic exceeds a bulkhead's limit, causing spurious 503s on a healthy dependency. *Fix:* Size from measured RPS × p99 latency with headroom; alert on bulkhead_rejection_rate during normal load.
- **Unbounded waiting queue:** Pool is bounded but its task queue is not, so latency grows silently until everything times out. *Fix:* Use tiny/zero queues with immediate rejection and deadline-aware admission.

## What to measure
- bulkhead_active_concurrency and bulkhead_rejection_rate per dependency/tenant (primary saturation signals).
- bulkhead_queue_depth and queue_wait_p99 (should stay near zero).
- pool_utilization vs Little's Law expected concurrency.
- error_rate and p99 per dependency to verify isolation during incidents.

## Security and privacy in plain words
- Per-tenant bulkheads are both a reliability and a fairness control: they prevent a single abusive or compromised tenant from consuming shared capacity (noisy-neighbor DoS).
- Isolated pools should carry tenant-scoped credentials/config so a breach in one cell cannot access another cell's data.

## Real-world examples
1. Netflix Hystrix used per-dependency thread pools as bulkheads; modern implementations often prefer lighter semaphore/connection-pool isolation via Resilience4j or Envoy circuit breakers + per-upstream limits.
2. AWS and Netflix use cell-based architecture (many small independent cells) as a coarse-grained bulkhead to cap regional blast radius to a small fraction of customers.

## Fast interview answers

### Q1. How do you size a bulkhead pool?

**Answer:** Use Little's Law: required concurrency ≈ peak RPS × p99 latency for that dependency, then add headroom (e.g. 20-50%) and keep the waiting queue tiny or zero so overload rejects immediately rather than queuing. Validate with load tests and monitor rejection rate during normal peaks — if healthy traffic is rejected, the pool is too small.

### Q2. Thread pool vs semaphore bulkhead — when do you use each?

**Answer:** Thread pools give strong isolation and can interrupt queued work, but each thread costs memory and context switching, so they do not scale to hundreds of dependencies. Semaphores/connection pools are lightweight and sufficient when timeouts and cancellation are enforced at the caller. I use separate processes/cells when I need independent deploy/scale or strong compliance isolation.

### Q3. How does a bulkhead interact with circuit breakers and timeouts?

**Answer:** They form a layered defense: timeouts bound how long one call holds a slot, bulkheads bound how many concurrent calls a dependency can consume, and circuit breakers stop sending calls at all once the dependency is unhealthy. Without timeouts, bulkheads fill; without bulkheads, breakers react too late; together they fail fast and contain blast radius.

## Mistakes to avoid
- One global connection/thread pool shared by all dependencies.
- Bounded pools with unbounded queues.
- Too many tiny pools sized without Little's Law, causing false rejections.

## 1-minute sign-off checklist
- [ ] Scarce resource identified and partitioned per dependency/tenant/cell.
- [ ] Pool concurrency sized via RPS × p99 + headroom; queue bounded/zero.
- [ ] Full bulkhead fails fast within caller deadline.
- [ ] Combined with timeouts, circuit breakers, and retry budget.
- [ ] active_concurrency and rejection_rate instrumented per partition.
