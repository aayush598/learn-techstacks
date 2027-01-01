# API composition

> **API composition** · Module 8 — API Design and API Management

## The idea in plain words
API composition answers a client query that spans multiple services by calling each owning service and joining their results in memory inside a composer/aggregator, instead of duplicating data.

## Why you care
With database-per-service, data is spread across owners. Composition lets you serve a combined view (e.g. order + customer + product) without building and maintaining a separate replicated read store.

## How it works, step by step
1. Client sends one request to the composer (often a BFF or gateway).
2. Composer calls the relevant services in parallel where possible (fan-out).
3. It joins results on a shared key (e.g. `customer_id`).
4. It handles partial failures with fallbacks/timeouts and returns a single response.
5. Cache or batch calls to avoid N+1 request explosions.

## Picture the flow
```text
Client -> Composer -> [Orders svc, Customers svc, Products svc] (parallel fan-out)
   -> join in memory -> single combined response
```

## A concrete example
To show an order detail page, the composer fetches `GET /orders/42`, `GET /customers/7`, and `GET /products/sku-9` in parallel and merges them into one JSON payload for the client.

## Common mistakes
- Sequential fan-out multiplying latency (call in parallel with bounded timeouts).
- N+1 calls (fetching each line item's product one by one instead of batching).
- No partial-failure handling, so one optional service breaks the whole page.

## What to watch (metrics)
- Fan-out call count, composed latency p99, partial-fallback rate, downstream error amplification.

## 30-second interview answer
"API composition fetches data from multiple owning services in parallel and joins it in a composer at read time, avoiding duplicated read stores. The key risks are fan-out latency, N+1 calls, and partial failures — handled with parallelism, batching, and fallbacks."
