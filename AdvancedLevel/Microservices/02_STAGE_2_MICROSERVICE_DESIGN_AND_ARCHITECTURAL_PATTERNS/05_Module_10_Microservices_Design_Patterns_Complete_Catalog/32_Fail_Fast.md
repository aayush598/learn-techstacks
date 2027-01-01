# Fail Fast — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Reject a request immediately when preconditions or capacity are clearly unsatisfied, instead of doing wasted work that will inevitably fail.

## Plain-English explanation (read this first)
If a request clearly cannot succeed — bad token, quota used up, circuit open, server overloaded — reject it right away instead of burning work that will only fail later. Failing fast saves CPU, connections, and user wait time. Return a clear, classified error so the caller knows whether to retry or stop, and never fail open on security checks.

## How it works — step by step
1. Validate auth, schema, and quota at the edge before expensive work.
2. Check circuit state and concurrency caps before starting downstream calls.
3. Return structured errors (RFC 7807) tagged retryable or terminal.
4. Include Retry-After when throttling so well-behaved clients back off.
5. Keep authZ fail-closed: an unavailable policy service must not grant access.

## Picture
```plaintext
Request -> [AuthN/AuthZ?] -> [Schema valid?] -> [Deadline ok?]
        -> [Circuit OPEN?] -> [Capacity/Admission ok?] -> do work
   Any check fails -> immediate structured error (4xx/429/503), no downstream call
```
```mermaid
flowchart LR
  R[Request] --> G1{Auth / Schema}
  G1 -->|invalid| E1[4xx immediately]
  G1 --> G2{Deadline / Breaker / Capacity}
  G2 -->|unavailable| E2[429/503 + Retry-After
no downstream call]
  G2 -->|ok| W[Do Work + Call Dependencies]
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Fail fast | Reject immediately when success is impossible. |
| Admission control | Deciding whether to accept work at all. |
| Precondition check | Cheap validation before expensive execution. |
| Structured error | Machine-readable error with code and reason. |
| Retryable vs terminal | Whether repeating the call can ever help. |
| RFC 7807 | Standard Problem Details format for HTTP errors. |
| Retry-After | Header telling the client when to try again. |
| Load shedding | Rejecting work because capacity is exhausted. |
| Circuit open | Fast rejection while a dependency is unhealthy. |
| Fail closed | Deny access when a security check cannot run. |

## Quick comparison

| Gate | What it rejects | When | Principal call |
|---|---|---|---|
| Auth/Schema | Deterministic invalid input | Always | Never call downstream for invalid data |
| Deadline | Requests whose budget is already spent | Always | Propagate absolute deadline |
| Circuit Breaker | Calls to known-unhealthy dependency | Sustained failures | Fail fast instead of queuing |
| Admission Control | Excess load when saturated | Under stress | Shed lowest priority first |

## Rules you must not break
- Requests that cannot succeed are rejected before consuming scarce downstream resources.
- Errors are structured and classify retryability explicitly.
- Overload rejection is prioritized by business value, not uniformly random.

## Numbers and limits to remember
- Fail-fast rejection cost: microseconds vs tens/hundreds of milliseconds for a doomed downstream path — under 10× overload this is the difference between stability and collapse.
- Admission threshold example: reject lowest-priority class when in-flight requests exceed 80% of Little's Law capacity or p99 queue wait exceeds 50ms.
- Target: near-zero downstream calls for requests rejected by auth/schema/circuit gates (verify with tracing).

## What breaks in production (and the fix)
- **Failing fast too aggressively:** Aggressive admission checks reject healthy traffic during brief spikes, causing client retry storms that make things worse. *Fix:* Use hysteresis, minimum-window guards, jitter, and capacity headroom; coordinate with client backoff.
- **Opaque errors:** Returning generic 500 for overload causes clients to retry immediately without backoff. *Fix:* Return 429/503 with Retry-After and structured retryability so clients back off correctly.
- **Late validation:** Schema/business validation happens after several downstream calls, wasting capacity on requests that would fail. *Fix:* Move validation to the edge/gate and share schemas between gateway and service.

## What to measure
- rejection_rate and rejected_volume by gate (auth/schema/deadline/breaker/admission) and priority class.
- downstream_calls_for_rejected_requests_total (should be zero).
- work_time_on_failed_requests_p99 (detects late failure).
- client_retry_after_honor_rate and load_recovery_time.

## Security and privacy in plain words
- Failing fast on authentication/authorization before any data access is a core security control against unauthorized enumeration and resource abuse.
- Ensure error messages do not leak internal details (stack traces, schema internals, existence of other tenants' resources) while still being actionable.

## Real-world examples
1. Envoy's circuit breaking and admission control reject excess requests at the proxy before they reach overloaded upstreams; adaptive concurrency (e.g. Netflix's concurrency-limits) uses round-trip-time signals to gate admission.
2. Well-designed APIs (Stripe, Twilio) return structured, classified errors with retry guidance so fail-fast rejections do not trigger blind client retries.

## Fast interview answers

### Q1. Where in the request path should fail-fast checks live?

**Answer:** As early as possible and ordered by cost/certainty: authN/authZ and schema validation at the edge/gateway, then deadline and circuit-breaker checks at the service boundary, then admission/concurrency checks before acquiring DB/broker connections. The goal is zero downstream calls for requests that cannot succeed.

### Q2. How do you avoid fail-fast rejections causing a client retry storm?

**Answer:** Return explicit 429/503 with Retry-After and structured retryability, enforce client-side backoff with full jitter and retry budgets, and use hysteresis/minimum-window guards on the server's admission gates so brief spikes do not oscillate between accepting and rejecting.

### Q3. How should a service decide *which* requests to fail fast under overload?

**Answer:** By business priority: protect critical user journeys and contracted tiers, and shed background jobs, analytics, or low-priority tenants first. Implement this with priority classes/queues and admission thresholds rather than uniform random rejection, and make the policy explicit in the SLO.

## Mistakes to avoid
- Validating inputs after calling downstream services.
- Returning opaque 500s for overload without Retry-After or retry classification.
- Uniform random rejection that drops critical traffic alongside low-priority work.

## 1-minute sign-off checklist
- [ ] Guards ordered cheapest-first: auth, schema, deadline, breaker, admission.
- [ ] Zero downstream calls for requests rejected by early gates.
- [ ] Structured RFC 7807 errors with retryability and Retry-After.
- [ ] Priority-based shedding policy defined under overload.
- [ ] Hysteresis/jitter prevents oscillation and retry storms.
