# API design principles

> **API design principles** · Module 8 — API Design and API Management

## The idea in plain words
API design principles are the rules that make an interface predictable and durable: model the domain clearly, keep contracts stable, make errors explicit, and design for evolution rather than the current client only.

## Why you care
An API is a long-lived contract between independent teams. Small design mistakes (ambiguous names, breaking changes, inconsistent errors) create Years of coordination cost; good principles let consumers build confidently.

## Core principles
1. **Resource- and use-case-driven:** name things after domain concepts, not internal implementation.
2. **Consistent and predictable:** same naming, status codes, pagination, and error shape everywhere.
3. **Safe by default:** auth, validation, rate limits, and least privilege on every endpoint.
4. **Evolve without breaking:** additive changes, versioning strategy, deprecation windows.
5. **Observable and documented:** machine-readable spec, correlation IDs, meaningful metrics.
6. **Performance-conscious:** pagination, compression, caching, bounded payloads.

## Picture the flow
```text
Domain model -> Resource + operation contract -> consistent errors & status
   -> auth + validation + quotas -> OpenAPI docs -> versioned rollout + telemetry
```

## A concrete example
`GET /v1/orders?status=paid&limit=50` returns a consistent paginated envelope; an invalid status returns the same structured error body with a `code`, `message`, and `request_id` as every other endpoint.

## Common mistakes
- Leaking database tables or internal service names into the public API.
- Inconsistent conventions between endpoints (camelCase here, snake_case there).
- Optimizing for one client and breaking others on the next release.

## What to watch (metrics)
- Contract test pass rate, breaking-change count, 4xx error distribution, time to onboard a new consumer.

## 30-second interview answer
"Good API design treats the interface as a stable product contract: consistent resource modeling, predictable errors and status codes, security by default, documentation via OpenAPI, and additive evolution with versioning and deprecation."
