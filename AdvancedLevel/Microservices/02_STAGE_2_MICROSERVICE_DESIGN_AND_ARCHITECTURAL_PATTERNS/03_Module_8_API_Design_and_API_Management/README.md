# Module 8 — API Design and API Management

Plain-language, topic-specific notes for all 59 topics. Each file explains the idea with steps, a flow sketch, an example, mistakes, metrics, and a 30-second interview answer. Use this README as a fast checklist and index.

## How to learn this module fastest
Read 01–15 for API contract fundamentals (principles, REST, HTTP, URIs, errors, docs), 16–36 for evolution and API styles (OpenAPI, versioning, compatibility, REST/GraphQL/gRPC), and 37–59 for gateway architecture and management (routing, auth, quotas, BFFs, trade-offs).

## Contents
- [01. API design principles](01_API_design_principles.md) — Treat the API as a stable, consistent, secure, evolvable product contract.
- [02. Resource oriented design](02_Resource_oriented_design.md) — Addressable domain nouns + HTTP verbs instead of action URLs.
- [03. REST constraints](03_REST_constraints.md) — Six constraints (stateless, cacheable, uniform interface…) that make REST scale.
- [04. HTTP methods](04_HTTP_methods.md) — GET/POST/PUT/PATCH/DELETE verbs and their safety/idempotency semantics.
- [05. HTTP status codes](05_HTTP_status_codes.md) — 2xx/3xx/4xx/5xx classify outcomes for clients and gateways.
- [06. HTTP headers](06_HTTP_headers.md) — Metadata for auth, caching, tracing, content type, and forwarded client info.
- [07. Idempotent HTTP methods](07_Idempotent_HTTP_methods.md) — Repeating GET/PUT/DELETE gives the same state; use keys for POST retries.
- [08. Safe methods](08_Safe_methods.md) — GET/HEAD/OPTIONS are read-only and safe to cache, prefetch, retry.
- [09. URI design](09_URI_design.md) — Lowercase hierarchical nouns; filters/sorting in query params.
- [10. Pagination](10_Pagination.md) — Offset vs cursor (keyset) pagination to bound list responses.
- [11. Filtering](11_Filtering.md) — Allow-listed, indexed query predicates with validation.
- [12. Sorting](12_Sorting.md) — Allow-listed sort fields plus a unique tie-breaker for stable order.
- [13. Searching](13_Searching.md) — Inverted index + BM25 relevance for fuzzy full-text queries.
- [14. Bulk operations](14_Bulk_operations.md) — Bounded batches with per-item results and idempotency.
- [15. Error response design](15_Error_response_design.md) — One structured error envelope with code, details, retryable, request_id.
- [16. API documentation](16_API_documentation.md) — Generate accurate docs from a spec; cover auth, errors, examples.
- [17. OpenAPI specification](17_OpenAPI_specification.md) — Machine-readable API contract driving docs, SDKs, tests.
- [18. Swagger](18_Swagger.md) — Tooling (Swagger UI/Editor) around the OpenAPI standard.
- [19. API discoverability](19_API_discoverability.md) — Catalog + portal + self-service onboarding.
- [20. API versioning](20_API_versioning.md) — Coexist contract versions with a deprecation window.
- [21. URI versioning](21_URI_versioning.md) — `/v1/orders` explicit, cacheable, gateway-routable versioning.
- [22. Header versioning](22_Header_versioning.md) — `Accept` media types keep URIs stable; needs `Vary`.
- [23. Semantic versioning](23_Semantic_versioning.md) — MAJOR.MINOR.PATCH encodes breaking vs compatible changes.
- [24. Backward compatibility](24_Backward_compatibility.md) — Old clients keep working via additive-only evolution.
- [25. Forward compatibility](25_Forward_compatibility.md) — Old clients ignore unknown fields/enum values from new servers.
- [26. API deprecation](26_API_deprecation.md) — Announce with Sunset, migrate with telemetry, then retire.
- [27. API lifecycle management](27_API_lifecycle_management.md) — Govern design→publish→operate→evolve→retire with owners.
- [28. API compatibility testing](28_API_compatibility_testing.md) — Spec diffs and consumer contracts gate deploys in CI.
- [29. Schema evolution](29_Schema_evolution.md) — Expand → migrate → contract without lockstep releases.
- [30. Contract first development](30_Contract_first_development.md) — Agree on the spec before coding, then generate stubs.
- [31. Consumer driven contracts](31_Consumer_driven_contracts.md) — Consumers publish expectations; providers verify in CI.
- [32. API composition](32_API_composition.md) — Fetch from multiple services in parallel and join in memory.
- [33. API aggregation](33_API_aggregation.md) — Combine backend responses into one client-shaped payload.
- [34. GraphQL federation](34_GraphQL_federation.md) — Compose owned subgraphs into one router-planned supergraph.
- [35. REST vs GraphQL vs gRPC](35_REST_vs_GraphQL_vs_gRPC.md) — Pick by caching, flexibility, and internal vs external use.
- [36. API performance optimization](36_API_performance_optimization.md) — Measure p99, then cut RTTs, payloads, and backend cost.
- [37. API gateway architecture](37_API_gateway_architecture.md) — Single edge entry for TLS, auth, quotas, routing, telemetry.
- [38. Gateway routing](38_Gateway_routing.md) — Match host/path/header/version to upstreams and canary pools.
- [39. Authentication at gateway](39_Authentication_at_gateway.md) — Verify JWT/API key/mTLS at the edge; strip spoofed headers.
- [40. Authorization at gateway](40_Authorization_at_gateway.md) — Enforce scopes, roles, and tenant boundaries before forwarding.
- [41. Rate limiting](41_Rate_limiting.md) — Per-consumer token bucket / sliding window with 429 + Retry-After.
- [42. Throttling](42_Throttling.md) — Bound rate and concurrency; bounded queues and priority load shedding.
- [43. Request transformation](43_Request_transformation.md) — Rewrite headers, paths, and formats at the gateway.
- [44. Response transformation](44_Response_transformation.md) — Filter/rename fields, normalize errors, keep contracts stable.
- [45. Caching](45_Caching.md) — Cache-Control, ETag/304, Vary; never cache private data publicly.
- [46. Load balancing](46_Load_balancing.md) — Least-request + zone-aware + health checks + outlier ejection.
- [47. API analytics](47_API_analytics.md) — Normalized route/consumer/latency/error metrics to drive decisions.
- [48. API monetization](48_API_monetization.md) — Atomic usage ledger, plans/quotas, and billing integration.
- [49. API keys](49_API_keys.md) — Hashed, scoped, header-borne app credentials with rotation/revocation.
- [50. Gateway high availability](50_Gateway_high_availability.md) — Stateless, multi-AZ, fail-static data plane with N+1 capacity.
- [51. Gateway bottlenecks](51_Gateway_bottlenecks.md) — Profile TLS, transforms, auth/quota calls, pools, payloads.
- [52. Gateway vs reverse proxy](52_Gateway_vs_reverse_proxy.md) — Proxy forwards/optimizes; gateway manages APIs as products.
- [53. Gateway vs service mesh](53_Gateway_vs_service_mesh.md) — North-south edge vs east-west internal traffic.
- [54. Backend for Frontend](54_Backend_for_Frontend.md) — One thin client-specific aggregation layer per UI type.
- [55. Mobile BFF](55_Mobile_BFF.md) — Compact, one-call-per-screen, legacy-tolerant API for mobile networks.
- [56. Web BFF](56_Web_BFF.md) — Rich SSR/browser payloads with cookie/CSRF auth and CDN caching.
- [57. Client specific APIs](57_Client_specific_APIs.md) — Tailored contracts over shared domain services.
- [58. API gateway vs BFF](58_API_gateway_vs_BFF.md) — Uniform edge policy first, then per-client composition.
- [59. API aggregation trade offs](59_API_aggregation_trade_offs.md) — Fewer client RTTs vs extra hop, fan-out failures, and coupling.

## One-page cheat sheet
- **Safe:** GET, HEAD, OPTIONS · **Idempotent:** GET, HEAD, PUT, DELETE, OPTIONS · **Neither (usually):** POST, PATCH.
- **Statuses:** `200/201/202/204`, `301/302/304`, `400/401/403/404/409/422/429`, `500/502/503/504`.
- **Evolution:** additive first → expand/migrate/contract → version for breaks → deprecate with `Sunset` → verify with CI contracts.
- **Gateway order:** TLS → AuthN → AuthZ → Rate limit → Route → Transform → Log/Trace → Upstream.
- **Caching:** `Cache-Control` + `ETag`/`If-None-Match` + `Vary`; never `public` for authenticated responses.
