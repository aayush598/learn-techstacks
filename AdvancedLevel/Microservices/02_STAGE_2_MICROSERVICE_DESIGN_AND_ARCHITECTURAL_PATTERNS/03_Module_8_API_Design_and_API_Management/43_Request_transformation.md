# Request transformation

> **Request transformation** · Module 8 — API Design and API Management

## The idea in plain words
Request transformation rewrites an incoming request at the gateway before forwarding it — changing headers, path, query, or body format — so backends receive the shape they expect.

## Why you care
It decouples the public API contract from internal service contracts: you can evolve internal services or migrate versions without changing what clients send, and inject trusted metadata like correlation IDs or identity headers.

## Common transformations
1. **Header injection/stripping:** add `X-Request-ID`, set trusted `X-User-ID`, remove client-supplied forgeries.
2. **Path rewrite:** `/api/v1/orders` → `/orders` for the upstream.
3. **Protocol/format translation:** JSON → Protobuf/gRPC, or REST → GraphQL.
4. **Body shaping:** rename fields, add tenant context, validate/normalize schemas.
5. **Query mapping:** translate public param names to internal ones.

## Picture the flow
```text
Client request -> Gateway: validate, strip spoofed headers, add X-Request-ID,
   rewrite /api/v1/orders -> /orders, map JSON->gRPC -> Upstream
```

## A concrete example
A gateway accepts `POST /v1/checkout` (JSON), validates the schema, injects `X-Tenant-ID` from the JWT, and translates it to a gRPC `Checkout` call to the internal service.

## Common mistakes
- Heavy business logic in transformations (gateway becomes a fragile monolith).
- Forgetting to strip client-supplied identity headers before adding trusted ones.
- Mutating request bodies without updating Content-Length/encoding.

## What to watch (metrics)
- Transformation error rate, added latency, schema validation rejection count, header-injection audit checks.

## 30-second interview answer
"Request transformation rewrites headers, paths, and payloads at the gateway to decouple public and internal contracts, inject trusted identity/tracing headers, and translate protocols. I keep it declarative and thin, always stripping spoofed headers first."
