# Saga — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Maintain consistency across multiple services with a sequence of local transactions and compensating actions, instead of a distributed 2PC transaction.

## Plain-English explanation (read this first)
You cannot use one ordinary database transaction across three services' separate databases. A Saga breaks the job into a chain of local transactions. If a later step fails, you run compensating actions to reverse the business effect — refund the payment, release the inventory. Compensation is a new business operation, not a database rollback, so you must design it carefully.

## How it works — step by step
1. Break the workflow into local transactions, each committed in one service's DB.
2. Give every step an idempotency key and a durable saga state record.
3. Choose choreography (events) for simple flows or orchestration for complex visibility.
4. Define explicit compensating actions for every step that can fail afterward.
5. Add a reconciliation sweep for stuck sagas and alert on compensation rate.

## Picture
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

## Key concepts & terms (mini glossary)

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

## Quick comparison

| Dimension | Saga (Orchestration) | Saga (Choreography) | 2PC / XA | Principal call |
|---|---|---|---|---|
| Workflow visibility | Explicit state machine | Implicit in event handlers | Atomic but blocking | Orchestration for complex flows |
| Coupling | Coordinator knows steps | Services know events | Tight transactional coupling | Avoid 2PC across autonomous services |
| Failure handling | Central compensation logic | Distributed handlers | Automatic rollback | Saga compensations are business logic |
| Scalability | High; no global locks | High | Low; locks held across network | Saga for distributed scale |

## Rules you must not break
- Each saga step is a local ACID transaction in one service; no 2PC across services.
- Every step and compensation is idempotent on saga_id + step_id.
- Saga state is durable and recoverable; failures drive either forward retries or reverse compensations to a terminal state.

## Numbers and limits to remember
- Inventory reservation TTL example: 10-15 minutes — long enough for payment authorization (typically <2s p99), short enough that abandoned carts release stock quickly.
- Payment authorization vs capture: authorize (hold funds, reversible via void) before final fulfillment; capture only after all prerequisites succeed, reducing refund rate.
- Saga step budget: keep compensatable window short; each additional step multiplies the state combinations to test — target <=5-7 steps per saga with explicit state transition tests.

## What breaks in production (and the fix)
- **Compensation fails:** Release-stock or void-payment fails due to a downstream outage, leaving partial state (orphaned reservation or captured funds). *Fix:* Make compensations retryable with durable queueing, add expiry/TTL on holds, and provide reconciliation jobs + human escalation for un-compensatable states.
- **Duplicate saga execution:** Coordinator retries a command after a response was lost; inventory is reserved twice or payment captured twice. *Fix:* Idempotency keys persisted atomically with each step's result; dedupe on (saga_id, step_id).
- **Dirty read / oversell:** Two sagas read the same available stock before either reserves it and both proceed. *Fix:* Reservation with conditional update (`UPDATE stock SET available = available - 1 WHERE available >= 1`), optimistic version checks, and short TTL holds.

## What to measure
- saga_success_rate, saga_duration_p99, and terminal_state_counts (COMPLETED / COMPENSATING / FAILED / MANUAL_REVIEW).
- compensation_failure_rate and stuck_saga_count (sagas in non-terminal state > threshold).
- reservation_expiry_rate and manual_reconciliation_queue_depth.
- trace_id linking all steps of a saga across services and the broker.

## Security and privacy in plain words
- Saga commands are privileged cross-service operations: authenticate the orchestrator with a dedicated workload identity and authorize each step against the initiating user/tenant context.
- Payment/PII data in saga state stores must be minimized (store references, not card data) and encrypted, with audit trails for compensations and refunds.

## Real-world examples
1. Chris Richardson's canonical Order Creation saga (Order Service → Customer credit check → Inventory reservation → Payment authorization → Shipment) is the standard reference for orchestration with compensating transactions.
2. E-commerce and travel systems use short TTL inventory/ticket holds plus authorize-then-capture payment specifically to keep the compensatable window small and make sagas safe.

## Fast interview answers

### Q1. How is a Saga different from a distributed transaction (2PC)?

**Answer:** 2PC uses a coordinator and prepare/commit phases to hold locks across all databases until every participant commits, giving ACID atomicity but blocking and poor availability under partitions. A Saga commits each local transaction immediately and uses business-level compensations to undo prior steps if a later one fails. It trades isolation and automatic rollback for availability, scalability, and service autonomy — which is why it fits database-per-service.

### Q2. What do you do when a compensation itself fails?

**Answer:** I never assume compensation is reliable. Compensations must be durable, idempotent, and retried with backoff via a reliable queue; underlying reservations get TTL expiry as a backstop; and un-compensatable or repeatedly failing cases go to a reconciliation queue with alerting and an auditable manual resolution procedure. I also order steps so irreversible actions happen last.

### Q3. When do you choose choreography over orchestration?

**Answer:** Choreography works well for 2-4 simple steps with independent services and no complex branching — it keeps coupling low. Once you need visibility into 'where is this order in the workflow', conditional branching, timeouts, or multi-step compensations, orchestration with an explicit state machine is far easier to operate and debug. Most mature systems start with events and converge on an orchestrator for critical flows.

## Mistakes to avoid
- Implementing 2PC/XA across service-owned databases.
- Assuming compensation always succeeds or is a technical rollback equivalent to DB rollback.
- Performing irreversible side effects (emails, shipments, captures) before all compensatable steps succeed.

## 1-minute sign-off checklist
- [ ] Saga steps ordered with irreversible actions last and reservation TTLs defined.
- [ ] Choreography vs orchestration chosen explicitly with state machine documented.
- [ ] Every step/compensation idempotent on (saga_id, step_id).
- [ ] Durable saga state, stuck-saga detection, and reconciliation runbook.
- [ ] Concurrency controls (conditional updates/versioning) prevent oversell.
