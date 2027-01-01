# Container networking

> **Container networking** · Module 23 — Docker and Containerization

## The idea in plain words
Container networking gives isolated containers private `net` namespaces that can talk to each other and the outside world via virtual Ethernet pairs, bridges, NAT, and user-defined networks with built-in DNS.

## Why you care
Service-to-service communication, port publishing, DNS, and network policies all depend on how container networking is wired — and misconfigurations cause "can't reach service" or exposed-port security issues.

## How it works
1. Each container gets a virtual interface (`veth`) in its own `net` namespace, attached to a bridge (e.g. `docker0` or user-defined bridge).
2. Containers on the same user-defined bridge resolve each other by **name** via embedded DNS.
3. **Published ports (`-p host:container`)** use NAT (`iptables`/`nftables`) to map host port → container IP:port.
4. Outbound internet uses NAT via the host; `--network=host` shares the host namespace (no isolation); `--network=none` isolates.
5. In Kubernetes, CNI plugins (Calico, Cilium, flannel) implement pod networking and NetworkPolicies.

## Picture the flow
```text
Host port 8080 --NAT--> bridge (docker0) --veth--> container A (172.17.0.2:80)
   container A <--DNS "container B"--> container B (same user-defined bridge)
```

## A concrete example
`docker network create app-net` then `docker run --network app-net --name api ...` and `--name db ...`; `api` connects to `db:5432` via Docker's embedded DNS without knowing IPs.

## Common mistakes
- Using the default bridge (no name DNS, less isolation) instead of a user-defined network.
- Publishing ports to `0.0.0.0` on public hosts (exposes service; bind to `127.0.0.1` or internal network).
- Assuming container IPs are stable (they change on restart; use names/services).

## What to watch (metrics)
- Network latency/throughput, DNS resolution failures, port-binding conflicts, dropped packets/NAT conntrack saturation.

## 30-second interview answer
"Containers get a private net namespace with a veth on a bridge; user-defined networks provide embedded DNS by container name, published ports use NAT, and CNI extends this in Kubernetes. I use named networks, avoid publishing to 0.0.0.0 unnecessarily, and never rely on container IPs."
