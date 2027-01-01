# Runtime configuration updates

> **Runtime configuration updates** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
Runtime configuration updates apply new settings to a live process without a restart — through hot reload, atomic config swapping, or reactive watchers that rebuild clients/pools with new parameters.

## Why you care
Restarting services to change a timeout or toggle costs availability and slows incident response. Doing it safely at runtime requires thread-safe, atomic application of new config so requests never see half-updated state.

## How it works, step by step
1. Client subscribes to config changes (watch/poll/webhook).
2. New config is parsed and validated *before* it is applied — invalid updates are rejected.
3. An atomic swap (immutable config object reference / mutex) publishes the new version to all worker threads.
4. Dependent resources (connection pools, rate limiters, log levels) are rebuilt or updated gracefully.
5. The applied version is logged and exposed for introspection/rollback.

## Picture the flow
```text
Config change -> validate -> build new immutable config -> atomic swap
   -> workers see consistent new settings -> old resources drained
```

## A concrete example
A running service receives a new `max_connections=200`; it builds a new pool, swaps the config atomically, and drains the old pool without dropping in-flight requests.

## Common mistakes
- Mutating a shared config map in place (data races, inconsistent reads across threads).
- Applying config without pre-validation (a bad value poisons the running process).
- Leaking old resources (pools, timers) on every reload.

## What to watch (metrics)
- Reload success/failure rate, version skew, resource leaks after reload, error/latency delta on update.

## 30-second interview answer
"Runtime updates validate new config, build an immutable version, and publish it via an atomic swap so workers never see partial state, then gracefully rebuild dependent resources. I always pre-validate and track the active version for rollback."
