# Argo CD

> **Cluster management** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
Argo CD is a declarative, Git‑continuous delivery tool for Kubernetes that monitors a Git repository, compares the live cluster state, and automatically syncs or presents a diff for any changes — enabling progressive delivery, rollback, and application lifecycle management.

## Why you care
It removes the manual step of applying manifests with `kubectl apply`; instead, Git is the single source of truth, and Argo CD ensures the cluster always reflects the desired state, with built‑in UI, CLI, and API for app management.

## Key concepts
1. **Application:** a set of Kubernetes manifests (or Kustomize/Helm) under a path in Git, tracked by Argo CD.
2. **Sync status:** `Synced`, `Drifted`, `Missing`, `Error`; the controller continuously watches the cluster and Git.
3. **Sync options:** `Automated` (auto‑apply on Git change), `Manual` (review diff then apply), `Prune` (remove resources no longer in Git), `Self‑heal` (re‑apply if deleted outside Git).
4. **Health check:** customizable checks (kubectl commands, HTTP, etc.) reported per application.
5. **Multi‑cluster:** a single Argo CD server can manage multiple clusters via cluster‑generators or separate connections.

## Picture the flow
```text
Git repo (manifests) → Argo CD server → watches live cluster → diff → sync → cluster state matches Git
```

## A concrete example
A team adds a new `replica: 5` to a Deployment in the Git repo; Argo CD shows a "New App Revision" in the UI, the diff highlights the change, and clicking "Sync" applies the update; if the change breaks health, the rollout can be paused or rolled back.

## Common mistakes
- Running Argo CD in `Automated` mode without `prune: true` and `selfHeal: true` can leave orphaned resources.
- Not setting `allowRecurseIntoResources` appropriately, leading to missed nested resources.
- Giving too broad RBAC (cluster‑wide admin) to the Argo CD service account.

## What to watch (metrics)
- Sync success/failure rate, time to sync, drift detection latency, UI/CLI response, RBAC permission errors.

## 30-second interview answer
"Argo CD keeps the cluster state in sync with a Git repo, offering automated or manual sync, health checks, pruning, and self‑healing; I configure automated sync with pruning for clean clusters and use the UI for progressive delivery and rollback."
