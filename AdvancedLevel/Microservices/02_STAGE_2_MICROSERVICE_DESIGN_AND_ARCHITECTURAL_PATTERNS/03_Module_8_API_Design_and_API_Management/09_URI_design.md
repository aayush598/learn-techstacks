# URI design

> **URI design** · Module 8 — API Design and API Management

## The idea in plain words
URI design is how you name resources in an API path. Good URIs are nouns, hierarchical, lowercase, stable, and use query parameters for filtering rather than stuffing everything into the path.

## Why you care
URIs are the public face of your API and appear in logs, caches, bookmarks, and client code. Clean, consistent URIs reduce confusion and make routing, caching, and authorization simpler.

## Rules of thumb
1. Use nouns, plural collections: `/orders`, `/orders/{id}`, `/orders/{id}/items`.
2. Keep it lowercase with hyphens (`/order-items`), avoid underscores and uppercase.
3. Put filters, sorting, pagination in the query: `/orders?status=paid&sort=-created_at&limit=50`.
4. Avoid verbs in paths; use HTTP methods and sub-resources for actions.
5. Do not expose file extensions or internal IDs that leak implementation details; prefer opaque/stable IDs.
6. Keep depth shallow and consistent (rarely more than 3–4 segments).

## Picture the flow
```text
GET /v1/orders?status=paid&page=2&limit=50
POST /v1/orders
GET /v1/orders/ord_123
PATCH /v1/orders/ord_123
GET /v1/orders/ord_123/items
```

## A concrete example
Instead of `/getOrdersByStatus?status=paid`, use `GET /orders?status=paid`; instead of `/cancelOrder/123`, model `POST /orders/123/cancellations`.

## Common mistakes
- Mixed conventions (`/OrderItems` vs `/order-items`) across endpoints.
- Encoding filter criteria into path segments (`/orders/paid/last30days`), exploding route count.
- Putting sensitive data (tokens, PII) in query strings where it lands in logs and browser history.

## What to watch (metrics)
- Route count and consistency lint failures, URI length, sensitive-data-in-query audit findings.

## 30-second interview answer
"I design URIs as stable, lowercase, hierarchical nouns — collections and sub-resources — with verbs expressed by HTTP methods and filtering/sorting/pagination in query parameters. I avoid leaking internal IDs or secrets into paths and queries."
