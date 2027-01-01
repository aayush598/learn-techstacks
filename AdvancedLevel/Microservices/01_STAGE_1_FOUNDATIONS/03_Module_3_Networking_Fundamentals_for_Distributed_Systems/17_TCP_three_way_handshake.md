# TCP three-way handshake

> **TCP three-way handshake** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Before sending data, TCP opens a connection with a three-message exchange — SYN, SYN-ACK, ACK — so both sides agree on initial sequence numbers and buffer readiness.

## Why you care
The handshake costs one full round-trip (RTT) before any application bytes flow. Across regions that latency is real, which is why connection pooling and TLS 1.3 / QUIC (0-RTT/1-RTT) matter so much.

## How it works, step by step
1. **Client → Server `SYN`:** includes client's initial sequence number `x` and supported options (MSS, window scale, SACK).
2. **Server → Client `SYN-ACK`:** acknowledges `x+1` and sends its own initial sequence number `y`.
3. **Client → Server `ACK`:** acknowledges `y+1`; connection is now `ESTABLISHED`.
4. Application data can now be sent; each side tracks sequence and ack numbers.

## Picture the flow
```text
Client                    Server
  |---- SYN (seq=x) ------>|
  |<--- SYN-ACK (seq=y, ack=x+1) ---|
  |---- ACK (ack=y+1) ---->|
  |=== ESTABLISHED, data flows ===|
```

## A concrete example
A service calling another across 80 ms RTT spends ~80 ms in the handshake alone before the first HTTP byte. Reusing a pooled connection avoids paying that on every request.

## Common mistakes
- Counting handshake cost as zero when budgeting latency.
- Forgetting SYN flood attacks: servers reserve state on SYN, mitigated by SYN cookies.
- Treating a half-open connection as healthy without keepalive or timeouts.

## What to watch (metrics)
- Connection setup time (SYN to ESTABLISHED), SYN retransmits, SYN backlog overflows.

## 30-second interview answer
"TCP opens with SYN, SYN-ACK, ACK to exchange initial sequence numbers and capabilities, costing one RTT before data flows. That is why I pool connections and care about RTT between regions; SYN floods are mitigated with SYN cookies."
