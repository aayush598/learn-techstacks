# Load balancing at L4 and L7

> **Load balancing at L4 and L7** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
A load balancer spreads traffic across multiple backend instances. L4 (transport) balances by IP and port without inspecting the request; L7 (application) reads HTTP headers, paths, and cookies to make smarter routing decisions.

## Why you care
L4 is fast and protocol-agnostic (great for raw TCP/UDP, databases, gRPC pass-through); L7 enables path/host routing, TLS termination, retries, header-based canaries, and WAF. Most web architectures use both: L4 edge → L7 routing.

## How it works, step by step
1. Client connects to the load balancer's virtual IP/hostname.
2. **L4:** chooses a backend from a pool using hash of src/dst IP+port, least connections, or round-robin; forwards the TCP stream.
3. **L7:** terminates TLS, parses HTTP (host, path, headers), applies rules, then opens/proxies to a chosen backend.
4. Health checks remove unhealthy backends from rotation.
5. Persistence/sticky sessions can pin a client to a backend when needed.

## Picture the flow
```text
L4: client -> [NLB: IP:port hash] -> backend TCP stream (fast, blind)
L7: client -> [ALB: TLS + HTTP route /api -> pool A, /img -> pool B] -> backend
```

## A concrete example
An NLB handles 100k RPS of raw TCP with minimal latency; an ALB behind it terminates TLS and routes `/checkout` to the checkout service and `/api/v2/*` to a canary pool based on a header.

## Common mistakes
- Using L4 when you need path/host routing or header-based canaries.
- Using L7 where ultra-low latency or arbitrary TCP/UDP protocols are required.
- Ignoring health-check tuning, causing flapping or slow failover.

## What to watch (metrics)
- Backend distribution/skew, health-check pass rate, connection errors, p99 added latency, TLS handshake overhead.

## 30-second interview answer
"L4 load balancing forwards TCP/UDP by IP and port with low overhead; L7 terminates TLS and routes on HTTP attributes like host, path, and headers. I use L4 for raw throughput and L7 for smart routing, canaries, and auth."
