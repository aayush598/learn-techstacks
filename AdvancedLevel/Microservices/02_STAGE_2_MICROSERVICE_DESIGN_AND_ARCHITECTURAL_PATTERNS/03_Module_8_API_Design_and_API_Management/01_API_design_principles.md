# API design principles

> **API design principles** · Module 8 — API Design and API Management

## The idea in plain words
API design principles are the rules for building APIs that are predictable, stable, secure, and easy to evolve. Good APIs optimize for consumer clarity, backward compatibility, and operability—not just internal convenience.

## Why you care (senior lens)
At scale, APIs become contracts across teams and external customers. Bad design creates breaking changes, support load, security holes, and slow delivery. Senior engineers treat API design as product + distributed systems design.

## How it works, step by step
1. Model the domain and consumer use cases before endpoints.
2. Use consistent resource/operation naming, errors, and versioning.
3. Design for idempotency, pagination, filtering, and partial failure.
4. Define authn/authz, rate limits, quotas, and SLAs.
5. Make APIs observable (request IDs, metrics, logs, traces).
6. Plan evolution: deprecation, compatibility, migration.

## Picture the flow
```mermaid
flowchart TD
  Nf8afcf8657["Consumer"]
  Naf87e6efa0["API contract (clear, versioned)"]
  Ne46d39eefc["request: validated, authenticated, rate-limited"]
  N094f9d70cf["response: consistent schema + errors"]
  Ndaa8459a45["change: additive by default, breaking via new version/deprecation plan"]
  Nf8afcf8657 --> Naf87e6efa0
  Naf87e6efa0 --> Ne46d39eefc
  Ne46d39eefc --> N094f9d70cf
  N094f9d70cf --> Ndaa8459a45
```

## A concrete example
An orders API used inconsistent field names and status codes across endpoints. Clients wrote brittle hacks. The team standardized REST conventions, error schema, idempotency keys for POST, cursor pagination, and a deprecation policy—reducing integration bugs and support tickets.

## Design decisions and trade-offs
- Consistency beats cleverness.
- Backward compatibility by default; breaking changes are managed events.
- Design for failure and retries (idempotency).
- Security and observability are part of API design, not add-ons.

## Common mistakes (and how to avoid them)
- Designing around current DB schema instead of consumer contract.
- Breaking changes without versioning/deprecation window.
- Inconsistent errors/status codes.
- No idempotency for retriable create operations.
- Ignoring pagination/rate limits until outage.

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
"At senior level, api design principles is a contract plus an operations model. I define clear semantics, backward-compatible evolution, strong observability, and safe failure behavior. The real test is whether many teams can use it for years without surprise breakage."

## Quick self-check
- Can I explain the contract and failure semantics clearly?
- Is this change backward compatible?
- Do we have idempotency, limits, and observability?
- Can a new consumer integrate without tribal knowledge?
