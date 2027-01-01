# API compatibility testing

> **API compatibility testing** · Module 8 — API Design and API Management

## The idea in plain words
API compatibility testing automatically checks that a new provider version still satisfies the expectations of its consumers before deployment, catching breaking changes in CI.

## Why you care
Unit tests verify the provider's own code; they don't catch a removed field that a downstream team relies on. Compatibility tests protect the integration boundaries between independently deployed services.

## The main approaches
1. **Schema/spec diff:** compare old vs new OpenAPI spec for breaking changes (removed fields, narrowed types, new required params).
2. **Consumer-driven contracts (CDC):** each consumer publishes expectations ("I need `id`, `status`, `total`"); the provider verifies all contracts in CI.
3. **Golden/response snapshots:** compare sample responses against recorded baselines.
4. **Integration/smoke tests:** call the deployed provider with representative requests.

## Picture the flow
```text
Consumer publishes contract -> Provider CI runs contract verification + spec diff
   -> breaking change? fail build before deploy
```

## A concrete example
A consumer contract declares `GET /orders/{id}` must return `total` as an integer; when a provider PR changes `total` to a string, Pact/spec-diff fails the PR before merge.

## Common mistakes
- Testing only the provider's own unit tests and missing consumer expectations.
- Running contract tests only after deploy instead of as a pre-deploy gate.
- Treating spec diffs as optional when a breaking change is "probably fine".

## What to watch (metrics)
- Contract verification pass rate, breaking changes caught pre-deploy, production integration failures.

## 30-second interview answer
"Compatibility testing catches breaking API changes before deploy via OpenAPI spec diffs and consumer-driven contracts run in CI. Provider changes must satisfy every consumer's published expectations, turning cross-team coordination into automated gates."
