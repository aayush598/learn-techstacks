# Idempotent HTTP methods

> **Idempotent HTTP methods** · Module 8 — API Design and API Management

## The idea in plain words
An operation is idempotent if applying it once or ten times leaves the same final state. In HTTP, GET, HEAD, PUT, DELETE, OPTIONS, and TRACE are defined as idempotent; POST generally is not.

## Why you care
Networks time out without telling you whether the server processed the request. Idempotency is what lets a client safely retry after a timeout without creating duplicate orders, charges, or messages.

## How it works, step by step
1. Client sends a request (e.g. `PUT /orders/42` with full state, or `POST /payments` with `Idempotency-Key: abc`).
2. Server applies it and stores the result keyed by resource URI or idempotency key.
3. On timeout, client retries the same request.
4. Server recognizes the key/URI and returns the original result instead of repeating the side effect.
5. A key usually scopes to a client + operation + time window (e.g. 24 h).

## Picture the flow
```text
POST /payments + Idempotency-Key: abc -> server commits + saves (abc -> 201 result)
   timeout -> retry same key -> server returns cached 201 result, NO second charge
```

## A concrete example
A payment API rejects or deduplicates two `POST /charges` calls carrying the same `Idempotency-Key`, guaranteeing a customer is charged once even if the client retries after a dropped response.

## Common mistakes
- Assuming PUT is idempotent when your handler appends to a list or increments a counter (that violates the contract).
- Treating GET as safe when it mutates state (logging is fine, writes are not).
- Generating a new idempotency key on every retry (defeats deduplication).

## What to watch (metrics)
- Duplicate-request dedupe rate, idempotency-key store hit rate, duplicate charges/orders count.

## 30-second interview answer
"Idempotent methods (GET, PUT, DELETE, HEAD) produce the same end state no matter how many times they run, so clients can retry safely after timeouts. For non-idempotent POSTs I use a client-supplied Idempotency-Key stored with the result to deduplicate retries."
