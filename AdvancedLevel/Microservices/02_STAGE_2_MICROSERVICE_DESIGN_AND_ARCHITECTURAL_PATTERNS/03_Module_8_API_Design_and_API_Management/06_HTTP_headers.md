# HTTP headers

> **HTTP headers** · Module 8 — API Design and API Management

## The idea in plain words
HTTP headers are key-value metadata attached to a request or response that carry context — authentication, content type, caching, tracing, and connection behavior — separate from the body.

## Why you care
Headers are where cross-cutting concerns live: tokens, correlation IDs, cache directives, content negotiation, and forwarded client IPs. Misconfigured headers cause caching leaks, broken tracing, and security bugs.

## Common request headers
- `Authorization` / `Cookie` — credentials.
- `Accept` / `Content-Type` — representation negotiation (e.g. `application/json`).
- `If-None-Match` / `If-Modified-Since` — conditional requests for `304`.
- `Idempotency-Key` — safe retries for non-idempotent writes.
- `X-Request-ID` / `traceparent` — correlation and distributed tracing.
- `X-Forwarded-For` / `X-Forwarded-Proto` — original client IP/scheme behind proxies.

## Common response headers
- `Cache-Control`, `ETag`, `Expires` — caching policy.
- `Location` — URI of a created resource (`201`) or redirect (`3xx`).
- `Retry-After` — when to retry `429`/`503`.
- `Content-Length` / `Transfer-Encoding` — framing.

## Picture the flow
```text
Request: Authorization + Accept + Idempotency-Key + traceparent
   -> Gateway adds X-Forwarded-For, validates token
   <- Response: Content-Type + Cache-Control + ETag + X-Request-ID
```

## A concrete example
A client sends `If-None-Match: "v3"`; the server sees the ETag still matches and returns `304 Not Modified` with no body, saving bandwidth.

## Common mistakes
- Trusting client-supplied `X-Forwarded-For` without stripping/overwriting it at the edge (IP spoofing).
- Caching responses with `Authorization` headers publicly (data leaks).
- Ignoring `Cache-Control` on sensitive endpoints.

## What to watch (metrics)
- Cache hit ratio, header size (bloat), missing correlation-ID rate, `304` rate.

## 30-second interview answer
"Headers carry cross-cutting metadata — auth, content type, caching (ETag/Cache-Control), idempotency keys, tracing, and forwarded client info. I make proxies overwrite forwarded headers, set explicit cache policy, and propagate correlation IDs end to end."
