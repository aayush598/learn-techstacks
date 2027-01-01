# Controller manager

> **Controller manager** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
The kube-controller-manager runs reconciliation loops ("controllers") that watch cluster state and make changes to drive actual state toward the declared desired state.

## Why you care
Controllers are what make Kubernetes self-healing and declarative: they replace dead pods, roll out deployments, clean up completed jobs, and maintain endpoints automatically.

## The reconciliation pattern
```text
for each object: observe desired state -> compare with actual state -> act to close the gap -> repeat
```
Controllers use **level-triggered** reconciliation (recompute from current state, not just events), so missed events self-correct.

## Built-in controllers
- **Deployment / ReplicaSet:** maintain replica count, roll out new ReplicaSets.
- **Node controller:** detect node failure, evict/taint pods.
- **Endpoint / EndpointSlice:** keep Service endpoints in sync with ready pods.
- **Namespace, ServiceAccount, Job/CronJob, GarbageCollector, DaemonSet, StatefulSet**, etc.
- **Custom controllers (Operators):** watch CRDs via client-go informers.

## Picture the flow
```text
Desired (etcd via API watch) -> Controller reconcile loop -> API writes -> actual state converges
   (level-triggered: periodic resync heals missed events)
```

## A concrete example
You delete a pod of a Deployment; the ReplicaSet controller sees actual=2, desired=3, creates a new pod — no manual intervention.

## Common mistakes
- Editing managed child objects directly (e.g. editing a ReplicaSet owned by a Deployment — controller reverts it).
- Writing controllers that are event-triggered only (fragile on missed events) or not idempotent.
- Leader election misconfigured when running multiple controller-manager replicas (split-brain writes).

## What to watch (metrics)
- Workqueue depth/retries, reconciliation errors, leader election status, stale endpoints, pod churn.

## 30-second interview answer
"Controllers are level-triggered reconciliation loops watching the API server to drive actual state toward desired state — Deployment, Node, EndpointSlice, and custom Operators all work this way. Idempotency and leader election are essential for correctness."
