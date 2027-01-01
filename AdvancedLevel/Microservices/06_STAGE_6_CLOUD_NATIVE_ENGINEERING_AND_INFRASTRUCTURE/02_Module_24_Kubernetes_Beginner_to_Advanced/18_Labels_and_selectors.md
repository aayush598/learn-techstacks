# Labels and selectors

> **Labels and selectors** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
Labels are key-value metadata tags on Kubernetes objects; selectors are queries that pick objects by those labels, wiring together Deployments, ReplicaSets, Services, and NetworkPolicies.

## Why you care
Labels are the glue of Kubernetes: Services select pods, ReplicaSets track their pods, and policies target workloads — all through label selectors.

## How they work
1. **Labels:** `app=orders`, `tier=backend`, `env=prod`, `version=v2` (keys/values ≤63 chars, optional prefix like `app.kubernetes.io/name`).
2. **Equality selectors:** `app=orders`, `env!=dev`.
3. **Set selectors:** `tier in (frontend,backend)`, `env notin (dev)`, `canary` (exists).
4. **Controllers/Services** use selectors to find pods; Deployment/Service selectors are generally **immutable**.
5. **Annotations** (contrast) store non-selecting metadata (build info, checksums, `kubectl.kubernetes.io/last-applied-configuration`).

## Picture the flow
```text
Pod labels: {app=orders, env=prod, version=v2}
   Service selector app=orders, env=prod -> matches this pod
   Deployment selector app=orders -> owns ReplicaSet -> owns this pod
```

## A concrete example
A Service with `selector: app=orders, env=prod` routes to pods of both `version=v1` and `version=v2` during a canary rollout, letting you shift traffic by scaling replicas or using a separate canary Service.

## Common mistakes
- Overlapping selectors between two Deployments (they fight over the same pods).
- Changing a Deployment/Service selector after creation (immutable → must recreate).
- Using labels for high-cardinality or sensitive values (use annotations or Secrets instead).

## What to watch (metrics)
- Selector match counts, pods unmatched by any Service, label drift, duplicate/conflicting selectors.

## 30-second interview answer
"Labels are key-value tags and selectors query them to wire Services, controllers, and policies to pods; equality and set-based selectors drive discovery, and I keep selectors stable (immutable) and non-overlapping, using annotations for non-selecting metadata."
