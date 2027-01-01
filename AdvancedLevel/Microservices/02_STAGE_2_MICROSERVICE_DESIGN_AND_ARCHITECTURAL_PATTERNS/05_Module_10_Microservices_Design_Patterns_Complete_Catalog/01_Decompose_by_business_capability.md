# Decompose by Business Capability — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Draw service boundaries around what the business does (Capabilities), not around technical layers or existing tables.

## Plain-English explanation (read this first)
Split a big application by what the business does, not by technical layers. Instead of 'controller team', 'service team', and 'database team', you get 'Billing', 'Catalog', and 'Orders'. Each capability owns its own data, rules, and release schedule. Think of a shopping mall: every shop manages its own stock and staff, while the mall only provides shared walkways.

## How it works — step by step
1. List the business activities with product and domain owners.
2. Group activities that use the same rules and change the same data together.
3. Give each group one team, one data owner, and its own deployable.
4. Connect groups through versioned APIs and events, never shared tables.
5. Split a capability further only when team size, scaling, or release cadence proves the need.

## Picture
```plaintext
Value stream: Order -> Payment -> Inventory -> Shipping
  |                |            |             |
  v                v            v             v
[Order Capability][Payment Capability][Inventory Capability][Shipping Capability]
  | own DB          | own DB       | own DB        | own DB
  +---- events / published contracts ---->
  No capability writes another capability's database
```
```mermaid
flowchart LR
  C[Customer] --> O[Order Capability]
  O -->|OrderPlaced event| P[Payment Capability]
  P -->|PaymentAuthorized event| I[Inventory Capability]
  I -->|StockReserved event| S[Shipping Capability]
  O -.->|owns| ODB[(Order DB)]
  P -.->|owns| PDB[(Payment DB)]
  I -.->|owns| IDB[(Inventory DB)]
  S -.->|owns| SDB[(Shipping DB)]
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Business capability | A stable thing the business does, like Billing or Shipping. |
| Value stream | The flow of work that delivers value to a customer. |
| Single writer | Only one service is allowed to change a given record. |
| Change coupling | How often two areas must change in the same release. |
| Deployment unit | The smallest thing you can release on its own. |
| Team ownership | One team owns code, data, SLO, and on-call. |
| Nano-service | A service so small its coordination cost exceeds its benefit. |
| Service catalog | A list of services with owners and contracts. |

## Quick comparison

| Axis | By business capability | By technical layer | Principal call |
|---|---|---|---|
| Change coupling | Feature changes stay in one service | Feature touches controller+service+repo+DB teams | Capability wins for delivery speed |
| Data ownership | Clear single writer per entity | Shared schema across layers | Capability wins for consistency and integrity |
| Granularity risk | Can become coarse monolith if too broad | Produces nan-services with choreography overhead | Split capability only when team or SLO demands it |
| Legacy fit | Maps to value streams; supports Strangler Fig | Mirrors org chart of technical silos | Use capability map as migration target |

## Rules you must not break
- Each capability has exactly one authoritative writer for its data.
- A capability's internal schema is private; only its published contract/events are public.
- Changing a capability does not require a coordinated release of any other capability.

## Numbers and limits to remember
- Reverse-conway heuristic: one team (5-9 engineers) can sustainably own 1-3 capabilities; beyond that, coordination cost grows faster than throughput.
- Healthy signal: >80% of feature commits touch a single service repository; >20% cross-service commits for one feature indicates a misaligned boundary.
- Bounded-context rule of thumb: a service should fit in one engineer's mental model during an on-call incident — typically 10-40k LOC, not a hard limit but a useful smell test.
- Target: single-writer ratio 100% for state-mutating tables; shared writable tables should be zero.

## What breaks in production (and the fix)
- **Shared database across capabilities:** Two services read/write the same tables to avoid building an API; schema changes break each other and transactions span services. *Fix:* Enforce database-per-capability credentials, private schemas, and CI checks that reject cross-service table grants.
- **Distributed layered monolith:** Boundaries drawn as 'API layer', 'business layer', 'data layer' cause every feature to require synchronized multi-team deploys. *Fix:* Re-cut along value streams; merge nano-services until each deploy maps to one capability.
- **Capability too broad:** One 'Commerce' capability grows to 40 engineers, release trains, and a shared release lock. *Fix:* Split by subdomain when cognitive load or independent scaling becomes measurable, using business capability as the umbrella.

## What to measure
- change_failure_rate and deployment lead time per capability — the direct proof that decoupling improved delivery.
- cross_service_commit_ratio (% PRs touching >1 repo for one feature) — boundary leakage detector.
- shared_writer_violations from database grant auditing — must be zero.
- per-capability SLO (availability, p99 latency) and error-budget burn, owned by the capability team.

## Security and privacy in plain words
- Capability boundaries are authorization boundaries: a service may only act on entities it owns; cross-capability calls carry audience-scoped tokens or workload identity with least-privilege grants.
- Data minimization follows ownership: an Orders capability should not replicate full payment-card data, only a payment reference and status.

## Real-world examples
1. Amazon's early service-oriented split around business capabilities ('two-pizza teams' owning a capability end-to-end) is the canonical reference; the API/ownership mandate was as organizational as technical.
2. Monolith-to-microservices migrations that begin with a capability map (e.g. checkout, catalog, fulfillment) and use Strangler Fig succeed because each extracted slice has a single owner and its own data, avoiding the 'distributed big ball of mud'.

## Fast interview answers

### Q1. How do you decide when a capability is too coarse or too fine?

**Answer:** I evaluate four forces: team cognitive load, independent scaling needs, data/transaction invariants, and release cadence. If two parts of a capability share the same aggregate invariants and the same team, keep them together; if they have different SLOs (e.g. checkout vs recommendations), different scaling curves, or different owners, split. I also measure cross-service commit ratio — if one feature routinely requires synchronized deploys, the boundary is in the wrong place.

### Q2. A stakeholder wants a 'Notification Service' because notifications are technically cross-cutting. Do you create one?

**Answer:** I distinguish the capability from the mechanism. 'Notify customer' is a capability with its own preference rules, templates, delivery channels, retry/quiet-hours policy, and audit trail — so a Notification capability is legitimate. What I reject is a thin 'email-sending wrapper' that every service calls directly; services should publish domain events and the Notification capability decides how and when to notify.

### Q3. What is your migration sequence when the current system is a layered monolith with one database?

**Answer:** First produce the capability map and assign owners; second, introduce the Strangler routing layer; third, extract one capability with its own schema and an anti-corruption layer over the legacy tables; fourth, move writes to the new owner via dual-read/cutover with reconciliation; fifth, decommission legacy tables. I never start by splitting the technical layers.

## Mistakes to avoid
- Decomposing by technical tier or by database table rather than by business capability.
- Creating a service for every use case (nan-services) and paying network + operational cost for what is a method call.
- Letting a central 'shared' team own schemas or business rules that multiple capabilities depend on — this recreates a monolith behind an API.

## 1-minute sign-off checklist
- [ ] Capability map and value streams agreed with product/business owners.
- [ ] Each capability has a single owning team and single data writer.
- [ ] Private schema enforced at the database credential level.
- [ ] Cross-capability interactions are contracts/events, not shared tables.
- [ ] Deployment lead time and cross-service commit ratio baseline captured.
