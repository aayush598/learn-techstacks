# IPv4 and IPv6

> **IPv4 and IPv6** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
IPv4 uses 32-bit addresses (about 4.3B) written as dotted quads (10.0.1.5). IPv6 uses 128-bit addresses written in hex (2001:db8::1), providing massive address space and built-in features like SLAAC and simpler header processing.

## Why you care (senior lens)
IPv4 exhaustion drove NAT, complex CIDR planning, and overlapping private ranges—painful in multi-VPC/K8s networking. IPv6 removes address scarcity but adds rollout/dual-stack operational complexity. Senior engineers must design for dual-stack, service discovery, and security parity.

## How it works, step by step
1. IPv4: 32-bit, header includes checksum, TTL, fragmentation by routers (historically); common private ranges 10/8, 172.16/12, 192.168/16.
2. IPv6: 128-bit, fixed 40-byte base header, no header checksum, no router fragmentation (PMTUD required), flow label.
3. Addressing: IPv6 uses SLAAC or DHCPv6; link-local fe80::/10 always present.
4. Dual-stack: host gets both; app/DNS chooses (Happy Eyeballs prefers fastest).
5. Transition: NAT64/DNS64, tunneling (6to4/Teredo legacy), or native dual-stack preferred.
6. Routing and ACLs must be configured for both families.

## Picture the flow
```mermaid
flowchart TD
  N2d476d80c4["Client dual-stack"]
  N7fe6793727["DNS returns A + AAAA"]
  N3c16b26041["Happy Eyeballs tries IPv6 and IPv4"]
  N07bb94262b["connect to whichever succeeds first"]
  N0dbbb3c619["IPv6 packet: (src 2001:db8::a dst 2001:db8::b / TCP 443)"]
  N0a5a1d7ed9["No NAT needed if routable; security via firewall policy, not obscurity"]
  N2d476d80c4 --> N7fe6793727
  N7fe6793727 --> N3c16b26041
  N3c16b26041 --> N07bb94262b
  N07bb94262b --> N0dbbb3c619
  N0dbbb3c619 --> N0a5a1d7ed9
```

## A concrete example
An internal platform enables IPv6 in Kubernetes. Pods get IPv6 addresses, but an old security group only allowed IPv4. Health checks fail only on IPv6 paths. The fix was dual-stack security rules, DNS AAAA records, and load balancer listeners for both families.

## Design decisions and trade-offs
- Use dual-stack for migration; avoid IPv6-only unless all dependencies support it.
- IPv6 needs same firewall controls as IPv4—no NAT is not a security model.
- Prefer native over tunnels; monitor both address families.
- Plan DNS (A/AAAA), cert SANs, and logging format for IPv6.

## Common mistakes (and how to avoid them)
- Assuming IPv6 is 'automatically secure' because no NAT.
- Forgetting AAAA records or ACLs for IPv6, causing mysterious timeouts.
- Hardcoding IPv4 parsing/validation in apps.
- Not testing PMTUD (IPv6 requires it).
- Overlooking IPv6 link-local/extension-header behaviors in firewalls.

## Production checklist
- Define SLOs/alerts for ipv4 and ipv6 signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- % traffic over IPv6 vs IPv4.
- Connection failures by address family.
- DNS A/AAAA response rates and latency.
- Drops due to missing IPv6 security rules/MTU issues.

## Senior-level interview answer
"IPv4 is 32-bit and constrained; IPv6 is 128-bit with a cleaner header and no router fragmentation. In production I prefer dual-stack: publish A and AAAA, enforce equivalent security policy, monitor per-family success rates, and use Happy Eyeballs. The senior concern is operational parity—observability, ACLs, CI tests, and dependency support for both stacks."

## Quick self-check
- Can I draw the ipv4 and ipv6 path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
