# TCP connection termination

> **TCP connection termination** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
TCP closes a connection with a four-way FIN/ACK exchange so both sides agree no more data will be sent, then waits in `TIME_WAIT` to catch stray late packets.

## Why you care
Under high connection churn, sockets stuck in `TIME_WAIT` can exhaust ephemeral ports or memory on a busy server. Understanding teardown helps you debug port exhaustion and prefer keep-alive/pooling.

## How it works, step by step
1. Side A sends `FIN`; it enters `FIN_WAIT_1` and stops sending data.
2. Side B replies `ACK` and enters `CLOSE_WAIT` (it may still finish sending data).
3. When B is done, it sends its own `FIN` (`LAST_ACK`).
4. A replies `ACK` and enters `TIME_WAIT` (usually 2×MSL, ~60s) before full close.
5. Either side can also abort immediately with `RST`.

## Picture the flow
```text
A --FIN--> B      (A: FIN_WAIT_1)
A <--ACK-- B      (B: CLOSE_WAIT)
A <--FIN-- B      (B: LAST_ACK)
A --ACK--> B      (A: TIME_WAIT -> CLOSED)
```

## A concrete example
A load balancer opening a fresh TCP connection to a backend for every request can accumulate tens of thousands of `TIME_WAIT` sockets on the LB; enabling HTTP keep-alive reuses connections instead.

## Common mistakes
- Assuming FIN means immediate resource release — `TIME_WAIT` lingers.
- Ignoring `CLOSE_WAIT` buildup, which usually means the app forgot to close sockets.
- Confusing graceful FIN with abrupt RST on timeouts/crashes.

## What to watch (metrics)
- Socket counts by state (`TIME_WAIT`, `CLOSE_WAIT`), ephemeral port usage, RST rate.

## 30-second interview answer
"TCP closes with four messages — FIN/ACK each way — plus a `TIME_WAIT` period to let delayed packets expire and ensure the final ACK arrives. High connection churn fills `TIME_WAIT` and ephemeral ports, so keep-alive and pooling are important."
