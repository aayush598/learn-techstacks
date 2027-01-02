# Liveness probes

> **Liveness probes** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
A liveness probe answers "is this process alive and not deadlocked?" — if it fails repeatedly, the orchestrator restarts the container to self‑heal.

## Why you care
A process can be running but stuck (deadlock, infinite loop, exhausted threads). Liveness lets the platform detect unrecoverable local states and restart the instance automatically.

## How it works, step by step
1. Orchestrator periodically performs an HTTP/TCP/exec check (e.g. GET `/live`).
2. If it fails `failureThreshold` times, the container is killed and restarted (respecting restart policy).
3. The handler should check only **local liveness** — not external dependencies.
4. Startup probe (if configured) gates liveness until boot completes so slow starts aren't killed.
5. Tune `periodSeconds`, `timeoutSeconds`, and `failureThreshold` to tolerate brief GC pauses.

## Picture the flow
```text
/live fails N times → kubelet kills container → restart (self‑heal)
   (startup probe protects slow boot; no dependency checks)
```

## A concrete example
`livenessProbe: httpGet /live, period 10s, failureThreshold 3` with a 5 s startup probe; a deadlocked worker fails /live and gets restarted within 30 s.

## Common mistakes
- Checking DB/dependency health in liveness (a DB blip restarts the entire fleet → cascade).
- Timeout too short relative to GC pauses (false restarts).
- Liveness on a path that returns 200 while the main event loop is stuck.

## What to watch (metrics)
- Liveness‑triggered restarts, crash‑loop count, false‑positive restarts during dependency incidents.

## 30-second interview answer
"A liveness probe detects a deadlocked or unrecoverable process and triggers a restart after N failures; it must check only local liveness — never dependencies — with a startup probe and tolerant thresholds to avoid cascading restarts."
