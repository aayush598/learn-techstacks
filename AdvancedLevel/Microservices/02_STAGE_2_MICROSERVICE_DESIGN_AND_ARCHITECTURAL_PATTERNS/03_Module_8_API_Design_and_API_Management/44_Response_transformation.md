# Response transformation

> **Response transformation** · Module 8 — API Design and API Management

## The idea in plain words
Response transformation reshapes a backend's reply at the gateway before returning it to the client — filtering fields, renaming keys, changing format, or normalizing error envelopes.

## Why you care
It lets you present a stable public response contract while internal services change, trim sensitive/internal fields before they leak, and adapt one backend to multiple client versions (e.g. v1 vs v2 shapes).

## Common transformations
1. **Field filtering:** strip internal IDs, secrets, or debug fields (data minimization).
2. **Field rename/reshape:** map internal `user_id` → public `customer_id` for v1/v2 compatibility.
3. **Format conversion:** Protobuf/gRPC → JSON, XML → JSON, compression.
4. **Error normalization:** unify varied upstream errors into one public error contract.
5. **Header enrichment:** add `Cache-Control`, `ETag`, `X-Request-ID`.

## Picture the flow
```text
Upstream 200 {user_id, internal_cost, total}
   -> Gateway strips internal_cost, renames user_id -> customer_id, sets Cache-Control
   -> Client 200 {customer_id, total}
```

## A concrete example
An internal `orders v2` returns `amount_cents`; the gateway transforms it to `total` for `/v1/orders` clients while `/v2/orders` gets the new shape directly.

## Common mistakes
- Transforming large responses in the gateway, adding CPU/latency and memory pressure.
- Accidentally leaking internal fields by using allow-lists incorrectly.
- Rewriting bodies without fixing `Content-Length` or `Content-Encoding`.

## What to watch (metrics)
- Transformation latency/CPU, response size before vs after, leaked-field security audits.

## 30-second interview answer
"Response transformation reshapes backend replies at the gateway to keep public contracts stable, strip internal/sensitive fields, and normalize errors. I prefer allow-lists for filtering and keep transformations lightweight to avoid gateway CPU bottlenecks."
