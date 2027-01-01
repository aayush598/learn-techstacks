# Container lifecycle

> **Container lifecycle** · Module 23 — Docker and Containerization

## The idea in plain words
A container moves through defined states — created → running → (paused) → stopped → removed — with signals and hooks controlling graceful start and shutdown.

## Why you care
Correct lifecycle handling (especially graceful termination on SIGTERM) prevents dropped requests, zombie processes, and data loss during deploys and scaling.

## States and transitions
1. **Created:** image + config prepared, not yet started.
2. **Running:** PID 1 executing; health/readiness probes active.
3. **Paused:** processes frozen (cgroup freezer).
4. **Stopped / Exited:** main process ended; exit code recorded; filesystem/writable layer remains until removed.
5. **Removed:** container and writable layer deleted (volumes persist).
6. **Restart policies:** `no`, `always`, `unless-stopped`, `on-failure[:max-retries]`.

## Graceful shutdown flow
1. Orchestrator sends `SIGTERM` to PID 1 and starts a grace period (`stopGracePeriod`/`terminationGracePeriodSeconds`).
2. App stops accepting new traffic (readiness fails / preStop hook drains).
3. App finishes in-flight work, closes connections, then exits.
4. After timeout, `SIGKILL` force-terminates.

## Picture the flow
```text
create -> start -> running -> [SIGTERM: drain + finish in-flight] -> stopped -> rm
   (grace period elapsed -> SIGKILL; restart policy may recreate)
```

## A concrete example
A Kubernetes Deployment sets `terminationGracePeriodSeconds: 30` with a `preStop` sleep of 5 s; on rollout, SIGTERM triggers graceful drain so no in-flight HTTP request is cut off.

## Common mistakes
- PID 1 shell (`sh -c`) that doesn't forward SIGTERM → app ignores graceful shutdown and gets SIGKILLed.
- Grace period shorter than actual drain time (requests reset).
- Leaving stopped containers around (disk buildup; use `docker container prune` / GC).

## What to watch (metrics)
- Exit codes, SIGKILL vs graceful exit rate, shutdown duration vs grace period, in-flight errors during deploys.

## 30-second interview answer
"A container goes created → running → stopped → removed via signals; on SIGTERM I fail readiness/drain, finish in-flight work within the grace period, and exit cleanly — ensuring PID 1 forwards signals (exec form or tini) so deploys don't cause dropped requests."
