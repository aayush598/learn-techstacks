# Immutable configuration

> **Immutable configuration** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
Immutable configuration means config (and often the whole deploy artifact) is never edited in place — a change produces a new version/image that replaces the old one rather than mutating running state.

## Why you care
In-place edits cause configuration drift, make rollbacks unreliable, and are hard to audit or reproduce. Immutability gives deterministic, repeatable deploys: the same image + config version behaves identically everywhere.

## How it works, step by step
1. Bake or declare config as part of a versioned, immutable artifact (container image + bound config revision / GitOps manifest).
2. To change anything, produce a **new** version — never SSH in or patch a live file.
3. Deploy by replacing instances (rolling/canary) with the new artifact, keeping the old for instant rollback.
4. Record image digest + config version together as the deployed unit.
5. Reconcile any out-of-band change back to the declared state (drift remediation).

## Picture the flow
```text
Change -> build new immutable artifact (image@sha + config v43) -> roll out
   -> replace instances (not edit in place) -> roll back = redeploy prior artifact
```

## A concrete example
A Kubernetes Deployment references a ConfigMap revision and image digest in Git; changing a setting is a Git commit that produces a new rollout, and rollback is `kubectl rollout undo` — no live file edits.

## Common mistakes
- ConfigMap mounted and edited in place while pods hot-reload inconsistently (version skew).
- Mixing external dynamic flags with immutable config without clear ownership/boundaries.
- Allowing emergency SSH edits that break reproducibility.

## What to watch (metrics)
- In-place edit count, deployed image/config digest consistency, drift incidents, rollback success rate.

## 30-second interview answer
"Immutable config replaces artifacts rather than editing live settings, so every deploy is reproducible and rollback is redeploying the prior version. I bind config version to image digest, deploy via GitOps, and reconcile any drift — keeping truly dynamic toggles in flags/config service."
