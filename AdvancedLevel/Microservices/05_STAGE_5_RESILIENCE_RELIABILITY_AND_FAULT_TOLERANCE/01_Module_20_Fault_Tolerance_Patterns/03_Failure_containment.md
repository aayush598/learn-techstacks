# Failure containment

> **Failure containment** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
Failure containment is a fault-tolerance mechanism that limits blast radius and prevents a local failure from cascading into a system-wide outage. At senior level it is a control boundary with explicit triggers, fallbacks, and observability.

## Why you care (senior lens)
Partial failure is normal in distributed systems. Failure containment protects critical paths by isolating unhealthy dependencies, failing fast when needed, and preserving core user journeys under stress.

## How it works, step by step
1. Define the dependency boundary and failure modes relevant to failure containment.
2. Instrument signals: errors, timeouts, latency, saturation, rejected work.
3. Set failure containment thresholds/budgets (window, error %, minimum calls, cooldown, concurrency).
4. Enforce behavior on trigger: fail fast, fallback, isolate, or shed load.
5. Recover safely with probes/half-open or gradual traffic restore.
6. Run fault-injection drills and tune from real metrics.

## Picture the flow
```text
Normal -> dependency healthy -> requests pass
Degradation detected (failure containment signal) -> protection activates
  isolate/fail fast/fallback
Recovery signal -> controlled probe -> normal
```

## A concrete example
Payments dependency becomes slow. Failure containment activates on timeout/error threshold, protecting checkout thread pools and returning a controlled degraded response. When probes succeed, traffic is gradually restored.

## Design decisions and trade-offs
- Protection vs false positives in failure containment: tighter triggers protect faster but may trip on noise.
- Availability vs correctness: fallbacks keep UX alive but may be partial/stale.
- Operational simplicity vs tuning power for failure containment: defaults are easy but production needs workload-specific tuning.

## Common mistakes (and how to avoid them)
- No timeout budget around failure containment, so resources still hang.
- Thresholds not tuned to traffic volume causing flapping.
- Missing fallback/degraded behavior.
- No drill/fault-injection validation.
- No alert when protection activates.

## Production checklist
- Define trigger metrics and thresholds.
- Pair with timeout budget, bounded retries, and backpressure.
- Provide fallback/degraded behavior for critical path.
- Add dashboards/alerts for pattern activation.
- Fault-inject and run game-day drills.

## What to watch (metrics)
- Activation count/state/time spent protected.
- Protected dependency latency/error/timeout rates.
- Caller saturation (threads/queue/connections) before vs after.
- Critical journey success rate during degradation.

## Senior-level interview answer
"For failure containment, I define exact trigger signals, blast radius, and fallback behavior. Senior engineers validate with game days, tune thresholds using real traffic, and ensure activation is visible in dashboards and runbooks."

## Quick self-check
- What failure mode does this pattern stop?
- What signal triggers it and what is the fallback?
- How do we avoid flapping/over-triggering?
- Did we test it under real failure?

## Deep reference (preserved master notes)

# **FAILURE CONTAINMENT — COMPLETE MASTER NOTES**

Senior Engineer → Staff Engineer → Principal Engineer
Microservices Architecture

**Scope:** Containment strategies, blast-radius reduction, compartmentalization, dependency boundaries, backpressure, queue isolation, traffic shaping, kill switches, feature flags, data corruption containment, and operational containment during incidents.

---

# **PART 1 — FUNDAMENTALS**

## **1.1 What Is Failure Containment?**

Failure containment is the set of design and operational controls that prevent a detected failure from spreading into healthy parts of the system.

Isolation is a structural boundary (built ahead of time). Containment includes structural boundaries plus runtime actions: stop traffic, shed load, disable a feature, drain a node, quarantine bad data.

```text
Failure detected (bad deploy causing 500s)
  -> contain: canary rollback + stop rollout + route traffic to old version
  -> impact: 1% users for 3 minutes, not 100% users
```

## **1.2 Containment Goals**

