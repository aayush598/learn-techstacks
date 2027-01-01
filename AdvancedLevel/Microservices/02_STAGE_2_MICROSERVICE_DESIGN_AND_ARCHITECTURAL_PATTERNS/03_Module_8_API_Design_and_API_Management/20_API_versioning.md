# API versioning

> **API versioning** · Module 8 — API Design and API Management

## The idea in plain words
API versioning gives an API multiple coexisting contracts (`/v1`, `/v2` or `Accept-Version`) so you can evolve an interface without breaking existing consumers overnight.

## Why you care
Public APIs have clients you don't control; internal APIs have many teams on different release cycles. Versioning plus a deprecation window lets you migrate consumers gradually instead of coordinating a big-bang cutover.

## Versioning strategies
1. **URI versioning:** `/v1/orders` — most visible and easy to route/cache, but changes resource identity.
2. **Header / media-type versioning:** `Accept: application/vnd.shop.v2+json` — keeps URIs stable, less discoverable.
3. **Query param:** `?version=2` — simple but often discouraged for cache/URI cleanliness.
4. **Additive-first (no version):** prefer backward-compatible additive changes (new optional fields, new endpoints) and reserve version bumps for true breaking changes.

## Picture the flow
```text
Client A -> /v1/orders (old contract)   -> v1 service handler
Client B -> /v2/orders (new contract)   -> v2 service handler
   both supported until v1 deprecation sunset date
```

## A concrete example
You rename `user_id` → `customer_id` (breaking) so you ship `/v2/orders` while `/v1/orders` stays live for 12 months with a `Sunset` and `Deprecation` header guiding migration.

## Common mistakes
- Versioning every minor change, creating version sprawl and duplicated code.
- Never retiring old versions (permanent maintenance burden).
- Making "breaking" changes inside a version (renaming/removing fields, changing types).

## What to watch (metrics)
- Traffic share per version, number of active versions, deprecation migration progress, breaking-change incidents.

## 30-second interview answer
"I prefer additive, backward-compatible changes first and only bump the version for breaking changes, using URI versioning (`/v1`) for clarity with a documented deprecation/sunset window. I track traffic per version and retire old ones once migrated."
