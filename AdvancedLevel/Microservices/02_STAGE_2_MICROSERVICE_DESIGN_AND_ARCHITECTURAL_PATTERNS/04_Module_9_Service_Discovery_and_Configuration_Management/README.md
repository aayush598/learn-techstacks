# Module 9 — Service Discovery and Configuration Management

> Senior-level, fast-learning notes on discovery, config, rollout safety, and control-plane reliability.

## Topics
- [Why service discovery is needed](01_Why_service_discovery_is_needed.md)
- [Client side discovery](02_Client_side_discovery.md)
- [Server side discovery](03_Server_side_discovery.md)
- [Service registry](04_Service_registry.md)
- [Service registration](05_Service_registration.md)
- [Service deregistration](06_Service_deregistration.md)
- [Health aware discovery](07_Health_aware_discovery.md)
- [DNS based discovery](08_DNS_based_discovery.md)
- [Dynamic service discovery](09_Dynamic_service_discovery.md)
- [Service discovery caching](10_Service_discovery_caching.md)
- [Discovery failure handling](11_Discovery_failure_handling.md)
- [Load balancer integration](12_Load_balancer_integration.md)
- [Externalized configuration](13_Externalized_configuration.md)
- [Environment specific configuration](14_Environment_specific_configuration.md)
- [Centralized configuration](15_Centralized_configuration.md)
- [Configuration servers](16_Configuration_servers.md)
- [Dynamic configuration](17_Dynamic_configuration.md)
- [Runtime configuration updates](18_Runtime_configuration_updates.md)
- [Feature flags](19_Feature_flags.md)
- [Secrets management](20_Secrets_management.md)
- [Configuration versioning](21_Configuration_versioning.md)
- [Configuration validation](22_Configuration_validation.md)
- [Configuration drift](23_Configuration_drift.md)
- [Configuration rollout](24_Configuration_rollout.md)
- [Configuration rollback](25_Configuration_rollback.md)
- [Configuration security](26_Configuration_security.md)
- [Immutable configuration](27_Immutable_configuration.md)
- [Configuration consistency](28_Configuration_consistency.md)

## Fast cheat sheet
- Source of truth + validation + canary + rollback = safe config.
- Discovery must be health-aware and staleness-aware.
- Control plane needs HA, audit, and observability.
