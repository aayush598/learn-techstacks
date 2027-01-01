# TCP keepalive

> **TCP keepalive** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
TCP keepalive is a low-frequency probe that checks whether a seemingly idle connection is still alive, so half-open connections (where the peer vanished without a FIN) get cleaned up.

## Why you care
A crashed instance or silently dropped NAT mapping can leave a connection looking established forever. Keepalive, together with application-level heartbeats and read timeouts, detects dead peers and frees resources.

## How it works, step by step
1. After an idle period (`tcp_keepalive_time`, often 2 hours by default), the stack sends a keepalive probe.
2. If the peer ACKs, the connection is healthy; the timer resets.
3. If no reply, probes repeat at `tcp_keepalive_intvl` up to `tcp_keepalive_probes` times.
4. After all probes fail, the socket is marked dead and closed with an error.
5. Application protocols (HTTP/2 ping, gRPC keepalive) often use shorter, explicit intervals.

## Picture the flow
```text
Idle connection -> send keepalive probe after idle_time
   -> ACK: alive, reset timer | no ACK after N probes: close as dead
```

## A concrete example
A NAT gateway expires an idle 350s mapping without telling either side. With default 2-hour TCP keepalive, the client keeps writing into a black hole until keepalive or an application timeout finally fires.

## Common mistakes
- Relying on default 2-hour keepalive for availability detection — far too slow.
- Setting keepalive too aggressive on many connections, wasting packets and waking peers.
- Confusing TCP keepalive with HTTP keep-alive (connection reuse) — they are different things.

## What to watch (metrics)
- Half-open connection count, keepalive probe failures, idle connection age, NAT idle timeout.

## 30-second interview answer
"TCP keepalive periodically probes idle connections to detect half-open peers that disappeared without a FIN. Defaults are usually ~2 hours, so production systems tune it or use application-level heartbeats and read timeouts for faster detection."
