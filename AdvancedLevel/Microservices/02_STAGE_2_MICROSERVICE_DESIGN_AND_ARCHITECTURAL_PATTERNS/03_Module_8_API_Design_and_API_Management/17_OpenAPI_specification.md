# OpenAPI specification

> **OpenAPI specification** · Module 8 — API Design and API Management

## The idea in plain words
OpenAPI (formerly Swagger) is a vendor-neutral, machine-readable format (YAML/JSON) that describes a REST API: paths, operations, parameters, request/response schemas, security, and servers.

## Why you care
One spec drives docs, SDK generation, mock servers, contract tests, gateway config, and validation. It turns an informal API into a formal contract that tools and CI can enforce.

## Key parts of an OpenAPI document
1. `info` + `servers`: title, version, base URLs.
2. `paths`: each route and its HTTP methods.
3. `parameters`: path, query, header, cookie params with types and required flags.
4. `requestBody` / `responses`: content types and JSON Schemas per status code.
5. `components`: reusable schemas, parameters, security schemes.
6. `security`: OAuth2/API key/bearer requirements.

## Picture the flow
```text
openapi.yaml -> docs (Redoc/Swagger UI) -> SDK codegen -> mock server
             -> contract tests -> API gateway policy
```

## A concrete example
A `components.schemas.Order` defines required `id` and `status` fields; CI generates a Go client from the spec and verifies the service's actual responses match it.

## Common mistakes
- Letting the spec be manually edited and drift from code (prefer spec-first or code-generated spec + CI validation).
- Leaving schemas vague (`type: object` with no properties), limiting codegen and validation.
- Not versioning the spec alongside the API.

## What to watch (metrics)
- Spec validation errors in CI, spec-vs-runtime mismatch rate, number of generated SDKs consuming the spec.

## 30-second interview answer
"OpenAPI is a machine-readable contract describing paths, operations, schemas, auth, and responses. I use it as the single source of truth for docs, SDKs, mocks, and contract tests, and validate implementation against it in CI."
