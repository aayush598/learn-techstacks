# DaemonSets

> **DaemonSets** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
A DaemonSet ensures one copy of a Pod runs on every (or selected) node, automatically adding pods as nodes join and removing them as nodes leave.

## Why you care
Node-level agents — log shippers, metrics collectors, service-mesh proxies, CNI, storage drivers — must run on each node, not a random subset.

## How it works
1. Declare a pod template and optional `nodeSelector`/affinity/tolerations to choose nodes.
2. The DaemonSet controller creates one pod per matching node.
3. New node joins → pod scheduled there; node removed → pod garbage-collected.
4. `updateStrategy: RollingUpdate` (default, `maxUnavailable`) or `OnDelete` for upgrades.

## Picture the flow
```text
DaemonSet (fluent-bit) -> Pod on Node 1 | Pod on Node 2 | Pod on Node 3
   Node 4 joins -> Pod scheduled on Node 4 automatically
```

## A concrete example
A DaemonSet runs Prometheus `node_exporter` on every node (tolerating all taints) to collect host CPU/memory/disk metrics across the cluster.

## Common mistakes
- Missing tolerations for tainted nodes → agent doesn't run on those nodes.
- DaemonSets consuming significant resources on every node (set requests/limits carefully).
- Using `OnDelete` and forgetting to delete old pods (stale versions remain).

## What to watch (metrics)
- Desired vs number-ready nodes (coverage gap), DaemonSet rollout status, per-node resource usage.

## 30-second interview answer
"A DaemonSet runs one pod on every matching node, adding/removing pods as nodes join/leave — used for node agents like log shippers, metrics exporters, CNI, and mesh proxies; I set tolerations for target nodes and tight resource requests."
