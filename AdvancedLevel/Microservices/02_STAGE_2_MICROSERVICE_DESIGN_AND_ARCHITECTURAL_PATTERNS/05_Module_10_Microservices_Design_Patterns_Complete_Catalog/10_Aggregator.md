# Aggregator — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** A service that invokes multiple backend services, combines their results, and returns a single response to the client.

## Plain-English explanation (read this first)
An Aggregator is the service that does the stitching: it calls several backend services, combines their results, and returns one answer. Unlike a gateway (which does traffic plumbing), an aggregator understands domain meaning — for example 'build the checkout summary'. Keep it stateless, bound every call with a timeout, and degrade safely when one backend is slow or down.

## How it works — step by step
1. Define the single combined response the caller needs.
2. Call required dependencies in parallel; call optional ones with shorter budgets.
3. Apply per-dependency timeouts, circuit breakers, and bounded retries.
4. Merge results; for optional failures return a clearly marked partial response.
5. Instrument per-dependency latency and failure so the bottleneck is obvious.

## Picture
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

## Key concepts & terms (mini glossary)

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

## Quick comparison

| Dimension | Aggregator | Chained pipeline | Principal call |
|---|---|---|---|
| Latency | max(parallel branches) + combine | sum of hop latencies | Aggregator for independent lookups |
| Dependency | Fan-out; more simultaneous failure surface | Serial; any hop blocks all | Choose by data dependency graph |
| Logic risk | Can accumulate domain rules | Can accumulate hidden coupling | Keep composition policy thin and owned |
| Best use | Dashboard, itinerary, bundle quote | Multi-stage validation/approval | Let dependencies dictate shape |

## Rules you must not break
- Total downstream calls are bounded independently of result size (no N+1).
- Every fan-out call receives a strictly decreasing deadline derived from the client deadline.
- Partial results are explicitly labeled; required-dependency failures fail the operation.

## Numbers and limits to remember
- Reliability math: 5 independent dependencies at 99.5% each → ~97.5% all-success; with optional degradation, required dependencies alone determine failure rate.
- Tail latency: 6 parallel calls with p99=80ms → ~80-95ms p99 aggregator; if sequential, ~480ms.
- Retry amplification guard: with 3 downstream hops each retrying 2x, worst case 3^3=27x load — cap retries at the aggregator and propagate a budget header.

## What breaks in production (and the fix)
- **Thread/connection pool exhaustion:** A slow dependency causes the aggregator's shared pool to fill; all branches (including healthy ones) stall. *Fix:* Per-dependency bulkheads, adaptive concurrency limits, and strict timeouts.
- **Retry storm:** Aggregator retries and each backend retries, multiplying load during a partial outage. *Fix:* Single retry owner, full jitter, end-to-end retry budget, circuit breakers per dependency.
- **Aggregator as hidden monolith:** Bundle rules, eligibility, and pricing creep into the aggregator; changing a rule requires redeploying the aggregator for every client. *Fix:* Extract domain rules into the owning domain service; keep the aggregator to composition.

## What to measure
- aggregator_p99_latency and max_branch_latency (identifies the critical branch).
- downstream_call_count_per_request and per-dependency error/timeout_rate.
- degraded_response_rate and required_dependency_failure_rate.
- retry_amplification_ratio (total downstream attempts / client requests).

## Security and privacy in plain words
- Propagate caller identity and tenant scope to every branch; the aggregator must not broaden access to data a client is not authorized to see.
- Treat every backend as a distinct trust boundary and validate responses before combining (a compromised backend must not inject unescaped content into the combined response).

## Real-world examples
1. Travel-booking aggregation (flight + hotel + car) is the canonical Chow/S Richardson example where the aggregator also owns bundle policy.
2. E-commerce 'order detail' or 'account dashboard' aggregators combine orders, shipments, invoices, and recommendations from independently owned services.

## Fast interview answers

### Q1. How do you distinguish an Aggregator from a BFF?

**Answer:** An Aggregator is defined by the *operation*: combining results from multiple services into one response, often with a shared business combination rule. A BFF is defined by *client ownership*: a tailoring layer owned by a specific UI team. A BFF often uses aggregation internally, and an aggregator may serve multiple BFFs. If combination rules diverge by client, move them into client-owned BFFs.

### Q2. What is your failure policy when 1 of 5 parallel dependencies is down?

**Answer:** I classify each dependency at design time. Required (price, auth, inventory) → fail the request cleanly; optional (reviews, recommendations) → short timeout, circuit breaker, and an explicit 'unavailable' marker in the response. I also enforce a global deadline so an optional dependency can never hold the response past the client's budget.

### Q3. How do you avoid the aggregator becoming a bottleneck as traffic grows?

**Answer:** Keep it stateless and horizontally scalable, use per-dependency bulkheads and connection pooling, batch downstream lookups, and cache immutable reference data with bounded TTL. Monitor CPU and pool saturation against N+1 region loss, and split aggregators by client/domain when their scaling curves or ownership diverge.

## Mistakes to avoid
- Sequential fan-out when calls are independent.
- Shared unbounded thread pool across all downstream dependencies.
- Accumulating domain business rules in the aggregator until it becomes an unowned orchestration monolith.

## 1-minute sign-off checklist
- [ ] Parallel dispatch with inherited remaining deadline.
- [ ] Per-dependency bulkheads, timeouts, and circuit breakers.
- [ ] Required vs optional classification with explicit degradation contract.
- [ ] End-to-end retry budget and no N+1 downstream calls.
- [ ] Caller identity/tenant scope propagated to every branch.
