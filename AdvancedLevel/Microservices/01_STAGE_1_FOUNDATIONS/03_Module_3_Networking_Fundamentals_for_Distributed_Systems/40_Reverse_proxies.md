# Reverse proxies

> **Reverse proxies** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
A reverse proxy sits in front of backend servers and accepts client requests on their behalf, forwarding them to one or more upstream services and returning the response. Clients think the proxy is the server.

## Why you care
Reverse proxies (Nginx, Envoy, HAProxy) provide TLS termination, path/host routing, load balancing, caching, compression, rate limiting, and a single public entry point while hiding internal topology.

## How it works, step by step
1. Client connects to the proxy's public IP and hostname.
2. Proxy terminates TLS and inspects the HTTP request (Host, path, headers).
3. It selects an upstream by routing rules and load-balancing policy.
4. It forwards the request (often over private networking, adding `X-Forwarded-For`), possibly rewriting headers.
5. Response comes back through the proxy, which may cache, compress, or log it.

## Picture the flow
```text
Client -> [Reverse Proxy: TLS, route, cache, rate limit] -> Upstream A / B / C
   <- response (cached or proxied)
```

## A concrete example
Nginx terminates TLS for `shop.com`, serves static assets from cache, and proxies `/api/*` to `10.0.2.20:8080` while adding `X-Forwarded-Proto: https`.

## Common mistakes
- Forgetting to forward `X-Forwarded-For`/`X-Forwarded-Proto`, so apps see the proxy IP and think requests are HTTP.
- Double-compressing or caching personalized responses (leaking user data).
- Missing health checks and slow upstream timeouts, causing queue buildup.

## What to watch (metrics)
- Upstream response times, cache hit ratio, 502/503/504 rates, active connections, bytes served.

## 30-second interview answer
"A reverse proxy fronts servers, terminating TLS and routing requests by host/path to upstreams with load balancing, caching, and rate limits. It hides internal topology and centralizes cross-cutting HTTP concerns; always propagate forwarded headers correctly."
