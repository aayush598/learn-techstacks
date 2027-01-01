# Fallback strategies

> **Fallback strategies** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
A fallback is the safe alternative response used when a primary dependency fails or times out — keeping the caller functional instead of returning an error.

## Why you care
Fallbacks are what make graceful degradation real. The right fallback preserves core value and is bounded, observable, and never worse than failing cleanly.

## Common fallback types
1. **Cached / stale value:** last-known-good data with a staleness cap.
2. **Static default:** a safe constant (empty list, default price tier, fallback message).
3. **Simplified computation:** local/in-memory logic instead of a remote call.
4. **Skip optional work:** omit a non-essential section of a response.
5. **Alternate provider:** fail over to a second vendor/region.
6. **Fail fast with a clear error:** when no safe fallback exists, return a retryable error promptly.

## Rules
- Make fallbacks **idempotent/side-effect-free** (don't silently accept a payment or place an order).
- Bound staleness and mark degraded responses.
- Emit a **fallback metric/alert** so a hidden outage doesn't go unnoticed.
- Test fallbacks explicitly — a broken fallback is worse than none.

## Picture the flow
```text
Primary call fails/times out -> fallback chosen by policy -> degraded response
   (+ fallback metric/alert + staleness bound; never hide core failure)
```

## A concrete example
Inventory service is unreachable; checkout falls back to a cached "in stock" flag with a 5-minute staleness bound and flags the order for async verification, rather than blocking all purchases.

## Common mistakes
- Fallback that fabricates data or hides a serious failure (e.g. returning "success" for a failed payment).
- Unbounded stale cache with no expiry.
- Never testing the fallback path, so it crashes when finally needed.

## What to watch (metrics)
- Fallback rate, staleness of fallback data, user-facing impact during fallback, alert firing on elevated fallback.

## 30-second interview answer
"I choose side-effect-free, bounded fallbacks — cached/stale values, safe defaults, skip optional work, or alternate providers — always with a staleness limit and a fallback metric/alert, and never on core irreversible operations."
