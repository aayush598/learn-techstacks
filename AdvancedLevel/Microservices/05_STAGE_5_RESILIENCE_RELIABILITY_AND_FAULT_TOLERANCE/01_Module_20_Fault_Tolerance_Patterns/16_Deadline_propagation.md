# Deadline propagation

> **Deadline propagation** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
Deadline propagation passes the end-to-end time budget from the initial caller down through every service in a call chain, so each hop knows how much time is left and stops work when it's gone.

## Why you care
Without a shared deadline, each service independently starts its own timeout, so a chain of retries and slow hops can exceed the user's patience — and downstream services waste work on requests whose caller already gave up.

## How it works, step by step
1. Entry point sets an overall deadline (e.g. `deadline = now + 1000 ms` or an absolute timestamp).
2. Each hop receives the remaining time (`remaining = deadline - now`, accounting for network/clock skew via durations rather than wall-clock when clocks differ).
3. Every outbound call gets `min(its own config, remaining - margin)`.
4. If `remaining <= 0`, skip the call and fail fast / degrade.
5. Cancellation signals propagate so abandoned work stops.

## Picture the flow
```text
Gateway (deadline T+1000ms) -> A (remaining 900ms) -> B (remaining 600ms)
   if remaining <= 0 at any hop -> abort / fallback, don't start new work
```

## A concrete example
A request enters with a 1 s budget; service A spends 300 ms, so it calls B with a 650 ms timeout (leaving 50 ms margin). B sees only 650 ms and won't start a 900 ms sub-call.

## Common mistakes
- Using local per-hop timeouts with no awareness of the global budget (total blows up).
- Passing absolute timestamps across machines with unsynchronized clocks (use remaining duration).
- Not cancelling downstream work when the deadline expires.

## What to watch (metrics)
- Deadline-expired requests, wasted work after caller timeout, end-to-end latency vs budget, hop-level remaining-time distribution.

## 30-second interview answer
"Deadline propagation carries the remaining end-to-end time budget down each hop so every call is bounded by `min(local config, remaining - margin)` and work stops when time is up — preventing chain latency blowups and orphaned work."
