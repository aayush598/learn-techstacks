# ReplicaSets

> **ReplicaSets** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
A ReplicaSet's single job is to ensure a specified number of identical Pod replicas matching a label selector are running at all times, replacing any that die.

## Why you care
It provides self-healing and horizontal scaling of identical pods. You rarely create ReplicaSets directly — Deployments own them to add rollouts and rollbacks.

## How it works
1. Declare `replicas: N` and a `selector` matching Pod labels.
2. The ReplicaSet controller counts matching pods and creates/deletes to reach N.
3. Pod template changes do **not** trigger rollouts (that's Deployment's job); scaling `replicas` does.
4. Ownership via `ownerReferences`: deleting a Deployment garbage-collects its ReplicaSets and pods.

## Picture the flow
```text
Deployment -> ReplicaSet (replicas: 3, selector: app=web) -> 3 identical Pods
   pod dies -> controller sees 2 -> creates 1 -> back to 3
```

## A concrete example
A ReplicaSet with `replicas: 3` and `selector app=web` ensures 3 `web` pods; `kubectl scale deployment web --replicas=6` updates the ReplicaSet to create 3 more.

## Common mistakes
- Editing a ReplicaSet directly when it's owned by a Deployment (the Deployment reconciles it back).
- Changing the `selector` on an existing ReplicaSet (immutable; create a new one).
- Confusing ReplicaSet (keep N identical pods) with Deployment (rollout/rollback orchestration).

## What to watch (metrics)
- Ready vs desired replicas, missing pods, pods created/deleted per minute, selector match count.

## 30-second interview answer
"A ReplicaSet ensures N identical pods matching a label selector are running, replacing failures; it's usually managed by a Deployment which adds rolling updates and rollbacks. Its selector is immutable and I never edit it directly under a Deployment."
