# Deployments

> **Deployments** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
A Deployment declaratively manages ReplicaSets to provide rolling updates, rollbacks, scaling, and self-healing for stateless applications.

## Why you care
It's the default workload for stateless services: change the pod template (e.g. new image) and the Deployment gradually replaces old pods with new ones without downtime, with a one-command rollback.

## How rollouts work
1. Deployment creates a ReplicaSet for the current pod template.
2. On a template change, it creates a **new** ReplicaSet and scales it up while scaling the old one down (`maxSurge`, `maxUnavailable`), waiting for readiness.
3. Once complete, the old ReplicaSet is scaled to 0 (kept for rollback history via `revisionHistoryLimit`).
4. `kubectl rollout undo` switches back to a previous ReplicaSet revision.
5. `progressDeadlineSeconds` marks a stuck rollout `Failed`.

## Picture the flow
```text
Deployment (image v1) -> RS-v1 [3 pods]
   update image v2 -> RS-v2 scales up, RS-v1 scales down (surge/unavailable bounds)
   -> RS-v2 [3 pods], RS-v1 [0] (kept for rollback)
```

## A concrete example
`strategy: RollingUpdate, maxSurge: 1, maxUnavailable: 0` with readiness probes: a new pod starts and passes readiness before an old pod is terminated → zero downtime during rollout.

## Common mistakes
- `maxUnavailable > 0` without capacity margin or readiness probes (traffic to not-ready pods → 502s).
- No `preStop` drain delay (in-flight 502s during pod termination).
- Forgetting `revisionHistoryLimit` or rolling back without checking DB schema compatibility.

## What to watch (metrics)
- Rollout status/progress, available vs desired replicas, surge/unavailable counts, rollout duration, ready-probe failures.

## 30-second interview answer
"A Deployment manages ReplicaSets for declarative rolling updates and rollbacks of stateless apps: a template change creates a new ReplicaSet scaled up within `maxSurge`/`maxUnavailable` while the old scales down, gated by readiness, with old revisions retained for `rollout undo`."
