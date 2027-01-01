# Timeout management

> **Timeout management** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
A timeout caps how long a caller will wait for an operation before giving up, releasing resources and preventing one slow call from blocking everything behind it.

## Why you care
Without timeouts, a hung dependency holds threads/connections indefinitely, exhausting the caller and cascading failure. Timeouts are the most fundamental resilience control.

## How to set timeouts well
1. **Base on the SLO/latency budget:** connect timeout (short, e.g. 100–500 ms) and read/request timeout tuned to the caller's deadline.
2. **Propagate deadlines** downstream so total work fits the end-to-end budget.
3. **Keep timeouts shorter than upstream timeouts** (child < parent) to avoid useless work.
4. **Include retries in the budget:** `deadline / attempts` or an overall deadline.
5. **Tune with real p99/p999 data**, not guesses; adjust as dependencies change.
6. **Cancel work on timeout** (abort the HTTP request/context) so the backend isn't left doing orphaned work.

## Picture the flow
```text
Caller deadline 1000ms -> connect 200ms -> read 600ms -> leave margin for retry/fallback
   (child timeouts < parent deadline; cancel on expiry)
```

## A concrete example
An API gateway has a 2 s deadline, calls service A with 1.2 s timeout and service B with 800 ms timeout in parallel, leaving margin to assemble a degraded response before 2 s.

## Common mistakes
- No timeout at all (infinite hang → thread exhaustion).
- Timeouts too long (users give up, resources held) or too short (false failures on normal p99 tail).
- Retries that ignore the overall deadline, extending total latency beyond what the caller accepts.

## What to watch (metrics)
- Timeout rate per dependency, latency p99/p999 vs timeout setting, cancelled-work rate, deadline-exceeded count.

## 30-second interview answer
"I set connect and request timeouts from the SLO/deadline budget, keep child timeouts shorter than parent deadlines, include retries in the budget, and cancel work on expiry — tuned to real tail latency to avoid both hangs and false timeouts."
