# Exponential backoff

> **Exponential backoff** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
Exponential backoff waits longer between each retry (e.g. 100 ms, 200 ms, 400 ms, 800 ms), giving a failing dependency progressively more time to recover instead of hammering it.

## Why you care
Fixed/immediate retries keep pressure on an overloaded service and rarely succeed. Backoff spreads retry load over time, sharply raising the chance recovery succeeds.

## How it works, step by step
1. After a transient failure, wait `base × 2^attempt` (capped at `max_delay`).
2. Add **jitter** (full or equal) so clients don't retry in lockstep.
3. Stop after `max_attempts`, when the retry budget is exhausted, or when the deadline passes.
4. Honor `Retry-After` if the server supplies it.

## Picture the flow
```text
fail -> wait ~100ms -> fail -> wait ~200ms -> fail -> wait ~400ms -> ... (capped + jitter)
```

## A concrete example
A 429 from an API returns `Retry-After: 2`; the client waits 2 s ± jitter before retrying, then doubles on subsequent 429s up to a 30 s cap.

## Common mistakes
- Exponential growth with no cap (delays blow past the user's deadline).
- Exponential backoff without jitter (synchronized clients still form spikes).
- Applying backoff to permanent errors (wastes latency for no benefit).

## What to watch (metrics)
- Retry success rate by attempt, retry latency contribution, cap-hit rate, deadline aborts.

## 30-second interview answer
"Exponential backoff doubles the wait between retries (with a cap and jitter) to give a struggling dependency time to recover and avoid synchronized spikes, stopping on max attempts, budget, or deadline — and honoring `Retry-After`."
