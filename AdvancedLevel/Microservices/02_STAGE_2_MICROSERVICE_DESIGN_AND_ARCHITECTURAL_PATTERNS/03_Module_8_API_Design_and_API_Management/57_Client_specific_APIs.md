# Client specific APIs

> **Client specific APIs** · Module 8 — API Design and API Management

## The idea in plain words
Client-specific APIs are tailored interfaces built for a particular consumer's needs — a natural outcome of the BFF pattern where each client gets exactly the data shape and granularity it requires.

## Why you care
Different clients (web, iOS, partner, internal batch) have wildly different needs for payload size, granularity, latency, and auth. Tailoring APIs avoids both over-fetching and complex client-side assembly, at the cost of maintaining multiple surfaces.

## How it works, step by step
1. Group clients by genuinely different needs (not one API per customer).
2. Give each group a tailored contract (often via a BFF or dedicated facade).
3. Share the underlying domain services so business logic is not duplicated.
4. Version and deprecate each surface according to that client's upgrade cadence.
5. Keep a thin adapter layer; push common rules down into shared services.

## Picture the flow
```text
Web BFF      -> rich SSR payload
Mobile BFF   -> compact screen payload      -> shared domain services
Partner API  -> stable documented REST
```

## A concrete example
The same internal order service is exposed as a compact mobile BFF endpoint, a rich web endpoint, and a strict REST partner API with API-key quotas — all reusing one core.

## Common mistakes
- Creating a bespoke API for every single customer (unmaintainable sprawl).
- Duplicating business rules across tailored APIs (drift and bugs).
- Letting a client-specific API become a backdoor to internal data.

## What to watch (metrics)
- Number of client surfaces, shared-core reuse %, duplicated-logic findings, deprecation load.

## 30-second interview answer
"Client-specific APIs tailor granularity and payloads to distinct client types via thin BFFs/facades over shared domain services. I group by genuinely different needs to limit sprawl and keep business logic in the core, not the adapters."
