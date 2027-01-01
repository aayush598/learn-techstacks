# HTTP status codes

> **HTTP status codes** · Module 8 — API Design and API Management

## The idea in plain words
HTTP status codes are three-digit numbers that tell the client the outcome of a request: 2xx success, 3xx redirection, 4xx client error, 5xx server error. They let callers react programmatically without parsing the body.

## Why you care
Consistent status codes drive retries, caching, alerts, and SLOs. Returning 200 for errors (or 500 for bad input) breaks clients and corrupts error-rate dashboards.

## The families and common codes
- **2xx Success:** `200 OK`, `201 Created` (+ `Location`), `202 Accepted` (queued), `204 No Content`, `206 Partial Content`.
- **3xx Redirection:** `301/308` permanent, `302/307` temporary, `304 Not Modified` (cache validation).
- **4xx Client error:** `400 Bad Request`, `401 Unauthorized` (no/invalid credentials), `403 Forbidden` (no permission), `404 Not Found`, `409 Conflict`, `422 Unprocessable Entity`, `429 Too Many Requests`.
- **5xx Server error:** `500 Internal Error`, `502 Bad Gateway`, `503 Service Unavailable`, `504 Gateway Timeout`.

## Picture the flow
```text
2xx -> success / created / accepted / no-content
4xx -> fix the request (do NOT blind-retry except 408/429 with backoff)
5xx -> server-side; retry idempotent calls with jitter + budget
```

## A concrete example
An order with duplicate `Idempotency-Key` returns `409 Conflict` (or the original `201` result), invalid fields return `422`, and a rate-limited caller gets `429` with `Retry-After: 30`.

## Common mistakes
- Returning `200` with `{"error": ...}` in the body (hides failures from gateways and metrics).
- Swapping `401` (who are you?) and `403` (you may not do this).
- Retrying all 4xx or returning 5xx for validation errors.

## What to watch (metrics)
- 4xx/5xx rate by route and status, 429 volume, 503/504 spikes, 201 vs 200 creation semantics.

## 30-second interview answer
"Status codes classify outcomes so clients and infrastructure react consistently: 2xx success, 3xx redirect/cache, 4xx client mistakes (don't retry blindly), 5xx server failures (retry idempotent calls with backoff). I return `201` on create, `202` on async accept, and structured errors for 4xx/5xx."