| Goal | Meaning |
|---|---|
| Limit blast radius | Fewer users/services affected |
| Protect critical path | Checkout > recommendations |
| Preserve data integrity | No corrupt writes propagate |
| Buy recovery time | Keep system stable while fixing root cause |
| Enable safe fallback | Degrade predictably |

## **1.3 The Cascading Failure Problem**

```text
Payment DB slow
  -> Payment Service threads block
  -> Order Service waits on Payment
  -> Order Service thread pool exhausts
  -> API Gateway connections pile up
  -> Entire platform unresponsive
```

Containment breaks this chain at the first link.

## **1.4 Containment Layers**

| Layer | Mechanism |
|---|---|
| Code | timeouts, exception handling, fallbacks |
| Service | circuit breakers, bulkheads, rate limits |
| Data | transactions, outbox, validation, quarantine |
| Infrastructure | AZ separation, node pools, cells |
| Deployment | canary, blue/green, feature flags |
| Operations | incident command, kill switch, traffic drain |

---

# **PART 2 — RUNTIME CONTAINMENT MECHANISMS**

## **2.1 Timeouts**

A timeout is the first containment boundary. It caps how long a failure can consume caller resources.

```java
HttpClient client = HttpClient.newBuilder()
    .connectTimeout(Duration.ofMillis(200))
    .build();

HttpRequest req = HttpRequest.newBuilder(uri)
    .timeout(Duration.ofMillis(800))
    .build();
```

Rule: every remote call gets an explicit timeout. No defaults trusted blindly.

## **2.2 Circuit Breakers**

When failures exceed threshold, stop calling the dependency.

```text
Closed -> failures cross threshold -> Open (fail fast) -> Half-open probe -> Close
```

Containment effect: prevents thread exhaustion and reduces load on sick dependency.

## **2.3 Bulkheads**

Contain resource consumption per dependency.

```text
[Order Service]
  paymentPool (20 threads, 50 queue)
  inventoryPool (20 threads, 50 queue)
  emailPool (5 threads, 10 queue)
```

Email provider outage fills email pool only.

## **2.4 Rate Limiting and Load Shedding**

When system is overloaded, reject excess work early.

```text
Incoming: 10,000 rps
Capacity: 6,000 rps
Action: accept 6,000, shed 4,000 with 429/503 + Retry-After
```

Shedding 40% is better than collapsing 100%.

### **Where to limit**

| Location | Protects |
|---|---|
| API gateway | whole platform |
| Per service | service resources |
| Per tenant/user | fairness / noisy neighbor |
| Per endpoint | expensive operations |
| Per dependency client | downstream overload |

## **2.5 Backpressure**

Backpressure signals producers to slow down.

Mechanisms:
- bounded queues (reject when full)
- TCP flow control
- Reactive Streams `request(n)`
- Kafka consumer lag-based pacing
- HTTP 429 / 503

```text
Producer 5000 msg/s -> Queue (bounded 10k) -> Consumer 1000 msg/s
Queue fills -> producer blocked/rejected -> prevents OOM
```

## **2.6 Feature Flags / Kill Switches**

Disable non-critical features instantly.

```java
if (featureFlags.isEnabled("recommendations")) {
    return recommendationService.get(userId);
}
return Collections.emptyList(); // contained fallback
```

Use cases:
- disable expensive query
- turn off broken integration
- stop new writes during incident
- isolate experimental feature

## **2.7 Traffic Shaping / Drain / Quarantine**

| Action | When |
|---|---|
| Drain node | bad instance, deploy, hardware issue |
| Shift traffic | AZ/region degradation |
| Quarantine pod | suspicious behavior/security |
| Shadow disable | bad async consumer |
| Pause consumer | downstream DB overloaded |

Kubernetes: remove pod from endpoints via readiness probe failure; or `kubectl cordon/drain`.

---

# **PART 3 — DATA CONTAINMENT**

## **3.1 Transaction Boundaries**

Keep transactions small and local. A long transaction holds locks and spreads contention.

