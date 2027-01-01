# Chained Microservices — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** A request traverses a sequence of services where each stage's output is the next stage's input, forming a synchronous call chain.

## Plain-English explanation (read this first)
A request walks through a line of services: A calls B, B calls C, C calls D. Each hop adds network time and another chance to fail. If every hop retries three times, one user click can turn into 3×3×3 = 27 downstream calls. Keep chains short, pass the remaining time budget down the chain, and use events when the next step does not need an immediate answer.

## How it works — step by step
1. Draw the request path and count every synchronous hop.
2. Give each hop a deadline derived from the caller's remaining time.
3. Limit retries to one layer and enforce an end-to-end retry budget (≤10%).
4. Break long chains with async events wherever an immediate reply is not needed.
5. Test tail latency and one-hop failure before shipping.

## Picture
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

## Key concepts & terms (mini glossary)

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

## Quick comparison

| Dimension | Chained synchronous | Event-driven choreography | Principal call |
|---|---|---|---|
| Latency | Sum of all hops (additive) | Decoupled; user ack fast | Chain only for steps needed in the response |
| Availability | Product of hop availabilities | Each step independent | Short chains; async for long workflows |
| Consistency | Easier to reason about, hard to roll back | Eventually consistent, needs reconciliation | Saga when multi-service commit |
| Debuggability | Linear but wide fan-out of traces | Requires event correlation | Propagate trace context in both |

## Rules you must not break
- No local DB transaction spans a network call to another service.
- Every hop receives and enforces a decreasing deadline.
- Every hop that commits state has a defined compensation if a later hop fails.

## Numbers and limits to remember
- Availability multiplication: 5 hops at 99.9% each → ~99.5% end-to-end; at 99% each → ~95.1%. Every extra hop spends part of the error budget.
- Latency addition: 6 hops at p99=70ms + 3ms network each → ~438ms p99 if uncorrelated; propagate deadlines so slow hops shed early.
- Rule of thumb: keep synchronous chains <=3-4 hops for user-facing latency budgets; longer workflows become sagas/events.

## What breaks in production (and the fix)
- **Deep-chain latency cascade:** One slow hop at the end inflates every upstream service's request duration, filling upstream connection pools and threads. *Fix:* Strict per-hop deadlines, bounded concurrency, and circuit breaking at each hop; fail fast once budget is exhausted.
- **Partial commit without compensation:** Hop C reserves inventory and commits, then Hop D (payment) fails; inventory stays reserved with no cleanup path. *Fix:* Define compensating transactions (release reservation) or convert the workflow to a saga with a coordinator andidempotent compensations.
- **Lost context across hops:** A hop drops traceparent or idempotency key, making retries duplicate charges and incidents untraceable. *Fix:* Enforce context propagation in shared client middleware and contract-test it across all hops.

## What to measure
- end_to_end_chain_p99 and per-hop latency share (flamegraph/trace-based).
- chain_success_rate vs product_of_hop_success_rate (exposes retry/amplification effects).
- deadline_exhausted_count per hop and compensation_triggered_count.
- in_flight_request_count and connection_pool_saturation at each hop.

## Security and privacy in plain words
- Every hop must re-verify authorization on its own resources — trusting 'the previous service authenticated' is a confused-deputy vulnerability, especially if a chain crosses trust zones.
- Use short-lived, audience-scoped tokens or mTLS workload identity per hop; do not forward a broad user credential blindly through every stage.

## Real-world examples
1. Classic order-placement chains (API Gateway → Order → Inventory → Payment → Shipping) illustrate both the clarity of synchronous workflows and the need for sagas when payment fails after inventory is reserved.
2. Netflix and Amazon deliberately cap synchronous chain depth in user-facing paths and push downstream notifications, analytics, and fulfillment into asynchronous event flows.

## Fast interview answers

### Q1. How do you prevent a slow downstream hop from cascading failure up the chain?

**Answer:** Propagate an absolute deadline from the edge so every hop knows its remaining budget, enforce per-hop timeouts shorter than that budget, cap concurrency with bulkheads, and break the circuit on sustained downstream failures. Upstream services then fail fast and shed work instead of accumulating threads and queues.

### Q2. When would you convert a synchronous chain into an event-driven saga?

**Answer:** When the workflow spans multiple independent service owners, is long-lived (seconds to hours), involves side effects that cannot be rolled back atomically, or requires high availability independent of downstream outages. Keep only the steps needed to acknowledge the user in the synchronous path and complete the rest via events, with explicit compensations and reconciliation.

### Q3. How do you ensure a retry at one hop does not double-charge or double-reserve?

**Answer:** Propagate an idempotency key from the edge to every state-changing hop, persist the key with the resulting state in the same transaction, and make handlers deterministic on that key. Combine this with fencing tokens so a stale retried request cannot overwrite newer state.

## Mistakes to avoid
- Holding a database transaction open across a synchronous service call.
- Hard-coded per-hop timeouts that ignore the caller's remaining deadline.
- Chaining 8-10 hops for steps that could be asynchronous or collapsed into one bounded context.

## 1-minute sign-off checklist
- [ ] Synchronous chain depth justified and <=3-4 hops for user-facing paths.
- [ ] Absolute deadline + trace context + idempotency key propagated at every hop.
- [ ] No DB transaction spans a network call; compensations defined.
- [ ] Per-hop timeouts, bulkheads, and circuit breakers configured.
- [ ] Each hop enforces its own authorization on its own resources.
