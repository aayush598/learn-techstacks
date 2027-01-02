# Cluster security

> **Cluster management** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
Cluster security Hardens the control plane, node configuration, and workload runtime to protect the Kubernetes environment from unauthorized access, privilege escalation, and data exfiltration.

## Why you care
The cluster is the foundation of all workloads; a compromised control plane or node can give an attacker root access to every pod, steal secrets, or pivot to other systems.

## Control plane hardening
- **API server:** bind to localhost or internal IP only, use TLS with strong cipher suites, enable request filtering, disable `anonymous-auth`, use admission webhooks to reject insecure objects.
- **etcd:** enable encryption at rest (KMS), restrict client certs, run etcd over TLS, back up regularly, run at least 3 nodes across AZs.
- **Scheduler/Controller‑manager:** run with least privilege, avoid hosting user workloads on control‑plane nodes.

## Node hardening
- Run Linux with latest security patches, disable unnecessary kernel modules, use `seccomp`/`AppArmor`/SELinux profiles.
- Use `runtime/default` seccomp profile for containers, drop all capabilities (`--cap-drop=ALL`), set `runAsNonRoot: true`.
- Protect the `docker.sock` or containerd socket; never mount it into app containers.
- Node‑level firewall (iptables/nftables) to limit inbound traffic.

## Workload/runtime security
- Images: minimal/pinned/distroless, signed (cosign), scanned for CVEs, no shells.
- Runtime: `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, capabilities dropped, seccomp profile.
- Secrets: encryption at rest, external secret managers, short‑lived dynamic credentials.
- Network: default‑deny NetworkPolicies, mTLS between services, service mesh (Istio/Linkerd) for zero‑trust.

## Picture the flow
```text
Secure API -> authenticated users -> admission webhooks -> etcd (encrypted) -> kubelet -> containers (seccomp, caps, non-root)
   -> NetworkPolicies -> mTLS/service mesh -> egress/ingress gateways
```

## A concrete example
A cluster runs with API server behind an internal load balancer, TLS with mutual auth, etcd encrypted via AWS KMS, nodes run with `seccomp=RuntimeDefault`, `capabilities: Drop ALL`, and all workloads use read‑only rootfs and external‑secrets sync from HashiCorp Vault.

## Common mistakes
- Exposing the API server publicly without RBAC or TLS.
- Running etcd without encryption at rest or without regular backups.
- Using `--privileged` or default capabilities for app containers.
- Storing plaintext secrets in Git or Docker images.

## What to watch (metrics)
- API server audit event count, etcd encryption status, secret‑access audit events, OOMScoreAdj, runtime security profile violations, NetworkPolicy deny counts.

## 30-second interview answer
"I harden the API server (TLS, RBAC, anonym‑auth off), encrypt etcd with KMS, run nodes with seccomp/capability drops and non‑root, enforce NetworkPolicies and mTLS, and scan images — defense in depth across the full stack."
