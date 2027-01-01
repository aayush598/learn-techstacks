# Bulk operations

> **Bulk operations** · Module 8 — API Design and API Management

## The idea in plain words
Bulk operations let a client create, update, or delete many resources in one API call (e.g. `POST /orders/bulk` with an array, or `PATCH /items` with per-ID patches) instead of issuing hundreds of single-item requests.

## Why you care
Sending 1,000 individual HTTP calls pays 1,000 RTTs and 1,000 auth/validation round-trips. Batching cuts latency, overhead, and connection pressure — but needs clear partial-failure semantics.

## How it works, step by step
1. Define a bounded batch size (e.g. max 100 or 1,000 items) and payload limit.
2. Accept an array of items, optionally with a per-item `Idempotency-Key`.
3. Process with partial success: return per-item status (`201`, `400`, `409`) in a structured response.
4. Decide atomicity: all-or-nothing transaction, or per-item independent outcomes (usually the latter for scale).
5. Document idempotency and retry rules for the whole batch.

## Picture the flow
```text
POST /items/bulk [item1, item2, item3]
   -> per-item results: [201 ok, 400 invalid sku, 201 ok] + summary counts
```

## A concrete example
An inventory sync uploads 500 SKU updates in one call; 498 succeed and 2 fail validation, and the response gives the exact failing indices so the client retries only those.

## Common mistakes
- Unbounded batch sizes causing timeouts and memory spikes.
- Returning only a single 200/500 for a mixed-success batch (client cannot tell what persisted).
- Retrying a whole bulk write without per-item idempotency, duplicating the successes.

## What to watch (metrics)
- Batch size distribution, per-item success/failure rate, batch latency, timeout rate.

## 30-second interview answer
"Bulk operations amortize RTT and auth overhead by handling many items per request. I cap batch size, return per-item status for partial success, and require per-item idempotency keys so retries don't duplicate work."
