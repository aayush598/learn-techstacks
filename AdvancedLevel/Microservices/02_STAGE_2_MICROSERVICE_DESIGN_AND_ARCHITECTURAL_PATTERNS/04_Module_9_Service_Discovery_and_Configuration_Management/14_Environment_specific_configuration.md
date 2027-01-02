# Environment specific configuration

> **Environment specific configuration** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
Environment specific configuration is a service-discovery/configuration capability that helps distributed systems locate dependencies and manage runtime settings safely as instances and environments change.

## Why you care (senior lens)
In microservices, instances are ephemeral and config changes are frequent. Environment specific configuration prevents stale endpoints, config drift, and outage-prone manual changes. Senior engineers treat it as a control-plane concern with strong consistency, security, and rollback rules.

## How it works, step by step
1. Define the source of truth for environment specific configuration (registry, DNS, config store, control plane).
2. Register/publish updates with metadata (health, version, env, tenant/region).
3. Consumers discover/read config via pull, watch/subscribe, or sidecar push.
4. Validate environment specific configuration changes (schema, policy, canary) before broad rollout.
5. Handle environment specific configuration failure modes: stale cache, unavailable control plane, bad config, split brain.
6. Observe environment specific configuration propagation latency, errors, and drift; roll back quickly on bad change.

## Picture the flow
```mermaid
flowchart TD
  Nb556a64b88["Source of truth"]
  N6e5c63d57b["publish environment specific configuration update"]
  N9c06387e8a["propagate (DNS/watch/push)"]
  N50cf1f1742["consumers refresh safely"]
  N310d202e02["health/metrics confirm"]
  Ne9dd97349d["Bad update"]
  N296ccece3e["detect"]
  N138ef07345["rollback to last known good"]
  Nb556a64b88 --> N6e5c63d57b
  N6e5c63d57b --> N9c06387e8a
  N9c06387e8a --> N50cf1f1742
  N50cf1f1742 --> N310d202e02
  N310d202e02 --> Ne9dd97349d
  Ne9dd97349d --> N296ccece3e
  N296ccece3e --> N138ef07345
```

## A concrete example
A rollout changed DB endpoint config. Without controlled environment specific configuration, some pods used old endpoint and some new, causing partial outage. Using versioned config, validation, canary rollout, and automatic rollback, the platform limited blast radius and recovered quickly.

## Design decisions and trade-offs
- Freshness vs stability in environment specific configuration: fast propagation reduces staleness but can spread bad config quickly.
- Central control vs local autonomy in environment specific configuration: centralization improves consistency but needs HA.
- Dynamic flexibility vs debuggability in environment specific configuration: more dynamism requires stronger observability.

## Common mistakes (and how to avoid them)
- Hardcoding values that should come from environment specific configuration.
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
"At senior level, environment specific configuration is about safe change propagation. I insist on a source of truth, validation, gradual rollout, observability, and instant rollback. The system must behave predictably during control-plane failures and node churn."

## Quick self-check
- What is the source of truth for this data?
- How fast does a change propagate, and how do we observe it?
- What happens on bad config or stale endpoint?
- Can we roll back to last known good in minutes?
