# IPv4 and IPv6

> **IPv4 and IPv6** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
IPv4 and IPv6 are the two versions of the Internet Protocol that give every device an address. IPv4 uses 32-bit addresses (~4.3 billion, now exhausted); IPv6 uses 128-bit addresses (effectively unlimited).

## Why you care
Cloud VPCs, container networks, and global services increasingly need IPv6 for scale and to avoid NAT complexity, but most systems still run IPv4 or dual-stack. Misconfigured IPv6 can cause silent connection delays ("happy eyeballs" fallback).

## How it works, step by step
1. **IPv4:** written as four decimal octets (`192.168.1.10`); supports CIDR prefixes like `/24`.
2. **IPv6:** written in hex groups (`2001:db8::1`); `/64` is the usual subnet size.
3. IPv6 removes the need for NAT by giving devices global addresses.
4. IPv6 adds neighbor discovery (replacing ARP) and built-in IPsec support.
5. **Dual-stack** hosts run both; Happy Eyeballs picks whichever connects faster.

## Picture the flow
```text
Dual-stack client -> try IPv6 and IPv4 in parallel -> use first that succeeds
```

## A concrete example
A pod gets `10.244.1.7` (IPv4) and `fd00:10:244::7` (IPv6). A client resolves both A and AAAA records; if IPv6 routing is broken, it falls back to IPv4 after a short timeout.

## Common mistakes
- Enabling AAAA DNS records without working IPv6 routes, causing client timeouts.
- Assuming IPv6 is just "longer IPv4" — no broadcast, no ARP, different ICMP role.
- Running out of private IPv4 space in large VPCs and overlapping with on-prem ranges.

## What to watch (metrics)
- IPv6 vs IPv4 connection success rate and setup latency.
- Address utilization per subnet.

## 30-second interview answer
"IPv4 is 32-bit and scarce, so we use private ranges plus NAT; IPv6 is 128-bit, removing address exhaustion and usually NAT. Most production systems run dual-stack with Happy Eyeballs so a broken IPv6 path falls back cleanly to IPv4."
