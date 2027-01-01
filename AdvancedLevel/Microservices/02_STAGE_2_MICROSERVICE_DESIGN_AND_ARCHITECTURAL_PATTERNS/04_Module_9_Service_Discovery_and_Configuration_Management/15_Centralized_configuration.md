# Centralized configuration

> **Centralized configuration** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
Centralized configuration stores settings for all services in one managed system (config server, KV store, AppConfig) instead of scattering copies across each service's repo or host.

## Why you care
With dozens of services, per-service config files become impossible to audit, update, or roll back consistently. A central store gives one place for governance, versioning, encryption, and staged rollout.

## How it works, step by step
1. Store config keyed by service, environment, and version in a central backend (etcd, Consul KV, Git, AppConfig).
2. Services fetch their config at startup (pull) or receive updates (push/watch).
3. Apply access control and audit every read/change.
4. Version and validate changes before rollout; support staged/targeted release.
5. Keep a local cache fallback so a config-store outage doesn't stop restarts.

## Picture the flow
```text
Config Store (versioned, audited, encrypted) -> pull/watch -> Services
   -> validated + cached locally (fallback if store down)
```

## A concrete example
A platform team updates a shared `checkout.timeout_ms` in AppConfig, rolls it to 5% of instances first, monitors errors, then completes the rollout — without touching a single service repo.

## Common mistakes
- Making the config store a synchronous SPOF with no local cache/fallback.
- Unrestricted write access with no audit trail.
- Storing plaintext secrets in a general config store instead of a secrets manager.

## What to watch (metrics)
- Config-fetch latency/availability, local-cache fallback rate, unauthorized-change alerts, rollout time.

## 30-second interview answer
"Centralized configuration puts all service settings in one versioned, access-controlled, audited store with staged rollout and local fallback caching. It makes governance and fleet-wide changes tractable without turning the store into a single point of failure."
