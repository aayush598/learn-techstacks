# Design multi‑region control plane

> **Design multi‑region control plane** · Module 45 — Infrastructure and Developer Platform Systems

## The idea in plain words
A multi‑region control plane extends the platform’s central orchestration and policy engine across multiple geographic regions, enabling consistent configuration, unified observability, and coordinated failover while respecting regional constraints and latency requirements.

## Why you care
A single‑region control plane becomes a bottleneck and SPOF for globally distributed workloads; a multi‑region control plane improves resilience, reduces latency for regional policy application, and supports data‑sovereignty or compliance requirements.

## Key design dimensions
1. **Control plane replication:** use a consensus‑backed store (etcd Raft, Cosmos DB multi‑master) to replicate state across regions; each region runs a local control plane instance that syncs via the replicated store.
2. **Policy propagation:** centralized policies (NetworkPolicies, OPA rules, quota limits) are pushed to regional control planes; regional instances can also enforce local‑specific policies.
3. **Failure isolation:** regional control planes operate independently; if one region’s control plane fails, the others continue managing their workloads, and a failover mechanism promotes a standby region.
4. **Data‑sovereignty compliance:** region‑specific data residency policies are enforced at the control plane level; workloads can only read/write data within their authorized region.
5. **Latency‑aware operations:** control plane operations (config pushes, scaling decisions) are aware of regional latency; critical actions are routed to the nearest control plane instance.

## Picture the flow
```text
Global consensus store (etcd) → Regional control planes (sync via Raft) → Regional workloads (K8s clusters) → Policy enforcement → Telemetry → Central observability
```

## A concrete example
A platform deploys etcd in 3 regions (US‑East, EU‑Central, AP‑South) with Raft replication; each Kubernetes cluster runs a local control plane that reads its local etcd leader; a config change in the US‑East cluster is replicated to EU‑Central and AP‑South within seconds; if the US‑East control plane fails, the EU‑Central instance is promoted via Raft election.

## Common mistakes
- Single‑region control plane with no replication (SPOF, high latency for distant regions).
- Over‑replicating every config change, causing convergence latency and config drift.
- Ignoring regional compliance (data‑sovereignty) when replicating across borders.

## What to watch (metrics)
- Control plane sync latency, Raft election count, regional policy divergence, failure‑failover time, config drift count.

## 30-second interview answer
"A multi‑region control plane replicates state via consensus (etcd Raft), isolates failures per region, enforces regional policies, and respects data‑sovereignty; I keep sync latency low, monitor policy divergence, and elect standby regions for failover."
