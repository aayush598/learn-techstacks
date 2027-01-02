# Rolling updates

> **Deployment** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
A Rolling Update is the default strategy of a Deployment that gradually replaces old pods with new ones — scaling up the new ReplicaSet while scaling down the old one — ensuring zero‑downtime deployments.

## Why you care
It lets you safely introduce new container images, config changes, or resource specifications without taking the service offline, and provides an automatic rollback if something goes wrong.

## How it works
1. On a pod template change (image, env, resources), the Deployment creates a new ReplicaSet (RS-v2) and scales it up.
2. The old ReplicaSet (RS-v1) scales down respecting `maxUnavailable` and `maxSurge` and waiting for readiness probes.
3. Once RS-v2 has `availableReplicas = replicas`, RS-v1 is scaled to 0 (retained in revision history).
4. `progressDeadlineSeconds` marks the rollout `Failed` if it doesn't complete within that window.
5. `kubectl rollout undo` reverts to the previous ReplicaSet revision.

## Picture the flow
```text
Deployment image v1 -> RS-v1 [3 pods] 
   update image v2 -> RS-v2 scales up (maxSurge), RS-v1 scales down (maxUnavailable, readiness)
   -> RS-v2 [3 pods], RS-v1 [0] (kept for rollback)
```

## A concrete example
`strategy: RollingUpdate, maxSurge: 1, maxUnavailable: 0` with readiness probes: a new pod starts and passes readiness before an old pod is terminated → zero downtime during rollout.

## Common mistakes
- `maxUnavailable > 0` without enough headroom or readiness probes (traffic sent to not‑ready pods → 502s).
- No `preStop` drain delay (in‑flight 502s during pod termination).
- Forgetting `revisionHistoryLimit` or rolling back without checking DB schema compatibility.

## What to watch (metrics)
- Rollout status/progress, available vs desired replicas, surge/unavailable counts, rollout duration, ready‑probe failures.

## 30-second interview answer
"A Deployment rolls out new versions by creating a new ReplicaSet scaled up within `maxSurge`/`maxUnavailable` while the old scales down, gated by readiness, with old revisions retained for `rollout undo`."
