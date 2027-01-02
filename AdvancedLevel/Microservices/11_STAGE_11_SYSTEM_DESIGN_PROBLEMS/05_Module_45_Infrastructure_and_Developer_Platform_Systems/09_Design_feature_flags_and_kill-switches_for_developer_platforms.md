# Design feature flags and kill-switches for developer platforms

> **Design feature flags and kill-switches for developer platforms** · Module 45 — Infrastructure and Developer Platform Systems

## The idea in plain words
Design feature flags and kill-switches for developer platforms is a platform-system design problem: you are building internal infrastructure that other engineers depend on. The goal is not just "make it work" but make it safe, self-serve, observable, cost-aware, and scalable across teams and regions.

## Why you care (senior/principal lens)
Platform failures multiply: one bad control-plane decision can break hundreds of services. Senior engineers design for multi-tenancy, blast-radius isolation, safe rollouts, strong defaults, and clear ownership. Principal engineers also think about org adoption, migration path, and long-term operability (design feature flags and kill-switches for developer platforms context).

## Requirements to clarify first
- Functional: what users/teams need to do via this platform, APIs/CLI/UI, workflows, and integration points (design feature flags and kill-switches for developer platforms context).
- Scale: number of teams/services/regions/requests, peak load, config change rate, data size (design feature flags and kill-switches for developer platforms context).
- Reliability: SLOs, availability target, failure domains, RTO/RPO, degraded mode (design feature flags and kill-switches for developer platforms context).
- Security: authn/authz, tenancy isolation, secrets, audit logs, compliance.
- Change management: rollout, rollback, versioning, backward compatibility, migration (design feature flags and kill-switches for developer platforms context).

## Core design (step by step)
1. **Control plane vs data plane:** separate decision/config management (control plane) from request execution (data plane). Control plane must be highly available but should not be on every data-path request when cached (design feature flags and kill-switches for developer platforms context).
2. **Source of truth:** store desired state in a strongly consistent, audited store; generate derived config/materialized views for fast reads (design feature flags and kill-switches for developer platforms context).
3. **API/model:** define clear resources, idempotent APIs, schema versioning, and validation/admission rules (design feature flags and kill-switches for developer platforms context).
4. **Propagation:** use pull/watch/push with versioned config, canary rollout, and automatic rollback on health degradation (design feature flags and kill-switches for developer platforms context).
5. **Multi-tenancy & isolation:** per-tenant quotas, rate limits, namespaces, RBAC, and noisy-neighbor controls (design feature flags and kill-switches for developer platforms context).
6. **Observability:** metrics/logs/traces for both control plane and data plane; audit trail for every change (design feature flags and kill-switches for developer platforms context).
7. **Failure handling:** cache last-known-good config, safe defaults, circuit breakers, and regional failover (design feature flags and kill-switches for developer platforms context).

## Architecture sketch
```mermaid
flowchart TD
  N3f66f11a3b["Developers/CI"]
  Ne328a835d1["Platform API/UI/CLI"]
  N6666cd76f9["/"]
  N5e0dc1a02b["Control Plane (authz, validation, policy, workflow)"]
  N209c60864b["Source of Truth (versioned config/state + audit)"]
  Na8510f6863["+-----------+-----------+"]
  Nfec6ec3b16["/ /"]
  Nbbc28e0e2c["Config distributor Data Plane fleet (regional)"]
  N47aaefa968["(watch/push/pull) gateways/agents/runtimes"]
  Na881b3b3d3["canary/rollback serve traffic using last-known-good"]
  N8406e4c794["metrics/alerts &lt;-------- health/signals/SLOs"]
  N3f66f11a3b --> Ne328a835d1
  Ne328a835d1 --> N6666cd76f9
  N6666cd76f9 --> N5e0dc1a02b
  N5e0dc1a02b --> N6666cd76f9
  N6666cd76f9 --> N209c60864b
  N209c60864b --> N6666cd76f9
  N6666cd76f9 --> Na8510f6863
  Na8510f6863 --> Nfec6ec3b16
  Nfec6ec3b16 --> Nbbc28e0e2c
  Nbbc28e0e2c --> N47aaefa968
  N47aaefa968 --> Nfec6ec3b16
  Nfec6ec3b16 --> Na881b3b3d3
  Na881b3b3d3 --> Nfec6ec3b16
  Nfec6ec3b16 --> N8406e4c794
```

## Key design decisions and trade-offs
- Consistency vs availability in design feature flags and kill-switches for developer platforms: control-plane writes need correctness; data plane may use cached last-known-good.
- Global vs regional control in design feature flags and kill-switches for developer platforms: global gives unified policy; regional gives blast-radius isolation and low latency.
- Flexibility vs guardrails in design feature flags and kill-switches for developer platforms: platforms must be self-serve but prevent unsafe configs.
- Push vs pull in design feature flags and kill-switches for developer platforms: push is fast; pull is simpler/resilient; hybrid often best.
- Build vs buy for design feature flags and kill-switches for developer platforms: managed services speed delivery; custom gives control/cost optimization at scale.

## Failure modes and mitigations
- Bad config rollout: schema validation, dry-run, canary, health-gated promotion, auto-rollback (design feature flags and kill-switches for developer platforms context).
- Control-plane outage: data plane continues with cached config; control plane HA/multi-AZ (design feature flags and kill-switches for developer platforms context).
- Region outage: regional isolation, failover runbooks, global DNS/traffic manager (design feature flags and kill-switches for developer platforms context).
- Noisy tenant: quotas, rate limits, fair scheduling, per-tenant dashboards.
- Secret/cert expiry: automated rotation, expiry alerts, overlap window.
- Stale propagation: versioned config, convergence metrics, forced refresh.

## Security and governance
- RBAC/ABAC for humans and services; least privilege.
- mTLS/service identity for internal components.
- Signed artifacts/config, audit logs, immutable change history.
- Policy-as-code admission (OPA/Kyverno/custom validators).
- Secrets in vault/KMS; never in plain config or images.

## What to watch (metrics / SLOs)
- Control-plane API success/latency, config apply latency, convergence time.
- Data-plane request success/latency p95/p99, error budget burn.
- Rollout success/rollback rate, bad-config rejection count.
- Per-tenant quota usage, throttles, noisy-neighbor signals.
- Cert/secret expiry, drift detections, audit event completeness.

## 30-second interview answer
"I'd design design feature flags and kill-switches for developer platforms with a clear control-plane/data-plane split: versioned desired state in an audited source of truth, validated and canary-rolled to regional data-plane agents that keep last-known-good config. I'd enforce tenancy, quotas, and RBAC, and make rollout safety first-class with health-gated promotion and auto-rollback. The senior/principal lens is blast-radius isolation, safe self-service, and operability under failure."

## Senior-level follow-ups to expect
- How do you do safe global rollout? (canary by region/tenant, automatic rollback) (design feature flags and kill-switches for developer platforms context)
- What if control plane is down? (data plane uses cached config)
- How do you prevent noisy neighbors? (quotas, rate limits, isolation)
- How do you handle schema evolution? (versioned APIs, compatibility windows)
- How do you prove compliance? (audit logs, policy-as-code, signed changes)
