# Dynamic configuration

> **Dynamic configuration** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
Dynamic configuration changes settings in running services without restarting or redeploying them, delivered via watch/push or polling from a config store.

## Why you care
Toggling a timeout, rate limit, or feature flag should take seconds, not a full rollout. Dynamic config enables fast incident mitigation and progressive experiments — but requires safe validation and rollback to avoid fleet-wide breakage.

## How it works, step by step
1. Store config with versioning, schema validation, and access control.
2. Clients subscribe (watch/poll with jitter) to the keys they care about.
3. On change, clients receive the new value, validate/apply it atomically, and log the version.
4. Stage rollout (canary/percentage of instances) and monitor error/latency SLIs.
5. Support instant rollback to the previous version.

## Picture the flow
```text
Operator changes config -> validate + version -> staged push/watch
   -> instances apply atomically -> monitor SLIs -> complete or rollback
```

## A concrete example
During an incident, an operator lowers `downstream_timeout_ms` from 3000 to 500 via AppConfig; the change reaches all instances in 20 seconds, shedding pressure before a rollback is even needed.

## Common mistakes
- Applying unvalidated config that crashes every instance at once (no canary).
- Non-atomic updates where some settings are new and others old (inconsistent state).
- No audit or rollback path, making a bad change slow to undo.

## What to watch (metrics)
- Config propagation time, error-rate delta after changes, rollback frequency, version skew across fleet.

## 30-second interview answer
"Dynamic config pushes validated, versioned changes to running instances via watch/poll without redeploy. I stage rollouts with canaries, apply updates atomically, watch SLIs, and keep one-click rollback — because a bad dynamic change hits the whole fleet fast."
