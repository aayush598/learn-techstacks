# Published Language — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Contexts communicate through a well-documented, versioned, shared integration language (schema/events/API contract) rather than ad-hoc translation.

## Plain-English explanation (read this first)
Instead of every pair of services inventing its own private translation, agree on one documented, versioned language for integration — a shared event schema or API contract. Everyone publishes and consumes that language, often enforced by a schema registry. Think of ISO 20022 in banking or Avro/Protobuf schemas with compatibility checks in CI.

## How it works — step by step
1. Define the shared schema in a registry (Protobuf, Avro, JSON Schema, AsyncAPI).
2. Enforce compatibility rules in CI (add optional fields, never remove/rename required ones).
3. Publish schema versions and a deprecation window for consumers.
4. Translate internal domain events into published integration events at the boundary.
5. Track which consumers still use old versions before deleting them.

## Picture
```plaintext
Context A --translate--> [Published Language v2: Protobuf/OpenAPI/AsyncAPI + Registry] <--translate-- Context B
                                         ^ owned by domain council / schema registry
                          additive evolution + deprecation window + compatibility CI
```
```mermaid
flowchart LR
  A[Context A
Internal Model] --> TA[Translator A]
  TA --> PL[(Published Language
Versioned Schema Registry)]
  PL --> TB[Translator B]
  TB --> B[Context B
Internal Model]
  PL --> TC[Translator C]
  TC --> C[Context C]
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Published Language | One documented, versioned format for cross-context exchange. |
| Schema registry | A service that stores and validates schemas. |
| Integration event | A public fact shaped for consumers, not internal state. |
| Backward compatibility | Old consumers keep working with new producers. |
| Forward compatibility | New consumers tolerate older producer payloads. |
| Open Host Service | A well-documented protocol offered to many consumers. |
| Deprecation window | Announced period before an old version is removed. |
| Translator | Code that maps private domain events to public events. |

## Quick comparison

| Pattern | Published Language | Point-to-point ACLs | Shared Kernel | Principal call |
|---|---|---|---|---|
| Many consumers | One contract, N translators | N custom adapters | Joint governance gets costly | Published Language wins at many-to-many |
| Internal autonomy | High (local models + translation) | High | Low (shared model) | Prefer when contexts diverge |
| Governance | Registry + schema ownership | Per-pair ownership | Joint team ownership | Budget for governance either way |
| Standards fit | ISO 20022, FHIR, GS1 | Legacy/one-off systems | Tight 2-team alignment | Adopt industry standards where available |

## Rules you must not break
- The published contract is versioned and backward-compatible within its deprecation window.
- No context's internal schema is exported directly as the published language without a translation boundary.
- Every schema change is validated against registered consumers before release.

## Numbers and limits to remember
- Consumer impact: N contexts × M concepts with point-to-point ACLs is O(N²) adapters; a published language reduces integration maintenance toward O(N).
- Deprecation window: typically 2-3 release cycles or 3-6 months for external partners; shorter internally with automated compatibility CI.
- Compatibility rule: additive optional fields only within a major version; breaking changes require a new major version/topic and a migration plan.

## What breaks in production (and the fix)
- **Internal model leaked into the standard:** One team publishes its internal DB column names and status codes as the 'standard'; every consumer becomes coupled to that team's implementation. *Fix:* Design the published language around stable domain concepts, reviewed by consumer representatives, not the producer's schema dump.
- **Unversioned breaking changes:** A field is renamed in place; downstream consumers break silently or at deploy time. *Fix:* Enforce registry compatibility checks in CI; breaking changes require a new version with a sunset timeline.
- **Governance vacuum:** Everyone publishes schemas, nobody owns deprecation; dozens of incompatible v1/v2/v3 contracts coexist. *Fix:* Establish a clear owner and a schema catalog with lifecycle states (draft/active/deprecated/retired).

## What to measure
- schema_compatibility_violations_blocked_in_ci (should be the place changes are caught).
- consumer_version_adoption_rate and deprecated_version_traffic_percentage.
- published_contract_change_lead_time and consumer_breakage_incidents.
- documentation/catalog_coverage (% of published schemas with owner, version, and deprecation policy).

## Security and privacy in plain words
- Published schemas often cross organizational boundaries; validate incoming payloads strictly against the registered schema at every edge and reject unknown/oversized fields to prevent injection or mass-assignment.
- Do not include sensitive internal identifiers or PII in a broadly published event language; use opaque references and topic/field-level access control.

## Real-world examples
1. ISO 20022 in payments and FHIR in healthcare are industry-scale Published Languages: independent organizations exchange messages using a governed standard while keeping internal models private.
2. Large e-commerce platforms publish a canonical `OrderPlaced`/`ShipmentDelivered` event schema in a registry so analytics, fulfillment, notifications, and partners integrate without bespoke adapters per team.

## Fast interview answers

### Q1. When do you choose Published Language over an Anti-Corruption Layer?

**Answer:** With one or two consumers and a legacy upstream, an ACL is simpler and cheaper. When many independent contexts (or external partners) need the same concepts, N custom ACLs become O(N²) maintenance; a governed Published Language with a schema registry scales to many-to-many integration. I also favor it when an industry standard already exists.

### Q2. How do you evolve a published language without breaking consumers?

**Answer:** Registry-enforced compatibility: additive optional fields within a major version, no renames or type narrowing, consumer-driven contract tests in CI, versioned topics/paths for true breaking changes, and a published deprecation window with traffic monitoring until old versions reach zero.

### Q3. Does a Published Language mean every service must use the same internal model?

**Answer:** No — that is the Shared Kernel or canonical-data-model mistake. The published language is only the *integration* contract; each bounded context translates to and from it at its boundary and keeps its own ubiquitous language and invariants internally.

## Mistakes to avoid
- Publishing raw internal database schemas as the integration contract.
- Making unversioned, incompatible changes to a widely consumed schema.
- Creating a published language with no owner, catalog, or deprecation policy.

## 1-minute sign-off checklist
- [ ] Contract stored in a registry with versioning and enforced compatibility rules.
- [ ] Named owner and documented change/deprecation process.
- [ ] Translation at each context boundary; internal models remain private.
- [ ] Consumer contract tests gate every schema change in CI.
- [ ] Deprecated-version traffic monitored until retirement.
