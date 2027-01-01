# Header versioning

> **Header versioning** · Module 8 — API Design and API Management

## The idea in plain words
Header versioning keeps the URI stable and selects the contract version via a request header — commonly `Accept: application/vnd.shop.v2+json` or a custom `API-Version: 2` header.

## Why you care
It follows REST's principle that a resource's URI is stable while representations vary via content negotiation. It is favored by some mature APIs (e.g. GitHub's `Accept` media types) but is less visible and harder to test in a browser.

## How it works, step by step
1. Client specifies the desired version in `Accept` (media type) or a custom header.
2. Server content-negotiates and picks the matching serializer/handler.
3. If no version is given, a default (usually oldest or latest) applies — document it clearly.
4. Unsupported version returns `406 Not Acceptable` or `400`.
5. `Vary: Accept` is set so caches key on the version.

## Picture the flow
```text
GET /orders  Accept: application/vnd.shop.v1+json -> v1 representation
GET /orders  Accept: application/vnd.shop.v2+json -> v2 representation
   (same URI; caches must Vary on Accept)
```

## A concrete example
GitHub uses `Accept: application/vnd.github+json` style media types so all resources keep clean URIs while representation versions evolve.

## Common mistakes
- Forgetting `Vary: Accept`, so a CDN caches v1 and serves it to v2 clients.
- Making the version invisible in logs, complicating debugging and traffic analysis.
- Not defining a clear default when the header is absent.

## What to watch (metrics)
- Traffic by version header, cache-miss/vary correctness, 406/400 rate on unknown versions.

## 30-second interview answer
"Header versioning selects the API contract via `Accept` media types or a custom header while keeping URIs stable and RESTful. It requires `Vary: Accept` for correct caching and a clear default, but is harder to discover and debug than URI versioning."
