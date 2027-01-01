# Module 10 — Microservices Design Patterns Complete Catalog

Fast, plain-language mastery notes for all 54 topics in this folder. Every file follows the same 13-part layout: plain-English explanation, step-by-step mechanics, diagram, topic-specific glossary, quick comparison, invariants, numbers, failure modes, metrics, security, real examples, interview answers, and a 1-minute checklist. This README is the consolidated review copy of the 54 individual files; use the links below to jump to a topic.

## Contents

- [01. Decompose by Business Capability](01_Decompose_by_business_capability.md) — Draw service boundaries around what the business does (Capabilities), not around technical layers or existing tables.
- [02. Decompose by Subdomain (DDD)](02_Decompose_by_subdomain.md) — Use Domain-Driven Design to separate core, supporting, and generic subdomains, and align service boundaries to bounded contexts.
- [03. Strangler Fig](03_Strangler_Fig.md) — Incrementally replace a legacy monolith by routing one capability at a time through an intercepting proxy to new services until the monolith is fully strangled.
- [04. Anti-Corruption Layer (ACL)](04_Anti_corruption_Layer.md) — Translate between a foreign/legacy model and your own clean domain model so external concepts never contaminate your service.
- [05. Self-Contained Service](05_Self_contained_Service.md) — A service that owns its data, runtime, dependencies, and deploy pipeline so it can be built, tested, deployed, and scaled without coordinating with other teams.
- [06. Service per Team](06_Service_per_Team.md) — Align service ownership with stable, long-lived teams so one team can own a service's domain, code, data, SLO, and on-call end to end.
- [07. API Gateway](07_API_Gateway.md) — A single entry point that fronts all services, handling routing, authentication, rate limiting, TLS, and cross-cutting edge policy.
- [08. Backend for Frontend (BFF)](08_Backend_for_Frontend.md) — A dedicated server-side aggregation layer tailored to one client experience (web, iOS, Android), shielding it from internal service complexity.
- [09. API Composition](09_API_Composition.md) — Answer a query that spans multiple services by calling each service and joining their results in memory in a composing service.
- [10. Aggregator](10_Aggregator.md) — A service that invokes multiple backend services, combines their results, and returns a single response to the client.
- [11. Chained Microservices](11_Chained_Microservices.md) — A request traverses a sequence of services where each stage's output is the next stage's input, forming a synchronous call chain.
- [12. Event-Driven Architecture (EDA)](12_Event_driven_architecture.md) — Services publish immutable facts (events) and react to them asynchronously, decoupling producers from consumers in time and topology.
- [13. Messaging (Message Queue / Broker)](13_Messaging.md) — Asynchronous message exchange through a broker that buffers, routes, and retries messages between producers and consumers.
- [14. Remote Procedure Invocation (RPC / REST / gRPC)](14_Remote_Procedure_Invocation.md) — Synchronous request/response calls where one service invokes an operation on another over the network as if it were a local call.
- [15. Shared Kernel](15_Shared_Kernel.md) — Two bounded contexts jointly own a small, explicitly agreed-upon subset of the domain model and its code.
- [16. Published Language](16_Published_Language.md) — Contexts communicate through a well-documented, versioned, shared integration language (schema/events/API contract) rather than ad-hoc translation.
- [17. Database per Service](17_Database_per_Service.md) — Each microservice exclusively owns its own datastore (schema or instance), so no other service can directly read or write its tables.
- [18. Saga](18_Saga.md) — Maintain consistency across multiple services with a sequence of local transactions and compensating actions, instead of a distributed 2PC transaction.
- [19. Command Query Responsibility Segregation (CQRS)](19_CQRS.md) — Separate the write model (optimized for invariants and transactions) from the read model (optimized for query shape), synchronizing them via events.
- [20. Event Sourcing](20_Event_Sourcing.md) — Persist the sequence of immutable domain events as the source of truth, and derive current state by replaying them.
- [21. Transactional Outbox](21_Transactional_Outbox.md) — Write the state change and the outgoing message into the same database transaction in an outbox table, then relay the outbox to the broker reliably.
- [22. Transaction Log Tailing (CDC)](22_Transaction_Log_Tailing.md) — Capture committed changes directly from a database's write-ahead log (WAL/binlog) and stream them to downstream consumers.
- [23. Polling Publisher](23_Polling_Publisher.md) — A worker periodically queries an outbox table for unpublished rows and publishes them to the broker, marking them sent.
- [24. Command-side Replica](24_Command_side_Replica.md) — Maintain a local replica of data owned by another service so the command side can validate and enforce invariants without a synchronous remote call.
- [25. Materialized View](25_Materialized_View.md) — Precompute and store a query-optimized, denormalized view from events or CDC so complex cross-service reads become a single local lookup.
- [26. API Composition for Queries](26_API_Composition_for_queries.md) — Serve cross-service read queries by fetching each owning service's data and joining it in the composer at read time, with no duplicated read store.
- [27. Circuit Breaker](27_Circuit_Breaker.md) — Stop calling a failing dependency for a bounded cooling-off period after its failure rate crosses a threshold, and probe cautiously for recovery.
- [28. Retry](28_Retry.md) — Re-issue a failed transient request with bounded attempts and jittered backoff, only when the operation is safe to repeat.
- [29. Timeout](29_Timeout.md) — Bound how long a caller waits for an operation so a slow dependency cannot hold resources indefinitely and fail the caller's deadline.
- [30. Bulkhead](30_Bulkhead.md) — Partition resources (thread pools, connection pools, concurrency quotas) per dependency or tenant so one saturated path cannot exhaust all capacity.
- [31. Rate Limiter](31_Rate_Limiter.md) — Cap the rate of requests from a client, tenant, or to a dependency using algorithms like token bucket or sliding window, rejecting excess with 429.
- [32. Fail Fast](32_Fail_Fast.md) — Reject a request immediately when preconditions or capacity are clearly unsatisfied, instead of doing wasted work that will inevitably fail.
- [33. Fallback](33_Fallback.md) — Return a safe, bounded alternative result when a dependency fails or the circuit is open, preserving core user value without masking corruption.
- [34. Graceful Degradation](34_Graceful_Degradation.md) — Intentionally reduce non-essential functionality under stress or partial failure so core user journeys remain available within the SLO.
- [35. Health Check](35_Health_Check.md) — Expose readiness, liveness, and startup probes so orchestrators can avoid routing to unhealthy instances and restart stuck processes.
- [36. Load Shedding](36_Load_Shedding.md) — Reject or degrade low-priority work when a service is overloaded, protecting critical requests and preventing metastable collapse.
- [37. Hedged Requests](37_Hedged_Requests.md) — Issue a duplicate request to a second replica after a short delay and use the first response, cutting tail latency at the cost of extra load.
- [38. Adaptive Concurrency Limits](38_Adaptive_Concurrency.md) — Continuously adjust the allowed number of in-flight requests from measured round-trip time so capacity tracks real-time load and downstream health.
- [39. Service Instance per Container](39_Service_Instance_per_Container.md) — Package each service instance as its own container image and deploy one container per instance, giving process/resource isolation with fast, immutable releases.
- [40. Service Instance per Host](40_Service_Instance_per_Host.md) — Run one service instance directly on a dedicated physical host (or bare-metal machine), with no virtualization layer.
- [41. Service Instance per VM](41_Service_Instance_per_VM.md) — Package each service as a VM image and run one service instance per virtual machine, balancing isolation, scalability, and operational maturity.
- [42. Multiple Service Instances per Host](42_Multiple_Service_Instances_per_Host.md) — Run several service instances on the same host/VM (different processes or ports), improving density at the cost of shared fate and isolation.
- [43. Serverless Deployment (FaaS / Managed Compute)](43_Serverless_Deployment.md) — Deploy service logic as functions or scale-to-zero managed compute where the platform handles provisioning, scaling, and capacity.
- [44. Blue/Green Deployment](44_Blue_Green_Deployment.md) — Run two complete production environments (blue = current, green = new) and switch traffic atomically, enabling instant rollback.
- [45. Canary Release](45_Canary_Release.md) — Roll out a new version to a small, representative slice of traffic first, analyze SLOs against the old version, and ramp gradually or abort.
- [46. Rolling Deployment](46_Rolling_Deployment.md) — Replace instances of the old version with the new version incrementally, one batch at a time, without maintaining a second full environment.
- [47. Immutable Infrastructure](47_Immutable_Infrastructure.md) — Never modify running servers in place; replace them with freshly provisioned instances from versioned, tested images or declarations.
- [48. Log Aggregation](48_Log_Aggregation.md) — Ship structured logs from every service instance to a central, indexed store so distributed systems can be searched, correlated, and alerted on.
- [49. Distributed Tracing](49_Distributed_Tracing.md) — Track a single request's end-to-end path across services, queues, and databases as a tree of timed spans to pinpoint latency and failures.
- [50. Application Metrics](50_Application_Metrics.md) — Expose numeric time-series measurements (RED/USE, business SLIs) from services to drive SLOs, dashboards, and alerting.
- [51. Correlation IDs](51_Correlation_IDs.md) — Attach a stable identifier to a request at entry and propagate it through every service, log, message, and external call to tie the journey together.
- [52. Audit Logging](52_Audit_Logging.md) — Record an immutable, tamper-evident history of security-relevant and business actions with actor, timestamp, target, and outcome.
- [53. Health Check API](53_Health_Check_API.md) — Provide a well-defined HTTP/API endpoint that reports an instance's liveness, readiness, and dependency status for orchestrators and operators.
- [54. Exception Tracking (Error Monitoring)](54_Exception_Tracking.md) — Capture, aggregate, deduplicate, and alert on unhandled errors and exceptions with stack traces, context, release, and user impact.

---

## 01 — Decompose by Business Capability


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Draw service boundaries around what the business does (Capabilities), not around technical layers or existing tables.

### Plain-English explanation (read this first)
Split a big application by what the business does, not by technical layers. Instead of 'controller team', 'service team', and 'database team', you get 'Billing', 'Catalog', and 'Orders'. Each capability owns its own data, rules, and release schedule. Think of a shopping mall: every shop manages its own stock and staff, while the mall only provides shared walkways.

### How it works — step by step
1. List the business activities with product and domain owners.
2. Group activities that use the same rules and change the same data together.
3. Give each group one team, one data owner, and its own deployable.
4. Connect groups through versioned APIs and events, never shared tables.
5. Split a capability further only when team size, scaling, or release cadence proves the need.

### Picture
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

### Key concepts & terms (mini glossary)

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

### Quick comparison

| Axis | By business capability | By technical layer | Principal call |
|---|---|---|---|
| Change coupling | Feature changes stay in one service | Feature touches controller+service+repo+DB teams | Capability wins for delivery speed |
| Data ownership | Clear single writer per entity | Shared schema across layers | Capability wins for consistency and integrity |
| Granularity risk | Can become coarse monolith if too broad | Produces nan-services with choreography overhead | Split capability only when team or SLO demands it |
| Legacy fit | Maps to value streams; supports Strangler Fig | Mirrors org chart of technical silos | Use capability map as migration target |

### Rules you must not break
- Each capability has exactly one authoritative writer for its data.
- A capability's internal schema is private; only its published contract/events are public.
- Changing a capability does not require a coordinated release of any other capability.

### Numbers and limits to remember
- Reverse-conway heuristic: one team (5-9 engineers) can sustainably own 1-3 capabilities; beyond that, coordination cost grows faster than throughput.
- Healthy signal: >80% of feature commits touch a single service repository; >20% cross-service commits for one feature indicates a misaligned boundary.
- Bounded-context rule of thumb: a service should fit in one engineer's mental model during an on-call incident — typically 10-40k LOC, not a hard limit but a useful smell test.
- Target: single-writer ratio 100% for state-mutating tables; shared writable tables should be zero.

### What breaks in production (and the fix)
- **Shared database across capabilities:** Two services read/write the same tables to avoid building an API; schema changes break each other and transactions span services. *Fix:* Enforce database-per-capability credentials, private schemas, and CI checks that reject cross-service table grants.
- **Distributed layered monolith:** Boundaries drawn as 'API layer', 'business layer', 'data layer' cause every feature to require synchronized multi-team deploys. *Fix:* Re-cut along value streams; merge nano-services until each deploy maps to one capability.
- **Capability too broad:** One 'Commerce' capability grows to 40 engineers, release trains, and a shared release lock. *Fix:* Split by subdomain when cognitive load or independent scaling becomes measurable, using business capability as the umbrella.

### What to measure
- change_failure_rate and deployment lead time per capability — the direct proof that decoupling improved delivery.
- cross_service_commit_ratio (% PRs touching >1 repo for one feature) — boundary leakage detector.
- shared_writer_violations from database grant auditing — must be zero.
- per-capability SLO (availability, p99 latency) and error-budget burn, owned by the capability team.

### Security and privacy in plain words
- Capability boundaries are authorization boundaries: a service may only act on entities it owns; cross-capability calls carry audience-scoped tokens or workload identity with least-privilege grants.
- Data minimization follows ownership: an Orders capability should not replicate full payment-card data, only a payment reference and status.

### Real-world examples
1. Amazon's early service-oriented split around business capabilities ('two-pizza teams' owning a capability end-to-end) is the canonical reference; the API/ownership mandate was as organizational as technical.
2. Monolith-to-microservices migrations that begin with a capability map (e.g. checkout, catalog, fulfillment) and use Strangler Fig succeed because each extracted slice has a single owner and its own data, avoiding the 'distributed big ball of mud'.

### Fast interview answers

#### Q1. How do you decide when a capability is too coarse or too fine?

**Answer:** I evaluate four forces: team cognitive load, independent scaling needs, data/transaction invariants, and release cadence. If two parts of a capability share the same aggregate invariants and the same team, keep them together; if they have different SLOs (e.g. checkout vs recommendations), different scaling curves, or different owners, split. I also measure cross-service commit ratio — if one feature routinely requires synchronized deploys, the boundary is in the wrong place.

#### Q2. A stakeholder wants a 'Notification Service' because notifications are technically cross-cutting. Do you create one?

**Answer:** I distinguish the capability from the mechanism. 'Notify customer' is a capability with its own preference rules, templates, delivery channels, retry/quiet-hours policy, and audit trail — so a Notification capability is legitimate. What I reject is a thin 'email-sending wrapper' that every service calls directly; services should publish domain events and the Notification capability decides how and when to notify.

#### Q3. What is your migration sequence when the current system is a layered monolith with one database?

**Answer:** First produce the capability map and assign owners; second, introduce the Strangler routing layer; third, extract one capability with its own schema and an anti-corruption layer over the legacy tables; fourth, move writes to the new owner via dual-read/cutover with reconciliation; fifth, decommission legacy tables. I never start by splitting the technical layers.

### Mistakes to avoid
- Decomposing by technical tier or by database table rather than by business capability.
- Creating a service for every use case (nan-services) and paying network + operational cost for what is a method call.
- Letting a central 'shared' team own schemas or business rules that multiple capabilities depend on — this recreates a monolith behind an API.

### 1-minute sign-off checklist
- [ ] Capability map and value streams agreed with product/business owners.
- [ ] Each capability has a single owning team and single data writer.
- [ ] Private schema enforced at the database credential level.
- [ ] Cross-capability interactions are contracts/events, not shared tables.
- [ ] Deployment lead time and cross-service commit ratio baseline captured.

---

## 02 — Decompose by Subdomain (DDD)


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Use Domain-Driven Design to separate core, supporting, and generic subdomains, and align service boundaries to bounded contexts.

### Plain-English explanation (read this first)
Not all parts of a business are equally special. The part that makes you competitive ('pricing rules') is Core — build it yourself with your best engineers. Supporting parts help the core ('fulfillment workflow') — keep them simple. Generic parts ('login', 'email') are already solved by the industry — buy or use a managed service. Put a clear boundary around each area so a word like 'Order' means only one thing inside that boundary.

### How it works — step by step
1. Map the domain with domain experts using event storming or workshops.
2. Classify each area as Core, Supporting, or Generic.
3. Draw bounded contexts and write a shared vocabulary for each one.
4. Assign your strongest engineers to Core; adopt off-the-shelf tools for Generic.
5. Define how contexts translate data at their edges (ACL, Published Language, Shared Kernel).

### Picture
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

### Key concepts & terms (mini glossary)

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

### Quick comparison

| Subdomain | Core | Supporting | Generic |
|---|---|---|---|
| Build vs buy | Custom build, own IP | Build simply, or customize | Buy / managed SaaS / OSS |
| Talent allocation | Strongest domain engineers | Solid generalists | Minimal bespoke effort |
| Change rate | High — business differentiation | Moderate | Low / vendor-driven |
| Example | Pricing, risk scoring, matching | Fulfillment workflow | AuthN, email, payment gateway connector |

### Rules you must not break
- Ubiquitous language is scoped to a bounded context; terms do not leak across contexts untranslated.
- Aggregate invariants are enforced inside one transaction by the aggregate root.
- Generic subdomains are adopted, not custom-built, unless a differentiated requirement is proven.

### Numbers and limits to remember
- Typical allocation in a mature product: ~10-20% core subdomains, ~20-30% supporting, ~50-70% generic surface area — yet core receives the majority of design effort.
- One aggregate root per transaction: target transaction scope <10ms at p99 on the primary store; cross-aggregate consistency via domain events and reconciliation.
- Context map should contain every upstream/downstream relationship with an explicit integration pattern; unmapped dependencies are where hidden coupling hides.

### What breaks in production (and the fix)
- **One canonical enterprise model:** Attempting a single shared 'Customer'/'Order' schema across all contexts produces a 200-column table with nullable columns and every team blocking every other team. *Fix:* Keep models local to each bounded context and translate at the edges via ACL/Published Language.
- **Building generic as core:** Years spent on custom identity, RBAC, or email infrastructure with no competitive advantage and high security/maintenance risk. *Fix:* Adopt an IdP/managed service; reserve custom engineering for core rules.
- **Aggregate too large:** A single 'Order' aggregate containing every line, shipment, and payment serializes all writes and creates lock contention. *Fix:* Split into aggregates that each protect one invariant, coordinating by ID and events.

### What to measure
- context_map_coverage: share of service dependencies with a documented integration pattern and owning team.
- aggregate_transaction_p99 and lock-wait time — detects aggregates that are too coarse.
- core_subdomain_change_lead_time vs generic_subdomain_toil_ratio — verifies investment is going to the right place.
- translation_failure_rate at anti-corruption layers (rejected/mapped-unknown foreign payloads).

### Security and privacy in plain words
- Generic identity contexts should be externalized to a vetted IdP with MFA, rotation, and compliance certifications; bespoke auth code expands breach surface without adding business value.
- An anti-corruption layer is also a trust boundary: validate and sanitize foreign payloads before they enter the internal domain model.

### Real-world examples
1. DDD's original canonical examples (Eric Evans' cargo shipping context map) show multiple bounded contexts with distinct models of 'Cargo', 'Route', and 'Delivery' connected by explicit translation.
2. In ride-hailing and fintech, 'Trip'/'Ride' or 'Ledger Entry' models differ sharply between dispatch, pricing, and settlement contexts; teams that force a single shared model end up with unmaintainable schemas.

### Fast interview answers

#### Q1. How do you decide whether a subdomain is core or generic?

**Answer:** I ask: if this capability fails or is 10x slower than a competitor's, do customers switch? Does it encode proprietary knowledge that competitors cannot buy? Core subdomains satisfy both; generic ones can be purchased off the shelf. I also weigh regulatory/differentiated risk — payment orchestration may be generic in mechanics but core if your fraud model is the product.

#### Q2. When would you deliberately use a Shared Kernel instead of an Anti-Corruption Layer?

**Answer:** When two contexts are developed by the same team, share a small, stable, deeply interconnected concept (e.g. a Money/Quantity value object or an identifier spec), and the cost of duplicating it would introduce real semantic drift. Shared Kernel requires a joint ownership contract and change review — I keep it tiny and avoid putting business entities in it.

#### Q3. How do you prevent bounded contexts from becoming a maze of point-to-point adapters?

**Answer:** Publish domain events in a shared language for cross-context notification, standardize an integration contract (e.g. AsyncAPI/Protobuf with schema registry), and maintain a living context map in architecture review. Every ACL should have an owner and a deprecation path when the upstream legacy system is retired.

### Mistakes to avoid
- Treating DDD as a syntax exercise (entities/value objects everywhere) without doing strategic subdomain classification.
- Creating a shared 'common-domain' library containing entities used by every service — this is a distributed monolith in a NuGet/npm package.
- Building custom generic infrastructure (auth, logging frameworks, email) to satisfy an invented 'not invented here' standard.

### 1-minute sign-off checklist
- [ ] Subdomains classified as core / supporting / generic with business sign-off.
- [ ] Bounded contexts named with a ubiquitous-language glossary per context.
- [ ] Context map documents ACL / Published Language / Shared Kernel / Conformist per edge.
- [ ] Aggregate roots and their atomic invariants identified.
- [ ] Buy-vs-build decision recorded for every generic subdomain.

---

## 03 — Strangler Fig


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Incrementally replace a legacy monolith by routing one capability at a time through an intercepting proxy to new services until the monolith is fully strangled.

### Plain-English explanation (read this first)
Imagine a huge old application that everyone depends on. You cannot switch it off for a year to rewrite it. So you put a smart switch (a router/proxy) in front. At first every request goes to the old app. Then you rebuild one small slice, say 'orders', as a new service and point only `/orders` traffic to it. You repeat slice by slice until nothing goes to the old app and you delete it. The hard part is data: while both systems run, only one of them may change a given record, or the two copies silently drift apart.

### How it works — step by step
1. Put an interception router in front of the legacy system (no behavior change yet).
2. Pick one capability slice and replicate its legacy data to the new service via CDC/events.
3. Shadow or compare reads to prove the new path returns the same answers.
4. Fence legacy writes for that slice, make the new service the single writer, and switch traffic.
5. Reconcile both stores for a defined window, then delete the legacy code and tables.

### Picture
```plaintext
Before:  Client -> [Legacy Monolith + Legacy DB]

During:  Client -> [Routing / Interception Layer]
                       |-- /orders/*  -> [New Order Service + own DB]
                       |-- /*         -> [Legacy Monolith + Legacy DB]
                     Sync: legacy -> new via events / CDC / reconciliation

After:   Client -> [New Services ...]   (Legacy + proxy removed)
```
```mermaid
flowchart LR
  C[Client] --> R[Interception Router]
  R -->|migrated routes| N[New Service + Own DB]
  R -->|remaining routes| L[Legacy Monolith + Legacy DB]
  L -->|CDC / events| N
  N -->|reconciliation| L
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Interception router | The proxy that decides old path vs new path per request. |
| Slice | One capability migrated at a time. |
| Shadow traffic | Copy real requests to the new path but ignore its reply. |
| Fencing token | A number that lets the store reject stale writers. |
| CDC | Change Data Capture: streaming database row changes. |
| Reconciliation | Comparing source and target data until drift is zero. |
| Expand/contract | Add new schema first, switch, then remove old schema. |
| Decommission | Actually deleting the legacy path on the slice's deadline. |
| Dual writer | Two systems accepting writes — dangerous without fencing. |

### Quick comparison

| Strategy | Strangler Fig | Big-bang rewrite | Principal call |
|---|---|---|---|
| Risk | Incremental, reversible per slice | All-or-nothing cutover | Strangler for live systems with real data |
| Duration | Months, parallel running cost | Long freeze then cliff | Budget dual-run cost explicitly |
| Data integrity | Cutover + reconciliation per slice | One massive migration | Slice-by-slice is far easier to reconcile |
| When rewrite wins | Too many coupled legacy invariants | Small, greenfield, no users | Use rewrite only when the monolith is beyond incremental repair |

### Rules you must not break
- At every instant, each entity has exactly one authoritative writer.
- Any slice can be rolled back to the legacy path without data loss for the affected cohort.
- Routing rules and legacy dependencies are removed as each slice completes, not deferred indefinitely.

### Numbers and limits to remember
- Typical slice cadence for a 20-person platform team: 1 production capability every 2-6 weeks, including parity testing and decommission.
- Gate criteria for ramping traffic: parity mismatch rate = 0 on shadow traffic over >=24h, new-path p99 within 10% of legacy, error budget burn <1x.
- Router overhead target: <1-2ms p99 added latency (Envoy/NGINX/L7 proxy), with connection pooling so the proxy does not become a bottleneck.
- Rollback objective: <5 minutes by flipping a routing rule/feature flag — requires the legacy path to remain warmed and deployed until decommission.

### What breaks in production (and the fix)
- **Dual writers diverging:** Both legacy and new service accept writes during a long transition; without fencing, out-of-order updates overwrite each other and create silent data corruption. *Fix:* Designate one writer per entity at all times; use CDC to replicate to readers, and fencing tokens to reject stale writers.
- **Infinite parallel run:** Every migrated slice leaves the legacy endpoint alive 'just in case'; operational cost doubles and no migration benefit is realized. *Fix:* Set a hard decommission date per slice and make removal part of the slice's definition of done.
- **Router becomes a monolith:** Business rules accumulate in the interception layer to translate between legacy and new contracts, turning the proxy into a coupled orchestrator. *Fix:* Keep the router limited to routing, auth passthrough, and observability; put semantic translation in an Anti-Corruption Layer.

### What to measure
- route_split_by_slice and per-route p99/error-rate comparison between legacy and new paths.
- shadow_parity_mismatch_count (field-level diff of responses between old and new implementations).
- reconciliation_lag and drift_count between legacy and migrated data stores.
- legacy_dependency_count and traffic_percentage_remaining on the monolith — the migration progress SLI.

### Security and privacy in plain words
- The interception layer enforces the same authN/authZ on both paths; a gap here lets migrated routes bypass legacy authorization checks.
- During dual-running, data exists in two stores — both need encryption, access controls, and consistent PII handling, and the old store must be decommissioned per retention policy.

### Real-world examples
1. The pattern was formalized by Martin Fowler (Thoughtworks) from real monolith migrations; early well-known adopters included ANZ and Sky, who used an interception layer to incrementally carve out capabilities.
2. A typical e-commerce migration extracts 'catalog browsing' first (read-heavy, easy to shadow-verify), then 'checkout' (write-heavy, needs careful cutover), leaving 'legacy orders reporting' as the final slice to strangle.

### Fast interview answers

#### Q1. How do you handle writes during a Strangler migration of a write-heavy domain?

**Answer:** I avoid dual authoritative writers. First replicate legacy writes to the new store via CDC and run the new service read-only to prove parity. At cutover, I fence the legacy writer for that entity (a flag or routing rule checked in the transaction), switch the authoritative write path to the new service, and keep a reconciliation job comparing both stores for a defined window before deleting legacy columns. Idempotency keys and fencing tokens protect in-flight requests during the flip.

#### Q2. What is the difference between traffic mirroring/shadowing and canary release in this migration?

**Answer:** Shadowing copies requests to the new path but discards its response; it tests read correctness and latency with zero user risk, but cannot validate write semantics. A canary sends real user traffic to the new path and measures user-facing SLIs. In a Strangler migration I shadow first for parity, then canary by cohort for real writes, with a one-click rollback route.

#### Q3. When would you abandon Strangler Fig and do a rewrite?

**Answer:** When the monolith's data model is so entangled that no capability can be fenced without rewriting most tables, when the platform is end-of-life with no team able to operate it, or when the business needs a fundamentally different model that cannot be reached incrementally. Even then I keep a strangler-style interception layer so the cutover is staged and reversible rather than a single flag day.

### Mistakes to avoid
- Starting the migration by writing new services without an interception/routing strategy — nothing gets decommissioned.
- Long-term dual writes with no fencing or reconciliation, producing irreversible data drift.
- Putting business translation logic in the proxy, which becomes an untested, unowned coupling point.

### 1-minute sign-off checklist
- [ ] Interception layer supports per-slice routing by capability/cohort with <2ms p99 overhead.
- [ ] Per-slice data cutover plan with a single authoritative writer and fencing tokens.
- [ ] Shadow parity and reconciliation checks defined before the first cutover.
- [ ] Rollback (<5 min) tested for each slice before ramp.
- [ ] Decommission owner and date recorded so legacy paths actually disappear.

---

## 04 — Anti-Corruption Layer (ACL)


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Translate between a foreign/legacy model and your own clean domain model so external concepts never contaminate your service.

### Plain-English explanation (read this first)
When your clean new service must talk to an old or messy external system, do not let that system's strange field names, status codes, and quirks spread into your code. Put a translator layer in between. Your service speaks only its own clean language; the translator converts requests, replies, and errors to and from the foreign system. It works like a travel adapter between two different plug shapes.

### How it works — step by step
1. Define the clean interface your domain wants to see.
2. Build a facade + translator that maps foreign fields, dates, enums, and errors into that interface.
3. Pin behavior with golden-file tests using real legacy payloads.
4. Quarantine unknown or malformed foreign values instead of guessing a default.
5. Attach a retirement date so the ACL is deleted when the upstream is replaced.

### Picture
```plaintext
Legacy System                    ACL                         New Service
[DB schema / SOAP / codes]  ->  [Translator + Facade]  ->  [Clean Domain Model]
  STAT_CD='A9'                     maps to                    OrderStatus.CONFIRMED
  nullable dates                   normalizes                 non-null Instant
  legacy error 0x3F                translates                DomainError.PAYMENT_DECLINED
```
```mermaid
flowchart LR
  L[Legacy System / Foreign API] --> A[Anti-Corruption Layer
Translator + Facade]
  A --> N[New Bounded Context]
  N -->|outbound command| A
  A -->|encoded legacy request| L
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Facade | The narrow, clean interface your service calls. |
| Translator | The code that converts between two models. |
| Foreign model | The upstream/legacy data shape you do not control. |
| Domain model | Your own clean business representation. |
| Error mapping | Turning raw legacy/SQL errors into typed domain errors. |
| Quarantine | Isolating unparseable inputs for human review. |
| Fail closed | Refuse to proceed rather than guess a safe-looking default. |
| Architecture test | An automated check that forbids foreign imports outside the ACL. |

### Quick comparison

| Approach | Anti-Corruption Layer | Shared Kernel | Conformist | Principal call |
|---|---|---|---|---|
| Model influence | New model stays pure | Both teams co-own a small model | Adopt upstream model as-is | ACL when upstream is legacy/volatile |
| Cost | Translation code + tests | Joint governance overhead | Low now, high coupling later | Pay translation to protect core domain |
| Best for | Legacy migration, 3rd-party APIs | Stable small shared concepts | Dominant standard (e.g. ISO 20022) | Choose per upstream relationship |

### Rules you must not break
- No legacy type, code, column name, or error string appears outside the ACL in the new bounded context.
- Translation is total: unknown foreign enum values fail explicitly (quarantine/alert), never silently default to a valid-looking state.
- The ACL is stateless with respect to business data — it translates, it does not own state.

### Numbers and limits to remember
- ACL mapping coverage target: 100% of upstream enum/status codes explicitly mapped or explicitly quarantined; unmapped values must trigger an alert.
- Translation latency budget: <1-3ms in-process for in-memory mapping; remote facade calls inherit the normal network call budget.
- Fixture-based tests: maintain golden payloads for every legacy variant (including historical anomalies), with parity checks on round-trip translation.

### What breaks in production (and the fix)
- **Leaky translation:** A developer imports a legacy enum directly into a service to 'save a mapping', spreading legacy vocabulary through the codebase. *Fix:* Enforce module boundaries/architecture tests that forbid importing foreign-model packages outside the ACL package.
- **Silent default on unknown values:** An unrecognized legacy status defaults to 'ACTIVE', silently marking cancelled or fraudulent orders as valid. *Fix:* Fail closed with a quarantine path and alert; unknown codes require explicit mapping before rollout.
- **ACL becomes a business logic sink:** Rules about how to reconcile legacy data accumulate in the translator, making it an unowned, critical service. *Fix:* Keep translation purely structural; business policy belongs in the domain service, with a defined owner for the ACL.

### What to measure
- acl_unmapped_value_total and acl_translation_error_rate — signal upstream schema drift immediately.
- acl_facade_p99_latency and downstream call rate — detect the legacy system becoming a bottleneck.
- acl_test_fixture_coverage against production payload samples.
- acl_age_since_upstream_deprecation_target — tracks whether the ACL is approaching retirement.

### Security and privacy in plain words
- The ACL is the input-validation boundary for untrusted or legacy payloads: enforce strict schemas, reject unexpected fields, and prevent injection into the new domain or data store.
- Legacy credentials/secrets stay encapsulated in the ACL; the rest of the service never handles legacy auth mechanisms.

### Real-world examples
1. DDD's canonical context-mapping pattern: when a new bounded context integrates with a legacy billing system, an ACL translates legacy account codes and invoice states into the new context's model.
2. Payments integrations (e.g. adding a new PSP or migrating to ISO 20022) commonly use an ACL to isolate provider-specific status codes, settlement formats, and error semantics from the core ledger.

### Fast interview answers

#### Q1. How is an Anti-Corruption Layer different from an API Gateway or a simple adapter?

**Answer:** An API Gateway handles cross-cutting technical concerns (routing, auth, rate limiting) for many clients and does not know domain semantics. A plain adapter converts protocols or shapes. An ACL specifically protects a bounded context's *domain model* from a foreign model, including business semantics, error taxonomy, and vocabulary — and it is scoped to one relationship between two contexts.

#### Q2. What do you do when the upstream legacy system is unstable and returns inconsistent data?

**Answer:** I make the ACL defensive and observable: strict schema validation, explicit handling of missing/ambiguous fields, quarantine of unparseable payloads into a dead-letter store for human review, and metrics on anomaly rates. The domain service sees only clean, validated objects; the ACL's anomaly rate becomes a SLI for driving upstream fixes.

#### Q3. When should you avoid an ACL?

**Answer:** When both sides already share the same well-governed domain language (e.g. two services conforming to a published industry standard), or when the upstream is a stable internal service owned by the same team — a translation layer then adds latency and maintenance with no protective value. Use Published Language or Conformist instead.

### Mistakes to avoid
- Letting 5% of 'temporary' legacy fields leak into the new domain model 'for convenience' — they never get removed.
- Implementing the ACL as a shared library used by many services, which spreads legacy semantics instead of containing them.
- Keeping an ACL indefinitely after the legacy system is retired.

### 1-minute sign-off checklist
- [ ] ACL exposes an interface in the new context's ubiquitous language.
- [ ] Every upstream enum/status/error has an explicit mapping or quarantine rule.
- [ ] Golden-fixture tests cover historical legacy payload variants.
- [ ] Architecture tests forbid foreign-model imports outside the ACL package.
- [ ] Retirement milestone and owner recorded.

---

## 05 — Self-Contained Service


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** A service that owns its data, runtime, dependencies, and deploy pipeline so it can be built, tested, deployed, and scaled without coordinating with other teams.

### Plain-English explanation (read this first)
A self-contained service can be built, tested, deployed, and scaled by one team without asking another team to change code or grants. It owns its data and its pipeline. Using shared platform tools (CI templates, telemetry agents, base images) is fine; sharing a business library that forces lockstep upgrades is not.

### How it works — step by step
1. Give the service private credentials and a private schema or database.
2. Create one repo → one artifact → one deployment pipeline with contract tests.
3. Set CPU/memory limits and per-service connection pools.
4. Publish versioned APIs/events with consumer-driven contract tests.
5. Audit cross-service DB grants and cross-repo release dependencies regularly.

### Picture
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

### Key concepts & terms (mini glossary)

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

### Quick comparison

| Shared thing | Self-contained choice | Cost of sharing | Principal call |
|---|---|---|---|
| Database | Private schema/instance | Schema locks, cross-team incidents | Never share writable state |
| Business library | Duplicate small code or share via versioned API | Lockstep upgrades, coupling | Share platform code, not domain code |
| CI/CD pipeline | Own pipeline from templates | Release train bottleneck | Template yes, central gate that blocks teams no |
| Runtime cluster | Shared cluster + quotas | Noisy-neighbor risk | Accept with resource isolation |

### Rules you must not break
- No other service holds credentials to write this service's datastore.
- A change to this service can be deployed and rolled back without a coordinated release of any other service.
- On-call engineers can diagnose user-visible failures using this service's own telemetry plus trace correlation.

### Numbers and limits to remember
- Independence metric: deployment frequency per service and % of deploys requiring zero cross-team coordination (target >95%).
- Blast-radius metric: number of other services impacted by a single service's bad deploy (target 0 for private-data violations).
- On-call autonomy: mean time to identify owning team and root cause from dashboards alone — target <10 minutes.

### What breaks in production (and the fix)
- **Shared database 'temporarily':** Two teams share a DB to ship faster; a column rename breaks the other service and releases become coupled forever. *Fix:* Grant per-service DB users, reject cross-schema grants in CI, and extract data ownership before adding features.
- **Shared domain library:** A 'common-utils' package accumulates validation rules; every change forces all services to upgrade and test in lockstep. *Fix:* Keep shared libraries to technical primitives (logging, telemetry, HTTP clients); duplicate domain logic or publish it as a service.
- **Centralized release management:** A change board or weekly release train governs all services, killing independent deployability. *Fix:* Replace gatekeeping with automated guardrails: contract tests, canary gates, error-budget policy.

### What to measure
- deployment_frequency, lead_time_for_changes, and change_failure_rate per service (DORA metrics at service granularity).
- cross_team_coordination_events (PRs/releases blocked on another team's deploy).
- datastore_access_violations (audit of DB roles/grants).
- per-service SLO burn and on-call MTTR — verifies diagnostic self-containment.

### Security and privacy in plain words
- Per-service workload identity and per-service datastore credentials make least privilege enforceable and limit lateral movement if one service is compromised.
- Secrets and keys are scoped to the service (dynamic credentials, short-lived tokens), never shared in a common config repo.

### Real-world examples
1. Amazon's service ownership model treats each service as a fully owned product with its own data, deployment, and on-call — the organizational origin of the 'you build it, you run it' principle.
2. Netflix's microservice platform standardized infrastructure (base images, observability, chaos tooling) while leaving business logic, data, and release cadence entirely with each service team.

### Fast interview answers

#### Q1. Does self-contained mean every service must have its own database server?

**Answer:** No — it means private, exclusive ownership of its data, not necessarily a separate physical server. Separate schemas/databases with service-only credentials on shared managed infrastructure (or multi-tenant DB instances with per-service isolation) can satisfy autonomy if credentials, migrations, and capacity are independent. What breaks self-containment is shared writable tables or another team controlling your schema.

#### Q2. How do you balance standardization with service autonomy?

**Answer:** Standardize the *platform* and automate it: golden CI templates, base images, telemetry SDKs, policy-as-code admission checks, and self-service provisioning. Never standardize domain models or force lockstep business-library upgrades. The platform team's product is a paved road with guardrails, not a gatekeeper.

#### Q3. What is the fastest way to audit whether our services are actually self-contained?

**Answer:** Run three checks: (1) enumerate DB grants and look for any cross-service writable access, (2) measure the percentage of deploys that required a PR, config change, or release in another repo, (3) during a game day, ask an on-call engineer to diagnose and roll back a synthetic failure without contacting any other team. The gaps are your coupling backlog.

### Mistakes to avoid
- A shared 'common' database treated as an integration bus.
- A central platform team that owns production deployments of business services.
- Service boundaries drawn tighter than team boundaries, so one team owns 15 'self-contained' services and cannot maintain them.

### 1-minute sign-off checklist
- [ ] Private datastore with service-only credentials; no cross-service writes.
- [ ] Own repo, CI/CD pipeline, and independent rollback path.
- [ ] Shared libraries limited to technical primitives, not business rules.
- [ ] Per-service workload identity, secrets, and SLO/dashboards.
- [ ] On-call autonomy verified in a game day.

---

## 06 — Service per Team


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Align service ownership with stable, long-lived teams so one team can own a service's domain, code, data, SLO, and on-call end to end.

### Plain-English explanation (read this first)
One stable team owns a service end to end: domain, code, database, SLO, and on-call pager. When two teams share ownership, incidents get bounced around and no one fixes the root cause. A team can own several small services in its domain — the real rule is 'one owner per service', not 'one service per team'.

### How it works — step by step
1. Assign exactly one owning team and on-call rotation in a service catalog.
2. Keep team size around 5-9 engineers who can operate the whole domain.
3. Form teams around stable value streams, not temporary projects.
4. Make inter-team interactions versioned contracts with SLAs and deprecation windows.
5. Require an owner before any new service reaches production.

### Picture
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

### Key concepts & terms (mini glossary)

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

### Quick comparison

| Model | Service per Team | Functional/Component Teams | Principal call |
|---|---|---|---|
| Ownership | End-to-end domain + on-call | Handoffs between layers | Service per team wins for accountability |
| Delivery | Independent, fast | Release train synchronization | Measure lead time to prove |
| Cost | Some duplication across teams | Reuse via shared components | Prefer duplication over coupling |
| Failure | Blast radius bounded to team's domain | Cross-team incident paging | Clear pager = faster MTTR |

### Rules you must not break
- Every production service maps to exactly one owning team and one on-call rotation.
- No team can deploy to or alter another team's production service/data without its consent.
- Team boundaries follow business domains, not technical specialties (no 'the database team owns all schemas').

### Numbers and limits to remember
- Team size: 5-9 engineers; services per team: typically 1-5 closely related deployables (API + workers + read models).
- Ownership coverage target: 100% of production services have a named team, on-call schedule, and SLO in the service catalog.
- Healthy coupling signal: <10% of production incidents require paging a second team; higher indicates boundary or ownership gaps.

### What breaks in production (and the fix)
- **Orphaned services:** A pilot service built by a temporary project team has no owner after the project ends; security patches and dependency updates languish. *Fix:* Require an owning team and on-call rotation before any service goes to production; auto-quarantine unowned services.
- **Shared on-call rotation:** A central SRE or 'platform' team is paged for every business service failure and lacks domain context to fix it. *Fix:* Business teams carry primary pager; platform team handles infrastructure and provides escalation tooling.
- **Too many services per team:** One 6-person team owns 25 services from an aggressive decomposition; deployment confidence and incident response collapse. *Fix:* Consolidate services under team ownership or re-align team topology to the domain.

### What to measure
- service_ownership_coverage (% of services with named team, on-call, SLO, runbook).
- incident_cross_team_pager_rate and MTTR by service.
- deployment_frequency and lead_time per team.
- unowned_or_stale_service_count (no deploy or owner in >90 days).

### Security and privacy in plain words
- Single-team ownership enables least-privilege IAM: each team's CI and workload identities can only access its own services and data.
- Auditing and access reviews become tractable when every resource has a single accountable owner.

### Real-world examples
1. Amazon's 'you build it, you run it' and two-pizza teams are the canonical model: teams own services end-to-end including production operations.
2. Spotify's 'Squad' model (later evolved) popularized long-lived, domain-aligned autonomous teams; the cautionary lesson was that autonomy without aligned architecture still produces duplicated platforms and governance chaos.

### Fast interview answers

#### Q1. What if one team owns several services — does that violate 'service per team'?

**Answer:** No. The principle is *single owner per service*, not one service per team. A team commonly owns an API service, an async worker, and a read-model projector for the same bounded context. What I reject is two teams co-owning one service or one team owning unrelated domains it cannot operate.

#### Q2. How do you handle a shared capability like authentication that every team needs?

**Answer:** A dedicated Identity/Platform team owns it as a product with a documented SLA and versioned API. Consumer teams integrate via contract, not by contributing to its codebase. This is still single ownership — the exception is a platform service with many consumers, not shared ownership of the same service.

#### Q3. How do you migrate an organization from component teams to service-per-team without halting delivery?

**Answer:** I use the Inverse Conway Maneuver incrementally: pick one value stream, form a cross-functional team with all skills needed (backend, frontend, data, SRE), give it ownership of one end-to-end slice with its own data, and let the old component teams support the remaining slices until they are strangled. Reorg and architecture move together, slice by slice.

### Mistakes to avoid
- Listing a 'committee' or department as the owner of a service — accountability diffuses to nobody.
- Giving a central SRE team primary ownership of business-service reliability.
- Forming short-lived project teams that ship services and disband without a production owner.

### 1-minute sign-off checklist
- [ ] Every production service has one named owning team in the catalog.
- [ ] Team has primary on-call, runbooks, and authority to deploy/rollback.
- [ ] Team size and service count within operational capacity.
- [ ] Inter-team interactions via versioned contracts with SLAs.
- [ ] Unowned/stale service detection active in CI/platform.

---

## 07 — API Gateway


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** A single entry point that fronts all services, handling routing, authentication, rate limiting, TLS, and cross-cutting edge policy.

### Plain-English explanation (read this first)
Put one front door in front of all your services. Clients talk to the gateway; it checks tokens, enforces rate limits, terminates TLS, and routes each path to the right backend. It handles traffic plumbing, not business decisions — business logic belongs in services or a BFF.

### How it works — step by step
1. Map external URLs and versions to internal services (path/host/header routing).
2. Validate JWT/OAuth tokens and tenant scope at the edge; forward verified identity.
3. Apply per-client rate limits, concurrency caps, and 429 + Retry-After responses.
4. Keep the data plane stateless and multi-AZ; cache config locally so control-plane loss is survivable.
5. Canary config changes per AZ and keep fast config rollback.

### Picture
```plaintext
Web / Mobile / Partners -> [CDN/WAF] -> [API Gateway: TLS, AuthN, Quota, Route]
                                          |--> /orders     -> Order Service
                                          |--> /catalog    -> Catalog Service
                                          |--> /payments   -> Payment Service
                                          +--> rate-limit / auth policy store
```
```mermaid
flowchart LR
  C[Clients] --> W[WAF/CDN]
  W --> G[API Gateway
TLS / AuthN / Quota / Routing]
  G --> O[Order Service]
  G --> P[Catalog Service]
  G --> Y[Payment Service]
  G -.-> A[(Policy / Key Store)]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Edge | The boundary where external clients enter. |
| Routing | Choosing the upstream service from URL, host, or header. |
| AuthN | Verifying who the caller is. |
| AuthZ | Deciding what that caller may access. |
| TLS termination | Decrypting HTTPS at the gateway. |
| Control plane | Where config is authored and distributed. |
| Data plane | The running proxies that serve requests. |
| Coarse-grained check | Broad check at the edge (valid token, quota). |
| Fine-grained check | Resource-level permission enforced inside the service. |

### Quick comparison

| Concern | At the Gateway | Inside the Service | Principal call |
|---|---|---|---|
| TLS / AuthN | Terminate, validate token | Resource-level authZ | Edge for coarse, service for fine |
| Rate limiting | Per-client/API-key quota | Per-tenant/adaptive capacity | Both layers, different purposes |
| Aggregation | Simple header/response rewrite | BFF or API Composition | Keep gateway out of domain stitching |
| Deployment | Shared infra, high availability | Independent per team | Gateway changes are high-blast-radius |

### Rules you must not break
- No domain business rules live in the gateway; it only enforces identity, traffic policy, and routing.
- Gateway data plane continues serving cached policy if the control plane or policy store is down.
- Every upstream call has a timeout strictly less than the client's deadline.

### Numbers and limits to remember
- Data-plane overhead budget: <2-5ms p99 added latency (Envoy/NGINX at 50-200k RPS per node depending on TLS and policy complexity).
- Gateway capacity: size for peak + N+1 AZ loss, keep CPU <60% at peak so bursts and TLS handshakes do not queue.
- Policy propagation: control-plane config should reach all data-plane instances in <5-10s with stale-safe local cache.
- Upstream timeouts: gateway timeout < client deadline; total retry budget <=10% of requests to avoid amplifying backend load.

### What breaks in production (and the fix)
- **Gateway as SPOF:** A bad config push or overloaded gateway instance takes down every API simultaneously. *Fix:* Canary config rollout per AZ, circuit-broken control plane with local cache, multi-AZ stateless data plane, and fast config rollback.
- **Business logic creep:** Conditional transformations and orchestration accumulate in gateway config; it becomes a deployment bottleneck owned by a central team. *Fix:* Enforce a policy review gate: business rules go to a BFF or service, never the gateway.
- **Retry storm amplification:** Gateway retries 3x on 503 while each service also retries 3x, multiplying load during a partial outage. *Fix:* Propagate a single end-to-end retry budget, use full jitter, and disable gateway retries for non-idempotent methods.

### What to measure
- gateway_request_rate, p99 latency, 4xx/5xx split by route and upstream service.
- rate_limit_rejections and quota_exhaustion by API key/tenant.
- upstream_connect_timeouts, upstream_5xx, and circuit_breaker_open_duration.
- control_plane_to_data_plane_config_lag and config_rollback_count.

### Security and privacy in plain words
- Gateway is the primaryDoS/abuse shield: WAF rules, bot detection, per-client quotas, and mTLS to internal services (zero-trust service-to-service).
- Never log raw tokens or PII in gateway access logs; redact authorization headers and sanitize path/query parameters before indexing.

### Real-world examples
1. Netflix's Zuul (later Spring Cloud Gateway/Envoy-based edge) handled routing, authentication, and resilience at the edge for hundreds of backend services.
2. Kong, Envoy Gateway, AWS API Gateway, and Traefik are widely used implementations; managed offerings trade some policy flexibility for reduced operational burden.

### Fast interview answers

#### Q1. What belongs in an API Gateway versus a Backend-for-Frontend?

**Answer:** The gateway is client-agnostic: TLS, global authN, quotas, WAF, and routing shared by all clients. A BFF is client-specific: tailoring payloads, aggregating calls, and adapting to a mobile or web UI's needs. Putting mobile-specific aggregation in the shared gateway couples web and mobile release cycles and bloats the highest-blast-radius component.

#### Q2. How do you prevent the gateway from becoming a single point of failure?

**Answer:** Make the data plane stateless and horizontally scaled across AZs/regions, cache policy locally so control-plane loss does not stop traffic, canary every config change to one AZ before global rollout, and maintain an independent emergency bypass/rollback path. Treat gateway config as production code with reviews and automated validation.

#### Q3. Should internal service-to-service traffic go through the gateway?

**Answer:** Usually no. Internal traffic should use direct service discovery with mTLS (or a service mesh) to avoid doubling hop latency and concentrating all internal traffic on the edge tier. The gateway's job is the external boundary; internal authorization is enforced per service.

### Mistakes to avoid
- Implementing domain validation, pricing, or workflow orchestration in gateway scripts/plugins.
- Routing all internal east-west traffic through the external gateway.
- Deploying gateway config globally without canary or rollback, or letting the policy store be a hard runtime dependency.

### 1-minute sign-off checklist
- [ ] Gateway responsibilities limited to TLS, AuthN, traffic policy, routing.
- [ ] Stateless multi-AZ data plane with cached policy and <5-10s config propagation.
- [ ] Per-client rate limits and end-to-end retry budget defined.
- [ ] Upstream timeouts < client deadline; non-idempotent retries disabled.
- [ ] Config canary/rollback tested; no raw tokens or PII in access logs.

---

## 08 — Backend for Frontend (BFF)


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** A dedicated server-side aggregation layer tailored to one client experience (web, iOS, Android), shielding it from internal service complexity.

### Plain-English explanation (read this first)
A phone app and a desktop web page need different data. Instead of teaching every client to call ten services and stitch the answers, build one small server tailored to each client. The mobile BFF returns a compact payload for a small screen; the web BFF returns richer data. Clients stay simple and internal services stay general-purpose.

### How it works — step by step
1. Create one BFF per distinct client experience (mobile, web, partner API).
2. Have the BFF call internal services in parallel with one shared deadline.
3. Shape the response exactly for that client's screen and network constraints.
4. Apply client-specific caching, compression, and partial-response fallbacks.
5. Keep business rules in domain services, not duplicated in every BFF.

### Picture
```plaintext
iOS App   -> [iOS BFF]   --parallel--> [Catalog][Pricing][Orders]
Web App   -> [Web BFF]   --parallel--> [Catalog][Pricing][Orders]
                    ^ owned by respective client teams
           no shared domain rules; only composition + shaping
```
```mermaid
flowchart LR
  M[iOS App] --> B1[iOS BFF]
  W[Web App] --> B2[Web BFF]
  B1 --> C[Catalog]
  B1 --> P[Pricing]
  B1 --> O[Orders]
  B2 --> C
  B2 --> P
  B2 --> O
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| BFF | Backend for Frontend — a server built for one client type. |
| Over-fetching | Downloading fields the client does not need. |
| Chattiness | A client making too many small round trips. |
| Tailored payload | A response shaped for one specific UI. |
| Fan-out | Calling many downstream services for one request. |
| Shared deadline | One time budget handed to all parallel calls. |
| Client-specific caching | Caching tuned to one client's update pattern. |
| Aggregation | Combining multiple service answers into one. |

### Quick comparison

| Dimension | BFF per client | Single shared aggregator | Principal call |
|---|---|---|---|
| Release coupling | UI team deploys independently | All clients share aggregator releases | BFF wins when clients diverge |
| Payload fit | Optimized per device/network | Lowest-common-denominator DTO | Critical for mobile bandwidth |
| Code duplication | Some composition duplicated | Single composition code | Accept duplication of shaping, never domain rules |
| Operational cost | N extra deployables | 1 deployable | Cap BFF count (web/iOS/Android, not per feature) |

### Rules you must not break
- BFF contains zero domain business rules — it composes, filters, and formats only.
- A failure or deploy of one client's BFF does not affect other clients.
- Every downstream call has a deadline bounded by the client's end-to-end latency budget.

### Numbers and limits to remember
- Typical win: reduce mobile round trips from 8-15 to 1-2 and payload from >1MB to 50-150KB, cutting p95 time-to-interactive substantially on high-latency networks.
- Fan-out latency math: with K parallel calls, BFF p99 ≈ max(p99_i) + join overhead, but tail risk grows with K — cap fan-out (e.g. <=5-8 calls) and shed optional panels under load.
- Deadline budget example: 300ms mobile budget → 20ms BFF overhead, 180ms for parallel downstream calls, 100ms network/client headroom.

### What breaks in production (and the fix)
- **BFF becomes a monolith of business logic:** Pricing calculations, discount rules, and eligibility checks are copied into each BFF; clients disagree and fixes must be applied N times. *Fix:* Keep domain rules in domain services; BFFs call them and shape responses. Enforce via architecture tests/review.
- **BFF explosion:** A BFF is created per page or per release, producing dozens of near-identical deployables. *Fix:* Limit BFFs to distinct client platforms/channels (web, iOS, Android, public API), owned by client teams.
- **Sequential fan-out:** BFF calls services one after another, turning 5 x 80ms calls into 400ms instead of 80ms. *Fix:* Issue independent calls in parallel with a shared deadline; only chain calls where the second depends on the first's result.

### What to measure
- bff_request_p95/p99 and downstream_fanout_count per endpoint.
- degraded_response_rate (partial payloads when optional dependencies fail).
- downstream_call_p99 by dependency, plus deadline_timeout_rate.
- payload_bytes per client platform — verifies mobile payload discipline.

### Security and privacy in plain words
- BFF-mediated auth keeps refresh tokens in HttpOnly, Secure, SameSite cookies instead of browser JS, reducing XSS token-theft risk; CSRF protection and origin checks are mandatory.
- The BFF must enforce tenant/user scoping on every downstream call — a client must never be able to request another user's data by manipulating composed parameters.

### Real-world examples
1. SoundCloud is often cited as an early BFF adopter: a dedicated API layer per client replaced a general-purpose API that had accumulated client-specific hacks.
2. Netflix and many mobile-first companies use per-platform BFFs so iOS/Android teams can ship UI changes without coordinating with dozens of backend teams.

### Fast interview answers

#### Q1. How is a BFF different from API Composition?

**Answer:** API Composition is a general query-side pattern for joining data from multiple services in an aggregator service. A BFF is an *ownership and client-adaptation* layer: it may use composition, but its reason to exist is a specific client's needs and a specific team's independence. You can have composition in a BFF without every composed query needing its own BFF.

#### Q2. Where do you draw the line between presentation shaping and business logic?

**Answer:** If the rule affects what is *true* (price, eligibility, permissions, inventory availability), it belongs in the owning domain service. If it affects how truth is *displayed* (field selection, units, localization, collapsing panels, pagination cursors for a screen), it belongs in the BFF. A useful test: would a second client (or a batch job) need the same rule? If yes, it is domain logic.

#### Q3. What happens when a downstream service is down — does the BFF fail the whole page?

**Answer:** It depends on criticality. I classify each composed dependency as required or optional. Required (price, auth, cart) fails the request with a clear error and no misleading partial data; optional (recommendations, reviews, promotions) is dropped with a degradation marker and a short timeout/circuit breaker so one slow panel cannot stall the page.

### Mistakes to avoid
- Duplicating domain rules across web/iOS/Android BFFs.
- Creating a BFF per screen or per sprint without a long-lived owning team.
- Calling downstream services sequentially or without a shared deadline.

### 1-minute sign-off checklist
- [ ] BFF owned by the client team, limited to distinct client platforms.
- [ ] Zero domain business rules; shaping/composition only.
- [ ] Parallel fan-out with shared deadline and bounded call count.
- [ ] Required vs optional dependencies classified with degradation behavior.
- [ ] Auth/token handling and tenant scoping enforced per request.

---

## 09 — API Composition


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Answer a query that spans multiple services by calling each service and joining their results in memory in a composing service.

### Plain-English explanation (read this first)
When one page needs data from several services and you do not want to store a copy, ask each service for its part and join the answers in memory. Example: to show an order page, call Order Service, Customer Service, and Catalog Service in parallel, then stitch the JSON together. It is the simplest starting point, but fan-out raises tail latency and cross-service sorting or pagination gets awkward.

### How it works — step by step
1. Identify the owning service for each piece of data in the response.
2. Call them in parallel with a shared deadline and bounded retries.
3. Join results in memory by key (order.customerId, item.productId).
4. Decide per-dependency behavior on failure: partial response, cached value, or error.
5. Move to a Materialized View if the query becomes high-QPS or needs complex joins/sorting.

### Picture
```plaintext
GET /orders?customerId=42&includeItems=true
  Composer --parallel--> Order Service: getOrders(42) -> [O1, O2]
           --parallel--> Catalog Service: getProducts([p1,p2]) -> [P1,P2]
           --parallel--> Customer Service: getCustomer(42) -> C42
  In-memory join on order.customerId / orderItem.productId -> single JSON
```
```mermaid
flowchart LR
  Q[Client Query] --> CM[API Composer]
  CM -->|parallel with shared deadline| O[Order Service]
  CM -->|parallel| P[Catalog Service]
  CM -->|parallel| C[Customer Service]
  O --> CM
  P --> CM
  C --> CM
  CM --> R[Joined Response]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Composer | The service that calls owners and joins results. |
| Fan-out | Number of downstream calls made for one query. |
| In-memory join | Combining returned records in application memory, not a DB. |
| Parallel calls | Issuing independent calls at the same time. |
| Shared deadline | One time budget covering the whole fan-out. |
| Snapshot consistency | All joined data from the same instant (hard without a shared DB). |
| Cross-service pagination | Sorting/page-breaking across independently owned datasets. |
| Partial response | Returning available fields when one dependency fails. |

### Quick comparison

| Approach | API Composition | Materialized View (CQRS) | Principal call |
|---|---|---|---|
| Freshness | Read-through, current per service | Eventually consistent (ms-s lag) | Composition when freshness > query complexity |
| Latency | Sum of parallel downstream p99 | Single local read | View wins at high QPS / complex joins |
| Complex queries | Poor (sort/paginate across services) | Excellent (local indexes) | View wins for search/analytics |
| Operational cost | Low, no extra data store | Projector + store + reconciliation | Start with composition, evolve to view |

### Rules you must not break
- Every downstream lookup is bounded by the request's deadline and called in batch, never N+1.
- Joins are performed on stable identifiers (IDs), not on mutable natural keys.
- The composer does not own a database or write to any service's data.

### Numbers and limits to remember
- Parallel fan-out of K independent calls each with p99 = t gives composite p99 ≈ t (max), but success probability ≈ S^K for per-call success S — at S=99.5% and K=8, only ~96% of requests succeed without degradation.
- Fan-out budget: keep K <= 3-5 required calls; batch lookups so call count is independent of result-set size.
- Latency example: 4 parallel calls at 60ms p99 + 10ms join ≈ 70ms p99; sequential would be 250ms.
- Trigger to migrate to a Materialized View: query QPS > a few hundred, join fan-out >5, or repeated cross-service sort/pagination pain.

### What breaks in production (and the fix)
- **N+1 amplification:** Composer fetches 50 orders then calls Catalog 50 times for product details; one user request becomes 51 downstream calls. *Fix:* Batch lookups (`getProductsByIds`), cache reference data with bounded TTL, and assert max downstream call count in tests.
- **Tail latency from wide fan-out:** A single slow optional dependency holds the whole composed response until timeout. *Fix:* Enforce per-dependency deadlines shorter than the overall budget; make optional dependencies non-blocking with graceful degradation.
- **Inconsistent snapshot:** Order says 'paid' while the composed payment status says 'failed' because the two reads straddled a state transition. *Fix:* Define an explicit consistency contract, read from a single authoritative source for critical fields, or use a Materialized View built from ordered events.

### What to measure
- composer_p99_latency and downstream_call_count_per_request (guard against N+1).
- per-dependency timeout_rate, error_rate, and degraded_field_rate.
- join_key_miss_rate (referential drift between services, e.g. order references a missing product).
- batch_size_distribution for lookup calls.

### Security and privacy in plain words
- The composer must propagate the caller's identity/tenant scope to every downstream call so each service enforces its own authorization — composing must not become a confusion-of-deputy bypass.
- Because composed responses aggregate data from multiple domains, apply field-level redaction and avoid leaking internal identifiers or cross-tenant records.

### Real-world examples
1. Chris Richardson's Microservices Patterns describes API Composition as the default query solution when a Materialized View's replication lag is unacceptable for a specific read.
2. A product-detail page composing catalog, pricing, inventory, and reviews from separate services is the canonical example; teams typically start with composition and move hot, complex queries to a view once QPS justifies it.

### Fast interview answers

#### Q1. When do you move from API Composition to a Materialized View?

**Answer:** When composition hits its structural limits: the query is high-QPS, requires sorting/filtering/pagination across services, needs many joins, or the fan-out tail latency threatens the SLO. A Materialized View trades freshness (eventual, typically ms-seconds) for a single local read with rich indexes. I start with composition for low-volume reads and introduce a view only when measurements justify the projector and reconciliation cost.

#### Q2. How do you implement pagination when the sort field lives in another service?

**Answer:** I avoid fetching everything. Ideally one service owns the primary entity and sort key (e.g. Orders sorted by created_at) and returns a page of IDs plus a cursor; the composer then enriches just that page from other services. If the sort key lives across services, that query is a strong signal to build a Materialized View with the combined sort index.

#### Q3. How do you keep composed responses correct when one service is stale or down?

**Answer:** I classify fields by criticality and define the contract up front. Critical fields fail the request rather than show wrong data; optional fields degrade with explicit markers and short timeouts. For critical fields that must be mutually consistent, I either read from one authoritative owner or switch that query to an event-built read model with a known freshness watermark.

### Mistakes to avoid
- Sequential downstream calls and N+1 lookup patterns.
- Cross-service global sorting/pagination implemented by fetching all rows into memory.
- Returning silently incomplete composed responses that look authoritative to the user.

### 1-minute sign-off checklist
- [ ] Independent calls issued in parallel with a shared deadline.
- [ ] Batch lookups; downstream call count independent of result size.
- [ ] Required vs optional fields and degradation contract defined.
- [ ] Pagination driven by one owning service's sort key or a view.
- [ ] Caller identity/tenant scope propagated to every downstream call.

---

## 10 — Aggregator


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** A service that invokes multiple backend services, combines their results, and returns a single response to the client.

### Plain-English explanation (read this first)
An Aggregator is the service that does the stitching: it calls several backend services, combines their results, and returns one answer. Unlike a gateway (which does traffic plumbing), an aggregator understands domain meaning — for example 'build the checkout summary'. Keep it stateless, bound every call with a timeout, and degrade safely when one backend is slow or down.

### How it works — step by step
1. Define the single combined response the caller needs.
2. Call required dependencies in parallel; call optional ones with shorter budgets.
3. Apply per-dependency timeouts, circuit breakers, and bounded retries.
4. Merge results; for optional failures return a clearly marked partial response.
5. Instrument per-dependency latency and failure so the bottleneck is obvious.

### Picture
```plaintext
Client -> [Itinerary Aggregator]
             |--parallel--> [Flight Service]
             |--parallel--> [Hotel Service]
             |--parallel--> [Car Rental Service]
             +-- apply bundle policy -> single Itinerary DTO
```
```mermaid
flowchart LR
  C[Client] --> A[Itinerary Aggregator]
  A --> F[Flight Service]
  A --> H[Hotel Service]
  A --> R[Car Rental Service]
  F --> A
  H --> A
  R --> A
  A --> D[Combined Itinerary]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Aggregator | A service that composes multiple backend calls into one result. |
| Parallel fan-out | Independent calls issued concurrently. |
| Required vs optional | Whether a failed dependency must fail the whole response. |
| Partial response | A valid answer with some optional sections missing. |
| Deadline budget | Time allocated across the whole call tree. |
| Circuit per dependency | Isolated breaker so one bad backend does not affect others. |
| Stateless | Holding no per-user session state between requests. |
| BFF vs Aggregator | BFF is client-tailored; Aggregator is domain-tailored. |

### Quick comparison

| Dimension | Aggregator | Chained pipeline | Principal call |
|---|---|---|---|
| Latency | max(parallel branches) + combine | sum of hop latencies | Aggregator for independent lookups |
| Dependency | Fan-out; more simultaneous failure surface | Serial; any hop blocks all | Choose by data dependency graph |
| Logic risk | Can accumulate domain rules | Can accumulate hidden coupling | Keep composition policy thin and owned |
| Best use | Dashboard, itinerary, bundle quote | Multi-stage validation/approval | Let dependencies dictate shape |

### Rules you must not break
- Total downstream calls are bounded independently of result size (no N+1).
- Every fan-out call receives a strictly decreasing deadline derived from the client deadline.
- Partial results are explicitly labeled; required-dependency failures fail the operation.

### Numbers and limits to remember
- Reliability math: 5 independent dependencies at 99.5% each → ~97.5% all-success; with optional degradation, required dependencies alone determine failure rate.
- Tail latency: 6 parallel calls with p99=80ms → ~80-95ms p99 aggregator; if sequential, ~480ms.
- Retry amplification guard: with 3 downstream hops each retrying 2x, worst case 3^3=27x load — cap retries at the aggregator and propagate a budget header.

### What breaks in production (and the fix)
- **Thread/connection pool exhaustion:** A slow dependency causes the aggregator's shared pool to fill; all branches (including healthy ones) stall. *Fix:* Per-dependency bulkheads, adaptive concurrency limits, and strict timeouts.
- **Retry storm:** Aggregator retries and each backend retries, multiplying load during a partial outage. *Fix:* Single retry owner, full jitter, end-to-end retry budget, circuit breakers per dependency.
- **Aggregator as hidden monolith:** Bundle rules, eligibility, and pricing creep into the aggregator; changing a rule requires redeploying the aggregator for every client. *Fix:* Extract domain rules into the owning domain service; keep the aggregator to composition.

### What to measure
- aggregator_p99_latency and max_branch_latency (identifies the critical branch).
- downstream_call_count_per_request and per-dependency error/timeout_rate.
- degraded_response_rate and required_dependency_failure_rate.
- retry_amplification_ratio (total downstream attempts / client requests).

### Security and privacy in plain words
- Propagate caller identity and tenant scope to every branch; the aggregator must not broaden access to data a client is not authorized to see.
- Treat every backend as a distinct trust boundary and validate responses before combining (a compromised backend must not inject unescaped content into the combined response).

### Real-world examples
1. Travel-booking aggregation (flight + hotel + car) is the canonical Chow/S Richardson example where the aggregator also owns bundle policy.
2. E-commerce 'order detail' or 'account dashboard' aggregators combine orders, shipments, invoices, and recommendations from independently owned services.

### Fast interview answers

#### Q1. How do you distinguish an Aggregator from a BFF?

**Answer:** An Aggregator is defined by the *operation*: combining results from multiple services into one response, often with a shared business combination rule. A BFF is defined by *client ownership*: a tailoring layer owned by a specific UI team. A BFF often uses aggregation internally, and an aggregator may serve multiple BFFs. If combination rules diverge by client, move them into client-owned BFFs.

#### Q2. What is your failure policy when 1 of 5 parallel dependencies is down?

**Answer:** I classify each dependency at design time. Required (price, auth, inventory) → fail the request cleanly; optional (reviews, recommendations) → short timeout, circuit breaker, and an explicit 'unavailable' marker in the response. I also enforce a global deadline so an optional dependency can never hold the response past the client's budget.

#### Q3. How do you avoid the aggregator becoming a bottleneck as traffic grows?

**Answer:** Keep it stateless and horizontally scalable, use per-dependency bulkheads and connection pooling, batch downstream lookups, and cache immutable reference data with bounded TTL. Monitor CPU and pool saturation against N+1 region loss, and split aggregators by client/domain when their scaling curves or ownership diverge.

### Mistakes to avoid
- Sequential fan-out when calls are independent.
- Shared unbounded thread pool across all downstream dependencies.
- Accumulating domain business rules in the aggregator until it becomes an unowned orchestration monolith.

### 1-minute sign-off checklist
- [ ] Parallel dispatch with inherited remaining deadline.
- [ ] Per-dependency bulkheads, timeouts, and circuit breakers.
- [ ] Required vs optional classification with explicit degradation contract.
- [ ] End-to-end retry budget and no N+1 downstream calls.
- [ ] Caller identity/tenant scope propagated to every branch.

---

## 11 — Chained Microservices


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** A request traverses a sequence of services where each stage's output is the next stage's input, forming a synchronous call chain.

### Plain-English explanation (read this first)
A request walks through a line of services: A calls B, B calls C, C calls D. Each hop adds network time and another chance to fail. If every hop retries three times, one user click can turn into 3×3×3 = 27 downstream calls. Keep chains short, pass the remaining time budget down the chain, and use events when the next step does not need an immediate answer.

### How it works — step by step
1. Draw the request path and count every synchronous hop.
2. Give each hop a deadline derived from the caller's remaining time.
3. Limit retries to one layer and enforce an end-to-end retry budget (≤10%).
4. Break long chains with async events wherever an immediate reply is not needed.
5. Test tail latency and one-hop failure before shipping.

### Picture
```plaintext
Client -> [A: Auth] -> [B: Validate] -> [C: Reserve] -> [D: Charge]
            |<--- response unwinds with propagated trace + deadline ---|
Each hop: timeout = remaining_deadline - downstream_budget
```
```mermaid
flowchart LR
  CL[Client] --> A[A: Auth]
  A --> B[B: Validate]
  B --> C[C: Reserve]
  C --> D[D: Charge]
  D -.->|compensation on failure| C
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Call chain | A sequence of synchronous service-to-service calls. |
| Hop | One network call between two services. |
| Hop latency | Time spent on one edge, including queueing. |
| Retry amplification | Retries multiplying across layers (3 hops × 3 retries = 27). |
| Deadline propagation | Passing remaining time instead of resetting the clock. |
| Tail latency | The slowest small fraction of requests (p95/p99). |
| Dependency depth | How many services sit behind one entry point. |
| Sync vs async | Waiting for a reply vs firing an event and continuing. |

### Quick comparison

| Dimension | Chained synchronous | Event-driven choreography | Principal call |
|---|---|---|---|
| Latency | Sum of all hops (additive) | Decoupled; user ack fast | Chain only for steps needed in the response |
| Availability | Product of hop availabilities | Each step independent | Short chains; async for long workflows |
| Consistency | Easier to reason about, hard to roll back | Eventually consistent, needs reconciliation | Saga when multi-service commit |
| Debuggability | Linear but wide fan-out of traces | Requires event correlation | Propagate trace context in both |

### Rules you must not break
- No local DB transaction spans a network call to another service.
- Every hop receives and enforces a decreasing deadline.
- Every hop that commits state has a defined compensation if a later hop fails.

### Numbers and limits to remember
- Availability multiplication: 5 hops at 99.9% each → ~99.5% end-to-end; at 99% each → ~95.1%. Every extra hop spends part of the error budget.
- Latency addition: 6 hops at p99=70ms + 3ms network each → ~438ms p99 if uncorrelated; propagate deadlines so slow hops shed early.
- Rule of thumb: keep synchronous chains <=3-4 hops for user-facing latency budgets; longer workflows become sagas/events.

### What breaks in production (and the fix)
- **Deep-chain latency cascade:** One slow hop at the end inflates every upstream service's request duration, filling upstream connection pools and threads. *Fix:* Strict per-hop deadlines, bounded concurrency, and circuit breaking at each hop; fail fast once budget is exhausted.
- **Partial commit without compensation:** Hop C reserves inventory and commits, then Hop D (payment) fails; inventory stays reserved with no cleanup path. *Fix:* Define compensating transactions (release reservation) or convert the workflow to a saga with a coordinator andidempotent compensations.
- **Lost context across hops:** A hop drops traceparent or idempotency key, making retries duplicate charges and incidents untraceable. *Fix:* Enforce context propagation in shared client middleware and contract-test it across all hops.

### What to measure
- end_to_end_chain_p99 and per-hop latency share (flamegraph/trace-based).
- chain_success_rate vs product_of_hop_success_rate (exposes retry/amplification effects).
- deadline_exhausted_count per hop and compensation_triggered_count.
- in_flight_request_count and connection_pool_saturation at each hop.

### Security and privacy in plain words
- Every hop must re-verify authorization on its own resources — trusting 'the previous service authenticated' is a confused-deputy vulnerability, especially if a chain crosses trust zones.
- Use short-lived, audience-scoped tokens or mTLS workload identity per hop; do not forward a broad user credential blindly through every stage.

### Real-world examples
1. Classic order-placement chains (API Gateway → Order → Inventory → Payment → Shipping) illustrate both the clarity of synchronous workflows and the need for sagas when payment fails after inventory is reserved.
2. Netflix and Amazon deliberately cap synchronous chain depth in user-facing paths and push downstream notifications, analytics, and fulfillment into asynchronous event flows.

### Fast interview answers

#### Q1. How do you prevent a slow downstream hop from cascading failure up the chain?

**Answer:** Propagate an absolute deadline from the edge so every hop knows its remaining budget, enforce per-hop timeouts shorter than that budget, cap concurrency with bulkheads, and break the circuit on sustained downstream failures. Upstream services then fail fast and shed work instead of accumulating threads and queues.

#### Q2. When would you convert a synchronous chain into an event-driven saga?

**Answer:** When the workflow spans multiple independent service owners, is long-lived (seconds to hours), involves side effects that cannot be rolled back atomically, or requires high availability independent of downstream outages. Keep only the steps needed to acknowledge the user in the synchronous path and complete the rest via events, with explicit compensations and reconciliation.

#### Q3. How do you ensure a retry at one hop does not double-charge or double-reserve?

**Answer:** Propagate an idempotency key from the edge to every state-changing hop, persist the key with the resulting state in the same transaction, and make handlers deterministic on that key. Combine this with fencing tokens so a stale retried request cannot overwrite newer state.

### Mistakes to avoid
- Holding a database transaction open across a synchronous service call.
- Hard-coded per-hop timeouts that ignore the caller's remaining deadline.
- Chaining 8-10 hops for steps that could be asynchronous or collapsed into one bounded context.

### 1-minute sign-off checklist
- [ ] Synchronous chain depth justified and <=3-4 hops for user-facing paths.
- [ ] Absolute deadline + trace context + idempotency key propagated at every hop.
- [ ] No DB transaction spans a network call; compensations defined.
- [ ] Per-hop timeouts, bulkheads, and circuit breakers configured.
- [ ] Each hop enforces its own authorization on its own resources.

---

## 12 — Event-Driven Architecture (EDA)


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Services publish immutable facts (events) and react to them asynchronously, decoupling producers from consumers in time and topology.

### Plain-English explanation (read this first)
Instead of calling each other directly, services publish facts: 'OrderCreated', 'PaymentReceived'. Interested services react on their own schedule. The publisher does not wait and does not know who is listening. This makes the system loose and easy to extend, but consumers must tolerate duplicate, late, and out-of-order events, and the system becomes eventually consistent.

### How it works — step by step
1. Name facts in past tense as immutable domain events.
2. Publish them atomically with the state change (Transactional Outbox).
3. Let consumers subscribe independently and keep their own read models.
4. Make every consumer idempotent (dedupe by event ID) and order-tolerant where needed.
5. Monitor consumer lag and dead-letter queues as first-class SLIs.

### Picture
```plaintext
Order Service --publish--> [Event Broker / Log] --subscribe--> Inventory Service
        |                      |  partitions by orderId          --> Notification Service
        +-- outbox table ------+                                 --> Analytics / Read Model
                                     retries -> DLQ -> replay
```
```mermaid
flowchart LR
  O[Order Service
+ Outbox] -->|OrderPlaced| B[(Event Broker
partitioned by orderId)]
  B --> I[Inventory Service]
  B --> N[Notification Service]
  B --> V[Read Model Projector]
  I -->|StockReserved| B
  B --> DLQ[Dead Letter Queue]
  DLQ -->|replay| I
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Event | A recorded fact that happened; cannot be changed. |
| Domain event | A business-significant fact inside one bounded context. |
| Integration event | A versioned fact published across service boundaries. |
| Notification event | A lightweight 'something happened' signal. |
| Event-carried state transfer | Event includes enough data so consumers need no callback. |
| Choreography | Services reacting to events without a central controller. |
| Eventual consistency | Reads converge to the latest state after a short delay. |
| Idempotent consumer | Processing the same event twice has the same effect as once. |
| Out-of-order delivery | A later event arriving before an earlier one. |

### Quick comparison

| Dimension | Event-driven | Request/Response (sync) | Principal call |
|---|---|---|---|
| Coupling | Temporal + topological decoupling | Caller needs consumer up | EDA for cross-service propagation |
| Consistency | Eventually consistent; lag measurable | Immediate response | Use sync when user needs immediate truth |
| Failure | Retries, DLQ, replay; no backpressure to publisher | Failure propagates to caller | EDA isolates downstream outages |
| Complexity | Schema evolution, idempotency, observability | Deadlines and chains | Adopt EDA with platform support |

### Rules you must not break
- Events are immutable facts; they are never updated or deleted to 'fix' state (corrections are new events).
- Consumers are idempotent on event_id and tolerant of duplicates and partition-local ordering only.
- Publishing is atomic with state change (Transactional Outbox / CDC), never a bare dual write.

### Numbers and limits to remember
- At-least-once means duplicate rate is non-zero by design; target consumer idempotency hit rate tracked as duplicate_event_total, never assumed zero.
- Consumer lag SLI: end-to-end event-age p99 (publish_timestamp → processed), e.g. target <5s for operational views, minutes for analytics.
- Partition key cardinality: enough keys to spread load (e.g. >=10x consumer parallelism) while preserving per-aggregate order.
- Retention: 7-30 days for operational replay/debugging, longer for audit/compliance; size storage and reprocessing cost accordingly.

### What breaks in production (and the fix)
- **Dual-write inconsistency:** Service commits DB then publishes to broker; a crash between them loses the event or publishes a phantom event. *Fix:* Transactional Outbox + CDC/Polling Publisher so the event is committed in the same DB transaction as the state.
- **Poison event blocks a partition:** One malformed event fails repeatedly, halting all later events on that partition. *Fix:* Retry with bounded backoff, then route to DLQ with context; alert and provide replay tooling after fixing the consumer.
- **Unbounded consumer lag:** A slow consumer falls hours behind; read models show stale data and replay takes too long. *Fix:* Autoscale consumers by lag, partition for parallelism, monitor freshness SLIs, and optimize/idempotently batch processing.

### What to measure
- consumer_lag and end_to_end_event_age_p99 per consumer group (freshness SLI).
- publish_rate, consume_rate, duplicate_event_total, dlq_event_total.
- event_schema_violation_total (registry compatibility failures).
- replay_duration and events_replayed_total (operational maturity metric).

### Security and privacy in plain words
- Events often carry PII; either publish minimal references (notification pattern), encrypt at rest with scoped keys, and enforce topic-level ACLs so consumers only read topics they are authorized for.
- Events are immutable audit evidence — protect the log with tamper-evident storage/retention policies and include actor/tenant provenance in event headers.

### Real-world examples
1. Kafka-based event backbones at LinkedIn, Uber, and Netflix propagate domain events to dozens of downstream consumers, using partitioned logs by entity ID and consumer groups for independent scaling.
2. Transactional Outbox + Debezium CDC is the standard production pairing to make DB commit and event publication atomic without 2PC.

### Fast interview answers

#### Q1. Is 'exactly-once delivery' achievable with Kafka?

**Answer:** No — brokers offer at-least-once (or at-most-once) delivery. Exactly-once *effects* are achieved end-to-end by combining at-least-once delivery with idempotent consumers that deduplicate on event_id and atomically commit state and offsets. Kafka transactions help within Kafka, but external databases and side effects (emails, payments) still require idempotency keys and reconciliation.

#### Q2. How do you handle ordering when events for one entity arrive out of order across partitions?

**Answer:** Partition by the aggregate ID so all events for one entity land in the same partition and are consumed in order. Where global cross-entity ordering matters, include entity version numbers and reject/applied-in-order buffering with watermarks, or accept eventual consistency with reconciliation against the source of truth. Avoid assuming global ordering from a distributed log.

#### Q3. How do you evolve an event schema without breaking existing consumers?

**Answer:** Use a schema registry with backward/forward compatibility rules: only additive optional fields, no renaming or type changes, and versioned topics or event types for breaking changes. Keep old versions consumable during a deprecation window, and test consumers against historical fixtures before retiring a version.

### Mistakes to avoid
- Publishing events with a bare DB-write-then-publish (dual write) and no outbox.
- Treating events as commands (telling a specific service what to do) and creating hidden orchestration coupling.
- Assuming global ordering or exactly-once delivery from the broker.

### 1-minute sign-off checklist
- [ ] Events modeled as immutable facts with id, type, version, occurred_at, provenance.
- [ ] Atomic publish via Transactional Outbox + CDC/poller.
- [ ] Consumers idempotent on event_id with DLQ and replay tooling.
- [ ] Partition key chosen for per-aggregate ordering and parallelism.
- [ ] Schema registry compatibility rules and consumer lag/freshness alerts active.

---

## 13 — Messaging (Message Queue / Broker)


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Asynchronous message exchange through a broker that buffers, routes, and retries messages between producers and consumers.

### Plain-English explanation (read this first)
A message broker is a post office for services. A producer drops a message into a queue or topic; the broker stores it safely until a consumer collects it. If the consumer is slow or offline, messages accumulate instead of crashing the producer. You must choose delivery semantics and make consumers idempotent, because most real systems are at-least-once.

### How it works — step by step
1. Choose queue (one consumer group processes each message) vs topic (many subscribers).
2. Set a partitioning key so related messages stay in order (e.g. order_id).
3. Producer publishes with acks=all and an idempotent producer where supported.
4. Consumer processes, then commits the offset only after durable side effects succeed.
5. Route poison messages to a dead-letter queue and alert on consumer lag.

### Picture
```plaintext
Producer --send--> [Exchange/Topic] --> [Queue per consumer group] --pull--> Consumer
                            |                    |                       |
                            |                    +-- retry queue --------+-> DLQ
                     durable storage + ack/nack + visibility timeout
```
```mermaid
flowchart LR
  P[Producer] -->|publish| E[Exchange / Topic]
  E --> Q1[Queue: Group A]
  E --> Q2[Queue: Group B]
  Q1 --> C1[Consumer A]
  Q2 --> C2[Consumer B]
  Q1 -->|max retries| DLQ[Dead Letter Queue]
  DLQ -->|inspect/replay| OPS[Operator Tooling]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Broker | The server that stores and forwards messages. |
| Queue | A buffer where competing workers share the work. |
| Topic | A named stream that multiple consumer groups can read. |
| Partition | An ordered sub-log within a topic. |
| Offset | A consumer's position in a partition. |
| Consumer group | Workers that split partitions among themselves. |
| Acknowledgment | Confirmation that a message was processed. |
| Dead-letter queue | Where messages that keep failing go for inspection. |
| At-most-once | May drop messages, never redelivers. |
| At-least-once | Redelivers until acknowledged, so duplicates happen. |
| Consumer lag | How far behind the consumer is from the latest message. |
| Backpressure | Slowing the producer when the consumer/broker is full. |

### Quick comparison

| Pattern | Work Queue | Pub/Sub Topic Log | Principal call |
|---|---|---|---|
| Delivery | One message → one worker | One message → every subscription | Work sharing vs event fan-out |
| Ordering | Per-queue FIFO only if single consumer | Per-partition key order | Key by entity for order |
| Replay | Limited (messages consumed/removed) | Full log replay by offset | Log wins for rebuilding projections |
| Backpressure | Queue depth grows; throttle producer | Lag per consumer group | Bound depth by latency budget |

### Rules you must not break
- Messages are acked only after all side effects are durably committed (or committed atomically with ack).
- Consumers are idempotent; redelivery is normal, not an error condition.
- Every queue has a bounded depth policy, a retry limit, and a monitored DLQ.

### Numbers and limits to remember
- Queue depth sizing: at 5,000 msg/s with a 30s max tolerable wait, bound depth around 150,000 messages; deeper queues violate the latency SLO even if nothing is lost.
- Visibility timeout should exceed 3-5x p99 consumer processing time to reduce speculative duplicate processing while keeping recovery fast.
- Retry policy example: 3-5 retries with exponential backoff + jitter (e.g. 1s, 5s, 30s, 2m), then DLQ with alert on any new DLQ entry for business-critical messages.

### What breaks in production (and the fix)
- **Poison message:** One malformed message crashes consumers in a loop or blocks a FIFO queue. *Fix:* Validate schema at ingress, bound retries, route to DLQ with diagnostic context, and replay after fixing.
- **Unbounded queue growth:** Consumers are slower than producers for hours; memory/disk fills or messages expire, turning a slowdown into data loss. *Fix:* Autoscale consumers on queue depth/lag, enforce depth-based producer throttling, and set message TTL with expiry alerts.
- **Ack before commit:** Consumer acks on receipt then crashes before writing the DB; the message is lost forever. *Fix:* Commit state first (or outbox-style atomic commit), then ack; make handling idempotent for the inevitable redelivery.

### What to measure
- queue_depth and queue_age_oldest_message (the real latency/risk SLI).
- message_rate in/out, redelivery_count, dlq_count, and expired_message_total.
- consumer_processing_p99 and consumer_instance_count vs lag.
- end_to_end_message_age_p99 from enqueue timestamp to side-effect completion.

### Security and privacy in plain words
- Broker topics/queues require per-service ACLs (produce/consume only on authorized destinations) and TLS/mTLS in transit; encryption at rest for message payloads.
- Avoid putting secrets or unredacted PII in message bodies; use references where possible and apply field-level redaction for dead-letter inspection.

### Real-world examples
1. RabbitMQ exchanges/queues are widely used for work distribution and complex routing; Apache Kafka and AWS SQS/SNS are common for high-throughput logs and managed queues respectively.
2. Order-fulfillment systems typically use a queue for 'process payment' work sharing and a topic for 'OrderPlaced' fan-out to inventory, notifications, analytics, and fraud.

### Fast interview answers

#### Q1. When do you choose a message queue over a log/event stream?

**Answer:** Choose a work queue (SQS/RabbitMQ) when you need competing consumers to share a unit of work and messages can be removed after processing, with simple per-message retries/DLQ. Choose a partitioned log (Kafka) when you need fan-out to many independent consumer groups, high throughput, ordered-per-key events, and replay/rebuilding of state. Queues are simpler for command/task distribution; logs win for event propagation and auditability.

#### Q2. How do you prevent duplicate processing when the broker guarantees at-least-once?

**Answer:** Make the consumer idempotent: persist a unique message/event ID with the resulting state in the same transaction, so redelivery is a no-op. Use visibility timeouts longer than p99 processing to reduce in-flight duplicates, but never rely on timing for correctness.

#### Q3. What happens when the queue backs up during an outage?

**Answer:** That is the intended buffer — up to the queue's depth budget. Monitor oldest-message age against the SLO, autoscale consumers, shed or throttle lower-priority producers, and if the backlog exceeds recovery capacity, switch to explicit degradation rather than silently accumulating hours of stale work.

### Mistakes to avoid
- Treating messaging as exactly-once without idempotent consumers.
- Using an unbounded queue as a substitute for capacity planning.
- Leaving DLQs unmonitored or acking before committing side effects.

### 1-minute sign-off checklist
- [ ] Queue vs topic/log semantics match work-sharing vs fan-out requirement.
- [ ] Consumer idempotency keyed on message/event ID.
- [ ] Visibility timeout > p99 processing; bounded retries + monitored DLQ.
- [ ] Queue depth bounded by Little's Law latency budget with producer throttling.
- [ ] Per-destination ACLs, TLS, and payload PII review done.

---

## 14 — Remote Procedure Invocation (RPC / REST / gRPC)


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Synchronous request/response calls where one service invokes an operation on another over the network as if it were a local call.

### Plain-English explanation (read this first)
Service A calls a function in Service B over the network as if it were local. REST uses URLs and HTTP verbs; gRPC uses typed Protobuf contracts and HTTP/2 for speed. It feels simple, but the network can fail, stall, or lose the reply — so callers still need timeouts, bounded retries, idempotency keys for writes, and versioned contracts.

### How it works — step by step
1. Define a versioned contract (OpenAPI for REST, .proto for gRPC).
2. Generate typed client/server stubs and run consumer-driven contract tests.
3. Set connection and request timeouts plus a deadline propagated from the caller.
4. Retry only transient errors with jitter; add Idempotency-Key on side-effecting calls.
5. Publish compatible changes first (expand), migrate clients, then remove old fields (contract).

### Picture
```plaintext
Caller Service --[timeout + deadline + trace + idempotency-key]--> Callee Service
                       |                                          |
                       +<--- response / error (may be lost) ------+
  Contract: OpenAPI/Protobuf + schema registry + consumer-driven tests
```
```mermaid
flowchart LR
  A[Caller Service
Client SDK + Deadline] -->|HTTP/2 gRPC or REST| B[Callee Service
Server Handler]
  B --> C[(Private DB)]
  A -.->|timeout / retry with jitter| A
  A -.->|circuit breaker| B
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| RPC | Calling a remote function as if it were a local method. |
| REST | Resource-oriented HTTP style using verbs and URLs. |
| gRPC | High-performance RPC over HTTP/2 with Protobuf. |
| Protobuf | Compact binary schema-based serialization. |
| Stub | Generated client code that hides the network call. |
| Serialization | Converting objects to bytes for transmission. |
| Contract | The agreed schema and error semantics between services. |
| Idempotency-Key | A client token so a retried write executes only once. |
| Network fallacy | Assuming the network is reliable, free, and instantaneous. |
| Backward compatibility | New server works with old clients. |

### Quick comparison

| Dimension | gRPC / Protobuf | REST / JSON | Principal call |
|---|---|---|---|
| Performance | Binary, HTTP/2 multiplexing; low overhead | Text, easier caching/CDN | gRPC for internal low-latency/high-QPS |
| Contract | Strict .proto + codegen | OpenAPI, more loosely enforced | gRPC reduces schema drift |
| Debuggability | Needs tooling for binary payloads | curl-readable | REST friendlier externally |
| Streaming | Native bi-directional streaming | SSE / chunked only | gRPC for streaming workflows |

### Rules you must not break
- Every call has a deadline propagated from the initiator and a timeout strictly less than it.
- Every state-changing operation carries an idempotency key accepted and persisted by the callee.
- Contracts are versioned and backward-compatible; consumers are verified by contract tests.

### Numbers and limits to remember
- Serialization: Protobuf is typically 3-10x smaller and faster to encode/decode than JSON, reducing p99 latency on high-QPS internal hops.
- Retry budget: with 3 retries and full jitter, expected attempts ≈1.1-1.3x under normal conditions but can spike under failures — cap retries to <=10% of request volume.
- Timeout setting: callee timeout should be ~p99.9 of its own work + network headroom, and caller's deadline must exceed the full chain budget.

### What breaks in production (and the fix)
- **Ambiguous timeout / duplicate side effects:** Caller times out after callee committed; retry duplicates the payment or shipment. *Fix:* Idempotency-key store with atomic result persistence; return cached result on duplicate key.
- **Retry amplification:** Several hops retry independently during a brownout, turning a 5% error rate into full saturation. *Fix:* End-to-end retry budget, full jitter, circuit breakers, and disable retries for non-idempotent calls.
- **Schema drift:** Provider renames a field; consumers fail at runtime despite passing unit tests. *Fix:* Consumer-driven contract tests, schema registry compatibility checks, and expand/contract rollout.

### What to measure
- rpc_p99_latency and error_rate by method, caller, and callee version.
- deadline_exhausted_rate, retry_count_per_request, and idempotency_conflict_rate.
- circuit_breaker_open_total and bulkhead_rejection_count.
- contract_test_pass_rate and schema_compatibility_violations in CI.

### Security and privacy in plain words
- Internal RPC must use mTLS with workload identity (SPIFFE) and method-level authorization — internal network location is not an authentication mechanism.
- Validate all inputs at the callee boundary (never trust internal callers) and propagate audit context (actor, tenant, trace) in signed headers/metadata.

### Real-world examples
1. Google's Stubby and its open successor gRPC were built for high-throughput internal RPC with deadlines, cancellation, and typed contracts across thousands of services.
2. Uber and Netflix use gRPC/Protobuf for latency-sensitive internal hops while exposing REST/GraphQL at the external edge for client flexibility.

### Fast interview answers

#### Q1. Why is 'remote procedure call' a dangerous abstraction?

**Answer:** Because it hides eight failure modes behind a function call: partial failure, network latency, timeouts, retries, ordering, serialization/schema drift, backpressure, and security boundaries. A local call either returns or throws; an RPC can execute and lose the response, or retry and duplicate side effects. Principal design makes these explicit via deadlines, idempotency keys, contracts, and circuit breakers.

#### Q2. How do you decide between REST and gRPC for a new internal service?

**Answer:** I look at the workload and consumers: high-QPS, low-latency, strongly-typed internal links with streaming benefit from gRPC/Protobuf; externally-facing APIs, browser consumers, and cacheable resource-oriented reads favor REST/JSON. I also weigh team tooling and debuggability. Either way, deadlines, mTLS, contract tests, and idempotency are mandatory.

#### Q3. A caller got a timeout on a 'create payment' RPC, but the payment succeeded. How do you design against this?

**Answer:** Require the caller to generate an idempotency key before the call; the callee stores the key atomically with the created payment and returns the same payment ID on any retry with that key. The caller can then safely retry or query by key. I'd also ensure the callee's commit and outbox event happen in one transaction so downstream effects match the retry outcome.

### Mistakes to avoid
- Treating RPC as a transparent local function call with no deadlines or idempotency.
- Retrying non-idempotent operations without an idempotency key.
- Sharing generated server/client model classes directly with the database schema (leaking internal storage contracts).

### 1-minute sign-off checklist
- [ ] Contract-first API with compatibility checks and consumer-driven tests.
- [ ] Absolute deadline propagated; per-call timeout < deadline.
- [ ] Idempotency key persisted atomically for all state-changing operations.
- [ ] Bounded retries with jitter, circuit breaker, and bulkhead.
- [ ] mTLS workload identity and method-level authorization.

---

## 15 — Shared Kernel


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Two bounded contexts jointly own a small, explicitly agreed-upon subset of the domain model and its code.

### Plain-English explanation (read this first)
Two closely cooperating teams jointly own a very small piece of shared code — for example a Money value object or an identifier format. Because both teams change it together, every change needs joint review. Keep it tiny: as soon as business entities end up in the shared kernel, every change becomes a negotiation between teams.

### How it works — step by step
1. Identify a small, stable concept both contexts truly share (value objects, ID specs).
2. Write a joint ownership contract naming reviewers and test obligations.
3. Keep business entities and volatile rules out of the shared package.
4. Version it and run both teams' test suites before any release.
5. Prefer duplication or an ACL when joint review becomes a bottleneck.

### Picture
```plaintext
Context A [Pricing] ----+
                        +--> [Shared Kernel: Money, Currency, OrderId spec]
                        |      joint ownership + change review
Context B [Billing] ----+
```
```mermaid
flowchart LR
  A[Pricing Context] --> K[(Shared Kernel
Money / Currency / IDs)]
  B[Billing Context] --> K
  K -.->|joint owners: Team A + Team B| G[Change Agreement / CI Review]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Shared Kernel | A small model jointly owned by two bounded contexts. |
| Joint ownership | Both teams must approve changes to the shared code. |
| Value object | An immutable object defined by its values, like Money(10,'USD'). |
| Change review | Mandatory review by all owning teams before release. |
| Semantic drift | Two copies of a concept slowly diverging in meaning. |
| Bounded context boundary | The line where one model's meaning stops. |
| Tiny core | The discipline of keeping shared code minimal. |
| ACL alternative | Use a translator when you cannot co-own the model. |

### Quick comparison

| Pattern | Shared Kernel | Anti-Corruption Layer | Published Language | Principal call |
|---|---|---|---|---|
| Model coupling | Joint ownership of small subset | Independent models + translation | Shared event/schema contract | Kernel only for tight, stable agreement |
| Governance | High (joint review) | Low (one-sided translation) | Medium (schema registry) | Cost of governance vs duplication |
| Scales to | 2-3 closely aligned contexts | Any number of legacy/foreign contexts | Many event consumers | Choose per relationship |

### Rules you must not break
- Shared code is small, stateless, and free of business workflow or persistence.
- Changes require review/approval from every owning team before release.
- Shared types are immutable value objects/specs, never mutable cross-service entities.

### Numbers and limits to remember
- Size guardrail: a shared kernel should be measured in hundreds of lines / a handful of value objects; if it grows past a few thousand lines or multiple packages, split it.
- Ownership guardrail: <=2-3 teams; with more teams, consensus cost dominates and a Published Language or ACL is healthier.
- Change cadence: kernel changes should be rare (e.g. <1/month); frequent changes indicate the contexts actually have different models.

### What breaks in production (and the fix)
- **Kernel becomes a shared domain library:** Every team adds its entities and helpers to 'common'; any change requires all services to redeploy and test. *Fix:* Enforce scope limits via CODEOWNERS, architecture tests, and a strict rule: value objects and IDs only.
- **Unequal ownership:** One team effectively maintains the kernel while the other consumes and blocks changes without contributing. *Fix:* Require active co-ownership and review SLAs, or convert to Customer/Supplier / ACL.
- **Breaking change ships:** A field type changes in the kernel; one context discovers it in production. *Fix:* Semantic versioning, additive-only changes, consumer contract tests in kernel CI, and staged rollout.

### What to measure
- shared_kernel_public_surface_size (LOC/types exported) — guard against bloat.
- kernel_change_review_latency and cross_team_build_breakages.
- consumer_version_skew (% services on latest compatible kernel version).
- kernel_change_frequency — high frequency signals misplaced shared model.

### Security and privacy in plain words
- Because kernel code is imported into multiple services' process memory, a vulnerability or malicious change has a wide blast radius; require signed releases, pinned digests, and mandatory two-team review.
- Keep secrets, credentials, and environment-specific configuration out of shared artifacts.

### Real-world examples
1. DDD literature (Eric Evans) uses two teams sharing a 'Ledger/Accounting' kernel as the canonical example: tightly aligned contexts with a joint change agreement reduce duplication without merging contexts.
2. Multi-service fintech platforms commonly share a small `Money`/`Currency`/rounding kernel so pricing, billing, and settlement cannot disagree on arithmetic, while keeping their own aggregates private.

### Fast interview answers

#### Q1. How is a Shared Kernel different from a common/shared library?

**Answer:** A common library is technical code (logging, HTTP, telemetry) with one owner and broad reuse. A Shared Kernel is *domain* code with *joint* ownership by a small number of bounded contexts and an explicit governance agreement. Both can rot, but a Shared Kernel rots specifically when the shared domain concepts diverge and one team's semantics get imposed on another.

#### Q2. When would you refuse a request to put something in the Shared Kernel?

**Answer:** When it is an entity with a lifecycle, contains business policy specific to one context, touches persistence, requires frequent change, or more than 2-3 teams need it. Those cases call for duplication (cheap), an ACL (if foreign semantics), or a Published Language (for event contracts).

#### Q3. How do you keep deployment independence when two services share kernel code?

**Answer:** Publish the kernel as a versioned artifact with strict backward compatibility; each service pins its version and upgrades independently within a deprecation window. Contract/compatibility CI tests run against known consumers before a kernel release, so no lockstep deploy is required.

### Mistakes to avoid
- Using 'Shared Kernel' as a justification for a giant shared domain model library.
- Allowing one team to unilaterally change kernel semantics that another context depends on.
- Sharing persistent entities or database access through the kernel.

### 1-minute sign-off checklist
- [ ] Shared surface limited to immutable value objects, IDs, and universal rules.
- [ ] Joint ownership with CODEOWNERS from all participating teams.
- [ ] Semantic versioning, additive-only changes, and consumer contract tests.
- [ ] Scope and exit criteria documented (size/team-count/change-frequency triggers).
- [ ] No entities, business workflows, or persistence in the kernel.

---

## 16 — Published Language


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Contexts communicate through a well-documented, versioned, shared integration language (schema/events/API contract) rather than ad-hoc translation.

### Plain-English explanation (read this first)
Instead of every pair of services inventing its own private translation, agree on one documented, versioned language for integration — a shared event schema or API contract. Everyone publishes and consumes that language, often enforced by a schema registry. Think of ISO 20022 in banking or Avro/Protobuf schemas with compatibility checks in CI.

### How it works — step by step
1. Define the shared schema in a registry (Protobuf, Avro, JSON Schema, AsyncAPI).
2. Enforce compatibility rules in CI (add optional fields, never remove/rename required ones).
3. Publish schema versions and a deprecation window for consumers.
4. Translate internal domain events into published integration events at the boundary.
5. Track which consumers still use old versions before deleting them.

### Picture
```plaintext
Context A --translate--> [Published Language v2: Protobuf/OpenAPI/AsyncAPI + Registry] <--translate-- Context B
                                         ^ owned by domain council / schema registry
                          additive evolution + deprecation window + compatibility CI
```
```mermaid
flowchart LR
  A[Context A
Internal Model] --> TA[Translator A]
  TA --> PL[(Published Language
Versioned Schema Registry)]
  PL --> TB[Translator B]
  TB --> B[Context B
Internal Model]
  PL --> TC[Translator C]
  TC --> C[Context C]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Published Language | One documented, versioned format for cross-context exchange. |
| Schema registry | A service that stores and validates schemas. |
| Integration event | A public fact shaped for consumers, not internal state. |
| Backward compatibility | Old consumers keep working with new producers. |
| Forward compatibility | New consumers tolerate older producer payloads. |
| Open Host Service | A well-documented protocol offered to many consumers. |
| Deprecation window | Announced period before an old version is removed. |
| Translator | Code that maps private domain events to public events. |

### Quick comparison

| Pattern | Published Language | Point-to-point ACLs | Shared Kernel | Principal call |
|---|---|---|---|---|
| Many consumers | One contract, N translators | N custom adapters | Joint governance gets costly | Published Language wins at many-to-many |
| Internal autonomy | High (local models + translation) | High | Low (shared model) | Prefer when contexts diverge |
| Governance | Registry + schema ownership | Per-pair ownership | Joint team ownership | Budget for governance either way |
| Standards fit | ISO 20022, FHIR, GS1 | Legacy/one-off systems | Tight 2-team alignment | Adopt industry standards where available |

### Rules you must not break
- The published contract is versioned and backward-compatible within its deprecation window.
- No context's internal schema is exported directly as the published language without a translation boundary.
- Every schema change is validated against registered consumers before release.

### Numbers and limits to remember
- Consumer impact: N contexts × M concepts with point-to-point ACLs is O(N²) adapters; a published language reduces integration maintenance toward O(N).
- Deprecation window: typically 2-3 release cycles or 3-6 months for external partners; shorter internally with automated compatibility CI.
- Compatibility rule: additive optional fields only within a major version; breaking changes require a new major version/topic and a migration plan.

### What breaks in production (and the fix)
- **Internal model leaked into the standard:** One team publishes its internal DB column names and status codes as the 'standard'; every consumer becomes coupled to that team's implementation. *Fix:* Design the published language around stable domain concepts, reviewed by consumer representatives, not the producer's schema dump.
- **Unversioned breaking changes:** A field is renamed in place; downstream consumers break silently or at deploy time. *Fix:* Enforce registry compatibility checks in CI; breaking changes require a new version with a sunset timeline.
- **Governance vacuum:** Everyone publishes schemas, nobody owns deprecation; dozens of incompatible v1/v2/v3 contracts coexist. *Fix:* Establish a clear owner and a schema catalog with lifecycle states (draft/active/deprecated/retired).

### What to measure
- schema_compatibility_violations_blocked_in_ci (should be the place changes are caught).
- consumer_version_adoption_rate and deprecated_version_traffic_percentage.
- published_contract_change_lead_time and consumer_breakage_incidents.
- documentation/catalog_coverage (% of published schemas with owner, version, and deprecation policy).

### Security and privacy in plain words
- Published schemas often cross organizational boundaries; validate incoming payloads strictly against the registered schema at every edge and reject unknown/oversized fields to prevent injection or mass-assignment.
- Do not include sensitive internal identifiers or PII in a broadly published event language; use opaque references and topic/field-level access control.

### Real-world examples
1. ISO 20022 in payments and FHIR in healthcare are industry-scale Published Languages: independent organizations exchange messages using a governed standard while keeping internal models private.
2. Large e-commerce platforms publish a canonical `OrderPlaced`/`ShipmentDelivered` event schema in a registry so analytics, fulfillment, notifications, and partners integrate without bespoke adapters per team.

### Fast interview answers

#### Q1. When do you choose Published Language over an Anti-Corruption Layer?

**Answer:** With one or two consumers and a legacy upstream, an ACL is simpler and cheaper. When many independent contexts (or external partners) need the same concepts, N custom ACLs become O(N²) maintenance; a governed Published Language with a schema registry scales to many-to-many integration. I also favor it when an industry standard already exists.

#### Q2. How do you evolve a published language without breaking consumers?

**Answer:** Registry-enforced compatibility: additive optional fields within a major version, no renames or type narrowing, consumer-driven contract tests in CI, versioned topics/paths for true breaking changes, and a published deprecation window with traffic monitoring until old versions reach zero.

#### Q3. Does a Published Language mean every service must use the same internal model?

**Answer:** No — that is the Shared Kernel or canonical-data-model mistake. The published language is only the *integration* contract; each bounded context translates to and from it at its boundary and keeps its own ubiquitous language and invariants internally.

### Mistakes to avoid
- Publishing raw internal database schemas as the integration contract.
- Making unversioned, incompatible changes to a widely consumed schema.
- Creating a published language with no owner, catalog, or deprecation policy.

### 1-minute sign-off checklist
- [ ] Contract stored in a registry with versioning and enforced compatibility rules.
- [ ] Named owner and documented change/deprecation process.
- [ ] Translation at each context boundary; internal models remain private.
- [ ] Consumer contract tests gate every schema change in CI.
- [ ] Deprecated-version traffic monitored until retirement.

---

## 17 — Database per Service


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Each microservice exclusively owns its own datastore (schema or instance), so no other service can directly read or write its tables.

### Plain-English explanation (read this first)
Every service owns its own database or private schema. No other service may read or write those tables directly — it must call the API or subscribe to events. That is what makes independent deploys safe: renaming a column cannot break another team. The trade-off is that cross-service queries and transactions need other patterns, such as API Composition or Saga.

### How it works — step by step
1. Give each service its own credentials with access only to its private schema.
2. Run schema migrations inside that service's own deploy (expand/contract).
3. Forbid cross-service table grants in CI and review database permissions quarterly.
4. Publish events or read-only APIs for other teams' data needs.
5. Use Saga for cross-service workflows and Materialized Views for cross-service reads.

### Picture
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

### Key concepts & terms (mini glossary)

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

### Quick comparison

| Dimension | Database per Service | Shared Database | Principal call |
|---|---|---|---|
| Autonomy | Independent schema, deploy, scaling | Schema coupled across teams | Per-service wins at scale/team count |
| Cross-service query | Composition / Materialized View | Simple SQL JOIN | Shared DB wins only for simple, low-scale reads |
| Transactions | Saga + outbox + reconciliation | ACID across tables | Use shared DB when invariants are genuinely atomic |
| Operations | N stores to back up/monitor/secure | One store to operate | Invest in platform automation first |

### Rules you must not break
- No service other than the owner holds write credentials to a datastore/schema.
- Schema changes are backward-compatible across the rolling-deploy window (expand/contract).
- Every cross-service data need is served by an API or published event, never a direct table read.

### Numbers and limits to remember
- Ownership audit target: 0 cross-service writable grants; alert on any new grant outside the owning service's role.
- Migration window: every schema change must be compatible for at least the duration of a rolling deploy + one rollback (typically 30-60 minutes, often 1-2 releases).
- Operational scaling heuristic: each additional datastore adds backup, monitoring, patching, and capacity-planning toil — justify a new engine per service with a measured access-pattern need, not novelty.

### What breaks in production (and the fix)
- **Shared DB creeping back:** A new feature needs a quick join, so a second service is granted read access to another's tables; soon writes follow and boundaries dissolve. *Fix:* Enforce credentials/network policy, provide API Composition/views as the sanctioned alternative, and review exceptions in ADRs.
- **Split database at the wrong seam:** Two services share one aggregate's invariants but get separate DBs, forcing constant sagas and compensation for what should be a local transaction. *Fix:* Align database boundaries to aggregates/bounded contexts; merge services when atomic invariants are inseparable.
- **Operational sprawl:** 50 services each run a bespoke DB with ad-hoc backups, no standard monitoring, and unknown cost. *Fix:* Provide self-service, standardized DB provisioning with automated backups, PITR, metrics, and capacity alerts.

### What to measure
- cross_service_db_grant_count (must be zero) and schema_drift_violations.
- per-store backup_success_rate, restore_test_age, storage growth, and connection_pool_saturation.
- saga_compensation_rate and outbox_lag (cross-service consistency health).
- query_fanout_count and materialized_view_freshness_lag.

### Security and privacy in plain words
- Per-service credentials and network policies limit lateral movement: a compromised service cannot read other domains' data directly.
- Data classification follows the owning service: encryption at rest, KMS key scoping, PII minimization, and audit logging are enforced per store according to the sensitivity of that domain.

### Real-world examples
1. Chris Richardson's Microservices Patterns positions Database per Service as the foundation of loose coupling, with Saga, API Composition, and CQRS/Materialized View as the necessary companion patterns.
2. Amazon and Netflix famously moved away from shared databases to service-owned stores, accepting eventual consistency and investing heavily in tooling for backups, schema migrations, and reconciliation.

### Fast interview answers

#### Q1. Should every microservice have its own physical database server?

**Answer:** No — the requirement is exclusive ownership, not a separate server. Separate schemas/databases with service-only credentials on a shared managed cluster satisfy ownership while reducing operational cost; use separate instances when isolation, scaling, compliance, or blast radius demands it. What violates the pattern is shared writable tables or another team controlling your schema.

#### Q2. How do you handle a query that joins data from three services?

**Answer:** Start with API Composition if volume is modest and freshness matters — fetch each service's data in parallel by ID and join in memory. If the query is high-QPS, needs cross-service sorting/pagination, or has multiple joins, build a Materialized View updated from domain events (CQRS) and query that single store.

#### Q3. When is a shared database the right call despite the pattern?

**Answer:** When two components are actually one bounded context with inseparable atomic invariants (e.g. double-entry ledger debit/credit), or in an early-stage system where the overhead of distribution is not yet justified. Prefer starting with a modular monolith sharing one DB and splitting data ownership when the domain and team boundaries become clear.

### Mistakes to avoid
- Granting read/write access to another service's tables 'temporarily' for a feature.
- Splitting a single aggregate's atomic invariants across two databases.
- Choosing a novel database engine per service without platform support for operations and backups.

### 1-minute sign-off checklist
- [ ] Exclusive service credentials; zero cross-service writable grants.
- [ ] Storage engine chosen per access pattern with platform support.
- [ ] Expand/contract migration policy rolling-deploy safe.
- [ ] Saga/outbox for cross-service writes; composition or views for queries.
- [ ] Automated backup, PITR, restore drills, and capacity alerts per store.

---

## 18 — Saga


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Maintain consistency across multiple services with a sequence of local transactions and compensating actions, instead of a distributed 2PC transaction.

### Plain-English explanation (read this first)
You cannot use one ordinary database transaction across three services' separate databases. A Saga breaks the job into a chain of local transactions. If a later step fails, you run compensating actions to reverse the business effect — refund the payment, release the inventory. Compensation is a new business operation, not a database rollback, so you must design it carefully.

### How it works — step by step
1. Break the workflow into local transactions, each committed in one service's DB.
2. Give every step an idempotency key and a durable saga state record.
3. Choose choreography (events) for simple flows or orchestration for complex visibility.
4. Define explicit compensating actions for every step that can fail afterward.
5. Add a reconciliation sweep for stuck sagas and alert on compensation rate.

### Picture
```plaintext
Orchestrator (or event chain):
  T1 Order Service: create PENDING        -> C1 cancel order
  T2 Inventory: reserve stock             -> C2 release stock
  T3 Payment: authorize card              -> C3 void/refund authorization
  T4 Shipping: create shipment            -> C4 cancel shipment
On T3 failure: run C2 then C1 (reverse order), mark saga FAILED + alert
```
```mermaid
flowchart LR
  CO[Saga Orchestrator
state machine] -->|T1| O[Order Service]
  CO -->|T2| I[Inventory Service]
  CO -->|T3| P[Payment Service]
  O -->|ok/fail| CO
  I -->|ok/fail| CO
  P -->|ok/fail| CO
  CO -->|C2 release| I
  CO -->|C1 cancel| O
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Local transaction | A normal ACID commit inside one service's database. |
| Compensation | A new business action that undoes a prior step's effect. |
| Orchestration Saga | A central coordinator tells each step what to do next. |
| Choreography Saga | Services react to events with no central controller. |
| Saga log / state | Durable record of which steps succeeded or failed. |
| Idempotent step | Re-running a step produces the same result. |
| Forward recovery | Retrying forward instead of compensating when safe. |
| 2PC | Two-phase commit: atomic but blocking, rarely used across services. |
| Reconciliation | A background job that finds and fixes stuck workflows. |

### Quick comparison

| Dimension | Saga (Orchestration) | Saga (Choreography) | 2PC / XA | Principal call |
|---|---|---|---|---|
| Workflow visibility | Explicit state machine | Implicit in event handlers | Atomic but blocking | Orchestration for complex flows |
| Coupling | Coordinator knows steps | Services know events | Tight transactional coupling | Avoid 2PC across autonomous services |
| Failure handling | Central compensation logic | Distributed handlers | Automatic rollback | Saga compensations are business logic |
| Scalability | High; no global locks | High | Low; locks held across network | Saga for distributed scale |

### Rules you must not break
- Each saga step is a local ACID transaction in one service; no 2PC across services.
- Every step and compensation is idempotent on saga_id + step_id.
- Saga state is durable and recoverable; failures drive either forward retries or reverse compensations to a terminal state.

### Numbers and limits to remember
- Inventory reservation TTL example: 10-15 minutes — long enough for payment authorization (typically <2s p99), short enough that abandoned carts release stock quickly.
- Payment authorization vs capture: authorize (hold funds, reversible via void) before final fulfillment; capture only after all prerequisites succeed, reducing refund rate.
- Saga step budget: keep compensatable window short; each additional step multiplies the state combinations to test — target <=5-7 steps per saga with explicit state transition tests.

### What breaks in production (and the fix)
- **Compensation fails:** Release-stock or void-payment fails due to a downstream outage, leaving partial state (orphaned reservation or captured funds). *Fix:* Make compensations retryable with durable queueing, add expiry/TTL on holds, and provide reconciliation jobs + human escalation for un-compensatable states.
- **Duplicate saga execution:** Coordinator retries a command after a response was lost; inventory is reserved twice or payment captured twice. *Fix:* Idempotency keys persisted atomically with each step's result; dedupe on (saga_id, step_id).
- **Dirty read / oversell:** Two sagas read the same available stock before either reserves it and both proceed. *Fix:* Reservation with conditional update (`UPDATE stock SET available = available - 1 WHERE available >= 1`), optimistic version checks, and short TTL holds.

### What to measure
- saga_success_rate, saga_duration_p99, and terminal_state_counts (COMPLETED / COMPENSATING / FAILED / MANUAL_REVIEW).
- compensation_failure_rate and stuck_saga_count (sagas in non-terminal state > threshold).
- reservation_expiry_rate and manual_reconciliation_queue_depth.
- trace_id linking all steps of a saga across services and the broker.

### Security and privacy in plain words
- Saga commands are privileged cross-service operations: authenticate the orchestrator with a dedicated workload identity and authorize each step against the initiating user/tenant context.
- Payment/PII data in saga state stores must be minimized (store references, not card data) and encrypted, with audit trails for compensations and refunds.

### Real-world examples
1. Chris Richardson's canonical Order Creation saga (Order Service → Customer credit check → Inventory reservation → Payment authorization → Shipment) is the standard reference for orchestration with compensating transactions.
2. E-commerce and travel systems use short TTL inventory/ticket holds plus authorize-then-capture payment specifically to keep the compensatable window small and make sagas safe.

### Fast interview answers

#### Q1. How is a Saga different from a distributed transaction (2PC)?

**Answer:** 2PC uses a coordinator and prepare/commit phases to hold locks across all databases until every participant commits, giving ACID atomicity but blocking and poor availability under partitions. A Saga commits each local transaction immediately and uses business-level compensations to undo prior steps if a later one fails. It trades isolation and automatic rollback for availability, scalability, and service autonomy — which is why it fits database-per-service.

#### Q2. What do you do when a compensation itself fails?

**Answer:** I never assume compensation is reliable. Compensations must be durable, idempotent, and retried with backoff via a reliable queue; underlying reservations get TTL expiry as a backstop; and un-compensatable or repeatedly failing cases go to a reconciliation queue with alerting and an auditable manual resolution procedure. I also order steps so irreversible actions happen last.

#### Q3. When do you choose choreography over orchestration?

**Answer:** Choreography works well for 2-4 simple steps with independent services and no complex branching — it keeps coupling low. Once you need visibility into 'where is this order in the workflow', conditional branching, timeouts, or multi-step compensations, orchestration with an explicit state machine is far easier to operate and debug. Most mature systems start with events and converge on an orchestrator for critical flows.

### Mistakes to avoid
- Implementing 2PC/XA across service-owned databases.
- Assuming compensation always succeeds or is a technical rollback equivalent to DB rollback.
- Performing irreversible side effects (emails, shipments, captures) before all compensatable steps succeed.

### 1-minute sign-off checklist
- [ ] Saga steps ordered with irreversible actions last and reservation TTLs defined.
- [ ] Choreography vs orchestration chosen explicitly with state machine documented.
- [ ] Every step/compensation idempotent on (saga_id, step_id).
- [ ] Durable saga state, stuck-saga detection, and reconciliation runbook.
- [ ] Concurrency controls (conditional updates/versioning) prevent oversell.

---

## 19 — Command Query Responsibility Segregation (CQRS)


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Separate the write model (optimized for invariants and transactions) from the read model (optimized for query shape), synchronizing them via events.

### Plain-English explanation (read this first)
Normally one data model handles both writes and reads. CQRS splits them: the write model enforces business rules and stores data in the shape that makes changes safe; the read model stores query-shaped copies that make screens fast. Events update the read side, so reads lag slightly behind writes (eventual consistency). CQRS does not require Event Sourcing.

### How it works — step by step
1. Separate commands (change state) from queries (read state).
2. Let the write model enforce invariants with a local transaction.
3. Publish events atomically with the write (Outbox).
4. Project those events into read models shaped for each screen.
5. Show freshness lag; for critical read-after-write, read from the write side or wait for the projection.

### Picture
```plaintext
Command -> [Write Model / Aggregate + Outbox] --events--> [Broker] --> [Projector]
                     |                                                    |
                     v                                                    v
              [Write DB]                                       [Read Model(s): search, summary]
Query --------------------------------------------------------------> [fast local read]
```
```mermaid
flowchart LR
  CMD[Command API] --> W[(Write DB
normalized + Outbox)]
  W -->|CDC / Outbox| B[(Broker)]
  B --> P[Projector / Event Handler]
  P --> R[(Read DB
denormalized)]
  Q[Query API] --> R
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Command | A request to change state (PlaceOrder). |
| Query | A request to read state (GetOrders). |
| Write model | The normalized model that protects business rules. |
| Read model | A denormalized model shaped for fast queries. |
| Projection | The process that turns events into a read model. |
| Eventual consistency | Reads catch up to writes after a short delay. |
| Read-your-writes | A user sees their own just-committed change. |
| Projection lag | How far behind the read model is. |
| Rebuild | Recreating a read model from the full event history. |
| Command-side replica | A local read-only copy used for write validation. |

### Quick comparison

| Dimension | CQRS + separate read store | Single shared model | Principal call |
|---|---|---|---|
| Read performance | Denormalized, indexed for query; scales independently | Compromised by write normalization | CQRS when read/write patterns diverge |
| Consistency | Eventual, lag must be surfaced | Immediate | Keep single model if strong read-after-write required |
| Complexity | Projectors, lag, rebuild, reconciliation | One schema, simpler | Apply only where benefit is measured |
| Scaling | Scale read replicas independently of writes | Scale whole store together | CQRS for asymmetric QPS |

### Rules you must not break
- The write model is the single authority for invariants; read models never accept writes.
- Commands commit state and outbox events atomically.
- Projections are eventually consistent with a measurable freshness watermark and are rebuildable.

### Numbers and limits to remember
- Typical projector lag target: p99 <100ms-2s for operational views; alert when freshness watermark exceeds the SLO.
- Read/write ratio justification: CQRS pays off when reads outnumber writes by 10:1+ and query complexity or read QPS is a measured bottleneck.
- Rebuild time estimate: event count × projection throughput; test full rebuild in staging so recovery from a broken projector is bounded (e.g. <1 hour).

### What breaks in production (and the fix)
- **Stale read after write:** User updates profile, immediately reloads and sees old value, losing trust. *Fix:* Return canonical result from the command, use a freshness token/version to gate reads, or briefly pin user reads to the primary.
- **Projector bug corrupts read model:** A handler miscomputes a field; every subsequent event compounds the error. *Fix:* Idempotent replayable projectors, checksum/reconciliation jobs against the write side, and canary projection versions with parity checks.
- **Event ordering across aggregates:** Two events for related entities arrive out of order and the projection shows an impossible state. *Fix:* Key events by aggregate, include versions/watermarks, and design projections to tolerate out-of-order updates or use periodic reconciliation.

### What to measure
- projection_lag / freshness_watermark_p99 per read model (user-visible consistency SLI).
- projector_error_rate, replay_duration, and events_replayed_total.
- projection_vs_source_drift_count from reconciliation jobs.
- command_p99 vs query_p99 and independent scaling/capacity utilization.

### Security and privacy in plain words
- Read models often replicate data broadly for fast access — apply field-level minimization, encryption, and tenant isolation on projections just as strictly as on the primary store.
- Commands require strict authorization and validation; read APIs must enforce tenant scoping so a denormalized table cannot leak cross-tenant records.

### Real-world examples
1. CQRS was formalized by Greg Young and popularized alongside Event Sourcing in high-throughput domains; many teams adopt CQRS *without* Event Sourcing by projecting from a normalized write DB via CDC.
2. E-commerce product listings and order-history views are classic CQRS use cases: writes are low-rate transactions while reads are high-QPS, complex filtered searches served from denormalized indexes.

### Fast interview answers

#### Q1. Does CQRS require Event Sourcing?

**Answer:** No. Event Sourcing is one way to store the write side, but CQRS works perfectly with a conventional relational write DB plus CDC/outbox events feeding read models. Choose Event Sourcing only when the audit trail and temporal reconstruction are genuine requirements; CQRS alone solves divergent read/write scaling and query complexity.

#### Q2. How do you handle read-your-own-writes consistency?

**Answer:** I combine techniques: return the authoritative updated state in the command response so the UI does not need an immediate read; attach a version/watermark and have the query side wait (bounded) until its watermark catches up; or route that user's reads to the primary for a short consistency window. I avoid pretending the read model is strongly consistent.

#### Q3. When is CQRS the wrong choice?

**Answer:** When read and write models are nearly identical, when the domain is small/low-traffic, or when the business cannot tolerate any staleness between write and read. The extra projectors, lag monitoring, rebuild tooling, and reconciliation add real operational cost without benefit in those cases.

### Mistakes to avoid
- Applying CQRS uniformly to every service instead of one measured bottleneck.
- Treating read models as authoritative or allowing writes into projections.
- Shipping read-your-writes bugs with no freshness watermark, replay, or reconciliation.

### 1-minute sign-off checklist
- [ ] Divergent read/write scaling or query complexity measured and documented.
- [ ] Write model owns invariants; read models strictly derived and rebuildable.
- [ ] Freshness watermark SLI and read-your-writes strategy defined.
- [ ] Idempotent projectors with replay and source-vs-projection reconciliation.
- [ ] Tenant isolation and PII minimization on all projections.

---

## 20 — Event Sourcing


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Persist the sequence of immutable domain events as the source of truth, and derive current state by replaying them.

### Plain-English explanation (read this first)
Instead of saving only the latest state ('balance = 1300'), store the whole sequence of facts that produced it ('Opened 1000', 'Withdrew 200', 'Deposited 500'). Current state is rebuilt by replaying those facts. You get a complete audit trail and the ability to see any past state, but events live forever — so old schemas must remain readable and privacy deletion needs special handling.

### How it works — step by step
1. Append each domain event with an expected version (optimistic concurrency).
2. Rebuild an aggregate by loading its events and folding them in order.
3. Snapshot long event streams so replay stays fast.
4. Version event schemas and write upcasters for historical events.
5. Rebuild projections from the log; keep PII out of events or use crypto-shredding.

### Picture
```plaintext
Append-only Event Store (by aggregateId + version):
  Order#42 v1 OrderCreated
  Order#42 v2 ItemAdded
  Order#42 v3 PaymentAuthorized
  Order#42 v4 Shipped
State = fold(events) + periodic snapshot; Projectors -> read models
```
```mermaid
flowchart LR
  CMD[Command] --> A[Aggregate
rehydrate from events]
  A -->|append expected_version| ES[(Append-only Event Store)]
  ES -->|stream| P[Projectors]
  P --> R[(Read Models / Snapshots)]
  ES -->|replay| A
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Event store | An append-only database of immutable domain events. |
| Append-only | Events are inserted, never edited or deleted. |
| Aggregate stream | All events belonging to one aggregate ID. |
| Expected version | Optimistic lock: append only if version still matches. |
| Upcaster | Code that transforms old event versions into current ones. |
| Snapshot | A saved state at event N to avoid replaying from zero. |
| Rehydration | Rebuilding an aggregate from snapshot + tail events. |
| Projection rebuild | Recomputing read models from the event log. |
| Crypto-shredding | Deleting a per-subject key to make PII unrecoverable. |
| Temporal query | Asking 'what was the state on date X?' |

### Quick comparison

| Dimension | Event Sourcing | CRUD / State-based | Principal call |
|---|---|---|---|
| Audit / history | Complete, queryable temporal history | Requires separate audit tables | Event Sourcing wins for ledger/compliance |
| Correctness | Append-only + optimistic version checks | Row updates + locks | Both viable; ES adds replayable invariants |
| Complexity | Upcasters, snapshots, projections, replay | Familiar ORM/SQL | Use ES only when history is a product requirement |
| Debugging | Replay exact sequence to reproduce bugs | Current state only | ES excels at root-cause reconstruction |

### Rules you must not break
- The event log is append-only and immutable; corrections are new events.
- Append uses expected_version optimistic concurrency to prevent lost updates.
- Current state is a pure fold of events (or snapshot + tail); no hidden mutable state.

### Numbers and limits to remember
- Snapshot cadence heuristic: every 50-200 events per aggregate keeps rehydration under a few milliseconds while bounding snapshot storage.
- Event volume sizing: append-only storage grows monotonically; plan retention/archival and cold storage (e.g. TB/year at high volume) with compression.
- Rebuild performance: test full projection rebuild from the entire log; target bounded recovery (e.g. <30-60 min) with partitioned/parallel projectors.

### What breaks in production (and the fix)
- **Breaking old event schema:** A field is renamed in the current code; replaying two-year-old events fails or produces wrong state. *Fix:* Immutable event versions + tested upcasters + compatibility gate in CI against historical fixtures.
- **Ever-growing rehydration cost:** A long-lived aggregate accumulates 100k events; every command times out replaying them. *Fix:* Versioned snapshots plus tail replay; monitor aggregate event-count distribution as an SLI.
- **Event = public contract leakage:** Internal event payloads are published directly to consumers, so future upcasts or corrections break downstream systems. *Fix:* Distinguish private domain events from public integration events (Published Language) with explicit translation.

### What to measure
- append_conflict_rate and aggregate_event_count_p99 (snapshot trigger).
- rehydration_latency_p99 and snapshot_age.
- projection_rebuild_duration and upcaster_error_total.
- event_store_append_p99 and storage_growth_rate.

### Security and privacy in plain words
- Immutability makes the event store sensitive audit evidence: enforce append-only permissions (no UPDATE/DELETE roles), tamper-evident hashing/WORM storage where regulated, and strict retention policies.
- PII in immutable events cannot simply be deleted to satisfy 'right to erasure' — use crypto-shredding (per-subject encryption keys) or store PII outside the event log by reference.

### Real-world examples
1. Double-entry ledger and banking systems are the canonical fit: every balance is the fold of immutable postings, and reversible corrections preserve a complete audit trail.
2. Event Sourcing was popularized by Greg Young and used in domains such as trading, insurance claims, and version-control-like systems where temporal reconstruction is essential.

### Fast interview answers

#### Q1. What is the biggest hidden cost of Event Sourcing?

**Answer:** Permanent schema compatibility. Because events live forever, every past version must remain interpretable via upcasters, and a bug in an upcaster or projector can corrupt derived state until caught. Add snapshotting, replay tooling, reconciliation, and crypto-shredding for PII — these are non-negotiable operational investments.

#### Q2. How do you delete user data for GDPR in an append-only event log?

**Answer:** Avoid storing raw PII in event payloads (store references instead), or encrypt PII fields with a per-subject key so deleting that key makes the fields unrecoverable ('crypto-shredding'). Combine with documented retention policies and legal review — you cannot simply UPDATE the log.

#### Q3. When would you explicitly avoid Event Sourcing?

**Answer:** When the business does not need temporal history or audit replay, when the team lacks the operational maturity for upcasters/projections/rebuilds, or when storage/regulatory constraints make immutable history problematic. A normal relational write model with an outbox and a separate audit log often delivers 90% of the benefit at a fraction of the cost.

### Mistakes to avoid
- Treating Event Sourcing as a default persistence style for all services.
- Mutating or deleting stored events to fix a bug.
- Publishing raw internal event streams as public contracts without versioning.

### 1-minute sign-off checklist
- [ ] Business need for temporal history/audit explicitly justified.
- [ ] Append-only store with expected_version optimistic concurrency.
- [ ] Upcasters with historical fixture tests; no destructive event edits.
- [ ] Snapshot policy, rebuild/replay procedure, and projection reconciliation.
- [ ] PII strategy (references or crypto-shredding) and append-only audit controls.

---

## 21 — Transactional Outbox


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Write the state change and the outgoing message into the same database transaction in an outbox table, then relay the outbox to the broker reliably.

### Plain-English explanation (read this first)
If you save an order in your database and then separately publish an 'OrderCreated' event, the publish can fail — the DB changed but nobody else knows. The Outbox fixes this by writing the event row in the same database transaction as the business change. A separate relay reads those rows and publishes them at least once, so consumers must deduplicate.

### How it works — step by step
1. In one DB transaction: write the business row AND insert the event into an outbox table.
2. A relay polls the outbox or tails the WAL for unpublished rows.
3. Publish each row to the broker with a stable event ID, then mark it sent.
4. If a crash happens after publish but before mark-sent, accept the duplicate via consumer idempotency.
5. Alert on the oldest unpublished row age and clean up sent rows.

### Picture
```plaintext
BEGIN Tx
  UPDATE orders SET status='PLACED' WHERE id=42
  INSERT INTO outbox(aggregate_id,event_type,payload) VALUES (42,'OrderPlaced',...)
COMMIT
                     |
        [Relay: CDC tailing OR polling publisher]
                     v
              [Broker] --at-least-once--> consumers (idempotent)
```
```mermaid
flowchart LR
  S[Service] -->|single local transaction| DB[(Domain Table + Outbox Table)]
  DB -->|CDC tail / poll| R[Outbox Relay / Debezium]
  R -->|publish at-least-once| B[(Broker)]
  B --> C[Consumers
idempotent on event_id]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Outbox table | A table of events to publish, in the producer's own DB. |
| Atomic commit | Business change and event insert succeed or fail together. |
| Relay | The worker that moves outbox rows to the broker. |
| Polling publisher | A relay that periodically SELECTs unpublished rows. |
| CDC relay | A relay driven by database log tailing. |
| At-least-once | May publish duplicates; never silently lose committed events. |
| Event ID | Stable identity used by consumers to dedupe. |
| Outbox lag | Age of the oldest unpublished row. |
| Dual-write problem | Two separate writes that can partially fail. |
| Cleanup | Deleting or archiving sent outbox rows. |

### Quick comparison

| Relay approach | CDC / Log Tailing | Polling Publisher | Principal call |
|---|---|---|---|
| Latency | Sub-100ms typical | Poll interval (100ms-5s) | CDC for latency-sensitive events |
| DB load | Reads WAL/binlog, minimal SQL | Repeated SELECTs, index needed | Polling fine at low volume |
| Operational cost | CDC connector + schema evolution | Just a worker + SQL | Start polling, move to CDC at scale |
| Ordering | Commit order per table/partition | Ordered by outbox sequence | Both preserve per-aggregate order |

### Rules you must not break
- State change and outbox insertion occur in one ACID transaction.
- Publishing is at-least-once; consumers deduplicate by event_id.
- Events for the same aggregate are published in commit order (partition key = aggregate_id).

### Numbers and limits to remember
- Outbox relay lag SLI: p99 time from DB commit to broker publish — target <100-500ms for CDC, <1-5s for polling.
- Polling interval trade-off: 200ms gives low lag but ~5 queries/sec per publisher; batch size 100-1000 rows balances latency and DB load.
- Outbox table size: keep unpubished rows near zero; retain published rows only as long as needed (hours-days) with an indexed cleanup job.

### What breaks in production (and the fix)
- **Relay dies after publish before marking sent:** Broker has the event; relay restarts and republishes it — duplicate delivery. *Fix:* Consumers idempotent on event_id; broker dedupe where available (Kafka transactions/Idempotent Producer).
- **Outbox grows unbounded:** Cleanup job falls behind or is missing; table bloat slows writes and polls. *Fix:* Indexed `published_at`, automated retention/partition drop, and alert on unpublished-row age.
- **Large payload bloats DB WAL:** Huge JSON blobs in the outbox increase replication lag and storage cost. *Fix:* Store compact payloads or references/URIs for large objects; compress where appropriate.

### What to measure
- outbox_unpublished_count and outbox_oldest_unpublished_age (primary relay health SLI).
- relay_publish_lag_p99 (commit → broker) and publish_retry_count.
- outbox_table_size and cleanup_job_success_rate.
- duplicate_event_delivery_rate at consumers.

### Security and privacy in plain words
- Outbox rows may contain sensitive payloads — apply the same encryption, access controls, and PII minimization as domain tables, and redact outbox contents in logs.
- The relay needs credentials to read the DB replication log or outbox table and publish to the broker; scope these with least privilege and mTLS.

### Real-world examples
1. Debezium + Kafka Connect is the widely adopted CDC-based outbox implementation, capturing outbox inserts from Postgres/MySQL WAL and streaming them to Kafka.
2. The pattern is documented in Chris Richardson's Microservices Patterns as the standard alternative to 2PC for atomic state + event publication across services.

### Fast interview answers

#### Q1. Why is a plain 'DB write then publish to broker' not reliable?

**Answer:** Because the two resources have no shared transaction. A crash after the DB commit loses the event (inconsistent readers); a crash after publish creates an event for state that never committed (phantom event). The outbox makes both writes part of one local transaction so commit implies the event exists.

#### Q2. How do you choose between CDC tailing and a polling publisher?

**Answer:** Polling is simpler with fewer moving parts and fine for moderate throughput and relaxed latency; CDC (Debezium/WAL tailing) gives lower latency and less DB query load at high volume and is the better long-term choice when you already run a CDC platform. Both still require idempotent consumers because delivery is at-least-once.

#### Q3. Does the outbox guarantee exactly-once delivery to consumers?

**Answer:** No. It guarantees *atomic commit of state + event* and at-least-once publication. The relay can fail after publishing and retry, so consumers must deduplicate on event_id and commit state/offset atomically to achieve exactly-once effects.

### Mistakes to avoid
- Dual-writing to DB and broker without an outbox or CDC.
- Publishing from a background thread after the transaction commits with no durable record.
- Leaving outbox rows forever or publishing large binary payloads inside the table.

### 1-minute sign-off checklist
- [ ] State write and outbox insert in one local ACID transaction.
- [ ] Relay (CDC or polling) chosen with lag SLI and retry/backoff.
- [ ] Event key = aggregate_id; consumers idempotent on event_id.
- [ ] Indexed retention/cleanup for published outbox rows.
- [ ] Least-privilege relay identity and PII review of event payloads.

---

## 22 — Transaction Log Tailing (CDC)


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Capture committed changes directly from a database's write-ahead log (WAL/binlog) and stream them to downstream consumers.

### Plain-English explanation (read this first)
Instead of adding outbox rows or polling tables, CDC reads the database's own write-ahead log (WAL/binlog) — the same log used for replication — and streams committed row changes to a broker. It is low-overhead and near real-time, but it captures row changes rather than rich business events, so consumers see lower-level data and schema changes need care.

### How it works — step by step
1. Enable logical replication and create a replication slot.
2. Run a CDC connector (e.g. Debezium) that parses inserts, updates, and deletes.
3. Stream change records into Kafka keyed by primary key to preserve per-row order.
4. Consumers build read models or trigger workflows idempotently.
5. Monitor slot lag and disk usage — a stalled consumer can fill the primary's disk.

### Picture
```plaintext
Domain Tx --> [DB WAL / binlog] --> [CDC Connector: Debezium]
                                        |-- converts row change -> event
                                        v
                             [Kafka / Kinesis / Stream]
                                        v
                          [Projectors / Consumers (idempotent)]
```
```mermaid
flowchart LR
  DB[(Primary DB
+ WAL/binlog)] -->|logical replication| CDC[CDC Connector
Debezium]
  CDC -->|change events| B[(Stream / Broker)]
  B --> P[Projector]
  B --> A[Search Indexer]
  CDC -.->|offset / LSN checkpoint| CK[(Offset Store)]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| WAL | Write-Ahead Log: the DB's durable record of changes. |
| Binlog | MySQL's binary log of row changes. |
| Logical replication | Streaming decoded row changes, not physical pages. |
| Replication slot | A tracked position that keeps WAL for a consumer. |
| CDC | Change Data Capture. |
| Debezium | A common open-source CDC platform. |
| Change record | An insert/update/delete event with before/after images. |
| Slot lag | How much WAL is retained for a lagging consumer. |
| Row change vs domain event | Raw table diff vs business-meaningful fact. |
| Schema evolution | Handling column additions/renames in the stream. |

### Quick comparison

| Approach | CDC / Log Tailing | Polling Publisher | Principal call |
|---|---|---|---|
| DB impact | Log read, minimal queries | Repeated indexed SELECT | CDC for high write volume |
| Latency | Sub-second typical | Poll-interval bound | CDC for tight freshness SLIs |
| Schema coupling | Raw tables leak schema; outbox avoids it | Outbox decouples | Tail outbox table for public events |
| Operational risk | Replication slots/WAL growth | Simpler failure modes | Monitor slot lag aggressively |

### Rules you must not break
- Changes are emitted in commit order from the log; the connector checkpoints its LSN/offset durably.
- Delivery is at-least-once; consumers deduplicate and are idempotent.
- Replication slot lag is bounded so the primary database cannot run out of disk.

### Numbers and limits to remember
- CDC lag SLI: p99 commit→broker latency typically <100-500ms; alert on sustained lag >SLO or replication slot size > a few GB.
- Snapshot sizing: initial snapshot of 100M rows can take hours and add read load — throttle snapshot and consider starting from a known LSN with pre-built projections.
- WAL growth guard: configure `max_slot_wal_keep_size` (Postgres) or binlog expiry so an abandoned connector cannot fill primary disk.

### What breaks in production (and the fix)
- **Replication slot fills disk:** A failed connector stops consuming the WAL; retained WAL grows until the primary DB rejects writes. *Fix:* Alert on slot lag/bytes, set WAL retention caps, and automate connector restart/failover.
- **Schema change breaks connector:** A column is dropped or type-changed; the connector fails or emits ambiguous events. *Fix:* Expand/contract schema migrations, schema registry compatibility checks, and connector restart/re-snapshot drills.
- **Duplicate events after restart:** Connector crashes after publishing but before checkpointing the offset; events are re-emitted. *Fix:* Idempotent consumers keyed on event ID/LSN; transactional sink writes where supported.

### What to measure
- cdc_replication_lag_seconds and replication_slot_size_bytes (critical DB-safety alerts).
- cdc_events_emitted_rate, snapshot_progress_percent, and connector_restart_count.
- cdc_deserialization_error_total on schema changes.
- end_to_end_freshness (commit → consumer applied).

### Security and privacy in plain words
- CDC connectors require replication privileges — grant minimal logical-replication rights and restrict which tables/columns are exposed (column include/exclude filters).
- Change streams can contain PII from every captured column; encrypt in transit/at rest, filter sensitive columns at the connector, and apply retention policies.

### Real-world examples
1. Debezium capturing PostgreSQL WAL / MySQL binlog into Kafka is the most common open-source CDC stack, often paired with an outbox table for clean domain events.
2. Managed variants (AWS DMS, DynamoDB Streams, Azure Change Feed) provide similar tailing without operating the connector, trading control for lower operational toil.

### Fast interview answers

#### Q1. What is the main operational danger of CDC that people underestimate?

**Answer:** Replication lag and WAL retention. A stalled connector keeps the primary database's replication slot open, so WAL accumulates and can fill the disk, causing write outages. CDC must be monitored like critical production infrastructure with lag/slot-size alerts and WAL caps.

#### Q2. Should you tail domain tables directly or an outbox table?

**Answer:** Tail an outbox table when you want clean, versioned domain events decoupled from internal database columns. Tailing raw domain tables directly is simpler for replication/search sync but tightly couples every consumer to your schema — a column rename breaks downstream services. I default to outbox for cross-service events and use raw CDC for database-to-database replication.

#### Q3. How does CDC interact with schema migrations?

**Answer:** Use expand/contract: add columns first (backward compatible), deploy connector/consumer updates, then remove old columns only after no consumer needs them. Register schema compatibility in CI and test connector behavior against representative change events before production rollout.

### Mistakes to avoid
- Running CDC without monitoring replication slot size or setting WAL retention limits.
- Publishing raw internal table changes as a public event contract.
- Ignoring delete/tombstone semantics in downstream stores.

### 1-minute sign-off checklist
- [ ] Connector configured with snapshot + durable LSN/offset checkpointing.
- [ ] Replication slot/WAL caps and lag alerts active.
- [ ] Tail outbox table for public events; filter sensitive columns.
- [ ] Expand/contract migration discipline for captured schemas.
- [ ] Consumers idempotent on event ID/LSN.

---

## 23 — Polling Publisher


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** A worker periodically queries an outbox table for unpublished rows and publishes them to the broker, marking them sent.

### Plain-English explanation (read this first)
The simplest outbox relay: every few hundred milliseconds a worker queries `outbox WHERE published = false LIMIT N`, publishes those rows to the broker, and marks them sent. Easy to build and debug, but polling adds database reads and a small delay; at high volume you need batching, the right index, and multiple safe workers.

### How it works — step by step
1. Index the outbox on (published, created_at) for cheap batch reads.
2. Fetch batches using FOR UPDATE SKIP LOCKED so parallel workers do not double-publish.
3. Publish with the row's stable event ID; mark published only after broker ack.
4. Rely on consumer idempotency if a crash occurs between publish and mark.
5. Tune poll interval against DB load; alert on oldest unpublished row.

### Picture
```plaintext
every 200ms:
  rows = SELECT * FROM outbox WHERE published_at IS NULL ORDER BY id LIMIT 500
  for row in rows: broker.publish(key=row.aggregate_id, event=row.payload)
                   UPDATE outbox SET published_at=now() WHERE id=row.id
  DELETE FROM outbox WHERE published_at < now() - retention
```
```mermaid
flowchart LR
  DB[(Outbox Table
indexed on published_at,id)] -->|SELECT batch| PP[Polling Publisher Worker]
  PP -->|publish at-least-once| B[(Broker)]
  PP -->|mark published_at| DB
  DB -->|cleanup old rows| CL[Cleanup Job]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Polling interval | How often the relay queries the outbox. |
| Batch size | Rows fetched and published per poll. |
| SKIP LOCKED | Postgres/MySQL feature letting workers skip locked rows. |
| Published flag | Marker showing a row was relayed. |
| Relay lag | Delay between commit and broker publish. |
| Outbox index | Index that keeps polling cheap as the table grows. |
| At-least-once | Duplicate publishes are possible. |
| Pull vs push | Polling pulls rows; CDC pushes log changes. |
| Cleanup policy | When sent rows are deleted or archived. |
| Idempotent consumer | Required to tolerate relay duplicates. |

### Quick comparison

| Dimension | Polling Publisher | CDC / Log Tailing | Principal call |
|---|---|---|---|
| Setup complexity | Low — worker + SQL | Higher — connector, replication | Polling for simpler stacks |
| DB load | Poll queries (tunable) | Minimal (WAL read) | CDC at high write throughput |
| Latency | Poll interval (100ms-5s) | Sub-second | CDC for tight freshness SLIs |
| Scaling | Vertical/batched; SKIP LOCKED | Log-based, high throughput | Migrate to CDC when polling hits DB budget |

### Rules you must not break
- Outbox row is marked published only after broker acknowledgement.
- Query is index-backed and bounded by batch size; cleanup prevents unbounded table growth.
- At-least-once delivery is safe because consumers deduplicate on event_id.

### Numbers and limits to remember
- Example tuning: 200ms interval × 500-row batch = 2,500 rows/s per poller with ~10 SELECT/s; at 50k events/s, move to CDC rather than scaling pollers.
- Publish lag SLI: p99 commit→broker ≈ poll_interval + batch processing time; set alert threshold from the consumer freshness SLO.
- Retention: delete published rows after 1-7 days (or archive for audit) and monitor unpublished-row age as the primary reliability metric.

### What breaks in production (and the fix)
- **Full table scan:** Unindexed `WHERE published_at IS NULL` degrades as the table grows, slowing the primary DB. *Fix:* Composite index on `(published_at, id)` and partition/drop old published rows.
- **Lost event from mark-before-publish:** Worker marks rows published then broker publish fails; events are silently lost. *Fix:* Publish first, mark only after broker ack; reconcile periodically by checking old unpublished rows.
- **Duplicate concurrent publishes:** Two poller instances publish the same row during a scale-up or failover. *Fix:* `FOR UPDATE SKIP LOCKED`, broker idempotent producer keyed by event_id, and idempotent consumers.

### What to measure
- outbox_unpublished_count and outbox_oldest_unpublished_age (primary alerts).
- poller_publish_lag_p99 and rows_published_per_second.
- poller_db_query_p99 and DB CPU attributable to polling.
- published_row_cleanup_lag and duplicate_publish_count.

### Security and privacy in plain words
- The poller needs SELECT/UPDATE on the outbox and broker publish rights — scope credentials to those exact operations and use TLS/mTLS.
- Outbox payloads can contain PII; never log full payloads on publish errors and enforce retention/deletion policies.

### Real-world examples
1. Small-to-medium services running PostgreSQL + RabbitMQ/SQS commonly use a 200-500ms Polling Publisher before investing in Debezium.
2. Chris Richardson's Microservices Patterns presents Polling Publisher as the simplest outbox message-relay mechanism and Transaction Log Tailing as the higher-performance alternative.

### Fast interview answers

#### Q1. When do you switch from a Polling Publisher to CDC?

**Answer:** When polling consumes a meaningful share of primary DB CPU/IOPS, when publish lag cannot meet the freshness SLO at reasonable poll frequency, or when event volume exceeds what batched SELECTs can comfortably handle (tens of thousands/sec). The polling approach is often the right first implementation because it is easy to reason about and operate.

#### Q2. Why can't you mark the outbox row published before calling the broker?

**Answer:** If the broker publish then fails (network, outage, ack lost), the row is already marked sent and the event is permanently lost — breaking the atomic guarantee that state changes always emit their events. Publishing first and marking after means a crash creates a duplicate, which idempotent consumers handle.

#### Q3. How do you run multiple poller instances safely?

**Answer:** Use `SELECT ... FOR UPDATE SKIP LOCKED` so each instance claims disjoint rows, or assign each poller a disjoint shard/key range. Combine that with idempotent broker publishing (key = event_id) and idempotent consumers so any transient overlap is harmless.

### Mistakes to avoid
- Unindexed polling queries that scan a growing outbox table.
- Marking rows sent before broker acknowledgement.
- Unbounded outbox retention with no cleanup job.

### 1-minute sign-off checklist
- [ ] Index on (published_at, id); bounded batch size and tuned poll interval.
- [ ] Publish first, mark published only after broker ack.
- [ ] Concurrency control (SKIP LOCKED/leases) for multiple pollers.
- [ ] Retention/cleanup job and alert on unpublished-row age.
- [ ] Least-privilege DB/broker credentials and PII-safe logging.

---

## 24 — Command-side Replica


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Maintain a local replica of data owned by another service so the command side can validate and enforce invariants without a synchronous remote call.

### Plain-English explanation (read this first)
A write-side service sometimes needs another service's data to validate a rule — e.g. 'does this customer have enough credit?'. Calling the owner on every command is slow and fragile. Instead keep a local read-only copy of only the fields you need, updated from events or CDC. The owner still owns the data; your copy is for fast checks and may be slightly stale.

### How it works — step by step
1. List the exact fields the command side needs for validation.
2. Subscribe to the owner's events/CDC and maintain a small local read table.
3. Track a freshness watermark on the replica.
4. If the replica is too stale for the risk level, fail closed or query the owner.
5. Never allow the command side to write to the replicated data.

### Picture
```plaintext
Owner Service [Customer Credit] --events/CDC--> [Command-side Replica in Order Service]
Order Command -> local check against replica (fast) -> reserve/apply
For high-stakes invariants: authoritative remote validation / reservation with TTL
```
```mermaid
flowchart LR
  OWN[Owner Service
authoritative data] -->|events / CDC| REP[(Local Read-Only Replica)]
  CMD[Command Handler] -->|local validation| REP
  CMD -->|authoritative check when required| OWN
  CMD -->|commit + outbox| OWNDB[(Own DB)]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Command-side replica | A local read-only copy used during write validation. |
| Validation data | The minimal fields needed to enforce a rule. |
| Freshness watermark | The event/LSN position the replica has applied. |
| Stale-read risk | Acting on outdated validation data. |
| Owner service | The only service allowed to mutate the source data. |
| Fail closed | Reject the command when the copy cannot be trusted. |
| Eventual consistency | Replica lags the source briefly. |
| Read-only copy | No second authoritative writer. |
| Data duplication | Intentional copy with a clear sync path. |
| Saga alternative | Use a Saga when cross-service invariants must be strict. |

### Quick comparison

| Validation strategy | Command-side Replica | Synchronous remote check | Principal call |
|---|---|---|---|
| Latency | Local read (~ms) | Network hop + owner tail | Replica for low-latency decisions |
| Availability | Command survives owner outage (for soft checks) | Coupled to owner availability | Replica improves resilience |
| Correctness | Eventually consistent; stale risk | Current at check time | Remote/reservation for hard invariants |
| Complexity | Replication + freshness + reconciliation | Timeouts/ retries / circuit breaker | Choose by invariant criticality |

### Rules you must not break
- The replica is strictly read-only in the consuming service.
- Every replica entry carries a freshness watermark; stale data fails closed for hard invariants.
- High-stakes invariants are ultimately enforced by the authoritative owner, not the replica alone.

### Numbers and limits to remember
- Freshness watermark SLI: p99 replica age (owner commit → applied locally), e.g. <500ms for operational checks, <10s for soft checks.
- Staleness TTL: set below the business tolerance for wrong decisions — e.g. inventory hold TTL 10 min implies replica freshness budget well under that.
- Drift reconciliation: target zero unexplained differences on periodic comparison; any drift triggers replica rebuild.

### What breaks in production (and the fix)
- **Stale approval on hard invariant:** Credit limit was reduced, but the order service's replica still shows the old limit and approves an over-limit order. *Fix:* For hard invariants, perform authoritative reservation/check with the owner (optimistic version or TTL hold) and reconcile; use replicas for pre-checks only.
- **Silent replication halt:** The event subscription died; the replica quietly freezes at last-known state and keeps passing stale checks. *Fix:* Monitor replication lag and watermark age; fail closed when age > TTL; alert on consumer group failure.
- **Replica becomes writable:** A developer updates the replica to 'fix' a discrepancy, creating a second authoritative source. *Fix:* Enforce read-only DB credentials for the replica and forbid writes in code review/CI policy.

### What to measure
- replica_freshness_age_p99 and replica_staleness_ttl_breach_count.
- replication_consumer_lag and replica_vs_owner_drift_count.
- command_rejected_due_to_stale_replica_total (fail-closed rate).
- authoritative_revalidation_rate for hard invariants.

### Security and privacy in plain words
- Replicating foreign data expands the blast radius of a breach — replicate only the minimal fields needed for the decision and apply tenant scoping and encryption.
- Replica read credentials must be strictly read-only, with network policy preventing any write path back to the owner's store.

### Real-world examples
1. Order services often keep a local read-only replica of product catalog/pricing metadata from Catalog events so checkout can validate items without a synchronous call to Catalog for every line.
2. CQRS command-side validation commonly uses locally materialized copies of reference data (e.g. customer tier, credit status) with authoritative re-checks for high-value transactions.

### Fast interview answers

#### Q1. How is a Command-side Replica different from a Materialized View?

**Answer:** Both are read-only derived copies, but their role differs: a Materialized View serves *query* reads (CQRS read side), while a Command-side Replica serves *validation* inside a command handler to decide whether a write is allowed. Because it influences decisions, its freshness requirements and fail-closed semantics are stricter than a display-oriented view.

#### Q2. What happens if the replica is stale when a command arrives?

**Answer:** It depends on the invariant's criticality. For soft checks I proceed with a bounded staleness TTL and log the watermark; for hard invariants I fail closed or perform an authoritative check/reservation against the owning service before committing, then compensate if needed. The key is to decide this explicitly per rule, not discover it in an incident.

#### Q3. Does a Command-side Replica violate Database per Service?

**Answer:** No, as long as the replica is a read-only, event/CDC-derived copy owned by the command service — not a direct connection to another service's database. Violations occur when a service connects directly to a neighbor's tables for validation; that couples schemas and availability.

### Mistakes to avoid
- Making command decisions on unbounded-staleness replicas without TTL or authoritative re-check.
- Connecting directly to another service's database instead of replicating via events/CDC.
- Allowing writes to a replica to 'fix' drift.

### 1-minute sign-off checklist
- [ ] Replica derived only via events/CDC; credentials strictly read-only.
- [ ] Invariants classified soft vs hard with validation strategy per class.
- [ ] Freshness watermark SLI, TTL, and fail-closed behavior defined.
- [ ] Drift reconciliation and rebuild procedure in place.
- [ ] Minimal fields replicated with tenant scoping and PII review.

---

## 25 — Materialized View


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Precompute and store a query-optimized, denormalized view from events or CDC so complex cross-service reads become a single local lookup.

### Plain-English explanation (read this first)
Complex cross-service queries are slow if you join data at read time. A Materialized View pre-computes the answer ahead of time and stores it as a ready-to-read table or document, updated from events or CDC. Reads become one fast local lookup; the cost is extra storage, projection code, and a small freshness delay.

### How it works — step by step
1. Design the view around the exact query/UI shape needed.
2. Subscribe to source events or CDC and update the view incrementally.
3. Store a version and freshness timestamp with each view record.
4. Rebuild the whole view from the source log when projection logic changes.
5. Monitor freshness lag and reconcile periodically against the source of truth.

### Picture
```plaintext
Events/CDC --> [Projector: join + denormalize] --> [Materialized View: order_history(customer_id, created_at, status, product_name)]
Query API --> single indexed SELECT (no fan-out, no cross-service join)
```
```mermaid
flowchart LR
  O[Order Events] --> B[(Broker)]
  C[Catalog Events] --> B
  P[View Projector
join + denormalize] --> V[(Materialized View
indexed for query)]
  B --> P
  Q[Query API] --> V
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Materialized view | A precomputed, stored query result. |
| Projection | The event handler that builds/updates the view. |
| Denormalization | Storing joined fields together to avoid runtime joins. |
| Incremental update | Applying only new changes, not full recomputation. |
| Freshness lag | How old the view data is relative to the source. |
| Rebuild | Recreating the view from the complete event/log history. |
| Reconciliation | Comparing view vs source to catch silent drift. |
| Read model | A query-optimized representation. |
| Query-optimized store | ES, Redis, or a read-tuned SQL table. |
| Staleness SLI | A measurable freshness guarantee shown to users. |

### Quick comparison

| Dimension | Materialized View | API Composition | Principal call |
|---|---|---|---|
| Query cost | Single local read; rich sorting/search | N parallel calls + in-memory join | View for high-QPS/complex queries |
| Freshness | Eventually consistent (projector lag) | Current per service at read time | Composition when freshness dominates |
| Storage | Duplicated, denormalized data | None extra | Pay storage to buy query performance |
| Failure isolation | Reads survive downstream outages (stale) | Reads fail if any required service is down | View improves read availability |

### Rules you must not break
- The view is derived data, never authoritative; the owning services remain the source of truth.
- Projector updates are idempotent and ordered per entity key.
- Freshness lag is measured and surfaced; rebuild from source is possible.

### Numbers and limits to remember
- Projector lag SLI: p99 freshness target (e.g. <1s operational, <1m analytics) driven by the query's business tolerance.
- Fan-out reduction: replace e.g. 5 downstream calls per query with 1 local read; measure p99 latency drop and downstream load reduction to justify the view.
- Rebuild capacity: size event replay throughput so a full view rebuild completes within the recovery-time objective (e.g. 100k events/s → 100M events in ~17 min).

### What breaks in production (and the fix)
- **Projector misses an event:** A handler bug or dropped subscription leaves view rows permanently inconsistent. *Fix:* Idempotent replayable projectors, periodic source-vs-view reconciliation, and blue/green rebuild with parity checks.
- **Out-of-order enrichment:** Catalog update arrives after the Order event that needed the new product name; view shows stale product name. *Fix:* Version/timestamp-aware upserts, watermark gating, or eventual correction on the later event plus reconciliation.
- **View schema change breaks readers:** Adding a field requires a lock or breaks old clients during rollout. *Fix:* Expand/contract view versions with dual-running projectors and atomic read alias swap.

### What to measure
- view_freshness_lag_p99 (commit → visible in view) and watermark_age.
- projector_error_rate, events_processed_rate, and rebuild_duration.
- view_vs_source_drift_count from reconciliation jobs.
- query_p99_latency and query_rate vs source load.

### Security and privacy in plain words
- Denormalization copies fields across domains — minimize PII and sensitive columns in the view, enforce tenant isolation in the query API, and encrypt the view store.
- Replication into the view must not broaden access: consumers only receive events/topics they are authorized for.

### Real-world examples
1. CQRS read models in e-commerce ('orders by customer with product snippets') and social feeds ('precomputed timeline') are classic Materialized Views backed by event projectors.
2. Search indexes (Elasticsearch/OpenSearch) populated from domain events are a specialized Materialized View optimized for full-text and faceted queries.

### Fast interview answers

#### Q1. When should you build a Materialized View instead of using API Composition?

**Answer:** When the query is high-QPS, requires joins/sorting/filtering/pagination across multiple services, or its fan-out tail latency and downstream load threaten the SLO. Composition is simpler for low-volume, fresh reads; a view wins when the read path becomes a first-class performance or availability requirement. I also favor a view when reads must survive downstream outages.

#### Q2. How do you rebuild a Materialized View after a projector bug without downtime?

**Answer:** Run a new version of the projector into a separate view/index from the beginning of the event log (blue/green), compare parity against the live view and source of truth, then atomically switch the query alias/traffic to the rebuilt view and retire the old one. Idempotent handlers make replay safe.

#### Q3. How do you handle the consistency gap between write and view?

**Answer:** Make freshness an explicit contract: measure and publish a watermark/lag SLI, expose it to clients where needed, implement read-your-writes strategies for critical flows (command response or primary pinning), and alert on lag breaches. Never claim strong consistency for a derived view.

### Mistakes to avoid
- Making the view authoritative or allowing direct writes to it.
- Building a materialized view for every low-QPS query 'just in case'.
- No rebuild/replay path or reconciliation, so a projector bug permanently corrupts reads.

### 1-minute sign-off checklist
- [ ] Query justifies denormalization with measured QPS/latency/complexity.
- [ ] View derived via outbox/CDC; strictly read-only at runtime.
- [ ] Idempotent, replayable projector with blue/green rebuild procedure.
- [ ] Freshness watermark SLI and source-vs-view reconciliation.
- [ ] Tenant isolation, PII minimization, and encryption on the view store.

---

## 26 — API Composition for Queries


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Serve cross-service read queries by fetching each owning service's data and joining it in the composer at read time, with no duplicated read store.

### Plain-English explanation (read this first)
This is API Composition applied to read queries: fetch each owning service's data at read time and join it in the composer, with no stored copy. The answer is always current and needs no projection code, but every query pays the fan-out cost and cross-service sorting or pagination is awkward. Move to a Materialized View when the query gets heavy.

### How it works — step by step
1. Break the query into one lookup per owning service.
2. Issue lookups in parallel with one shared deadline.
3. Join results in memory by stable IDs.
4. Apply sorting/pagination only after the join, within a bounded result set.
5. Track fan-out count, p99 latency, and dependency failures; migrate to a view if limits are hit.

### Picture
```plaintext
Query(customerId, page=1) -> [Composer]
  1. Order Service: page of order IDs (owns sort key created_at)  -> [O1,O2,O3]
  2. Catalog Service: batch getProducts([pids])                   -> {pid: Product}
  3. Payment Service: batch getStatus([orderIds])                 -> {oid: status}
  in-memory join by ID -> response (no persisted duplicate store)
```
```mermaid
flowchart LR
  Q[Client Query] --> C[Query Composer]
  C -->|1: primary page| O[Order Service]
  C -->|2: batch by IDs| P[Catalog Service]
  C -->|3: batch by IDs| Y[Payment Service]
  O --> C
  P --> C
  Y --> C
  C --> R[Joined Response
no stored view]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Read-time composition | Joining at request time with no stored copy. |
| Stored view alternative | Materialized View when fan-out gets expensive. |
| Fan-out count | How many services one query calls. |
| In-memory join | Combining service replies in application memory. |
| Shared deadline | One time budget for all parallel lookups. |
| Post-join sorting | Sorting only after all data is combined. |
| Bounded result set | Capping how much data a query may fetch. |
| Always fresh | No replication lag because there is no copy. |
| Composer service | The service performing the read-time join. |
| Partial degradation | Returning available sections if one lookup fails. |

### Quick comparison

| Dimension | API Composition | Materialized View | Principal call |
|---|---|---|---|
| Freshness | Read-through; authoritative per service | Eventual (projector lag) | Composition when freshness > complexity |
| Sort/paginate | Only via primary owner's key | Arbitrary cross-service keys | View when sorting spans domains |
| Latency | Parallel fan-out p99 | Single local read | View at high QPS / wide fan-out |
| Ops cost | No extra store/projector | Store + projector + reconciliation | Start with composition |

### Rules you must not break
- Downstream call count per query is bounded (batch lookups, no N+1).
- Pagination/sorting is anchored to one service's indexed sort key.
- No persistent duplicate read store is introduced by the composer.

### Numbers and limits to remember
- Success probability ≈ S^K for K required parallel calls at per-call success S — at S=99.9% and K=6, ~99.4%; degrade optional calls to protect the SLO.
- Latency: 4 parallel batch calls at 50ms p99 + 8ms join ≈ 60ms p99; 50 individual N+1 calls would be catastrophic.
- Promotion trigger: move to a Materialized View when query QPS, fan-out K, or cross-service sort/pagination needs make composition the bottleneck.

### What breaks in production (and the fix)
- **N+1 enrichment:** Composer calls Catalog once per order item; a 50-item page triggers 50 calls. *Fix:* Bulk `getByIds` APIs and an assertion that downstream call count <= constant per query.
- **Unbounded fan-out tail latency:** One optional dependency with a long timeout holds the whole response. *Fix:* Per-dependency deadlines below the global budget, circuit breakers, and explicit degradation.
- **Inconsistent composed state:** Order says 'captured' while payment lookup says 'authorized' because reads straddled a state change. *Fix:* Define freshness/consistency contract; read critical mutually-dependent fields from one owner or a view.

### What to measure
- composer_downstream_call_count_per_query (N+1 detector) and batch_size_distribution.
- composer_p99_latency and per-dependency timeout/degradation_rate.
- join_key_miss_rate (referential drift across services).
- query_qps and fan-out K — inputs to the view-promotion decision.

### Security and privacy in plain words
- Propagate the caller's identity and tenant scope to every batched lookup so each service enforces authorization on its own records.
- Composed responses aggregate multiple domains — enforce field-level redaction and avoid exposing internal IDs or cross-tenant data.

### Real-world examples
1. Chris Richardson's API Composition pattern is explicitly framed as the query-side counterpart to Materialized View, chosen when freshness outweighs query complexity.
2. Order-history or account-summary endpoints commonly compose a primary page from the owning service with batched enrichment from catalog, payment, and shipping services.

### Fast interview answers

#### Q1. How do you paginate a query whose sort field is owned by a different service than the primary entity?

**Answer:** If the sort key crosses service boundaries, that is a strong signal to build a Materialized View with a combined sort index. As an interim measure, query the service owning the sort key for a page of candidate IDs, then enrich those IDs from the others — but be aware this cannot filter accurately across services before pagination.

#### Q2. How do you guarantee the composer doesn't become a performance bottleneck?

**Answer:** Keep it stateless and horizontally scalable, enforce parallel batched calls with a shared deadline, cap fan-out K, cache immutable reference data, and monitor call count per query and p99 latency against the SLO. Promote hot queries to a Materialized View when composition no longer meets the budget.

#### Q3. What consistency guarantees does API Composition provide?

**Answer:** None stronger than each individual service's read — there is no global snapshot, so results can reflect different instants across services. Document that contract, anchor critical mutually-consistent fields to a single owner, and switch to an event-built view when a consistent snapshot is required.

### Mistakes to avoid
- Sequential or N+1 calls masquerading as composition.
- Fetching all rows from multiple services to sort/paginate in memory.
- Silently returning partial composed data that looks complete to users.

### 1-minute sign-off checklist
- [ ] Primary owner returns the page/sort key; enrichment uses batched by-ID lookups.
- [ ] Parallel calls with inherited deadline and bounded fan-out K.
- [ ] Required vs optional dependencies with explicit degradation contract.
- [ ] Consistency/freshness contract documented in the API.
- [ ] Caller identity/tenant scope propagated to all downstream lookups.

---

## 27 — Circuit Breaker


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Stop calling a failing dependency for a bounded cooling-off period after its failure rate crosses a threshold, and probe cautiously for recovery.

### Plain-English explanation (read this first)
If a dependency is failing and you keep calling it, you burn threads and timeouts until your own service collapses. A circuit breaker is like an electrical fuse: after enough failures it 'opens' and rejects calls immediately (or serves a fallback). After a cooldown it lets a few 'half-open' test requests through; if those succeed, it closes again.

### How it works — step by step
1. Wrap every dependency in its own breaker with a sliding-window metric.
2. Open when failure rate or slow-call rate crosses threshold with enough request volume.
3. While open, fail fast or use a fallback — never queue waiting requests.
4. After the cooldown, allow limited half-open probes with jitter so recovery is not synchronized.
5. Close on probe success, reopen on failure; alert on every state transition.

### Picture
```plaintext
CLOSED --failureRate > threshold (minCalls met)--> OPEN
  ^                                                   |
  | success in HALF_OPEN                    waitDurationInOpenState
  |                                                   v
  +-------------- HALF_OPEN <-------------------------+
         (bounded trial requests; any failure -> OPEN)
Call path: Request -> Timeout -> Breaker -> Bulkhead -> Dependency (else fallback)
```
```mermaid
flowchart LR
  R[Request] --> B{Circuit Breaker
State}
  B -->|CLOSED / HALF_OPEN probe| D[Dependency Call]
  B -->|OPEN or not permitted| F[Bounded Fallback]
  D -->|failure / slow| M[Sliding Window Metrics]
  M -->|threshold breached| B
  D -->|probe success| B
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Closed state | Normal traffic flows; failures are counted. |
| Open state | Calls are rejected immediately for a cooldown. |
| Half-open state | A few probe requests test recovery. |
| Failure threshold | Failure/slow-call rate that trips the breaker. |
| Minimum request volume | Avoids tripping on 2 failures out of 3 requests. |
| Sliding window | Count-based (last N calls) or time-based (last T seconds). |
| Slow-call threshold | Trips on latency, not just errors. |
| Fallback | The safe answer served when the circuit is open. |
| Per-dependency breaker | Isolation so one bad upstream trips only itself. |
| Recovery thundering herd | All clients closing circuits at once and overwhelming recovery. |

### Quick comparison

| Design choice | Local breaker | Shared breaker (Redis) | Principal call |
|---|---|---|---|
| Reaction speed | Immediate per instance | Global but slower | Local by default for resilience |
| Failure mode | Partitioned shedding; some instances still call | Redis outage breaks the breaker itself | Avoid making resilience depend on shared infra |
| State accuracy | Approximate globally | Consistent globally | Shared only when global shedding is worth the risk |
| Recovery | Each instance probes independently | One global probe | Bounded half-open permits either way |

### Rules you must not break
- Breaker state transitions are bounded and observable (state gauge + transition events).
- Business/validation errors never trip the breaker; only dependency-health failures count.
- Half-open probes are bounded; opening fails fast with a safe, bounded fallback.

### Numbers and limits to remember
- Typical starting settings (Resilience4j/Hystrix-class): slidingWindowSize 20-100, minimumNumberOfCalls 10-20, failureRateThreshold 50%, waitDurationInOpenState 5-30s, permittedNumberOfCallsInHalfOpenState 3-10.
- Compound retry amplification: (1 + caller_retries) × callers × half_open_probes — measure and cap the end-to-end retry budget (<=10% extra traffic).
- Netflix reported Hystrix protecting tens of billions of dependency calls/day — at that scale, local breakers plus concurrency limits were essential to avoid shared-state cascades.

### What breaks in production (and the fix)
- **Breaker flapping:** Thresholds too sensitive or no minimum-call guard causes rapid OPEN/CLOSED oscillation, destabilizing both caller and dependency. *Fix:* Raise minimumNumberOfCalls, use time-based windows, add exponential backoff on open duration.
- **Breaker masks a data bug:** A fallback returns stale cached data with HTTP 200 while the dependency is actually returning corrupt results. *Fix:* Fallbacks must have an explicit freshness contract and UI indicator; never mask integrity failures.
- **Recovery stampede:** All instances exit OPEN simultaneously and flood the still-recovering dependency. *Fix:* Jittered open durations and bounded, distributed half-open probe permits.

### What to measure
- circuit_breaker_state gauge and state_transition_total by dependency (page on sustained OPEN, not single transitions).
- failure_rate, slow_call_rate, not_permitted_calls_total, and fallback_success_rate.
- half_open_probe_success_rate and open_duration_seconds.
- retry_amplification_ratio across the call chain.

### Security and privacy in plain words
- A fallback that bypasses authorization or serves another tenant's cached data is a confidentiality breach — enforce tenant scoping on all fallback paths.
- Do not let breaker/open-state endpoints become unauthenticated admin controls; state overrides require authenticated, audited operations.

### Real-world examples
1. Netflix Hystrix (now Resilience4j/Sentinel for modern stacks) made circuit breakers a default dependency-protection mechanism; the key lesson was local state plus bulkheads and concurrency limits.
2. Michael Nygard's Release It! popularized the pattern from production outages where unbounded retries and slow dependencies exhausted connection pools.

### Fast interview answers

#### Q1. How do you configure a circuit breaker for a low-traffic endpoint that fails occasionally?

**Answer:** Use a minimumNumberOfCalls warm-up guard and prefer a time-based window so a single failure cannot trip it; set failureRateThreshold high enough (e.g. 50% over >=10-20 calls or a time window) that random noise does not flap. Pair it with strict timeouts and an explicit fallback; do not tune the breaker in isolation from retry policy.

#### Q2. Should breaker state be shared across instances via Redis?

**Answer:** Usually no. Shared state makes the resilience mechanism depend on another system — if Redis is unavailable, the breaker's behavior becomes part of the outage. Local breakers react faster and contain failure domains; the cost is some instances shedding while others still call. I only accept shared state when global shedding accuracy is worth that dependency and the shared store is independently highly available.

#### Q3. How do circuit breakers and retries interact to cause outages?

**Answer:** Retries multiply attempts before the breaker sees the aggregate failure rate, and when the breaker opens, retries can hammer half-open probes. I set a single end-to-end retry budget with full jitter, count timeout/latency-budget breaches as failures, cap half-open probes, and measure the compound amplification factor (1+retries)×callers×probes under chaos tests.

### Mistakes to avoid
- Counting 4xx/business validation errors as dependency failures.
- No minimum-call guard or jitter, causing flapping and synchronized recovery stampedes.
- Making the breaker depend on a shared Redis cluster for its state.

### 1-minute sign-off checklist
- [ ] Window type/size, minimum calls, and failure classification documented.
- [ ] Local state preferred; half-open probe count bounded and jittered.
- [ ] Failure behavior (timeout + bulkhead + bounded fallback) defined per dependency.
- [ ] State transitions, failure rate, and not-permitted calls instrumented.
- [ ] Retry budget coordinated with breaker settings; chaos-tested.

---

## 28 — Retry


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Re-issue a failed transient request with bounded attempts and jittered backoff, only when the operation is safe to repeat.

### Plain-English explanation (read this first)
A retry repeats a failed request, useful only for temporary glitches like a brief network reset or a 503. Blind retries are dangerous: they amplify load on a struggling system and can double-charge a payment if the first call actually succeeded. Always bound attempts, use exponential backoff with jitter, respect the deadline, and attach an idempotency key to writes.

### How it works — step by step
1. Classify errors: retry transient ones (timeout, 503, connection reset); never retry 400/401/403/validation errors.
2. Cap attempts (e.g. 2-3) and enforce an overall deadline that includes retry time.
3. Use exponential backoff plus full jitter to avoid synchronized retry bursts.
4. Attach Idempotency-Key on POST/payment calls.
5. Retry at one layer only and enforce a global retry budget (≤10% of traffic).

### Picture
```plaintext
Attempt 1 -> fail (transient, 503) -> sleep ~base*2^n + full jitter -> Attempt 2
  stop if: success | non-retryable (4xx) | deadline exhausted | attempt cap | retry budget exhausted
  always: same idempotency-key for state-changing operations
```
```mermaid
flowchart LR
  R[Request] --> A[Attempt]
  A -->|transient & budget ok| J[Backoff + Full Jitter]
  J --> A
  A -->|success or non-retryable| OUT[Return]
  A -->|attempt/budget/deadline exhausted| FAIL[Fail Fast / Fallback]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Transient error | A temporary failure likely to succeed on retry. |
| Terminal error | A permanent rejection that retrying cannot fix. |
| Exponential backoff | Wait time doubles after each failure. |
| Jitter | Randomness added to delays to desynchronize clients. |
| Full jitter | Random delay between 0 and the exponential cap. |
| Retry budget | Cap on retries as a fraction of total requests. |
| Retry amplification | Retries multiplying across call layers. |
| Idempotency-Key | Client token making a retried write execute once. |
| Attempt cap | Maximum number of tries per operation. |
| Retry-After | Server hint telling clients when to retry. |

### Quick comparison

| Policy | No jitter | Full jitter + budget | Principal call |
|---|---|---|---|
| Synchronization | Clients retry in waves, re-overloading recovery | Spread over interval | Full jitter mandatory |
| Amplification | Unbounded under failure | Capped by budget (<=10%) | Budget prevents metastable collapse |
| Latency | Can exceed caller deadline | Deadline-aware; fail fast | Never extend client deadline for retries |

### Rules you must not break
- Retries are bounded by attempts, remaining deadline, and a global retry budget.
- State-changing retries carry a stable idempotency key persisted by the callee.
- Only transient, classified failures are retried; deterministic client errors fail immediately.

### Numbers and limits to remember
- Retry amplification across a 5-hop chain with 3 retries/hop can reach 3^5 = 243x — enforce a single end-to-end retry budget instead of per-hop unbounded retries.
- Typical external call: max 2 retries (3 attempts), base 100ms, exponential + full jitter, cap 1-2s, overall deadline 1-2s.
- Target retry ratio under normal operation: <1-2% of requests; alert when retry_ratio exceeds ~10%, as it predicts an emerging overload.

### What breaks in production (and the fix)
- **Retry storm / metastable failure:** A dependency slows to 2s; every caller retries 3x, tripling load and keeping the dependency permanently saturated even after the original trigger clears. *Fix:* Global retry budget, full jitter, circuit breakers, adaptive concurrency limits, and load shedding.
- **Duplicate side effects:** Attempt 1 committed but response was lost; Attempt 2 creates a second order or payment. *Fix:* Idempotency key persisted atomically with the result; dedupe by key on the callee.
- **Deadline violation:** Retries push total latency past the client timeout; work is wasted and upstream timeouts cascade. *Fix:* Pass remaining deadline to each attempt; stop retrying when remaining time < one attempt's budget.

### What to measure
- retry_ratio (retries / requests) by caller, callee, and status code — primary overload predictor.
- retry_success_rate (fraction of retries that succeed) — low values indicate pointless amplification.
- idempotency_duplicate_hit_rate and deadline_exhausted_during_retry_total.
- combined_load_amplification_ratio measured in chaos/load tests.

### Security and privacy in plain words
- Retrying authenticated requests must not bypass rate limiting or replay nonces incorrectly; include idempotency keys in audit logs and ensure signed requests remain valid across attempts.
- Amplified retry traffic can be weaponized as a self-DoS or used to exhaust a partner's quota — enforce per-caller budgets.

### Real-world examples
1. AWS's Builders' Library and Google SRE Workbook both emphasize bounded retries with full jitter and retry budgets; Amazon famously analyzed how unlimited retries turn small failures into regional brownouts.
2. gRPC and HTTP clients (Envoy, Resilience4j) implement retry budgets and `x-envoy-retry-on` policies specifically to cap amplification across service meshes.

### Fast interview answers

#### Q1. What is the difference between exponential backoff with full jitter vs equal jitter?

**Answer:** Full jitter picks a random delay uniformly from [0, cap], maximally desynchronizing clients and minimizing total retry load; equal jitter picks half the cap plus random(0, cap/2), guaranteeing a minimum wait at the cost of slightly more synchronized retries. I default to full jitter with a capped delay, adding a small minimum delay only if the dependency needs a recovery floor.

#### Q2. How do you safely retry a POST that creates a payment?

**Answer:** The caller generates a unique idempotency key for the logical payment attempt and sends it on every retry; the payment service stores (key → result) atomically in the same transaction as the payment record. A duplicate key returns the original result. Retries also respect the caller deadline, a max attempt cap, and a global retry budget.

#### Q3. Why is a retry budget better than just configuring max retries?

**Answer:** Max retries bounds amplification per request but not in aggregate: if every request starts failing, a max of 3 still triples total load exactly when the system is least able to handle it. A retry budget caps retries as a fraction of total requests (e.g. <=10%), so amplification shrinks automatically during widespread failures.

### Mistakes to avoid
- Immediate retries with no backoff/jitter.
- Retrying all errors including 4xx and non-idempotent writes without keys.
- Independent per-hop retry configs with no end-to-end budget or deadline propagation.

### 1-minute sign-off checklist
- [ ] Retryable error classification documented; 4xx never retried.
- [ ] Exponential backoff + full jitter, capped attempts and delay.
- [ ] Absolute deadline propagated; retries stop when budget exhausted.
- [ ] Global retry budget (<=10%) enforced end-to-end.
- [ ] Idempotency keys on all state-changing retries.

---

## 29 — Timeout


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Bound how long a caller waits for an operation so a slow dependency cannot hold resources indefinitely and fail the caller's deadline.

### Plain-English explanation (read this first)
A timeout means 'stop waiting after X ms'. Without one, a single hung dependency holds your threads and connections forever and takes down your healthy service. Timeouts must fit inside the caller's remaining deadline and include any retry time — increasing a timeout often just makes an outage last longer instead of fixing it.

### How it works — step by step
1. Set connection, read/write, and total request timeouts on every network call.
2. Propagate an absolute deadline from the edge down the chain.
3. Subtract local work and retry time from the budget passed downstream.
4. Do not start a downstream call if too little time remains to be useful.
5. Cancel in-flight work where supported; tune from measured p99 latency, not guesses.

### Picture
```plaintext
Edge deadline: 1000ms
  Gateway -> Service A (budget 900ms) -> Service B (budget 500ms)
  Timeout_A < remaining_deadline; Timeout_B < Timeout_A - work_time
  On timeout: abort wait, release thread/connection, classify as failure (breaker/shedding)
```
```mermaid
flowchart LR
  C[Caller
absolute deadline] -->|remaining budget| D[Dependency Call
connect timeout + request timeout]
  D -->|responds in time| OK[Result]
  D -->|exceeds timeout| TO[Abort + release resources + count as failure]
  TO --> F[Circuit Breaker / Fallback]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Connection timeout | Max time to establish TCP/TLS. |
| Read timeout | Max time to wait for a response after connecting. |
| Total request timeout | Max wall-clock time for the whole operation. |
| Deadline | Absolute time by which work must finish. |
| Remaining budget | Deadline minus time already spent. |
| Deadline propagation | Passing remaining time to downstream hops. |
| Cancellation | Aborting downstream work once the caller is gone. |
| Tail latency | Slowest small fraction of calls (p99). |
| Thread exhaustion | All worker threads blocked on slow calls. |
| Timeout cascade | Each layer timing out and amplifying load. |

### Quick comparison

| Timeout strategy | Static per-hop constants | Deadline-budgeted | Principal call |
|---|---|---|---|
| Behavior under slow chain | Upstream waits on abandoned work | Hops fail fast as budget depletes | Deadline propagation wins |
| Tuning | Guesswork per service | Derived from p99/p99.9 + SLO | Budget from user-facing SLO backward |
| Retry interaction | Retries may blow deadline | Retries bounded by remaining time | Combine with retry budget |

### Rules you must not break
- Every network/session/queue wait has a finite timeout.
- Each hop's timeout is strictly less than its caller's remaining deadline.
- Timed-out calls release resources immediately and are counted as failures by resilience policies.

### Numbers and limits to remember
- Budget example (1s edge SLO): edge→A 900ms, A→B 500ms, A local work 100ms, leaving 300ms buffer; B's timeout must be <500ms.
- Cross-AZ RTT ~1-3ms vs cross-region ~30-200ms: include real network RTT in timeout headroom, especially for multi-region calls.
- Set timeout near callee p99.9 (e.g. 1.2-1.5× p99.9 under healthy load) rather than p50, so normal tail latency does not trigger false timeouts.

### What breaks in production (and the fix)
- **Missing timeout:** A dependency hangs; caller threads/connection pool fill; every endpoint on the caller becomes unresponsive. *Fix:* Mandate timeouts in shared HTTP/DB clients and enforce via lint/admission policy; default-deny unbounded waits.
- **Timeout too tight:** Normal p99 latency (e.g. 350ms) exceeds a 200ms timeout; healthy requests fail and retries amplify the false failures. *Fix:* Base timeouts on measured p99/p99.9, monitor timeout_rate vs callee latency distribution.
- **Timeout cascading after commit:** Write committed on server, caller timed out and retried, duplicating the operation. *Fix:* Idempotency keys + persisted request results; propagate cancellation where supported.

### What to measure
- timeout_rate by caller/dependency/method (connect vs read timeout split).
- remaining_deadline_at_exit_ms (detects hops wasting budget).
- callee_p99/p99.9 vs configured_timeout (detects mis-tuned timeouts).
- connection_pool_saturation and in_flight_requests on timed-out paths.

### Security and privacy in plain words
- Timeouts also bound resource exhaustion from slowloris-style or malicious slow responses; enforce read/write timeouts on all inbound and outbound connections.
- Do not log full request payloads on timeout errors (may contain PII or tokens); log IDs, deadline, and phase.

### Real-world examples
1. Google's SRE practices treat deadlines as a first-class API design element (Stubby/gRPC propagate deadlines) so work that cannot meet the user's budget is abandoned early.
2. Netflix's Release It!-inspired resilience libraries require a timeout on every dependency call as the prerequisite for bulkheads and circuit breakers to function.

### Fast interview answers

#### Q1. How do you choose a timeout value in practice?

**Answer:** I start from the user-facing latency SLO and work backward, allocating a deadline budget across hops. For each call I measure the callee's p99/p99.9 under healthy load, add network RTT and queue headroom, and set the timeout slightly above that while ensuring it is below the caller's remaining deadline. Then I validate with load tests and alert on timeout_rate versus callee tail latency to catch drift.

#### Q2. What is the difference between a timeout and a deadline?

**Answer:** A timeout is a local maximum wait for one operation; a deadline is an absolute end-to-end time by which the whole request must complete. Deadlines propagate across hops and shrink as time passes; each hop's timeout is derived from the remaining deadline. Without propagated deadlines, each hop's independent timeout can sum to far more than the client is willing to wait.

#### Q3. A 'create order' call times out — did the order get created?

**Answer:** I cannot know from the timeout alone; the server may have committed before the response was lost. That is why state-changing calls carry a caller-generated idempotency key stored atomically with the created order, so a retry or status query resolves the outcome deterministically. I also avoid holding a DB transaction open across the call.

### Mistakes to avoid
- Leaving HTTP/database clients with infinite or default-long timeouts.
- Setting static timeouts larger than the upstream deadline.
- Treating a timeout as proof the operation did not execute on non-idempotent writes.

### 1-minute sign-off checklist
- [ ] All network/DB/queue waits have finite connect and request timeouts.
- [ ] Absolute deadline propagated from edge; per-hop timeout < remaining budget.
- [ ] Timeout values derived from measured p99/p99.9 + network headroom.
- [ ] Cancellation releases resources; write timeouts use idempotency keys.
- [ ] timeout_rate vs callee tail latency alert configured.

---

## 30 — Bulkhead


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Partition resources (thread pools, connection pools, concurrency quotas) per dependency or tenant so one saturated path cannot exhaust all capacity.

### Plain-English explanation (read this first)
Ships use watertight compartments so one leak does not sink the whole vessel. A bulkhead does that for resources: give each dependency or tenant its own thread pool, connection pool, or concurrency quota. If the payment dependency hangs, only the payment pool fills; product browsing keeps working normally.

### How it works — step by step
1. Identify dependencies and tenants that must not starve each other.
2. Size separate pools using Little's Law: concurrency ≈ RPS × p99 latency + headroom.
3. Use tiny or zero waiting queues and reject fast when a pool is full.
4. Pair every pool with timeouts and a circuit breaker.
5. Alert on saturation and rejection rate even during normal load.

### Picture
```plaintext
Shared pool (bad):  all calls -> [one 200-thread pool] -> X hangs => all 200 blocked
Bulkhead (good):
  Calls to X -> [pool X: 40 slots]  -> X (full -> reject fast)
  Calls to Y -> [pool Y: 40 slots]  -> Y (healthy, unaffected)
  Calls to Z -> [pool Z: 40 slots]  -> Z (healthy, unaffected)
```
```mermaid
flowchart LR
  R[Incoming Requests] --> S{By Dependency}
  S --> PX[Bounded Pool X]
  S --> PY[Bounded Pool Y]
  S --> PZ[Bounded Pool Z]
  PX --> DX[Dependency X
degraded]
  PY --> DY[Dependency Y
healthy]
  PZ --> DZ[Dependency Z
healthy]
  PX -->|pool full| REJ[Fail Fast / Shed]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Bulkhead | A resource compartment that isolates failures. |
| Thread pool | A bounded set of worker threads. |
| Semaphore | A lightweight concurrency counter/permit. |
| Connection pool | Bounded DB or HTTP connections per dependency. |
| Cell-based isolation | Splitting users into independent small cells. |
| Tenant isolation | Preventing one customer from consuming all capacity. |
| Queue bound | Limiting how many calls may wait for a pool. |
| Little's Law | Concurrency = arrival rate × average time in system. |
| Saturation | How full a resource pool is. |
| Rejection vs queueing | Fail fast vs silently growing latency. |

### Quick comparison

| Isolation mechanism | Thread pool | Semaphore / connection pool | Separate service/cell | Principal call |
|---|---|---|---|---|
| Isolation strength | Strong (bound threads) | Medium (bound concurrency) | Strongest (process/failure domain) | Match isolation to blast radius |
| Overhead | High (threads, context switch) | Low | High (ops + infra) | Prefer semaphores for many deps |
| Timeout enforcement | Interruptible work | Caller must cancel | Independent lifecycle | Combine with timeouts regardless |

### Rules you must not break
- Each isolated path has a bounded concurrency/queue capacity.
- Saturation of one bulkhead cannot consume the capacity of another.
- Full bulkheads fail fast within the caller's deadline, never queue unboundedly.

### Numbers and limits to remember
- Little's Law sizing: 500 RPS × 0.2s p99 = 100 concurrent calls needed; set pool to ~120-150 with a tiny/zero queue, and reject overflow.
- Cell-based isolation example: 100 cells of ~1% traffic each caps a bad deploy or hot-tenant failure to ~1% of users (Netflix/Amazon style).
- Idle-capacity tax: N equal pools sized for peak each require ~N× headroom; use shared spare capacity with strict borrowing limits when cost matters.

### What breaks in production (and the fix)
- **Shared pool still exists:** A team adds a new dependency call on the shared HTTP client pool; one hung dependency fills it and takes down everything. *Fix:* Generate per-dependency clients/pools from config and reject unpartitioned dependencies in architecture review.
- **Pool sized too small:** Normal peak traffic exceeds a bulkhead's limit, causing spurious 503s on a healthy dependency. *Fix:* Size from measured RPS × p99 latency with headroom; alert on bulkhead_rejection_rate during normal load.
- **Unbounded waiting queue:** Pool is bounded but its task queue is not, so latency grows silently until everything times out. *Fix:* Use tiny/zero queues with immediate rejection and deadline-aware admission.

### What to measure
- bulkhead_active_concurrency and bulkhead_rejection_rate per dependency/tenant (primary saturation signals).
- bulkhead_queue_depth and queue_wait_p99 (should stay near zero).
- pool_utilization vs Little's Law expected concurrency.
- error_rate and p99 per dependency to verify isolation during incidents.

### Security and privacy in plain words
- Per-tenant bulkheads are both a reliability and a fairness control: they prevent a single abusive or compromised tenant from consuming shared capacity (noisy-neighbor DoS).
- Isolated pools should carry tenant-scoped credentials/config so a breach in one cell cannot access another cell's data.

### Real-world examples
1. Netflix Hystrix used per-dependency thread pools as bulkheads; modern implementations often prefer lighter semaphore/connection-pool isolation via Resilience4j or Envoy circuit breakers + per-upstream limits.
2. AWS and Netflix use cell-based architecture (many small independent cells) as a coarse-grained bulkhead to cap regional blast radius to a small fraction of customers.

### Fast interview answers

#### Q1. How do you size a bulkhead pool?

**Answer:** Use Little's Law: required concurrency ≈ peak RPS × p99 latency for that dependency, then add headroom (e.g. 20-50%) and keep the waiting queue tiny or zero so overload rejects immediately rather than queuing. Validate with load tests and monitor rejection rate during normal peaks — if healthy traffic is rejected, the pool is too small.

#### Q2. Thread pool vs semaphore bulkhead — when do you use each?

**Answer:** Thread pools give strong isolation and can interrupt queued work, but each thread costs memory and context switching, so they do not scale to hundreds of dependencies. Semaphores/connection pools are lightweight and sufficient when timeouts and cancellation are enforced at the caller. I use separate processes/cells when I need independent deploy/scale or strong compliance isolation.

#### Q3. How does a bulkhead interact with circuit breakers and timeouts?

**Answer:** They form a layered defense: timeouts bound how long one call holds a slot, bulkheads bound how many concurrent calls a dependency can consume, and circuit breakers stop sending calls at all once the dependency is unhealthy. Without timeouts, bulkheads fill; without bulkheads, breakers react too late; together they fail fast and contain blast radius.

### Mistakes to avoid
- One global connection/thread pool shared by all dependencies.
- Bounded pools with unbounded queues.
- Too many tiny pools sized without Little's Law, causing false rejections.

### 1-minute sign-off checklist
- [ ] Scarce resource identified and partitioned per dependency/tenant/cell.
- [ ] Pool concurrency sized via RPS × p99 + headroom; queue bounded/zero.
- [ ] Full bulkhead fails fast within caller deadline.
- [ ] Combined with timeouts, circuit breakers, and retry budget.
- [ ] active_concurrency and rejection_rate instrumented per partition.

---

## 31 — Rate Limiter


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Cap the rate of requests from a client, tenant, or to a dependency using algorithms like token bucket or sliding window, rejecting excess with 429.

### Plain-English explanation (read this first)
Rate limiting caps how many requests a client, API key, or tenant may make in a time window. Excess calls get HTTP 429 with a `Retry-After` hint. It protects shared capacity from abuse and noisy neighbors — unlike load shedding, which protects a server that is already overloaded right now.

### How it works — step by step
1. Choose the identity key: IP, API key, user, tenant, or endpoint.
2. Pick an algorithm: token bucket for controlled bursts, sliding window for smoother limits.
3. Enforce client quotas at the edge and adaptive capacity limits inside services.
4. Return 429 with Retry-After and expose rate-limit headers.
5. Use atomic Redis/Lua counters across instances; document fail-open vs fail-closed.

### Picture
```plaintext
Client requests -> [Rate Limiter: token bucket per client/API key]
   tokens refill at r/sec, bucket capacity b (burst)
   token available -> allow; empty -> 429 + Retry-After
   External: Gateway quota | Internal: per-tenant + per-dependency budget
```
```mermaid
flowchart LR
  C[Client / Tenant] --> RL{Rate Limiter
Token Bucket}
  RL -->|token available| S[Protected Service]
  RL -->|empty| R[429 Too Many Requests
+ Retry-After]
  RL -.->|atomic state| ST[(Redis Lua / local quota)]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Token bucket | Tokens refill at a fixed rate; requests spend tokens; allows bursts. |
| Leaky bucket | Queues requests and drains them at a fixed rate. |
| Fixed window | N requests per calendar minute; boundary burst problem. |
| Sliding window log | Stores timestamps for exact recent-window counting. |
| Sliding window counter | Weighted approximation of previous + current window. |
| Burst capacity | Bucket size — how big a short spike is allowed. |
| Refill rate | Sustained requests/second permitted. |
| 429 Too Many Requests | Standard response for quota/throttle rejection. |
| Distributed counter | Shared atomic counter (e.g. Redis) across gateways. |
| Quota vs throttling | Business contract vs transient protection. |

### Quick comparison

| Algorithm | Token Bucket | Fixed Window | Sliding Window Log/Counter | Principal call |
|---|---|---|---|---|
| Burst | Controlled (capacity b) | 2x at boundaries | Smooth | Token bucket for API quotas |
| Memory | O(keys) | O(keys) | O(keys × requests) for log | Counter for approximate sliding |
| Accuracy | Exact average + burst | Approximate at edges | High | Choose by quota strictness |

### Rules you must not break
- Excess requests are rejected deterministically with 429 + Retry-After, never silently queued indefinitely.
- Limiter failure mode is deliberate (fail-open for availability vs fail-closed for strict quota/billing).
- Limits are keyed on authenticated identity where available, not just IP.

### Numbers and limits to remember
- Token bucket example: r=100 req/s, b=200 → sustained 100 RPS with up to 200-request burst; refill continuously rather than resetting at minute boundaries.
- Distributed limiter overhead: Redis Lua round trip ~0.5-2ms intra-AZ; local token bucket adds <0.1ms but permits up to N_instances × burst.
- Layered quotas: external client limit 1000 RPS → gateway total 50k RPS → per-tenant internal budget 200 RPS → per-dependency concurrency cap.

### What breaks in production (and the fix)
- **Limiter becomes a SPOF:** Every request calls Redis for quota; a Redis outage either blocks all traffic (fail-closed) or removes all limits (fail-open). *Fix:* Decide fail-open vs fail-closed per quota type; use local fallback buckets with synced rates and multi-AZ Redis.
- **Boundary burst:** Fixed-window counters reset at :00, doubling traffic for a second and stressing the backend. *Fix:* Token bucket or sliding-window counter instead of fixed window.
- **Wrong key = unfairness:** Limiting by NAT IP blocks all users behind one corporate proxy, or a single authenticated tenant bypasses limits by rotating IPs. *Fix:* Key on authenticated principal/tenant/API key first; IP only as unauthenticated fallback.

### What to measure
- rate_limit_rejections_total and rejected_ratio by client/key/route.
- token_bucket_available_tokens (detects chronic saturation).
- limiter_backend_latency_p99 and limiter_fail_open_total.
- protected_resource_utilization during rejection events (proves limits protect capacity).

### Security and privacy in plain words
- Rate limiting is the primary defense against credential stuffing, scraping, brute-force auth, and application-layer DoS — apply strict limits on login, token refresh, and expensive endpoints.
- Never trust client-supplied identifiers for quota keys; derive them from verified authentication to prevent quota evasion.

### Real-world examples
1. Kong, Envoy, and AWS API Gateway implement token-bucket/sliding-window quotas at the edge; Redis + Lua scripts are the standard exact distributed counter pattern.
2. GitHub, Stripe, and Twilio expose per-key rate limits with `Retry-After`/rate-limit headers so clients can self-throttle, while enforcing stricter internal budgets on expensive operations.

### Fast interview answers

#### Q1. How is rate limiting different from load shedding and bulkheads?

**Answer:** A rate limiter caps requests per unit time (long-term arrival rate, often per client/quota). A bulkhead caps concurrent in-flight work (resource protection per dependency). Load shedding drops low-priority work when the *server* is already overloaded. They complement each other: quota at the edge, bulkheads for dependencies, adaptive shedding under stress.

#### Q2. How do you implement exact distributed rate limiting without making Redis a SPOF?

**Answer:** Use an atomic Redis Lua script (check + decrement in one operation) across a multi-AZ Redis cluster with a bounded timeout; on Redis unavailability, fall back to per-instance local token buckets at rate/N so limits degrade gracefully instead of blocking or vanishing entirely. Choose fail-closed only for billing/quota contracts where over-serving is unacceptable.

#### Q3. Why is token bucket usually preferred over fixed window?

**Answer:** Fixed window allows nearly 2× the limit across a window boundary (end of one minute + start of the next), which can spike backend load. Token bucket refills continuously with a bounded burst capacity b, giving predictable average rate and controlled bursts — better aligned with both API quotas and backend protection.

### Mistakes to avoid
- Fixed-window counters causing boundary bursts.
- Keying limits on IP for authenticated traffic or trusting client-supplied IDs.
- Letting the limiter's shared store hard-block all traffic when it fails.

### 1-minute sign-off checklist
- [ ] Algorithm chosen (token bucket default) with rate and burst capacity defined.
- [ ] Keys derived from verified identity/tenant; weighted cost for expensive ops.
- [ ] Distributed atomicity approach and fail-open/closed behavior documented.
- [ ] 429 + Retry-After returned; quota vs shedding distinguished.
- [ ] Rejection ratio, token availability, and limiter latency instrumented.

---

## 32 — Fail Fast


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Reject a request immediately when preconditions or capacity are clearly unsatisfied, instead of doing wasted work that will inevitably fail.

### Plain-English explanation (read this first)
If a request clearly cannot succeed — bad token, quota used up, circuit open, server overloaded — reject it right away instead of burning work that will only fail later. Failing fast saves CPU, connections, and user wait time. Return a clear, classified error so the caller knows whether to retry or stop, and never fail open on security checks.

### How it works — step by step
1. Validate auth, schema, and quota at the edge before expensive work.
2. Check circuit state and concurrency caps before starting downstream calls.
3. Return structured errors (RFC 7807) tagged retryable or terminal.
4. Include Retry-After when throttling so well-behaved clients back off.
5. Keep authZ fail-closed: an unavailable policy service must not grant access.

### Picture
```plaintext
Request -> [AuthN/AuthZ?] -> [Schema valid?] -> [Deadline ok?]
        -> [Circuit OPEN?] -> [Capacity/Admission ok?] -> do work
   Any check fails -> immediate structured error (4xx/429/503), no downstream call
```
```mermaid
flowchart LR
  R[Request] --> G1{Auth / Schema}
  G1 -->|invalid| E1[4xx immediately]
  G1 --> G2{Deadline / Breaker / Capacity}
  G2 -->|unavailable| E2[429/503 + Retry-After
no downstream call]
  G2 -->|ok| W[Do Work + Call Dependencies]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Fail fast | Reject immediately when success is impossible. |
| Admission control | Deciding whether to accept work at all. |
| Precondition check | Cheap validation before expensive execution. |
| Structured error | Machine-readable error with code and reason. |
| Retryable vs terminal | Whether repeating the call can ever help. |
| RFC 7807 | Standard Problem Details format for HTTP errors. |
| Retry-After | Header telling the client when to try again. |
| Load shedding | Rejecting work because capacity is exhausted. |
| Circuit open | Fast rejection while a dependency is unhealthy. |
| Fail closed | Deny access when a security check cannot run. |

### Quick comparison

| Gate | What it rejects | When | Principal call |
|---|---|---|---|
| Auth/Schema | Deterministic invalid input | Always | Never call downstream for invalid data |
| Deadline | Requests whose budget is already spent | Always | Propagate absolute deadline |
| Circuit Breaker | Calls to known-unhealthy dependency | Sustained failures | Fail fast instead of queuing |
| Admission Control | Excess load when saturated | Under stress | Shed lowest priority first |

### Rules you must not break
- Requests that cannot succeed are rejected before consuming scarce downstream resources.
- Errors are structured and classify retryability explicitly.
- Overload rejection is prioritized by business value, not uniformly random.

### Numbers and limits to remember
- Fail-fast rejection cost: microseconds vs tens/hundreds of milliseconds for a doomed downstream path — under 10× overload this is the difference between stability and collapse.
- Admission threshold example: reject lowest-priority class when in-flight requests exceed 80% of Little's Law capacity or p99 queue wait exceeds 50ms.
- Target: near-zero downstream calls for requests rejected by auth/schema/circuit gates (verify with tracing).

### What breaks in production (and the fix)
- **Failing fast too aggressively:** Aggressive admission checks reject healthy traffic during brief spikes, causing client retry storms that make things worse. *Fix:* Use hysteresis, minimum-window guards, jitter, and capacity headroom; coordinate with client backoff.
- **Opaque errors:** Returning generic 500 for overload causes clients to retry immediately without backoff. *Fix:* Return 429/503 with Retry-After and structured retryability so clients back off correctly.
- **Late validation:** Schema/business validation happens after several downstream calls, wasting capacity on requests that would fail. *Fix:* Move validation to the edge/gate and share schemas between gateway and service.

### What to measure
- rejection_rate and rejected_volume by gate (auth/schema/deadline/breaker/admission) and priority class.
- downstream_calls_for_rejected_requests_total (should be zero).
- work_time_on_failed_requests_p99 (detects late failure).
- client_retry_after_honor_rate and load_recovery_time.

### Security and privacy in plain words
- Failing fast on authentication/authorization before any data access is a core security control against unauthorized enumeration and resource abuse.
- Ensure error messages do not leak internal details (stack traces, schema internals, existence of other tenants' resources) while still being actionable.

### Real-world examples
1. Envoy's circuit breaking and admission control reject excess requests at the proxy before they reach overloaded upstreams; adaptive concurrency (e.g. Netflix's concurrency-limits) uses round-trip-time signals to gate admission.
2. Well-designed APIs (Stripe, Twilio) return structured, classified errors with retry guidance so fail-fast rejections do not trigger blind client retries.

### Fast interview answers

#### Q1. Where in the request path should fail-fast checks live?

**Answer:** As early as possible and ordered by cost/certainty: authN/authZ and schema validation at the edge/gateway, then deadline and circuit-breaker checks at the service boundary, then admission/concurrency checks before acquiring DB/broker connections. The goal is zero downstream calls for requests that cannot succeed.

#### Q2. How do you avoid fail-fast rejections causing a client retry storm?

**Answer:** Return explicit 429/503 with Retry-After and structured retryability, enforce client-side backoff with full jitter and retry budgets, and use hysteresis/minimum-window guards on the server's admission gates so brief spikes do not oscillate between accepting and rejecting.

#### Q3. How should a service decide *which* requests to fail fast under overload?

**Answer:** By business priority: protect critical user journeys and contracted tiers, and shed background jobs, analytics, or low-priority tenants first. Implement this with priority classes/queues and admission thresholds rather than uniform random rejection, and make the policy explicit in the SLO.

### Mistakes to avoid
- Validating inputs after calling downstream services.
- Returning opaque 500s for overload without Retry-After or retry classification.
- Uniform random rejection that drops critical traffic alongside low-priority work.

### 1-minute sign-off checklist
- [ ] Guards ordered cheapest-first: auth, schema, deadline, breaker, admission.
- [ ] Zero downstream calls for requests rejected by early gates.
- [ ] Structured RFC 7807 errors with retryability and Retry-After.
- [ ] Priority-based shedding policy defined under overload.
- [ ] Hysteresis/jitter prevents oscillation and retry storms.

---

## 33 — Fallback


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Return a safe, bounded alternative result when a dependency fails or the circuit is open, preserving core user value without masking corruption.

### Plain-English explanation (read this first)
When the main path fails, a fallback supplies a safe backup answer: a cached value, a default, or a simpler service. If recommendations are down, show popular products instead of breaking the page. The goal is to preserve user value without hiding corruption — money, identity, and security checks must never silently fall back to a wrong answer.

### How it works — step by step
1. Decide per dependency whether its failure is optional or fatal.
2. Precompute or cache the fallback so it is ready before an incident.
3. Mark fallback responses clearly in logs and, when relevant, in the UI.
4. Check that the fallback does not overload another dependency.
5. Never bypass authorization or invent financial balances.

### Picture
```plaintext
Primary call fails / breaker OPEN / deadline exceeded
  -> Fallback decision: cached value | static default | deferred queue | minimal response
  -> Attach freshness/correctness marker (e.g. stale=true, as_of=timestamp)
  -> NEVER substitute plausible data for a required invariant (price, balance, auth)
```
```mermaid
flowchart LR
  R[Request] --> P[Primary Dependency Call]
  P -->|success| OK[Authoritative Result]
  P -->|fail / timeout / OPEN| F{Fallback Policy}
  F -->|cached / default / deferred| ALT[Bounded Alternative
+ freshness marker]
  F -->|required invariant| ERR[Explicit Error
no misleading data]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Fallback | An alternative answer when the primary fails. |
| Cached response | A previously computed result, possibly stale. |
| Default response | A fixed safe value (e.g. empty recommendations). |
| Static content | Prebuilt data that needs no live dependency. |
| Read-only mode | Allow reads, block writes during an outage. |
| Degraded response | A valid but reduced answer. |
| Fail open | Continue without the dependency (for optional features). |
| Fail closed | Reject when correctness/security depends on it. |
| Stale data | Outdated cached information; must be labeled. |
| Fallback overload | Falling back to a backup that also collapses. |

### Quick comparison

| Fallback type | Freshness | Risk | Good use | Principal call |
|---|---|---|---|---|
| Cached last-known-good | Stale (bounded by TTL) | Outdated decisions | Catalog, recommendations | Add as_of + staleness budget |
| Static/default | Generic, not personalized | Poor relevance | Feature flags, fallback UI | Safe for non-critical UI |
| Deferred durable queue | Eventually processed | User expects completion | Order intake, uploads | Show pending status honestly |
| Explicit error | N/A | User-visible failure | Payments, auth, balances | Mandatory for hard invariants |

### Rules you must not break
- Fallbacks are bounded, non-recursive, and never mask data-integrity or authorization failures.
- Stale/degraded results carry explicit freshness markers.
- Required invariants fail explicitly instead of returning plausible substitutes.

### Numbers and limits to remember
- Cache TTL example: 5-60s for fast-changing catalog data with `as_of` in response; longer only for truly stable reference data.
- Fallback latency budget: should be an order of magnitude cheaper than the primary path (in-memory or static, <1-5ms), otherwise it adds load under the exact outage it is meant to contain.
- Degraded-path coverage: load/chaos-test the fallback path itself — teams that never exercise fallbacks discover they are broken during real incidents.

### What breaks in production (and the fix)
- **Fallback masks corruption:** A failed payment service returns HTTP 200 with a cached 'paid' status for a new order, leading to fulfillment without payment. *Fix:* Classify required invariants as fail-explicit; never serve cached authoritative state for a new entity.
- **Recursive fallback:** Primary DB fails; fallback reads Redis; Redis is also down (or was the cause), turning one outage into two. *Fix:* Keep fallbacks self-contained/in-memory or on an independently healthy tier; test with chaos.
- **Silent staleness:** Response looks normal while data is 3 hours old; users and downstream services make wrong decisions. *Fix:* Include freshness metadata and UI indicators; alert on fallback_rate and cache age.

### What to measure
- fallback_invocation_rate by dependency and trigger (timeout / breaker OPEN / error).
- fallback_cache_age_p99 and stale_response_served_total.
- fallback_latency_p99 and fallback_error_rate (fallbacks must work).
- degraded_user_journey_rate and reconciliation_rate for deferred work.

### Security and privacy in plain words
- A fallback must never weaken authorization: if the authZ service is unavailable, fail closed (deny), never 'allow' by default.
- Cached fallback data must preserve tenant scoping — a cross-tenant cache key leak under fallback is a confidentiality breach.

### Real-world examples
1. Netflix's resilience design deliberately returns personalized-but-degraded recommendations (cached/popular titles) when a dependency is down, while failing explicitly on playback entitlement checks.
2. Retail checkout systems commonly degrade by hiding optional recommendations/reviews and disabling express payment rather than showing stale prices or accepting unconfirmed payments.

### Fast interview answers

#### Q1. How do you decide whether a dependency should have a fallback at all?

**Answer:** I classify the data: if it is a required invariant (price, payment status, authorization, inventory commitment), fallbacks must fail explicitly rather than substitute plausible values. If it is informational or optional (recommendations, reviews, display metadata), a bounded cached/default fallback preserves user value. I also verify the fallback is genuinely cheaper and independent of the failing dependency.

#### Q2. What is the danger of 'serve stale cache' as a universal fallback?

**Answer:** Stale data looks authoritative, so users and downstream services make decisions on facts that may no longer be true — especially dangerous for balances, availability, and permissions. Always include freshness metadata (`stale`, `as_of`), bound TTL to the business tolerance, and reserve cached fallbacks for non-critical reads.

#### Q3. How do you test fallbacks so they actually work in an incident?

**Answer:** Exercise them deliberately: inject latency/errors or open breakers in staging and production chaos drills for critical paths, assert the fallback's latency, correctness, and freshness markers, and alert on fallback_error_rate. An untested fallback is usually broken (bad cache key, missing credentials, recursive dependency).

### Mistakes to avoid
- Catching all exceptions and returning a generic empty/default response that hides real failures.
- Serving cached authoritative state for newly created entities.
- Fallbacks that depend on the same failing infrastructure.

### 1-minute sign-off checklist
- [ ] Per-dependency fallback strategy classified by freshness/invariant criticality.
- [ ] Required invariants fail explicitly; no plausible substitute data.
- [ ] Freshness/correctness markers included in degraded responses.
- [ ] Fallback bounded, non-recursive, and chaos-tested.
- [ ] fallback_rate, cache age, and fallback_error_rate instrumented.

---

## 34 — Graceful Degradation


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Intentionally reduce non-essential functionality under stress or partial failure so core user journeys remain available within the SLO.

### Plain-English explanation (read this first)
Under stress or partial outage, deliberately turn off optional features so the critical journey keeps working. On a shopping site, browsing and checkout stay alive while recommendations, reviews, and analytics are disabled or delayed. This is a product decision made before the incident, not an improvised panic switch.

### How it works — step by step
1. Classify features with product owners as Critical / Important / Optional.
2. Define each optional feature's degraded mode: off, cached, or async.
3. Wire feature flags and priority queues for fast, reversible toggling.
4. Set trigger conditions (SLO burn, saturation, dependency failure).
5. Communicate degradation honestly and track user-facing SLIs.

### Picture
```plaintext
Normal:     Browse + Search + Checkout + Recommendations + Reviews + Personalization
Degraded 1: disable Recommendations, Reviews (optional features off)
Degraded 2: static catalog pages, no personalization; Checkout fully functional
Underlying: feature flags + priority queues + circuit breakers + load shedding
```
```mermaid
flowchart LR
  M[Capacity / SLO Signals] --> D[Degradation Controller
or Runbook/Flags]
  D -->|level 1| OFF1[Disable Optional Features]
  D -->|level 2| OFF2[Serve Static / Simplified Paths]
  D -->|protect| CORE[Critical Journey:
Browse + Checkout]
  CORE --> U[User
with clear status]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Graceful degradation | Reducing nonessential function to protect core function. |
| Critical / Important / Optional | Priority tiers agreed with the business. |
| Feature flag | A runtime switch to turn behavior on/off. |
| Priority queue | Processing critical work ahead of optional work. |
| Degraded mode | The explicitly reduced behavior. |
| Load shedding distinction | Shedding rejects work; degradation reduces features. |
| Fail open vs fail closed | Whether failure permits or blocks the action. |
| User-facing SLI | Measures what customers actually experience. |
| Reversibility | Ability to restore full function quickly. |
| Product decision | Which features matter most is a business call. |

### Quick comparison

| Mode | Tier 0 (Critical) | Tier 1 (Deferrable) | Tier 2 (Optional) | Principal call |
|---|---|---|---|---|
| Normal | Full | Full | Full | Baseline |
| Reduced | Full | Cached / slower | Off |  shed optional first |
| Minimal | Full (simplified) | Queued / off | Off | Protect revenue + trust |
| Recovery | Full | Replay backlog | Gradual ramp | Hysteresis + canary |

### Rules you must not break
- Tier 0 user journeys remain within SLO at every degradation level.
- Degradation is triggered by explicit, measurable signals and is reversible.
- Users/operators are informed; degraded output is labeled, never disguised as normal.

### Numbers and limits to remember
- Trigger example: enter 'reduced' when p99 > 1.5× SLO for 5min OR fast error-budget burn; enter 'minimal' when saturation >85% or Tier 0 p99 breaches SLO; exit only after 15min stability.
- Capacity reclaim example: disabling recommendations + reviews can cut fan-out by 40-60% and free DB/broker capacity for checkout during a traffic spike.
- Recovery backlog: deferrable work queued during degradation must be replayed within a defined window (e.g. <1h) with idempotent handlers.

### What breaks in production (and the fix)
- **Ad-hoc degradation during incidents:** Engineers disable random features manually under pressure with no runbook, breaking a hidden dependency of checkout. *Fix:* Pre-defined tiers, tested flags, and game-day drills with product sign-off.
- **Degradation flapping:** Auto-toggling on a noisy metric oscillates between modes, making behavior worse than staying in one mode. *Fix:* Hysteresis, minimum dwell time, smoothed signals, and manual override.
- **Hidden coupling to 'optional' features:** Checkout actually depends on the recommendation service for a promo code; turning it off breaks checkout. *Fix:* Map real dependencies via tracing and contract tests before classifying a feature optional.

### What to measure
- current_degradation_level and degradation_transition_total with trigger reason.
- tier0_slo_compliance and tier0_p99 during degraded modes (the core proof).
- shed_feature_rate and deferred_work_queue_depth / replay_lag.
- recovery_time_to_normal and flag_propagation_latency.

### Security and privacy in plain words
- Degradation must never disable security controls (authN/authZ, fraud checks, audit logging) to save capacity — protect or fail closed on those paths instead.
- Feature-flag systems that control degradation are privileged infrastructure: authenticated, audited, and protected from accidental global changes.

### Real-world examples
1. Netflix's 'degrade gracefully' practices disable non-critical features (e.g. personalized rows) while protecting playback, validated through Chaos Monkey/Fit tests.
2. Major retailers during peak sales intentionally disable reviews, recommendations, and non-essential personalization to keep browse and checkout within latency budgets.

### Fast interview answers

#### Q1. How do you decide which features to turn off first under load?

**Answer:** I classify features into tiers with product/business owners based on user and revenue criticality, then verify actual dependencies with tracing so a 'optional' feature is not secretly required by checkout. Tier 2 enhancements (recommendations, analytics, reviews) shed first; Tier 0 journeys (auth, browse, checkout) get protected capacity and bulkheads.

#### Q2. What is the difference between graceful degradation and load shedding?

**Answer:** Load shedding is the mechanism of rejecting excess requests (usually lowest-priority first) when overloaded. Graceful degradation is the broader product/system response: reducing functionality, serving simplified/static paths, and communicating status so the remaining traffic still gets a usable experience. Degradation uses shedding plus fallbacks, flags, and prioritized capacity.

#### Q3. How do you prevent degradation from flapping during recovery?

**Answer:** Use smoothed signals, hysteresis thresholds (different enter/exit thresholds), a minimum dwell time per mode, and gradual ramping of restored features behind canaries. Always provide a manual override with clear ownership during incidents.

### Mistakes to avoid
- Unplanned, undocumented feature disabling during incidents.
- Turning off security/fraud/audit controls as a 'performance optimization'.
- No hysteresis, causing oscillation between normal and degraded modes.

### 1-minute sign-off checklist
- [ ] Features assigned tiers with product/business sign-off and dependency verification.
- [ ] Discrete degradation levels with measurable triggers and hysteresis.
- [ ] Tier 0 journeys protected by bulkheads/priority and tested under load.
- [ ] Honest user/operator status and deferred-work replay plan.
- [ ] Degradation modes exercised in game days; manual override available.

---

## 35 — Health Check


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Expose readiness, liveness, and startup probes so orchestrators can avoid routing to unhealthy instances and restart stuck processes.

### Plain-English explanation (read this first)
An orchestrator needs to know three different things: Has the app finished starting up? Is the process alive (not deadlocked)? Can it serve traffic right now? Kubernetes calls these startup, liveness, and readiness probes. Mixing them into one '/health' that also pings the database is a classic mistake: a brief DB blip makes every instance fail and turns a small problem into a total outage.

### How it works — step by step
1. Expose separate startup, liveness, and readiness checks.
2. Keep liveness strictly local (process alive, event loop responsive).
3. Make readiness reflect local ability to serve critical traffic.
4. Bound every check with a short timeout; a hanging probe is worse than a failing one.
5. On shutdown, flip readiness false immediately and drain in-flight requests.

### Picture
```plaintext
Kubernetes probes (distinct purposes):
  startupProbe:  slow boot (migrations, cache warm-up) -> delays liveness
  livenessProbe: process alive / event loop not deadlocked -> else RESTART
  readinessProbe: can serve critical traffic (local deps warm) -> else REMOVE from Service endpoints
  NEVER make liveness depend on remote DB/broker availability
```
```mermaid
flowchart LR
  K[Kubelet] -->|startupProbe| S[Startup: boot complete?]
  S -->|ok| L[livenessProbe
process alive?]
  L -->|fail| R[Restart Container]
  L -->|ok| RD[readinessProbe
ready for traffic?]
  RD -->|ok| EP[Add to Service Endpoints]
  RD -->|fail| RM[Remove from Endpoints
no restart]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Startup probe | Gives slow initialization time before liveness kicks in. |
| Liveness probe | Answers 'should the orchestrator restart this process?' |
| Readiness probe | Answers 'should the load balancer send traffic here?' |
| Shallow check | Checks only the local process. |
| Deep check | Also checks remote dependencies (use carefully). |
| Process health | Alive and not deadlocked. |
| Traffic readiness | Warm caches, config loaded, able to serve. |
| Probe interval/timeout | How often a probe runs and how long it may take. |
| Health flapping | Rapidly toggling healthy/unhealthy. |
| Endpoint withdrawal | Removing an instance from the load balancer. |

### Quick comparison

| Probe | Failure action | Should check | Must NOT check | Principal call |
|---|---|---|---|---|
| startupProbe | Delay liveness/restarts | Boot/migration/warm-up progress | Remote dependencies | Use for slow starts |
| livenessProbe | Restart container | Process responsiveness/deadlock | DB/broker/third-party | Keep minimal and local |
| readinessProbe | Remove from endpoints | Local ability to serve traffic | All-instance-wide remote outage | Avoid mass withdrawal |

### Rules you must not break
- Liveness never depends on remote downstream availability.
- Readiness reflects ability to serve, with failure removing (not restarting) the instance.
- Probes are cheap, fast, bounded, and integrated with graceful shutdown/draining.

### Numbers and limits to remember
- Typical starting values: liveness period 10-30s, timeout 1-3s, failureThreshold 3; readiness period 5-10s, failureThreshold 2-3; startupProbe period 5-10s with failureThreshold sized to max boot time (e.g. 30×5s = 150s).
- Rolling deploy drain: preStop sleep 5-15s (or until in-flight requests = 0) after readiness flips failing, aligned with load-balancer deregistration delay.
- Probe cost target: <1-5ms local check; zero DB queries for liveness.

### What breaks in production (and the fix)
- **Cascading readiness withdrawal:** Readiness checks the shared DB; a brief DB slowdown makes every pod unready, removing all instances and amplifying the outage. *Fix:* Keep liveness local; make readiness tolerant/degraded or use dependency circuit breakers instead of mass withdrawal.
- **Liveness kills during startup:** Long cache warm-up exceeds liveness threshold; Kubernetes restart-loops the pod forever. *Fix:* Add startupProbe with a generous boot budget so liveness starts only after initialization.
- **In-flight requests dropped on deploy:** Pod terminates immediately on SIGTERM while still in Service endpoints. *Fix:* Flip readiness failing, use preStop drain delay, and handle SIGTERM to finish in-flight work.

### What to measure
- readiness_probe_failure_rate and liveness_restart_count per deployment (restart storms).
- startup_duration_p99 vs startupProbe budget.
- in_flight_requests_dropped_on_termination (should be zero).
- endpoint_registration_churn (flapping endpoints indicate mis-tuned thresholds).

### Security and privacy in plain words
- Health endpoints often run unauthenticated on internal ports — never expose operational details, stack traces, or dependency credentials in their responses, and restrict access to the internal network/mesh.
- Do not allow health checks to trigger state-changing actions or leak tenant/data counts.

### Real-world examples
1. Kubernetes' three-probe model (startup/liveness/readiness) is the standard reference; countless outages have traced back to 'readiness checks the database' causing mass endpoint withdrawal.
2. Google SRE's recommendation that liveness checks be minimal and local, with readiness controlling load balancing, underpins modern orchestrator health design.

### Fast interview answers

#### Q1. Why should liveness probes NOT check downstream dependencies?

**Answer:** Because liveness failure restarts the container. If every instance's liveness depends on a shared database or broker, a transient dependency outage restarts the entire fleet simultaneously, turning a brief slowdown into a restart storm and making recovery slower. Liveness should only detect a stuck/deadlocked local process; readiness handles traffic eligibility.

#### Q2. How do you handle slow application startup without restart loops?

**Answer:** Use a startupProbe with a failure threshold covering the worst-case boot time (migrations, cache warm-up, JIT); kubelet disables liveness/readiness until startup succeeds. Once started, normal liveness/readiness thresholds apply.

#### Q3. What is the correct shutdown sequence for zero dropped requests?

**Answer:** On SIGTERM: immediately mark readiness failing so the orchestrator/load balancer stops sending new requests, wait for endpoint deregistration to propagate (preStop delay or explicit drain), finish in-flight requests until their deadline, then exit. Verify with a deploy test asserting zero 502/503 during rolling updates.

### Mistakes to avoid
- One generic /health endpoint used for both liveness and readiness that queries every dependency.
- Aggressive liveness thresholds that restart pods during slow startup.
- Terminating pods without draining readiness/in-flight requests.

### 1-minute sign-off checklist
- [ ] Distinct startup, liveness, and readiness probes with documented semantics.
- [ ] Liveness strictly local; readiness avoids all-instance dependency withdrawal.
- [ ] Probe latency <5ms and bounded timeout; no heavy queries.
- [ ] startupProbe budget covers measured worst-case boot time.
- [ ] Graceful shutdown: readiness off → drain → exit; zero dropped requests.

---

## 36 — Load Shedding


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Reject or degrade low-priority work when a service is overloaded, protecting critical requests and preventing metastable collapse.

### Plain-English explanation (read this first)
When 50,000 RPS arrive but the service can only handle 10,000, accepting everything crashes it and everyone loses. Load shedding intentionally rejects low-priority work so critical work survives. Rate limiting restricts how much a client may send; shedding reacts to the server's real capacity at this moment.

### How it works — step by step
1. Classify traffic by business priority (payments > checkout > recommendations > analytics).
2. Measure real saturation: CPU, queue depth, in-flight requests, and latency.
3. Reject or defer the lowest-priority class first as saturation climbs.
4. Drop work that cannot finish before its deadline.
5. Return fast 503/429 and alert on shed rate per priority class.

### Picture
```plaintext
Requests -> [Admission Controller: priority + in-flight/queue-age/CPU limits]
  Tier 0 (critical): admit while capacity reserved
  Tier 1: admit with tighter limits
  Tier 2 (background/low-tier): reject 503 + Retry-After when pressure rises
  => bounded latency for admitted work; no unbounded queues
```
```mermaid
flowchart LR
  R[Requests] --> AC{Admission Control
priority + saturation}
  AC -->|admitted| W[Bounded Work Queue
+ Processing]
  AC -->|shed| S[503/429 + Retry-After
or defer to queue]
  SIG[Latency / Queue Age
In-flight / CPU] --> AC
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Load shedding | Intentionally dropping work to protect the system. |
| Priority-based shedding | Shed optional work before critical work. |
| Random shedding | Reject a uniform percentage of requests. |
| Probabilistic shedding | Rejection probability rises with utilization. |
| Deadline-based shedding | Drop requests that cannot meet their deadline. |
| Queue-based shedding | Reject when queues exceed a limit. |
| Resource-based shedding | Reject when CPU/memory/pools hit thresholds. |
| Rate limiting distinction | Client quota vs server self-protection. |
| Admission control | The decision to accept or reject incoming work. |
| Business-aware shedding | Protecting high-value transactions first. |

### Quick comparison

| Policy | Uniform rejection | Priority-based shedding | Principal call |
|---|---|---|---|
| Fairness | Random/equal drop | Critical journeys protected | Priority wins for revenue/trust |
| Complexity | Simple threshold | Class tagging + reserved capacity | Justify priority with business tiers |
| Failure mode | May drop checkout while background survives | Needs correct classification | Verify tiers with tracing/tests |

### Rules you must not break
- Work is rejected before queues exceed the latency budget.
- Higher-priority traffic is protected; shedding order follows business value.
- Shed responses are explicit and guide clients to back off (Retry-After).

### Numbers and limits to remember
- Little's Law admission cap: at 2,000 RPS and a 200ms latency budget, cap in-flight work around ~400 (with headroom); reject beyond that instead of queueing.
- Oldest-queue-age trigger: shed when the oldest queued item approaches the remaining deadline (e.g. >100ms of a 200ms budget) — a direct proxy for latency SLO violation.
- Retry coupling: if clients ignore Retry-After and retry immediately, shed traffic can multiply; enforce client retry budgets and jitter.

### What breaks in production (and the fix)
- **Metastable collapse:** Service keeps accepting work during a downstream slowdown; queues grow, all requests time out, and the system never recovers even after downstream is healthy. *Fix:* Admission control on in-flight count/queue age/RTT, fast rejection, and prioritized shedding.
- **Shedding the wrong traffic:** Uniform random 503s drop checkout requests while background analytics still consumes capacity. *Fix:* Priority classes with reserved capacity for Tier 0 and periodic validation of classification.
- **Shedding without backoff:** Clients retry shed requests immediately with no jitter, re-overloading the service. *Fix:* Retry-After, structured retryability, client retry budgets, and full jitter.

### What to measure
- shed_rate and admitted_rate by priority class and trigger reason.
- oldest_queue_item_age and in_flight_count vs admission cap.
- tier0_latency_p99 and tier0_success_rate during shedding events (proof it works).
- client_retry_after_shed_rate (detects clients amplifying overload).

### Security and privacy in plain words
- Prioritized shedding prevents a single abusive or low-value tenant from degrading service for everyone — per-tenant admission caps are a fairness/security control.
- Do not allow client-controlled priority headers to self-promote; derive priority from authenticated identity/route policy.

### Real-world examples
1. Google SRE's 'load shedding' and adaptive concurrency work documents how queue-age/RTT-based admission prevents metastable overload in search and infrastructure services.
2. Netflix's concurrency-limits library uses round-trip-time gradients to reject excess requests before latency violates the SLO, paired with priority handling for critical traffic.

### Fast interview answers

#### Q1. What is metastable failure and how does load shedding prevent it?

**Answer:** Metastable failure is a self-sustaining overloaded state: the service accepts more work than it can complete, queues grow, everything times out, and even after the original trigger clears the accumulated backlog/retries keep it saturated. Load shedding prevents entry into that state by rejecting excess work at admission based on in-flight/queue age/RTT so admitted requests still finish within the latency budget.

#### Q2. Why not just autoscale instead of shedding?

**Answer:** Autoscaling is too slow for sudden spikes or downstream slowdowns (minutes vs milliseconds), and scaling cannot help when a shared dependency is the bottleneck. Shedding acts immediately to preserve the SLO while autoscaling catches up; they are complementary, not alternatives.

#### Q3. How do you choose which requests to shed first?

**Answer:** By business priority derived from authenticated identity and route policy — shed background jobs, analytics, and low-tier/optional features first, reserving capacity for critical user journeys and contracted SLAs. Never trust client-supplied priority headers, and verify the classification against real traffic with tracing.

### Mistakes to avoid
- Unbounded queues that convert overload into universal timeouts.
- Uniform random rejection that drops critical traffic alongside batch work.
- Shedding without Retry-After or client backoff, triggering retry storms.

### 1-minute sign-off checklist
- [ ] Admission cap derived from Little's Law / latency budget; queues bounded.
- [ ] Priority classes with reserved Tier 0 capacity; priority derived from auth/policy.
- [ ] Leading signals (queue age, in-flight, RTT) with hysteresis.
- [ ] 429/503 + Retry-After and client retry budgets/jitter.
- [ ] tier0_slo_during_shedding and shed_rate instrumented and game-day tested.

---

## 37 — Hedged Requests


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Issue a duplicate request to a second replica after a short delay and use the first response, cutting tail latency at the cost of extra load.

### Plain-English explanation (read this first)
In a large system, a few requests are slow because one replica hit a bad disk or a GC pause. A hedged request sends a duplicate to another replica after a short wait (say, p95), takes whichever reply arrives first, and cancels the loser. It cuts tail latency for idempotent reads, but adds extra load — never hedge writes or hedge during system-wide overload.

### How it works — step by step
1. Use only for idempotent, read-only operations.
2. Set the hedge delay near the p95 latency of the primary call.
3. Send at most one extra request to an independent replica.
4. Cancel the losing request to reclaim work.
5. Disable hedging when replicas or the whole system are saturated.

### Picture
```plaintext
t=0:     send Request to Replica A
         (first response wins; loser cancelled)
t=50ms:  if A not answered, send identical Request to Replica B (hedge)
         use min(A_latency, 50ms + B_latency)  -> cuts p99 tail
```
```mermaid
flowchart LR
  R[Client Request] -->|t=0| A[Replica A]
  R -->|after hedge delay if pending| B[Replica B]
  A --> F{First Response Wins}
  B --> F
  F --> OUT[Return + Cancel Loser]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Hedged request | A duplicate sent because the original is slow, not failed. |
| Tail latency | The slowest small fraction of calls (p95/p99). |
| Hedge delay | How long to wait before firing the duplicate. |
| Replica independence | Different hosts/AZs so the same hiccup does not hit both. |
| Cancellation | Stopping the losing request where supported. |
| Idempotent read | Safe to run twice with no side effects. |
| Extra load budget | The acceptable percentage of duplicate work. |
| First-success wins | Return the quickest valid response. |
| Retry vs hedge | Retry follows failure; hedge fires while still waiting. |
| Write hazard | Hedging writes can double-apply side effects. |

### Quick comparison

| Technique | Hedged Request | Retry | Principal call |
|---|---|---|---|
| Trigger | No response within hedge delay (still in flight) | Failure/timeout | Hedge for tail latency, retry for failures |
| Extra load | Small, bounded fraction of traffic | Can spike under failure | Cap hedge budget; disable in brownout |
| Safety | Requires idempotent/version-safe ops | Requires idempotency on writes | Never hedge non-idempotent writes |
| Best for | Replicated stateless reads with GC/slow-node tails | Transient errors | Combo: hedge reads, budgeted retry on failures |

### Rules you must not break
- Only idempotent operations are hedged (or writes with a shared idempotency key).
- Hedge ratio is bounded and disabled under dependency overload.
- The losing request is cancelled; first valid response wins with version awareness.

### Numbers and limits to remember
- Google's 'The Tail at Scale' showed hedged requests can cut p99 latency dramatically (e.g. from hundreds of ms to tens of ms) with only ~5-10% extra requests when hedge delay is set near p95.
- Hedge delay example: if healthy read p95 = 40ms and p99 = 150ms, hedge at ~50ms so only the slowest ~5-10% of requests duplicate.
- Hedge budget cap: <=5-10% extra request volume; auto-disable when dependency error_rate >1% or saturation >80%.

### What breaks in production (and the fix)
- **Hedge storm during overload:** A dependency slows globally, every request passes the hedge delay, and traffic instantly doubles, deepening the outage. *Fix:* Adaptive hedge budget tied to dependency health; disable hedging when error rate/saturation/latency degrade.
- **Duplicate non-idempotent side effects:** Hedging a 'create' or 'charge' operation commits twice on two replicas. *Fix:* Restrict to idempotent reads or share an idempotency key across both attempts.
- **Inconsistent replicas:** Replica A returns stale value and wins before fresher Replica B responds. *Fix:* Compare monotonic versions/timestamps where correctness matters, or hedge only strongly consistent/linearizable reads.

### What to measure
- hedged_request_ratio (extra requests / total) and hedge_win_rate.
- p99/p99.9 latency with vs without hedging (measured via flags/A-B).
- hedge_trigger_rate by replica/zone (identifies consistently slow instances).
- cancelled_loser_requests_total and extra_load_during_degradation.

### Security and privacy in plain words
- Hedged requests duplicate calls carrying the same credentials — ensure replay/nonce checks or rate limiters do not treat the legitimate hedge as an attack or double-count quotas.
- Hedging across regions can replicate request data to another jurisdiction; respect data-residency rules when choosing hedge targets.

### Real-world examples
1. Google's 'The Tail at Scale' (Dean & Barroso) introduced hedged requests and tied-requests as core techniques for large fan-out systems where p99 of many replicas dominates user latency.
2. Distributed search (Elasticsearch/OpenSearch) and bigtable-style stores commonly use hedged queries across replica shards to mask slow nodes and GC pauses.

### Fast interview answers

#### Q1. How is a hedged request different from a retry?

**Answer:** A retry happens *after* a call fails or times out, so the user already waited that duration. A hedge fires *while the first call is still in flight* after a short delay, racing two replicas and taking the first answer — reducing tail latency rather than just recovering from failure. Both consume extra capacity and require idempotency, but hedging is a latency optimization with a strict budget.

#### Q2. What happens if you hedge during a dependency brownout?

**Answer:** You double the load on an already-struggling dependency and can turn a slowdown into an outage — the exact opposite of the goal. That is why hedging must be budget-capped and automatically disabled when dependency error rate, latency, or saturation crosses a threshold.

#### Q3. Can you hedge write operations?

**Answer:** Only with a shared idempotency key that all replicas honor atomically, so duplicate execution yields the same single result. In practice I hedge idempotent reads (the dominant tail-latency problem) and avoid hedging writes unless the operation is explicitly idempotent and version-safe.

### Mistakes to avoid
- Hedging non-idempotent writes without idempotency keys.
- No hedge budget or health-based disable switch.
- Setting hedge delay so short that most requests duplicate under normal load.

### 1-minute sign-off checklist
- [ ] Only idempotent/version-safe operations hedged.
- [ ] Hedge delay tuned near healthy p95; loser request cancelled.
- [ ] Extra-load budget <=5-10%; auto-disable on dependency degradation.
- [ ] p99 improvement and hedge ratio measured via A/B or flags.
- [ ] Quotas/replay checks and data-residency rules account for duplicate calls.

---

## 38 — Adaptive Concurrency Limits


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Continuously adjust the allowed number of in-flight requests from measured round-trip time so capacity tracks real-time load and downstream health.

### Plain-English explanation (read this first)
A fixed concurrency limit is either too low (wasting capacity) or too high (letting a slow dependency drown you in queued requests). Adaptive concurrency watches round-trip latency and automatically lowers the permitted in-flight count when RTT climbs, then grows it cautiously once healthy. It is a throttle that learns the safe speed of the road.

### How it works — step by step
1. Measure unloaded minimum RTT and current smoothed RTT.
2. Compute target concurrency ≈ current limit × minRTT / RTT.
3. Reduce sharply on congestion (multiplicative decrease); increase slowly when healthy (additive increase).
4. Combine with deadlines and per-call timeouts.
5. Bound min/max limits and watch for oscillation.

### Picture
```plaintext
Measure minRTT (baseline) and current RTT of completed requests
  gradient = minRTT / currentRTT (or queueing delay = RTT - minRTT)
  if RTT near minRTT: increase limit (probe for more capacity)
  if RTT grows / queueing delay > target: decrease limit (shed admission)
  admit request only if in_flight < limit (else fail fast)
```
```mermaid
flowchart LR
  R[Request] --> AC{Adaptive Limit
in_flight < limit?}
  AC -->|no| SHED[Fail Fast / Shed]
  AC -->|yes| EX[Execute + Measure RTT]
  EX --> CTRL[Controller
minRTT vs currentRTT]
  CTRL -->|adjust limit up/down| AC
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Concurrency limit | Maximum number of in-flight requests allowed. |
| In-flight request | A call started but not yet finished. |
| RTT | Round-trip time of a request. |
| minRTT | Observed latency with essentially no queueing. |
| Gradient limit | Adjusts limit from the minRTT/RTT ratio. |
| AIMD | Additive Increase, Multiplicative Decrease. |
| Queueing delay | Extra latency caused by waiting behind other work. |
| Little's Law | Concurrency ≈ throughput × latency. |
| Congestion signal | Rising RTT that indicates saturation. |
| Limit oscillation | Limit jittering up and down too aggressively. |

### Quick comparison

| Approach | Static Concurrency Limit | Adaptive Concurrency Limit | Principal call |
|---|---|---|---|
| Capacity tracking | Fixed guess; drifts with traffic mix | Tracks real-time capacity via RTT | Adaptive for variable workloads |
| Overload detection | Only after limit is hit/queues grow | Leading signal (RTT gradient) | Faster, less queueing |
| Tuning | Manual load-test sizing per endpoint | minRTT window + target latency | Less per-service hand-tuning |
| Risk | Too high → overload; too low → underuse | Bad minRTT/noisy RTT → oscillation | Damp + bound + monitor |

### Rules you must not break
- Admission is bounded by a dynamically adjusted in-flight limit.
- Limit decreases promptly as queueing delay (RTT - minRTT) grows.
- Limit is bounded [floor, ceiling] and damped to prevent oscillation.

### Numbers and limits to remember
- Target: keep RTT close to minRTT (e.g. queueing delay <20-30% of minRTT) so admitted requests meet the latency SLO.
- Netflix concurrency-limits (Gradient2) and Envoy adaptive concurrency are production implementations; typical extra-load budget for retries/hedges <=10% while the limit adapts.
- minRTT window: track a rolling minimum over minutes so transient idle periods do not set an unrealistically low baseline that throttles normal load.

### What breaks in production (and the fix)
- **Oscillating limits:** Noisy RTT or aggressive growth/shrink causes repeated admission waves. *Fix:* Smooth RTT/limit updates, use AIMD/gradient damping, and set minimum dwell times between downward/upward moves.
- **Stale minRTT baseline:** minRTT from an idle period or after deployment shift is wrong, making the controller misjudge queueing delay. *Fix:* Rolling minRTT window with reset on deployment/topology change and sanity bounds.
- **Retry amplification defeating the limit:** Retried attempts bypass the limiter or are not counted, saturating the dependency despite admission control. *Fix:* Count every attempt toward the in-flight limit and enforce an end-to-end retry budget.

### What to measure
- adaptive_limit_current, min_rtt_ms, current_rtt_ms, and queueing_delay_ms.
- admission_rejection_rate and limit_change_rate (oscillation detector).
- latency_p99 vs target (the controller's effectiveness SLI).
- in_flight_count including retries/hedges.

### Security and privacy in plain words
- Adaptive admission provides automatic protection against sudden abusive traffic spikes or noisy tenants by shrinking the limit as RTT grows, complementing per-tenant quotas.
- Ensure priority classes can still reserve capacity when the adaptive limit shrinks so critical traffic is not starved by low-priority load.

### Real-world examples
1. Netflix's concurrency-limits library (Vegas/Gradient2) uses RTT gradients to protect services from overload without hand-tuned static limits, and is integrated into their resilience stack.
2. Envoy's adaptive concurrency filter implements gradient-based limits at the proxy/data plane for upstream protection.

### Fast interview answers

#### Q1. How does adaptive concurrency detect overload before queues grow?

**Answer:** It compares current round-trip time to a learned minimum RTT (the unloaded baseline). As soon as queueing begins, RTT rises above minRTT — a leading signal — and the controller reduces the in-flight limit so new requests are shed instead of queuing. Static limits only react after the fixed limit is reached.

#### Q2. What are the failure modes of adaptive concurrency?

**Answer:** Oscillation from noisy RTT or overly aggressive tuning, a stale/incorrect minRTT baseline (e.g. after a deploy or idle period), and retries bypassing the limiter. Mitigations are smoothing/damping with AIMD or gradient control, rolling minRTT windows with deploy resets, bounds [floor, ceiling], and counting every attempt toward the limit.

#### Q3. Does adaptive concurrency replace bulkheads and circuit breakers?

**Answer:** No — they operate at different layers. Adaptive limits regulate overall admission using latency signals; bulkheads partition capacity per dependency/tenant so one bad path cannot consume all slots; circuit breakers stop calling a persistently failing dependency. Together they provide layered overload protection.

### Mistakes to avoid
- No bounds or damping, causing limit oscillation.
- Ignoring retries/hedges in the in-flight count.
- Trusting a single static minRTT forever across deployments and traffic shifts.

### 1-minute sign-off checklist
- [ ] minRTT/current RTT controller implemented with bounded [floor, ceiling].
- [ ] Damping/hysteresis and rolling minRTT window with deploy reset.
- [ ] All attempts (retries/hedges) counted toward the limit.
- [ ] Integrated with priority shedding, timeouts, and circuit breakers.
- [ ] limit, minRTT, RTT, queueing_delay, and rejection_rate instrumented.

---

## 39 — Service Instance per Container


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Package each service instance as its own container image and deploy one container per instance, giving process/resource isolation with fast, immutable releases.

### Plain-English explanation (read this first)
Package one service and its runtime into an immutable container image and run instances under Kubernetes or ECS. Every deploy produces a new content-addressed digest, so rollback is redeploying the previous digest. You get fast startup, dense packing, and clean isolation — but you must handle image scanning, signing, and container-level security.

### How it works — step by step
1. Build a minimal image from a pinned base plus the service artifact.
2. Scan and sign the image; deploy by digest, not mutable tags.
3. Set CPU/memory requests/limits, probes, and PodDisruptionBudgets.
4. Roll out with readiness-gated canary or rolling deployment.
5. Apply network policies and mount secrets dynamically (never bake them in).

### Picture
```plaintext
Source -> [Build immutable image + pin digest] -> [Registry + scan/sign]
Orchestrator -> [Pod: 1 service container (+ sidecars)] x N
  per container: own cgroups/memory/netns, requests/limits, probes, SIGTERM drain
```
```mermaid
flowchart LR
  CI[CI: Build + Scan + Sign] --> REG[(Image Registry
pinned digest)]
  K[Orchestrator] -->|pull by digest| P1[Pod 1
Service Container]
  K --> P2[Pod 2
Service Container]
  K --> P3[Pod N
Service Container]
  P1 --> LB[Service / Ingress]
  P2 --> LB
  P3 --> LB
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Container image | Immutable package of app + runtime + libraries. |
| Immutable digest | Content hash uniquely identifying exact image bytes. |
| Pod | Smallest deployable unit in Kubernetes. |
| Request vs limit | Reserved resources vs hard ceiling. |
| Image scanning | Checking layers for known CVEs. |
| Image signing | Cryptographic proof of provenance (cosign/Sigstore). |
| Admission policy | OPA/Kyverno rules rejecting unapproved pods. |
| PodDisruptionBudget | Minimum available pods during voluntary disruption. |
| Network policy | Allow-list of pod-to-pod traffic. |
| Ephemeral storage | Container-local disk that disappears on restart. |

### Quick comparison

| Unit | Service per Container | Service per VM | Multiple Services per Host | Principal call |
|---|---|---|---|---|
| Boot/scale speed | Seconds | Tens of seconds-minutes | Fast (no new OS) | Containers win for elasticity |
| Isolation | Process/cgroup/namespace | Full OS kernel | Process only | VM for hard multi-tenant isolation |
| Ops overhead | Orchestrator complexity | VM patching/image mgmt | Dependency/version conflicts | Containers + platform automation |

### Rules you must not break
- Containers are immutable and stateless; all durable state lives in external managed stores.
- Deployments reference immutable, scanned, signed image digests.
- Resource limits, probes, and graceful termination are defined for every service.

### Numbers and limits to remember
- Image size target: minimal/distroless base (tens of MB) reduces pull time and CVE count; pin digests to prevent silent drift.
- Resource sizing: requests ≈ steady-state p50-p95 usage, limits ≈ p99 + burst headroom; monitor throttling (CPU throttled time, OOMKills) to tune.
- Termination: terminationGracePeriodSeconds >= longest in-flight request deadline; readiness fails immediately on SIGTERM with preStop drain.

### What breaks in production (and the fix)
- **Mutable tags and drift:** Deploying :latest means a rebuild changes production without a traceable artifact; rollback is impossible. *Fix:* Deploy by digest, promote the same immutable artifact across environments, enforce in admission policy.
- **No resource limits:** A memory leak in one container starves the node and evicts unrelated services. *Fix:* Set requests/limits and quotas; alert on OOMKills and CPU throttling.
- **State in the container:** Local files/sessions are lost on reschedule, making instances non-interchangeable. *Fix:* Externalize all state to databases/object storage/caches; treat containers as disposable.

### What to measure
- container_restart_count, OOMKill_total, and cpu_throttled_time by service/version.
- image_pull_time_p99, image_digest_deployed vs approved, and CVE/scan_failures.
- requests_vs_actual_utilization (capacity efficiency) and PodDisruptionBudget compliance.
- in_flight_dropped_on_termination (zero target during rollouts).

### Security and privacy in plain words
- Run containers as non-root with read-only root filesystems, dropped capabilities, and seccomp/AppArmor profiles; scan and sign images and enforce admission policies (OPA/Kyverno).
- Network policies restrict container-to-container traffic to declared dependencies; secrets are mounted dynamically (not baked into images).

### Real-world examples
1. Kubernetes and AWS ECS made service-per-container the default unit for microservices, paired with immutable images and declarative rollouts.
2. Netflix's container/platform evolution moved from VM-based deployment to immutable container images with automated canary and rollback pipelines.

### Fast interview answers

#### Q1. Why immutable image digests instead of tags?

**Answer:** A tag like :latest or :v2 is mutable — it can be overwritten, so two environments or two rollouts can run different code under the same name, destroying traceability and rollback. A content-addressed digest uniquely identifies exact bytes; promoting one digest across environments guarantees what you tested is what you run.

#### Q2. How do you size container CPU/memory requests and limits?

**Answer:** Start from measured p50/p95/p99 utilization under realistic load: requests cover steady-state so scheduling is efficient, limits bound blast radius with burst headroom. Watch CPU throttling and OOMKills — throttling near p99 means requests/limits are too low; chronically low utilization means over-provisioning. Revisit after traffic shifts.

#### Q3. When would you still choose a VM per service over a container?

**Answer:** When you need full OS-kernel isolation for regulatory/multi-tenant boundaries, must run a legacy service that assumes a full OS/specific kernel modules, or operate in an environment without a container orchestrator. For most stateless microservices, containers give faster scaling and better resource efficiency with adequate isolation.

### Mistakes to avoid
- Deploying mutable tags and patching running containers manually.
- Omitting resource requests/limits, probes, or graceful shutdown.
- Storing logs, sessions, or durable state inside the container filesystem.

### 1-minute sign-off checklist
- [ ] Immutable, minimal, scanned, signed images deployed by digest.
- [ ] One primary service process per container; no local durable state.
- [ ] CPU/memory requests/limits plus startup/liveness/readiness probes.
- [ ] Graceful SIGTERM drain; terminationGracePeriod >= request deadline.
- [ ] Non-root runtime, admission policy, and network policies enforced.

---

## 40 — Service Instance per Host


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Run one service instance directly on a dedicated physical host (or bare-metal machine), with no virtualization layer.

### Plain-English explanation (read this first)
Run one service instance directly on a physical server with no hypervisor or container layer. You get top performance, low jitter, and sometimes license or data-isolation compliance, but provisioning takes days or weeks and scaling is slow. Today this is often done as bare-metal Kubernetes rather than manual host management.

### How it works — step by step
1. Provision hosts from immutable OS images using IaC/config management.
2. Run one service instance per host with dedicated CPU and memory.
3. Automate patching, golden-image rebuilds, and drift detection.
4. Size the fleet for peak + N+1 host/rack failure with lead-time buffer.
5. Drain and reimage hosts through a checked decommission workflow.

### Picture
```plaintext
Host 1 (bare metal): [Order Service + its local deps + full OS]
Host 2 (bare metal): [Payment Service + its local deps + full OS]
Host 3 (bare metal): [Catalog Service + its local deps + full OS]
No hypervisor; provisioning via PXE/IaC; scaling = add physical machines
```
```mermaid
flowchart LR
  LB[Load Balancer] --> H1[Physical Host 1
Order Service]
  LB --> H2[Physical Host 2
Payment Service]
  LB --> H3[Physical Host 3
Catalog Service]
  IaC[Provisioning / Config Mgmt] --> H1
  IaC --> H2
  IaC --> H3
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Bare metal | Physical server with no virtualization layer. |
| Hypervisor | Software layer that creates VMs. |
| N+1 redundancy | Enough spare hosts to survive one host failure. |
| Snowflake host | A manually configured server that differs from all others. |
| Golden image | Approved, patched base OS image. |
| IaC | Infrastructure as Code (Terraform, Pulumi). |
| Configuration drift | Servers slowly diverging from the declared config. |
| Provisioning lead time | Days/weeks to add physical capacity. |
| Jitter | Variation in latency from virtualization/GC/scheduling. |
| Bare-metal Kubernetes | Container orchestration directly on physical hosts. |

### Quick comparison

| Unit | Instance per Host | Instance per VM | Instance per Container | Principal call |
|---|---|---|---|---|
| Isolation | Physical (strongest) | Hypervisor (strong) | Kernel namespace (good) | Host only for hard compliance/perf |
| Provisioning speed | Days-weeks | Seconds-minutes | Sub-second-seconds | Containers/VMs for elasticity |
| Performance | No virtualization overhead | Small overhead | Minimal overhead | Bare metal for extreme low latency |
| Cost/efficiency | Low bin-packing | Medium | High | Containers win on utilization |

### Rules you must not break
- One service instance owns the entire physical host and OS.
- Hosts are provisioned reproducibly from code, not hand-configured.
- Load balancers and health checks route around failed hosts.

### Numbers and limits to remember
- Provisioning lead time: physical host acquisition/install measured in days-weeks vs seconds for containers — fundamentally different autoscaling and disaster-recovery posture.
- Capacity planning: size fleet for peak + N+1 host/rack failure with lead-time buffer; over-provisioning is the hidden cost offixed hardware.
- Best fit: workloads where microseconds of hypervisor jitter or physical data isolation matter more than elasticity (e.g. low-latency trading, licensed software per socket).

### What breaks in production (and the fix)
- **Snowflake hosts:** Manual configuration drifts between hosts; a deploy works on one and fails on another, and rebuilding a failed host takes days. *Fix:* Immutable OS images + IaC/config management + automated host provisioning and golden-image validation.
- **Slow scale-up:** A traffic spike cannot be met because new physical hosts cannot be added fast enough. *Fix:* Over-provision headroom, use burst capacity or a hybrid container/VM tier for elastic overflow.
- **Hardware failure:** Disk/NIC/power failure takes down a host with local state or un-replicated data. *Fix:* Stateless service instances, external durable stores, redundant hosts across racks/AZs, and hardware alerting.

### What to measure
- host_hardware_health (SMART, ECC, thermal, NIC errors) and host_provision_time.
- config_drift_count across hosts and successful_rebuild_drill_age.
- service_instance_health and load_balancer_endpoint_removal_time.
- capacity_headroom vs forecast peak and hardware lead-time buffer.

### Security and privacy in plain words
- Physical isolation is a strong compliance boundary (dedicated hardware for regulated/tenant data), but still requires host hardening, disk encryption, secure boot, and physical access controls.
- Decommissioned drives must follow certified sanitization/destruction procedures to prevent data remanence.

### Real-world examples
1. Early large-scale web architectures (and some high-frequency trading firms) ran one service per physical host before virtualization; several trading/telecom systems still use bare metal for deterministic latency.
2. Modern 'bare-metal Kubernetes' combines physical-host performance/isolation with container orchestration, effectively replacing manual instance-per-host management.

### Fast interview answers

#### Q1. When is instance-per-host still justified today?

**Answer:** When physical-kernel isolation is a regulatory or licensing requirement, when hypervisor/container jitter is unacceptable (ultra-low-latency trading or telecom), or when a legacy workload requires specific hardware/kernel features. In most cases, dedicated node pools or bare-metal Kubernetes achieve the same isolation with far better automation.

#### Q2. What is the biggest operational risk of this model?

**Answer:** Slow elasticity and snowflake drift. Provisioning physical hardware takes days-weeks, so capacity must be forecast and over-provisioned; without immutable images/IaC, replacing a failed host is slow and error-prone. Automated provisioning and regular rebuild drills are essential.

#### Q3. How does it compare to instance-per-VM regarding isolation?

**Answer:** Both isolate one service per instance, but a VM adds a hypervisor boundary that enables much faster provisioning, snapshots, live migration, and better bin-packing, with a small performance overhead. Host-level isolation is stronger (no shared hypervisor/kernel attack surface), which is why compliance-driven workloads still pay for it.

### Mistakes to avoid
- Manually configured snowflake physical hosts.
- Storing durable state on local host disks without replication/backups.
- Choosing bare metal for ordinary elastic services and losing autoscaling agility.

### 1-minute sign-off checklist
- [ ] Physical isolation requirement explicitly justified (compliance/perf/licensing).
- [ ] Immutable OS images and IaC provisioning; drift detection active.
- [ ] Stateless instances with external durable stores and redundant hosts across racks.
- [ ] Hardware health monitoring and periodic host-rebuild drills.
- [ ] Capacity forecast with N+1 and lead-time buffer.

---

## 41 — Service Instance per VM


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Package each service as a VM image and run one service instance per virtual machine, balancing isolation, scalability, and operational maturity.

### Plain-English explanation (read this first)
Run each service instance in its own virtual machine (EC2 + Auto Scaling Group + immutable AMI). You get strong hypervisor isolation and familiar IAM/security-group controls, with slower boot (tens of seconds to minutes) than containers. Still common in regulated enterprises and workloads needing VM-level boundaries.

### How it works — step by step
1. Bake a hardened, patched immutable AMI containing the service artifact.
2. Launch instances in an Auto Scaling Group across multiple AZs.
3. Inject environment config at boot; never bake production secrets into the AMI.
4. Replace instances with blue/green or rolling AMI swaps.
5. Encrypt volumes with KMS, restrict SSH via SSM/bastion, and rotate AMIs regularly.

### Picture
```plaintext
Immutable VM Image (AMI) -> [Auto Scaling Group]
  VM 1: Order Service + OS     |
  VM 2: Order Service + OS     +--> Load Balancer (health-checked)
  VM N: Order Service + OS     |
  Per-VM: instance profile/IAM role, security group, EBS/volume encryption
```
```mermaid
flowchart LR
  IMG[(Immutable VM Image)] --> ASG[Auto Scaling Group]
  ASG --> V1[VM 1
Order Service]
  ASG --> V2[VM 2
Order Service]
  ASG --> VN[VM N
Order Service]
  LB[Load Balancer] --> V1
  LB --> V2
  LB --> VN
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| VM | Virtual machine with its own guest OS. |
| AMI | Amazon Machine Image — the immutable VM template. |
| Auto Scaling Group | Manages instance count, health replacement, and AZ spread. |
| Hypervisor isolation | Strong boundary between guest OS instances. |
| Boot time | 30s-3min vs seconds for containers. |
| Immutable AMI | Rebuild-and-replace instead of in-place patching. |
| User-data | Boot-time configuration script/data. |
| Security group | Cloud virtual firewall around instances. |
| IMDSv2 | Hardened instance metadata service to reduce credential theft. |
| KMS volume encryption | Encrypting root/data disks with managed keys. |

### Quick comparison

| Unit | Instance per VM | Instance per Container | Instance per Host | Principal call |
|---|---|---|---|---|
| Isolation | Hypervisor (strong) | Namespace/cgroup (good) | Physical (strongest) | VM for strong tenant boundary |
| Scale speed | Seconds-minutes | Sub-second-seconds | Days-weeks | Containers for rapid elasticity |
| Image/ops | Full OS image per service | Small layered image | Physical provisioning | Container wins on patching density |
| Best for | Legacy cloud, regulated isolation | Most modern microservices | Extreme perf/compliance | Match to constraint |

### Rules you must not break
- Instances are launched from immutable, versioned, patched images.
- No SSH/in-place mutable configuration; replacement is the update mechanism.
- Per-service IAM roles/security groups and externalized durable state.

### Numbers and limits to remember
- VM boot/image lifecycle: typically 30s-3min vs <5s for containers, influencing autoscaling responsiveness and rollout speed.
- Image sprawl: N services × OS patches = N image rebuilds; automate base-image patch pipelines to avoid stale CVEs.
- Right-sizing: monitor CPU/memory p50-p95 to pick instance families; over sized VMs waste cost, under sized ones cause OOM/throttling.

### What breaks in production (and the fix)
- **In-place patching drift:** Teams SSH into VMs to install packages; images no longer match reality and rebuilding an instance breaks the service. *Fix:* Immutable images + automated replacement; disable/limit SSH via bastion and audit.
- **Stale unpatched AMIs:** Each service owns its image; OS CVEs go unpatched because nobody rebuilds every image. *Fix:* Centralized base-image pipeline with automated patch PRs and compliance scanning.
- **Local state on EBS/instance store:** A terminating or failing VM loses data that was assumed durable. *Fix:* Externalize state to managed stores; use ephemeral volumes only for caches/scratch.

### What to measure
- image_cve_age and image_build_success_rate per service.
- instance_boot_time_p99 and autoscaling_scale_out_latency.
- instance_replacement_failure_rate and health_check_pass_rate.
- in_place_ssh_changes_detected (drift metric) and per-VM role policy violations.

### Security and privacy in plain words
- Per-service IAM instance profiles and security groups are the core VM security boundary; avoid broad shared roles that let one compromised service access all resources.
- Encrypt root/data volumes with KMS, enforce patched base images, and restrict SSH via bastion/SSM with audit logging.

### Real-world examples
1. Netflix's earlier cloud architecture ran thousands of EC2 instances with one service per AMI/auto-scaling group, baking immutable images with Bakery before containers became dominant.
2. AWS Auto Scaling Groups + immutable AMIs remain common in regulated enterprises where hypervisor-level isolation and familiar IAM/security-group controls are required.

### Fast interview answers

#### Q1. Why did the industry move from instance-per-VM to instance-per-container?

**Answer:** Containers boot faster, use far smaller immutable layered images, pack more densely on shared hosts, and standardize deployment/orchestration across heterogeneous environments — while still providing adequate isolation for most stateless services. VMs remain valuable when stronger hypervisor isolation or non-containerizable workloads are required.

#### Q2. How do you avoid OS patching sprawl with one VM image per service?

**Answer:** Separate a centrally maintained, automatically patched base image from thin per-service application layers (Packer or image pipelines), run automated CVE scans/compliance checks, and roll out patched images via automated rolling replacement. Prohibit in-place SSH patching.

#### Q3. How do you roll out a new VM image version safely?

**Answer:** Bake and scan the new image, launch it into a canary/blue-green auto-scaling group, route a small slice of traffic through health-checked load balancers, compare SLOs against the old version, then ramp and terminate the old group — keeping the previous image available for instant rollback.

### Mistakes to avoid
- SSH-ing into running VMs to apply fixes, creating snowflake instances.
- Sharing one broad IAM role across many services.
- Storing durable state on instance-local disks.

### 1-minute sign-off checklist
- [ ] Immutable, versioned, centrally patched VM images; no in-place changes.
- [ ] Per-service IAM role/instance profile and least-privilege security groups.
- [ ] Health-checked autoscaling with canary/blue-green image rollout.
- [ ] Stateless instances with externalized durable state and encrypted volumes.
- [ ] Image CVE age, boot time, and drift monitored.

---

## 42 — Multiple Service Instances per Host


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Run several service instances on the same host/VM (different processes or ports), improving density at the cost of shared fate and isolation.

### Plain-English explanation (read this first)
Pack several service instances onto one VM or host (older setups even shared one JVM/Tomcat) to save money and raise utilization. It works when workloads are trusted and limits are enforced, but a noisy neighbor — a memory leak or CPU spike in one service — can hurt every service on that host. Containers with quotas largely replaced shared-JVM packing.

### How it works — step by step
1. Group co-located services by criticality and resource profile.
2. Set strict CPU, memory, and heap limits per instance.
3. Use per-instance workload identities and network policies to block lateral movement.
4. Keep PDBs and spare capacity for N+1 host loss.
5. Monitor noisy-neighbor signals: CPU throttling, steal time, OOM kills.

### Picture
```plaintext
Host / VM (16 vCPU, 32GB):
  [Order Service: 4 vCPU / 8GB]  [Catalog Service: 4 vCPU / 8GB]
  [Reviews Service: 2 vCPU / 4GB] [Batch Worker: 2 vCPU / 4GB]
  shared OS kernel, network, disk -> noisy-neighbor & shared-fate risk
```
```mermaid
flowchart TB
  subgraph Host[Shared Host / Node]
    S1[Order Service
limits: 4 CPU / 8GB]
    S2[Catalog Service
limits: 4 CPU / 8GB]
    S3[Batch Worker
low priority]
    OS[Shared OS Kernel / Network / Disk]
  end
  S1 --> OS
  S2 --> OS
  S3 --> OS
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Noisy neighbor | One workload consuming resources needed by another. |
| Co-location | Multiple services sharing one host/OS. |
| Resource quota | Hard cap on CPU/memory per instance. |
| CPU throttling | Cgroup/ scheduler limiting CPU use. |
| OOM killer | Kernel killing a process when memory is exhausted. |
| Steal time | VM waiting for a busy physical hypervisor CPU. |
| Process vs host isolation | Weak boundary inside one OS vs stronger VM/container boundary. |
| Shared JVM | Legacy style where one OOM killed all apps in the JVM. |
| Bin-packing | Fitting workloads densely to reduce unused capacity. |
| Blast radius | All services on the same host can fail together. |

### Quick comparison

| Strategy | Multiple Instances per Host | One Instance per Host/VM | Principal call |
|---|---|---|---|
| Utilization | High, better bin-packing | Lower (idle capacity) | Density wins for cost-sensitive fleets |
| Blast radius | Shared kernel/network/disk; noisy neighbors | Isolated failure domain | Isolate critical/SLO-divergent services |
| Ops complexity | Resource tuning + scheduling rules | Simpler isolation | Platform automation required for density |
| Best for | Stateless, similar-SLO services | Regulated/critical/high-isolation services | Classify by tier, not uniformly |

### Rules you must not break
- Every co-located instance has bounded CPU/memory/I/O and explicit priority.
- Replicas of a critical service are spread across hosts/AZs, not co-located.
- A single instance's resource exhaustion cannot take down Tier 0 neighbors.

### Numbers and limits to remember
- Overcommit guardrail: keep aggregate memory requests below ~80% of host capacity and CPU requests below ~70-80% to leave burst headroom and avoid OOM cascades.
- Availability math: co-locating 2 of 3 replicas of a service on one host makes a single host failure remove 67% of capacity — enforce anti-affinity to cap loss at one replica per host.
- Cost vs isolation: moving from ~30% to ~65% utilization can halve infrastructure spend, but only when noisy-neighbor controls and PDBs are proven.

### What breaks in production (and the fix)
- **Noisy neighbor:** A batch job saturates disk I/O or CPU; latency of a critical API on the same host spikes and breaches its SLO. *Fix:* Resource limits + I/O isolation + priority classes + separate node pools for batch vs critical.
- **Correlated host failure:** All replicas of a service end up on one host; a kernel panic or disk failure takes down the whole service. *Fix:* Anti-affinity/spread constraints and scheduler validation; alert on replica co-location.
- **Shared-disk exhaustion:** One instance's unbounded logs fill the host filesystem; every service on the host crashes. *Fix:* Per-instance log size caps, ephemeral volume quotas, centralized log shipping, disk usage alerts.

### What to measure
- per-host CPU/memory/disk-I/O utilization and throttling/OOMKill counts.
- replica_co_location_violations (critical replicas sharing a host).
- noisy_neighbor_correlation (latency spikes aligned with neighbor saturation).
- PDB_allowed_disruptions and host_failure_blast_radius (instances lost per host failure).

### Security and privacy in plain words
- Co-location weakens tenant isolation: shared kernel, caches, and network namespace increase side-channel/privilege-escalation risk — avoid co-locating mutually untrusted tenants or different compliance zones on one host.
- Use per-instance workload identities and network policies so a compromised neighbor cannot access co-located services over localhost or shared interfaces.

### Real-world examples
1. Kubernetes nodes routinely run multiple pods from different services; production clusters rely on requests/limits, priority classes, anti-affinity, and PDBs to make density safe.
2. Early PaaS/VM deployments ran multiple WAR/JAR services on one JVM/VM (Tomcat-style), where a single OOM or thread leak famously took down every co-hosted application.

### Fast interview answers

#### Q1. How do you prevent noisy neighbors when co-locating services?

**Answer:** Bound each instance with CPU/memory limits, I/O and connection caps, and priority classes; reserve OS headroom; separate high-criticality or batch workloads into different node pools/taints; and enforce spread/anti-affinity so replicas of one service do not share a host. Validate with load/chaos tests that saturate one neighbor and measure the others' SLOs.

#### Q2. When would you refuse to co-locate two services?

**Answer:** When they belong to different trust/compliance zones or mutually untrusted tenants, when their SLOs or resource profiles are wildly asymmetric (e.g. latency-critical API + batch ETL), or when they share fragile host-level dependencies. Dedicated nodes are cheaper than one compliance incident.

#### Q3. How do you quantify the blast radius of co-location?

**Answer:** Ask 'if this host dies right now, how many replicas of each critical service disappear and what capacity remains across other AZs?' Enforce anti-affinity so a single host failure removes at most one replica of any Tier 0 service, and verify with PDB/chaos drills.

### Mistakes to avoid
- Co-locating without CPU/memory limits or priority classes.
- Allowing scheduler to place multiple replicas of a critical service on one host.
- Combining untrusted tenants or different compliance zones on shared hosts.

### 1-minute sign-off checklist
- [ ] Per-instance CPU/memory/I/O bounds and priority classes configured.
- [ ] Anti-affinity/spread rules and PDBs for Tier 0 services.
- [ ] Critical vs batch workloads separated by node pools/taints.
- [ ] Per-instance log/disk quotas and host saturation alerts.
- [ ] Blast radius per host failure verified in chaos drills.

---

## 43 — Serverless Deployment (FaaS / Managed Compute)


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Deploy service logic as functions or scale-to-zero managed compute where the platform handles provisioning, scaling, and capacity.

### Plain-English explanation (read this first)
Run code as functions (AWS Lambda, Cloud Run) where the platform starts instances on demand and scales to zero when idle. You pay for actual execution and never patch servers, but cold starts, short execution limits, stateless design, and database connection caps shape what fits. Ideal for spiky, event-driven workloads.

### How it works — step by step
1. Make functions stateless and idempotent; keep state in external stores.
2. Minimize dependencies and layers to reduce cold starts.
3. Use RDS Proxy or a serverless-compatible datastore to avoid connection exhaustion.
4. Set concurrency limits and reserved capacity on critical functions.
5. Pin, scan, and sign packages; monitor cold-start p99 and cost per invocation.

### Picture
```plaintext
Event / HTTP Request -> [Managed Invoker: scale 0 -> N]
  -> [Stateless FunctionInstance + ephemeral /tmp] -> [Managed DB / Queue / Object Store]
  platform owns: capacity, health, scaling, patching; you own: code, config, IAM, budgets
```
```mermaid
flowchart LR
  E[Event / HTTP Trigger] --> INV[Managed Invoker
Auto-scale 0..N]
  INV --> F[Function Instance
stateless, bounded duration]
  F --> DB[(Managed DB / Queue / S3)]
  F --> OBS[Logs / Traces / Metrics]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| FaaS | Functions as a Service — run code without managing servers. |
| Cold start | Extra latency to initialize a new execution environment. |
| Warm invocation | Reusing an already initialized environment. |
| Scale to zero | No cost and no running instances when idle. |
| Stateless execution | Each invocation can run on any instance. |
| Execution timeout | Hard maximum duration of one function call. |
| Concurrency limit | Cap on simultaneous invocations. |
| RDS Proxy | Connection pooling layer for serverless DB access. |
| Reserved concurrency | Guaranteed capacity for a critical function. |
| Event source mapping | What triggers the function (queue, topic, HTTP). |
| Pay-per-use | Billed by requests and duration, not idle servers. |

### Quick comparison

| Dimension | Serverless / FaaS | Containers / VMs | Principal call |
|---|---|---|---|
| Scaling | Automatic 0→N, fast for bursts | Configured HPA/ASG | Serverless for spiky/unpredictable |
| Latency | Cold starts + platform variance | Warm instances, predictable | Containers for strict p99 |
| Ops toil | Minimal (no servers) | Orchestrator/patching | Serverless for small teams/glue |
| Cost | Per-use; high at steady heavy load | Per-resource; efficient at steady load | Compare on real duty cycle |

### Rules you must not break
- Handlers are stateless, idempotent, and bounded by platform duration limits.
- Connections/caches are externalized or pooled to survive scale-to-zero and scale-out.
- Cold-start and cost curves are measured against the workload's SLO and duty cycle.

### Numbers and limits to remember
- Cold start: provisioned concurrency or lighter runtimes can hold p99 <100-300ms; unprovisioned JVM/.NET cold starts can be 1-3s+ depending on initialization.
- Duration limits (e.g. AWS Lambda 15 min max) and payload/memory limits make long-running jobs, streaming, and large in-memory processing poor fits.
- Connection math: 1,000 concurrent function instances × 10 DB connections = 10,000 connections — use RDS Proxy/pooling or a serverless-compatible data store.

### What breaks in production (and the fix)
- **Cold-start SLO breach:** A latency-sensitive API path scales from zero and users hit multi-second initialization. *Fix:* Provisioned/minimum concurrency, lighter runtimes, smaller bundles, or move steady hot paths to containers.
- **DB connection exhaustion:** A burst scales functions to thousands, each opening DB connections and overwhelming the database. *Fix:* Connection proxy/pooler, per-function concurrency caps, and reserved capacity sized for max scale.
- **Non-idempotent event handlers:** At-least-once invocation re-runs a handler and duplicates writes or side effects. *Fix:* Idempotency keys/dedupe store, atomic state updates, and DLQ for poison events.

### What to measure
- cold_start_rate, init_duration_p99, and invocation_p99 (cold vs warm split).
- concurrent_executions vs account/function concurrency limits and throttle_count.
- downstream_connection_count and proxy saturation.
- cost_per_1k_requests and error/DLQ rate by function.

### Security and privacy in plain words
- Least-privilege per-function IAM roles and short-lived execution environments reduce blast radius; avoid broad wildcard permissions and embedded secrets.
- Function dependencies and layers are part of the supply chain — pin, scan, and sign artifacts; isolate untrusted inputs from execution environments.

### Real-world examples
1. AWS Lambda is the canonical FaaS platform, commonly paired with API Gateway, SQS/S3 triggers, and DynamoDB for event-driven, scale-to-zero workloads.
2. Cloud Run / Knative offer scale-to-zero containers, reducing cold-start and runtime lock-in while retaining serverless elasticity for stateless HTTP services.

### Fast interview answers

#### Q1. When would you choose serverless over containers for a new service?

**Answer:** For spiky or unpredictable traffic with low duty cycle, event-driven glue (S3→processing, queue consumers), scheduled jobs, or small teams wanting minimal ops toil. I avoid it for sustained high-throughput, strict low-latency p99, long-running computations, or workloads needing long-lived connections/stateful in-process caches.

#### Q2. How do you mitigate cold starts on a user-facing serverless API?

**Answer:** Keep deployment packages small, lazy-load heavy modules, initialize reusable clients outside the handler, use faster-starting runtimes where feasible, and enable provisioned/minimum concurrency for steady baseline traffic. If p99 requirements still fail, that path belongs on warm containers.

#### Q3. What is the hidden scaling hazard of serverless with a relational database?

**Answer:** Connection exhaustion. A burst can scale thousands of function instances, each opening a DB connection, overwhelming a database sized for far fewer clients. Use a connection proxy (RDS Proxy/PgBouncer), cap per-function concurrency, and size the database for the maximum concurrent scale.

### Mistakes to avoid
- Running sustained high-throughput, strict-p99 workloads on cold-start-prone functions without provisioned concurrency.
- Opening unbounded per-invocation DB connections.
- Assuming exactly-once invocation for state-changing event handlers.

### 1-minute sign-off checklist
- [ ] Duty cycle, latency SLO, and duration limits justify serverless.
- [ ] Handlers stateless and idempotent; retry/DLQ configured.
- [ ] Cold-start strategy (bundle size, runtime, provisioned concurrency) defined.
- [ ] DB connections pooled/proxied; concurrency limits and quotas set.
- [ ] Per-function least-privilege IAM and cost-per-request monitored.

---

## 44 — Blue/Green Deployment


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Run two complete production environments (blue = current, green = new) and switch traffic atomically, enabling instant rollback.

### Plain-English explanation (read this first)
Keep two complete environments: Blue serves live traffic, Green runs the new version. After validating Green, flip the router or load balancer to it in one step. Rollback is flipping back to Blue — fast and low-risk — but you pay for double infrastructure during the switch and must handle in-flight calls and shared DB changes carefully.

### How it works — step by step
1. Deploy the new version to Green with matching config and secrets.
2. Run smoke tests, contract tests, and shadow traffic against Green.
3. Drain or proxy in-flight Blue requests before the flip.
4. Switch 100% of traffic to Green at the router/load balancer.
5. Keep Blue warm for a bake period, then retire it; use expand/contract for DB changes.

### Picture
```plaintext
Before:   Router -> [BLUE v1]  (100% traffic)
Prepare:  [GREEN v2] deployed + smoke/shadow tested against shared DB
Cutover:  Router -> [GREEN v2] (100% traffic); BLUE v1 kept warm
Rollback: Router -> [BLUE v1]  (instant, if DB changes are compatible)
```
```mermaid
flowchart LR
  R[Router / Load Balancer] -->|active| B[BLUE
v1]
  R -.->|standby| G[GREEN
v2]
  B --> DB[(Shared DB
compatible schema)]
  G --> DB
  SW[Cutover / Rollback Switch] -.-> R
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Blue environment | The currently live version. |
| Green environment | The fully provisioned new version. |
| Routing flip | Single switch sending all traffic to the other environment. |
| Instant rollback | Flipping back to the still-running old version. |
| Double capacity cost | Paying for two full fleets during the cutover. |
| Bake period | Time kept before retiring the old version. |
| In-flight drain | Letting active requests finish before shutdown. |
| DNS TTL | Caching delay that makes DNS-based flips slower. |
| Shared database migration | Schema must work for both versions during cutover. |
| Expand/contract | Add schema, switch version, then drop old schema. |

### Quick comparison

| Strategy | Blue/Green | Canary | Rolling | Principal call |
|---|---|---|---|---|
| Rollback | Instant routing flip | Fast (shift weight back) | Slower (roll back pods) | Blue/Green for highest-risk changes |
| Mixed versions | None at cutover (clean switch) | Yes (concurrent versions) | Yes | Blue/Green simplifies compatibility |
| Cost | ~2x during overlap | Small extra capacity | Minimal extra | Canary/Rolling for routine releases |
| DB constraint | Bidirectional compatible schema | Forward/backward compatible | Backward compatible | Expand/contract always required |

### Rules you must not break
- Both versions can read/write the shared datastore during cutover and rollback (expand/contract).
- Traffic switch is fast and reversible (seconds-minutes), not a DNS-cache-bound delay.
- Green is validated against production-equivalent traffic before receiving real users.

### Numbers and limits to remember
- Overlap cost: ~2x compute during the validation + rollback window; reduce by scaling blue down (but keeping it warm/startable) once green passes initial checks.
- Cutover target: <10s via load-balancer/service-mesh weight change; DNS TTL >=60s introduces unpredictable client caching during rollback.
- Observation window: keep blue warm for 30min-24h depending on release risk and error-budget policy before decommissioning.

### What breaks in production (and the fix)
- **Irreversible schema migration:** Green runs a destructive column drop; rollback to blue fails because blue's code expects the dropped column. *Fix:* Expand/contract migrations with a delayed contract phase after the rollback window.
- **Warm blue scaled to zero:** Blue was terminated to save cost; rollback now requires a full cold start under incident pressure. *Fix:* Keep blue warm (minimum instances) until the observation window expires.
- **Stateful background workers:** Blue and green both consume from the same queue, splitting work or processing messages with incompatible logic. *Fix:* Coordinate consumer groups/feature flags, drain blue before cutover, and version event handlers.

### What to measure
- traffic_weight_blue_vs_green and cutover/rollback_duration_seconds.
- green_vs_blue_slo_comparison (error rate, p99, business KPIs) during observation.
- blue_warm_instance_count and rollback_readiness (last successful rollback drill).
- schema_compatibility_violations in migration CI.

### Security and privacy in plain words
- Both environments need identical security posture (IAM, network policies, secrets, WAF) — a misconfigured green that skips auth/rate limits is a breach on cutover.
- Keep credentials/secrets environment-scoped yet consistent in policy; never hardcode production secrets in green config.

### Real-world examples
1. Blue/Green is a classic continuous-delivery pattern documented by Martin Fowler and widely implemented by AWS Elastic Beanstalk, Cloud Foundry, and Kubernetes tooling (Argo Rollouts/Flagger).
2. High-risk platform or database-adjacent upgrades commonly use Blue/Green specifically because a single routing flip restores the known-good version without a redeploy.

### Fast interview answers

#### Q1. What is the main hidden requirement of Blue/Green deployment?

**Answer:** Bidirectional compatibility of the shared database (and any shared queues/storage) during cutover and rollback. Both blue and green run against the same data, so schema changes must follow expand/contract — add first, migrate data, switch traffic, and only drop old structures after the rollback window. Without that, rollback is impossible.

#### Q2. How is Blue/Green different from Canary release?

**Answer:** Blue/Green switches 100% of traffic from one complete environment to another in a single atomic cutover, so there is no mixed-version traffic and rollback is an instant flip. Canary gradually shifts a small percentage of users to the new version while most stay on the old, limiting blast radius and allowing SLO-based ramping, but it runs mixed versions concurrently and requires compatibility too.

#### Q3. How do you handle background workers and queues during Blue/Green?

**Answer:** Queues are shared, so both versions may consume concurrently unless fenced. Options: drain blue consumers before cutover, use versioned consumer groups/topics, or gate message handlers by feature flag so only green processes new messages while blue finishes in-flight work — with idempotent handlers for any overlap.

### Mistakes to avoid
- Destructive schema changes that break rollback to blue.
- Scaling blue to zero before the observation window, making rollback slow.
- Neglecting to validate green with production-like traffic before cutover.

### 1-minute sign-off checklist
- [ ] Two isolated environments with identical security/config posture.
- [ ] Fast L7/mesh traffic switch (not slow DNS-only cutover).
- [ ] Expand/contract schema compatibility verified in CI.
- [ ] Green validated via smoke/shadow tests before real traffic.
- [ ] Blue kept warm through observation window; rollback drill passed.

---

## 45 — Canary Release


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Roll out a new version to a small, representative slice of traffic first, analyze SLOs against the old version, and ramp gradually or abort.

### Plain-English explanation (read this first)
Instead of switching everyone at once, send a small slice of real traffic (say 1%) to the new version and compare its SLOs against the old version. If 5xx, latency, and business metrics stay clean, ramp 1% → 5% → 25% → 100%. A bad deploy affects only the canary group and can be aborted automatically.

### How it works — step by step
1. Route a deterministic cohort (internal users, then 1% of tenants) to the new version.
2. Compare canary vs baseline on 5xx, p99, error-budget burn, and business metrics.
3. Define automatic abort thresholds before starting.
4. Ramp in stages with an observation window at each step.
5. Control feature flags separately and audit every flag change.

### Picture
```plaintext
Stable v1 (99%) + Canary v2 (1%)
  -> compare SLI(v2) vs SLI(v1) over 10-30min (error rate, p99, conversion)
  -> if guardrails pass: 5% -> 25% -> 50% -> 100%; if fail: 0% (auto rollback)
  sticky cohort routing: same user stays on same version
```
```mermaid
flowchart LR
  R[Router / Mesh
weighted routing] -->|99%| V1[Stable v1]
  R -->|1% → ramp| V2[Canary v2]
  V1 --> M[Metrics / SLO Analysis]
  V2 --> M
  M -->|guardrail pass| RAMP[Increase Weight]
  M -->|guardrail fail| ABORT[Rollback to 0%]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Canary cohort | The small group receiving the new version first. |
| Baseline | The old version's metrics used for comparison. |
| Ramp schedule | Planned traffic percentages and wait times. |
| Automatic abort | Guardrail that halts/rolls back on breach. |
| SLO guardrail | Abort rule tied to user-facing error/latency budget. |
| Feature flag | Runtime switch decoupled from deployment. |
| Deterministic routing | Same user stays on the same version. |
| Blast radius | Percentage of users exposed to a bad release. |
| Shadow traffic distinction | Shadow discards replies; canary serves real users. |
| Progressive delivery | Incremental exposure with measured gates. |

### Quick comparison

| Strategy | Canary | Blue/Green | Principal call |
|---|---|---|---|
| Exposure | Gradual % of users | All users at one cutover | Canary limits blast radius during ramp |
| Analysis | Statistical v2-vs-v1 comparison | Pass/fail before cutover | Canary catches issues under real mixed load |
| Rollback | Set weight to 0% | Flip router to blue | Both fast; canary needs weighted routing |
| Traffic need | Needs enough volume for significance | Works at any volume | Low-traffic services may prefer Blue/Green |

### Rules you must not break
- Canary traffic is sticky per user/tenant to avoid version flapping mid-session.
- Promotion/rollback decisions are driven by compared SLOs with adequate sample size.
- Concurrent versions have compatible data/API contracts and automated rollback.

### Numbers and limits to remember
- Typical ramp: 1% (or internal users) → 5% → 25% → 50% → 100% with 10-30min dwell per step; adjust by risk and release frequency.
- Sample-size guard: at 1% of 100 RPS (~1 RPS), a 1% error-rate regression needs hours to detect — start at a percentage that yields statistically meaningful traffic or use shadow traffic first.
- Guardrail example: abort if canary 5xx > baseline + 0.5pp over 5min (with >=1,000 requests) or p99 > baseline × 1.2, or error-budget burn >2x.

### What breaks in production (and the fix)
- **Small-sample false confidence:** 1% traffic is too low to detect a rare regression; canary passes and full rollout breaks. *Fix:* Compute minimum sample size from baseline error rate and effect size; ramp faster for low-traffic services or supplement with shadow testing.
- **Non-sticky routing:** A user hits v2 on one request and v1 on the next; incompatible session state causes spurious errors. *Fix:* Hash on stable user/tenant ID and align sticky routing with load balancers/mesh.
- **No automated abort:** Canary metrics degrade but nobody is watching; the ramp continues on a schedule. *Fix:* Automated analysis with hard guardrails and weight-to-zero rollback integrated into the pipeline.

### What to measure
- traffic_weight_by_version and cohort_stickiness_violation_rate.
- canary_vs_baseline_delta for error rate, p99 latency, and business KPIs.
- canary_analysis_decisions (promote/abort) and rollout_duration.
- rollback_count and error_budget_consumed_per_release.

### Security and privacy in plain words
- Canary routes real user data to the new version — apply identical authN/authZ, encryption, PII handling, and audit controls to canary instances; a canary must not be a security-exempt environment.
- Feature flags used in canaries are privileged controls; gate changes with approvals and audit logs.

### Real-world examples
1. Netflix and Google pioneered automated canary analysis; Kubernetes ecosystems use Argo Rollouts, Flagger, and Istio weighted routing to implement progressive delivery.
2. A common sequence is shadow traffic for read parity, internal-user canary, then 1%→100% ramp with automated SLO comparison before decommissioning the old version.

### Fast interview answers

#### Q1. How do you decide canary percentage and dwell time?

**Answer:** From traffic volume and the detectable effect size: ensure enough requests at the canary weight to statistically distinguish a meaningful regression from noise (e.g. >=1,000 requests and several minutes of multi-window metrics), then choose dwell time to cover representative traffic patterns and delayed failures (background jobs, cache expiry). Low-traffic services may need larger initial weights or Blue/Green.

#### Q2. Why is sticky routing important in a canary?

**Answer:** If requests from one user bounce between v1 and v2, incompatible session/schema expectations produce false errors and distort comparison metrics. Hashing on a stable user/tenant ID keeps a user's journey on one version so the canary measures a coherent experience.

#### Q3. What metrics should gate canary promotion?

**Answer:** User-facing SLOs compared against a concurrent baseline cohort: error rate/5xx, p95/p99 latency, saturation, and key business KPIs (conversion, checkout success), with minimum sample size and statistical guardrails. Include an overall error-budget burn check and automatic rollback to 0% weight on breach.

### Mistakes to avoid
- Time-based ramping with no metric comparison or automatic abort.
- Per-request random routing causing version flapping within a user session.
- Running canaries at traffic levels too low to detect regressions.

### 1-minute sign-off checklist
- [ ] Sticky cohort routing by stable user/tenant key.
- [ ] Automated canary-vs-baseline SLO/KPI analysis with minimum sample size.
- [ ] Defined ramp steps, dwell times, and automatic rollback to 0%.
- [ ] Backward-compatible schema/API/event contracts for concurrent versions.
- [ ] Identical security posture and audited routing/flag controls.

---

## 46 — Rolling Deployment


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Replace instances of the old version with the new version incrementally, one batch at a time, without maintaining a second full environment.

### Plain-English explanation (read this first)
Replace old instances with new ones a few at a time until the whole fleet runs the new version. No second full environment is needed, so it is cheaper than blue/green, but rollback means rolling back through the fleet (minutes, not seconds), and during the rollout old and new versions serve traffic side by side.

### How it works — step by step
1. Set maxSurge and maxUnavailable plus readiness gates.
2. Replace batches gradually; wait for new instances to pass probes before continuing.
3. Ensure backward and forward compatibility between mixed versions.
4. Keep PodDisruptionBudgets so voluntary disruptions preserve capacity.
5. Monitor per-version error rate and latency; pause on guardrail breach.

### Picture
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

### Key concepts & terms (mini glossary)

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

### Quick comparison

| Strategy | Rolling | Blue/Green | Canary | Principal call |
|---|---|---|---|---|
| Extra capacity | Small (surge) | ~2x | Small | Rolling for cost-efficient routine releases |
| Rollback | Roll pods back (slower) | Instant routing flip | Set weight to 0% | Blue/Green/Canary for high-risk |
| Blast radius | Batch size | 100% at cutover | Configurable % | Tune maxUnavailable/surge |
| Mixed versions | Yes | No at cutover | Yes | Compatibility needed for Rolling/Canary |

### Rules you must not break
- Minimum capacity and PDB constraints maintained throughout the rollout.
- New instances pass readiness before receiving traffic; old instances drain before termination.
- Concurrent v1/v2 versions are data/API compatible.

### Numbers and limits to remember
- Kubernetes defaults maxSurge=25%, maxUnavailable=25% — for a 10-pod service that can mean 2-3 pods replaced per batch; tighten to maxUnavailable=0, maxSurge=1 for zero-downtime critical services.
- Drain timing: preStop + terminationGracePeriod must cover readiness deregistration propagation and the longest in-flight request deadline.
- Rollback time ≈ batch replacement time (minutes for large fleets) vs seconds for a routing flip — factor this into error-budget risk.

### What breaks in production (and the fix)
- **Dropped requests during termination:** Pods are killed while still in Service endpoints or with in-flight requests; users see 502/503. *Fix:* Readiness-off + preStop drain delay + terminationGracePeriod >= request deadline; verify with zero-downtime deploy tests.
- **Capacity dip / PDB violation:** Aggressive maxUnavailable removes too many replicas or co-locates them on one node during an AZ issue. *Fix:* Conservative surge/unavailable, PDBs, and spread/anti-affinity.
- **Bad rollout keeps running:** A broken image passes readiness (shallow probe) and rolls to 100% before anyone notices SLO regression. *Fix:* Deep readiness checks, progressive pause/health gates, SLO burn alerts, and automated abort.

### What to measure
- rollout_progress (updated vs ready replicas) and rollout_duration.
- in_flight_requests_dropped_on_termination and 5xx during deploy windows.
- available_capacity_vs_PDB during rollout and surge_instance_cost.
- rollback_count and time_to_rollback.

### Security and privacy in plain words
- Mixed v1/v2 instances must both enforce current security policies; a rolling update that temporarily runs an unpatched/less-secure version widens exposure, so prioritize security patches and keep WAF/network policy consistent.
- Ensure secrets/config are updated consistently across both versions and that old instances are fully terminated (no lingering access) after rollout.

### Real-world examples
1. Kubernetes' built-in Deployment controller implements rolling updates with maxSurge/maxUnavailable and ReplicaSet history for `rollout undo` — the most widely used rollout mechanism.
2. Blue/Green or Canary is typically layered on top (via Argo Rollouts/Flagger) only when a service's risk or SLO requires faster rollback or finer exposure control than plain rolling.

### Fast interview answers

#### Q1. How do you guarantee zero dropped requests during a rolling deployment?

**Answer:** On SIGTERM, the pod immediately flips readiness to failing so endpoints stop sending new traffic; a preStop hook waits for deregistration to propagate and in-flight requests to drain within their deadline; then the process exits. New pods only join endpoints after deep readiness checks pass. Validate with automated deploy-load tests asserting zero 5xx.

#### Q2. When do you choose Blue/Green or Canary over rolling?

**Answer:** When rollback speed and blast-radius control justify extra cost/complexity: high-risk or database-adjacent releases favor Blue/Green (instant cutover, no mixed versions); high-traffic services wanting gradual SLO-gated exposure favor Canary. Rolling is the efficient default for routine, low-risk releases.

#### Q3. How do maxSurge and maxUnavailable affect a rolling update?

**Answer:** maxSurge controls how many extra instances can be created above the desired count (extra capacity/cost, faster rollout); maxUnavailable controls how many old instances can be taken down before replacements are ready (availability risk). For zero-downtime critical services, set maxUnavailable=0 with modest surge and PDBs.

### Mistakes to avoid
- Killing old instances without readiness-off and drain.
- Shallow readiness checks that let broken versions receive traffic.
- Aggressive maxUnavailable causing capacity dips or too-large batches during high-risk releases.

### 1-minute sign-off checklist
- [ ] maxSurge/maxUnavailable and PDBs sized for availability and blast radius.
- [ ] Deep readiness probes on new instances; readiness-off + drain on old.
- [ ] v1/v2 data and API compatibility via expand/contract.
- [ ] SLO health gates to pause/abort; rollback procedure tested.
- [ ] Zero dropped requests verified in deploy load tests.

---

## 47 — Immutable Infrastructure


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Never modify running servers in place; replace them with freshly provisioned instances from versioned, tested images or declarations.

### Plain-English explanation (read this first)
Never patch a running server in place. Instead build a new image or infrastructure definition from code, deploy fresh instances, and delete the old ones. Because nothing drifts after creation, every environment is reproducible and 'rollback' means redeploying a known-good artifact. IaC plus GitOps extends immutability from images to networks, config, and databases.

### How it works — step by step
1. Define infrastructure in code (Terraform/Pulumi) and images from pinned Dockerfiles.
2. Build signed, versioned artifacts in CI; promote the same digest across environments.
3. Reject unapproved or mutated workloads with admission policies.
4. Replace rather than mutate; keep config/secrets external and versioned.
5. Continuously reconcile declared vs actual state with GitOps (Argo CD/Flux).

### Picture
```plaintext
Git (code + IaC + config) -> CI (build image + plan) -> [Immutable Artifact + Version]
   Replace (not mutate): new instances from artifact; old ones drained & terminated
   Drift detector: actual infra vs declared state -> alert/reconcile
```
```mermaid
flowchart LR
  G[Git: Code + IaC] --> CI[CI: Build + Test + Plan]
  CI --> ART[(Versioned Immutable
Image / Artifact)]
  ART --> REPL[Replace Instances
rolling/blue-green]
  IaC[Declarative Infra State] --> DET[Drift Detection]
  DET -->|diff| ALERT[Alert / Reconcile]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Immutability | Replace resources instead of editing them in place. |
| Drift | Difference between declared config and live state. |
| Golden image | Approved base artifact used everywhere. |
| Content digest | Hash that pins exact artifact bytes. |
| IaC | Infrastructure as Code. |
| GitOps | Git as the single source of truth with automated reconciliation. |
| Reconciliation loop | Continuously correcting live state to match Git. |
| Admission control | Policy gate (OPA/Kyverno) at deploy time. |
| SBOM | Software Bill of Materials listing dependencies. |
| Signed artifact | Cryptographically verified provenance. |
| Pets vs cattle | Unique hand-tuned servers vs replaceable identical ones. |

### Quick comparison

| Practice | Immutable Infrastructure | Mutable / In-place | Principal call |
|---|---|---|---|
| Drift | None by construction; detectable | Snowflakes accumulate | Immutable wins for reliability |
| Rollback | Redeploy known-good version | Undo manual steps (often impossible) | Immutable wins for audit/ops |
| Security patching | Rebuild base image + replace | SSH patch each host | Immutable wins at fleet scale |
| Cost/speed | Replace cycle; needs automation | Quick one-off fixes | Invest in automation to remove the tax |

### Rules you must not break
- No in-place changes to running instances; every change ships as a new versioned artifact.
- Infrastructure is declared in version-controlled code with drift detection.
- The same artifact digest is promoted across environments.

### Numbers and limits to remember
- Drift target: zero unapproved live changes; drift detection cadence minutes-hours with automatic alert on console/API mutations outside IaC.
- Base-image patch SLA: automated rebuild + rollout of CVE-fixed images within defined window (e.g. critical CVEs <24-48h) across all services.
- Mean time to rollback: one command/pipeline run with a pinned prior digest, independent of how many manual edits happened.

### What breaks in production (and the fix)
- **Emergency SSH hotfix:** An incident responder patches a running instance directly; the fix is lost on the next replacement and invisible to code review. *Fix:* Allow break-glass only with audited logging, mandatory follow-up PR to the source artifact, and automated revert on replacement.
- **IaC state drift/corruption:** Manual console changes cause Terraform apply to destroy/recreate unexpected resources. *Fix:* Drift detection, imported resources reviewed in PRs, remote locked state, and plan review gates.
- **Secrets baked into images:** A config value or token is baked into an immutable image, leaking via registry/artifact history. *Fix:* Inject secrets at runtime from a secrets manager; version references, not values; scan images for secrets.

### What to measure
- infra_drift_count and unapproved_console_change_count.
- artifact_digest_promotion_consistency (same digest across envs).
- image_rebuild_and_rollout_time for critical CVEs.
- rollback_success_rate and time_to_rollback.

### Security and privacy in plain words
- Immutable, signed images plus SBOMs strengthen supply-chain security (SLSA-style provenance) and make incident forensics deterministic — you know exactly what code ran.
- Lock down SSH/console write access, enforce policy-as-code admission (OPA/Kyverno, SCPs), and keep secrets out of artifacts.

### Real-world examples
1. Netflix's Bakery/AMI baking and modern container/Kubernetes deployments are built on immutable artifacts — replace, don't repair — enabling rapid, auditable rollouts at massive fleet scale.
2. IaC (Terraform/Pulumi) plus GitOps (Argo CD/Flux) extends immutability from images to infrastructure declarations, with continuous reconciliation against Git as the source of truth.

### Fast interview answers

#### Q1. How do you handle urgent production fixes without violating immutability?

**Answer:** Use a break-glass path that is audited and time-bound: fix the source artifact/IaC and push a new versioned release through an expedited but automated pipeline; if a live manual mitigation is unavoidable, log it, alert on the drift, and require a follow-up PR plus replacement so the running state converges back to the declared artifact.

#### Q2. What is the difference between immutable images and GitOps/IaC?

**Answer:** Immutable images make the *runtime artifact* unchanging and replaceable; IaC/GitOps make the *infrastructure and configuration declarations* versioned and continuously reconciled to Git. Together they cover both layers so neither servers nor infra settings drift from reviewed source.

#### Q3. Where does immutability stop — what remains mutable?

**Answer:** Stateful data: databases, object stores, queues, and their schemas. Those cannot be 'replaced' casually, so they require controlled, backward-compatible migrations (expand/contract), backups/PITR, and reconciliation — which is why immutable deployment pairs naturally with expand/contract database discipline.

### Mistakes to avoid
- SSH/hotfixing production instances without converging the change back into source.
- Baking environment secrets or config into immutable images.
- Unmanaged console changes that cause IaC drift and plan surprises.

### 1-minute sign-off checklist
- [ ] Versioned, signed immutable artifacts promoted by digest across environments.
- [ ] Infrastructure declared in IaC/GitOps with drift detection and plan gates.
- [ ] Runtime config/secrets injected from managed stores, not baked in.
- [ ] Centralized automated base-image/CVE rebuild and replacement pipeline.
- [ ] Audited break-glass process with mandatory convergence; rollback drill passed.

---

## 48 — Log Aggregation


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Ship structured logs from every service instance to a central, indexed store so distributed systems can be searched, correlated, and alerted on.

### Plain-English explanation (read this first)
With hundreds of short-lived containers, reading local log files is impossible. Log Aggregation ships every service's logs to one central searchable store in a consistent structured JSON format, with a trace/correlation ID on every line. That lets you reconstruct one user's journey in seconds — and needs schemas, redaction, and volume budgets so logs stay useful and affordable.

### How it works — step by step
1. Emit structured JSON (timestamp, level, service, version, trace_id, tenant_tier, message).
2. Ship via stdout collector (Fluent Bit / OTel Collector) with bounded local buffering.
3. Parse, redact PII/secrets, and enrich in the collector before storage.
4. Index only low-cardinality fields; tier hot search (7-30d) vs cold archive.
5. Alert on ingestion lag and dropped ERROR/audit lines.

### Picture
```plaintext
Service stdout -> [Node Agent / Fluent Bit / OTel Collector]
   -> [Central Pipeline: parse, redact, enrich, sample]
   -> [Search Store: hot 7-30d | warm/cold archive]
   query by: trace_id, service, version, level, tenant_tier, @timestamp
```
```mermaid
flowchart LR
  S1[Service Pods
structured JSON logs] --> COL[Collector / Fluent Bit
parse + redact + enrich]
  COL --> PIPE[Central Pipeline]
  PIPE --> HOT[(Hot Index
7-30d)]
  PIPE --> COLD[(Cold Archive
compliance retention)]
  TR[Traces / Metrics] -.->|correlate on trace_id| HOT
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Structured JSON log | Machine-parseable log with stable named fields. |
| Collector | Node/agent that gathers and forwards logs. |
| Log shipping | Moving logs off ephemeral instances. |
| Indexed field | A field searchable quickly in the central store. |
| Cardinality | Number of distinct values of a field. |
| Redaction | Removing secrets/PII before storage. |
| Retention tier | Different lifetimes/costs for hot vs cold data. |
| trace_id correlation | Pivoting from a trace to exact log lines. |
| Log level | DEBUG/INFO/WARN/ERROR severity. |
| Sampling | Keeping a fraction of high-volume routine logs. |
| Ingestion lag | Delay from emission to searchable. |
| Bounded buffer | Queue cap so logging cannot fill disk or block threads. |

### Quick comparison

| Signal | Structured Logs | Metrics | Traces | Principal call |
|---|---|---|---|---|
| Best for | Discrete events, errors, forensic detail | Aggregated trends, SLOs, alerts | Request flow across services | Use all three; logs for 'what exactly happened' |
| Cost driver | Volume × retention × index fields | Series cardinality | Spans × sampling rate | Control volume, cardinality, and sampling |
| Query | Search/filter by fields | Aggregate/time-series | Trace-by-ID / latency tree | Correlate via shared trace_id |

### Rules you must not break
- Logs are structured with a consistent schema and trace/correlation IDs.
- Sensitive data is redacted before storage; retention and deletion policies are enforced.
- Logging is non-blocking with bounded buffering; it never causes service outages.

### Numbers and limits to remember
- Volume budgeting: a 100-service fleet at 1,000 RPS/service logging 2 lines/request ≈ 200k lines/s — sample DEBUG/INFO, keep 100% of ERROR and audit events.
- Index cost driver: indexing every unique field (especially raw URI/user_id) explodes storage; index a fixed set of low-cardinality fields and keep the rest as unindexed text.
- Hot→cold tiering example: 7-30 days hot/searchable, 90-365 days cold/cheap object storage, immutable archive for regulated audit logs.

### What breaks in production (and the fix)
- **Logging loop / disk fill:** An outage triggers a burst of ERROR logs; synchronous logging blocks threads or fills local disk, worsening the outage. *Fix:* Non-blocking async logging with bounded buffers, rate limiting per error type, and collector-side backpressure.
- **PII/secret leakage:** A stack trace or request-body log captures tokens or customer PII in a broadly searchable index. *Fix:* Collector-level redaction patterns, field allow-listing, secret scanning in CI, and restricted index ACLs.
- **Uncorrelatable logs:** Services log different ID names or omit trace_id; reconstructing an incident requires manual timestamp guessing. *Fix:* Standardize OTel semantic conventions and assert trace_id presence in log-schema tests.

### What to measure
- log_ingestion_rate, collector_buffer_usage, and dropped_log_lines_total (must be near zero for ERROR/audit).
- log_ingestion_lag (time from emission to searchable).
- trace_id_log_coverage_rate and schema_validation_failure_rate.
- log_storage_cost_per_service and redaction_rule_hit_count.

### Security and privacy in plain words
- Central logs are a high-value target: enforce RBAC/tenant isolation on log indices, encrypt at rest/in transit, and restrict access to production logs with audit trails.
- Never log authentication tokens, passwords, or raw PII; redact centrally as defense in depth and honor data-retention/erasure obligations.

### Real-world examples
1. The ELK stack (Elasticsearch/Logstash/Kibana), Grafana Loki, and OpenTelemetry Collector + vendor backends are the dominant log-aggregation architectures.
2. OpenTelemetry's semantic conventions standardize fields (service.name, trace_id, span_id, http.status_code) so logs, metrics, and traces correlate across services and vendors.

### Fast interview answers

#### Q1. How do you keep log costs under control at high scale?

**Answer:** I treat logs as a budgeted product: emit structured INFO selectively (sample high-volume request logs), keep 100% of ERROR and audit events, index only low-cardinality fields, cap line/field sizes, and tier retention (hot searchable days, cold archive for compliance). Metrics handle aggregate trends, traces handle request flow, so logs need not carry every routine event.

#### Q2. How do you prevent logging from causing an outage during an incident?

**Answer:** Use async non-blocking logging with bounded local buffers, collector-side rate limiting and backpressure, and independent collector capacity. Cap error-log repetition and verify with chaos tests that a 100× error burst does not exhaust disk or CPU on application instances.

#### Q3. What fields must every log line carry in a microservices system?

**Answer:** At minimum: timestamp, level, service.name, version, environment, trace_id, span_id, and tenant/correlation context (plus structured event-specific fields). The trace_id is what lets you pivot from a metric alert or trace straight to the exact log lines across every service that touched the request.

### Mistakes to avoid
- Ad-hoc printf/free-text logs with no trace_id or stable schema.
- Logging raw request/response bodies containing PII or tokens.
- Synchronous unbounded logging that blocks threads during error storms.

### 1-minute sign-off checklist
- [ ] Structured JSON schema with OTel fields and trace_id on every line.
- [ ] 100% ERROR/audit retention; sampled/summarized high-volume INFO.
- [ ] Central redaction of PII/secrets and field-level index allow-list.
- [ ] Bounded async buffering, rate limiting, and ingestion-lag alerts.
- [ ] Hot/cold retention tiers, RBAC, and encryption configured.

---

## 49 — Distributed Tracing


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Track a single request's end-to-end path across services, queues, and databases as a tree of timed spans to pinpoint latency and failures.

### Plain-English explanation (read this first)
One user click can touch ten services. Distributed Tracing follows that single request as a tree of timed 'spans' across every hop, including message brokers, by passing a trace ID in headers and message attributes. It pinpoints exactly which call consumed 400ms or failed — if propagation is complete and sampling keeps the rare slow/error traces.

### How it works — step by step
1. Propagate W3C traceparent/tracestate over HTTP, gRPC, and broker headers.
2. Instrument inbound requests, outbound calls, DB queries, and publish/consume as spans.
3. Keep span attributes low-cardinality and free of PII/secrets.
4. Use tail-based sampling to retain 100% of errors and latency outliers.
5. Link exemplars from metric spikes to traces; monitor propagation coverage.

### Picture
```plaintext
Client [trace 4bf92f...]
  Gateway span (2ms)
    Order Service span (380ms)
      DB query span (12ms)
      Payment RPC span (350ms)  <-- bottleneck identified
        [traceparent via headers / message attributes]
  Broker publish span -> Consumer span (same trace_id)
```
```mermaid
flowchart LR
  C[Client
trace_id] --> G[Gateway Span]
  G --> O[Order Service Span]
  O --> DB[(DB Span)]
  O --> P[Payment RPC Span
350ms]
  O -->|traceparent in message headers| B[(Broker)]
  B --> W[Consumer Span
same trace_id]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Trace | The full tree of spans for one request. |
| Span | One timed operation inside a trace. |
| Parent/child span | Hierarchy showing which call triggered which. |
| W3C traceparent | Standard header carrying trace_id and span_id. |
| Baggage | Low-cardinality context propagated alongside the trace. |
| Context propagation | Carrying IDs across every synchronous/async hop. |
| Head-based sampling | Deciding at entry before knowing outcome. |
| Tail-based sampling | Deciding at collector after seeing errors/latency. |
| Exemplar | A trace ID attached to a metric spike. |
| Attribute cardinality | Distinct values of a span attribute (must stay small). |
| Critical path | The slowest branch that determines total latency. |
| Async propagation | Injecting context into queue/message headers. |

### Quick comparison

| Sampling | Head-based | Tail-based | Principal call |
|---|---|---|---|
| Decision point | At trace start | At collector after trace completes | Tail for error/tail retention |
| Error capture | May drop rare errors | Keeps 100% of errors/slow traces | Critical for incident debugging |
| Cost | Low (early drop) | Higher (buffer/decision state) | Balance against SLO/severity |

### Rules you must not break
- Trace context propagates across every synchronous and asynchronous hop.
- Sampling retains 100% of errors and latency outliers (tail-based or error-forcing).
- Span attributes are bounded/low-cardinality and free of PII/secrets.

### Numbers and limits to remember
- Typical sampling: 1-10% baseline head sampling + 100% retention of error traces and traces above the latency threshold via tail-based rules.
- Trace-latency overhead target: instrumentation + propagation should add <1ms p99 per hop; collector export is async/buffered.
- Span attribute cardinality guard: bound distinct values per attribute (e.g. no user_id, no raw URI); one high-cardinality attribute can break the tracing backend.

### What breaks in production (and the fix)
- **Broken propagation across async:** A service publishes to Kafka without injecting traceparent; the consumer starts a disconnected trace, hiding half the workflow. *Fix:* Standardized OTel instrumentation for brokers and propagation contract tests asserting trace continuity.
- **Sampled away the incident:** Head-based 1% sampling drops the few failing requests; on-call has no traces for the Sev1. *Fix:* Tail-based rules retaining 100% of errors/high-latency traces, plus force-trace flag for debug sessions.
- **Cardinality/PII explosion:** Span attributes include raw URLs or user IDs; backend costs spike and PII lands in traces. *Fix:* Attribute allow-list, redaction in the collector, and CI checks on instrumentation.

### What to measure
- trace_propagation_coverage_rate by hop (synchronous and async) — primary correctness SLI.
- sampled_trace_rate, error_trace_retention_rate, and tail_sampling_dropped_count.
- collector_queue_depth and trace_export_lag.
- exemplar_link_rate from metric spikes to traces.

### Security and privacy in plain words
- Trace baggage/attributes must never carry tokens, PII, or secrets — they propagate widely and are retained across systems; enforce redaction in collectors.
- Tracing backends hold service topology and request metadata; restrict access and encrypt retention, especially for multi-tenant environments.

### Real-world examples
1. OpenTelemetry (OTel) with W3C Trace Context + Jaeger/Tempo/vendor backends is the modern standard; Google's Dapper paper originated production distributed tracing at scale.
2. Uber's Jaeger and Netflix's tracing work highlighted the criticality of async propagation and tail-based sampling to capture the rare slow/error traces that matter.

### Fast interview answers

#### Q1. Why is tail-based sampling often preferred over head-based for production?

**Answer:** Head-based sampling decides at the entry point before knowing whether a request will fail or be slow, so a 1% rate can discard exactly the rare error/tail traces you need in an incident. Tail-based sampling decides at the collector after the trace completes, allowing 100% retention of errors and latency outliers while sampling normal traffic — at the cost of collector buffering.

#### Q2. How do you maintain trace continuity across a message broker?

**Answer:** Inject W3C traceparent/tracestate into message headers or attributes on publish and extract them in the consumer to continue the trace (or link traces for long-decoupled workflows). Without this, the consumer starts a new trace and the end-to-end picture is broken; verify with propagation tests.

#### Q3. What should NOT be put in span attributes or baggage?

**Answer:** High-cardinality values (user_id, raw URI, session ID, order ID as an attribute) and sensitive data (PII, tokens, secrets). High-cardinality attributes inflate backend cost and break queries; baggage propagates to every downstream hop and is widely retained, so keep it to low-cardinality, non-sensitive context like tenant tier.

### Mistakes to avoid
- Propagating trace context only over HTTP and forgetting queues/events.
- Uniform head sampling that drops error and slow traces.
- Putting raw URLs, user IDs, or PII into span attributes/baggage.

### 1-minute sign-off checklist
- [ ] W3C traceparent propagated across HTTP, gRPC, and message headers.
- [ ] Tail-based/error-forcing sampling retains 100% of errors and tail outliers.
- [ ] Low-cardinality span attributes; PII/secrets redacted in collector.
- [ ] Exemplars link metrics to representative traces.
- [ ] Propagation coverage and collector lag instrumented.

---

## 50 — Application Metrics


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Expose numeric time-series measurements (RED/USE, business SLIs) from services to drive SLOs, dashboards, and alerting.

### Plain-English explanation (read this first)
Metrics are cheap numeric time series — request rate, error ratio, latency histograms, queue depth — used for SLOs, dashboards, burn-rate alerts, and autoscaling. Unlike logs, they aggregate across thousands of instances. Two rules matter most: measure user-facing SLIs with histograms (averages hide tails), and keep label cardinality strictly bounded (one user_id label can crash the time-series DB).

### How it works — step by step
1. Define user-journey SLIs (availability = good/total, latency = fraction under threshold).
2. Emit RED (Rate, Errors, Duration histograms) and USE (Utilization, Saturation, Errors).
3. Choose histogram buckets around SLO thresholds.
4. Allow-list labels; normalize URLs into route templates (/orders/:id).
5. Alert on multi-window error-budget burn, with exemplars linking spikes to traces.

### Picture
```plaintext
Service -> [Metrics SDK / OTel] -> [/metrics scrape or OTLP push]
   -> [TSDB: Prometheus / Mimir / managed]
   -> SLI recording rules -> SLO burn-rate alerts -> dashboards & autoscalers
   Labels: service, method, status, tenant_tier (NEVER user_id / raw URI)
```
```mermaid
flowchart LR
  S[Service
OTel Metrics] --> P[(TSDB
Prometheus/Mimir)]
  P --> RR[Recording Rules
SLIs]
  RR --> SLO[SLO + Burn-Rate Alerts]
  RR --> D[Dashboards]
  RR --> ASG[Autoscaling / HPA]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| SLI | Service Level Indicator — a measured user-facing signal. |
| SLO | Service Level Objective — target for an SLI over a window. |
| Error budget | Allowed failure time (99.9% ≈ 43min/28d). |
| Burn rate | How fast the error budget is being consumed. |
| RED method | Rate, Errors, Duration for services. |
| USE method | Utilization, Saturation, Errors for resources. |
| Histogram | Distribution of latency observations in buckets. |
| Buckets | Latency ranges used to compute p95/p99. |
| Label cardinality | Distinct label combinations → number of time series. |
| TSDB | Time-Series Database (Prometheus/Mimir). |
| Recording rule | Precomputed SLI query. |
| Exemplar | Trace ID linked to a histogram bucket. |
| Multi-window alert | Fast + slow burn windows to reduce noise. |

### Quick comparison

| Metric type | Counter | Gauge | Histogram | Principal call |
|---|---|---|---|---|
| Behavior | Monotonic cumulative | Point-in-time value | Distribution of observations | Pick for the question |
| Examples | requests_total, errors_total | in_flight_requests, queue_depth | request_duration_seconds | Histograms for latency SLOs |
| Pitfall | Resets on restart (use rate()) | Can miss brief spikes | Wrong buckets hide tails | Bucket around SLO thresholds |

### Rules you must not break
- SLIs are derived from user-visible requests and tie directly to SLOs/error budgets.
- Latency is measured with histograms; label cardinality is strictly bounded.
- Alerts are actionable, tied to runbooks/owners and error-budget burn.

### Numbers and limits to remember
- Cardinality math: 5 services × 20 routes × 5 statuses × 3 tiers = 1,500 series; adding user_id with 10M values → ~15 billion series (TSDB failure).
- Error budget: 99.9% ≈ 43min/28d, 99.95% ≈ 21min/28d, 99.99% ≈ 4.3min/28d; burn-rate alerts catch fast and slow exhaustion.
- Scrape/export cadence: 15-60s for service metrics, 10-30s for autoscaling signals; keep scrape CPU <1-2% of service budget.

### What breaks in production (and the fix)
- **Cardinality explosion:** A developer adds `user_email` as a label; TSDB memory spikes and monitoring collapses during the very incident it should catch. *Fix:* Label allow-list in instrumentation SDK/CI, path templating, and cardinality budget alerts per metric.
- **Average latency hides tail:** Dashboard shows 40ms average while p99 is 4s and users time out. *Fix:* Histograms with SLO-aligned buckets and p95/p99/p99.9 SLIs on dashboards and alerts.
- **Alert fatigue:** Hundreds of raw threshold alerts page on noise; real SLO breaches are ignored. *Fix:* Multi-window burn-rate alerts, runbook + owner for every page, and error-budget policy.

### What to measure
- sli_availability and sli_latency (good/total) per user journey over 28d.
- error_budget_remaining and burn_rate by window (1h/5m, 6h, 3d).
- active_series_count per metric and cardinality_growth_rate.
- metric_exemplar_count and scrape_health / export_lag.

### Security and privacy in plain words
- Metrics endpoints (/metrics) can reveal internal topology, versions, and traffic patterns; restrict access to the monitoring network and avoid encoding PII/tenant identifiers in labels.
- Metrics pipelines should be isolated from application failure domains so monitoring survives the outage it observes.

### Real-world examples
1. Google's SRE book defines SLIs/SLOs/error budgets and multi-window burn-rate alerting, now standard practice with Prometheus/Mimir and OpenTelemetry metrics.
2. The RED method (Tom Wilkie) and USE method (Brendan Gregg) are widely adopted heuristics for choosing service- and resource-level metrics.

### Fast interview answers

#### Q1. Why are histograms essential instead of average latency?

**Answer:** Averages collapse the distribution and hide bimodal tails: 99 requests at 10ms and 1 request at 10s averages ~110ms, looking healthy while 1% of users time out. Histograms preserve the distribution so you can compute p95/p99/p99.9 and the exact fraction of requests under the latency SLO, and attach exemplars to investigate outliers.

#### Q2. How do you prevent cardinality explosions in metrics?

**Answer:** Enforce a strict label allow-list in the metrics SDK/CI, normalize high-cardinality identifiers (route templates instead of raw URLs, tenant tiers instead of user IDs), set per-metric series budgets, and alert on active_series_count growth before the TSDB is impacted.

#### Q3. How should alerts be designed for an SLO-driven team?

**Answer:** Page on fast error-budget burn (e.g. 14.4× over 1h AND 5m) for user-visible SLOs with an owner and runbook, ticket slow burn (6×/6h, 1×/3d), and eliminate raw single-metric threshold pages that lack user impact. Tie release pace to remaining error budget.

### Mistakes to avoid
- Using unbounded labels like user_id or raw request URI.
- Alerting on average latency or CPU alone without user-facing SLO context.
- No exemplars/trace links, making metric spikes uninvestigable.

### 1-minute sign-off checklist
- [ ] User-facing SLIs and 28d SLOs defined per critical journey.
- [ ] RED/USE metrics with histograms bucketed around SLO thresholds.
- [ ] Label allow-list, path templating, and active-series budget enforced.
- [ ] Multi-window burn-rate alerts with owners and runbooks.
- [ ] Exemplars link metric spikes to traces; /metrics access restricted.

---

## 51 — Correlation IDs


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Attach a stable identifier to a request at entry and propagate it through every service, log, message, and external call to tie the journey together.

### Plain-English explanation (read this first)
A Correlation ID is one unique tag generated at the edge and carried through every service call, queue message, and log line for a request. It lets you grep all logs for one customer action in seconds, and lets support ask the customer for the ID shown on an error screen. It is simpler than a trace ID and always present (never sampled away).

### How it works — step by step
1. Generate a random ID at the edge (or strictly validate a trusted partner ID).
2. Return it in response headers and error payloads for support.
3. Auto-forward it with shared HTTP/gRPC/broker middleware.
4. Bind it to the logging context so every line includes it automatically.
5. Validate format/charset to block log injection; scope log queries by tenant.

### Picture
```plaintext
Edge: generate/accept X-Correlation-Id: c7f3... (validate format/length)
  -> Gateway -> Order Service -> Kafka message header -> Worker -> Payment API
  every log: {correlation_id: 'c7f3...', service, ...}
  support lookup by correlation_id -> complete cross-service timeline
```
```mermaid
flowchart LR
  C[Client] -->|X-Correlation-Id| G[Gateway]
  G -->|propagate| O[Order Service]
  O -->|header in message| B[(Broker)]
  B --> W[Worker
logs same ID]
  O --> L[Central Logs
query by correlation_id]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Correlation ID | One stable ID tying logs/events for a request. |
| X-Request-Id | Common HTTP header name. |
| Edge generation | Minting the ID at the first entry point. |
| Propagation middleware | Shared code that forwards the ID everywhere. |
| Logging context | Thread/async-local context adding the ID to every log. |
| trace_id vs correlation_id | Trace ID has spans + sampling; correlation ID is always present. |
| Saga ID | Workflow-level ID that can double as correlation key. |
| Log injection | Forging log lines by supplying unsafe characters in an ID. |
| UUIDv4 / ULID | Random 128-bit ID formats; ULID is time-sortable. |
| Tenant scoping | Preventing cross-customer log lookup by ID. |
| Return-to-client | Sending the ID back for bug reports. |
| Coverage rate | Percentage of logs containing the ID. |

### Quick comparison

| Identifier | Correlation ID | Trace ID | Idempotency Key | Principal call |
|---|---|---|---|---|
| Purpose | Group logs/events for one request | Span tree + latency analysis | Dedupe a specific operation | Use each for its job |
| Scope | One user request or workflow | One traced execution | One logical command | Saga may carry both |
| Sampling | Present on all requests | May be sampled | Present on retries | Never sample correlation IDs |

### Rules you must not break
- Every request gets a validated correlation ID at the edge and returns it to the caller.
- The ID propagates across synchronous calls, async messages, and log lines automatically.
- Client-supplied IDs are validated/sanitized to prevent injection and cross-tenant confusion.

### Numbers and limits to remember
- ID format: 128-bit UUIDv4 or ULID (sortable by time) with strict regex validation (e.g. ^[a-zA-Z0-9_-]{8,64}$); reject/sanitize anything else.
- Propagation coverage target: 100% of service-to-service calls and broker messages carry and log the ID; measure via log-schema checks.
- Overhead: a single header/message attribute (~36 bytes) and one log field — negligible compared to the incident MTTR reduction.

### What breaks in production (and the fix)
- **ID dropped at a hop:** A new service or a hand-rolled HTTP client forgets to forward the ID; its logs are orphaned during an incident. *Fix:* Mandatory propagation middleware in shared clients + CI/log checks asserting correlation_id presence.
- **Log injection via client ID:** An attacker supplies a correlation ID containing newlines/fake log fields, forging audit entries or breaking log parsing. *Fix:* Strict format validation and structured JSON logging (not string concatenation) at the edge.
- **Cross-tenant ID collision:** Trusting client-supplied IDs allows one tenant to guess another's ID and correlate/query their logs. *Fix:* Mint server-side IDs (or namespace by tenant) and enforce tenant-scoped log access.

### What to measure
- correlation_id_log_coverage_rate by service (target 100%).
- correlation_id_propagation_gaps detected by trace/log mismatches.
- invalid_correlation_id_rejected_total and returned_in_response_rate.
- mean_time_to_reconstruct_request (incident MTTR proxy).

### Security and privacy in plain words
- Validate/sanitize incoming IDs (log-injection and injection-attack surface); use structured logging so user input can never forge log fields.
- Log search by correlation ID must enforce tenant/authorization scoping so it cannot be used to read another customer's events.

### Real-world examples
1. Zalando's X-Request-Id convention and OpenTelemetry Baggage/W3C Trace Context are common standards; many APIs return the correlation ID in responses for support triage.
2. Saga/workflow orchestrators often carry a saga/correlation ID across every participating service and message so the entire multi-service workflow can be queried end-to-end.

### Fast interview answers

#### Q1. How is a correlation ID different from a trace ID?

**Answer:** A trace ID belongs to distributed tracing and comes with a span tree, timing, and sampling semantics; it may be sampled away on normal traffic. A correlation ID is a simpler, always-present request/workflow identifier used to tie logs and events together across services (including async/non-instrumented hops) and to communicate with support/customers. When tracing covers all hops, the trace ID often serves as the correlation ID.

#### Q2. Should you trust a correlation ID sent by the client?

**Answer:** I validate it strictly (format/length/charset) if accepted for end-to-end correlation with a partner, but in multi-tenant or untrusted settings I prefer minting a server-side edge ID, returning it to the client, and using that as the authoritative key — preventing forged log fields and cross-tenant correlation. Structured JSON logging is essential either way.

#### Q3. How do you ensure every service propagates the ID without relying on discipline?

**Answer:** Provide shared HTTP/gRPC client and server middleware plus broker instrumentation that automatically extract/inject the ID and bind it to the logging context, and add CI/contract checks or log-coverage monitors that alert on any service emitting logs without a correlation ID.

### Mistakes to avoid
- Generating a new ID at each hop, breaking end-to-end correlation.
- Logging raw client-supplied IDs via string concatenation (log injection).
- Omitting the ID from broker messages, orphaning async consumers.

### 1-minute sign-off checklist
- [ ] Edge generates/validates a random correlation ID and returns it in responses.
- [ ] Shared middleware propagates it across HTTP/gRPC/messages and logging context.
- [ ] Strict format validation prevents log injection.
- [ ] 100% log coverage verified per service; tenant-scoped log queries.
- [ ] Clear relationship to trace ID and saga ID documented.

---

## 52 — Audit Logging


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Record an immutable, tamper-evident history of security-relevant and business actions with actor, timestamp, target, and outcome.

### Plain-English explanation (read this first)
Audit Logging answers 'who did what, to which resource, when, and with what outcome' as legally usable evidence — logins, permission changes, payments, data exports. Unlike ordinary logs, audit records must be complete (including failures), immutable/tamper-evident, and retained for years in independent WORM storage, while secrets and PII stay redacted.

### How it works — step by step
1. Define an event taxonomy covering authN/authZ, admin, data-access, and business actions.
2. Emit both success and failure outcomes atomically with the state change (or via Outbox).
3. Ship to append-only/WORM storage with hash chaining or signatures.
4. Set independent long retention and legal hold; encrypt and restrict reads.
5. Redact secrets/PII and run periodic integrity + restore drills.

### Picture
```plaintext
Action: admin@corp changes tenant_42 billing plan
  -> Atomic business tx + audit event {actor, action, target, before/after, ts, trace_id, source_ip}
  -> Tamper-evident append-only store (WORM / hash chain, independent retention)
  -> SIEM alerts on high-risk actions; immutable archive for compliance
```
```mermaid
flowchart LR
  ACT[Actor / Admin / User Action] --> SVC[Service
atomic state + audit outbox]
  SVC --> DB[(Business DB)]
  SVC --> AUD[Audit Stream
append-only / signed]
  AUD --> SIEM[SIEM / Alerting]
  AUD --> WORM[(Immutable Archive
retention policy)]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Audit event | A recorded security/business action with actor and outcome. |
| Actor | Human user or workload identity performing the action. |
| Target resource | What was read/changed (tenant, record, config). |
| Outcome | Success, denial, or failure — all must be recorded. |
| Tamper-evident | Any edit or deletion is detectable (hash chain/signature). |
| Hash chain | Each record includes the previous record's hash. |
| WORM storage | Write-Once-Read-Many storage that cannot be overwritten. |
| Legal hold | Suspending deletion for an investigation. |
| Retention policy | How long records are kept (often years). |
| Separation of duties | App writers cannot delete audit history. |
| Completeness check | Comparing state changes to emitted audit events. |
| SIEM | Security system that ingests and alerts on audit logs. |
| Audit the auditors | Logging every query made against audit logs. |

### Quick comparison

| Log type | Audit Log | Application Log | Metric | Principal call |
|---|---|---|---|---|
| Purpose | Accountability / compliance / forensics | Debugging / operations | SLOs / trends | Separate pipelines & retention |
| Integrity | Immutable / tamper-evident | Mutable / rotatable | Aggregated | WORM/hash-chain for audit |
| Completeness | 100% of covered actions | Sampled acceptable | Aggregated | Atomic with state change |
| Consumers | Compliance, SIEM, investigations | Engineers | SRE/autoscaling | Different SLAs and access |

### Rules you must not break
- Every security/business-critical action produces a complete, immutable audit event.
- Audit emission is atomic with (or reliably outboxed from) the action; failures are also recorded.
- Audit storage is append-only/tamper-evident with independent retention and access control.

### Numbers and limits to remember
- Clock synchronization: NTP/PTP drift <10-50ms across hosts so cross-service audit timelines are orderable for forensics.
- Retention: commonly 1-7 years for regulated financial/healthcare audit trails with legal-hold support; design storage cost and tiering accordingly.
- Integrity verification cadence: periodic hash-chain/signature verification and restore drills (e.g. monthly/quarterly) to prove logs are complete and readable.

### What breaks in production (and the fix)
- **Audit logs lost with app logs:** Applying the 7-day application log retention deletes audit history needed for a regulatory investigation. *Fix:* Separate audit pipeline/storage with independent retention and legal-hold policies.
- **Mutable audit store:** An insider or compromised admin edits/deletes records to cover unauthorized access. *Fix:* Append-only/WORM storage, hash chaining/signatures, least-privilege credentials, and external replication.
- **Missing failure events:** Only successful actions are audited, so brute-force attempts and denied privilege escalations leave no trace. *Fix:* Audit success and failure outcomes, especially authentication, authorization, and admin changes.

### What to measure
- audit_event_completeness (state changes vs emitted audit events; must be 100%).
- audit_delivery_lag and audit_write_failure_total (page on failures — gaps are compliance violations).
- integrity_verification_pass_rate and last_successful_restore_drill_age.
- audit_log_query_count (audit the auditors) and unauthorized_access_attempts.

### Security and privacy in plain words
- Audit logs are high-value evidence: encrypt at rest/in transit, enforce strict RBAC with separation of duties (application writers cannot delete, operators cannot silently alter), and replicate to an independent security account.
- Never store raw secrets/passwords in audit payloads; redact before emission and validate with automated tests.

### Real-world examples
1. Double-entry ledgers and financial systems (PCI-DSS, SOX) require immutable audit trails of every posting, adjustment, and privileged action, often shipped to WORM/SIEM systems.
2. Cloud providers (AWS CloudTrail, GCP Audit Logs) implement managed audit logging with separate retention, integrity controls, and integration into security monitoring.

### Fast interview answers

#### Q1. How do you guarantee audit logs are never missing for a state change?

**Answer:** Emit the audit record in the same local database transaction as the business change, or write it to a Transactional Outbox committed atomically with the state and relayed reliably. Treat audit delivery failures as page-worthy (a gap is a compliance violation), monitor completeness by comparing state-change counts to audit events, and never drop audit events under load.

#### Q2. How do you make audit logs tamper-evident?

**Answer:** Ship to an independent append-only/WORM store with restricted credentials (writers cannot delete or overwrite), chain record hashes or sign batches with a key held outside the application's trust boundary, replicate to a separate security account, and run periodic integrity-verification and restore drills.

#### Q3. Should audit logs record failed actions too?

**Answer:** Absolutely — failed logins, denied authorizations, rejected privileged commands, and failed data exports are often the most important forensic evidence of an attack or misuse. Audit both success and failure outcomes with actor, target, reason, and source context, while redacting secrets and PII.

### Mistakes to avoid
- Mixing audit events into rotatable application logs with short retention.
- Logging only successful operations and omitting denials/failures.
- Storing credentials or unredacted PII in audit payloads.

### 1-minute sign-off checklist
- [ ] Audit event taxonomy covers authN/authZ, admin, data-access, and business actions.
- [ ] Atomic emission with state change (transaction or outbox); failures audited too.
- [ ] Append-only/tamper-evident store with independent retention and legal hold.
- [ ] Redaction of secrets/PII; encryption and least-privilege RBAC.
- [ ] Completeness monitoring, integrity verification, and restore drills.

---

## 53 — Health Check API


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Provide a well-defined HTTP/API endpoint that reports an instance's liveness, readiness, and dependency status for orchestrators and operators.

### Plain-English explanation (read this first)
This is the HTTP interface for health: `/health/live`, `/health/ready`, and an optional auth-gated `/status` for operators. Machine probes must be fast, local, and uncached (`Cache-Control: no-store`) so they never withdraw the whole fleet; detailed diagnostics belong behind access control and must not leak hostnames, versions, or secrets.

### How it works — step by step
1. Expose distinct live, ready, and operator status paths with 200/503 semantics.
2. Set Cache-Control: no-store so proxies never serve a stale 'healthy'.
3. Bound every check with short timeouts; use cached background dependency health.
4. Flip readiness to 503 on SIGTERM and drain in-flight requests before exit.
5. Auth-gate and redact detailed diagnostics; keep endpoints strictly read-only.

### Picture
```plaintext
GET /health/live  -> 200 OK | 503 (process stuck; orchestrator restarts)
GET /health/ready -> 200 OK | 503 (no new traffic; drain in-flight)
GET /status       -> 200 {version, uptime, components:{db,cache}, ...} (auth-gated, operator only)
  Machine probes: fast, local, no auth.   Diagnostics: detailed, access-controlled.
```
```mermaid
flowchart LR
  ORCH[Orchestrator / LB] -->|GET /health/ready| APP[Service Health Handler]
  ORCH -->|GET /health/live| APP
  OP[Operator / Monitoring] -->|GET /status (auth)| APP
  APP -->|local checks + cached dep status| RESP[Structured Status JSON
+ HTTP 200/503]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| /health/live | Minimal local check; failure triggers restart. |
| /health/ready | Can serve traffic; failure removes instance from endpoints. |
| /status | Optional detailed operator diagnostics (auth-gated). |
| HTTP 200/503 | Healthy vs not-ready/unhealthy status codes. |
| Cache-Control: no-store | Prevents intermediaries from caching probe replies. |
| Bounded check | Every internal check has a strict timeout. |
| Background health cache | Dependency state refreshed asynchronously. |
| SIGTERM drain | Flip readiness off before the process exits. |
| preStop hook | Delay allowing endpoint deregistration to propagate. |
| Operator diagnostics | Version, uptime, queue depth, component state. |
| Information disclosure | Leaking internal hostnames/versions/secrets. |
| Read-only endpoint | No query parameters that trigger actions. |

### Quick comparison

| Endpoint | Audience | Checks | Failure action | Principal call |
|---|---|---|---|---|
| /health/live | Orchestrator | Local process responsiveness | Restart container | Never check remote deps |
| /health/ready | LB / Service mesh | Local ability to serve | Remove from endpoints | Tolerate brief dep blips |
| /status or /health/detailed | Operators / monitoring | Components, version, queues | Info only (auth-gated) | Restrict + redact details |

### Rules you must not break
- Liveness and readiness are separate, with clear HTTP semantics and no cross-dependency liveness checks.
- Probes are fast, bounded, and uncached by intermediaries (Cache-Control: no-store).
- Detailed diagnostics are access-controlled and free of secrets/internal topology leakage.

### Numbers and limits to remember
- Probe response target: <10ms p99 with an internal check timeout <1s and orchestrator probe timeout 1-3s.
- Cache-Control: no-store / no-cache on all health endpoints so load balancers or CDNs never cache a stale 'healthy' response.
- Readiness flip on SIGTERM should happen within milliseconds; preStop/drain delay >= endpoint deregistration propagation time.

### What breaks in production (and the fix)
- **Health endpoint checks all dependencies:** Every instance returns 503 when one shared DB slows; orchestrators remove all endpoints and restart pods simultaneously. *Fix:* Keep liveness local; make readiness tolerant/degraded; avoid fleet-wide dependency-gated withdrawal.
- **Slow health check:** A hanging DB query blocks the probe past its timeout; kubelet marks the pod unready or dead despite the service being fine. *Fix:* Bound every check with short timeouts and use cached background health state.
- **Information disclosure via /health:** An unauthenticated detailed health endpoint leaks DB hostnames, versions, and internal service topology. *Fix:* Restrict detailed endpoints to internal/mesh access with auth; expose only minimal status publicly.

### What to measure
- health_endpoint_p99_latency and health_check_timeout_count.
- readiness_503_transition_count and liveness_restart_count.
- endpoint_registration_churn and in_flight_dropped_on_termination.
- diagnostic_endpoint_unauthorized_access_attempts.

### Security and privacy in plain words
- Machine probes often run unauthenticated on internal ports — restrict to internal network/mesh, never bind detailed diagnostics to public interfaces, and redact hostnames, versions, and connection details.
- Do not implement health endpoints that accept query parameters to trigger actions (e.g. ?reset=true); keep them strictly read-only.

### Real-world examples
1. Kubernetes' startup/liveness/readiness probe contracts and Envoy/ALB health-check configuration are the canonical consumers of health check APIs; Spring Boot Actuator (/actuator/health/liveness, /readiness) is a common implementation.
2. Google SRE guidance (health checks should be minimal and local for liveness) directly informs how production health APIs are scoped.

### Fast interview answers

#### Q1. What is the difference between the 'Health Check' pattern and a 'Health Check API'?

**Answer:** The pattern covers the orchestration strategy (which probe triggers restart vs traffic removal). The Health Check API is the concrete interface: path design, HTTP status semantics, response shape, caching headers, timeouts, access control, and graceful-shutdown integration that make the strategy work reliably.

#### Q2. What should a readiness endpoint check, and what should it avoid?

**Answer:** Readiness should verify local ability to serve (config loaded, listeners bound, essential local caches/warm-up complete, not shutting down). It should avoid making all instances fail simultaneously on a shared remote dependency — use degraded service or circuit breakers instead of withdrawing 100% of capacity for a brief DB blip.

#### Q3. How do you prevent health endpoints from leaking sensitive information?

**Answer:** Keep machine probes minimal (status code only), cache-control: no-store, and put any detailed component/version diagnostics on a separate auth-gated endpoint restricted to the internal network/mesh with redacted hostnames and no credentials or stack traces.

### Mistakes to avoid
- A single /health endpoint doing synchronous checks of every remote dependency.
- Cached 'healthy' responses served by an intermediary proxy.
- Unauthenticated detailed status endpoints exposing internal hostnames and versions.

### 1-minute sign-off checklist
- [ ] Separate /health/live, /health/ready, and access-controlled /status endpoints.
- [ ] Bounded local checks with Cache-Control: no-store; no remote liveness checks.
- [ ] Readiness flips 503 on SIGTERM with preStop drain before exit.
- [ ] Detailed diagnostics restricted, redacted, and strictly read-only.
- [ ] Probe latency, timeouts, and endpoint churn instrumented.

---

## 54 — Exception Tracking (Error Monitoring)


> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Capture, aggregate, deduplicate, and alert on unhandled errors and exceptions with stack traces, context, release, and user impact.

### Plain-English explanation (read this first)
Exception Tracking (Sentry, Bugsnag, OpenTelemetry error spans) catches unhandled errors, groups similar stack traces into one issue with a count, and attaches release, correlation ID, user tier, and breadcrumbs. It turns scattered error logs into a triage queue and can stop a canary when a new deploy introduces a new error — with strict PII/secret scrubbing and rate limiting.

### How it works — step by step
1. Instrument uncaught exceptions and rejected promises with release/commit SHA.
2. Fingerprint by stack signature so one bug is one issue with occurrences.
3. Attach correlation/trace ID and low-cardinality context (never raw bodies/secrets).
4. Scrub PII/secrets in both SDK and ingestion; rate-limit per fingerprint.
5. Wire new-error/affected-user spikes into release health and canary rollback gates.

### Picture
```plaintext
Throw / unhandled rejection -> [SDK: capture + scrub PII + breadcrumbs]
   -> [Group by fingerprint + release/version] -> [Triage queue]
   -> alert on NEW error in release or spike in affected users
   -> link to trace_id, logs, and deploy pipeline (auto-rollback gate)
```
```mermaid
flowchart LR
  APP[Service Runtime
SDK / OTel] -->|exception + context| TRK[Exception Tracker
fingerprint + dedupe]
  TRK --> SCRUB[PII / Secret Scrubbing]
  SCRUB --> UI[Triage / Release Health]
  UI -->|new error spike| ALERT[Alert / Canary Abort]
  UI -.->|trace_id| LOGS[Logs / Traces]
```

### Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Fingerprint | Signature used to group similar errors into one issue. |
| Grouping / dedupe | Turning thousands of occurrences into one actionable bug. |
| Release health | Error comparison across versions/deploys. |
| Stack trace | Call chain showing where the exception occurred. |
| Breadcrumbs | Recent operations leading up to the error. |
| Correlation context | trace_id, release, tenant tier — not PII. |
| Affected users | Distinct users hitting an error (impact measure). |
| Rate limit per fingerprint | Caps duplicate events during an error storm. |
| PII scrubbing | Removing tokens/passwords/personal data before storage. |
| Error storm | A single bug generating huge event volume. |
| Canary abort gate | Automatic halt when a deploy introduces new errors. |
| OTel exception span | Exception recorded on the distributed trace. |

### Quick comparison

| Signal | Exception Tracking | Error Metrics | Error Logs | Principal call |
|---|---|---|---|---|
| Strength | Stack trace + grouping + triage | Rate/impact trends & SLOs | Forensic detail per event | Combine: metrics alert, tracker triages |
| Granularity | Per unique bug fingerprint | Aggregated counters | Per event | Trackers group, metrics measure |
| Cost control | Rate-limit/sample duplicates | Bounded cardinality | Volume × retention | Scrub PII everywhere |

### Rules you must not break
- Errors are deduplicated by stable fingerprint with release/version and correlation context.
- PII and secrets are scrubbed before storage; volume is bounded by rate limits.
- New/spiking errors in a release are wired into alerting and progressive-delivery gates.

### Numbers and limits to remember
- Volume guardrail: one uncaught error in a hot loop can generate 10k+ events/min — rate-limit per fingerprint (e.g. 100/min) and alert on the *rate* rather than storing every duplicate.
- Release-health gate example: abort canary if a new error fingerprint affects >0.1% of requests or >N distinct users within 10 minutes of rollout.
- Context budget: include IDs and low-cardinality flags, never raw request bodies or environment dumps; scrubbing runs both in SDK and server-side.

### What breaks in production (and the fix)
- **Error storm overwhelms tracker:** A broken deploy throws on every request; exception volume spikes costs and hides the signal. *Fix:* Per-fingerprint rate limiting, spike detection that alerts on rate, and canary/rollback integration.
- **PII in stack/local variables:** An exception handler captures a request object with passwords/tokens/customer data and ships it to a third-party tracker. *Fix:* SDK + server-side scrubbing, field allow-listing, and periodic sampling audits of stored events.
- **Errors invisible to release gates:** Tracker is only consulted manually; a new exception ships to 100% because canary checks only 5xx metrics. *Fix:* Wire release-health/error-fingerprint signals into progressive delivery and error-budget policy.

### What to measure
- new_error_fingerprints_per_release and affected_users_per_error.
- exception_rate_by_service/version and exception_storm_rate_limit_drops.
- release_health_status (healthy/regressed) and canary_abort_from_exceptions_total.
- scrub_rule_hits and pii_leak_audit_failures.

### Security and privacy in plain words
- Exception payloads frequently contain sensitive local state — enforce scrubbing in both SDK and ingestion pipeline, restrict access to error-tracking data, and honor data-residency/retention requirements (self-host if needed).
- Never attach secrets, tokens, or full personal data as 'context' to make debugging easier; use opaque IDs to look up authorized data instead.

### Real-world examples
1. Sentry and Bugsnag popularized release health and fingerprint-based grouping, integrating with CI/CD to flag or block deploys that introduce new exceptions.
2. OpenTelemetry error recording links exceptions to spans/traces so an error event pivots directly into the distributed trace that produced it.

### Fast interview answers

#### Q1. How do you prevent an exception storm from overwhelming error tracking?

**Answer:** Rate-limit per fingerprint (keep 100% of new/unique errors, sample or cap repeats), alert on the exception *rate* and affected-user count rather than raw volume, and connect new-error detection to canary/rollback so the faulty deploy is reverted quickly instead of generating millions of duplicate events.

#### Q2. What context should be attached to a captured exception?

**Answer:** Include service, version/commit SHA, environment, trace/correlation ID, user/tenant tier (not PII), recent breadcrumbs, and feature-flag state needed to reproduce — while scrubbing headers, request bodies, local variables, and secrets both in the SDK and server-side.

#### Q3. How does exception tracking complement metrics and SLOs?

**Answer:** Metrics quantify user impact and drive SLO/burn-rate alerts ('error rate is 2%'), while exception tracking explains *why* ('new NullPointerException in checkout v2.14 affecting 1,200 users') and groups it into a triageable bug with a stack trace. Wiring new fingerprints into release gates turns that into automatic rollback.

### Mistakes to avoid
- Unbounded capture of repeated identical exceptions with no rate limiting.
- Attaching raw request bodies, tokens, or PII for 'easier debugging'.
- Treating exception tracking as a manual dashboard unrelated to release/CI gates.

### 1-minute sign-off checklist
- [ ] Uncaught errors/exceptions captured with stable fingerprinting and release SHA.
- [ ] Correlation/trace ID and low-cardinality context attached; secrets/PII scrubbed.
- [ ] Per-fingerprint rate limiting and new-error/affected-user alerts.
- [ ] Release-health signals integrated into canary/rollback gates.
- [ ] Retention, access control, and periodic scrubbing audits configured.
