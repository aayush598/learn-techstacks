# Taints and tolerations

> **Cluster scheduling** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
A Taint is a label on a node that repels pods that don't have a matching Toleration; together they control which pods can schedule on which nodes, enabling dedicated nodes, isolation, and cordoned states.

## Why you care
You can reserve nodes for specific workloads (e.g. GPU, in‑memory caching, logging), drain nodes for maintenance, or create quarantine zones for insecure pods.

## How it works
1. **Taint on node:** `key: value: effect` — effects are `NoSchedule`, `PreferNoSchedule`, `Remove` (deletes pods that can't tolerate).
2. **Toleration on pod:** `key: value: effect:` optional; if the pod's toleration matches the node's taint (same key, value optional, effect matches), the pod can be scheduled on the node.
3. **Multiple taints:** a pod must tolerate ALL taints on a node to be scheduled there.
4. **Default taints:** control‑plane nodes have `node-role.kubernetes.io/control-plane:NoSchedule` so workloads don't land there by default.

## Picture the flow
```text
Node has taint: dedicated=gpu:NoSchedule
Pod without toleration -> rejected (NoSchedule)
Pod with toleration: dedicated=gpu:NoSchedule -> scheduled on that node
```

## A concrete example
A node pool labeled with `node-type: gpu` has taint `nvidia.com/gpu:NoSchedule`; pods requesting a GPU add `tolerations: [key: nvidia.com/gpu, effect: NoSchedule]` and are scheduled only on GPU nodes.

## Common mistakes
- Forgetting the `effect` field — a toleration with only key/value may not match if the taint has a different effect.
- Adding a toleration without a corresponding taint (no effect; the pod still schedules anywhere).
- Tainting all nodes without a valid reason, reducing overall cluster capacity.

## What to watch (metrics)
- Node taint count, pod toleration match count, scheduled vs unscheduled pods, drain/uncordon events.

## 30-second interview answer
"A Taint repels pods unless they have a matching Toleration; effects are NoSchedule (reject), PreferNoSchedule (soft), Remove (evict). I use taints to dedicate nodes (GPU, in‑memory) and drain them for maintenance, always matching key/effect."
