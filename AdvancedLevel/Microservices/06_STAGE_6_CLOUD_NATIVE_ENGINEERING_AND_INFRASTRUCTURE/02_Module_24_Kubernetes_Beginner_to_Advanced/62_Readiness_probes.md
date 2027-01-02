# Readiness probes

> **Readiness probes** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
Readiness probes is a Kubernetes concept that controls how workloads run, are exposed, stay healthy, and are operated at scale. At senior level, you treat it as a production contract: declarative spec, reconciliation, failure handling, and observability (readiness probes context).

## Why you care (senior lens)
Kubernetes failures are usually config/operational: wrong probes, bad resource limits, rollout mistakes, RBAC gaps, noisy neighbors, or storage/network surprises. Knowing readiness probes lets you design safe defaults and debug fast (readiness probes context).

## How it works, step by step
1. Define desired state in YAML/manifests (or Helm/Kustomize) for readiness probes (readiness probes context).
2. API server validates/admit readiness probes changes; etcd stores desired state (readiness probes context).
3. Controllers/scheduler reconcile actual state toward desired readiness probes state (readiness probes context).
4. Kubelet/runtime executes pods for readiness probes; CNI/CSI/CRI handle network/storage/runtime (readiness probes context).
5. Health, rollout, and scaling signals continuously adjust readiness probes behavior (readiness probes context).
6. On readiness probes failure, inspect events, pod status, logs, describe, metrics, and recent config changes (readiness probes context).

## Picture the flow
```mermaid
flowchart TD
  N03eb0f2b3b["Manifest/Helm"]
  N3c6118c7bc["API Server (authn/authz/admission)"]
  N0b0bc5202c["etcd desired state"]
  Nd932b65c37["controller/scheduler reconcile"]
  N84bfa90e8a["kubelet + runtime on node"]
  N00a1ed0ded["readiness probes behavior in cluster"]
  N2f40e5fa86["observe: kubectl/events/metrics/logs/traces"]
  N03eb0f2b3b --> N3c6118c7bc
  N3c6118c7bc --> N0b0bc5202c
  N0b0bc5202c --> Nd932b65c37
  Nd932b65c37 --> N84bfa90e8a
  N84bfa90e8a --> N00a1ed0ded
  N00a1ed0ded --> N2f40e5fa86
```

## A concrete example
A team rolled out a change related to readiness probes. Pods looked "running" but traffic failed. Using `kubectl describe`, events, and metrics they found a config/probe/resource mismatch. They fixed the manifest, rolled out canary, and added alerts on readiness and restart rate (readiness probes context).

## Design decisions and trade-offs
- Simplicity vs control in readiness probes: managed defaults are easy; production needs explicit settings (readiness probes context).
- Safety vs speed: strict rollout/validation prevents outages but slows risky changes (readiness probes context).
- Cost vs reliability: more replicas/resources improve resilience but increase spend (readiness probes context).
- Flexibility vs operability: advanced options are powerful but create debugging burden (readiness probes context).

## Common mistakes (and how to avoid them)
- Relying on defaults for readiness probes without understanding behavior.
- Missing requests/limits/probes/securityContext for readiness probes.
- No rollout strategy or rollback plan for readiness probes.
- Weak RBAC/secrets handling around readiness probes.
- No observability (events/metrics/logs) for readiness probes.
- Treating YAML as static; ignoring reconciliation/drift for readiness probes.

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
- API errors, scheduler failures, event spikes related to readiness probes.

## Senior-level interview answer
"Readiness probes is a Kubernetes control-loop feature. I explain desired state, how controllers reconcile it, and what fails in production—probes, resources, RBAC, rollout, or dependency issues. Senior engineers use declarative config, safe rollouts, least privilege, and strong observability to keep clusters predictable." (readiness probes context)

## Quick self-check
- Can I explain the desired-state/reconciliation model for readiness probes?
- What are the top 3 failure modes and the kubectl commands to debug them?
- Are security, resources, and rollout safety configured?
- What metric tells me this is unhealthy before users notice?
