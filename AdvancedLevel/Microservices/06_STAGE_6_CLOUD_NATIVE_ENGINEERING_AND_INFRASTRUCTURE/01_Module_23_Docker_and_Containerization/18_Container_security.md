# Container security

> **Container security** · Module 23 — Docker and Containerization

## The idea in plain words
Container security reduces risk across the whole lifecycle — base images, build, registry, runtime, host kernel, and access — by minimizing privilege and attack surface at each layer.

## Why you care
Containers share the host kernel, so a misconfigured container (root, privileged, host socket) can compromise the host and every other container on it. Security must be layered (defense in depth).

## Controls by layer
1. **Image:** minimal/distroless pinned bases, no shell/package manager, non-root `USER`, no secrets in layers, scan for CVEs, sign & verify.
2. **Build:** pin `FROM` by digest, reproducible builds, isolate build secrets (`--mount=type=secret`), avoid `--privileged`.
3. **Registry:** private registry, authN/Z, image signing (cosign/Notary), admission policy (only trusted images).
4. **Runtime:** drop capabilities (`--cap-drop=ALL`), `no-new-privileges`, read-only rootfs, seccomp/AppArmor/SELinux, user namespaces, resource limits.
5. **Host/daemon:** protect `docker.sock`, minimal host OS, kernel patches, rootless Docker/containerd.
6. **Network:** user-defined networks, default-deny NetworkPolicies, mTLS between services.

## Picture the flow
```text
Pinned minimal image + signed -> registry policy -> runtime (non-root, caps dropped, seccomp, ro-rootfs)
   -> isolated network + limits -> monitored
```

## A concrete example
A production pod runs as UID 10001 with `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, `capabilities: drop ALL`, seccomp `RuntimeDefault`, and an admission controller that rejects unsigned images.

## Common mistakes
- Running as root or `--privileged` "to make it work".
- Mounting `docker.sock` into app containers (host root equivalent).
- Ignoring base-image CVEs or using `:latest` unpinned images.

## What to watch (metrics)
- CVEs by severity, % images signed/pinned, privileged/root container count, admission denials, seccomp violations.

## 30-second interview answer
"I apply defense in depth: minimal pinned/distroless images scanned and signed, non-root runtime with dropped capabilities, read-only rootfs, seccomp/AppArmor, resource limits, protected daemon socket, and admission policy allowing only verified images."
