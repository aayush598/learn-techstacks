# REST constraints

> **REST constraints** · Module 8 — API Design and API Management

## The idea in plain words
REST (Representational State Transfer) is an architectural style defined by six constraints: client-server separation, statelessness, cacheability, uniform interface, layered system, and optional code-on-demand. An API that satisfies them is called RESTful.

## Why you care
These constraints are why REST scales well: stateless requests allow free horizontal scaling, cacheability reduces load, and the uniform interface decouples clients from servers so each evolves independently.

## The six constraints
1. **Client-server:** UI concerns and data/storage concerns are separated.
2. **Stateless:** every request carries all context needed (token, params); no server-side session state between requests.
3. **Cacheable:** responses declare whether they can be cached (Cache-Control, ETag).
4. **Uniform interface:** resource identification, manipulation via representations, self-descriptive messages, HATEOAS.
5. **Layered system:** proxies/gateways can sit between client and server without either knowing.
6. **Code on demand (optional):** server can extend client behavior by sending executable code (rarely used).

## Picture the flow
```text
Client --stateless request (all context)--> [Layer: Gateway/Cache] --> Server
   <-- representation + Cache-Control + links (self-descriptive) --
```

## A concrete example
`GET /orders/42` with `Authorization: Bearer <token>` needs no server session; the response includes `Cache-Control: private, max-age=60` and an `ETag`, so a proxy can cache it safely.

## Common mistakes
- Calling any JSON-over-HTTP API "REST" while keeping server sessions and verb URLs (that's HTTP RPC).
- Ignoring cache headers, losing one of REST's biggest scalability levers.
- Treating HATEOAS as mandatory in every internal API (pragmatic REST often skips it).

## What to watch (metrics)
- Session state on servers (should be zero), cache hit ratio, stateless retry success rate.

## 30-second interview answer
"REST is defined by six constraints — client-server, stateless, cacheable, uniform interface, layered system, optional code-on-demand — that make APIs scalable and loosely coupled. In practice I enforce statelessness, cache headers, and resource-based uniform verbs."
