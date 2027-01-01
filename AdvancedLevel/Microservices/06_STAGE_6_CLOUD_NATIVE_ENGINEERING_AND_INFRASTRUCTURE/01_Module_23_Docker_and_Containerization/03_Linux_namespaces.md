# Linux namespaces

> **Linux namespaces** · Module 23 — Docker and Containerization

## The idea in plain words
Linux namespaces partition kernel resources so each container sees its own isolated view of the system — its own processes, network interfaces, mounts, hostnames, and users — while sharing one kernel.

## Why you care
Namespaces are the isolation primitive underneath containers. Knowing which namespace does what lets you reason about container networking, PID 1, filesystem views, and security.

## Key namespace types
1. **pid:** isolated process tree (container sees PID 1 = its entrypoint).
2. **net:** own interfaces, IPs, ports, routing table, firewall rules.
3. **mnt:** own mount points / filesystem tree.
4. **uts:** own hostname and domain name.
5. **ipc:** own IPC (shared memory, semaphores, message queues).
6. **user:** maps container UIDs/GIDs to host UIDs (rootless containers, `userns-remap`).
7. **cgroup:** isolates the cgroup hierarchy view.

## Picture the flow
```text
Host kernel -> [pid ns + net ns + mnt ns + uts + ipc + user ns] = container A
            -> [pid ns + net ns + mnt ns + uts + ipc + user ns] = container B
   (shared kernel, private views)
```

## A concrete example
Two containers both run nginx on port 80 with hostname `web` — each has its own `net` and `uts` namespace, so there's no conflict; host port publishing maps external traffic to each.

## Common mistakes
- Assuming namespace isolation equals VM security (shared kernel still a boundary risk).
- Running `--pid=host` or `--network=host` without understanding it breaks isolation.
- Not using user namespaces, so container root == host root if a breakout occurs.

## What to watch (metrics)
- Namespace sharing flags (`--network`, `--pid`, `--ipc`), use of user namespaces, privilege/escalation alerts.

## 30-second interview answer
"Namespaces are the kernel feature that gives each container a private view of PIDs, network, mounts, hostname, IPC, and users while sharing one kernel — the core isolation mechanism behind Docker; user namespaces add UID remapping for safer rootless operation."
