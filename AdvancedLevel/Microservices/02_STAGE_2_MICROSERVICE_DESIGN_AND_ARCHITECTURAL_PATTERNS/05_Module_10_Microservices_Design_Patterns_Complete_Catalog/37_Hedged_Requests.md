# Hedged Requests — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Issue a duplicate request to a second replica after a short delay and use the first response, cutting tail latency at the cost of extra load.

## Plain-English explanation (read this first)
In a large system, a few requests are slow because one replica hit a bad disk or a GC pause. A hedged request sends a duplicate to another replica after a short wait (say, p95), takes whichever reply arrives first, and cancels the loser. It cuts tail latency for idempotent reads, but adds extra load — never hedge writes or hedge during system-wide overload.

## How it works — step by step
1. Use only for idempotent, read-only operations.
2. Set the hedge delay near the p95 latency of the primary call.
3. Send at most one extra request to an independent replica.
4. Cancel the losing request to reclaim work.
5. Disable hedging when replicas or the whole system are saturated.

## Picture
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

## Key concepts & terms (mini glossary)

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

## Quick comparison

| Technique | Hedged Request | Retry | Principal call |
|---|---|---|---|
| Trigger | No response within hedge delay (still in flight) | Failure/timeout | Hedge for tail latency, retry for failures |
| Extra load | Small, bounded fraction of traffic | Can spike under failure | Cap hedge budget; disable in brownout |
| Safety | Requires idempotent/version-safe ops | Requires idempotency on writes | Never hedge non-idempotent writes |
| Best for | Replicated stateless reads with GC/slow-node tails | Transient errors | Combo: hedge reads, budgeted retry on failures |

## Rules you must not break
- Only idempotent operations are hedged (or writes with a shared idempotency key).
- Hedge ratio is bounded and disabled under dependency overload.
- The losing request is cancelled; first valid response wins with version awareness.

## Numbers and limits to remember
- Google's 'The Tail at Scale' showed hedged requests can cut p99 latency dramatically (e.g. from hundreds of ms to tens of ms) with only ~5-10% extra requests when hedge delay is set near p95.
- Hedge delay example: if healthy read p95 = 40ms and p99 = 150ms, hedge at ~50ms so only the slowest ~5-10% of requests duplicate.
- Hedge budget cap: <=5-10% extra request volume; auto-disable when dependency error_rate >1% or saturation >80%.

## What breaks in production (and the fix)
- **Hedge storm during overload:** A dependency slows globally, every request passes the hedge delay, and traffic instantly doubles, deepening the outage. *Fix:* Adaptive hedge budget tied to dependency health; disable hedging when error rate/saturation/latency degrade.
- **Duplicate non-idempotent side effects:** Hedging a 'create' or 'charge' operation commits twice on two replicas. *Fix:* Restrict to idempotent reads or share an idempotency key across both attempts.
- **Inconsistent replicas:** Replica A returns stale value and wins before fresher Replica B responds. *Fix:* Compare monotonic versions/timestamps where correctness matters, or hedge only strongly consistent/linearizable reads.

## What to measure
- hedged_request_ratio (extra requests / total) and hedge_win_rate.
- p99/p99.9 latency with vs without hedging (measured via flags/A-B).
- hedge_trigger_rate by replica/zone (identifies consistently slow instances).
- cancelled_loser_requests_total and extra_load_during_degradation.

## Security and privacy in plain words
- Hedged requests duplicate calls carrying the same credentials — ensure replay/nonce checks or rate limiters do not treat the legitimate hedge as an attack or double-count quotas.
- Hedging across regions can replicate request data to another jurisdiction; respect data-residency rules when choosing hedge targets.

## Real-world examples
1. Google's 'The Tail at Scale' (Dean & Barroso) introduced hedged requests and tied-requests as core techniques for large fan-out systems where p99 of many replicas dominates user latency.
2. Distributed search (Elasticsearch/OpenSearch) and bigtable-style stores commonly use hedged queries across replica shards to mask slow nodes and GC pauses.

## Fast interview answers

### Q1. How is a hedged request different from a retry?

**Answer:** A retry happens *after* a call fails or times out, so the user already waited that duration. A hedge fires *while the first call is still in flight* after a short delay, racing two replicas and taking the first answer — reducing tail latency rather than just recovering from failure. Both consume extra capacity and require idempotency, but hedging is a latency optimization with a strict budget.

### Q2. What happens if you hedge during a dependency brownout?

**Answer:** You double the load on an already-struggling dependency and can turn a slowdown into an outage — the exact opposite of the goal. That is why hedging must be budget-capped and automatically disabled when dependency error rate, latency, or saturation crosses a threshold.

### Q3. Can you hedge write operations?

**Answer:** Only with a shared idempotency key that all replicas honor atomically, so duplicate execution yields the same single result. In practice I hedge idempotent reads (the dominant tail-latency problem) and avoid hedging writes unless the operation is explicitly idempotent and version-safe.

## Mistakes to avoid
- Hedging non-idempotent writes without idempotency keys.
- No hedge budget or health-based disable switch.
- Setting hedge delay so short that most requests duplicate under normal load.

## 1-minute sign-off checklist
- [ ] Only idempotent/version-safe operations hedged.
- [ ] Hedge delay tuned near healthy p95; loser request cancelled.
- [ ] Extra-load budget <=5-10%; auto-disable on dependency degradation.
- [ ] p99 improvement and hedge ratio measured via A/B or flags.
- [ ] Quotas/replay checks and data-residency rules account for duplicate calls.
