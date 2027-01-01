# DNS based discovery

> **DNS based discovery** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
DNS-based discovery uses standard DNS records (A/AAAA/SRV) to map a service name to its current instance IPs, managed by a DNS server that tracks healthy endpoints (e.g. Kubernetes CoreDNS, Route 53).

## Why you care
It is the simplest discovery mechanism — every client stack already speaks DNS — and integrates naturally with cloud load balancers and Kubernetes Services. The main limitations are TTL-bounded update speed and coarse health awareness.

## How it works, step by step
1. A service gets a discoverable name (`orders.prod.svc` or `orders.internal`).
2. The DNS provider maintains records for healthy endpoints, updating them as instances scale or fail.
3. Clients resolve the name; answers may contain multiple IPs for client-side balancing.
4. TTL governs how long resolvers cache the answer before refreshing.
5. Health checks (on the DNS/LB or registry) add/remove IPs from the record set.

## Picture the flow
```text
Instance scale/fail -> DNS record updater (health-aware) -> A/SRV records
   Client -> resolve "orders.prod" -> [IP1, IP2] (cached for TTL) -> connect
```

## A concrete example
Kubernetes CoreDNS resolves `orders.default.svc.cluster.local` to the Service ClusterIP; for a headless Service it returns all ready Pod IPs directly.

## Common mistakes
- Long TTL delaying failover to new IPs after an outage.
- Client libraries caching DNS forever (must respect TTL or configure JVM/browser DNS cache).
- Treating DNS as a fast health-aware LB — it is eventually consistent, not per-request health-aware.

## What to watch (metrics)
- DNS lookup latency, stale-IP connection error rate, TTL vs deploy cadence, NXDOMAIN rate.

## 30-second interview answer
"DNS discovery resolves service names to healthy instance IPs via A/SRV records with a TTL. It is universal and simple, but update speed is bounded by TTL and client caches — so I keep TTLs short for failover-critical names and pair with health-aware LBs."
