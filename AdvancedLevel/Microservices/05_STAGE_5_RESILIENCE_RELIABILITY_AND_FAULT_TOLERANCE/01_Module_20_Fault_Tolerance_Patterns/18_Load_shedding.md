# Load shedding

> **Load shedding** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
Load shedding deliberately rejects some incoming requests (with 429/503) when a service is overloaded, so it can keep serving the rest within its capacity instead of collapsing under unbounded queues.

## Why you care
A service that accepts more work than it can handle develops huge queues, latency blows up, and eventually everything times out — a total outage. Shedding excess load preserves throughput and low latency for admitted requests.

## Shedding signals and policies
1. **Triggers:** CPU, queue depth, concurrency, latency p95/p99, memory, or incoming rate vs capacity.
2. **Admission control:** reject immediately at the edge/before expensive work.
3. **Priority:** shed low-value traffic first (background jobs, non-paying tenants, expensive queries); protect core/critical flows.
4. **Fairness:** per-tenant/client quotas to stop one noisy consumer from taking all capacity.
5. **Response:** fast 503 with `Retry-After` and a `Retry-After`/overload signal so clients back off.

## Picture the flow
```text
Request -> admission check (queue/CPU/concurrency) -> under capacity: serve
   over capacity: shed low-priority -> fast 503 + Retry-After (protect admitted work)
```

## A concrete example
A checkout service sees p99 > 2 s and its queue exceed 200; it rejects background recommendation prefetches with 503 while continuing to accept and complete checkouts at full capacity.

## Common mistakes
- Bounded queues set too large (latency explodes before shedding kicks in).
- Shedding randomly without priority (dropping high-value requests while serving junk).
- Returning a slow error after doing expensive work instead of rejecting fast at admission.

## What to watch (metrics)
- Shedding rate by priority/tenant, admitted-request latency, throughput, saturation signals, 503 + Retry-After compliance.

## 30-second interview answer
"Load shedding rejects surplus or low-priority work fast (429/503 + Retry-After) based on queue/concurrency/latency signals, protecting capacity and latency for admitted high-value requests instead of collapsing into unbounded queues."
