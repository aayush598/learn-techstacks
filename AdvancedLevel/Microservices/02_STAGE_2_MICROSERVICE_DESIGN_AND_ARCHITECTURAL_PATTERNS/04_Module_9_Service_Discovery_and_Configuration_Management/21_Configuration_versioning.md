# Configuration versioning

> **Configuration versioning** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
Configuration versioning gives every config change a tracked, immutable version (often in Git or a versioned KV store) so you know who changed what, can diff changes, and can roll back quickly.

## Why you care
Unversioned config edits are invisible and un-rollbackable — a single mistyped value can cause a fleet-wide outage with no easy undo. Versioning brings code-review discipline, audit, and instant recovery to config.

## How it works, step by step
1. Store config as immutable, numbered/committed versions (Git repo or versioned store with revision numbers).
2. Require PR review + schema validation + automated checks before a version becomes active.
3. Tag active version per environment and record which version each service instance is running.
4. Promote versions across environments (dev → staging → prod) by promoting the exact commit/revision.
5. Roll back by reactivating a prior version; audit who/what/when.

## Picture the flow
```text
Config PR -> review + validate -> commit v42 -> rollout (tagged per env)
   -> bad? reactivate v41 (instant rollback) + full audit trail
```

## A concrete example
A config change bumping `pool_size` to 500 is committed as rev 42 in Git; when prod DB connections spike, the team reactivates rev 41 in seconds with a full audit of the change.

## Common mistakes
- Editing config directly in a console with no review or version history.
- No version skew visibility (not knowing which instances run which config).
- Treating config versions and app versions as independent when they are actually coupled.

## What to watch (metrics)
- Config-version skew across fleet, rollback frequency/time, unreviewed-change count.

## 30-second interview answer
"I version config in Git or a revisioned store with PR review and schema validation, tag the active version per environment, and roll back by reactivating the previous revision. Versioning gives audit, safe promotion, and instant recovery."
