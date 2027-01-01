# Idle timeout

> **Idle timeout** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
An idle timeout closes a connection (or drops a request) after a period with no activity. Load balancers, proxies, firewalls, and databases all use it to reclaim resources from connections that are open but unused.

## Why you care
Idle timeouts explain mysterious "connection reset by peer" errors on pooled connections: a LB silently drops a socket that was idle longer than its limit, and the client's first reuse fails. Aligning client keepalive with idle timeouts prevents this.

## How it works, step by step
1. A connection is established; a timer tracks time since the last byte in either direction.
2. If traffic flows, the idle timer resets.
3. If silence exceeds the configured idle timeout, the intermediary (LB/NAT/firewall) closes or forgets the connection — often without sending FIN.
4. The client reuses the stale socket and gets a reset or write error.
5. Mitigations: client keepalive pings shorter than the idle timeout, or discarding connections older than the limit.

## Picture the flow
```text
Pooled conn idle -> NAT/LB idle timeout expires (silent drop)
   -> client reuses conn -> RST / timeout -> must reconnect
   fix: keepalive_interval < idle_timeout < connection_max_age
```

## A concrete example
An AWS NLB idle timeout is 350 s. A DB connection pool with no keepalive leaves a connection idle for 10 minutes; the next query fails until the pool evicts and reconnects.

## Common mistakes
- Ignoring idle timeouts on NAT gateways and load balancers when sizing connection pools.
- Setting client keepalive interval longer than the intermediary's idle timeout.
- Assuming a silent drop sends a FIN — often it does not, so detection requires a probe or timeout.

## What to watch (metrics)
- Idle connection age, stale-connection reset rate, keepalive success rate,NAT/LB idle timeout settings.

## 30-second interview answer
"An idle timeout lets intermediaries close connections with no traffic to free state. Silent drops break pooled connections on reuse, so I keep client keepalives and max connection age shorter than the lowest idle timeout in the path."
