# Decompose by Subdomain (DDD) — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Use Domain-Driven Design to separate core, supporting, and generic subdomains, and align service boundaries to bounded contexts.

## Plain-English explanation (read this first)
Not all parts of a business are equally special. The part that makes you competitive ('pricing rules') is Core — build it yourself with your best engineers. Supporting parts help the core ('fulfillment workflow') — keep them simple. Generic parts ('login', 'email') are already solved by the industry — buy or use a managed service. Put a clear boundary around each area so a word like 'Order' means only one thing inside that boundary.

## How it works — step by step
1. Map the domain with domain experts using event storming or workshops.
2. Classify each area as Core, Supporting, or Generic.
3. Draw bounded contexts and write a shared vocabulary for each one.
4. Assign your strongest engineers to Core; adopt off-the-shelf tools for Generic.
5. Define how contexts translate data at their edges (ACL, Published Language, Shared Kernel).

## Picture
```plaintext
Domain: Commerce
  Core:        [Pricing & Quoting Context]   <- custom build, most talent
  Supporting:  [Order Fulfillment Context]   <- build, keep simple
  Generic:     [Identity Context]            <- buy/adopt (IdP)
               [Email Delivery Context]     <- buy/adopt (SES/SendGrid)
Between contexts: Context Map (ACL / Published Language / Shared Kernel)
```
```mermaid
flowchart LR
  subgraph Core
    PR[Pricing Context]
  end
  subgraph Supporting
    FU[Fulfillment Context]
  end
  subgraph Generic
    ID[Identity Context]
    EM[Mail Provider]
  end
  PR -->|Published Language| FU
  FU -->|Anti-Corruption Layer| ID
  FU -->|ACL| EM
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Subdomain | A slice of the overall business problem. |
| Core domain | The area that gives you a competitive edge. |
| Supporting domain | Needs custom work but is not your differentiator. |
| Generic domain | Commodity capability you can buy or reuse. |
| Bounded context | A boundary where a model and its words have one clear meaning. |
| Ubiquitous language | The exact vocabulary shared by domain experts and code. |
| Aggregate | A small cluster of objects that must stay consistent together. |
| Context map | A diagram of how bounded contexts relate. |

## Quick comparison

| Subdomain | Core | Supporting | Generic |
|---|---|---|---|
| Build vs buy | Custom build, own IP | Build simply, or customize | Buy / managed SaaS / OSS |
| Talent allocation | Strongest domain engineers | Solid generalists | Minimal bespoke effort |
| Change rate | High — business differentiation | Moderate | Low / vendor-driven |
| Example | Pricing, risk scoring, matching | Fulfillment workflow | AuthN, email, payment gateway connector |

## Rules you must not break
- Ubiquitous language is scoped to a bounded context; terms do not leak across contexts untranslated.
- Aggregate invariants are enforced inside one transaction by the aggregate root.
- Generic subdomains are adopted, not custom-built, unless a differentiated requirement is proven.

## Numbers and limits to remember
- Typical allocation in a mature product: ~10-20% core subdomains, ~20-30% supporting, ~50-70% generic surface area — yet core receives the majority of design effort.
- One aggregate root per transaction: target transaction scope <10ms at p99 on the primary store; cross-aggregate consistency via domain events and reconciliation.
- Context map should contain every upstream/downstream relationship with an explicit integration pattern; unmapped dependencies are where hidden coupling hides.

## What breaks in production (and the fix)
- **One canonical enterprise model:** Attempting a single shared 'Customer'/'Order' schema across all contexts produces a 200-column table with nullable columns and every team blocking every other team. *Fix:* Keep models local to each bounded context and translate at the edges via ACL/Published Language.
- **Building generic as core:** Years spent on custom identity, RBAC, or email infrastructure with no competitive advantage and high security/maintenance risk. *Fix:* Adopt an IdP/managed service; reserve custom engineering for core rules.
- **Aggregate too large:** A single 'Order' aggregate containing every line, shipment, and payment serializes all writes and creates lock contention. *Fix:* Split into aggregates that each protect one invariant, coordinating by ID and events.

## What to measure
- context_map_coverage: share of service dependencies with a documented integration pattern and owning team.
- aggregate_transaction_p99 and lock-wait time — detects aggregates that are too coarse.
- core_subdomain_change_lead_time vs generic_subdomain_toil_ratio — verifies investment is going to the right place.
- translation_failure_rate at anti-corruption layers (rejected/mapped-unknown foreign payloads).

## Security and privacy in plain words
- Generic identity contexts should be externalized to a vetted IdP with MFA, rotation, and compliance certifications; bespoke auth code expands breach surface without adding business value.
- An anti-corruption layer is also a trust boundary: validate and sanitize foreign payloads before they enter the internal domain model.

## Real-world examples
1. DDD's original canonical examples (Eric Evans' cargo shipping context map) show multiple bounded contexts with distinct models of 'Cargo', 'Route', and 'Delivery' connected by explicit translation.
2. In ride-hailing and fintech, 'Trip'/'Ride' or 'Ledger Entry' models differ sharply between dispatch, pricing, and settlement contexts; teams that force a single shared model end up with unmaintainable schemas.

## Fast interview answers

### Q1. How do you decide whether a subdomain is core or generic?

**Answer:** I ask: if this capability fails or is 10x slower than a competitor's, do customers switch? Does it encode proprietary knowledge that competitors cannot buy? Core subdomains satisfy both; generic ones can be purchased off the shelf. I also weigh regulatory/differentiated risk — payment orchestration may be generic in mechanics but core if your fraud model is the product.

### Q2. When would you deliberately use a Shared Kernel instead of an Anti-Corruption Layer?

**Answer:** When two contexts are developed by the same team, share a small, stable, deeply interconnected concept (e.g. a Money/Quantity value object or an identifier spec), and the cost of duplicating it would introduce real semantic drift. Shared Kernel requires a joint ownership contract and change review — I keep it tiny and avoid putting business entities in it.

### Q3. How do you prevent bounded contexts from becoming a maze of point-to-point adapters?

**Answer:** Publish domain events in a shared language for cross-context notification, standardize an integration contract (e.g. AsyncAPI/Protobuf with schema registry), and maintain a living context map in architecture review. Every ACL should have an owner and a deprecation path when the upstream legacy system is retired.

## Mistakes to avoid
- Treating DDD as a syntax exercise (entities/value objects everywhere) without doing strategic subdomain classification.
- Creating a shared 'common-domain' library containing entities used by every service — this is a distributed monolith in a NuGet/npm package.
- Building custom generic infrastructure (auth, logging frameworks, email) to satisfy an invented 'not invented here' standard.

## 1-minute sign-off checklist
- [ ] Subdomains classified as core / supporting / generic with business sign-off.
- [ ] Bounded contexts named with a ubiquitous-language glossary per context.
- [ ] Context map documents ACL / Published Language / Shared Kernel / Conformist per edge.
- [ ] Aggregate roots and their atomic invariants identified.
- [ ] Buy-vs-build decision recorded for every generic subdomain.
