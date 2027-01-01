# Safe methods

> **Safe methods** · Module 8 — API Design and API Management

## The idea in plain words
A safe HTTP method is one that does not modify server state — it is read-only. GET, HEAD, OPTIONS, and TRACE are safe; POST, PUT, PATCH, and DELETE are not.

## Why you care
Safe methods can be prefetched, cached, crawled, and retried freely without side effects. If a GET secretly writes data, search-engine crawlers, link previews, CDN prefetchers, or a retry can corrupt your system.

## How it works, step by step
1. Client issues GET/HEAD/OPTIONS expecting no state mutation.
2. Intermediaries (browsers, CDNs, proxies) may cache, prefetch, or repeat the request without asking.
3. Server returns a representation and must not create/update/delete resources.
4. Logging, metrics, and cache population are acceptable side effects; business state changes are not.
5. All safe methods are also idempotent, but not all idempotent methods are safe (PUT/DELETE are idempotent, not safe).

## Picture the flow
```text
SAFE:      GET, HEAD, OPTIONS, TRACE   -> read only, cache + retry + prefetch OK
IDEMPOTENT BUT NOT SAFE: PUT, DELETE   -> repeat = same state, but it does mutate
NEITHER:   POST (usually)              -> repeat may create duplicates
```

## A concrete example
`GET /orders/42?send_email=true` is an anti-pattern: a crawler or browser prefetch re-sends the email. The correct design is a separate `POST /orders/42/emails` action.

## Common mistakes
- Embedding state-changing query parameters in GET (`/activate?user=7`).
- Confusing "safe" with "idempotent" — DELETE is idempotent but definitely not safe.
- Assuming GET has no cost; it can be expensive, so cache and bound it.

## What to watch (metrics)
- Unexpected state mutations from GET (audit checks), GET cache hit ratio, GET latency.

## 30-second interview answer
"Safe methods — GET, HEAD, OPTIONS — never change server state, so caches and prefetchers can call them freely. Every safe method is idempotent, but PUT and DELETE are idempotent without being safe. I never put side effects behind GET."
