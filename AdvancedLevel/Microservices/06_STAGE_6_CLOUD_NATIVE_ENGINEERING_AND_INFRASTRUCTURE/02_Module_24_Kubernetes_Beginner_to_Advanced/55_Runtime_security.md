# Runtime security

> **Cluster management** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
Runtime security protects running containers and pods from exploits, misuse, and lateral movement while they are executing, building on top of image hardening and node‑level hardening.

## Why you care
A compromised pod can escape its container, read host secrets, or pivot to other pods; runtime security monitors, restricts, and responds at the moment of execution.

## Key controls
1. **seccomp profiles:** kernel syscall filtering (runtime/default is recommended; custom profiles for strict workloads).
2. **Capability dropping:** `--cap-drop=ALL` and only add needed ones (`NET_RAW`, `CHOWN`).
3. **readOnlyRootFilesystem:** prevents containers from writing to their own rootfs; any write copy‑ups to a tmpfs or volume.
4. **AllowPrivilegeEscalation:** `false` prevents `setuid`/`setgid` and privileged system calls.
5. **AppArmor/SELinux:** mandatory access control labels for file access.
6. **Runtime audit:** audit logs for execve, chmod, chown, file access beyond the container rootfs.
7. **Pod Security Standards (PSS) / OPA Gatekeeper:** declarative policies that admit or reject pods based on these controls.

## Picture the flow
```text
Pod spec: seccomp: RuntimeDefault, capabilities: Drop ALL, readOnlyRootFilesystem: true, allowPrivilegeEscalation: false
   -> kernel enforces syscall blocking, cap restrictions, no writes to rootfs
   -> OPA/Gatekeeper validates at admission; runtime observes violations
```

## A concrete example
A data‑processing pod with `securityContext: { seccompProfile: { type: RuntimeDefault }, capabilities: { drop: ["ALL"] }, readOnlyRootFilesystem: true, allowPrivilegeEscalation: false }`; even if an attacker gains code execution, they cannot run `sudo`, mount host files, or write to the root filesystem.

## Common mistakes
- Omitting seccomp/capabilities/readOnlyRootFilesystem (container has full host access).
- Setting `allowPrivilegeEscalation: true` without a legitimate need (enables privilege escalation attacks).
- Relying solely on podSecurityPolicy without runtime enforcement (admission may reject, but already‑running pods remain vulnerable).

## What to watch (metrics)
- Admission denial count for PSS violations, runtime syscall blocking events, capability usage, OOM kills, container restarts from security policies.

## 30-second interview answer
"I enforce seccomp, capability dropping, read‑only rootfs, and no‑privilege‑escalation at pod spec level; I complement this with OPA/Gatekeeper policies and runtime audit logs so that even if an attacker gains code execution, their impact is contained."
