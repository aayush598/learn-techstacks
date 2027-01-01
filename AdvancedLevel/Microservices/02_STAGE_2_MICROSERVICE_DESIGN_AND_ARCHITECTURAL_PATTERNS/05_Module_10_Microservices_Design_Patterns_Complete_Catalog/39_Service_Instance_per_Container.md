# Service Instance per Container — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Package each service instance as its own container image and deploy one container per instance, giving process/resource isolation with fast, immutable releases.

## Plain-English explanation (read this first)
Package one service and its runtime into an immutable container image and run instances under Kubernetes or ECS. Every deploy produces a new content-addressed digest, so rollback is redeploying the previous digest. You get fast startup, dense packing, and clean isolation — but you must handle image scanning, signing, and container-level security.

## How it works — step by step
1. Build a minimal image from a pinned base plus the service artifact.
2. Scan and sign the image; deploy by digest, not mutable tags.
3. Set CPU/memory requests/limits, probes, and PodDisruptionBudgets.
4. Roll out with readiness-gated canary or rolling deployment.
5. Apply network policies and mount secrets dynamically (never bake them in).

## Picture
```plaintext
Source -> [Build immutable image + pin digest] -> [Registry + scan/sign]
Orchestrator -> [Pod: 1 service container (+ sidecars)] x N
  per container: own cgroups/memory/netns, requests/limits, probes, SIGTERM drain
```
```mermaid
flowchart LR
  CI[CI: Build + Scan + Sign] --> REG[(Image Registry
pinned digest)]
  K[Orchestrator] -->|pull by digest| P1[Pod 1
Service Container]
  K --> P2[Pod 2
Service Container]
  K --> P3[Pod N
Service Container]
  P1 --> LB[Service / Ingress]
  P2 --> LB
  P3 --> LB
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Container image | Immutable package of app + runtime + libraries. |
| Immutable digest | Content hash uniquely identifying exact image bytes. |
| Pod | Smallest deployable unit in Kubernetes. |
| Request vs limit | Reserved resources vs hard ceiling. |
| Image scanning | Checking layers for known CVEs. |
| Image signing | Cryptographic proof of provenance (cosign/Sigstore). |
| Admission policy | OPA/Kyverno rules rejecting unapproved pods. |
| PodDisruptionBudget | Minimum available pods during voluntary disruption. |
| Network policy | Allow-list of pod-to-pod traffic. |
| Ephemeral storage | Container-local disk that disappears on restart. |

## Quick comparison

| Unit | Service per Container | Service per VM | Multiple Services per Host | Principal call |
|---|---|---|---|---|
| Boot/scale speed | Seconds | Tens of seconds-minutes | Fast (no new OS) | Containers win for elasticity |
| Isolation | Process/cgroup/namespace | Full OS kernel | Process only | VM for hard multi-tenant isolation |
| Ops overhead | Orchestrator complexity | VM patching/image mgmt | Dependency/version conflicts | Containers + platform automation |

## Rules you must not break
- Containers are immutable and stateless; all durable state lives in external managed stores.
- Deployments reference immutable, scanned, signed image digests.
- Resource limits, probes, and graceful termination are defined for every service.

## Numbers and limits to remember
- Image size target: minimal/distroless base (tens of MB) reduces pull time and CVE count; pin digests to prevent silent drift.
- Resource sizing: requests ≈ steady-state p50-p95 usage, limits ≈ p99 + burst headroom; monitor throttling (CPU throttled time, OOMKills) to tune.
- Termination: terminationGracePeriodSeconds >= longest in-flight request deadline; readiness fails immediately on SIGTERM with preStop drain.

## What breaks in production (and the fix)
- **Mutable tags and drift:** Deploying :latest means a rebuild changes production without a traceable artifact; rollback is impossible. *Fix:* Deploy by digest, promote the same immutable artifact across environments, enforce in admission policy.
- **No resource limits:** A memory leak in one container starves the node and evicts unrelated services. *Fix:* Set requests/limits and quotas; alert on OOMKills and CPU throttling.
- **State in the container:** Local files/sessions are lost on reschedule, making instances non-interchangeable. *Fix:* Externalize all state to databases/object storage/caches; treat containers as disposable.

## What to measure
- container_restart_count, OOMKill_total, and cpu_throttled_time by service/version.
- image_pull_time_p99, image_digest_deployed vs approved, and CVE/scan_failures.
- requests_vs_actual_utilization (capacity efficiency) and PodDisruptionBudget compliance.
- in_flight_dropped_on_termination (zero target during rollouts).

## Security and privacy in plain words
- Run containers as non-root with read-only root filesystems, dropped capabilities, and seccomp/AppArmor profiles; scan and sign images and enforce admission policies (OPA/Kyverno).
- Network policies restrict container-to-container traffic to declared dependencies; secrets are mounted dynamically (not baked into images).

## Real-world examples
1. Kubernetes and AWS ECS made service-per-container the default unit for microservices, paired with immutable images and declarative rollouts.
2. Netflix's container/platform evolution moved from VM-based deployment to immutable container images with automated canary and rollback pipelines.

## Fast interview answers

### Q1. Why immutable image digests instead of tags?

**Answer:** A tag like :latest or :v2 is mutable — it can be overwritten, so two environments or two rollouts can run different code under the same name, destroying traceability and rollback. A content-addressed digest uniquely identifies exact bytes; promoting one digest across environments guarantees what you tested is what you run.

### Q2. How do you size container CPU/memory requests and limits?

**Answer:** Start from measured p50/p95/p99 utilization under realistic load: requests cover steady-state so scheduling is efficient, limits bound blast radius with burst headroom. Watch CPU throttling and OOMKills — throttling near p99 means requests/limits are too low; chronically low utilization means over-provisioning. Revisit after traffic shifts.

### Q3. When would you still choose a VM per service over a container?

**Answer:** When you need full OS-kernel isolation for regulatory/multi-tenant boundaries, must run a legacy service that assumes a full OS/specific kernel modules, or operate in an environment without a container orchestrator. For most stateless microservices, containers give faster scaling and better resource efficiency with adequate isolation.

## Mistakes to avoid
- Deploying mutable tags and patching running containers manually.
- Omitting resource requests/limits, probes, or graceful shutdown.
- Storing logs, sessions, or durable state inside the container filesystem.

## 1-minute sign-off checklist
- [ ] Immutable, minimal, scanned, signed images deployed by digest.
- [ ] One primary service process per container; no local durable state.
- [ ] CPU/memory requests/limits plus startup/liveness/readiness probes.
- [ ] Graceful SIGTERM drain; terminationGracePeriod >= request deadline.
- [ ] Non-root runtime, admission policy, and network policies enforced.
