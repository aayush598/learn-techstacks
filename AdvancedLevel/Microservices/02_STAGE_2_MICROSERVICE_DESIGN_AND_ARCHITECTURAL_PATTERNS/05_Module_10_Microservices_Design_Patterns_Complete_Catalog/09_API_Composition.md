# API Composition — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Answer a query that spans multiple services by calling each service and joining their results in memory in a composing service.

## Plain-English explanation (read this first)
When one page needs data from several services and you do not want to store a copy, ask each service for its part and join the answers in memory. Example: to show an order page, call Order Service, Customer Service, and Catalog Service in parallel, then stitch the JSON together. It is the simplest starting point, but fan-out raises tail latency and cross-service sorting or pagination gets awkward.

## How it works — step by step
1. Identify the owning service for each piece of data in the response.
2. Call them in parallel with a shared deadline and bounded retries.
3. Join results in memory by key (order.customerId, item.productId).
4. Decide per-dependency behavior on failure: partial response, cached value, or error.
5. Move to a Materialized View if the query becomes high-QPS or needs complex joins/sorting.

## Picture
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

## Key concepts & terms (mini glossary)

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

## Quick comparison

| Approach | API Composition | Materialized View (CQRS) | Principal call |
|---|---|---|---|
| Freshness | Read-through, current per service | Eventually consistent (ms-s lag) | Composition when freshness > query complexity |
| Latency | Sum of parallel downstream p99 | Single local read | View wins at high QPS / complex joins |
| Complex queries | Poor (sort/paginate across services) | Excellent (local indexes) | View wins for search/analytics |
| Operational cost | Low, no extra data store | Projector + store + reconciliation | Start with composition, evolve to view |

## Rules you must not break
- Every downstream lookup is bounded by the request's deadline and called in batch, never N+1.
- Joins are performed on stable identifiers (IDs), not on mutable natural keys.
- The composer does not own a database or write to any service's data.

## Numbers and limits to remember
- Parallel fan-out of K independent calls each with p99 = t gives composite p99 ≈ t (max), but success probability ≈ S^K for per-call success S — at S=99.5% and K=8, only ~96% of requests succeed without degradation.
- Fan-out budget: keep K <= 3-5 required calls; batch lookups so call count is independent of result-set size.
- Latency example: 4 parallel calls at 60ms p99 + 10ms join ≈ 70ms p99; sequential would be 250ms.
- Trigger to migrate to a Materialized View: query QPS > a few hundred, join fan-out >5, or repeated cross-service sort/pagination pain.

## What breaks in production (and the fix)
- **N+1 amplification:** Composer fetches 50 orders then calls Catalog 50 times for product details; one user request becomes 51 downstream calls. *Fix:* Batch lookups (`getProductsByIds`), cache reference data with bounded TTL, and assert max downstream call count in tests.
- **Tail latency from wide fan-out:** A single slow optional dependency holds the whole composed response until timeout. *Fix:* Enforce per-dependency deadlines shorter than the overall budget; make optional dependencies non-blocking with graceful degradation.
- **Inconsistent snapshot:** Order says 'paid' while the composed payment status says 'failed' because the two reads straddled a state transition. *Fix:* Define an explicit consistency contract, read from a single authoritative source for critical fields, or use a Materialized View built from ordered events.

## What to measure
- composer_p99_latency and downstream_call_count_per_request (guard against N+1).
- per-dependency timeout_rate, error_rate, and degraded_field_rate.
- join_key_miss_rate (referential drift between services, e.g. order references a missing product).
- batch_size_distribution for lookup calls.

## Security and privacy in plain words
- The composer must propagate the caller's identity/tenant scope to every downstream call so each service enforces its own authorization — composing must not become a confusion-of-deputy bypass.
- Because composed responses aggregate data from multiple domains, apply field-level redaction and avoid leaking internal identifiers or cross-tenant records.

## Real-world examples
1. Chris Richardson's Microservices Patterns describes API Composition as the default query solution when a Materialized View's replication lag is unacceptable for a specific read.
2. A product-detail page composing catalog, pricing, inventory, and reviews from separate services is the canonical example; teams typically start with composition and move hot, complex queries to a view once QPS justifies it.

## Fast interview answers

### Q1. When do you move from API Composition to a Materialized View?

**Answer:** When composition hits its structural limits: the query is high-QPS, requires sorting/filtering/pagination across services, needs many joins, or the fan-out tail latency threatens the SLO. A Materialized View trades freshness (eventual, typically ms-seconds) for a single local read with rich indexes. I start with composition for low-volume reads and introduce a view only when measurements justify the projector and reconciliation cost.

### Q2. How do you implement pagination when the sort field lives in another service?

**Answer:** I avoid fetching everything. Ideally one service owns the primary entity and sort key (e.g. Orders sorted by created_at) and returns a page of IDs plus a cursor; the composer then enriches just that page from other services. If the sort key lives across services, that query is a strong signal to build a Materialized View with the combined sort index.

### Q3. How do you keep composed responses correct when one service is stale or down?

**Answer:** I classify fields by criticality and define the contract up front. Critical fields fail the request rather than show wrong data; optional fields degrade with explicit markers and short timeouts. For critical fields that must be mutually consistent, I either read from one authoritative owner or switch that query to an event-built read model with a known freshness watermark.

## Mistakes to avoid
- Sequential downstream calls and N+1 lookup patterns.
- Cross-service global sorting/pagination implemented by fetching all rows into memory.
- Returning silently incomplete composed responses that look authoritative to the user.

## 1-minute sign-off checklist
- [ ] Independent calls issued in parallel with a shared deadline.
- [ ] Batch lookups; downstream call count independent of result size.
- [ ] Required vs optional fields and degradation contract defined.
- [ ] Pagination driven by one owning service's sort key or a view.
- [ ] Caller identity/tenant scope propagated to every downstream call.
