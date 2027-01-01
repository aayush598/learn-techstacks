# DHCP

> **DHCP** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
DHCP automatically gives a device an IP address, subnet mask, default gateway, and DNS servers when it joins a network. Without it, every machine would need manual network setup.

## Why you care
Laptops, VMs, and ephemeral nodes rely on DHCP to get on the network. In cloud VPCs DHCP is built in for private IPs, while servers that must keep stable addresses (load balancers, databases) usually get fixed or reserved IPs instead.

## How it works, step by step
1. **Discover:** the new device broadcasts `DHCPDISCOVER` on the local link.
2. **Offer:** DHCP servers reply with a candidate IP and config (`DHCPOFFER`).
3. **Request:** the device broadcasts `DHCPREQUEST` accepting one offer.
4. **Acknowledge:** the server confirms and records the lease (`DHCPACK`).
5. The lease has a timer; the client renews before expiry or loses the address.

## Picture the flow
```text
Client: DISCOVER -> Server: OFFER -> Client: REQUEST -> Server: ACK
       (lease with IP, mask, gateway, DNS, renewal timer)
```

## A concrete example
A laptop joins office Wi-Fi, broadcasts a discover, receives `192.168.10.42/24`, gateway `192.168.10.1`, DNS `192.168.10.53`, and a 24-hour lease.

## Common mistakes
- DHCP server exhaustion (no free IPs in the pool) blocking new nodes.
- Duplicate static IPs colliding with the DHCP pool.
- Very long leases delaying reclamation in dynamic environments.

## What to watch (metrics)
- Pool utilization and remaining free addresses.
- DHCPDISCOVER-to-ACK latency and NAK/duplicate-IP counts.

## 30-second interview answer
"DHCP assigns IP and network config automatically through a four-step DORA exchange — Discover, Offer, Request, Acknowledge — with a time-bounded lease. I use it for dynamic clients and reserve fixed IPs for stable infrastructure like load balancers and databases."
