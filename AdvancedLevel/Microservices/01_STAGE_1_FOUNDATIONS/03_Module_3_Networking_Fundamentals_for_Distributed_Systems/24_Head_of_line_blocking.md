# Head of line blocking

> **Head of line blocking** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Head-of-line (HOL) blocking happens when one stalled or lost item at the front of a queue delays everything behind it, even if those later items are ready.

## Why you care
It is why a single lost TCP packet can stall many HTTP/2 streams on one connection, and why HTTP/3 moved to QUIC to eliminate transport-level HOL blocking across independent streams.

## How it works, step by step
1. Multiple logical streams share one ordered transport (e.g. many HTTP/2 requests over one TCP connection).
2. TCP delivers bytes strictly in order; a lost segment for stream A must be retransmitted first.
3. Bytes for streams B and C that already arrived sit in the buffer waiting behind A's gap.
4. All streams pause until the missing segment is recovered — transport-level HOL blocking.
5. QUIC/HTTP/3 gives each stream its own reliability, so loss in A does not block B or C.

## Picture the flow
```text
TCP + HTTP/2: [A lost] -> B, C ready but stuck -> wait for A retransmit
QUIC + HTTP/3: [A lost] -> A waits, B and C continue independently
```

## A concrete example
On a lossy mobile network, one dropped packet on an HTTP/2 connection stalls every multiplexed image and API call behind it; HTTP/3 lets unaffected streams finish.

## Common mistakes
- Assuming HTTP/2 multiplexing removes all HOL blocking — it removes HTTP-level but not TCP-level HOL.
- Putting too many unrelated streams on one TCP connection when loss is common.
- Ignoring HOL blocking inside a single server's synchronous request queue.

## What to watch (metrics)
- Retransmission rate, per-stream latency variance, connection-level stalls, p99 vs p50 latency gap.

## 30-second interview answer
"HOL blocking is when one delayed item at the head of an ordered queue stalls everything behind it. HTTP/2 multiplexes over TCP but still suffers TCP-level HOL on packet loss; HTTP/3/QUIC fixes this by making streams independently reliable."
