# Request hedging cancellation

> **Hedged requests** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
Cancellation stops the losing hedged (or timed-out) request on the backend so the extra copy doesn't keep consuming CPU, DB queries, or connections after the caller has already received an answer.

## Why you care
Without cancellation, hedging and retries leave orphaned work running — during a load spike this "wasted" work multiplies backend load and can cause the very outage hedging was meant to prevent.

## How it works, step by step
1. When the winner responds (or the deadline expires), trigger cancellation on the losing request.
2. Propagate cancellation via **context/request cancellation** (e.g. Go `context.Context`, gRPC cancellation, HTTP request context) down the call chain.
3. Backend handlers must check cancellation and abort expensive work early (DB query cancellation, loop checks).
4. Ensure idempotency/deduplication so a cancelled write doesn't leave partial side effects.
5. Verify cancellation actually reaches the backend — client-side cancel alone is useless if the server ignores it.

## Picture the flow
```text
Hedge B wins -> cancel A -> cancellation propagates -> backend A aborts query/work
   (no orphaned load)
```

## A concrete example
A gRPC client cancels the losing hedged call; its context propagates to the server, which cancels the in-flight SQL query via the driver, freeing the DB connection immediately.

## Common mistakes
- Cancelling only at the client while the backend keeps computing/querying (no propagation).
- Hedging non-idempotent writes where cancellation can't undo already-committed side effects.
- Ignoring cancellation signals inside long backend loops/queries.

## What to watch (metrics)
- Orphaned-in-flight request count, backend cancellation propagation rate, wasted CPU/DB work after winner, load factor.

## 30-second interview answer
"Cancellation propagates via request context down the chain so the backend aborts the losing hedged/timed-out work early; without end-to-end propagation, hedging creates orphaned load. I only hedge idempotent ops and verify the server honors cancellation."
