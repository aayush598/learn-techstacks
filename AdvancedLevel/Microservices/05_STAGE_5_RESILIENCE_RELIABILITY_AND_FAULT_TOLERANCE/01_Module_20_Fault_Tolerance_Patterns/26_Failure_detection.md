# Failure detection

> **Failure detection** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
Failure detection is the mechanism for deciding that a component is broken — promptly and accurately — so the system can failover, retry, or remove it from rotation.

## Why you care
Detection is a trade-off between **speed** (fail over fast) and **accuracy** (don't cut healthy nodes on a network blip). False positives cause flapping and cascades; false negatives leave traffic hitting dead endpoints.

## Techniques
1. **Timeouts:** no response in time ⇒ likely failure (simple, but can't distinguish slow vs dead).
2. **Heartbeats / TTL leases:** missed check-ins ⇒ suspect (push model).
3. **Active health probes:** HTTP/TCP checks from an observer.
4. **Gossip / SWIM:** distributed probabilistic detection with suspicion levels (scales to large fleets).
5. **Consensus / quorum (Raft/Paxos):** failures decided by majority, avoiding split-brain.
6. **Phi accrual failure detector:** outputs a continuous suspicion score instead of a binary flag, adapting to network conditions.

## Picture the flow
```text
Signals (timeout/heartbeat/probe) -> suspicion score / threshold -> suspect -> confirm -> act
   (fencing before failover; avoid split-brain)
```

## A concrete example
Cassandra/SWIM gossip marks a node `suspect` after missed heartbeats, escalates to `dead` on further misses, and routing shifts away — while phi-accrual adapts thresholds to current jitter.

## Common mistakes
- Binary, single-miss detection (flapping on transient blips).
- Failing over without fencing the old node (split-brain).
- Ignoring network partitions: mistaking "unreachable" for "dead".

## What to watch (metrics)
- Detection time, false-positive/false-negative rate, flapping count, phi/suspicion distribution.

## 30-second interview answer
"Failure detection balances speed vs accuracy using timeouts, heartbeats, active probes, gossip/SWIM, or consensus/quorum — often with suspicion levels like phi-accrual — and always fences before failover to avoid split-brain."
