# Sorting

> **Sorting** · Module 8 — API Design and API Management

## The idea in plain words
Sorting controls the order of a returned collection via a query parameter, e.g. `?sort=-created_at,price` (descending created_at, then ascending price). Stable sorting pairs naturally with pagination.

## Why you care
Clients need meaningful order (newest first, cheapest first), and consistent ordering is required for cursor pagination to work. Sorting on unindexed fields, however, is a classic source of slow queries.

## How it works, step by step
1. Allow-list sortable fields and a direction convention (`-field` descending, `field` ascending).
2. Always append a unique tie-breaker (e.g. `id`) so equal sort keys have deterministic order.
3. Map sort fields to DB indexes; avoid sorts that require in-memory filesorts on large tables.
4. Combine with pagination so you sort + limit rather than sorting all rows in the app.
5. Reject invalid sort keys with `400`.

## Picture the flow
```text
GET /orders?sort=-created_at,id&limit=50
   -> ORDER BY created_at DESC, id ASC LIMIT 50  (index-backed + stable tie-breaker)
```

## A concrete example
A product API sorts with `?sort=-rating,price,id`; the tie-breaker `id` guarantees page 2 continues exactly where page 1 ended.

## Common mistakes
- Sorting without a unique tie-breaker, causing duplicates/skips across cursor pages.
- Allowing arbitrary sort fields that trigger full-table sorts.
- Sorting in application memory after fetching unbounded rows.

## What to watch (metrics)
- Sort query latency, filesort/temp-table counts, invalid sort-key 400s.

## 30-second interview answer
"I allow-list sortable fields, use `-field` for descending, always add a unique tie-breaker for stable pagination, and ensure a matching DB index. Arbitrary client-chosen sort keys are rejected to prevent expensive full sorts."
