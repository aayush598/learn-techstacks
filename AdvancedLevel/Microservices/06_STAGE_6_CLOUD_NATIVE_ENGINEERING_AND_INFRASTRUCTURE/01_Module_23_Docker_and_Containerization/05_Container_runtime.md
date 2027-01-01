# Container runtime

> **Container runtime** · Module 23 — Docker and Containerization

## The idea in plain words
A container runtime is the low-level software that pulls/extracts images, sets up namespaces and cgroups, mounts layers, and starts/stops containers on a host.

## Why you care
Docker isn't a monolith — it delegates to a runtime (containerd / CRI-O) and a low-level OCI runtime (runc). Understanding the stack helps debug Kubernetes (`containerd` vs `docker`), security, and performance.

## The stack
1. **High-level / image & daemon:** Docker Engine, containerd, Podman (image management, APIs).
2. **OCI runtime spec:** standard for config + lifecycle (`config.json`, `runtime-spec`).
3. **Low-level runtime:** `runc` (creates namespaces/cgroups, execs PID 1); alternatives `crun` (faster C), `youki` (Rust), `kata`/`firecracker` (VM-based isolation).
4. **CRI:** Kubernetes talks to `containerd` or `CRI-O` via the Container Runtime Interface.

## Picture the flow
```text
kubectl/kubelet --CRI--> containerd / CRI-O --OCI--> runc --kernel namespaces+cgroups--> container
   Docker Engine also sits on containerd
```

## A concrete example
In a Kubernetes cluster using containerd, `ctr -n k8s.io containers ls` shows the same containers as `crictl ps`; `docker` is not even installed on the nodes.

## Common mistakes
- Assuming Kubernetes needs Docker Engine (since K8s 1.24 the dockershim was removed; containerd/CRI-O directly).
- Confusing runc (per-container process creation) with containerd (daemon managing images/lifecycle).
- Ignoring runtime choice for security (runc shares kernel; Kata/Firecracker add a VM boundary).

## What to watch (metrics)
- Container start latency, runtime errors, image-pull time, CRI/containerd health, OCI spec compliance.

## 30-second interview answer
"The container runtime stack is kubelet → CRI (containerd/CRI-O) → OCI low-level runtime (runc/crun) → kernel namespaces/cgroups; Docker Engine itself sits on containerd. Runtime choice also sets the isolation level (runc vs microVM runtimes like Kata/Firecracker)."
