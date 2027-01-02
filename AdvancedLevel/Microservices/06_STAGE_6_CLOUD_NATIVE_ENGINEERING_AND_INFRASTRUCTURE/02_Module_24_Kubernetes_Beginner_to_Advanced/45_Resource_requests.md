# Resource requests

> **Cluster scheduling** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
Resource requests are the amount of CPU and memory that a pod claims the scheduler should reserve for it — the scheduler uses these to decide which node can fit the pod and to enforce fair share.

## Why you care
Requests are the primary factor in scheduling (a pod won't be placed on a node with insufficient remaining capacity). They also set the baseline for QoS (Quality of Service) tier: Guaranteed (requests=limits), Burstable (requests<limits), Best-effort (no requests).

## How the scheduler uses requests
1. Each node has allocatable CPU/memory (total minus system daemons, kube‑reserved, system‑reserved).
2. When a pod is scheduled, its requests are subtracted from the node's allocatable pool.
3. The scheduler also considers `limits` for QoS tier and eviction ordering.
4. If no node has enough allocatable capacity, the pod stays `Pending`.

## Picture the flow
```text
Pod spec: resources: { requests: { cpu: "500m", memory: "128Mi" } } -> scheduler checks node allocatable -> if fits, pod scheduled; else Pending
```

## A concrete example
A pod with `requests: cpu: 250m, memory: 256Mi` and `limits: cpu: 500m, memory: 512Mi` is Burstable; the scheduler ensures at least 250m CPU and 256Mi memory are free on the target node.

## Common mistakes
- Setting requests too high → pods stay Pending, under‑utilized nodes.
- Setting requests = limits always (Guaranteed tier) — may be intended for critical pods but can reduce scheduler flexibility.
- Forgetting that `limits` above `requests` cause the pod to be evicted first under node pressure (Best-effort eviction order: Best-effort → Burstable → Guaranteed).

## What to watch (metrics)
- Pending pod count/time, node allocatable vs used, QoS tier distribution, eviction count, OOMKilled events.

## 30-second interview answer
"Resource requests tell the scheduler how much CPU/memory to reserve per pod; they also set the QoS tier (Guaranteed/Burstable/Best-effort). I set requests based on typical usage and limits above for headroom, watching pending pods and evictions to tune."
