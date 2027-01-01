# DNS based service discovery

> **DNS based service discovery** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
DNS-based service discovery resolves a service name to the current IPs of its healthy instances using standard DNS records (A/AAAA/SRV), so clients find instances without a bespoke registry client.

## Why you care
It is simple and universally supported (every language and OS has DNS), and cloud load balancers and Kubernetes Services use it heavily. The trade-off is coarse health awareness and TTL-bound update speed.

## How it works, step by step
1. Each service gets a name like `orders.default.svc.cluster.local`.
2. A DNS server (e.g. CoreDNS in Kubernetes, Route 53 in AWS) maintains the mapping to healthy endpoints.
3. Clients resolve the name; the answer may return multiple IPs for client-side balancing.
4. TTL controls how quickly clients see instance changes after scale-up/down.
5. Health checks remove failing endpoints from the answer set.

## Picture the flow
```text
Client -> resolve "orders.prod.internal" -> [10.0.2.11, 10.0.2.12, 10.0.2.13]
   -> pick one IP -> connect (TTL decides how soon changes are seen)
```

## A concrete example
Kubernetes gives each Service a DNS name resolving to its ClusterIP; headless Services instead return the Pod IPs directly so clients can discover individual replicas.

## Common mistakes
- Setting a long TTL so dead IPs stay in client caches during an outage.
- Depending on DNS for rapid failover without health checks or short TTLs.
- Client libraries caching DNS forever (e.g. old JVM settings).

## What to watch (metrics)
- DNS lookup latency, stale-IP connection errors, TTL vs deploy frequency, NXDOMAIN rate.

## 30-second interview answer
"DNS discovery maps service names to instance IPs via A/SRV records with health checks and TTL-based caching. It is simple and universal, but TTL and client cache behavior bound how fast clients react to topology changes."
