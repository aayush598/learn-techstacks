# Cluster security

> **Cluster security** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
Cluster security is a Kubernetes concept that controls how workloads run, are exposed, stay healthy, and are operated at scale. At senior level, you treat it as a production contract: declarative spec, reconciliation, failure handling, and observability (cluster security context).

## Why you care (senior lens)
Kubernetes failures are usually config/operational: wrong probes, bad resource limits, rollout mistakes, RBAC gaps, noisy neighbors, or storage/network surprises. Knowing cluster security lets you design safe defaults and debug fast (cluster security context).

## How it works, step by step
1. Define desired state in YAML/manifests (or Helm/Kustomize) for cluster security (cluster security context).
2. API server validates/admit cluster security changes; etcd stores desired state (cluster security context).
3. Controllers/scheduler reconcile actual state toward desired cluster security state (cluster security context).
4. Kubelet/runtime executes pods for cluster security; CNI/CSI/CRI handle network/storage/runtime (cluster security context).
5. Health, rollout, and scaling signals continuously adjust cluster security behavior (cluster security context).
6. On cluster security failure, inspect events, pod status, logs, describe, metrics, and recent config changes (cluster security context).

## Picture the flow
```mermaid
flowchart TD
  N03eb0f2b3b["Manifest/Helm"]
  N3c6118c7bc["API Server (authn/authz/admission)"]
  N0b0bc5202c["etcd desired state"]
  Nd932b65c37["controller/scheduler reconcile"]
  N84bfa90e8a["kubelet + runtime on node"]
  Ncf142acc0f["cluster security behavior in cluster"]
  N2f40e5fa86["observe: kubectl/events/metrics/logs/traces"]
  N03eb0f2b3b --> N3c6118c7bc
  N3c6118c7bc --> N0b0bc5202c
  N0b0bc5202c --> Nd932b65c37
  Nd932b65c37 --> N84bfa90e8a
  N84bfa90e8a --> Ncf142acc0f
  Ncf142acc0f --> N2f40e5fa86
```

## A concrete example
A team rolled out a change related to cluster security. Pods looked "running" but traffic failed. Using `kubectl describe`, events, and metrics they found a config/probe/resource mismatch. They fixed the manifest, rolled out canary, and added alerts on readiness and restart rate (cluster security context).

## Design decisions and trade-offs
- Simplicity vs control in cluster security: managed defaults are easy; production needs explicit settings (cluster security context).
- Safety vs speed: strict rollout/validation prevents outages but slows risky changes (cluster security context).
- Cost vs reliability: more replicas/resources improve resilience but increase spend (cluster security context).
- Flexibility vs operability: advanced options are powerful but create debugging burden (cluster security context).

## Common mistakes (and how to avoid them)
- Relying on defaults for cluster security without understanding behavior.
- Missing requests/limits/probes/securityContext for cluster security.
- No rollout strategy or rollback plan for cluster security.
- Weak RBAC/secrets handling around cluster security.
- No observability (events/metrics/logs) for cluster security.
- Treating YAML as static; ignoring reconciliation/drift for cluster security.

## Production checklist
- Declarative manifest in Git, reviewed and versioned.
- Resource requests/limits, probes, and labels/selectors correct.
- RBAC least privilege and secrets managed securely.
- Rollout strategy (canary/rolling) and rollback tested.
- Alerts on failures, restarts, saturation, and bad rollouts.

## What to watch (metrics)
- Pod restarts, OOMKilled, CrashLoopBackOff, pending pods.
- Ready replicas vs desired, rollout progress/failures.
- CPU/memory throttling and node pressure.
- API errors, scheduler failures, event spikes related to cluster security.

## Senior-level interview answer
"Cluster security is a Kubernetes control-loop feature. I explain desired state, how controllers reconcile it, and what fails in production—probes, resources, RBAC, rollout, or dependency issues. Senior engineers use declarative config, safe rollouts, least privilege, and strong observability to keep clusters predictable." (cluster security context)

## Quick self-check
- Can I explain the desired-state/reconciliation model for cluster security?
- What are the top 3 failure modes and the kubectl commands to debug them?
- Are security, resources, and rollout safety configured?
- What metric tells me this is unhealthy before users notice?
