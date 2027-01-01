# Discovery failure handling

> **Discovery failure handling** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
Discovery failure handling defines what clients do when the registry or DNS is unreachable or returns bad data — so a discovery outage does not become a total service outage.

## Why you care
The discovery system is itself a dependency on the critical path. Without a fallback, a brief registry/network blip causes every client to fail to find any backend, even though backends are healthy.

## Resilience strategies
1. **Last-known-good cache:** keep using the most recent healthy endpoint list when the registry is down.
2. **Retry with jitter/backoff:** don't hammer a recovering registry; add jitter to avoid herds.
3. **Fallback names/endpoints:** static emergency endpoint or secondary discovery zone.
4. **Circuit breaker on discovery:** stop querying a failing registry for a cool-off while using cache.
5. **Out-of-band health:** if a cached endpoint fails, try others and refresh on recovery.
6. **Fail-fast with clear errors:** when no endpoint is usable, return a diagnosable error, not an endless hang.

## Picture the flow
```text
Resolve -> registry unreachable? -> use cached last-known-good + background retry (jitter)
   -> cache stale/empty? -> fallback endpoint or fail fast with clear error
```

## A concrete example
Consul is briefly unreachable; clients keep calling cached `orders` endpoints and succeed, then receive the refreshed list once Consul recovers — zero user-visible errors.

## Common mistakes
- Treating discovery as always-available and clearing caches on any error.
- Synchronous, unbounded retries to the registry that amplify the outage.
- No jitter, causing every client to retry the registry at the same instant.

## What to watch (metrics)
- Discovery error rate, cache-serve rate during incidents, time to recover after registry outage.

## 30-second interview answer
"I handle discovery failure with last-known-good caches, a discovery circuit breaker, jittered backoff retries, and optional static fallbacks — so a registry outage degrades gracefully instead of taking down every caller."
