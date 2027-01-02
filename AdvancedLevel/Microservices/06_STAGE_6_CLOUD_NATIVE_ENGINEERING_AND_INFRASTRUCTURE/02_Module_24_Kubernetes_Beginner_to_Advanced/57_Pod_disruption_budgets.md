# Pod disruption budgets

> **Cluster management** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
A PodDisruptionBudget (PDB) guarantees that during voluntary disruptions (drain, node upgrade, cluster autoscaler scale‑down), at least a minimum number or percentage of pods from a given set remain available.

## Why you care
Without a PDB, a drain or scale‑down can evict all pods of a Deployment or ReplicaSet at once, causing an outage; PDBs let you control the maximum disruption budget and keep some pods running.

## How it works
1. Define `minAvailable` (minimum number of pods that must stay up) or `maxUnavailable` (maximum number that can be taken down at once).
2. The PDB is attached to a set of pods via a label selector (usually owned by a Deployment, ReplicaSet, or StatefulSet).
3. When a node is drained (`kubectl drain`), the drain controller respects the PDB: it only evicts pods up to the `maxUnavailable` limit, or ensures at least `minAvailable` remain running.
4. The Cluster Autoscaler also respects PDBs when considering whether a node can be safely removed.

## Picture the flow
```text
Deployment with 5 pods, PDB minAvailable: 3 -> kubectl drain node -> at most 2 pods evicted, 3 stay running
```

## A concrete example
A Deployment of 6 web front‑end pods with `minAvailable: 4`; during a node upgrade, the drain controller evicts at most 2 pods at a time, keeping 4 available to serve traffic; the remaining pods are rescheduled onto new nodes.

## Common mistakes
- Setting `minAvailable: 1` on a small Deployment (evicts almost all pods, causing outage).
- Forgetting that PDBs also affect `kubectl rollout pause` and `rollout undo`.
- Using `maxUnavailable: 100%` (evicts all pods, no availability guarantee).

## What to watch (metrics)
- PDB enforcement count, evictions per drain, pod availability during drain, relation to rollout status.

## 30-second interview answer
"A PDB guarantees that at least `minAvailable` pods (or at most `maxUnavailable`) remain up during voluntary disruptions like drain or autoscale; I set `minAvailable` based on desired availability and verify drain respects it."
