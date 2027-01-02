# Priority classes

> **Cluster scheduling** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
A PriorityClass is a cluster‑wide object that assigns a priority value to pods; the scheduler uses this value when deciding which pods to admit first, and which pods to evict under node pressure.

## Why you care
You can prioritize critical system pods (DNS, storage controller, monitoring) over best‑effort workloads (batch jobs, dev environments) so that when a node runs low on resources, the least‑valuable pods are evicted first.

## How it works
1. **Create a PriorityClass:** name and `value` (integer, 0‑1000000 typically) and an optional `globalDefault` (whether to use this for pods without a priority).
2. **Assign to a pod:** `spec.priorityClassName: <name>` in the pod spec.
3. **Scheduler behavior:** when a node doesn't have enough resources for all pending pods, the scheduler ranks pods by priority; higher‑value pods are scheduled first, lower‑value pods stay Pending or are evicted first under node pressure.
4. **Eviction ordering:** under node memory/CPU pressure, the kube‑eviction‑manager selects pods to evict based on QoS tier first, then by priority (lower priority evicted first within the same QoS tier).

## Picture the flow
```text
Pending pods: P1 (priority 1000000, Guaranteed), P2 (priority 0, Best‑effort), P3 (priority 500000, Burstable)
   Node has capacity for only one → P1 scheduled, P2 and P3 stay Pending
   Node memory pressure → evict P2 (Best‑effort, low priority) before P1 (Guaranteed)
```

## A concrete example
A cluster runs a latency‑sensitive API (priority 1000000, Guaranteed), a batch ETL job (priority 0, Best‑effort), and a monitoring agent (priority 500000, Burstable); if a node runs out of memory, the ETL job is evicted first, then the monitoring agent if needed, and the API stays up.

## Common mistakes
- Setting too many pods with the highest priority, defeating the purpose (all become Guaranteed‑class).
- Not setting `globalDefault` so pods without a priorityClassName get a reasonable default (usually 0).
- Using very high values (e.g. > 1000000) may cause unexpected behavior or conflicts with system priorities.

## What to watch (metrics)
- Priority distribution across pods, Pending pod count due to insufficient priority, eviction count per priority tier, scheduler logs for priority‑based decisions.

## 30-second interview answer
"A PriorityClass assigns an integer priority to pods; the scheduler favors higher‑priority pods when resources are scarce, and under node pressure lower‑priority pods are evicted first within the same QoS tier; I use high values for critical system pods and 0 for best‑effort batch jobs."
