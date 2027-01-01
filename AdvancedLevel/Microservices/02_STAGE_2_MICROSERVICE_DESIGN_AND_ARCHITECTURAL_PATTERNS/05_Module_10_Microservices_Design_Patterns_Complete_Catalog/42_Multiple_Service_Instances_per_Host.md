# Multiple Service Instances per Host — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Run several service instances on the same host/VM (different processes or ports), improving density at the cost of shared fate and isolation.

## Plain-English explanation (read this first)
Pack several service instances onto one VM or host (older setups even shared one JVM/Tomcat) to save money and raise utilization. It works when workloads are trusted and limits are enforced, but a noisy neighbor — a memory leak or CPU spike in one service — can hurt every service on that host. Containers with quotas largely replaced shared-JVM packing.

## How it works — step by step
1. Group co-located services by criticality and resource profile.
2. Set strict CPU, memory, and heap limits per instance.
3. Use per-instance workload identities and network policies to block lateral movement.
4. Keep PDBs and spare capacity for N+1 host loss.
5. Monitor noisy-neighbor signals: CPU throttling, steal time, OOM kills.

## Picture
```plaintext
Host / VM (16 vCPU, 32GB):
  [Order Service: 4 vCPU / 8GB]  [Catalog Service: 4 vCPU / 8GB]
  [Reviews Service: 2 vCPU / 4GB] [Batch Worker: 2 vCPU / 4GB]
  shared OS kernel, network, disk -> noisy-neighbor & shared-fate risk
```
```mermaid
flowchart TB
  subgraph Host[Shared Host / Node]
    S1[Order Service
limits: 4 CPU / 8GB]
    S2[Catalog Service
limits: 4 CPU / 8GB]
    S3[Batch Worker
low priority]
    OS[Shared OS Kernel / Network / Disk]
  end
  S1 --> OS
  S2 --> OS
  S3 --> OS
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Noisy neighbor | One workload consuming resources needed by another. |
| Co-location | Multiple services sharing one host/OS. |
| Resource quota | Hard cap on CPU/memory per instance. |
| CPU throttling | Cgroup/ scheduler limiting CPU use. |
| OOM killer | Kernel killing a process when memory is exhausted. |
| Steal time | VM waiting for a busy physical hypervisor CPU. |
| Process vs host isolation | Weak boundary inside one OS vs stronger VM/container boundary. |
| Shared JVM | Legacy style where one OOM killed all apps in the JVM. |
| Bin-packing | Fitting workloads densely to reduce unused capacity. |
| Blast radius | All services on the same host can fail together. |

## Quick comparison

| Strategy | Multiple Instances per Host | One Instance per Host/VM | Principal call |
|---|---|---|---|
| Utilization | High, better bin-packing | Lower (idle capacity) | Density wins for cost-sensitive fleets |
| Blast radius | Shared kernel/network/disk; noisy neighbors | Isolated failure domain | Isolate critical/SLO-divergent services |
| Ops complexity | Resource tuning + scheduling rules | Simpler isolation | Platform automation required for density |
| Best for | Stateless, similar-SLO services | Regulated/critical/high-isolation services | Classify by tier, not uniformly |

## Rules you must not break
- Every co-located instance has bounded CPU/memory/I/O and explicit priority.
- Replicas of a critical service are spread across hosts/AZs, not co-located.
- A single instance's resource exhaustion cannot take down Tier 0 neighbors.

## Numbers and limits to remember
- Overcommit guardrail: keep aggregate memory requests below ~80% of host capacity and CPU requests below ~70-80% to leave burst headroom and avoid OOM cascades.
- Availability math: co-locating 2 of 3 replicas of a service on one host makes a single host failure remove 67% of capacity — enforce anti-affinity to cap loss at one replica per host.
- Cost vs isolation: moving from ~30% to ~65% utilization can halve infrastructure spend, but only when noisy-neighbor controls and PDBs are proven.

## What breaks in production (and the fix)
- **Noisy neighbor:** A batch job saturates disk I/O or CPU; latency of a critical API on the same host spikes and breaches its SLO. *Fix:* Resource limits + I/O isolation + priority classes + separate node pools for batch vs critical.
- **Correlated host failure:** All replicas of a service end up on one host; a kernel panic or disk failure takes down the whole service. *Fix:* Anti-affinity/spread constraints and scheduler validation; alert on replica co-location.
- **Shared-disk exhaustion:** One instance's unbounded logs fill the host filesystem; every service on the host crashes. *Fix:* Per-instance log size caps, ephemeral volume quotas, centralized log shipping, disk usage alerts.

## What to measure
- per-host CPU/memory/disk-I/O utilization and throttling/OOMKill counts.
- replica_co_location_violations (critical replicas sharing a host).
- noisy_neighbor_correlation (latency spikes aligned with neighbor saturation).
- PDB_allowed_disruptions and host_failure_blast_radius (instances lost per host failure).

## Security and privacy in plain words
- Co-location weakens tenant isolation: shared kernel, caches, and network namespace increase side-channel/privilege-escalation risk — avoid co-locating mutually untrusted tenants or different compliance zones on one host.
- Use per-instance workload identities and network policies so a compromised neighbor cannot access co-located services over localhost or shared interfaces.

## Real-world examples
1. Kubernetes nodes routinely run multiple pods from different services; production clusters rely on requests/limits, priority classes, anti-affinity, and PDBs to make density safe.
2. Early PaaS/VM deployments ran multiple WAR/JAR services on one JVM/VM (Tomcat-style), where a single OOM or thread leak famously took down every co-hosted application.

## Fast interview answers

### Q1. How do you prevent noisy neighbors when co-locating services?

**Answer:** Bound each instance with CPU/memory limits, I/O and connection caps, and priority classes; reserve OS headroom; separate high-criticality or batch workloads into different node pools/taints; and enforce spread/anti-affinity so replicas of one service do not share a host. Validate with load/chaos tests that saturate one neighbor and measure the others' SLOs.

### Q2. When would you refuse to co-locate two services?

**Answer:** When they belong to different trust/compliance zones or mutually untrusted tenants, when their SLOs or resource profiles are wildly asymmetric (e.g. latency-critical API + batch ETL), or when they share fragile host-level dependencies. Dedicated nodes are cheaper than one compliance incident.

### Q3. How do you quantify the blast radius of co-location?

**Answer:** Ask 'if this host dies right now, how many replicas of each critical service disappear and what capacity remains across other AZs?' Enforce anti-affinity so a single host failure removes at most one replica of any Tier 0 service, and verify with PDB/chaos drills.

## Mistakes to avoid
- Co-locating without CPU/memory limits or priority classes.
- Allowing scheduler to place multiple replicas of a critical service on one host.
- Combining untrusted tenants or different compliance zones on shared hosts.

## 1-minute sign-off checklist
- [ ] Per-instance CPU/memory/I/O bounds and priority classes configured.
- [ ] Anti-affinity/spread rules and PDBs for Tier 0 services.
- [ ] Critical vs batch workloads separated by node pools/taints.
- [ ] Per-instance log/disk quotas and host saturation alerts.
- [ ] Blast radius per host failure verified in chaos drills.
