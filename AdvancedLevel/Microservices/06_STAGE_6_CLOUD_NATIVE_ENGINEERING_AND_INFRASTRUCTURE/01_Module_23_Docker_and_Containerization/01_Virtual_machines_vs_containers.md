# Virtual machines vs containers

> **Virtual machines vs containers** · Module 23 — Docker and Containerization

## The idea in plain words
A VM virtualizes hardware and runs a full guest OS; a container virtualizes the OS and shares the host kernel, isolating processes with namespaces and cgroups. Containers are lighter and faster; VMs give stronger isolation.

## Why you care
Choosing the right unit affects density, startup time, security boundaries, and portability. Containers dominate microservices for fast scaling; VMs (or microVMs like Firecracker) are chosen when strong tenant isolation is needed.

## Key differences
| Aspect | VM | Container |
|--------|----|-----------|
| Isolation | Hardware + full guest OS | OS-level (shared kernel) |
| Boot time | Seconds to minutes | Milliseconds to seconds |
| Size | GBs | MBs |
| Overhead | Hypervisor + guest OS | Near-native |
| Security boundary | Strong (separate kernel) | Weaker (shared kernel) |
| Portability | Image (large) | OCI image (small) |

## Picture the flow
```text
VM:      Host -> Hypervisor -> [Guest OS + App] | [Guest OS + App]
Container: Host OS + Kernel -> [App + libs] | [App + libs] (isolated by namespaces/cgroups)
```

## A concrete example
A CI job spins up 20 containerized test services in seconds on one host; a multi-tenant SaaS with untrusted code runs each customer in a Firecracker microVM for kernel-level isolation.

## Common mistakes
- Assuming containers are as isolated as VMs (shared kernel → kernel exploit escapes).
- Running different OS kernels in containers (Linux containers need a Linux kernel; Windows containers need Windows).
- Treating containers as lightweight VMs and stuffing multiple processes/state into them.

## What to watch (metrics)
- Boot/startup time, density (containers vs VMs per host), isolation requirements, image size.

## 30-second interview answer
"VMs virtualize hardware with a full guest OS for strong isolation but GB images and slow boots; containers share the host kernel using namespaces/cgroups, so they're MB-sized and start in seconds. I pick containers for microservices density and microVMs/VMs for untrusted multi-tenant isolation."
