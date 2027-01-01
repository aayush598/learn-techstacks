# Backward compatibility

> **Backward compatibility** · Module 8 — API Design and API Management

## The idea in plain words
Backward compatibility means an older client continues to work against a newer server. In APIs it is achieved by additive changes: add optional fields and new endpoints, but never rename, remove, or change the meaning of existing ones.

## Why you care
You rarely control when consumers upgrade. Breaking backward compatibility turns every server deploy into a coordinated migration across every client team — a major source of incidents and gridlock.

## Safe vs breaking changes
- **Safe (additive):** add a new optional response field; add a new endpoint; add a new optional query param; relax a validation constraint.
- **Breaking:** rename/remove a field or endpoint; change a field's type or format; make an optional field required in requests; change error/status semantics; tighten validation.

## How it works, step by step
1. Default to additive evolution (expand).
2. When a breaking change is unavoidable, run old and new contracts side by side (versioning).
3. Use contract/consumer-driven tests in CI to detect breaks before deploy.
4. Deprecate with `Deprecation`/`Sunset` headers and a migration window.
5. Remove the old contract only after telemetry shows consumers migrated.

## Picture the flow
```text
Expand (add field) -> consumers ignore unknown fields -> compatible
Contract test (old consumer vs new provider) -> passes -> safe deploy
Break (rename field) -> new major version + deprecation window
```

## A concrete example
Adding `optional "currency": "USD"` to an order response is backward-compatible; changing `"total": 100` (integer cents) to `"total": "100.00"` (string) is breaking.

## Common mistakes
- Assuming "we control all clients" in a microservices org.
- Removing a deprecated field before checking traffic.
- Changing JSON field types under the same name.

## What to watch (metrics)
- Contract test failures in CI, traffic to deprecated fields/versions, breaking-change incidents.

## 30-second interview answer
"Backward compatibility lets old clients keep working with new servers, achieved by additive-only changes and enforced by consumer-driven contract tests in CI. Breaking changes go behind a new version with a deprecation window until traffic drains."
