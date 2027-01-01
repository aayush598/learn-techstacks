# Caching

> **Caching** · Module 8 — API Design and API Management

## The idea in plain words
API caching stores responses so repeated identical requests are served from a fast store instead of recomputing them, cutting latency and backend load.

## Why you care
Read-heavy APIs can slash p99 latency and database load by orders of magnitude with correct caching. But wrong caching leaks private data or serves stale results — so cache keys and freshness rules must be explicit.

## Where caching lives
1. **Browser / client cache:** `Cache-Control: private|public, max-age=...`.
2. **CDN / edge cache:** public, cacheable GETs close to users.
3. **API gateway / reverse proxy cache:** shared HTTP caching with ETag validation.
4. **Application cache:** in-process or Redis for computed results/lookups.
5. **Database cache / materialized views:** query-level speedups.

## HTTP validation mechanics
- `Cache-Control` declares freshness and visibility (`public`, `private`, `no-store`, `max-age`, `s-maxage`).
- `ETag` + `If-None-Match` → `304 Not Modified` when unchanged.
- `Vary` tells caches which request headers affect the response (`Vary: Accept`, `Authorization`).
- **Cache key:** typically method + URL + relevant headers; never include secrets in the key.

## Picture the flow
```text
GET /products/9 -> Cache hit & fresh? -> return cached 200
   -> stale? send If-None-Match -> 304 (unchanged) or 200 + new ETag
```

## A concrete example
`GET /catalog/products/9` returns `Cache-Control: public, max-age=60` + `ETag: "v5"`; the CDN serves it for 60s, then revalidates with `If-None-Match` to avoid re-downloading unchanged bodies.

## Common mistakes
- Caching authenticated/private responses as `public` (cross-user data leak).
- Forgetting `Vary: Authorization` or `Accept`, serving one tenant's or version's response to another.
- No invalidation strategy when underlying data changes (stale reads).

## What to watch (metrics)
- Cache hit ratio, 304 rate, stale-read complaints, origin offload %, cache key cardinality.

## 30-second interview answer
"I cache with explicit `Cache-Control` (public vs private/no-store), `ETag` revalidation, and `Vary` for any header affecting the response. I never cache private data publicly, and I pair caching with a clear invalidation/TTL strategy."
