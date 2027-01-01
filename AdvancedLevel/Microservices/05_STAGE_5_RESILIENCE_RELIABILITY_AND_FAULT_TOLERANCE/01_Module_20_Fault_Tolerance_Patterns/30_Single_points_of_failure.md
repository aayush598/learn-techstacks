# Single points of failure

> **Redundancy** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
A single point of failure (SPOF) is any component whose failure brings down the entire system because there is no redundant alternative or failover path.

## Why you care
Availability is only as high as its weakest link. One un-replicated database, one shared NAT gateway, one hard-coded dependency, or one deploy script can cap a heavily redundant system at low availability.

## How to find and eliminate SPOFs
1. **Map the full dependency graph:** edge → gateway → services → data → network → control plane.
2. **Ask "what if this dies?"** for every node; if the answer is "everything stops", it's a SPOF.
3. **Add redundancy + automated failover** (multiple instances, replicas, AZs, regions).
4. **Avoid shared fate:** don't co-locate primaries, share credentials that block all, or rely on one external vendor.
5. **Test it:** chaos experiments killing each component to confirm no total outage.
6. **Cache/fallback** for external dependencies so their outage degrades rather than halts you.

## Picture the flow
```text
SPOF:  [LB] -> [single DB] -> total outage if DB dies
Fixed: [LB x3/AZ] -> [replicated DB quorum, multi-AZ] -> failover, no total outage
```

## A concrete example
A microservice platform has 5 redundant services but one shared Redis used for all sessions; Redis on a single node = SPOF → move to a replicated cluster with failover and a stateless-JWT fallback.

## Common mistakes
- Redundant app tier with a single un-replicated database or cache.
- Single NAT gateway / single AZ networking.
- Control plane (config/discovery/secrets) treated as "not on the data path" but required to boot/restart.

## What to watch (metrics)
- SPOF audit count, redundancy per layer, failover drill results, correlation of failures across components.

## 30-second interview answer
"A SPOF is any component whose loss takes down the whole system. I eliminate them by mapping every dependency layer, adding redundancy with automated failover, avoiding shared fate across AZs/vendors, and proving it with chaos drills."
