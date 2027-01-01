# DNS and DNS resolution

> **DNS and DNS resolution** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
DNS is the internet's phone book: it translates human-readable names like `api.shop.com` into IP addresses so clients know where to connect. Resolution walks through resolvers and authoritative servers until it gets an answer.

## Why you care
Every service call starts with a name lookup. DNS latency, caching, and failures directly affect availability — a bad DNS record or expired TTL can take down a service even when all servers are healthy.

## How it works, step by step
1. Client asks its **stub resolver** (OS) for `api.shop.com`.
2. Recursive resolver checks its cache; on a miss it queries the root (`.`).
3. Root refers to the TLD (`.com`), which refers to the authoritative nameserver for `shop.com`.
4. Authoritative server returns the A/AAAA record (or CNAME chain) with a TTL.
5. Resolver caches the answer and returns the IP to the client.

## Picture the flow
```text
Client -> Stub -> Recursive Resolver (cache?) -> Root -> TLD -> Authoritative
       -> A/AAAA + TTL -> cached -> Client connects to IP
```

## A concrete example
`api.shop.com CNAME lb.us-east.elb.amazonaws.com A 54.20.1.5`. The client resolves the CNAME chain and connects to `54.20.1.5`, caching the result for the TTL.

## Common mistakes
- Setting TTL too high (slow failover) or too low (DNS server overload).
- CNAME at the apex/root where other records must coexist.
- Ignoring that DNS load-balances only by returning multiple IPs; it does not detect unhealthy endpoints.

## What to watch (metrics)
- DNS lookup latency (p99), NXDOMAIN rate, cache hit ratio, TTL distribution.

## 30-second interview answer
"DNS maps names to IPs via a hierarchy — root, TLD, authoritative — with a recursive resolver caching results for the record's TTL. In distributed systems I treat DNS as a discovery and failover lever, tuning TTL against failover speed and query load."
