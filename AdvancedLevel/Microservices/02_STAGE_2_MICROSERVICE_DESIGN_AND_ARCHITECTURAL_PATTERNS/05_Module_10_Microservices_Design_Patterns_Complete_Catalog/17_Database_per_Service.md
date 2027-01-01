# Database per Service — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Each microservice exclusively owns its own datastore (schema or instance), so no other service can directly read or write its tables.

## Plain-English explanation (read this first)
Every service owns its own database or private schema. No other service may read or write those tables directly — it must call the API or subscribe to events. That is what makes independent deploys safe: renaming a column cannot break another team. The trade-off is that cross-service queries and transactions need other patterns, such as API Composition or Saga.

## How it works — step by step
1. Give each service its own credentials with access only to its private schema.
2. Run schema migrations inside that service's own deploy (expand/contract).
3. Forbid cross-service table grants in CI and review database permissions quarterly.
4. Publish events or read-only APIs for other teams' data needs.
5. Use Saga for cross-service workflows and Materialized Views for cross-service reads.

## Picture
```plaintext
Order Service ---[exclusive creds]--> [orders DB (Postgres)]
Catalog Service --[exclusive creds]--> [catalog DB (Postgres + search index)]
Payment Service --[exclusive creds]--> [payments DB (Postgres, encrypted)]
   Cross-service data: events + API contracts, NEVER direct table grants
```
```mermaid
flowchart LR
  O[Order Service] -->|sole writer| OD[(Order DB)]
  C[Catalog Service] -->|sole writer| CD[(Catalog DB)]
  P[Payment Service] -->|sole writer| PD[(Payment DB)]
  O -->|OrderPlaced event| E[(Broker)]
  E --> P
  E --> C
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Private schema | Tables only the owning service's credentials can touch. |
| Single writer | One service owns all mutations of an entity. |
| Service-only credentials | Separate DB users per service; no shared admin login. |
| Expand/contract | Add new schema, dual-run, then remove old schema. |
| Polyglot persistence | Different storage engines for different workloads. |
| Cross-service join | A query spanning two private databases (avoid with SQL JOIN). |
| Schema lock | A shared schema that blocks teams from changing independently. |
| Data ownership | Accountability for correctness, migrations, and backups. |

## Quick comparison

| Dimension | Database per Service | Shared Database | Principal call |
|---|---|---|---|
| Autonomy | Independent schema, deploy, scaling | Schema coupled across teams | Per-service wins at scale/team count |
| Cross-service query | Composition / Materialized View | Simple SQL JOIN | Shared DB wins only for simple, low-scale reads |
| Transactions | Saga + outbox + reconciliation | ACID across tables | Use shared DB when invariants are genuinely atomic |
| Operations | N stores to back up/monitor/secure | One store to operate | Invest in platform automation first |

## Rules you must not break
- No service other than the owner holds write credentials to a datastore/schema.
- Schema changes are backward-compatible across the rolling-deploy window (expand/contract).
- Every cross-service data need is served by an API or published event, never a direct table read.

## Numbers and limits to remember
- Ownership audit target: 0 cross-service writable grants; alert on any new grant outside the owning service's role.
- Migration window: every schema change must be compatible for at least the duration of a rolling deploy + one rollback (typically 30-60 minutes, often 1-2 releases).
- Operational scaling heuristic: each additional datastore adds backup, monitoring, patching, and capacity-planning toil — justify a new engine per service with a measured access-pattern need, not novelty.

## What breaks in production (and the fix)
- **Shared DB creeping back:** A new feature needs a quick join, so a second service is granted read access to another's tables; soon writes follow and boundaries dissolve. *Fix:* Enforce credentials/network policy, provide API Composition/views as the sanctioned alternative, and review exceptions in ADRs.
- **Split database at the wrong seam:** Two services share one aggregate's invariants but get separate DBs, forcing constant sagas and compensation for what should be a local transaction. *Fix:* Align database boundaries to aggregates/bounded contexts; merge services when atomic invariants are inseparable.
- **Operational sprawl:** 50 services each run a bespoke DB with ad-hoc backups, no standard monitoring, and unknown cost. *Fix:* Provide self-service, standardized DB provisioning with automated backups, PITR, metrics, and capacity alerts.

## What to measure
- cross_service_db_grant_count (must be zero) and schema_drift_violations.
- per-store backup_success_rate, restore_test_age, storage growth, and connection_pool_saturation.
- saga_compensation_rate and outbox_lag (cross-service consistency health).
- query_fanout_count and materialized_view_freshness_lag.

## Security and privacy in plain words
- Per-service credentials and network policies limit lateral movement: a compromised service cannot read other domains' data directly.
- Data classification follows the owning service: encryption at rest, KMS key scoping, PII minimization, and audit logging are enforced per store according to the sensitivity of that domain.

## Real-world examples
1. Chris Richardson's Microservices Patterns positions Database per Service as the foundation of loose coupling, with Saga, API Composition, and CQRS/Materialized View as the necessary companion patterns.
2. Amazon and Netflix famously moved away from shared databases to service-owned stores, accepting eventual consistency and investing heavily in tooling for backups, schema migrations, and reconciliation.

## Fast interview answers

### Q1. Should every microservice have its own physical database server?

**Answer:** No — the requirement is exclusive ownership, not a separate server. Separate schemas/databases with service-only credentials on a shared managed cluster satisfy ownership while reducing operational cost; use separate instances when isolation, scaling, compliance, or blast radius demands it. What violates the pattern is shared writable tables or another team controlling your schema.

### Q2. How do you handle a query that joins data from three services?

**Answer:** Start with API Composition if volume is modest and freshness matters — fetch each service's data in parallel by ID and join in memory. If the query is high-QPS, needs cross-service sorting/pagination, or has multiple joins, build a Materialized View updated from domain events (CQRS) and query that single store.

### Q3. When is a shared database the right call despite the pattern?

**Answer:** When two components are actually one bounded context with inseparable atomic invariants (e.g. double-entry ledger debit/credit), or in an early-stage system where the overhead of distribution is not yet justified. Prefer starting with a modular monolith sharing one DB and splitting data ownership when the domain and team boundaries become clear.

## Mistakes to avoid
- Granting read/write access to another service's tables 'temporarily' for a feature.
- Splitting a single aggregate's atomic invariants across two databases.
- Choosing a novel database engine per service without platform support for operations and backups.

## 1-minute sign-off checklist
- [ ] Exclusive service credentials; zero cross-service writable grants.
- [ ] Storage engine chosen per access pattern with platform support.
- [ ] Expand/contract migration policy rolling-deploy safe.
- [ ] Saga/outbox for cross-service writes; composition or views for queries.
- [ ] Automated backup, PITR, restore drills, and capacity alerts per store.
