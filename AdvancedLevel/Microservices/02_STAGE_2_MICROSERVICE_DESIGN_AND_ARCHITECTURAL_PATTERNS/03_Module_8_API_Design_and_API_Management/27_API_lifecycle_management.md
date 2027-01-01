# API lifecycle management

> **API lifecycle management** · Module 8 — API Design and API Management

## The idea in plain words
API lifecycle management is the end-to-end governance of an API from design and publish through operation, evolution, deprecation, and retirement — treating the API as a managed product, not just code.

## Why you care
Without lifecycle ownership, APIs sprawl: undocumented endpoints, no owner, no SLO, no versioning policy, and zombie versions. Lifecycle management assigns accountability and repeatable gates at every stage.

## The stages
1. **Design:** define contract (OpenAPI), review, register owner and SLO.
2. **Build & test:** contract tests, security review, performance budgets.
3. **Publish:** portal/catalog listing, docs, sandbox keys, gateway policy.
4. **Operate:** monitor SLI/SLO, rate limits, analytics, incident response.
5. **Evolve:** additive changes, version bumps, backward-compatibility checks.
6. **Deprecate & retire:** sunset headers, migration tracking, removal.

## Picture the flow
```text
Design -> Build/Contract-test -> Publish (portal + gateway)
   -> Operate (SLO + analytics) -> Evolve (versioning) -> Deprecate -> Retire
```

## A concrete example
A gateway enforces that no API goes live without a registered owner, an OpenAPI spec, auth policy, and an SLO — and flags APIs with >90 days of zero traffic for retirement review.

## Common mistakes
- Treating deployment as the finish line (no owner, no monitoring, no deprecation plan).
- No catalog of what exists, leading to duplicate APIs.
- Retiring APIs without consumer-impact review.

## What to watch (metrics)
- % APIs with owner+spec+SLO, active vs deprecated vs zombie counts, lifecycle gate compliance.

## 30-second interview answer
"API lifecycle management governs design, publish, operate, evolve, and retire with an owner, spec, SLO, and gateway policy at each gate. I enforce registry/spec/SLO as deploy requirements and track deprecated and unused APIs for cleanup."
