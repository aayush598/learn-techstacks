# Resource oriented design

> **Resource oriented design** · Module 8 — API Design and API Management

## The idea in plain words
Resource-oriented design models an API as a set of addressable **resources** (nouns like orders, customers, payments) that clients manipulate with standard operations, rather than a grab-bag of action URLs.

## Why you care
Noun-based resources make an API intuitive and composable: once you know `/orders`, you can guess `/orders/{id}`, `/orders/{id}/items`, and which HTTP verbs apply. Action URLs (`/createOrder`, `/getOrder`) explode into an unmaintainable zoo.

## How it works, step by step
1. Identify the domain nouns (resources) and their relationships.
2. Give each resource a stable URI (`/orders/{orderId}`).
3. Map CRUD-ish operations to HTTP methods (GET read, POST create, PUT/PATCH update, DELETE remove).
4. Model sub-resources and collections (`/orders/{id}/refunds`).
5. Represent state and links in the body (JSON, HAL/HATEOAS when needed).

## Picture the flow
```text
/orders              GET (list)   POST (create)
/orders/{id}         GET (read)   PUT (replace)  PATCH (partial)  DELETE
/orders/{id}/items   GET (sub-resource collection)
```

## A concrete example
To cancel an order, `POST /orders/42/cancellations` creates a cancellation resource, instead of a bespoke `/cancelOrder?id=42` RPC-style endpoint.

## Common mistakes
- Using verbs in URLs (`/getOrder`, `/deleteUser`) instead of HTTP methods.
- Making resources too fine-grained (chatty N+1 calls) or too coarse-grained (god endpoints).
- Exposing internal DB schema directly as resources, locking you to that schema forever.

## What to watch (metrics)
- Resource count and consistency, average calls per user action, API surface growth rate.

## 30-second interview answer
"Resource-oriented design exposes addressable domain nouns with stable URIs and standard HTTP methods, so the API is predictable and composable. I model sub-resources for relationships and avoid verb URLs or leaking internal tables."
