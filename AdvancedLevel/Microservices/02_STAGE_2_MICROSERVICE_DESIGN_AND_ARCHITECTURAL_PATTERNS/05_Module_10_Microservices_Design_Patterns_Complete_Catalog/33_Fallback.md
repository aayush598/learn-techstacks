# Fallback — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Return a safe, bounded alternative result when a dependency fails or the circuit is open, preserving core user value without masking corruption.

## Plain-English explanation (read this first)
When the main path fails, a fallback supplies a safe backup answer: a cached value, a default, or a simpler service. If recommendations are down, show popular products instead of breaking the page. The goal is to preserve user value without hiding corruption — money, identity, and security checks must never silently fall back to a wrong answer.

## How it works — step by step
1. Decide per dependency whether its failure is optional or fatal.
2. Precompute or cache the fallback so it is ready before an incident.
3. Mark fallback responses clearly in logs and, when relevant, in the UI.
4. Check that the fallback does not overload another dependency.
5. Never bypass authorization or invent financial balances.

## Picture
```plaintext
Primary call fails / breaker OPEN / deadline exceeded
  -> Fallback decision: cached value | static default | deferred queue | minimal response
  -> Attach freshness/correctness marker (e.g. stale=true, as_of=timestamp)
  -> NEVER substitute plausible data for a required invariant (price, balance, auth)
```
```mermaid
flowchart LR
  R[Request] --> P[Primary Dependency Call]
  P -->|success| OK[Authoritative Result]
  P -->|fail / timeout / OPEN| F{Fallback Policy}
  F -->|cached / default / deferred| ALT[Bounded Alternative
+ freshness marker]
  F -->|required invariant| ERR[Explicit Error
no misleading data]
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Fallback | An alternative answer when the primary fails. |
| Cached response | A previously computed result, possibly stale. |
| Default response | A fixed safe value (e.g. empty recommendations). |
| Static content | Prebuilt data that needs no live dependency. |
| Read-only mode | Allow reads, block writes during an outage. |
| Degraded response | A valid but reduced answer. |
| Fail open | Continue without the dependency (for optional features). |
| Fail closed | Reject when correctness/security depends on it. |
| Stale data | Outdated cached information; must be labeled. |
| Fallback overload | Falling back to a backup that also collapses. |

## Quick comparison

| Fallback type | Freshness | Risk | Good use | Principal call |
|---|---|---|---|---|
| Cached last-known-good | Stale (bounded by TTL) | Outdated decisions | Catalog, recommendations | Add as_of + staleness budget |
| Static/default | Generic, not personalized | Poor relevance | Feature flags, fallback UI | Safe for non-critical UI |
| Deferred durable queue | Eventually processed | User expects completion | Order intake, uploads | Show pending status honestly |
| Explicit error | N/A | User-visible failure | Payments, auth, balances | Mandatory for hard invariants |

## Rules you must not break
- Fallbacks are bounded, non-recursive, and never mask data-integrity or authorization failures.
- Stale/degraded results carry explicit freshness markers.
- Required invariants fail explicitly instead of returning plausible substitutes.

## Numbers and limits to remember
- Cache TTL example: 5-60s for fast-changing catalog data with `as_of` in response; longer only for truly stable reference data.
- Fallback latency budget: should be an order of magnitude cheaper than the primary path (in-memory or static, <1-5ms), otherwise it adds load under the exact outage it is meant to contain.
- Degraded-path coverage: load/chaos-test the fallback path itself — teams that never exercise fallbacks discover they are broken during real incidents.

## What breaks in production (and the fix)
- **Fallback masks corruption:** A failed payment service returns HTTP 200 with a cached 'paid' status for a new order, leading to fulfillment without payment. *Fix:* Classify required invariants as fail-explicit; never serve cached authoritative state for a new entity.
- **Recursive fallback:** Primary DB fails; fallback reads Redis; Redis is also down (or was the cause), turning one outage into two. *Fix:* Keep fallbacks self-contained/in-memory or on an independently healthy tier; test with chaos.
- **Silent staleness:** Response looks normal while data is 3 hours old; users and downstream services make wrong decisions. *Fix:* Include freshness metadata and UI indicators; alert on fallback_rate and cache age.

## What to measure
- fallback_invocation_rate by dependency and trigger (timeout / breaker OPEN / error).
- fallback_cache_age_p99 and stale_response_served_total.
- fallback_latency_p99 and fallback_error_rate (fallbacks must work).
- degraded_user_journey_rate and reconciliation_rate for deferred work.

## Security and privacy in plain words
- A fallback must never weaken authorization: if the authZ service is unavailable, fail closed (deny), never 'allow' by default.
- Cached fallback data must preserve tenant scoping — a cross-tenant cache key leak under fallback is a confidentiality breach.

## Real-world examples
1. Netflix's resilience design deliberately returns personalized-but-degraded recommendations (cached/popular titles) when a dependency is down, while failing explicitly on playback entitlement checks.
2. Retail checkout systems commonly degrade by hiding optional recommendations/reviews and disabling express payment rather than showing stale prices or accepting unconfirmed payments.

## Fast interview answers

### Q1. How do you decide whether a dependency should have a fallback at all?

**Answer:** I classify the data: if it is a required invariant (price, payment status, authorization, inventory commitment), fallbacks must fail explicitly rather than substitute plausible values. If it is informational or optional (recommendations, reviews, display metadata), a bounded cached/default fallback preserves user value. I also verify the fallback is genuinely cheaper and independent of the failing dependency.

### Q2. What is the danger of 'serve stale cache' as a universal fallback?

**Answer:** Stale data looks authoritative, so users and downstream services make decisions on facts that may no longer be true — especially dangerous for balances, availability, and permissions. Always include freshness metadata (`stale`, `as_of`), bound TTL to the business tolerance, and reserve cached fallbacks for non-critical reads.

### Q3. How do you test fallbacks so they actually work in an incident?

**Answer:** Exercise them deliberately: inject latency/errors or open breakers in staging and production chaos drills for critical paths, assert the fallback's latency, correctness, and freshness markers, and alert on fallback_error_rate. An untested fallback is usually broken (bad cache key, missing credentials, recursive dependency).

## Mistakes to avoid
- Catching all exceptions and returning a generic empty/default response that hides real failures.
- Serving cached authoritative state for newly created entities.
- Fallbacks that depend on the same failing infrastructure.

## 1-minute sign-off checklist
- [ ] Per-dependency fallback strategy classified by freshness/invariant criticality.
- [ ] Required invariants fail explicitly; no plausible substitute data.
- [ ] Freshness/correctness markers included in degraded responses.
- [ ] Fallback bounded, non-recursive, and chaos-tested.
- [ ] fallback_rate, cache age, and fallback_error_rate instrumented.
