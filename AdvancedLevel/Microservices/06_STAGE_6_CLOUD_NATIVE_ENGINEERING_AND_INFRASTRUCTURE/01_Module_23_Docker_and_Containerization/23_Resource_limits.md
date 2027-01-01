# Resource limits

> **Resource limits** · Module 23 — Docker and Containerization

## The idea in plain words
Resource limits cap how much CPU, memory, I/O, and process count a container may use, preventing one container from starving the host or neighbors.

## Why you care
Without limits, a memory leak or CPU spike in one container can OOM-kill or slow down the entire node and all co-located services. Limits also let schedulers (Kubernetes) pack workloads predictably.

## Common limits
1. **Memory (`--memory`):** hard cap; exceeding it triggers OOM kill. Set `requests` ≈ typical usage, `limits` with headroom (JVM native/metaspace, buffers).
2. **CPU (`--cpus`, `--cpu-shares`, `--cpuset`):** quota (hard cap in cores) vs shares (relative weight under contention) vs pinning.
3. **PIDs (`--pids-limit`):** caps forks (fork-bomb protection).
4. **I/O (`--blkio-weight`, `--device-read-bps`):** block I/O throttling.

## Picture the flow
```text
Host -> cgroups -> container (memory.max=512M, cpu.max=1.5 cores, pids.max=100)
   memory breach -> OOM kill | CPU over quota -> throttled | pids over -> fork fails
```

## A concrete example
`docker run --memory=512m --memory-swap=512m --cpus=1 --pids-limit=200 app` bounds memory (no swap), CPU to 1 core, and 200 processes.

## Common mistakes
- Setting memory limit equal to JVM `-Xmx` (no room for heap overhead/native → OOM kill).
- Setting CPU limits too low → constant throttling and p99 latency spikes (many teams omit CPU limits, using requests only).
- No PID limit → fork bomb exhausts host PIDs.

## What to watch (metrics)
- Memory usage vs limit, OOM kill count, CPU throttled time %, pids current vs limit, throttling-induced latency.

## 30-second interview answer
"I set memory limits with headroom for runtime overhead, CPU requests/limits tuned to avoid throttling (often requests-only for latency-sensitive workloads), and a pids-limit, then watch OOM kills and CPU throttling to adjust."
