# Design API lifecycle management for internal platforms

> **Design API lifecycle management for internal platforms** · Module 45 — Infrastructure and Developer Platform Systems

## The idea in plain words
API lifecycle management governs the entire lifespan of an internal API—from design and development, through testing and staging, to versioning, deprecation, and retirement—ensuring consistency, discoverability, and controlled evolution across all consuming teams.

## Why you care
Internal APIs proliferate quickly; without lifecycle management, APIs bit‑rotate, documentation goes stale, breaking changes go undetected, and teams waste time guessing how to use or migrate from an API.

## Lifecycle stages
1. **Design:** API spec (OpenAPI/AsyncAPI) reviewed in a design‑first process; contracts published to a catalog.
2. **Development:** implementers code against the spec; CI runs contract tests (pact, schemachk) to verify compliance.
3. **Staging:** API deployed to a staging environment; integration and contract‑compatibility tests run against consumer clients.
4. **Versioning:** non‑breaking changes use additive evolution (additive fields, new endpoints); breaking changes are versioned (e.g., `/v2/` prefix) with a deprecation window.
5. **Deprecation:** API owners announce deprecation via a `Sunset` header, documentation updates, and a migration window; consumers are notified via email, portal notifications, and SDK updates.
6. **Retirement:** after the deprecation window, the old version is disabled; consumers are directed to the new version; old spec and deployments are removed.

## Picture the flow
```text
Design → Spec catalog → Dev → Contract tests → Staging → Compatibility tests → Version → Deprecation (Sunset header, docs) → Retirement (disable old version, remove spec)
```

## A concrete example
An internal `payment` API starts at `v1`; when a new field is added, it’s marked `v1.1` (additive). When a schema restructuring is needed, the team releases `v2` with a `Deprecation: true` header, sends migration guides to all consumer teams, and after 90 days disables `v1`; consumers update their clients and the old spec is deleted.

## Common mistakes
- Versioning without a deprecation policy, leaving old versions indefinitely.
- Not notifying consumers of deprecation, causing silent breakage.
- Omitting contract tests, so breaking changes go undetected until production.

## What to watch (metrics)
- API version adoption rate, deprecation window duration, consumer‑side error rate after deprecation, contract‑test pass/fail rate, number of active API versions.

## 30-second interview answer
"IAPI lifecycle management covers design, versioning, deprecation with Sunset headers, and retirement; I enforce contract‑first development, automated contract tests, and a defined deprecation window with consumer notifications before removing old versions."
