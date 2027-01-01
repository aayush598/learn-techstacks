# Module 23 — Docker and Containerization

Plain-language, topic-specific notes for all 26 topics. Each file explains the idea with steps, a flow sketch, an example, mistakes, metrics, and a 30-second interview answer. Use this README as a fast checklist and index.

## How to learn this module fastest
Read 01–07 for the foundation (VMs vs containers, namespaces/cgroups, runtime, Docker architecture), 08–13 for images and builds (layers, unionfs, Dockerfile, multi-stage, cache), 14–17 for networking and storage, and 18–26 for security, lifecycle, limits, and optimization.

## Contents
- [01. Virtual machines vs containers](01_Virtual_machines_vs_containers.md) — Full guest OS/hypervisor vs shared kernel; isolation vs density trade-off.
- [02. Container fundamentals](02_Container_fundamentals.md) — Isolated process packaged as an immutable portable OCI image.
- [03. Linux namespaces](03_Linux_namespaces.md) — Kernel feature giving private pid/net/mnt/uts/ipc/user views.
- [04. Linux cgroups](04_Linux_cgroups.md) — Limit/account CPU, memory, I/O, and PIDs per container.
- [05. Container runtime](05_Container_runtime.md) — CRI → containerd/CRI-O → runc/crun stack; OCI spec.
- [06. Docker architecture](06_Docker_architecture.md) — Client → daemon → containerd/runc + registry.
- [07. Docker Engine](07_Docker_Engine.md) — Host daemon building images and managing containers via API.
- [08. Docker images](08_Docker_images.md) — Immutable content-addressed layered templates; tags vs digests.
- [09. Image layers](09_Image_layers.md) — Stacked read-only diffs, caching, copy-on-write, whiteouts.
- [10. Union filesystems](10_Union_filesystems.md) — OverlayFS unions lowerdirs + writable upperdir.
- [11. Dockerfile](11_Dockerfile.md) — Declarative layered build recipe; instructions and best practices.
- [12. Multi-stage builds](12_Multi_stage_builds.md) — Build in heavy stage, ship only artifact in minimal stage.
- [13. Build cache](13_Build_cache.md) — Stable→volatile layer order + BuildKit cache mounts/remote cache.
- [14. Container networking](14_Container_networking.md) — veth/bridge, embedded DNS, NAT port publishing, CNI.
- [15. Container storage](15_Container_storage.md) — Writable layer vs volumes/bind mounts/tmpfs.
- [16. Volumes](16_Volumes.md) — Docker-managed persistent storage independent of container lifecycle.
- [17. Bind mounts](17_Bind_mounts.md) — Host path mapped into container; dev convenience, prod caution.
- [18. Container security](18_Container_security.md) — Defense in depth across image, build, registry, runtime, host.
- [19. Image scanning](19_Image_scanning.md) — CVEs, misconfigs, secrets, SBOM gated in CI/admission.
- [20. Image signing](20_Image_signing.md) — Cryptographic signature/attestation on digest; verify at deploy.
- [21. Registry management](21_Registry_management.md) — OCI distribution, IAM, immutability, replication, retention.
- [22. Container lifecycle](22_Container_lifecycle.md) — Created→running→stopped→removed; graceful SIGTERM drain.
- [23. Resource limits](23_Resource_limits.md) — cgroup caps on memory, CPU, PIDs, I/O; watch OOM/throttling.
- [24. Container health checks](24_Container_health_checks.md) — Periodic probes driving health status and self-healing.
- [25. Distroless images](25_Distroless_images.md) — App + runtime only; no shell/package manager.
- [26. Container optimization](26_Container_optimization.md) — Cut size, build/pull/start time, and resources end to end.

## One-page cheat sheet
- **Isolation:** namespaces = private views; cgroups = resource caps; shared kernel (not VM-level isolation).
- **Stack:** kubelet → CRI → containerd/CRI-O → runc → kernel; Docker Engine sits on containerd.
- **Images:** immutable layers + overlayfs copy-on-write; pin by digest, `.dockerignore`, deps-before-code cache order.
- **State:** use volumes for persistence, never the ephemeral writable layer; bind mounts mainly for dev.
- **Security:** minimal pinned/distroless image, non-root, caps dropped, read-only rootfs, seccomp, scan+sign+verify.
- **Lifecycle:** exec-form PID 1 forwards SIGTERM → fail readiness → drain → exit within grace period.
