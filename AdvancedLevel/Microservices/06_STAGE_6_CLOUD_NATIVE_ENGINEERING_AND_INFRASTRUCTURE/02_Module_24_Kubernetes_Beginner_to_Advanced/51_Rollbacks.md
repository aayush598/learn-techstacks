# Rollbacks

> **Deployment** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
A Rollback reverts a Deployment to a previous ReplicaSet revision — restoring the prior pod template and scaling it up while scaling the current one down, useful when a new version introduces bugs or regressions.

## Why you care
It provides an instant safety net for faulty deployments without needing to manually edit manifests or redeploy from scratch.

## How it works
1. Every rollout creates a new revision (numbered) stored in the Deployment's history (`revisionHistoryLimit`, default 10).
2. `kubectl rollout history deployment/<name>` lists revisions.
3. `kubectl rollout undo deployment/<name>` sets the `revision` annotation to the prior version and triggers a new rollout.
4. The old ReplicaSet is scaled back up, the current one scales down; the new revision is appended to history.
5. You can specify `kubectl rollout undo deployment/<name> --to-revision=<n>` to jump to a specific earlier revision.

## Picture the flow
```text
Rollout v1 -> v2 (bad) -> rollback -> v2 reverted to v1 -> new revision v3 (v1's template) -> history: v1, v2, v3
```

## A concrete example
After deploying image v2 causes 502 errors, `kubectl rollout undo deployment/api` reverts to image v1; traffic quickly returns to v1 pods, and a new revision v3 (based on v1) is recorded.

## Common mistakes
- `revisionHistoryLimit` too low (rollout history truncated, undo unavailable).
- Rolling back without verifying the prior version's compatibility (DB schema, feature flags).
- Not monitoring post‑rollback metrics to confirm the issue is resolved.

## What to watch (metrics)
- Rollout history count, time to revert, post‑rollback error rate, revision skew across nodes.

## 30-second interview answer
"A Rollback reverts a Deployment to a previous ReplicaSet revision via `kubectl rollout undo`, restoring the prior template and appending a new revision to history; I keep `revisionHistoryLimit` adequate and verify metrics after reverting."
