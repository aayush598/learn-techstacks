# Configuration consistency

> **Configuration consistency** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
Configuration consistency ensures all instances of a service (and related services) agree on the same config version at the same time, avoiding split-brain behavior from mixed versions.

## Why you care
During a rollout or partial failure, if some instances use `v41` and others `v42`, requests hitting different pods behave differently — causing intermittent bugs, protocol mismatches, and confusing incidents that are hard to reproduce.

## Why it breaks and how to ensure it
1. **Partial rollouts:** only some instances received the change — use staged but bounded rollout windows.
2. **Jitter/polling skew:** clients refresh at different times — bounded convergence time.
3. **Atomic multi-key updates:** deliver related settings as one versioned bundle, never key-by-key.
4. **Version skew awareness:** expose active config version per instance and alert on spread.
5. **Compatibility:** use expand-then-contract for schema/protocol changes so old and new versions interoperate during transition.
6. **Consensus-backed stores:** etcd/Consul/ZooKeeper use consensus (Raft/Zab) so readers see a consistent ordered history.

## Picture the flow
```text
Versioned bundle v42 -> staged rollout (bounded window) -> all instances converge
   -> active version exposed + skew alert; expand-then-contract for compatibility
```

## A concrete example
Changing a message format is done in two deploys: first accept both formats (expand), roll out all producers/consumers, then remove the old format (contract) — so mixed versions never break decoding.

## Common mistakes
- Updating related keys one at a time, so instances briefly see inconsistent combinations.
- Assuming a rollout completed without verifying version convergence.
- Making incompatible changes that break old/new instances coexisting mid-rollout.

## What to watch (metrics)
- Config-version skew across fleet, convergence time, mixed-version error rate.

## 30-second interview answer
"I keep consistency by shipping config as atomic versioned bundles, bounding rollout/convergence windows, exposing each instance's active version to alert on skew, and using expand-then-contract for incompatible changes so mixed versions interoperate."
