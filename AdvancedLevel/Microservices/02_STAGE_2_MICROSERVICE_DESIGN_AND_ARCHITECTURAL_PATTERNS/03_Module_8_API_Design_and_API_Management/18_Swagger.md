# Swagger

> **Swagger** · Module 8 — API Design and API Management

## The idea in plain words
Swagger is the toolset built around the OpenAPI specification — most famously Swagger UI (interactive API docs where you can try endpoints) and Swagger Editor (author/validate specs). "Swagger" is often used loosely to mean an OpenAPI spec.

## Why you care
Swagger UI gives developers an instant, interactive sandbox to explore and test an API, dramatically lowering the cost of adoption. Knowing its relationship to OpenAPI avoids terminology confusion in reviews.

## How it works, step by step
1. A service publishes an OpenAPI spec (static file or generated at `/openapi.json` / `/v3/api-docs`).
2. Swagger UI loads the spec and renders endpoints grouped by tag.
3. Users fill in parameters/auth and hit "Try it out" to send live requests.
4. Swagger Editor/Validator checks the spec for syntax and schema errors.
5. Swagger Codegen (or OpenAPI Generator) produces client stubs and server skeletons.

## Picture the flow
```text
Service -> /openapi.json -> Swagger UI (interactive docs + Try it out)
   Swagger Editor/Validator -> lint spec -> OpenAPI Generator -> SDKs
```

## A concrete example
A team opens `https://api.shop.com/docs`, authorizes with a bearer token in Swagger UI, and calls `POST /orders` directly to inspect the response schema.

## Common mistakes
- Confusing Swagger (tooling) with OpenAPI (the spec standard).
- Publishing Swagger UI on production without auth, exposing internal endpoints.
- Treating Swagger UI alone as "documentation" while skipping schema descriptions and examples.

## What to watch (metrics)
- Spec load errors, docs endpoint uptime, unauthorized access attempts to `/docs`.

## 30-second interview answer
"Swagger is the tooling ecosystem around OpenAPI: Swagger UI renders interactive try-it-out docs, Editor/Validator lints specs, and Codegen produces stubs. OpenAPI is the underlying standard; I publish the spec and guard the docs endpoint in production."
