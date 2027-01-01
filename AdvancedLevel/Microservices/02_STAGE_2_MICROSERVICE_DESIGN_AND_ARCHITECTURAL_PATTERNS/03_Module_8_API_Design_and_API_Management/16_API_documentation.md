# API documentation

> **API documentation** · Module 8 — API Design and API Management

## The idea in plain words
API documentation tells consumers how to call an API correctly: endpoints, methods, parameters, auth, schemas, error codes, and examples. The best docs are generated from a machine-readable spec so they never drift from the code.

## Why you care
Undocumented or stale APIs force consumers to read source code or guess, slowing integration and causing bugs. Good docs (with runnable examples and a changelog) are a productivity multiplier for every team using your service.

## What good docs include
1. **Overview:** purpose, base URL, auth scheme, versioning policy, rate limits.
2. **Endpoint reference:** method, path, headers, query/body params with types and required flags.
3. **Schemas:** request/response models with field descriptions and examples.
4. **Errors:** status codes, error codes, retry guidance.
5. **Examples & SDKs:** copy-pasteable `curl` requests and sample responses.
6. **Changelog / deprecation notices:** what changed and when old versions die.

## Picture the flow
```text
OpenAPI spec (single source of truth) -> generated reference docs + SDKs
   -> CI validates spec vs implementation -> docs stay accurate
```

## A concrete example
Swagger UI / Redoc renders an OpenAPI file into interactive "Try it out" docs, while CI fails the build if a response schema doesn't match the spec.

## Common mistakes
- Hand-written docs that drift from the deployed API.
- Documenting only the happy path and omitting errors, limits, and auth.
- No examples, forcing consumers to reverse-engineer payloads.

## What to watch (metrics)
- Spec-vs-code drift check failures, docs freshness, consumer integration time, support tickets about API usage.

## 30-second interview answer
"I treat the OpenAPI spec as the source of truth and generate reference docs and SDKs from it, with CI checks against the implementation. Good docs cover auth, schemas, errors, rate limits, examples, and a versioned changelog."
