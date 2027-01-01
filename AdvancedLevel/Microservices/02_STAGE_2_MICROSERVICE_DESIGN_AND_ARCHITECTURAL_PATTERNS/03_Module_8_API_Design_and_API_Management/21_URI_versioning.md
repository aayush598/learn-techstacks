# URI versioning

> **URI versioning** · Module 8 — API Design and API Management

## The idea in plain words
URI versioning puts the API version in the path — `/v1/orders` vs `/v2/orders` — so different contract versions are literally different resources.

## Why you care
It is the most explicit, discoverable, and easy-to-route versioning style: gateways route on path prefix, caches key on URL, and developers can see the version in a browser or log line. The cost is that a version change alters the URI.

## How it works, step by step
1. Include a major version segment right after the base path: `/api/v1/orders`.
2. Route `/api/v1/*` and `/api/v2/*` to version-specific handlers or adapters.
3. Share underlying domain logic; keep thin version translation layers to avoid duplicating the whole service.
4. Add `Deprecation` and `Sunset` headers to old versions and document the migration.
5. Retire the old prefix after traffic drains.

## Picture the flow
```text
/api/v1/orders -> v1 adapter -> core domain logic
/api/v2/orders -> v2 adapter -> core domain logic
                (thin adapters, shared core, sunset v1 when migrated)
```

## A concrete example
`/api/v1/orders` returns `{"user_id": 7}` while `/api/v2/orders` returns `{"customer_id": 7}`; both call the same order service with a small response-mapping adapter.

## Common mistakes
- Copy-pasting the entire service per version (huge maintenance cost).
- Bumping the major version for additive, non-breaking changes.
- Leaving `/v1` forever with no sunset policy.

## What to watch (metrics)
- Request share by URI version, code duplication between versions, sunset-date compliance.

## 30-second interview answer
"URI versioning (`/v1/orders`) is explicit, cacheable, and trivial for gateways to route, at the cost of changing resource URIs. I keep thin version adapters over a shared domain core and publish a sunset date for old versions."
