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
```mermaid
flowchart TD
  N960b44c579["Normal"]
  Nb6c05c57b5["dependency healthy"]
  N912295cd58["requests pass"]
  N78bc907fca["Degradation detected (failure containment signal)"]
  Na6ceaa9858["protection activates"]
  N653a2acec2["isolate/fail fast/fallback"]
  N4881768cae["Recovery signal"]
  N03c35b89b1["controlled probe"]
  Nfea087517c["normal"]
  N960b44c579 --> Nb6c05c57b5
  Nb6c05c57b5 --> N912295cd58
  N912295cd58 --> N78bc907fca
  N78bc907fca --> Na6ceaa9858
  Na6ceaa9858 --> N653a2acec2
  N653a2acec2 --> N4881768cae
  N4881768cae --> N03c35b89b1
  N03c35b89b1 --> Nfea087517c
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

```mermaid
flowchart TD
  Nee42032db2["Failure detected (bad deploy causing 500s)"]
  Ndd3050b607["contain: canary rollback + stop rollout + route traffic to old version"]
  N8e4e425825["impact: 1% users for 3 minutes, not 100% users"]
  Nee42032db2 --> Ndd3050b607
  Ndd3050b607 --> N8e4e425825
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

```mermaid
flowchart TD
  Nca2ed3dad2["Payment DB slow"]
  N43f192c977["Payment Service threads block"]
  N688c10c3b3["Order Service waits on Payment"]
  N090026769b["Order Service thread pool exhausts"]
  Nbc53faa52d["API Gateway connections pile up"]
  N2624daedbe["Entire platform unresponsive"]
  Nca2ed3dad2 --> N43f192c977
  N43f192c977 --> N688c10c3b3
  N688c10c3b3 --> N090026769b
  N090026769b --> Nbc53faa52d
  Nbc53faa52d --> N2624daedbe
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

```mermaid
flowchart TD
  N03f4a47830["Closed"]
  N281668cf8a["failures cross threshold"]
  Neac6aa20db["Open (fail fast)"]
  N8baca55f9d["Half-open probe"]
  Nd3d2e61733["Close"]
  N03f4a47830 --> N281668cf8a
  N281668cf8a --> Neac6aa20db
  Neac6aa20db --> N8baca55f9d
  N8baca55f9d --> Nd3d2e61733
```

Containment effect: prevents thread exhaustion and reduces load on sick dependency.

## **2.3 Bulkheads**

Contain resource consumption per dependency.

```mermaid
flowchart TD
  N3b324241db["(Order Service)"]
  N9afee46b83["paymentPool (20 threads, 50 queue)"]
  N56ce28a684["inventoryPool (20 threads, 50 queue)"]
  Ne640eb0195["emailPool (5 threads, 10 queue)"]
  N3b324241db --> N9afee46b83
  N9afee46b83 --> N56ce28a684
  N56ce28a684 --> Ne640eb0195
```

Email provider outage fills email pool only.

## **2.4 Rate Limiting and Load Shedding**

When system is overloaded, reject excess work early.

```mermaid
flowchart TD
  N9d1e8128db["Incoming: 10,000 rps"]
  Nce8a9a977d["Capacity: 6,000 rps"]
  N29dd26623e["Action: accept 6,000, shed 4,000 with 429/503 + Retry-After"]
  N9d1e8128db --> Nce8a9a977d
  Nce8a9a977d --> N29dd26623e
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

```mermaid
flowchart TD
  N0196b63f54["Producer 5000 msg/s"]
  N75024744a6["Queue (bounded 10k)"]
  N6c278ae328["Consumer 1000 msg/s"]
  N4400b5906d["Queue fills"]
  N936bf74d7a["producer blocked/rejected"]
  Nc6a3f199a1["prevents OOM"]
  N0196b63f54 --> N75024744a6
  N75024744a6 --> N6c278ae328
  N6c278ae328 --> N4400b5906d
  N4400b5906d --> N936bf74d7a
  N936bf74d7a --> Nc6a3f199a1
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

```mermaid
flowchart TD
  N44f45d3ca6["Bad: begin"]
  N700506cb8e["call external API"]
  N951f2f7330["update many rows"]
  Naa6928de50["commit (holds locks)"]
  N598c2750eb["Good: write local state + outbox in tx"]
  Nfffca4d67e["commit"]
  Nc50cb830a9["async publish/call"]
  N44f45d3ca6 --> N700506cb8e
  N700506cb8e --> N951f2f7330
  N951f2f7330 --> Naa6928de50
  Naa6928de50 --> N598c2750eb
  N598c2750eb --> Nfffca4d67e
  Nfffca4d67e --> Nc50cb830a9
