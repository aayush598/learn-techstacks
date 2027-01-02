# Module 45 — Infrastructure and Developer Platform Systems

> Senior/principal-level system design notes. Each topic uses control-plane/data-plane thinking, rollout safety, multi-tenancy, and operability.

## Topics
- [Design a global API gateway](01_Design_a_global_API_gateway.md)
- [Design a multi-region service mesh control plane](02_Design_a_multi-region_service_mesh_control_plane.md)
- [Design a multi-region service mesh data plane](03_Design_a_multi-region_service_mesh_data_plane.md)
- [Design service discovery for multi-region clusters](04_Design_service_discovery_for_multi-region_clusters.md)
- [Design latency based traffic routing across regions](05_Design_latency_based_traffic_routing_across_regions.md)
- [Design anycast DNS for global load balancing](06_Design_anycast_DNS_for_global_load_balancing.md)
- [Design blue-green deployment strategies for platform services](07_Design_blue-green_deployment_strategies_for_platform_services.md)
- [Design canary release patterns for platform toggles](08_Design_canary_release_patterns_for_platform_toggles.md)
- [Design feature flags and kill-switches for developer platforms](09_Design_feature_flags_and_kill-switches_for_developer_platforms.md)
- [Design infrastructure as code pipelines for platforms](10_Design_infrastructure_as_code_pipelines_for_platforms.md)
- [Design secret management and rotation for platforms](11_Design_secret_management_and_rotation_for_platforms.md)
- [Design observability and telemetry for distributed platforms](12_Design_observability_and_telemetry_for_distributed_platforms.md)
- [Design cost monitoring and allocation for cloud platforms](13_Design_cost_monitoring_and_allocation_for_cloud_platforms.md)
- [Design CI CD pipelines for platform teams](14_Design_CI_CD_pipelines_for_platform_teams.md)
- [Design environment promotion workflows dev staging prod](15_Design_environment_promotion_workflows_dev_staging_prod.md)
- [Design self-service developer portals](16_Design_self-service_developer_portals.md)
- [Design API lifecycle management for internal platforms](17_Design_API_lifecycle_management_for_internal_platforms.md)
- [Design quota and rate limiting frameworks](18_Design_quota_and_rate_limiting_frameworks.md)
- [Design service level objectives for platform services](19_Design_service_level_objectives_for_platform_services.md)
- [Design multi-region control plane](20_Design_multi-region_control_plane.md)

## Fast cheat sheet
- Split control plane from data plane; cache last-known-good in data plane.
- Versioned config + validation + canary + auto-rollback.
- Multi-tenant by default: RBAC, quotas, audit, isolation.
- Measure convergence, SLOs, error budget, and rollout health.
