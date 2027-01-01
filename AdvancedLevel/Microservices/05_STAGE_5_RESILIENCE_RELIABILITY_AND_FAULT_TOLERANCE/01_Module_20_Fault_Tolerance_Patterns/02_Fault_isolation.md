# Fault isolation

> **Fault isolation** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
Fault isolation ensures a failure in one component, tenant, or dependency stays confined to that boundary instead of spreading through shared resources.

## Why you care
Shared pools, shared queues, and shared databases are how local faults become fleet-wide outages. Isolation creates bulkheads so one noisy/slow consumer cannot starve everyone else.

## Isolation boundaries
1. **Resource isolation:** separate thread/connection pools, CPU/memory limits (containers), per-dependency pools (bulkheads).
2. **Service isolation:** decompose so one service's crash doesn't take others down.
3. **Tenant isolation:** per-tenant queues, keys, rate limits, or shards for noisy-neighbor protection.
4. **Failure domains:** spread replicas across AZs/regions so one zone failure isn't total.
5. **Release isolation:** canary deployments so a bad release affects a small slice.

## Picture the flow
```text
Shared pool (bad):   all callers --> [pool] --> slow backend --> everyone blocks
Isolated (good):     caller A --> [pool A] --> backend A (fails alone)
                     caller B --> [pool B] --> backend B (unaffected)
```

## A concrete example
A recommendation service hangs; because checkout uses a dedicated connection pool and breaker for recommendations, it falls back to a static list while all other checkout paths stay fast.

## Common mistakes
- One global executor/thread pool for all outbound calls (no isolation).
- Shared queue where poison messages from one tenant block all consumers.
- Placing all replicas in one AZ, so a zone outage is a total outage.

## What to watch (metrics)
- Cross-dependency impact during incidents, pool saturation per boundary, noisy-neighbor rate, AZ distribution.

## 30-second interview answer
"Fault isolation confines failures using bulkheads, separate pools/queues, tenant sharding, and multiple failure domains, so one slow dependency or noisy tenant degrades only its own slice instead of exhausting shared resources."
