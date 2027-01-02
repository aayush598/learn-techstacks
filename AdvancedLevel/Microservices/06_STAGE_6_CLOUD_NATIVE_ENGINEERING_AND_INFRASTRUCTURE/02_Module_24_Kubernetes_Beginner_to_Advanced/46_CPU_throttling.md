# Resource limits

> **Cluster scheduling** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
Resource limits cap the maximum CPU and memory a pod may use — the Linux cgroup enforcement that prevents a single pod from starving the node or other pods.

## Why you care
Without limits, a memory leak or CPU‑intensive workload can exhaust node resources, cause OOM kills, or throttle the entire cluster; limits also determine the QoS tier and eviction ordering.

## How they work
1. `resources.limits` sets hard caps; the Linux cgroup enforces them.
2. If a pod exceeds its memory limit, the OOM killer selects a victim (often the pod itself) based on QoS tier.
3. CPU limits are enforced via CPU quotas; the pod can burst up to its request, but is throttled beyond the limit.
4. `terminationGracePeriodSeconds` gives the pod time to cleanly exit when a node is under pressure.

## Picture the flow
```text
Pod: requests 250m CPU, limits 500m CPU -> cgroup CPU quota = 500m; usage > 500m -> throttled
   memory: requests 128Mi, limits 512Mi -> if usage > 512Mi -> OOM kill (QoS tier decides victim)
```

## A concrete example
A data‑processing pod with `limits: cpu: 1, memory: 2Gi` will be throttled at 1 CPU core and OOM‑killed if it tries to use >2 GiB, protecting the node from being drained.

## Common mistakes
- Setting limits too low (frequent OOM/throttling → pod restarts, SLA breaches).
- Setting requests = limits always (Guaranteed tier) — may be intended for latency‑critical pods but reduces scheduler flexibility.
- No `terminationGracePeriod` + OOM kill race (pod killed before finishing in‑flight requests).

## What to watch (metrics)
- OOM kill count, CPU throttling time %, OOMScoreAdj per QoS tier, eviction rate, process exit codes.

## 30-second interview answer
"Resource limits cap the maximum CPU/memory a pod may use via cgroups; exceeding memory triggers OOM kill (ordered by QoS tier), exceeding CPU throttles the workload. I set limits with headroom above requests and tune grace periods so pods can exit cleanly under pressure."
