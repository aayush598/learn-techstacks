# Cluster Autoscaler

> **Cluster management** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
The Cluster Autoscaler automatically increases the number of nodes in a cluster when pods are stuck Pending due to insufficient resources, and decreases node count when nodes are underutilized for a configurable period.

## Why you care
It removes the manual pain of scaling the cluster infrastructure, ensuring that workloads can schedule (adding nodes when needed) and that you don't pay for idle capacity (removing nodes when possible).

## How it works
1. **Desired state:** you set a node group (e.g. AWS Auto Scaling Group, GKE node pool) with a minimum, maximum, and desired size.
2. **Scale‑up trigger:** if a pod is Pending for > `scale‑up` timeout (default 10 min) because no node has enough allocatable CPU/memory, the Autoscaler adds nodes up to `max`.
3. **Scale‑down trigger:** after a node has been empty of pods for > `scale‑down` timeout (default 10 min) and has no critical pods (DaemonSet, system pods), it can be removed.
4. **Node groups:** you can have multiple groups with different sizes/architectures (e.g. GPU nodes, burstable burst nodes).

## Picture the flow
```text
Pod Pending (no resources) -> Cluster Autoscaler -> add node (up to max) -> pod schedules -> pending clears
   idle node (no pods > scale‑down timeout) -> Cluster Autoscaler -> remove node (down to min)
```

## A concrete example
A cluster with min 3, max 10 nodes; a new batch job needs 12 CPUs, no node has enough, so the Autoscaler adds a 4‑CPU node; once the job finishes and pods drain, the node is removed after 10 min of idleness.

## Common mistakes
- Setting `max` too low, so pods remain Pending indefinitely (or you over‑provision and waste money).
- Not accounting for `system‑reserved`/`kube‑reserved` memory/CPU, causing the Autoscaler to think capacity exists when it doesn't.
- Removing nodes that still host DaemonSet pods (the Autoscaler respects that, but manual checks help).

## What to watch (metrics)
- Pending pod count/time, Autoscaler scale‑up/down events, node add/remove latency, utilization trends, cost per node.

## 30-second interview answer
"The Cluster Autoscaler adds nodes when pods are Pending from insufficient resources and removes idle nodes after a timeout; I set appropriate min/max, reserve `system‑reserved`/`kube‑reserved`, and watch Pending pods and cost to tune the balance."
