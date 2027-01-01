# Self-Contained Service — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** A service that owns its data, runtime, dependencies, and deploy pipeline so it can be built, tested, deployed, and scaled without coordinating with other teams.

## Plain-English explanation (read this first)
A self-contained service can be built, tested, deployed, and scaled by one team without asking another team to change code or grants. It owns its data and its pipeline. Using shared platform tools (CI templates, telemetry agents, base images) is fine; sharing a business library that forces lockstep upgrades is not.

## How it works — step by step
1. Give the service private credentials and a private schema or database.
2. Create one repo → one artifact → one deployment pipeline with contract tests.
3. Set CPU/memory limits and per-service connection pools.
4. Publish versioned APIs/events with consumer-driven contract tests.
5. Audit cross-service DB grants and cross-repo release dependencies regularly.

## Picture
```plaintext
Self-contained service boundary:
[Repo + CI/CD] [Runtime/Container] [Private DB] [Own SLO + Dashboards]
        |              |                |               |
        +---- published API / domain events only ----+
Excluded: shared writable DB, shared business libs, central release train
```
```mermaid
flowchart TB
  subgraph Team Ownership
    CI[Repo + CI/CD] --> RT[Runtime Instances]
    RT --> DB[(Private DB)]
    RT --> OBS[Own Metrics/Logs/Alerts]
  end
  RT -->|published contract| EXT[Consumers]
  EXT -->|commands/events| RT
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Private data | Only the owning service has write access. |
| Independent deploy | Release without coordinating with other teams. |
| Golden path | Approved platform templates teams opt into. |
| Consumer-driven contract | A test written by consumers that the provider must pass. |
| Lockstep upgrade | Forcing many teams to upgrade at the same time. |
| Runtime isolation | CPU/memory/pool limits that bound blast radius. |
| CODEOWNERS | File rules that enforce who can approve changes. |
| Blast radius | The part of the system a failure can affect. |

## Quick comparison

| Shared thing | Self-contained choice | Cost of sharing | Principal call |
|---|---|---|---|
| Database | Private schema/instance | Schema locks, cross-team incidents | Never share writable state |
| Business library | Duplicate small code or share via versioned API | Lockstep upgrades, coupling | Share platform code, not domain code |
| CI/CD pipeline | Own pipeline from templates | Release train bottleneck | Template yes, central gate that blocks teams no |
| Runtime cluster | Shared cluster + quotas | Noisy-neighbor risk | Accept with resource isolation |

## Rules you must not break
- No other service holds credentials to write this service's datastore.
- A change to this service can be deployed and rolled back without a coordinated release of any other service.
- On-call engineers can diagnose user-visible failures using this service's own telemetry plus trace correlation.

## Numbers and limits to remember
- Independence metric: deployment frequency per service and % of deploys requiring zero cross-team coordination (target >95%).
- Blast-radius metric: number of other services impacted by a single service's bad deploy (target 0 for private-data violations).
- On-call autonomy: mean time to identify owning team and root cause from dashboards alone — target <10 minutes.

## What breaks in production (and the fix)
- **Shared database 'temporarily':** Two teams share a DB to ship faster; a column rename breaks the other service and releases become coupled forever. *Fix:* Grant per-service DB users, reject cross-schema grants in CI, and extract data ownership before adding features.
- **Shared domain library:** A 'common-utils' package accumulates validation rules; every change forces all services to upgrade and test in lockstep. *Fix:* Keep shared libraries to technical primitives (logging, telemetry, HTTP clients); duplicate domain logic or publish it as a service.
- **Centralized release management:** A change board or weekly release train governs all services, killing independent deployability. *Fix:* Replace gatekeeping with automated guardrails: contract tests, canary gates, error-budget policy.

## What to measure
- deployment_frequency, lead_time_for_changes, and change_failure_rate per service (DORA metrics at service granularity).
- cross_team_coordination_events (PRs/releases blocked on another team's deploy).
- datastore_access_violations (audit of DB roles/grants).
- per-service SLO burn and on-call MTTR — verifies diagnostic self-containment.

## Security and privacy in plain words
- Per-service workload identity and per-service datastore credentials make least privilege enforceable and limit lateral movement if one service is compromised.
- Secrets and keys are scoped to the service (dynamic credentials, short-lived tokens), never shared in a common config repo.

## Real-world examples
1. Amazon's service ownership model treats each service as a fully owned product with its own data, deployment, and on-call — the organizational origin of the 'you build it, you run it' principle.
2. Netflix's microservice platform standardized infrastructure (base images, observability, chaos tooling) while leaving business logic, data, and release cadence entirely with each service team.

## Fast interview answers

### Q1. Does self-contained mean every service must have its own database server?

**Answer:** No — it means private, exclusive ownership of its data, not necessarily a separate physical server. Separate schemas/databases with service-only credentials on shared managed infrastructure (or multi-tenant DB instances with per-service isolation) can satisfy autonomy if credentials, migrations, and capacity are independent. What breaks self-containment is shared writable tables or another team controlling your schema.

### Q2. How do you balance standardization with service autonomy?

**Answer:** Standardize the *platform* and automate it: golden CI templates, base images, telemetry SDKs, policy-as-code admission checks, and self-service provisioning. Never standardize domain models or force lockstep business-library upgrades. The platform team's product is a paved road with guardrails, not a gatekeeper.

### Q3. What is the fastest way to audit whether our services are actually self-contained?

**Answer:** Run three checks: (1) enumerate DB grants and look for any cross-service writable access, (2) measure the percentage of deploys that required a PR, config change, or release in another repo, (3) during a game day, ask an on-call engineer to diagnose and roll back a synthetic failure without contacting any other team. The gaps are your coupling backlog.

## Mistakes to avoid
- A shared 'common' database treated as an integration bus.
- A central platform team that owns production deployments of business services.
- Service boundaries drawn tighter than team boundaries, so one team owns 15 'self-contained' services and cannot maintain them.

## 1-minute sign-off checklist
- [ ] Private datastore with service-only credentials; no cross-service writes.
- [ ] Own repo, CI/CD pipeline, and independent rollback path.
- [ ] Shared libraries limited to technical primitives, not business rules.
- [ ] Per-service workload identity, secrets, and SLO/dashboards.
- [ ] On-call autonomy verified in a game day.
