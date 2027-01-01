# Load Shedding — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Reject or degrade low-priority work when a service is overloaded, protecting critical requests and preventing metastable collapse.

## Plain-English explanation (read this first)
When 50,000 RPS arrive but the service can only handle 10,000, accepting everything crashes it and everyone loses. Load shedding intentionally rejects low-priority work so critical work survives. Rate limiting restricts how much a client may send; shedding reacts to the server's real capacity at this moment.

## How it works — step by step
1. Classify traffic by business priority (payments > checkout > recommendations > analytics).
2. Measure real saturation: CPU, queue depth, in-flight requests, and latency.
3. Reject or defer the lowest-priority class first as saturation climbs.
4. Drop work that cannot finish before its deadline.
5. Return fast 503/429 and alert on shed rate per priority class.

## Picture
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

## Key concepts & terms (mini glossary)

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

## Quick comparison

| Policy | Uniform rejection | Priority-based shedding | Principal call |
|---|---|---|---|
| Fairness | Random/equal drop | Critical journeys protected | Priority wins for revenue/trust |
| Complexity | Simple threshold | Class tagging + reserved capacity | Justify priority with business tiers |
| Failure mode | May drop checkout while background survives | Needs correct classification | Verify tiers with tracing/tests |

## Rules you must not break
- Work is rejected before queues exceed the latency budget.
- Higher-priority traffic is protected; shedding order follows business value.
- Shed responses are explicit and guide clients to back off (Retry-After).

## Numbers and limits to remember
- Little's Law admission cap: at 2,000 RPS and a 200ms latency budget, cap in-flight work around ~400 (with headroom); reject beyond that instead of queueing.
- Oldest-queue-age trigger: shed when the oldest queued item approaches the remaining deadline (e.g. >100ms of a 200ms budget) — a direct proxy for latency SLO violation.
- Retry coupling: if clients ignore Retry-After and retry immediately, shed traffic can multiply; enforce client retry budgets and jitter.

## What breaks in production (and the fix)
- **Metastable collapse:** Service keeps accepting work during a downstream slowdown; queues grow, all requests time out, and the system never recovers even after downstream is healthy. *Fix:* Admission control on in-flight count/queue age/RTT, fast rejection, and prioritized shedding.
- **Shedding the wrong traffic:** Uniform random 503s drop checkout requests while background analytics still consumes capacity. *Fix:* Priority classes with reserved capacity for Tier 0 and periodic validation of classification.
- **Shedding without backoff:** Clients retry shed requests immediately with no jitter, re-overloading the service. *Fix:* Retry-After, structured retryability, client retry budgets, and full jitter.

## What to measure
- shed_rate and admitted_rate by priority class and trigger reason.
- oldest_queue_item_age and in_flight_count vs admission cap.
- tier0_latency_p99 and tier0_success_rate during shedding events (proof it works).
- client_retry_after_shed_rate (detects clients amplifying overload).

## Security and privacy in plain words
- Prioritized shedding prevents a single abusive or low-value tenant from degrading service for everyone — per-tenant admission caps are a fairness/security control.
- Do not allow client-controlled priority headers to self-promote; derive priority from authenticated identity/route policy.

## Real-world examples
1. Google SRE's 'load shedding' and adaptive concurrency work documents how queue-age/RTT-based admission prevents metastable overload in search and infrastructure services.
2. Netflix's concurrency-limits library uses round-trip-time gradients to reject excess requests before latency violates the SLO, paired with priority handling for critical traffic.

## Fast interview answers

### Q1. What is metastable failure and how does load shedding prevent it?

**Answer:** Metastable failure is a self-sustaining overloaded state: the service accepts more work than it can complete, queues grow, everything times out, and even after the original trigger clears the accumulated backlog/retries keep it saturated. Load shedding prevents entry into that state by rejecting excess work at admission based on in-flight/queue age/RTT so admitted requests still finish within the latency budget.

### Q2. Why not just autoscale instead of shedding?

**Answer:** Autoscaling is too slow for sudden spikes or downstream slowdowns (minutes vs milliseconds), and scaling cannot help when a shared dependency is the bottleneck. Shedding acts immediately to preserve the SLO while autoscaling catches up; they are complementary, not alternatives.

### Q3. How do you choose which requests to shed first?

**Answer:** By business priority derived from authenticated identity and route policy — shed background jobs, analytics, and low-tier/optional features first, reserving capacity for critical user journeys and contracted SLAs. Never trust client-supplied priority headers, and verify the classification against real traffic with tracing.

## Mistakes to avoid
- Unbounded queues that convert overload into universal timeouts.
- Uniform random rejection that drops critical traffic alongside batch work.
- Shedding without Retry-After or client backoff, triggering retry storms.

## 1-minute sign-off checklist
- [ ] Admission cap derived from Little's Law / latency budget; queues bounded.
- [ ] Priority classes with reserved Tier 0 capacity; priority derived from auth/policy.
- [ ] Leading signals (queue age, in-flight, RTT) with hysteresis.
- [ ] 429/503 + Retry-After and client retry budgets/jitter.
- [ ] tier0_slo_during_shedding and shed_rate instrumented and game-day tested.
