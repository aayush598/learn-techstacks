# ARP

> **ARP** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
ARP (Address Resolution Protocol) finds the MAC address that corresponds to an IPv4 address on the local network. IP says "deliver to 10.0.1.30"; ARP answers "which Ethernet NIC owns that IP?"

## Why you care
Without ARP, a host cannot frame an IP packet for the local wire. ARP caches also explain "it worked until the IP moved" outages, and ARP spoofing is a classic local-network attack.

## How it works, step by step
1. Host checks its ARP cache for the target IP's MAC.
2. On a miss, it broadcasts an ARP request: "Who has 10.0.1.30? Tell 10.0.1.10."
3. The owner replies with its MAC address (unicast).
4. The requester caches `IP -> MAC` for a short TTL and sends the frame.
5. For remote IPs, ARP resolves the **default gateway's** MAC instead.

## Picture the flow
```text
"Who has 10.0.1.30?" (broadcast) -> 10.0.1.30 replies "I'm aa:bb:cc:dd"
   -> cache 10.0.1.30 -> aa:bb:cc:dd -> Ethernet frame to that MAC
```

## A concrete example
When an instance is replaced and its private IP is reused by a new ENI, stale ARP caches on neighbors briefly send frames to the old MAC until the cache expires or gratuitous ARP updates it.

## Common mistakes
- Treating ARP as a remote protocol — it never crosses a router.
- Ignoring ARP spoofing/poisoning in untrusted networks (mitigate with Dynamic ARP Inspection).
- Expecting instant convergence when an IP fails over between hosts.

## What to watch (metrics)
- ARP cache misses, failed resolutions, gratuitous ARP events, duplicate-IP conflicts.

## 30-second interview answer
"ARP maps an IPv4 address to a MAC address on the local link by broadcasting a request and caching the reply. For off-subnet destinations it resolves the gateway's MAC. IPv6 replaces it with Neighbor Discovery over ICMPv6."
