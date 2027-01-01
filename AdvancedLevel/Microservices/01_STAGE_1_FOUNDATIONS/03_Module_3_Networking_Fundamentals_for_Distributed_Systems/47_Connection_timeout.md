# Connection timeout

> **Connection timeout** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
A connection timeout is the maximum time a client waits to establish a TCP (and TLS) connection before giving up. It bounds how long you wait for DNS + TCP handshake + TLS handshake to complete.

## Why you care
Too long and a dead backend hangs your callers; too short and normal SSL/handshake bursts across regions cause false failures. It is the first of several distinct timeout layers every client should set.

## How it works, step by step
1. Client initiates connect() to the resolved IP:port.
2. A timer starts covering name resolution, SYN/SYN-ACK/ACK, and TLS handshake.
3. If the connection is established in time, the timer clears and request/response begins.
4. If it expires, the client aborts with a connect/timeout error and may retry (only if safe/idempotent).
5. Typical values: 1–3 s within a region, tuned higher for distant or TLS-heavy paths.

## Picture the flow
```text
connect() [DNS + TCP handshake + TLS] -> within connect_timeout?
   yes: proceed to send request | no: abort (connection timeout)
```

## A concrete example
A black-holed IP (firewall DROP instead of REJECT) causes SYN retransmits until connect_timeout fires at 2 s; a REJECT would fail instantly with ECONNREFUSED.

## Common mistakes
- Setting no connect timeout (OS default can be ~2 minutes).
- Using one giant timeout for connect + read, so a stalled connect eats the whole budget.
- Retrying non-idempotent POSTs on connection timeout when the server may have already processed them.

## What to watch (metrics)
- Connection timeout rate, connect latency p99, SYN retransmits, errors by remote host.

## 30-second interview answer
"A connection timeout bounds DNS + TCP + TLS setup before any request bytes are sent. I set it separately from read/write timeouts, tune it to the path's handshake RTT, and only retry on connect timeout when the operation is idempotent."
