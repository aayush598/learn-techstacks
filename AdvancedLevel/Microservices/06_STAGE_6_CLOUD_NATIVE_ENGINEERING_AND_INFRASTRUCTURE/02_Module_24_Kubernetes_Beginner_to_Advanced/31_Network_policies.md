# Network policies

> **Network policies** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
Network policies is a Kubernetes concept that controls how workloads run, are exposed, stay healthy, and are operated at scale. At senior level, you treat it as a production contract: declarative spec, reconciliation, failure handling, and observability (network policies context).

## Why you care (senior lens)
Kubernetes failures are usually config/operational: wrong probes, bad resource limits, rollout mistakes, RBAC gaps, noisy neighbors, or storage/network surprises. Knowing network policies lets you design safe defaults and debug fast (network policies context).

## How it works, step by step
1. Define desired state in YAML/manifests (or Helm/Kustomize) for network policies (network policies context).
2. API server validates/admit network policies changes; etcd stores desired state (network policies context).
3. Controllers/scheduler reconcile actual state toward desired network policies state (network policies context).
4. Kubelet/runtime executes pods for network policies; CNI/CSI/CRI handle network/storage/runtime (network policies context).
5. Health, rollout, and scaling signals continuously adjust network policies behavior (network policies context).
6. On network policies failure, inspect events, pod status, logs, describe, metrics, and recent config changes (network policies context).

## Picture the flow
```mermaid
flowchart TD
  N03eb0f2b3b["Manifest/Helm"]
  N3c6118c7bc["API Server (authn/authz/admission)"]
  N0b0bc5202c["etcd desired state"]
  Nd932b65c37["controller/scheduler reconcile"]
  N84bfa90e8a["kubelet + runtime on node"]
  N8435452099["network policies behavior in cluster"]
  N2f40e5fa86["observe: kubectl/events/metrics/logs/traces"]
  N03eb0f2b3b --> N3c6118c7bc
  N3c6118c7bc --> N0b0bc5202c
  N0b0bc5202c --> Nd932b65c37
  Nd932b65c37 --> N84bfa90e8a
  N84bfa90e8a --> N8435452099
  N8435452099 --> N2f40e5fa86
```

## A concrete example
A team rolled out a change related to network policies. Pods looked "running" but traffic failed. Using `kubectl describe`, events, and metrics they found a config/probe/resource mismatch. They fixed the manifest, rolled out canary, and added alerts on readiness and restart rate (network policies context).

## Design decisions and trade-offs
- Simplicity vs control in network policies: managed defaults are easy; production needs explicit settings (network policies context).
- Safety vs speed: strict rollout/validation prevents outages but slows risky changes (network policies context).
- Cost vs reliability: more replicas/resources improve resilience but increase spend (network policies context).
- Flexibility vs operability: advanced options are powerful but create debugging burden (network policies context).

## Common mistakes (and how to avoid them)
- Relying on defaults for network policies without understanding behavior.
- Missing requests/limits/probes/securityContext for network policies.
- No rollout strategy or rollback plan for network policies.
- Weak RBAC/secrets handling around network policies.
- No observability (events/metrics/logs) for network policies.
- Treating YAML as static; ignoring reconciliation/drift for network policies.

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
- API errors, scheduler failures, event spikes related to network policies.

## Senior-level interview answer
"Network policies is a Kubernetes control-loop feature. I explain desired state, how controllers reconcile it, and what fails in production—probes, resources, RBAC, rollout, or dependency issues. Senior engineers use declarative config, safe rollouts, least privilege, and strong observability to keep clusters predictable." (network policies context)

## Quick self-check
- Can I explain the desired-state/reconciliation model for network policies?
- What are the top 3 failure modes and the kubectl commands to debug them?
- Are security, resources, and rollout safety configured?
- What metric tells me this is unhealthy before users notice?
