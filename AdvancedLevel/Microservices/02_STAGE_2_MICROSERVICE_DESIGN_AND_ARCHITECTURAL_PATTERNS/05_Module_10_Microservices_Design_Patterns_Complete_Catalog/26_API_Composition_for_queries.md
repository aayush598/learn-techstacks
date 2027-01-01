# API Composition for Queries — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Serve cross-service read queries by fetching each owning service's data and joining it in the composer at read time, with no duplicated read store.

## Plain-English explanation (read this first)
This is API Composition applied to read queries: fetch each owning service's data at read time and join it in the composer, with no stored copy. The answer is always current and needs no projection code, but every query pays the fan-out cost and cross-service sorting or pagination is awkward. Move to a Materialized View when the query gets heavy.

## How it works — step by step
1. Break the query into one lookup per owning service.
2. Issue lookups in parallel with one shared deadline.
3. Join results in memory by stable IDs.
4. Apply sorting/pagination only after the join, within a bounded result set.
5. Track fan-out count, p99 latency, and dependency failures; migrate to a view if limits are hit.

## Picture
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

## Key concepts & terms (mini glossary)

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

## Quick comparison

| Dimension | API Composition | Materialized View | Principal call |
|---|---|---|---|
| Freshness | Read-through; authoritative per service | Eventual (projector lag) | Composition when freshness > complexity |
| Sort/paginate | Only via primary owner's key | Arbitrary cross-service keys | View when sorting spans domains |
| Latency | Parallel fan-out p99 | Single local read | View at high QPS / wide fan-out |
| Ops cost | No extra store/projector | Store + projector + reconciliation | Start with composition |

## Rules you must not break
- Downstream call count per query is bounded (batch lookups, no N+1).
- Pagination/sorting is anchored to one service's indexed sort key.
- No persistent duplicate read store is introduced by the composer.

## Numbers and limits to remember
- Success probability ≈ S^K for K required parallel calls at per-call success S — at S=99.9% and K=6, ~99.4%; degrade optional calls to protect the SLO.
- Latency: 4 parallel batch calls at 50ms p99 + 8ms join ≈ 60ms p99; 50 individual N+1 calls would be catastrophic.
- Promotion trigger: move to a Materialized View when query QPS, fan-out K, or cross-service sort/pagination needs make composition the bottleneck.

## What breaks in production (and the fix)
- **N+1 enrichment:** Composer calls Catalog once per order item; a 50-item page triggers 50 calls. *Fix:* Bulk `getByIds` APIs and an assertion that downstream call count <= constant per query.
- **Unbounded fan-out tail latency:** One optional dependency with a long timeout holds the whole response. *Fix:* Per-dependency deadlines below the global budget, circuit breakers, and explicit degradation.
- **Inconsistent composed state:** Order says 'captured' while payment lookup says 'authorized' because reads straddled a state change. *Fix:* Define freshness/consistency contract; read critical mutually-dependent fields from one owner or a view.

## What to measure
- composer_downstream_call_count_per_query (N+1 detector) and batch_size_distribution.
- composer_p99_latency and per-dependency timeout/degradation_rate.
- join_key_miss_rate (referential drift across services).
- query_qps and fan-out K — inputs to the view-promotion decision.

## Security and privacy in plain words
- Propagate the caller's identity and tenant scope to every batched lookup so each service enforces authorization on its own records.
- Composed responses aggregate multiple domains — enforce field-level redaction and avoid exposing internal IDs or cross-tenant data.

## Real-world examples
1. Chris Richardson's API Composition pattern is explicitly framed as the query-side counterpart to Materialized View, chosen when freshness outweighs query complexity.
2. Order-history or account-summary endpoints commonly compose a primary page from the owning service with batched enrichment from catalog, payment, and shipping services.

## Fast interview answers

### Q1. How do you paginate a query whose sort field is owned by a different service than the primary entity?

**Answer:** If the sort key crosses service boundaries, that is a strong signal to build a Materialized View with a combined sort index. As an interim measure, query the service owning the sort key for a page of candidate IDs, then enrich those IDs from the others — but be aware this cannot filter accurately across services before pagination.

### Q2. How do you guarantee the composer doesn't become a performance bottleneck?

**Answer:** Keep it stateless and horizontally scalable, enforce parallel batched calls with a shared deadline, cap fan-out K, cache immutable reference data, and monitor call count per query and p99 latency against the SLO. Promote hot queries to a Materialized View when composition no longer meets the budget.

### Q3. What consistency guarantees does API Composition provide?

**Answer:** None stronger than each individual service's read — there is no global snapshot, so results can reflect different instants across services. Document that contract, anchor critical mutually-consistent fields to a single owner, and switch to an event-built view when a consistent snapshot is required.

## Mistakes to avoid
- Sequential or N+1 calls masquerading as composition.
- Fetching all rows from multiple services to sort/paginate in memory.
- Silently returning partial composed data that looks complete to users.

## 1-minute sign-off checklist
- [ ] Primary owner returns the page/sort key; enrichment uses batched by-ID lookups.
- [ ] Parallel calls with inherited deadline and bounded fan-out K.
- [ ] Required vs optional dependencies with explicit degradation contract.
- [ ] Consistency/freshness contract documented in the API.
- [ ] Caller identity/tenant scope propagated to all downstream lookups.
