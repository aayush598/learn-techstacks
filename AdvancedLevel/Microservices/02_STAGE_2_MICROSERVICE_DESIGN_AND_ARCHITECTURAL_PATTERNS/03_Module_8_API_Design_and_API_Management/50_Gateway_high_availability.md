# Gateway high availability

> **Gateway high availability** · Module 8 — API Design and API Management

## The idea in plain words
Gateway high availability means the API gateway stays reachable and functional despite instance, AZ, or control-plane failures — because it is the single entry point, its downtime is total API downtime.

## Why you care
The gateway is on every request path, making it a potential single point of failure and capacity ceiling. Designing it for HA (multi-instance, multi-AZ, stateless, health-checked) is non-negotiable for production.

## How to achieve it
1. **Stateless data plane:** run many identical gateway instances behind an L4/L7 LB, no local request state.
2. **Multi-AZ / multi-region:** spread instances across zones/regions with Anycast/global DNS failover.
3. **Health checks + fast ejection:** remove unhealthy instances automatically; keep enough N+1 capacity to absorb a zone loss.
4. **Separate control plane:** data plane keeps routing cached traffic even if the config/control plane is down (fail-static).
5. **Capacity headroom & autoscale:** scale on RPS/CPU/connections with burst margin.
6. **Rate-limit store HA:** replicated Redis or local+global hybrid so auth/quota doesn't become a SPOF.

## Picture the flow
```text
Clients -> Global LB / Anycast -> [AZ-A gateways] [AZ-B gateways] [AZ-C gateways]
   data plane serves cached config even if control plane fails (fail-static)
```

## A concrete example
Envoy instances run in three AZs; when a config push fails, they keep serving the last valid configuration (fail-static), and losing one AZ leaves N+1 capacity to handle the traffic.

## Common mistakes
- Single gateway instance or single AZ.
- Data plane depending on a synchronous call to the control plane or Redis on every request.
- No capacity headroom for AZ loss or traffic spikes.

## What to watch (metrics)
- Gateway availability/SLO, healthy instance count per AZ, config-push failure rate, data-plane error rate, capacity headroom.

## 30-second interview answer
"I make the gateway data plane stateless and multi-AZ behind a load balancer with N+1 capacity, keep control-plane config cached (fail-static) so config outages don't drop traffic, and make any auth/quota store highly available."
