# DNS resolution

> **Cluster networking** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
DNS resolution in Kubernetes translates service and pod names into IP addresses via CoreDNS, using search domains, Ndots, and forwarders so pods can reach each other and the outside world without hard-coded IPs.

## Why you care
Every intra-cluster call starts with a DNS query; its latency, cache behavior, and domain configuration directly affect application performance and reliability.

## How it works
1. **Base domain:** `cluster.local` (set at cluster creation).
2. **Search list:** `ns.svc.cluster.local`, `svc.cluster.local`, `cluster.local` (from `/etc/resolv.conf` via `ndots`).
3. **Ndots:** controls when the search list is appended; `ndots:5` means only names with ≥5 dots are treated as FQDN (others get search domains prepended).
4. **autopath:** if enabled, omits search list for names that already contain a dot, speeding up external lookups.
5. **Forwarders:** send queries outside the cluster to on-prem or ISP DNS; split-horizon splits internal vs external answers.
6. **Negative caching:** caches NXDOMAIN for a TTL, reducing redundant queries.

## Picture the flow
```text
Pod -> "orders" -> CoreDNS -> search domains -> orders.default.svc.cluster.local -> 10.96.1.20
   external "api.example.com" -> forward to upstream DNS (split-horizon if autopath)
```

## A concrete example
`curl http://api.example.com/` from a pod; if `autopath` is enabled and the name contains a dot, CoreDNS directly forwards to the external DNS resolver without prepending `cluster.local`.

## Common mistakes
- `ndots:5` causing external names with ≤4 dots to be needlessly searched in cluster domains (extra latency, NXDOMAIN storms).
- No `forwardPlugin` / upstream DNS config → all external queries go through cluster DNS, becoming a bottleneck.
- Missing `split horizon` → internal and external names collide, causing resolution failures.

## What to watch (metrics)
- DNS query latency p99, NXDOMAIN rate, cache hit ratio, forwarder failure rate, query volume vs cluster DNS capacity.

## 30-second interview answer
"CoreDNS resolves names using cluster.local base domain, search list, and Ndots to decide when to apply search vs treat as FQDN; autopath and forwarders/upstream DNS handle external lookups. I tune ndots/autopath and split-horizon forwarders to keep external lookups fast and avoid cluster-domain pollution."
