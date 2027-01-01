# Retry — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Re-issue a failed transient request with bounded attempts and jittered backoff, only when the operation is safe to repeat.

## Plain-English explanation (read this first)
A retry repeats a failed request, useful only for temporary glitches like a brief network reset or a 503. Blind retries are dangerous: they amplify load on a struggling system and can double-charge a payment if the first call actually succeeded. Always bound attempts, use exponential backoff with jitter, respect the deadline, and attach an idempotency key to writes.

## How it works — step by step
1. Classify errors: retry transient ones (timeout, 503, connection reset); never retry 400/401/403/validation errors.
2. Cap attempts (e.g. 2-3) and enforce an overall deadline that includes retry time.
3. Use exponential backoff plus full jitter to avoid synchronized retry bursts.
4. Attach Idempotency-Key on POST/payment calls.
5. Retry at one layer only and enforce a global retry budget (≤10% of traffic).

## Picture
```plaintext
Attempt 1 -> fail (transient, 503) -> sleep ~base*2^n + full jitter -> Attempt 2
  stop if: success | non-retryable (4xx) | deadline exhausted | attempt cap | retry budget exhausted
  always: same idempotency-key for state-changing operations
```
```mermaid
flowchart LR
  R[Request] --> A[Attempt]
  A -->|transient & budget ok| J[Backoff + Full Jitter]
  J --> A
  A -->|success or non-retryable| OUT[Return]
  A -->|attempt/budget/deadline exhausted| FAIL[Fail Fast / Fallback]
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Transient error | A temporary failure likely to succeed on retry. |
| Terminal error | A permanent rejection that retrying cannot fix. |
| Exponential backoff | Wait time doubles after each failure. |
| Jitter | Randomness added to delays to desynchronize clients. |
| Full jitter | Random delay between 0 and the exponential cap. |
| Retry budget | Cap on retries as a fraction of total requests. |
| Retry amplification | Retries multiplying across call layers. |
| Idempotency-Key | Client token making a retried write execute once. |
| Attempt cap | Maximum number of tries per operation. |
| Retry-After | Server hint telling clients when to retry. |

## Quick comparison

| Policy | No jitter | Full jitter + budget | Principal call |
|---|---|---|---|
| Synchronization | Clients retry in waves, re-overloading recovery | Spread over interval | Full jitter mandatory |
| Amplification | Unbounded under failure | Capped by budget (<=10%) | Budget prevents metastable collapse |
| Latency | Can exceed caller deadline | Deadline-aware; fail fast | Never extend client deadline for retries |

## Rules you must not break
- Retries are bounded by attempts, remaining deadline, and a global retry budget.
- State-changing retries carry a stable idempotency key persisted by the callee.
- Only transient, classified failures are retried; deterministic client errors fail immediately.

## Numbers and limits to remember
- Retry amplification across a 5-hop chain with 3 retries/hop can reach 3^5 = 243x — enforce a single end-to-end retry budget instead of per-hop unbounded retries.
- Typical external call: max 2 retries (3 attempts), base 100ms, exponential + full jitter, cap 1-2s, overall deadline 1-2s.
- Target retry ratio under normal operation: <1-2% of requests; alert when retry_ratio exceeds ~10%, as it predicts an emerging overload.

## What breaks in production (and the fix)
- **Retry storm / metastable failure:** A dependency slows to 2s; every caller retries 3x, tripling load and keeping the dependency permanently saturated even after the original trigger clears. *Fix:* Global retry budget, full jitter, circuit breakers, adaptive concurrency limits, and load shedding.
- **Duplicate side effects:** Attempt 1 committed but response was lost; Attempt 2 creates a second order or payment. *Fix:* Idempotency key persisted atomically with the result; dedupe by key on the callee.
- **Deadline violation:** Retries push total latency past the client timeout; work is wasted and upstream timeouts cascade. *Fix:* Pass remaining deadline to each attempt; stop retrying when remaining time < one attempt's budget.

## What to measure
- retry_ratio (retries / requests) by caller, callee, and status code — primary overload predictor.
- retry_success_rate (fraction of retries that succeed) — low values indicate pointless amplification.
- idempotency_duplicate_hit_rate and deadline_exhausted_during_retry_total.
- combined_load_amplification_ratio measured in chaos/load tests.

## Security and privacy in plain words
- Retrying authenticated requests must not bypass rate limiting or replay nonces incorrectly; include idempotency keys in audit logs and ensure signed requests remain valid across attempts.
- Amplified retry traffic can be weaponized as a self-DoS or used to exhaust a partner's quota — enforce per-caller budgets.

## Real-world examples
1. AWS's Builders' Library and Google SRE Workbook both emphasize bounded retries with full jitter and retry budgets; Amazon famously analyzed how unlimited retries turn small failures into regional brownouts.
2. gRPC and HTTP clients (Envoy, Resilience4j) implement retry budgets and `x-envoy-retry-on` policies specifically to cap amplification across service meshes.

## Fast interview answers

### Q1. What is the difference between exponential backoff with full jitter vs equal jitter?

**Answer:** Full jitter picks a random delay uniformly from [0, cap], maximally desynchronizing clients and minimizing total retry load; equal jitter picks half the cap plus random(0, cap/2), guaranteeing a minimum wait at the cost of slightly more synchronized retries. I default to full jitter with a capped delay, adding a small minimum delay only if the dependency needs a recovery floor.

### Q2. How do you safely retry a POST that creates a payment?

**Answer:** The caller generates a unique idempotency key for the logical payment attempt and sends it on every retry; the payment service stores (key → result) atomically in the same transaction as the payment record. A duplicate key returns the original result. Retries also respect the caller deadline, a max attempt cap, and a global retry budget.

### Q3. Why is a retry budget better than just configuring max retries?

**Answer:** Max retries bounds amplification per request but not in aggregate: if every request starts failing, a max of 3 still triples total load exactly when the system is least able to handle it. A retry budget caps retries as a fraction of total requests (e.g. <=10%), so amplification shrinks automatically during widespread failures.

## Mistakes to avoid
- Immediate retries with no backoff/jitter.
- Retrying all errors including 4xx and non-idempotent writes without keys.
- Independent per-hop retry configs with no end-to-end budget or deadline propagation.

## 1-minute sign-off checklist
- [ ] Retryable error classification documented; 4xx never retried.
- [ ] Exponential backoff + full jitter, capped attempts and delay.
- [ ] Absolute deadline propagated; retries stop when budget exhausted.
- [ ] Global retry budget (<=10%) enforced end-to-end.
- [ ] Idempotency keys on all state-changing retries.
