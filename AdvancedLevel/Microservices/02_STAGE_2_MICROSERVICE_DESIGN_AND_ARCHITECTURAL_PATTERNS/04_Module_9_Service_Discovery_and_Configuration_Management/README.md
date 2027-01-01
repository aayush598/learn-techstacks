# Module 9 — Service Discovery and Configuration Management

Plain-language, topic-specific notes for all 28 topics. Each file explains the idea with steps, a flow sketch, an example, mistakes, metrics, and a 30-second interview answer. Use this README as a fast checklist and index.

## How to learn this module fastest
Read 01–12 for discovery (client vs server side, registry, health, DNS, caching, failure handling, LB integration) and 13–28 for configuration (externalized, centralized, dynamic, secrets, flags, versioning, validation, rollout, rollback, security, consistency).

## Contents
- [01. Why service discovery is needed](01_Why_service_discovery_is_needed.md) — Ephemeral dynamic IPs make hard-coded addresses impossible; discovery keeps callers connected.
- [02. Client side discovery](02_Client_side_discovery.md) — Client queries the registry, picks an instance, and load-balances locally.
- [03. Server side discovery](03_Server_side_discovery.md) — Stable LB/VIP queries the registry and forwards; clients stay simple.
- [04. Service registry](04_Service_registry.md) — Live, health-aware database of instances; authoritative source of endpoints.
- [05. Service registration](05_Service_registration.md) — Instances announce their routable address and metadata on startup.
- [06. Service deregistration](06_Service_deregistration.md) — Remove instances on shutdown/drain or via health/TTL eviction.
- [07. Health aware discovery](07_Health_aware_discovery.md) — Route only to healthy/ready instances; separate readiness from liveness.
- [08. DNS based discovery](08_DNS_based_discovery.md) — Resolve service names to healthy IPs via A/SRV records bounded by TTL.
- [09. Dynamic service discovery](09_Dynamic_service_discovery.md) — Push/watch endpoint changes to callers in seconds as the fleet churns.
- [10. Service discovery caching](10_Service_discovery_caching.md) — Local endpoint cache cuts RTT/load and survives brief registry outages.
- [11. Discovery failure handling](11_Discovery_failure_handling.md) — Last-known-good cache, jittered retries, circuit breaker, fallback.
- [12. Load balancer integration](12_Load_balancer_integration.md) — Feed live discovery endpoints into the LB via EDS/watch/API.
- [13. Externalized configuration](13_Externalized_configuration.md) — Keep tunable settings out of code/images so one build serves all environments.
- [14. Environment specific configuration](14_Environment_specific_configuration.md) — Layer per-env overrides over a shared base config.
- [15. Centralized configuration](15_Centralized_configuration.md) — One versioned, audited, access-controlled store for all services.
- [16. Configuration servers](16_Configuration_servers.md) — Dedicated service to store, secure, version, and refresh config.
- [17. Dynamic configuration](17_Dynamic_configuration.md) — Change settings in running services without restart, staged and validated.
- [18. Runtime configuration updates](18_Runtime_configuration_updates.md) — Atomically apply validated new config in a live process.
- [19. Feature flags](19_Feature_flags.md) — Runtime toggles for canaries, A/B tests, targeting, and kill-switches.
- [20. Secrets management](20_Secrets_management.md) — Encrypt, inject via workload identity, and rotate credentials without redeploy.
- [21. Configuration versioning](21_Configuration_versioning.md) — Immutable, reviewable versions enable audit and instant rollback.
- [22. Configuration validation](22_Configuration_validation.md) — Schema, range, and cross-field checks reject bad config pre-apply.
- [23. Configuration drift](23_Configuration_drift.md) — Detect and reconcile divergence between declared and actual config.
- [24. Configuration rollout](24_Configuration_rollout.md) — Stage changes canary → 100% with SLI gates and auto-halt.
- [25. Configuration rollback](25_Configuration_rollback.md) — Restore previous known-good version fast on regression.
- [26. Configuration security](26_Configuration_security.md) — Encryption, least privilege, mTLS, audit, secret separation.
- [27. Immutable configuration](27_Immutable_configuration.md) — Replace versioned artifacts instead of editing live config in place.
- [28. Configuration consistency](28_Configuration_consistency.md) — Keep instances on one config version; atomic bundles, expand-then-contract.

## One-page cheat sheet
- **Discovery:** client-side (client queries registry + LB locally) vs server-side (LB queries registry; simple clients).
- **Registry lifecycle:** register → heartbeat/health check → query/watch → drain+deregister/crash eviction.
- **Health:** readiness = route traffic; liveness = restart; TTL/active probes evict dead endpoints.
- **Resilience:** cache endpoints with jittered refresh + last-known-good fallback; never make discovery a hard SPOF.
- **Config flow:** externalize → version + validate → stage rollout (canary + SLI gates) → auto-rollback if bad.
- **Secrets:** never in git/images/plain config; workload identity + vault + short-lived dynamic leases.
- **Safety:** immutable artifacts, drift detection, atomic updates, expand-then-contract for compatibility.
