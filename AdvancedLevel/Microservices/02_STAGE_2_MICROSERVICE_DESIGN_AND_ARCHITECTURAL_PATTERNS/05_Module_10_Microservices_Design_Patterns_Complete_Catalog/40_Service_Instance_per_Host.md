# Service Instance per Host — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Run one service instance directly on a dedicated physical host (or bare-metal machine), with no virtualization layer.

## Plain-English explanation (read this first)
Run one service instance directly on a physical server with no hypervisor or container layer. You get top performance, low jitter, and sometimes license or data-isolation compliance, but provisioning takes days or weeks and scaling is slow. Today this is often done as bare-metal Kubernetes rather than manual host management.

## How it works — step by step
1. Provision hosts from immutable OS images using IaC/config management.
2. Run one service instance per host with dedicated CPU and memory.
3. Automate patching, golden-image rebuilds, and drift detection.
4. Size the fleet for peak + N+1 host/rack failure with lead-time buffer.
5. Drain and reimage hosts through a checked decommission workflow.

## Picture
```plaintext
Host 1 (bare metal): [Order Service + its local deps + full OS]
Host 2 (bare metal): [Payment Service + its local deps + full OS]
Host 3 (bare metal): [Catalog Service + its local deps + full OS]
No hypervisor; provisioning via PXE/IaC; scaling = add physical machines
```
```mermaid
flowchart LR
  LB[Load Balancer] --> H1[Physical Host 1
Order Service]
  LB --> H2[Physical Host 2
Payment Service]
  LB --> H3[Physical Host 3
Catalog Service]
  IaC[Provisioning / Config Mgmt] --> H1
  IaC --> H2
  IaC --> H3
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Bare metal | Physical server with no virtualization layer. |
| Hypervisor | Software layer that creates VMs. |
| N+1 redundancy | Enough spare hosts to survive one host failure. |
| Snowflake host | A manually configured server that differs from all others. |
| Golden image | Approved, patched base OS image. |
| IaC | Infrastructure as Code (Terraform, Pulumi). |
| Configuration drift | Servers slowly diverging from the declared config. |
| Provisioning lead time | Days/weeks to add physical capacity. |
| Jitter | Variation in latency from virtualization/GC/scheduling. |
| Bare-metal Kubernetes | Container orchestration directly on physical hosts. |

## Quick comparison

| Unit | Instance per Host | Instance per VM | Instance per Container | Principal call |
|---|---|---|---|---|
| Isolation | Physical (strongest) | Hypervisor (strong) | Kernel namespace (good) | Host only for hard compliance/perf |
| Provisioning speed | Days-weeks | Seconds-minutes | Sub-second-seconds | Containers/VMs for elasticity |
| Performance | No virtualization overhead | Small overhead | Minimal overhead | Bare metal for extreme low latency |
| Cost/efficiency | Low bin-packing | Medium | High | Containers win on utilization |

## Rules you must not break
- One service instance owns the entire physical host and OS.
- Hosts are provisioned reproducibly from code, not hand-configured.
- Load balancers and health checks route around failed hosts.

## Numbers and limits to remember
- Provisioning lead time: physical host acquisition/install measured in days-weeks vs seconds for containers — fundamentally different autoscaling and disaster-recovery posture.
- Capacity planning: size fleet for peak + N+1 host/rack failure with lead-time buffer; over-provisioning is the hidden cost offixed hardware.
- Best fit: workloads where microseconds of hypervisor jitter or physical data isolation matter more than elasticity (e.g. low-latency trading, licensed software per socket).

## What breaks in production (and the fix)
- **Snowflake hosts:** Manual configuration drifts between hosts; a deploy works on one and fails on another, and rebuilding a failed host takes days. *Fix:* Immutable OS images + IaC/config management + automated host provisioning and golden-image validation.
- **Slow scale-up:** A traffic spike cannot be met because new physical hosts cannot be added fast enough. *Fix:* Over-provision headroom, use burst capacity or a hybrid container/VM tier for elastic overflow.
- **Hardware failure:** Disk/NIC/power failure takes down a host with local state or un-replicated data. *Fix:* Stateless service instances, external durable stores, redundant hosts across racks/AZs, and hardware alerting.

## What to measure
- host_hardware_health (SMART, ECC, thermal, NIC errors) and host_provision_time.
- config_drift_count across hosts and successful_rebuild_drill_age.
- service_instance_health and load_balancer_endpoint_removal_time.
- capacity_headroom vs forecast peak and hardware lead-time buffer.

## Security and privacy in plain words
- Physical isolation is a strong compliance boundary (dedicated hardware for regulated/tenant data), but still requires host hardening, disk encryption, secure boot, and physical access controls.
- Decommissioned drives must follow certified sanitization/destruction procedures to prevent data remanence.

## Real-world examples
1. Early large-scale web architectures (and some high-frequency trading firms) ran one service per physical host before virtualization; several trading/telecom systems still use bare metal for deterministic latency.
2. Modern 'bare-metal Kubernetes' combines physical-host performance/isolation with container orchestration, effectively replacing manual instance-per-host management.

## Fast interview answers

### Q1. When is instance-per-host still justified today?

**Answer:** When physical-kernel isolation is a regulatory or licensing requirement, when hypervisor/container jitter is unacceptable (ultra-low-latency trading or telecom), or when a legacy workload requires specific hardware/kernel features. In most cases, dedicated node pools or bare-metal Kubernetes achieve the same isolation with far better automation.

### Q2. What is the biggest operational risk of this model?

**Answer:** Slow elasticity and snowflake drift. Provisioning physical hardware takes days-weeks, so capacity must be forecast and over-provisioned; without immutable images/IaC, replacing a failed host is slow and error-prone. Automated provisioning and regular rebuild drills are essential.

### Q3. How does it compare to instance-per-VM regarding isolation?

**Answer:** Both isolate one service per instance, but a VM adds a hypervisor boundary that enables much faster provisioning, snapshots, live migration, and better bin-packing, with a small performance overhead. Host-level isolation is stronger (no shared hypervisor/kernel attack surface), which is why compliance-driven workloads still pay for it.

## Mistakes to avoid
- Manually configured snowflake physical hosts.
- Storing durable state on local host disks without replication/backups.
- Choosing bare metal for ordinary elastic services and losing autoscaling agility.

## 1-minute sign-off checklist
- [ ] Physical isolation requirement explicitly justified (compliance/perf/licensing).
- [ ] Immutable OS images and IaC provisioning; drift detection active.
- [ ] Stateless instances with external durable stores and redundant hosts across racks.
- [ ] Hardware health monitoring and periodic host-rebuild drills.
- [ ] Capacity forecast with N+1 and lead-time buffer.
