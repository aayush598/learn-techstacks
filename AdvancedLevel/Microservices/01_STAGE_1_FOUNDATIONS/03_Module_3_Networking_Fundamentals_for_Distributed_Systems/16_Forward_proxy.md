# Forward proxy

> **Forward proxy** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
A forward proxy sits in front of clients and makes outbound requests on their behalf. The destination sees the proxy's identity, not the client's. It is used for egress control, caching, auditing, and policy enforcement.

## Why you care (senior lens)
Enterprises use forward proxies to control which external services workloads can reach, to inject credentials, to audit egress, and to manage outbound IPs. In cloud-native systems, egress gateways and proxy allowlists solve similar problems.

## How it works, step by step
1. Client is configured to use proxy (explicit) or traffic is intercepted (transparent).
2. Client sends request to proxy; proxy authenticates client/policy.
3. Proxy checks allowlist/denylist, rate limits, logs request.
4. Proxy opens connection to destination and forwards request/response.
5. Proxy may cache responses or rewrite headers.

## Picture the flow
```mermaid
flowchart TD
  N440cf5a10a["Internal service"]
  N9a0daa6129["Egress Proxy (allowlist: api.stripe.com)"]
  N5506a2fe25["Stripe API"]
  N929f53c00e["Egress Proxy"]
  Ned81869774["unknown host =&gt; denied/logged"]
  N440cf5a10a --> N9a0daa6129
  N9a0daa6129 --> N5506a2fe25
  N5506a2fe25 --> N440cf5a10a
  N440cf5a10a --> N929f53c00e
  N929f53c00e --> Ned81869774
```

## A concrete example
A locked-down payments worker cannot reach the internet directly. It calls Stripe through a forward proxy with an allowlist and static egress IPs. Security audits egress logs; finance shares the static IP with Stripe for allowlisting.

## Design decisions and trade-offs
- Use explicit allowlists for sensitive egress.
- Centralize TLS inspection only with legal/privacy review.
- Provide HA proxies and clear failover behavior.
- Log destination, SNI/host, bytes, and decision for audits.

## Common mistakes (and how to avoid them)
- Transparent proxy breaking TLS/SNI unexpectedly.
- Single proxy bottleneck/SPOF.
- Over-broad allowlists defeating purpose.
- No logs, so egress incidents are invisible.
- Forgetting DNS path control (DNS exfiltration).

## Production checklist
- Define SLOs/alerts for forward proxy signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Allowed/denied egress requests by destination.
- Proxy latency/error rate.
- Connection count/saturation.
- Top destinations and unusual egress volume.

## Senior-level interview answer
"A forward proxy controls outbound access on behalf of clients. I use it for allowlisted egress, auditing, and stable outbound identity. Senior engineers pair it with DNS controls, least-privilege network rules, and HA design so egress policy doesn't become an outage source."

## Quick self-check
- Can I draw the forward proxy path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
