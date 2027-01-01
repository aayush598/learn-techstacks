# Ethernet and IP addressing

> **Ethernet and IP addressing** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Ethernet uses MAC addresses to deliver frames on one local network, while IP uses IP addresses to deliver packets across different networks. MAC gets you to the next device on the wire; IP gets you across the internet.

## Why you care
When two services in the same VPC cannot talk, you need to know whether the problem is local delivery (MAC/switch/VLAN) or routing (IP/subnet/gateway). ARP connects the two.

## How it works, step by step
1. Each NIC has a burn-in **MAC address** (e.g. `3c:22:fb:...`), unique on its local link.
2. Ethernet switches learn which MAC lives on which port and forward frames only there.
3. Each host has an **IP address** (e.g. `10.0.1.25`) identifying its network and host.
4. To send to an IP on the same subnet, the host uses ARP to find the target MAC.
5. To send to a different subnet, it sends the frame to the default gateway's MAC.

## Picture the flow
```text
IP packet -> is target IP local?
   yes -> ARP for target MAC -> switch -> target NIC
   no  -> ARP for gateway MAC -> router -> next network
```

## A concrete example
`10.0.1.25` wants to reach `10.0.1.30` (same `/24`). It broadcasts "who has 10.0.1.30?", gets `aa:bb:...`, and sends an Ethernet frame directly. To reach `8.8.8.8`, it frames the packet to the gateway's MAC instead.

## Common mistakes
- Trying to route by MAC address across the internet — MACs are link-local only.
- Assuming IP and MAC map one-to-one; containers, NAT, and virtual IPs break that.
- Forgetting that switches work at Layer 2 and routers at Layer 3.

## What to watch (metrics)
- ARP failures and unresolved neighbor entries.
- Switch port errors, collisions/drops, and gateway reachability.

## 30-second interview answer
"Ethernet delivers frames within a local link using MAC addresses learned by switches; IP delivers packets end-to-end across networks using hierarchical addresses and routers. ARP bridges them by resolving the next-hop IP to a MAC on the local segment."
