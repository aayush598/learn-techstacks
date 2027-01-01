# Rolling Deployment — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Replace instances of the old version with the new version incrementally, one batch at a time, without maintaining a second full environment.

## Plain-English explanation (read this first)
Replace old instances with new ones a few at a time until the whole fleet runs the new version. No second full environment is needed, so it is cheaper than blue/green, but rollback means rolling back through the fleet (minutes, not seconds), and during the rollout old and new versions serve traffic side by side.

## How it works — step by step
1. Set maxSurge and maxUnavailable plus readiness gates.
2. Replace batches gradually; wait for new instances to pass probes before continuing.
3. Ensure backward and forward compatibility between mixed versions.
4. Keep PodDisruptionBudgets so voluntary disruptions preserve capacity.
5. Monitor per-version error rate and latency; pause on guardrail breach.

## Picture
```plaintext
Start: [v1][v1][v1][v1][v1]
Batch 1: [v2][v1][v1][v1][v1]  (readiness check before next batch)
Batch 2: [v2][v2][v1][v1][v1]
...
Done:  [v2][v2][v2][v2][v2]  (old ReplicaSet scaled to zero after drain)
```
```mermaid
flowchart LR
  R[Service Endpoint] --> P1[Pod v2]
  R --> P2[Pod v1]
  R --> P3[Pod v1]
  CTRL[Deployment Controller
maxSurge / maxUnavailable] -->|replace batch| P1
  CTRL -->|wait readiness + PDB| P2
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Rolling batch | A small group of instances replaced at once. |
| maxSurge | Extra instances allowed above desired count during rollout. |
| maxUnavailable | How many instances may be down at once. |
| Mixed-version compatibility | Old and new code must interoperate safely. |
| Readiness gate | New instance must pass probes before traffic arrives. |
| PodDisruptionBudget | Floor on available pods during voluntary disruption. |
| Rollback time | Proportional to fleet size (minutes for large fleets). |
| Version-skewed traffic | Different requests hitting different versions simultaneously. |
| Surge capacity | Temporary headroom used during replacement. |
| Faster alternative | Blue/green or canary when rollback speed is critical. |

## Quick comparison

| Strategy | Rolling | Blue/Green | Canary | Principal call |
|---|---|---|---|---|
| Extra capacity | Small (surge) | ~2x | Small | Rolling for cost-efficient routine releases |
| Rollback | Roll pods back (slower) | Instant routing flip | Set weight to 0% | Blue/Green/Canary for high-risk |
| Blast radius | Batch size | 100% at cutover | Configurable % | Tune maxUnavailable/surge |
| Mixed versions | Yes | No at cutover | Yes | Compatibility needed for Rolling/Canary |

## Rules you must not break
- Minimum capacity and PDB constraints maintained throughout the rollout.
- New instances pass readiness before receiving traffic; old instances drain before termination.
- Concurrent v1/v2 versions are data/API compatible.

## Numbers and limits to remember
- Kubernetes defaults maxSurge=25%, maxUnavailable=25% — for a 10-pod service that can mean 2-3 pods replaced per batch; tighten to maxUnavailable=0, maxSurge=1 for zero-downtime critical services.
- Drain timing: preStop + terminationGracePeriod must cover readiness deregistration propagation and the longest in-flight request deadline.
- Rollback time ≈ batch replacement time (minutes for large fleets) vs seconds for a routing flip — factor this into error-budget risk.

## What breaks in production (and the fix)
- **Dropped requests during termination:** Pods are killed while still in Service endpoints or with in-flight requests; users see 502/503. *Fix:* Readiness-off + preStop drain delay + terminationGracePeriod >= request deadline; verify with zero-downtime deploy tests.
- **Capacity dip / PDB violation:** Aggressive maxUnavailable removes too many replicas or co-locates them on one node during an AZ issue. *Fix:* Conservative surge/unavailable, PDBs, and spread/anti-affinity.
- **Bad rollout keeps running:** A broken image passes readiness (shallow probe) and rolls to 100% before anyone notices SLO regression. *Fix:* Deep readiness checks, progressive pause/health gates, SLO burn alerts, and automated abort.

## What to measure
- rollout_progress (updated vs ready replicas) and rollout_duration.
- in_flight_requests_dropped_on_termination and 5xx during deploy windows.
- available_capacity_vs_PDB during rollout and surge_instance_cost.
- rollback_count and time_to_rollback.

## Security and privacy in plain words
- Mixed v1/v2 instances must both enforce current security policies; a rolling update that temporarily runs an unpatched/less-secure version widens exposure, so prioritize security patches and keep WAF/network policy consistent.
- Ensure secrets/config are updated consistently across both versions and that old instances are fully terminated (no lingering access) after rollout.

## Real-world examples
1. Kubernetes' built-in Deployment controller implements rolling updates with maxSurge/maxUnavailable and ReplicaSet history for `rollout undo` — the most widely used rollout mechanism.
2. Blue/Green or Canary is typically layered on top (via Argo Rollouts/Flagger) only when a service's risk or SLO requires faster rollback or finer exposure control than plain rolling.

## Fast interview answers

### Q1. How do you guarantee zero dropped requests during a rolling deployment?

**Answer:** On SIGTERM, the pod immediately flips readiness to failing so endpoints stop sending new traffic; a preStop hook waits for deregistration to propagate and in-flight requests to drain within their deadline; then the process exits. New pods only join endpoints after deep readiness checks pass. Validate with automated deploy-load tests asserting zero 5xx.

### Q2. When do you choose Blue/Green or Canary over rolling?

**Answer:** When rollback speed and blast-radius control justify extra cost/complexity: high-risk or database-adjacent releases favor Blue/Green (instant cutover, no mixed versions); high-traffic services wanting gradual SLO-gated exposure favor Canary. Rolling is the efficient default for routine, low-risk releases.

### Q3. How do maxSurge and maxUnavailable affect a rolling update?

**Answer:** maxSurge controls how many extra instances can be created above the desired count (extra capacity/cost, faster rollout); maxUnavailable controls how many old instances can be taken down before replacements are ready (availability risk). For zero-downtime critical services, set maxUnavailable=0 with modest surge and PDBs.

## Mistakes to avoid
- Killing old instances without readiness-off and drain.
- Shallow readiness checks that let broken versions receive traffic.
- Aggressive maxUnavailable causing capacity dips or too-large batches during high-risk releases.

## 1-minute sign-off checklist
- [ ] maxSurge/maxUnavailable and PDBs sized for availability and blast radius.
- [ ] Deep readiness probes on new instances; readiness-off + drain on old.
- [ ] v1/v2 data and API compatibility via expand/contract.
- [ ] SLO health gates to pause/abort; rollback procedure tested.
- [ ] Zero dropped requests verified in deploy load tests.
