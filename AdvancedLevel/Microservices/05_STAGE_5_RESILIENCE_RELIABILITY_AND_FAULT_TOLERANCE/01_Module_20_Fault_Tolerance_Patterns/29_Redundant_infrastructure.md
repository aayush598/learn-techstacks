# Redundant infrastructure

> **Redundancy** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
Redundant infrastructure eliminates single points of failure across the whole stack — multiple load balancers, gateways, AZs, networks, power, and regions — so no one facility or component can take the system down.

## Why you care
App-level redundancy is useless if the single load balancer, one NAT gateway, or one AZ beneath it fails. True availability requires redundancy at every layer, spread across independent failure domains.

## Layers to make redundant
1. **Edge/DNS:** multiple DNS providers/anycast, multi-region ingress.
2. **Load balancers / gateways:** multi-AZ, stateless, N+1 capacity.
3. **Compute:** multiple nodes/AZs, autoscaling groups.
4. **Data:** replicated DB/cluster across AZs (+ cross-region DR).
5. **Networking:** redundant subnets, NAT gateways per AZ, private links.
6. **Control plane / dependencies:** multi-AZ queues, caches, config, secrets, identity.

## Picture the flow
```text
Region A (AZ-a, AZ-b, AZ-c: LB + app + replica) <--> async replicate <--> Region B (standby/active)
   (any single AZ or component failure -> traffic shifts to healthy domains)
```

## A concrete example
A production stack runs 3 AZs with an ALB and NAT gateway per AZ, an SDKS multi-AZ DB cluster, ElastiCache with replica failover, and a warm standby in a second region for DR.

## Common mistakes
- Multi-AZ app backed by a single-AZ NAT gateway or single shared cache.
- "Multi-region" with no tested promotion or DNS failover path.
- No capacity headroom to survive losing a full AZ (N+1 at the AZ level).

## What to watch (metrics)
- Per-layer redundancy coverage, AZ/regional capacity headroom, DR failover drill RTO/RPO, single-point-of-failure audit results.

## 30-second interview answer
"Redundant infrastructure removes SPOFs at every layer — DNS/edge, LB/gateway, compute, data, network — spread across multiple AZs (and regions for DR) with N+1 capacity so losing any one domain is absorbed, validated by failover drills."
