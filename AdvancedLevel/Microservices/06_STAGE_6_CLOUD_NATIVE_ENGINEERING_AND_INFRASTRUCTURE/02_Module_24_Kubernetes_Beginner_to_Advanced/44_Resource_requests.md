# Resource requests

> **Resource requests** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
Resource requests is a Kubernetes concept that controls how workloads run, are exposed, stay healthy, and are operated at scale. At senior level, you treat it as a production contract: declarative spec, reconciliation, failure handling, and observability (resource requests context).

## Why you care (senior lens)
Kubernetes failures are usually config/operational: wrong probes, bad resource limits, rollout mistakes, RBAC gaps, noisy neighbors, or storage/network surprises. Knowing resource requests lets you design safe defaults and debug fast (resource requests context).

## How it works, step by step
1. Define desired state in YAML/manifests (or Helm/Kustomize) for resource requests (resource requests context).
2. API server validates/admit resource requests changes; etcd stores desired state (resource requests context).
3. Controllers/scheduler reconcile actual state toward desired resource requests state (resource requests context).
4. Kubelet/runtime executes pods for resource requests; CNI/CSI/CRI handle network/storage/runtime (resource requests context).
5. Health, rollout, and scaling signals continuously adjust resource requests behavior (resource requests context).
6. On resource requests failure, inspect events, pod status, logs, describe, metrics, and recent config changes (resource requests context).

## Picture the flow
```mermaid
flowchart TD
  N03eb0f2b3b["Manifest/Helm"]
  N3c6118c7bc["API Server (authn/authz/admission)"]
  N0b0bc5202c["etcd desired state"]
  Nd932b65c37["controller/scheduler reconcile"]
  N84bfa90e8a["kubelet + runtime on node"]
  Ncc5c5c1315["resource requests behavior in cluster"]
  N2f40e5fa86["observe: kubectl/events/metrics/logs/traces"]
  N03eb0f2b3b --> N3c6118c7bc
  N3c6118c7bc --> N0b0bc5202c
  N0b0bc5202c --> Nd932b65c37
  Nd932b65c37 --> N84bfa90e8a
  N84bfa90e8a --> Ncc5c5c1315
  Ncc5c5c1315 --> N2f40e5fa86
```

## A concrete example
A team rolled out a change related to resource requests. Pods looked "running" but traffic failed. Using `kubectl describe`, events, and metrics they found a config/probe/resource mismatch. They fixed the manifest, rolled out canary, and added alerts on readiness and restart rate (resource requests context).

## Design decisions and trade-offs
- Simplicity vs control in resource requests: managed defaults are easy; production needs explicit settings (resource requests context).
- Safety vs speed: strict rollout/validation prevents outages but slows risky changes (resource requests context).
- Cost vs reliability: more replicas/resources improve resilience but increase spend (resource requests context).
- Flexibility vs operability: advanced options are powerful but create debugging burden (resource requests context).

## Common mistakes (and how to avoid them)
- Relying on defaults for resource requests without understanding behavior.
- Missing requests/limits/probes/securityContext for resource requests.
- No rollout strategy or rollback plan for resource requests.
- Weak RBAC/secrets handling around resource requests.
- No observability (events/metrics/logs) for resource requests.
- Treating YAML as static; ignoring reconciliation/drift for resource requests.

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
- API errors, scheduler failures, event spikes related to resource requests.

## Senior-level interview answer
"Resource requests is a Kubernetes control-loop feature. I explain desired state, how controllers reconcile it, and what fails in production—probes, resources, RBAC, rollout, or dependency issues. Senior engineers use declarative config, safe rollouts, least privilege, and strong observability to keep clusters predictable." (resource requests context)

## Quick self-check
- Can I explain the desired-state/reconciliation model for resource requests?
- What are the top 3 failure modes and the kubectl commands to debug them?
- Are security, resources, and rollout safety configured?
- What metric tells me this is unhealthy before users notice?
