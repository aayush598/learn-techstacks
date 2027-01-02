# Why service discovery is needed

> **Why service discovery is needed** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
Why service discovery is needed is a service-discovery/configuration capability that helps distributed systems locate dependencies and manage runtime settings safely as instances and environments change.

## Why you care (senior lens)
In microservices, instances are ephemeral and config changes are frequent. Why service discovery is needed prevents stale endpoints, config drift, and outage-prone manual changes. Senior engineers treat it as a control-plane concern with strong consistency, security, and rollback rules.

## How it works, step by step
1. Define the source of truth for why service discovery is needed (registry, DNS, config store, control plane).
2. Register/publish updates with metadata (health, version, env, tenant/region).
3. Consumers discover/read config via pull, watch/subscribe, or sidecar push.
4. Validate why service discovery is needed changes (schema, policy, canary) before broad rollout.
5. Handle why service discovery is needed failure modes: stale cache, unavailable control plane, bad config, split brain.
6. Observe why service discovery is needed propagation latency, errors, and drift; roll back quickly on bad change.

## Picture the flow
```mermaid
flowchart TD
  Nb556a64b88["Source of truth"]
  N96871c40e2["publish why service discovery is needed update"]
  N9c06387e8a["propagate (DNS/watch/push)"]
  N50cf1f1742["consumers refresh safely"]
  N310d202e02["health/metrics confirm"]
  Ne9dd97349d["Bad update"]
  N296ccece3e["detect"]
  N138ef07345["rollback to last known good"]
  Nb556a64b88 --> N96871c40e2
  N96871c40e2 --> N9c06387e8a
  N9c06387e8a --> N50cf1f1742
  N50cf1f1742 --> N310d202e02
  N310d202e02 --> Ne9dd97349d
  Ne9dd97349d --> N296ccece3e
  N296ccece3e --> N138ef07345
```

## A concrete example
A rollout changed DB endpoint config. Without controlled why service discovery is needed, some pods used old endpoint and some new, causing partial outage. Using versioned config, validation, canary rollout, and automatic rollback, the platform limited blast radius and recovered quickly.

## Design decisions and trade-offs
- Freshness vs stability in why service discovery is needed: fast propagation reduces staleness but can spread bad config quickly.
- Central control vs local autonomy in why service discovery is needed: centralization improves consistency but needs HA.
- Dynamic flexibility vs debuggability in why service discovery is needed: more dynamism requires stronger observability.

## Common mistakes (and how to avoid them)
- Hardcoding values that should come from why service discovery is needed.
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
"At senior level, why service discovery is needed is about safe change propagation. I insist on a source of truth, validation, gradual rollout, observability, and instant rollback. The system must behave predictably during control-plane failures and node churn."

## Quick self-check
- What is the source of truth for this data?
- How fast does a change propagate, and how do we observe it?
- What happens on bad config or stale endpoint?
- Can we roll back to last known good in minutes?
