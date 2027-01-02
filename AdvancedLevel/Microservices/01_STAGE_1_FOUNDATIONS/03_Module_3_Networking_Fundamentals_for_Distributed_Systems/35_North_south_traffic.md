# North-south traffic

> **North-south traffic** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
North-south traffic flows between external clients and the platform (ingress) and from platform to external systems (egress). It crosses trust boundaries.

## Why you care (senior lens)
This is where public exposure, auth, DDoS, TLS termination, API management, and compliance controls live. Strong north-south controls are necessary but not sufficient (east-west also matters).

## How it works, step by step
1. External client request reaches DNS/CDN/WAF/LB.
2. Ingress gateway authenticates/rate-limits/routes request.
3. Response returns to client.
4. Egress traffic from services to external APIs passes through NAT/egress proxy/firewall.
5. Boundary controls log and enforce policy.

## Picture the flow
```text
Internet user -> CDN/WAF -> API Gateway (north-south ingress)
Internal service -> NAT/Egress proxy -> third-party API (north-south egress)
Everything inside cluster is east-west
```

## A concrete example
A public API used WAF + gateway rate limiting + TLS. An internal worker also called an external payment provider; egress was locked down through proxy allowlist with static IPs. This contained both inbound abuse and outbound data exfiltration risk.

## Design decisions and trade-offs
- Terminate TLS at trusted edge; inspect/protect with WAF where needed.
- Use strong auth, quotas, and bot/rate controls at ingress.
- Control egress with allowlists/proxies.
- Centralize logs and audit at boundaries.

## Common mistakes (and how to avoid them)
- No rate limiting/WAF on public endpoints.
- Unrestricted egress from all workloads.
- Trusting inbound headers blindly.
- No DDoS/abuse plan.

## Production checklist
- Define SLOs/alerts for north-south traffic signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Ingress RPS, 4xx/5xx, latency, WAF blocks.
- Egress destinations/volume/denies.
- TLS/cert errors at edge.
- DDoS/bot mitigation events.

## Senior-level interview answer
"North-south traffic crosses the external boundary. I secure ingress with TLS, auth, WAF, and rate limits, and secure egress with allowlists and auditing. Senior engineers design both directions: inbound abuse and outbound exfiltration are equally real."

## Quick self-check
- Can I draw the north-south traffic path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
