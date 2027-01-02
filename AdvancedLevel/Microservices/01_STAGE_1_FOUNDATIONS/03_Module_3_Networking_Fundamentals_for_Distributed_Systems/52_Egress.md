# Egress

> **Egress** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Egress is outbound traffic leaving a workload/network/cluster to external destinations. Egress control determines what external services can be reached and how.

## Why you care (senior lens)
Uncontrolled egress enables data exfiltration, surprise dependencies, and compliance failures. Controlled egress improves security and debuggability.

## How it works, step by step
1. Workload initiates connection to external IP/domain.
2. Traffic passes through egress policy (SG, NAT, proxy, firewall).
3. Policy allows/denies based on destination/identity.
4. Allowed traffic exits via NAT gateway/egress IP.
5. Logs capture destination and outcome.

## Picture the flow
```text
pod -> egress gateway/proxy -> api.stripe.com (allowed)
pod -> unknown-miner.com (denied/logged)
NAT gives stable outbound IP for partner allowlists
```

## A concrete example
After restricting egress, a service broke because it needed a new CA OCSP endpoint. Egress logs showed denied destination. They added allowlist entry through PR and documented dependency.

## Design decisions and trade-offs
- Default-deny egress for sensitive workloads.
- Use allowlists/FQDN policies/proxies.
- Provide stable egress IPs when partners require.
- Log and review egress destinations.

## Common mistakes (and how to avoid them)
- Allow-all egress by default in sensitive envs.
- No DNS/proxy controls.
- No logs for outbound failures.
- Breaking hidden dependencies during lockdown without discovery.

## Production checklist
- Define SLOs/alerts for egress signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Egress denies/allows by destination.
- Unexpected destinations/new domains.
- NAT port usage and errors.
- Data volume to external endpoints.

## Senior-level interview answer
"Egress is outbound traffic to external systems. I control it with allowlists, egress gateways/proxies, and logging. Senior engineers treat egress as a security boundary and dependency inventory mechanism, not just networking."

## Quick self-check
- Can I draw the egress path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
