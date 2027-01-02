# Memory limits

> **Cluster scheduling** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
Memory limits cap the amount of RAM a pod may use, enforced by Linux cgroups; exceeding the limit triggers the OOM (out‑of‑memory) killer to select a victim based on the pod's QoS tier.

## Why you care
A runaway process, memory leak, or large in‑memory dataset can consume all node RAM, causing other pods to be OOM‑killed or the node itself to be reclaimed; limits isolate workloads and set expectations.

## How it works
1. `resources.limits.memory` sets a hard cap (e.g. `512Mi`, `1Gi`, `2Gi`).
2. The cgroup tracks the pod's actual RSS (resident set size) plus kernel allocations.
3. When RSS crosses the limit, the kernel may send OOMkill to the pod (or node, if no class‑filter).
4. QoS tier determines eviction order under node pressure: Best‑effort first, then Burstable, then Guaranteed last.

## Picture the flow
```text
Pod RSS grows -> crosses memory limit -> cgroup triggers OOM kill -> kernel chooses victim based on QoS
   (Best‑effort pod killed first, then Burstable, then Guaranteed if necessary)
```

## A concrete example
A caching pod with `limits: memory: 1Gi` and `requests: memory: 500Mi`; if the cache grows past 1 GiB, the kernel OOM‑kills the pod, and the cache service restarts with a fresh cache.

## Common mistakes
- Setting memory limits too close to the application's peak usage (no headroom → constant OOM).
- Forgetting that `requests` ≤ `limits` determines QoS tier; requesting too much can cause Pending.
- Ignoring that the kernel may OOM the node itself if pod cgroup isn't sufficient (node-level overcommit).

## What to watch (metrics)
- OOM kill count, RSS vs limit, OOMScoreAdj per pod, node memory free %, QoS tier distribution.

## 30-second interview answer
"I set memory limits with headroom above typical usage, keep requests ≤ limits to define QoS tier, and watch OOM kills and RSS vs limit to adjust — the kernel OOM‑kills based on QoS tier order under node pressure."
