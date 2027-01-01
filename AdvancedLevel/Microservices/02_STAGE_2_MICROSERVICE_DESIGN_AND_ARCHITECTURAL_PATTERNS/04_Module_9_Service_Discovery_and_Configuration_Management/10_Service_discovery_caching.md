# Service discovery caching

> **Service discovery caching** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
Service discovery caching keeps a local copy of the endpoint list so clients don't query the registry on every request — improving latency and protecting the registry from overload.

## Why you care
The registry is on the critical path; if every request queries it, latency rises and a registry hiccup becomes a total outage. Local caching gives fast lookups and lets clients survive brief registry unavailability with last-known-good endpoints.

## How it works, step by step
1. Client fetches the endpoint list for a service and stores it locally with an expiry/version.
2. Subsequent requests use the cached list (zero registry RTT).
3. Cache refreshes via TTL expiry, background polling, or push/watch updates.
4. On a failed connection, the client may proactively invalidate/refresh that endpoint.
5. If the registry is down, serve last-known-good entries (stale-while-revalidate) rather than failing everything.

## Picture the flow
```text
Client -> local cache hit -> endpoint (no registry call)
   TTL/watch refresh -> update cache; registry down? keep last-known-good
```

## A concrete example
A gRPC client uses DNS/EDS caching with a 30 s refresh; if the discovery control plane briefly restarts, calls continue using cached endpoints without errors.

## Common mistakes
- Caching too long (traffic keeps hitting dead/terminated instances) or never (registry overload).
- Clearing the entire cache on a registry outage, turning a transient failure into a total one.
- No jitter on refresh timers, causing synchronized thundering herds against the registry.

## What to watch (metrics)
- Cache hit ratio, cache age/staleness, stale-endpoint error rate, registry query rate.

## 30-second interview answer
"I cache endpoint lists locally with TTL/watch refresh and jitter, proactively refreshing on connection failure, and keep last-known-good entries during registry outages. The balance is freshness (short TTL/push) against registry load and resilience."
