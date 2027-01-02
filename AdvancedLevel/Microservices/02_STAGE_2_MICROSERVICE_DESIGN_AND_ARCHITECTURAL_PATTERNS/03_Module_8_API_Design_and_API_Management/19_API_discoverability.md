# API discoverability

> **API discoverability** · Module 8 — API Design and API Management

## The idea in plain words
API discoverability is an API design/management concept that defines how clients and services exchange contracts safely and predictably. At senior level it is treated as a product contract with operational, security, and evolution constraints.

## Why you care (senior lens)
Getting api discoverability right reduces integration bugs, breaking changes, and incident load. It also makes APIs easier to secure, observe, scale, and evolve across teams.

## How it works, step by step
1. Define the consumer use case and contract for api discoverability (inputs, outputs, errors).
2. Apply consistent conventions for api discoverability (naming, status semantics, validation, versioning).
3. Design api discoverability for reliability: timeouts, retries, idempotency where needed, and clear failure modes.
4. Secure api discoverability: authn/authz, least privilege, rate limits, and auditability.
5. Observe api discoverability: metrics, logs, traces, and request IDs per endpoint/consumer.
6. Plan api discoverability evolution: backward-compatible changes first; deprecate with migration window.

## Picture the flow
```mermaid
flowchart TD
  N577d706882["Client"]
  N417e7310b1["API Gateway/Service (api discoverability rules)"]
  Nf551eea8fb["validate/auth/rate-limit"]
  N7bd1ba432c["business logic"]
  Nc617565dac["consistent response/error"]
  N96416cd568["metrics/logs/traces + versioned evolution"]
  N577d706882 --> N417e7310b1
  N417e7310b1 --> Nf551eea8fb
  Nf551eea8fb --> N7bd1ba432c
  N7bd1ba432c --> Nc617565dac
  Nc617565dac --> N96416cd568
```

## A concrete example
For a payments platform, api discoverability is applied to keep client behavior predictable. A bad rollout or unclear contract caused retries and support incidents; standardizing api discoverability with validation, observability, and a deprecation plan fixed it.

## Design decisions and trade-offs
- Consistency vs flexibility in api discoverability: strict standards improve scale but may feel restrictive.
- Backward compatibility vs cleanup in api discoverability: compatibility reduces breakage but carries debt.
- Security/control vs developer speed in api discoverability: guardrails add friction but prevent incidents.

## Common mistakes (and how to avoid them)
- Treating api discoverability as an afterthought instead of a contract.
- No versioning/deprecation plan for changes.
- Missing observability and request IDs.
- No rate limits/quotas for abusive or buggy clients.
- Ignoring idempotency for retryable operations.

## Production checklist
- Contract documented (OpenAPI/proto) with examples.
- Auth, rate limits, quotas, and timeout budgets defined.
- Backward-compatibility and deprecation policy in place.
- Metrics/logs/traces with request IDs and consumer labels.
- Runbook for common failures and rollback.

## What to watch (metrics)
- Request rate, latency p95/p99, and error rate by endpoint/consumer.
- 4xx/5xx breakdown (validation, auth, throttling, server errors).
- Contract drift/breaking-change incidents and deprecation adoption.
- Quota/rate-limit hits and top consumers.

## Senior-level interview answer
"At senior level, api discoverability is a contract plus an operations model. I define clear semantics, backward-compatible evolution, strong observability, and safe failure behavior. The real test is whether many teams can use it for years without surprise breakage."

## Quick self-check
- Can I explain the contract and failure semantics clearly?
- Is this change backward compatible?
- Do we have idempotency, limits, and observability?
- Can a new consumer integrate without tribal knowledge?
