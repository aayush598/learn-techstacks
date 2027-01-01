# Service Instance per VM — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Package each service as a VM image and run one service instance per virtual machine, balancing isolation, scalability, and operational maturity.

## Plain-English explanation (read this first)
Run each service instance in its own virtual machine (EC2 + Auto Scaling Group + immutable AMI). You get strong hypervisor isolation and familiar IAM/security-group controls, with slower boot (tens of seconds to minutes) than containers. Still common in regulated enterprises and workloads needing VM-level boundaries.

## How it works — step by step
1. Bake a hardened, patched immutable AMI containing the service artifact.
2. Launch instances in an Auto Scaling Group across multiple AZs.
3. Inject environment config at boot; never bake production secrets into the AMI.
4. Replace instances with blue/green or rolling AMI swaps.
5. Encrypt volumes with KMS, restrict SSH via SSM/bastion, and rotate AMIs regularly.

## Picture
```plaintext
Immutable VM Image (AMI) -> [Auto Scaling Group]
  VM 1: Order Service + OS     |
  VM 2: Order Service + OS     +--> Load Balancer (health-checked)
  VM N: Order Service + OS     |
  Per-VM: instance profile/IAM role, security group, EBS/volume encryption
```
```mermaid
flowchart LR
  IMG[(Immutable VM Image)] --> ASG[Auto Scaling Group]
  ASG --> V1[VM 1
Order Service]
  ASG --> V2[VM 2
Order Service]
  ASG --> VN[VM N
Order Service]
  LB[Load Balancer] --> V1
  LB --> V2
  LB --> VN
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| VM | Virtual machine with its own guest OS. |
| AMI | Amazon Machine Image — the immutable VM template. |
| Auto Scaling Group | Manages instance count, health replacement, and AZ spread. |
| Hypervisor isolation | Strong boundary between guest OS instances. |
| Boot time | 30s-3min vs seconds for containers. |
| Immutable AMI | Rebuild-and-replace instead of in-place patching. |
| User-data | Boot-time configuration script/data. |
| Security group | Cloud virtual firewall around instances. |
| IMDSv2 | Hardened instance metadata service to reduce credential theft. |
| KMS volume encryption | Encrypting root/data disks with managed keys. |

## Quick comparison

| Unit | Instance per VM | Instance per Container | Instance per Host | Principal call |
|---|---|---|---|---|
| Isolation | Hypervisor (strong) | Namespace/cgroup (good) | Physical (strongest) | VM for strong tenant boundary |
| Scale speed | Seconds-minutes | Sub-second-seconds | Days-weeks | Containers for rapid elasticity |
| Image/ops | Full OS image per service | Small layered image | Physical provisioning | Container wins on patching density |
| Best for | Legacy cloud, regulated isolation | Most modern microservices | Extreme perf/compliance | Match to constraint |

## Rules you must not break
- Instances are launched from immutable, versioned, patched images.
- No SSH/in-place mutable configuration; replacement is the update mechanism.
- Per-service IAM roles/security groups and externalized durable state.

## Numbers and limits to remember
- VM boot/image lifecycle: typically 30s-3min vs <5s for containers, influencing autoscaling responsiveness and rollout speed.
- Image sprawl: N services × OS patches = N image rebuilds; automate base-image patch pipelines to avoid stale CVEs.
- Right-sizing: monitor CPU/memory p50-p95 to pick instance families; over sized VMs waste cost, under sized ones cause OOM/throttling.

## What breaks in production (and the fix)
- **In-place patching drift:** Teams SSH into VMs to install packages; images no longer match reality and rebuilding an instance breaks the service. *Fix:* Immutable images + automated replacement; disable/limit SSH via bastion and audit.
- **Stale unpatched AMIs:** Each service owns its image; OS CVEs go unpatched because nobody rebuilds every image. *Fix:* Centralized base-image pipeline with automated patch PRs and compliance scanning.
- **Local state on EBS/instance store:** A terminating or failing VM loses data that was assumed durable. *Fix:* Externalize state to managed stores; use ephemeral volumes only for caches/scratch.

## What to measure
- image_cve_age and image_build_success_rate per service.
- instance_boot_time_p99 and autoscaling_scale_out_latency.
- instance_replacement_failure_rate and health_check_pass_rate.
- in_place_ssh_changes_detected (drift metric) and per-VM role policy violations.

## Security and privacy in plain words
- Per-service IAM instance profiles and security groups are the core VM security boundary; avoid broad shared roles that let one compromised service access all resources.
- Encrypt root/data volumes with KMS, enforce patched base images, and restrict SSH via bastion/SSM with audit logging.

## Real-world examples
1. Netflix's earlier cloud architecture ran thousands of EC2 instances with one service per AMI/auto-scaling group, baking immutable images with Bakery before containers became dominant.
2. AWS Auto Scaling Groups + immutable AMIs remain common in regulated enterprises where hypervisor-level isolation and familiar IAM/security-group controls are required.

## Fast interview answers

### Q1. Why did the industry move from instance-per-VM to instance-per-container?

**Answer:** Containers boot faster, use far smaller immutable layered images, pack more densely on shared hosts, and standardize deployment/orchestration across heterogeneous environments — while still providing adequate isolation for most stateless services. VMs remain valuable when stronger hypervisor isolation or non-containerizable workloads are required.

### Q2. How do you avoid OS patching sprawl with one VM image per service?

**Answer:** Separate a centrally maintained, automatically patched base image from thin per-service application layers (Packer or image pipelines), run automated CVE scans/compliance checks, and roll out patched images via automated rolling replacement. Prohibit in-place SSH patching.

### Q3. How do you roll out a new VM image version safely?

**Answer:** Bake and scan the new image, launch it into a canary/blue-green auto-scaling group, route a small slice of traffic through health-checked load balancers, compare SLOs against the old version, then ramp and terminate the old group — keeping the previous image available for instant rollback.

## Mistakes to avoid
- SSH-ing into running VMs to apply fixes, creating snowflake instances.
- Sharing one broad IAM role across many services.
- Storing durable state on instance-local disks.

## 1-minute sign-off checklist
- [ ] Immutable, versioned, centrally patched VM images; no in-place changes.
- [ ] Per-service IAM role/instance profile and least-privilege security groups.
- [ ] Health-checked autoscaling with canary/blue-green image rollout.
- [ ] Stateless instances with externalized durable state and encrypted volumes.
- [ ] Image CVE age, boot time, and drift monitored.
