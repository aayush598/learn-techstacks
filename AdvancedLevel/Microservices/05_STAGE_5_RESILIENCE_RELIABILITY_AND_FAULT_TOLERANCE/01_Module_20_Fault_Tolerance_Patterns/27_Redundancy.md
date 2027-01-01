# Redundancy

> **Redundancy** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
Redundancy means having more than one copy of every critical component so the failure of any single one doesn't take the system down — the foundation of availability.

## Why you care
Hardware fails, instances die, AZs go dark. Without redundancy there is no way to survive a failure without user-visible downtime; redundancy enables failover and self-healing.

## Dimensions of redundancy
1. **Compute:** multiple instances behind a load balancer (active-active / N+1 capacity).
2. **Data:** replicated databases/storage (sync for RPO≈0, async for lower latency).
3. **Network:** multiple AZs, redundant links/DNS/LBs.
4. **Geography:** multi-region for disaster recovery and regional isolation.
5. **Capacity margin (N+1 / N+2):** enough spare headroom to absorb a failure without overload.

## Picture the flow
```text
                    +--> Instance B (AZ-b)
Client -> LB ------+--> Instance C (AZ-c)   (one fails -> others absorb load)
                    +--> [spare capacity N+1]
```

## A concrete example
A stateless API runs 6 pods across 3 AZs on nodes sized so losing an entire AZ still leaves 4 pods with enough headroom to serve full traffic at p99 < 200 ms.

## Common mistakes
- Redundant instances all in one AZ or on one host (correlated failure).
- No spare capacity: N instances at 95% utilization means losing one overloads the rest.
- Redundant compute backed by a single non-redundant DB or SPOF.

## What to watch (metrics)
- Instance/AZ/region count, utilization headroom (N+1 check), correlated-failure exposure, replication health.

## 30-second interview answer
"Redundancy duplicates critical compute, data, network, and geography with N+1 capacity margin so any single failure is absorbed. I spread across failure domains and verify spare headroom, since redundant boxes in one AZ or at 95% load aren't truly redundant."
