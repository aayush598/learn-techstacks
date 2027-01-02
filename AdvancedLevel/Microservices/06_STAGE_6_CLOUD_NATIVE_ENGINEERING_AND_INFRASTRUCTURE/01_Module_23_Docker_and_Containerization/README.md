# Module 23 — Docker and Containerization

> Senior-level, fast-learning notes on container fundamentals, images, runtime, security, and production operations.

## Topics
- [Virtual machines vs containers](01_Virtual_machines_vs_containers.md)
- [Container fundamentals](02_Container_fundamentals.md)
- [Linux namespaces](03_Linux_namespaces.md)
- [Linux cgroups](04_Linux_cgroups.md)
- [Container runtime](05_Container_runtime.md)
- [Docker architecture](06_Docker_architecture.md)
- [Docker Engine](07_Docker_Engine.md)
- [Docker images](08_Docker_images.md)
- [Image layers](09_Image_layers.md)
- [Union filesystems](10_Union_filesystems.md)
- [Dockerfile](11_Dockerfile.md)
- [Multi stage builds](12_Multi_stage_builds.md)
- [Build cache](13_Build_cache.md)
- [Container networking](14_Container_networking.md)
- [Container storage](15_Container_storage.md)
- [Volumes](16_Volumes.md)
- [Bind mounts](17_Bind_mounts.md)
- [Container security](18_Container_security.md)
- [Image scanning](19_Image_scanning.md)
- [Image signing](20_Image_signing.md)
- [Registry management](21_Registry_management.md)
- [Container lifecycle](22_Container_lifecycle.md)
- [Resource limits](23_Resource_limits.md)
- [Container health checks](24_Container_health_checks.md)
- [Distroless images](25_Distroless_images.md)
- [Container optimization](26_Container_optimization.md)

## Fast cheat sheet
- Containers = process isolation + resource limits + packaged filesystem.
- Secure defaults: non-root, minimal caps, no baked secrets, pinned images.
- Debug path: build -> image -> runtime -> cgroups/namespaces -> network/storage.
