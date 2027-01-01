# Mobile BFF

> **Mobile BFF** · Module 8 — API Design and API Management

## The idea in plain words
A Mobile BFF is a Backend for Frontend built specifically for mobile apps, optimizing for high latency, unreliable networks, small payloads, and battery life by minimizing round-trips and data size.

## Why you care
Mobile clients pay expensive radio/network RTTs and unstable connectivity. A mobile-tailored BFF returns compact, screen-shaped payloads in one call and can degrade gracefully, far better than a generic REST API designed for servers.

## Mobile-specific concerns
1. **Minimize round-trips:** aggregate an entire screen into one response.
2. **Small payloads:** trim fields, compression (gzip/br), image/URL sizing, delta/conditional responses (`304`).
3. **Resilient to loss:** idempotency keys, safe retries, offline-friendly caching headers.
4. **Version tolerance:** mobile apps upgrade slowly, so the BFF maintains backward compatibility for old app versions.
5. **Auth translation:** convert OAuth/device tokens into internal service identity.

## Picture the flow
```text
iOS/Android app (high RTT, flaky net) -> Mobile BFF (aggregate + trim + compress)
   -> internal gRPC services -> one small screen payload + cache headers
```

## A concrete example
A checkout screen that would need 6 REST calls from the phone becomes one `GET /mobile/checkout/view` call returning 3 KB of compressed, screen-ready JSON.

## Common mistakes
- Letting mobile clients call internal microservices directly (chatty, brittle, security exposure).
- Breaking old app versions with non-additive API changes.
- Returning desktop-sized payloads to bandwidth-constrained devices.

## What to watch (metrics)
- Requests per screen, payload bytes, p99 latency on slow networks, old-app-version error rate.

## 30-second interview answer
"A Mobile BFF tailors the backend for mobile constraints: one call per screen, small compressed payloads, cache/retry support for flaky links, and long backward compatibility because apps upgrade slowly."
