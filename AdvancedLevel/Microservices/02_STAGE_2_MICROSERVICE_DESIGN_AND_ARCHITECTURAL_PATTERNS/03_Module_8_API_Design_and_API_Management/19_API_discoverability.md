# API discoverability

> **API discoverability** · Module 8 — API Design and API Management

## The idea in plain words
API discoverability is how easily a consumer can find an API, understand what it offers, and learn how to call it — through a developer portal, catalog, OpenAPI docs, and self-service onboarding.

## Why you care
In a microservices organization with hundreds of APIs, undiscoverable services get duplicated or called through informal backchannels. A catalog with owners, schemas, SLAs, and deprecation status makes reuse the easy path.

## How it works, step by step
1. Register every API in a central catalog (developer portal / service marketplace).
2. Attach metadata: owner team, purpose, OpenAPI spec, version, SLO, auth method, rate limits.
3. Make docs and sandbox keys self-service (no ticket required).
4. Show health/status and changelog/deprecation notices.
5. Enforce discovery as part of the deploy pipeline (no spec, no launch).

## Picture the flow
```text
Deploy -> publish OpenAPI + metadata -> API catalog/portal
   -> developer searches, reads docs, gets sandbox key -> self-service integration
```

## A concrete example
A new engineer searches the internal portal for "shipping", finds `shipping-api v2` with owner, SLO, Swagger UI, and a one-click sandbox token — instead of asking in Slack who owns the shipping service.

## Common mistakes
- Docs exist but are hidden in a wiki nobody can find.
- No owner or support channel listed, so bugs go nowhere.
- Letting shadow/undocumented endpoints run in production.

## What to watch (metrics)
- Catalog coverage (% of production APIs registered), self-service onboarding time, duplicate-API count.

## 30-second interview answer
"Discoverability makes APIs findable and usable without human help: a catalog with owner, OpenAPI spec, SLO, auth, and self-service sandbox access. I tie publishing to deployment so undocumented APIs can't ship."
