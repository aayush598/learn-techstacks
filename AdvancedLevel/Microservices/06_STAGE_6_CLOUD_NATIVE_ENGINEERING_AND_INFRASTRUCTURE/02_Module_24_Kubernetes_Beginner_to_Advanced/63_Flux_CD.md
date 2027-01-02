# Flux CD

> **Cluster management** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
Flux CD is a Kubernetes native continuous delivery tool that uses Git as the source of truth to declaratively reconcile the cluster state, supporting components, Kustomize, Helm, and automated sync with pruning and self‑heal — originally created by the Weaveworks team.

## Why you care
It offers a lightweight, controller‑less approach (operators run as plain Kubernetes manifests) that scales well for large fleets and can be deployed as a single manifest; it also supports multi‑cluster and Git‑Ops workflows without a separate server component.

## Core concepts
1. **GitRepository:** points to a Git repo (or Helm repo) containing manifests.
2. **Kustomization:** builds kustomize overlays from the repo.
3. **HelmRelease:** runs Helm templates and releases.
4. **Source:** can be Git, Helm, OCI, or S3 buckets.
5. **Automation:** `flux reconcile` or operator‑reconciles resources to match Git; `flux suspend` pauses.

## Picture the flow
```text
Git repo → Flux kustomization → applied to cluster → Flux watches → auto‑sync on change
```

## A concrete example
A Flux Kustomization watches `gitops/repo//prod`; when a developer pushes a new `Deployment` manifest, Flux automatically applies it to the cluster; `flux suspend` can pause updates during maintenance.

## Common mistakes
- Not setting `interval` for reconciliation (default 5 min; too frequent wastes API server QPS).
- Leaving `prune: false` → orphaned resources accumulate.
- Confusing Flux with Argo CD — Flux is more "set‑and‑forget" with fewer UI features.

## What to watch (metrics)
- Reconciliation interval, sync success/failure, resource drift, API server QPS impact, prune coverage.

## 30-second interview answer
"Flux CD is a Git‑native continuous delivery tool that reconciles cluster state from manifests; it’s lightweight (manifests‑only), supports Helm/Kustomize, and can be paused with `flux suspend`; I use it for simpler clusters or as a complement to Argo CD for multi‑repo setups."
