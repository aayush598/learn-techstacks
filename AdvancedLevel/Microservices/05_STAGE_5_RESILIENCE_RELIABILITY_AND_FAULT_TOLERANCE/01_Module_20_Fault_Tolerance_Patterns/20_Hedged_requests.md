# Hedged requests

> **Hedged requests** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
A hedged request sends the same request to two (or more) replicas in parallel and takes the first response, cancelling the losers — cutting tail latency caused by a single slow replica.

## Why you care
In large fleets, a small fraction of slow/GC-paused machines dominate p99 latency. Hedging masks those stragglers without waiting to detect they are slow, dramatically improving tail latency.

## How it works, step by step
1. Send the primary request to one replica.
2. If no response arrives within a short hedge delay (e.g. p95 of normal latency), send a second copy to another replica.
3. Return the first successful result to the caller.
4. **Cancel** the still-running hedged request so it doesn't waste work.
5. Only hedge **idempotent, read-only** operations (or deduplicate side effects).

## Picture the flow
```text
t=0     -> replica A (slow / GC pause)
t=10ms  -> hedge to replica B -> responds at 15ms -> return B, cancel A
```

## A concrete example
A storage system hedges reads after 10 ms; when one server stalls for 200 ms, the hedged copy on another server answers in 12 ms, keeping p99 low.

## Common mistakes
- Hedging non-idempotent writes (duplicate orders/payments).
- Hedge delay too short (adds ~2× load on every request) or too long (doesn't beat the tail).
- Not cancelling the losing request, wasting backend capacity during load spikes.

## What to watch (metrics)
- p99/p999 latency before vs after hedging, hedge rate (% of requests hedged), extra load factor, cancellation success.

## 30-second interview answer
"Hedged requests fire a duplicate to another replica after a short delay and take the first reply, cancelling the loser — masking slow stragglers to cut p99. I hedge only idempotent reads, tune the delay near p95, and always cancel to bound extra load."
