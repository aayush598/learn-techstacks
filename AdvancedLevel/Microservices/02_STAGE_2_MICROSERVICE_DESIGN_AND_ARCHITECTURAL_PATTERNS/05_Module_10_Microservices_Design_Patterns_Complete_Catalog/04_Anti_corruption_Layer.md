# Anti-Corruption Layer (ACL) — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Translate between a foreign/legacy model and your own clean domain model so external concepts never contaminate your service.

## Plain-English explanation (read this first)
When your clean new service must talk to an old or messy external system, do not let that system's strange field names, status codes, and quirks spread into your code. Put a translator layer in between. Your service speaks only its own clean language; the translator converts requests, replies, and errors to and from the foreign system. It works like a travel adapter between two different plug shapes.

## How it works — step by step
1. Define the clean interface your domain wants to see.
2. Build a facade + translator that maps foreign fields, dates, enums, and errors into that interface.
3. Pin behavior with golden-file tests using real legacy payloads.
4. Quarantine unknown or malformed foreign values instead of guessing a default.
5. Attach a retirement date so the ACL is deleted when the upstream is replaced.

## Picture
```plaintext
Legacy System                    ACL                         New Service
[DB schema / SOAP / codes]  ->  [Translator + Facade]  ->  [Clean Domain Model]
  STAT_CD='A9'                     maps to                    OrderStatus.CONFIRMED
  nullable dates                   normalizes                 non-null Instant
  legacy error 0x3F                translates                DomainError.PAYMENT_DECLINED
```
```mermaid
flowchart LR
  L[Legacy System / Foreign API] --> A[Anti-Corruption Layer
Translator + Facade]
  A --> N[New Bounded Context]
  N -->|outbound command| A
  A -->|encoded legacy request| L
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Facade | The narrow, clean interface your service calls. |
| Translator | The code that converts between two models. |
| Foreign model | The upstream/legacy data shape you do not control. |
| Domain model | Your own clean business representation. |
| Error mapping | Turning raw legacy/SQL errors into typed domain errors. |
| Quarantine | Isolating unparseable inputs for human review. |
| Fail closed | Refuse to proceed rather than guess a safe-looking default. |
| Architecture test | An automated check that forbids foreign imports outside the ACL. |

## Quick comparison

| Approach | Anti-Corruption Layer | Shared Kernel | Conformist | Principal call |
|---|---|---|---|---|
| Model influence | New model stays pure | Both teams co-own a small model | Adopt upstream model as-is | ACL when upstream is legacy/volatile |
| Cost | Translation code + tests | Joint governance overhead | Low now, high coupling later | Pay translation to protect core domain |
| Best for | Legacy migration, 3rd-party APIs | Stable small shared concepts | Dominant standard (e.g. ISO 20022) | Choose per upstream relationship |

## Rules you must not break
- No legacy type, code, column name, or error string appears outside the ACL in the new bounded context.
- Translation is total: unknown foreign enum values fail explicitly (quarantine/alert), never silently default to a valid-looking state.
- The ACL is stateless with respect to business data — it translates, it does not own state.

## Numbers and limits to remember
- ACL mapping coverage target: 100% of upstream enum/status codes explicitly mapped or explicitly quarantined; unmapped values must trigger an alert.
- Translation latency budget: <1-3ms in-process for in-memory mapping; remote facade calls inherit the normal network call budget.
- Fixture-based tests: maintain golden payloads for every legacy variant (including historical anomalies), with parity checks on round-trip translation.

## What breaks in production (and the fix)
- **Leaky translation:** A developer imports a legacy enum directly into a service to 'save a mapping', spreading legacy vocabulary through the codebase. *Fix:* Enforce module boundaries/architecture tests that forbid importing foreign-model packages outside the ACL package.
- **Silent default on unknown values:** An unrecognized legacy status defaults to 'ACTIVE', silently marking cancelled or fraudulent orders as valid. *Fix:* Fail closed with a quarantine path and alert; unknown codes require explicit mapping before rollout.
- **ACL becomes a business logic sink:** Rules about how to reconcile legacy data accumulate in the translator, making it an unowned, critical service. *Fix:* Keep translation purely structural; business policy belongs in the domain service, with a defined owner for the ACL.

## What to measure
- acl_unmapped_value_total and acl_translation_error_rate — signal upstream schema drift immediately.
- acl_facade_p99_latency and downstream call rate — detect the legacy system becoming a bottleneck.
- acl_test_fixture_coverage against production payload samples.
- acl_age_since_upstream_deprecation_target — tracks whether the ACL is approaching retirement.

## Security and privacy in plain words
- The ACL is the input-validation boundary for untrusted or legacy payloads: enforce strict schemas, reject unexpected fields, and prevent injection into the new domain or data store.
- Legacy credentials/secrets stay encapsulated in the ACL; the rest of the service never handles legacy auth mechanisms.

## Real-world examples
1. DDD's canonical context-mapping pattern: when a new bounded context integrates with a legacy billing system, an ACL translates legacy account codes and invoice states into the new context's model.
2. Payments integrations (e.g. adding a new PSP or migrating to ISO 20022) commonly use an ACL to isolate provider-specific status codes, settlement formats, and error semantics from the core ledger.

## Fast interview answers

### Q1. How is an Anti-Corruption Layer different from an API Gateway or a simple adapter?

**Answer:** An API Gateway handles cross-cutting technical concerns (routing, auth, rate limiting) for many clients and does not know domain semantics. A plain adapter converts protocols or shapes. An ACL specifically protects a bounded context's *domain model* from a foreign model, including business semantics, error taxonomy, and vocabulary — and it is scoped to one relationship between two contexts.

### Q2. What do you do when the upstream legacy system is unstable and returns inconsistent data?

**Answer:** I make the ACL defensive and observable: strict schema validation, explicit handling of missing/ambiguous fields, quarantine of unparseable payloads into a dead-letter store for human review, and metrics on anomaly rates. The domain service sees only clean, validated objects; the ACL's anomaly rate becomes a SLI for driving upstream fixes.

### Q3. When should you avoid an ACL?

**Answer:** When both sides already share the same well-governed domain language (e.g. two services conforming to a published industry standard), or when the upstream is a stable internal service owned by the same team — a translation layer then adds latency and maintenance with no protective value. Use Published Language or Conformist instead.

## Mistakes to avoid
- Letting 5% of 'temporary' legacy fields leak into the new domain model 'for convenience' — they never get removed.
- Implementing the ACL as a shared library used by many services, which spreads legacy semantics instead of containing them.
- Keeping an ACL indefinitely after the legacy system is retired.

## 1-minute sign-off checklist
- [ ] ACL exposes an interface in the new context's ubiquitous language.
- [ ] Every upstream enum/status/error has an explicit mapping or quarantine rule.
- [ ] Golden-fixture tests cover historical legacy payload variants.
- [ ] Architecture tests forbid foreign-model imports outside the ACL package.
- [ ] Retirement milestone and owner recorded.
