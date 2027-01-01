# Startup probes

> **Startup probes** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
A startup probe protects slow-starting applications by disabling liveness/readiness checks until initialization finishes, giving the app time to boot before the other probes can kill it.

## Why you care
Legacy apps, JVM warm-ups, or services loading large data can take tens of seconds to start. Without a startup probe, aggressive liveness checks kill them in a crash loop before they're ever ready.

## How it works, step by step
1. On container start, only the startup probe runs (liveness and readiness are disabled).
2. Startup probe checks until it succeeds `successThreshold` times (or hits `failureThreshold` and the container is restarted).
3. Once it succeeds, liveness and readiness probes take over.
4. Set startup `failureThreshold × periodSeconds` longer than worst-case cold start (including cold image pulls/cache loads).

## Picture the flow
```text
Container boot -> startup probe (disabled L/R) -> success -> liveness + readiness begin
   (if startup fails after max attempts -> restart)
```

## A concrete example
A JVM service takes 40 s to start; a startup probe with `period 5s, failureThreshold 20` (100 s budget) lets it boot, then liveness/readiness take over at 10 s intervals.

## Common mistakes
- No startup probe for slow apps → liveness kills them repeatedly (CrashLoopBackOff).
- Startup budget shorter than true worst-case cold start (e.g. under load or cold caches).
- Making startup probe check external dependencies.

## What to watch (metrics)
- Startup duration distribution, startup-probe failures, crash loops during boot, time-to-ready.

## 30-second interview answer
"A startup probe disables liveness/readiness until a slow-starting app finishes boot, preventing premature restarts; I size its failure budget above worst-case cold start and hand off to liveness/readiness once it passes."