```

## **3.2 Outbox Pattern**

Prevents dual-write inconsistency (DB write succeeds, message publish fails).

```mermaid
flowchart TD
  N94efd54f2a["BEGIN TX"]
  N51979e02af["insert order"]
  N62a73a82bf["insert outbox_event"]
  N1d0ba376e2["COMMIT"]
  Nb5264b5d4f["Publisher reads outbox"]
  N0830280687["publishes"]
  Na3de4bce31["marks sent"]
  N94efd54f2a --> N51979e02af
  N51979e02af --> N62a73a82bf
  N62a73a82bf --> N1d0ba376e2
  N1d0ba376e2 --> Nb5264b5d4f
  Nb5264b5d4f --> N0830280687
  N0830280687 --> Na3de4bce31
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

```mermaid
flowchart TD
  N5cc3da5167["Consume message"]
  N3c309bd0f0["processing fails"]
  N5ded84d545["retry 1..N with backoff"]
  N5eb021845e["after N failures"]
  N3ce391dc3b["move to DLQ"]
  Nb21967a76b["alert + inspect + fix + replay"]
  N5cc3da5167 --> N3c309bd0f0
  N3c309bd0f0 --> N5ded84d545
  N5ded84d545 --> N5eb021845e
  N5eb021845e --> N3ce391dc3b
  N3ce391dc3b --> Nb21967a76b
```

DLQ contains the poison message so healthy messages continue.

## **3.5 Data Validation and Quarantine**

```mermaid
flowchart TD
  Nea8a8982cc["Ingest record"]
  N056b9962d8["validate schema/rules"]
  N9f7d0ee82b["valid"]
  N1c50362163["write to main table"]
  Nfedb2d84ca["invalid"]
  N25aad0f09f["write to quarantine table + alert"]
  Nea8a8982cc --> N056b9962d8
  N056b9962d8 --> N9f7d0ee82b
  N9f7d0ee82b --> N1c50362163
  N1c50362163 --> Nfedb2d84ca
  Nfedb2d84ca --> N25aad0f09f
```

Never let malformed data silently corrupt core state.

## **3.6 Compensating Actions**

For distributed workflows, contain partial success with compensation.

```mermaid
flowchart TD
  Nd895a4c82c["Order created OK"]
  Nad2f5f3c84["Payment charged OK"]
  N4b9cc02785["Inventory reserve FAILED"]
  Nd6eda892a4["compensate: refund payment"]
  N9dff5e97c8["compensate: mark order cancelled"]
  Nd895a4c82c --> Nad2f5f3c84
  Nad2f5f3c84 --> N4b9cc02785
  N4b9cc02785 --> Nd6eda892a4
  Nd6eda892a4 --> N9dff5e97c8
```

---

# **PART 4 — DEPLOYMENT CONTAINMENT**

## **4.1 Canary Releases**

```mermaid
flowchart TD
  Ne8b3625a1a["v1: 99% traffic (stable)"]
  Ne2c8f374a5["v2: 1% traffic (canary)"]
  N8a436b3c63["monitor errors/latency"]
  Ndcd07edad5["if healthy: 5%"]
  Nae0ce64fc4["25%"]
  N2496af30b6["50%"]
  N30bd7ce7de["100%"]
  Nd02a4e8087["if unhealthy: rollback to v1"]
  Ne8b3625a1a --> Ne2c8f374a5
  Ne2c8f374a5 --> N8a436b3c63
  N8a436b3c63 --> Ndcd07edad5
  Ndcd07edad5 --> Nae0ce64fc4
  Nae0ce64fc4 --> N2496af30b6
  N2496af30b6 --> N30bd7ce7de
  N30bd7ce7de --> Nd02a4e8087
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

```mermaid
flowchart TD
  N828ac27933["1. Expand: add new column (nullable/default), deploy code that writes..."]
  N3419adbf3f["2. Migrate: backfill old rows"]
  N6824d64462["3. Contract: remove old column after all readers/writers updated"]
  N828ac27933 --> N3419adbf3f
  N3419adbf3f --> N6824d64462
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
