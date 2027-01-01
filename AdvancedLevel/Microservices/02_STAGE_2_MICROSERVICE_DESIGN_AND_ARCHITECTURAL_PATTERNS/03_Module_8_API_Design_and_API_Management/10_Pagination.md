# Pagination

> **Pagination** · Module 8 — API Design and API Management

## The idea in plain words
Pagination splits a large result set into small, bounded pages so a client requests a slice at a time instead of downloading millions of rows in one massive, slow response.

## Why you care
Unbounded list endpoints cause timeouts, memory spikes, huge payloads, and database full scans. Pagination bounds server work, response size, and tail latency for every list API.

## The main approaches
1. **Offset/limit:** `?offset=100&limit=50` — simple, supports jumping to page N, but slow on deep pages (DB skips rows) and unstable if rows are inserted/deleted.
2. **Cursor (keyset):** `?cursor=eyJpZCI6MTIzfQ&limit=50` — uses a sort key (`WHERE id > last_id`) for stable, fast next-page reads; cannot jump to arbitrary page.
3. **Page-based:** `?page=3&size=50` — offset variant, convenient for UI page numbers.

## Picture the flow
```text
Offset:  LIMIT 50 OFFSET 100   -> simple, O(offset) cost, shifts with inserts
Cursor:  WHERE (created_at,id) < (last_ts,last_id) ORDER BY ... LIMIT 50
         -> stable + indexed, great for feeds/streams
```

## A concrete example
An activity feed uses cursor pagination on `(created_at, id)` so new events arriving while a user scrolls never cause the same item to appear twice or be skipped.

## Common mistakes
- Returning no `limit` cap (client asks for `limit=1000000`).
- Using offset pagination on a constantly-changing table (duplicates/missing rows between pages).
- Sorting by a non-unique column without a tie-breaker (unstable ordering).

## What to watch (metrics)
- List endpoint p99 latency, response size, max `limit` enforced, deep-page query cost.

## 30-second interview answer
"Pagination bounds list responses with offset/limit or cursor (keyset) pagination. Offset is simple but drifts and slows on deep pages; cursor uses an indexed sort key for stable, fast forward scrolling. I always enforce a maximum page size."
