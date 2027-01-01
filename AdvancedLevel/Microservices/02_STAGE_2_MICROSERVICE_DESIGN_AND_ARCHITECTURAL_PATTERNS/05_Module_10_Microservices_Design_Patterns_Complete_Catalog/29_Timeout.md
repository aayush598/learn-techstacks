# Timeout — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Bound how long a caller waits for an operation so a slow dependency cannot hold resources indefinitely and fail the caller's deadline.

## Plain-English explanation (read this first)
A timeout means 'stop waiting after X ms'. Without one, a single hung dependency holds your threads and connections forever and takes down your healthy service. Timeouts must fit inside the caller's remaining deadline and include any retry time — increasing a timeout often just makes an outage last longer instead of fixing it.

## How it works — step by step
1. Set connection, read/write, and total request timeouts on every network call.
2. Propagate an absolute deadline from the edge down the chain.
3. Subtract local work and retry time from the budget passed downstream.
4. Do not start a downstream call if too little time remains to be useful.
5. Cancel in-flight work where supported; tune from measured p99 latency, not guesses.

## Picture
```plaintext
Edge deadline: 1000ms
  Gateway -> Service A (budget 900ms) -> Service B (budget 500ms)
  Timeout_A < remaining_deadline; Timeout_B < Timeout_A - work_time
  On timeout: abort wait, release thread/connection, classify as failure (breaker/shedding)
```
```mermaid
flowchart LR
  C[Caller
absolute deadline] -->|remaining budget| D[Dependency Call
connect timeout + request timeout]
  D -->|responds in time| OK[Result]
  D -->|exceeds timeout| TO[Abort + release resources + count as failure]
  TO --> F[Circuit Breaker / Fallback]
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Connection timeout | Max time to establish TCP/TLS. |
| Read timeout | Max time to wait for a response after connecting. |
| Total request timeout | Max wall-clock time for the whole operation. |
| Deadline | Absolute time by which work must finish. |
| Remaining budget | Deadline minus time already spent. |
| Deadline propagation | Passing remaining time to downstream hops. |
| Cancellation | Aborting downstream work once the caller is gone. |
| Tail latency | Slowest small fraction of calls (p99). |
| Thread exhaustion | All worker threads blocked on slow calls. |
| Timeout cascade | Each layer timing out and amplifying load. |

## Quick comparison

| Timeout strategy | Static per-hop constants | Deadline-budgeted | Principal call |
|---|---|---|---|
| Behavior under slow chain | Upstream waits on abandoned work | Hops fail fast as budget depletes | Deadline propagation wins |
| Tuning | Guesswork per service | Derived from p99/p99.9 + SLO | Budget from user-facing SLO backward |
| Retry interaction | Retries may blow deadline | Retries bounded by remaining time | Combine with retry budget |

## Rules you must not break
- Every network/session/queue wait has a finite timeout.
- Each hop's timeout is strictly less than its caller's remaining deadline.
- Timed-out calls release resources immediately and are counted as failures by resilience policies.

## Numbers and limits to remember
- Budget example (1s edge SLO): edge→A 900ms, A→B 500ms, A local work 100ms, leaving 300ms buffer; B's timeout must be <500ms.
- Cross-AZ RTT ~1-3ms vs cross-region ~30-200ms: include real network RTT in timeout headroom, especially for multi-region calls.
- Set timeout near callee p99.9 (e.g. 1.2-1.5× p99.9 under healthy load) rather than p50, so normal tail latency does not trigger false timeouts.

## What breaks in production (and the fix)
- **Missing timeout:** A dependency hangs; caller threads/connection pool fill; every endpoint on the caller becomes unresponsive. *Fix:* Mandate timeouts in shared HTTP/DB clients and enforce via lint/admission policy; default-deny unbounded waits.
- **Timeout too tight:** Normal p99 latency (e.g. 350ms) exceeds a 200ms timeout; healthy requests fail and retries amplify the false failures. *Fix:* Base timeouts on measured p99/p99.9, monitor timeout_rate vs callee latency distribution.
- **Timeout cascading after commit:** Write committed on server, caller timed out and retried, duplicating the operation. *Fix:* Idempotency keys + persisted request results; propagate cancellation where supported.

## What to measure
- timeout_rate by caller/dependency/method (connect vs read timeout split).
- remaining_deadline_at_exit_ms (detects hops wasting budget).
- callee_p99/p99.9 vs configured_timeout (detects mis-tuned timeouts).
- connection_pool_saturation and in_flight_requests on timed-out paths.

## Security and privacy in plain words
- Timeouts also bound resource exhaustion from slowloris-style or malicious slow responses; enforce read/write timeouts on all inbound and outbound connections.
- Do not log full request payloads on timeout errors (may contain PII or tokens); log IDs, deadline, and phase.

## Real-world examples
1. Google's SRE practices treat deadlines as a first-class API design element (Stubby/gRPC propagate deadlines) so work that cannot meet the user's budget is abandoned early.
2. Netflix's Release It!-inspired resilience libraries require a timeout on every dependency call as the prerequisite for bulkheads and circuit breakers to function.

## Fast interview answers

### Q1. How do you choose a timeout value in practice?

**Answer:** I start from the user-facing latency SLO and work backward, allocating a deadline budget across hops. For each call I measure the callee's p99/p99.9 under healthy load, add network RTT and queue headroom, and set the timeout slightly above that while ensuring it is below the caller's remaining deadline. Then I validate with load tests and alert on timeout_rate versus callee tail latency to catch drift.

### Q2. What is the difference between a timeout and a deadline?

**Answer:** A timeout is a local maximum wait for one operation; a deadline is an absolute end-to-end time by which the whole request must complete. Deadlines propagate across hops and shrink as time passes; each hop's timeout is derived from the remaining deadline. Without propagated deadlines, each hop's independent timeout can sum to far more than the client is willing to wait.

### Q3. A 'create order' call times out — did the order get created?

**Answer:** I cannot know from the timeout alone; the server may have committed before the response was lost. That is why state-changing calls carry a caller-generated idempotency key stored atomically with the created order, so a retry or status query resolves the outcome deterministically. I also avoid holding a DB transaction open across the call.

## Mistakes to avoid
- Leaving HTTP/database clients with infinite or default-long timeouts.
- Setting static timeouts larger than the upstream deadline.
- Treating a timeout as proof the operation did not execute on non-idempotent writes.

## 1-minute sign-off checklist
- [ ] All network/DB/queue waits have finite connect and request timeouts.
- [ ] Absolute deadline propagated from edge; per-hop timeout < remaining budget.
- [ ] Timeout values derived from measured p99/p99.9 + network headroom.
- [ ] Cancellation releases resources; write timeouts use idempotency keys.
- [ ] timeout_rate vs callee tail latency alert configured.
