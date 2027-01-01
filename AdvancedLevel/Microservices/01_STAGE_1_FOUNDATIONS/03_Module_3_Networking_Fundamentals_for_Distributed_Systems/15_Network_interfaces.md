# Network interfaces

> **Network interfaces** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
A network interface is the software/hardware endpoint a host uses to connect to a network — an Ethernet NIC (`eth0`), loopback (`lo`), virtual interface, or container `veth`. Each interface has its own IP(s), MAC, MTU, and counters.

## Why you care
Inside containers and VMs, interfaces are where IPs, routes, firewalls, and traffic counters actually live. Debugging "my pod cannot reach the service" starts with inspecting interfaces, IPs, and link state.

## How it works, step by step
1. The kernel creates an interface for each NIC or virtual device.
2. You assign IP addresses, subnet mask, and MTU to the interface.
3. Routes point destination ranges out a chosen interface/next hop.
4. The interface maintains RX/TX packet and error counters.
5. Virtual interfaces (veth pairs, bridges, VLAN subinterfaces) connect namespaces and containers.

## Picture the flow
```text
Process socket -> Kernel routing -> Interface (eth0 / veth / lo) -> NIC or virtual peer
```

## A concrete example
A Linux container has `lo` (`127.0.0.1`) and `eth0` (`10.244.1.7`) whose peer `veth` sits in the host's root network namespace and attaches to a bridge — that is how pod traffic leaves the container.

## Common mistakes
- Ignoring loopback when testing "is the server listening?" (binding only to `127.0.0.1` hides it from other hosts).
- MTU mismatch across interfaces causing fragmentation or black-holed packets.
- Reading only interface "up" state and missing RX/TX error or drop counters.

## What to watch (metrics)
- RX/TX errors, drops, overruns, and utilization per interface.
- Link speed/duplex and MTU consistency.

## 30-second interview answer
"A network interface is a host's connection point to a network, holding its IP, MAC, MTU, routes, and packet counters. Containers use virtual interfaces like `veth` pairs attached to bridges; I check interface state and error counters first when traffic fails."
