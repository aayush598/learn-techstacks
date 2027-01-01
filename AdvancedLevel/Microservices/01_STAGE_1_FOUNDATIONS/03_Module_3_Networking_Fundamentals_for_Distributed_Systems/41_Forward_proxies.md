# Forward proxies

> **Forward proxies** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
A forward proxy sits in front of *clients* and sends their requests to the internet on their behalf. Clients configure the proxy, and destinations see the proxy's IP instead of the client's.

## Why you care
Forward proxies provide outbound egress control, caching, content filtering, and IP anonymization (corporate gateways, NAT egress, scraping/aggregation). They are the mirror image of reverse proxies, which sit in front of servers.

## How it works, step by step
1. Client is configured to send requests to the proxy (explicitly or via PAC/WPAD).
2. Client sends an absolute-form request (`GET http://example.com/...`) or connects via `CONNECT` for HTTPS.
3. Proxy checks policy (allow/deny domain, auth), optionally caches the response.
4. Proxy opens a connection to the destination and relays bytes back to the client.
5. For HTTPS `CONNECT`, the proxy tunnels TLS without seeing the encrypted payload.

## Picture the flow
```text
Client -> [Forward Proxy: policy, auth, cache, egress IP] -> Internet site
   <- response via proxy (site sees proxy IP, not client)
```

## A concrete example
A corporate network forces all employee web traffic through a forward proxy that blocks social media, logs destinations, and caches common downloads.

## Common mistakes
- Confusing forward proxy (client-side) with reverse proxy (server-side).
- Assuming a forward proxy can inspect HTTPS content — plain `CONNECT` tunnels are opaque without TLS interception.
- Ignoring proxy authentication and egress IP allow-listing with external partners.

## What to watch (metrics)
- Denied requests, cache hit ratio, egress bandwidth, proxy latency, concurrent tunnels.

## 30-second interview answer
"A forward proxy acts on behalf of clients, controlling and anonymizing outbound traffic; destinations see the proxy IP. It handles allow-lists, caching, and egress policy, and for HTTPS it usually tunnels via CONNECT. A reverse proxy does the opposite, protecting servers."
