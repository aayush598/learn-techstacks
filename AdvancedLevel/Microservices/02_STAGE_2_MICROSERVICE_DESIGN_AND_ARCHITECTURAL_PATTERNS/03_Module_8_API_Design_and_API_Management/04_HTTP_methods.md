# HTTP methods

> **HTTP methods** · Module 8 — API Design and API Management

## The idea in plain words
HTTP methods (verbs) say *what action* to perform on a resource: GET reads, POST creates or triggers, PUT replaces, PATCH partially updates, DELETE removes, HEAD fetches headers only, OPTIONS describes allowed methods.

## Why you care
Correct verb choice gives you safety and idempotency semantics for free — which determines whether clients, caches, and gateways can retry a request automatically after a timeout.

## The main methods
| Method | Purpose | Safe | Idempotent |
| --- | --- | --- | --- |
| GET | Retrieve a representation | Yes | Yes |
| HEAD | Headers only, no body | Yes | Yes |
| POST | Create a resource or trigger a non-idempotent action | No | No (usually) |
| PUT | Replace/create at a known URI | No | Yes |
| PATCH | Partial update | No | Usually no |
| DELETE | Remove a resource | No | Yes |
| OPTIONS | Discover supported methods | Yes | Yes |

## Picture the flow
```text
GET /orders/42 -> 200 + body       (safe, cacheable, retryable)
POST /orders -> 201 + Location     (creates new resource)
PUT /orders/42 -> 200/204          (full replace, repeat = same end state)
PATCH /orders/42 -> 200            (partial update)
DELETE /orders/42 -> 204           (repeat = still gone)
```

## A concrete example
Creating an order uses `POST /orders` (server picks the ID). Updating the whole order uses `PUT /orders/42`; changing only the address uses `PATCH /orders/42`.

## Common mistakes
- Using GET to mutate state (prefetching/crawlers can trigger changes).
- Using POST for everything, losing cacheability and safe retry semantics.
- Implementing PUT as a partial update (violates its replace contract).

## What to watch (metrics)
- Method usage per route, unexpected GET-with-body or mutation-on-GET anomalies, 405 Method Not Allowed rates.

## 30-second interview answer
"HTTP methods define intent and safety: GET/HEAD/OPTIONS are safe, GET/PUT/DELETE are idempotent, POST typically is neither. Choosing the right verb lets caches and retries behave correctly; I use POST to create, PUT to replace, PATCH for partial updates."
