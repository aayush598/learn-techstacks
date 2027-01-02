# QoS classes

> **Cluster scheduling** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
Kubernetes assigns a Quality‑of‑Service tier to every pod based on its `resources.requests` and `resources.limits`: `Guaranteed` (requests equal limits), `Burstable` (limits > requests or no requests), `Best‑effort` (no requests, no limits).

## Why you care
The tier determines eviction ordering when a node runs out of memory or CPU: Best‑effort pods are killed first, then Burstable, then Guaranteed last. It also influences scheduler behavior and pod priority.

## How it works
| Tier | requests | limits | Typical use |
|------|----------|--------|-------------|
| **Guaranteed** | equals limits (both set) | critical system services, latency‑sensitive workloads |
| **Burstable** | set, limits > requests (or limits absent, requests set) | most application pods, can burst above request |
| **Best‑effort** | neither set | best‑effort batch jobs, testing, can be evicted easily |

## Eviction order under node pressure
1. **Best‑effort** pods are evicted first (no reservations).
2. **Burstable** pods next (only the excess above requests can be reclaimed).
3. **Guaranteed** pods last (their reserved requests+limits are protected, but may still be evicted if node pressure is extreme and `system‑reserved`/`kube‑reserved` margins are exceeded).

## Picture the flow
```text
Node memory pressure -> evict Best‑effort pod -> if still low -> evict Burstable pod -> if still low -> consider evicting Guaranteed pod
```

## A concrete example
A mixed‑workload node runs a Guaranteed‑tier monitoring agent, Burstable‑tier web front‑ends, and Best‑effort‑trait batch jobs; when memory runs low, the batch jobs are killed first, then the web pods, then the monitoring agent stays up.

## Common mistakes
- All pods set as Guaranteed (no eviction ordering, one bad actor can starve the node).
- No requests set → pod defaults to Best‑effort and may be killed unexpectedly.
- Over‑committing node capacity with Burstable pods that routinely burst above requests.

## What to watch (metrics)
- QoS tier distribution, eviction count per tier, OOMKilled rates, pending pods due to insufficient capacity.

## 30-second interview answer
"QoS tier (Guaranteed/Burstable/Best‑effort) is derived from requests vs limits; I match tier to criticality: critical system services get Guaranteed, most apps get Burstable with requests+limits, and batch/testing jobs get Best‑effort so they're evicted first under pressure."
