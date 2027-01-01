# Configuration servers

> **Configuration servers** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
A configuration server is a dedicated service that stores, versions, secures, and serves configuration to applications — e.g. Spring Cloud Config, Consul KV, etcd, AWS AppConfig, or a Git-backed config service.

## Why you care
A config server centralizes change control, encryption, refresh, and audit that ad-hoc env files cannot. It also enables dynamic refresh and environment/profile layering across a large fleet.

## Typical capabilities
1. **Storage backend:** Git (versioned, reviewable), KV store (etcd/Consul), or managed service.
2. **Profiles/labels:** per-app, per-environment, per-version layers.
3. **Refresh:** pull at startup, poll, or push/webhook/stream to running instances.
4. **Security:** TLS, authN/Z per app, encryption at rest (and decrypt-on-serve for secrets).
5. **Audit & rollback:** who changed what, when, and a fast path to revert.

## Picture the flow
```text
Git/KV backend -> Config Server (auth, decrypt, layer, version)
   -> apps fetch at startup + refresh on change notification
```

## A concrete example
Spring Cloud Config backs onto a Git repo; a webhook notifies services to refresh `/actuator/refresh`, pulling the new values without a restart.

## Common mistakes
- No fallback when the config server is down (services fail to boot).
- Mixing encrypted secrets into plain Git config without decryption controls.
- Unbounded refresh storms when all instances poll simultaneously (add jitter).

## What to watch (metrics)
- Config-server availability/latency, refresh success rate, cache fallback count, audit coverage.

## 30-second interview answer
"A config server centralizes versioned, secured config delivery with profiles, refresh notifications, and audit, often backed by Git or a KV store. I ensure clients cache last-known-good config and use jittered refresh so the server isn't a boot-time SPOF."
