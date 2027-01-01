# Service per Team — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Align service ownership with stable, long-lived teams so one team can own a service's domain, code, data, SLO, and on-call end to end.

## Plain-English explanation (read this first)
One stable team owns a service end to end: domain, code, database, SLO, and on-call pager. When two teams share ownership, incidents get bounced around and no one fixes the root cause. A team can own several small services in its domain — the real rule is 'one owner per service', not 'one service per team'.

## How it works — step by step
1. Assign exactly one owning team and on-call rotation in a service catalog.
2. Keep team size around 5-9 engineers who can operate the whole domain.
3. Form teams around stable value streams, not temporary projects.
4. Make inter-team interactions versioned contracts with SLAs and deprecation windows.
5. Require an owner before any new service reaches production.

## Picture
```plaintext
Org-aligned ownership:
  Team Checkout   -> [Checkout API] [Checkout Worker] [Checkout DB]
  Team Catalog    -> [Catalog API]  [Index Builder]   [Catalog DB]
  Team Payments   -> [Payments API] [Settlement Job]  [Payments DB]
No shared ownership; contracts between teams versioned & tested
```
```mermaid
flowchart LR
  subgraph T1[Team Checkout]
    S1[Checkout Service]
    W1[Checkout Worker]
    D1[(Checkout DB)]
  end
  subgraph T2[Team Payments]
    S2[Payments Service]
    D2[(Payments DB)]
  end
  S1 -->|idempotent command| S2
  S2 -->|PaymentAuthorized| S1
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Single owner | One accountable team per service; no shared pager. |
| On-call rotation | The scheduled engineers who respond to pages. |
| Two-pizza team | A team small enough to share context and ownership. |
| Inverse Conway Maneuver | Design team boundaries to match desired architecture. |
| Value stream | A long-lived flow of customer value owned by one team. |
| Orphaned service | A service nobody owns after a project ends. |
| Service catalog | The source of truth for owners, SLOs, and dependencies. |
| SLA | An external promise about service availability/behavior. |

## Quick comparison

| Model | Service per Team | Functional/Component Teams | Principal call |
|---|---|---|---|
| Ownership | End-to-end domain + on-call | Handoffs between layers | Service per team wins for accountability |
| Delivery | Independent, fast | Release train synchronization | Measure lead time to prove |
| Cost | Some duplication across teams | Reuse via shared components | Prefer duplication over coupling |
| Failure | Blast radius bounded to team's domain | Cross-team incident paging | Clear pager = faster MTTR |

## Rules you must not break
- Every production service maps to exactly one owning team and one on-call rotation.
- No team can deploy to or alter another team's production service/data without its consent.
- Team boundaries follow business domains, not technical specialties (no 'the database team owns all schemas').

## Numbers and limits to remember
- Team size: 5-9 engineers; services per team: typically 1-5 closely related deployables (API + workers + read models).
- Ownership coverage target: 100% of production services have a named team, on-call schedule, and SLO in the service catalog.
- Healthy coupling signal: <10% of production incidents require paging a second team; higher indicates boundary or ownership gaps.

## What breaks in production (and the fix)
- **Orphaned services:** A pilot service built by a temporary project team has no owner after the project ends; security patches and dependency updates languish. *Fix:* Require an owning team and on-call rotation before any service goes to production; auto-quarantine unowned services.
- **Shared on-call rotation:** A central SRE or 'platform' team is paged for every business service failure and lacks domain context to fix it. *Fix:* Business teams carry primary pager; platform team handles infrastructure and provides escalation tooling.
- **Too many services per team:** One 6-person team owns 25 services from an aggressive decomposition; deployment confidence and incident response collapse. *Fix:* Consolidate services under team ownership or re-align team topology to the domain.

## What to measure
- service_ownership_coverage (% of services with named team, on-call, SLO, runbook).
- incident_cross_team_pager_rate and MTTR by service.
- deployment_frequency and lead_time per team.
- unowned_or_stale_service_count (no deploy or owner in >90 days).

## Security and privacy in plain words
- Single-team ownership enables least-privilege IAM: each team's CI and workload identities can only access its own services and data.
- Auditing and access reviews become tractable when every resource has a single accountable owner.

## Real-world examples
1. Amazon's 'you build it, you run it' and two-pizza teams are the canonical model: teams own services end-to-end including production operations.
2. Spotify's 'Squad' model (later evolved) popularized long-lived, domain-aligned autonomous teams; the cautionary lesson was that autonomy without aligned architecture still produces duplicated platforms and governance chaos.

## Fast interview answers

### Q1. What if one team owns several services — does that violate 'service per team'?

**Answer:** No. The principle is *single owner per service*, not one service per team. A team commonly owns an API service, an async worker, and a read-model projector for the same bounded context. What I reject is two teams co-owning one service or one team owning unrelated domains it cannot operate.

### Q2. How do you handle a shared capability like authentication that every team needs?

**Answer:** A dedicated Identity/Platform team owns it as a product with a documented SLA and versioned API. Consumer teams integrate via contract, not by contributing to its codebase. This is still single ownership — the exception is a platform service with many consumers, not shared ownership of the same service.

### Q3. How do you migrate an organization from component teams to service-per-team without halting delivery?

**Answer:** I use the Inverse Conway Maneuver incrementally: pick one value stream, form a cross-functional team with all skills needed (backend, frontend, data, SRE), give it ownership of one end-to-end slice with its own data, and let the old component teams support the remaining slices until they are strangled. Reorg and architecture move together, slice by slice.

## Mistakes to avoid
- Listing a 'committee' or department as the owner of a service — accountability diffuses to nobody.
- Giving a central SRE team primary ownership of business-service reliability.
- Forming short-lived project teams that ship services and disband without a production owner.

## 1-minute sign-off checklist
- [ ] Every production service has one named owning team in the catalog.
- [ ] Team has primary on-call, runbooks, and authority to deploy/rollback.
- [ ] Team size and service count within operational capacity.
- [ ] Inter-team interactions via versioned contracts with SLAs.
- [ ] Unowned/stale service detection active in CI/platform.
