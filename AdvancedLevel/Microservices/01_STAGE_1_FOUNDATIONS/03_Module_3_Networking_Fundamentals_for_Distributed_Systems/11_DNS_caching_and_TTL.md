# DNS caching and TTL

> **DNS caching and TTL** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
DNS caching stores lookup results so repeated requests skip the full resolution path. TTL (Time To Live) is how many seconds a resolver may keep an answer before re-checking the authoritative server.

## Why you care
TTL is a direct trade-off between speed and failover agility. A long TTL caches well but delays IP changes during an outage; a short TTL enables fast failover but raises query volume and latency.

## How it works, step by step
1. Authoritative server attaches a TTL to each record (e.g. `300` seconds).
2. Recursive resolvers cache the record until the TTL expires.
3. Stub resolvers (OS, browser, JVM, containers) add their own caches.
4. Negative answers (NXDOMAIN) get their own TTL from SOA minimum.
5. When TTL expires, the next lookup refreshes from upstream.

## Picture the flow
```text
Query -> Resolver cache fresh? -> yes: return cached IP
                              -> no: query authoritative -> cache for TTL -> return
```

## A concrete example
During an AZ evacuation you change the load balancer IP. With TTL `300s`, some clients keep hitting the old IP for up to 5 minutes; lowering TTL to `30s` cuts that window but multiplies DNS queries by ~10x.

## Common mistakes
- Forgetting that client-side caches (JVM `networkaddress.cache.ttl`, browsers) ignore short DNS TTLs unless configured.
- Assuming TTL guarantees instant failover — resolvers may serve stale records.
- Setting TTL=0 in production and overwhelming authoritative servers.

## What to watch (metrics)
- Query rate per record, cache hit ratio, and time to converge after a record change.

## 30-second interview answer
"TTL tells resolvers how long a DNS answer can be cached. Higher TTL reduces latency and query load but slows failover when an IP changes; lower TTL speeds failover at the cost of more lookups. I tune TTL per record based on how often its target changes."
