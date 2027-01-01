# Scheduler

> **Scheduler** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
The kube-scheduler watches for newly created Pods with no node assigned and picks the best node for each, based on constraints (requests, taints, affinity) and scoring preferences.

## Why you care
Scheduling decisions affect availability, latency (data locality/zone spread), resource utilization, and cost. Poor placement causes Pending pods, hot nodes, or correlated AZ failures.

## How it decides (two phases)
1. **Filtering (predicates):** eliminate nodes that can't run the pod — insufficient CPU/memory, untolerated taints, node selector/affinity mismatch, volume/zone constraints.
2. **Scoring (priorities):** rank feasible nodes — least allocated resources, image locality, zone spreading (`TopologySpreadConstraints`/pod anti-affinity), balanced resource usage.
3. **Binding:** assign the pod to the highest-scoring node (via the API server).
4. **Plugins/extensibility:** scheduling framework plugins and custom schedulers via `schedulerName`.

## Picture the flow
```text
Unscheduled Pod -> Filtering (feasible nodes) -> Scoring (rank) -> Bind to best node
   -> kubelet on that node starts it
```

## A concrete example
A Deployment with `topologySpreadConstraints` across zones and pod anti-affinity spreads 6 replicas 2-per-AZ, so losing one AZ leaves 4 healthy replicas rather than all 6 in one zone.

## Common mistakes
- No resource `requests` → scheduler guesses poorly and overcommits nodes.
- Over-constraining with strict affinity so pods stay Pending.
- Ignoring topology spread → all replicas land on one node/AZ (correlated failure).

## What to watch (metrics)
- Pending pod count/time, scheduling latency, preemption count, node utilization balance, failed-filter reasons.

## 30-second interview answer
"The scheduler filters nodes by hard constraints (requests, taints, affinity, volumes) then scores feasible ones (resource balance, locality, topology spread) and binds the pod; I set accurate requests and use topology spread/anti-affinity to avoid correlated failures."
