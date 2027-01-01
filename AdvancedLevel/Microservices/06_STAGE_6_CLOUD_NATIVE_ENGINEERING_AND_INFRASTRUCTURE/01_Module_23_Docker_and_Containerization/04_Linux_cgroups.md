# Linux cgroups

> **Linux cgroups** · Module 23 — Docker and Containerization

## The idea in plain words
Linux control groups (cgroups) limit, account for, and prioritize a group's use of host resources — CPU, memory, disk I/O, and process count — so one container cannot starve the host or others.

## Why you care
Namespaces isolate *what a container sees*; cgroups cap *what it can consume*. Without cgroups, a memory leak or CPU spin in one container can take down the whole node.

## What cgroups control
1. **Memory:** hard limit (`--memory`), OOM-kill on breach, plus soft limit/reservation.
2. **CPU:** shares/weight (`--cpu-shares`), quota/period (`--cpus`), cpuset pinning.
3. **Block I/O:** read/write bandwidth or IOPS limits/weights.
4. **Pids:** max number of processes/threads (fork-bomb protection).
5. **Accounting:** per-container usage metrics for monitoring and billing.

## Picture the flow
```text
Host resources -> cgroup v2 hierarchy -> container A (cpu.max, memory.max, pids.max)
                                     -> container B (separate limits)
   (breach memory.max -> OOM kill; CPU quota throttles)
```

## A concrete example
`docker run --cpus=1.5 --memory=512m --pids-limit=100 app` caps the container to 1.5 CPUs, 512 MB RAM (OOM-killed if exceeded), and 100 processes.

## Common mistakes
- Setting memory limit too close to JVM heap without headroom for native/metaspace → OOM kills.
- No `pids-limit`, allowing a fork bomb to exhaust host PIDs.
- Confusing CPU shares (relative, only under contention) with CPU quota (hard cap).

## What to watch (metrics)
- Memory usage vs limit, OOM kills, CPU throttling %, pids current vs limit, I/O wait.

## 30-second interview answer
"Cgroups limit and account for CPU, memory, I/O, and PIDs per container, complementing namespaces' visibility isolation; I set hard memory/CPU/PID limits with headroom for runtime overhead and watch for OOM kills and CPU throttling."
