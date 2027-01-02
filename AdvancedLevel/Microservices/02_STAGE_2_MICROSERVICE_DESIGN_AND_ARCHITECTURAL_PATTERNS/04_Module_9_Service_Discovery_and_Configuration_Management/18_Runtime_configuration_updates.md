# Runtime configuration updates

> **Runtime configuration updates** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
Runtime configuration updates is a service-discovery/configuration capability that helps distributed systems locate dependencies and manage runtime settings safely as instances and environments change.

## Why you care (senior lens)
In microservices, instances are ephemeral and config changes are frequent. Runtime configuration updates prevents stale endpoints, config drift, and outage-prone manual changes. Senior engineers treat it as a control-plane concern with strong consistency, security, and rollback rules.

## How it works, step by step
1. Define the source of truth for runtime configuration updates (registry, DNS, config store, control plane).
2. Register/publish updates with metadata (health, version, env, tenant/region).
3. Consumers discover/read config via pull, watch/subscribe, or sidecar push.
4. Validate runtime configuration updates changes (schema, policy, canary) before broad rollout.
5. Handle runtime configuration updates failure modes: stale cache, unavailable control plane, bad config, split brain.
6. Observe runtime configuration updates propagation latency, errors, and drift; roll back quickly on bad change.

## Picture the flow
```mermaid
flowchart TD
  Nb556a64b88["Source of truth"]
  Ncb8efae6eb["publish runtime configuration updates update"]
  N9c06387e8a["propagate (DNS/watch/push)"]
  N50cf1f1742["consumers refresh safely"]
  N310d202e02["health/metrics confirm"]
  Ne9dd97349d["Bad update"]
  N296ccece3e["detect"]
  N138ef07345["rollback to last known good"]
  Nb556a64b88 --> Ncb8efae6eb
  Ncb8efae6eb --> N9c06387e8a
  N9c06387e8a --> N50cf1f1742
  N50cf1f1742 --> N310d202e02
  N310d202e02 --> Ne9dd97349d
  Ne9dd97349d --> N296ccece3e
  N296ccece3e --> N138ef07345
```

## A concrete example
A rollout changed DB endpoint config. Without controlled runtime configuration updates, some pods used old endpoint and some new, causing partial outage. Using versioned config, validation, canary rollout, and automatic rollback, the platform limited blast radius and recovered quickly.

## Design decisions and trade-offs
- Freshness vs stability in runtime configuration updates: fast propagation reduces staleness but can spread bad config quickly.
- Central control vs local autonomy in runtime configuration updates: centralization improves consistency but needs HA.
- Dynamic flexibility vs debuggability in runtime configuration updates: more dynamism requires stronger observability.

## Common mistakes (and how to avoid them)
- Hardcoding values that should come from runtime configuration updates.
- No schema validation or versioning for config/discovery data.
- Ignoring cache/TTL staleness and propagation delay.
- No rollback/last-known-good strategy.
- Exposing secrets or sensitive config without access control/audit.

## Production checklist
- Source of truth defined and access-controlled.
- Validation/schema/versioning for config/discovery data.
- Rollout strategy: canary, blast-radius limit, rollback.
- Staleness/propagation metrics and alerts.
- Runbook for bad config, stale endpoints, control-plane outage.

## What to watch (metrics)
- Discovery/config lookup success, latency, and stale-answer rate.
- Propagation time from change to all consumers.
- Config validation failures and rollback count.
- Incidents caused by drift/stale endpoints/bad config.

## Senior-level interview answer
"At senior level, runtime configuration updates is about safe change propagation. I insist on a source of truth, validation, gradual rollout, observability, and instant rollback. The system must behave predictably during control-plane failures and node churn."

## Quick self-check
- What is the source of truth for this data?
- How fast does a change propagate, and how do we observe it?
- What happens on bad config or stale endpoint?
- Can we roll back to last known good in minutes?
