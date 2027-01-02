# Design blue‑green deployment strategies for platform services

> **Design blue‑green deployment strategies for platform services** · Module 45 — Infrastructure and Developer Platform Systems

## The idea in plain words
Blue‑green deployment maintains two identical production environments: “blue” (current) and “green” (new). Traffic is switched from blue to green once the new version is verified, allowing instant rollback if issues appear.

## Why you care
Platform teams need to release new features, config changes, or container images without downtime and with a safety net; blue‑green provides a deterministic cutover and a one‑click rollback, minimizing risk to end users.

## Key components
1. **Environment isolation:** blue and green environments run on separate infrastructure (different Kubernetes namespaces, separate clusters, or different VM/ECS groups) so they don’t share state.
2. **Traffic router:** a global load balancer, DNS, or service mesh switch that directs 100% of traffic to blue, then gradually shifts to green.
3. **Health checks:** automated checks (readiness probes, synthetic transactions) verify green is healthy before full cutover.
4. **Rollback mechanism:** switching traffic back from green to blue is immediate; the previous blue environment is kept warm or destroyed after a validation window.
5. **Data migration strategy:** if the deployment includes database changes, use separate data migration steps (dual‑write, feature flags, or schema‑forward/backward compatible migrations) so blue and green can read/write safely.

## Picture the flow
```text
Blue environment (v1) ← Traffic ← Global LB
   Green environment (v2) ← Traffic switch ← Health check passes → 100% traffic → Blue kept as rollback
```

## A concrete example
A platform team runs `blue` Kubernetes namespace with v1 of the checkout service and `green` namespace with v2; after `kubectl patch ingress --type=json` to shift the `checkout` DNS from blue to green, all traffic goes to v2; if 5xx spikes, a single `patch` reverts DNS to blue.

## Common mistakes
- Not keeping the blue environment warm, so rollout takes minutes instead of seconds.
- Skipping health checks on green, leading to users hitting bugs.
- Forgetting to sync databases/configs between blue and green, causing data inconsistency.

## What to watch (metrics)
- Cutover time, green‑environment error rate during cutover, rollback latency, database sync lag, feature‑flag adoption rate.

## 30-second interview answer
"A blue‑green deployment keeps two identical production environments and switches traffic from blue to green after health validation; I keep blue warm, automate health‑check‑gated cutover, and roll back with a single DNS/config change if needed."
