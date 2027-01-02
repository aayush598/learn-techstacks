# GitOps

> **Cluster management** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
GitOps is a paradigm where the desired state of the entire cluster is declared in a Git repository, and a controller continuously reconciles the actual cluster state to match the declared state — so the Git repo becomes the single source of truth for all Kubernetes resources.

## Why you care
It gives you declarative version control, audit history, pull‑request‑driven changes, and automated sync — eliminating manual `kubectl edit` drift and providing a clear change pipeline.

## Core workflow
1. **Git repo** holds manifests (Deployments, Services, etc.) and optional Helm charts or Kustomize overlays.
2. **Developer** creates a pull request (PR) to change the manifests.
3. **CI/CD pipeline** (optional) runs tests, lint, and builds.
4. **GitOps controller** (Argo CD, Flux, etc.) watches the Git repo and the live cluster; if diverges, it auto‑reconciles to match the Git state.
5. **PR merge** → controller applies the changes to the cluster.

## Picture the flow
```text
Git repo (manifests) → GitOps controller → live cluster state
   divergence detected → auto‑reconcile → cluster ←→ Git
```

## A concrete example
Argo CD watches a Git repo; when a PR updates a Deployment image, Argo CD syncs the new image to the cluster and shows a preview diff before applying.

## Common mistakes
- Allowing direct edits to live objects (bypasses GitOps history and drift).
- No CI validation before PR merge (broken manifests enter cluster).
- Over‑reliance on auto‑sync without manual review for critical changes.

## What to watch (metrics)
- Sync success/failure rate, time to sync after PR merge, drift detection time, PR cycle time, rollback frequency.

## 30-second interview answer
"GitOps declares cluster state in Git; a controller continuously reconciles the live cluster to match, so Git is the source of truth. I use PR‑driven changes, optional CI validation, and a GitOps controller (Argo CD/Flux) with automatic sync and drift detection."