```text
Bad:  begin -> call external API -> update many rows -> commit (holds locks)
Good: write local state + outbox in tx -> commit -> async publish/call
```

## **3.2 Outbox Pattern**

Prevents dual-write inconsistency (DB write succeeds, message publish fails).

```text
BEGIN TX
  insert order
  insert outbox_event
COMMIT
Publisher reads outbox -> publishes -> marks sent
```

Containment: failure between DB and broker does not lose event.

## **3.3 Idempotent Consumers**

Contain duplicate delivery.

```java
if (processedEventRepository.exists(eventId)) return; // already handled
process(event);
processedEventRepository.save(eventId);
```

## **3.4 Poison Message Handling**

A bad message can block a queue/consumer forever.

```text
Consume message -> processing fails
  retry 1..N with backoff
  after N failures -> move to DLQ
  alert + inspect + fix + replay
```

DLQ contains the poison message so healthy messages continue.

## **3.5 Data Validation and Quarantine**

```text
Ingest record -> validate schema/rules
  valid -> write to main table
  invalid -> write to quarantine table + alert
```

Never let malformed data silently corrupt core state.

## **3.6 Compensating Actions**

For distributed workflows, contain partial success with compensation.

```text
Order created OK
Payment charged OK
Inventory reserve FAILED
  -> compensate: refund payment
  -> compensate: mark order cancelled
```

---

# **PART 4 — DEPLOYMENT CONTAINMENT**

## **4.1 Canary Releases**

```text
v1: 99% traffic (stable)
v2: 1% traffic  (canary) -> monitor errors/latency
if healthy: 5% -> 25% -> 50% -> 100%
if unhealthy: rollback to v1
```

Contains bad code to small user subset.

## **4.2 Blast-Radius-Aware Rollout**

Roll out by:
- region (one region first)
- AZ
- tenant/cell
- user cohort (internal -> beta -> all)
- instance percentage

## **4.3 Schema Change Containment**

Use expand/contract:

```text
1. Expand: add new column (nullable/default), deploy code that writes both
2. Migrate: backfill old rows
3. Contract: remove old column after all readers/writers updated
```

Never deploy destructive schema change and dependent code in one irreversible step.

---

# **PART 5 — OPERATIONAL CONTAINMENT**

## **5.1 Incident Containment Playbook**

1. **Detect** - alert, SLO burn, customer report.
2. **Assess blast radius** - which users/services/regions.
3. **Contain** - rollback, disable flag, shed load, drain, pause consumer.
4. **Communicate** - incident channel, status page.
5. **Eradicate** - fix root cause.
6. **Recover** - restore traffic gradually.
7. **Learn** - postmortem, action items.

Containment comes before perfect diagnosis.

## **5.2 Common Containment Actions**

| Symptom | Containment action |
|---|---|
| Bad deploy | rollback/canary abort |
| Dependency overload | open circuit, enable fallback, reduce retries |
| Traffic spike | rate limit, load shed, autoscale |
| Poison queue message | DLQ, pause consumer |
| Bad node | drain/cordon/replace |
| Data corruption risk | stop writes, enable read-only mode |
| Runaway feature | kill switch/feature flag off |

## **5.3 Observability for Containment**

Track:
- error rate by version/region/tenant/endpoint
- saturation (CPU, memory, threads, connections, queue)
- circuit state changes
- fallback/ DLQ rates
- canary vs baseline metrics

Alert on symptoms that indicate spreading failure.

## **5.4 Anti-Patterns**

- global retry amplification during outage
- fallback that uses same failing dependency
- no kill switch for risky features
- unbounded queues
- shared DB with no workload isolation
- big-bang deploy to 100%
- manual-only containment with no automation

## **5.5 Interview Angle**

"Failure containment means stopping a fault from becoming a cascading outage. I combine structural controls (bulkheads, cells, per-service DBs) with runtime controls (timeouts, circuit breakers, load shedding, DLQs, feature flags). During incidents I prioritize containment before root-cause perfection: rollback or isolate first, then diagnose. The key metric is blast radius — how many users and services were affected and for how long."
