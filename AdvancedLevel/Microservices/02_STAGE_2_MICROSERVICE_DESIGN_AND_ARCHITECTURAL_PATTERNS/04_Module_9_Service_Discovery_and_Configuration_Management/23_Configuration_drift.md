# Configuration drift

> **Configuration drift** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
Configuration drift is when running instances' actual settings diverge from the intended/declared configuration — through manual fixes, out-of-band edits, or failed rollouts.

## Why you care
Drift makes behavior unpredictable and debugging nightmarish ("it works on pod A but not pod B") and undermines security compliance. Detecting and eliminating drift keeps the fleet consistent and auditable.

## Causes and detection
1. **Manual hotfixes** applied directly to hosts/containers.
2. **Failed/partial rollouts** leaving some instances on old versions.
3. **Immutable violations** (editing config in place instead of redeploying/declaring).
4. **Detection:** compare live config snapshot against declared source (Git/config server) continuously; flag version skew.
5. **Prevention:** immutable infra + declarative config (GitOps) + drift alerting/remediation.

## Picture the flow
```text
Declared config (Git) <--continuous diff--> live instance snapshots
   -> drift detected -> alert + auto-reconcile / block manual edits
```

## A concrete example
An engineer SSHes in and changes a log level on one VM; a drift detector flags that instance as non-compliant and GitOps reconciles it back to the declared config.

## Common mistakes
- Allowing SSH/manual production edits with no reconciliation.
- Assuming config deployment succeeded without verifying the active version on every instance.
- Ignoring small drift until it causes a subtle inconsistency incident.

## What to watch (metrics)
- Drifted-instance count, config-version skew, time-to-detect/reconcile, manual-change audit events.

## 30-second interview answer
"Drift is divergence between declared and actual config, caused by manual edits or partial rollouts. I prevent it with immutable/declarative GitOps, detect it by continuously diffing live snapshots against the source of truth, and auto-reconcile or alert."
