# QUIC

> **QUIC** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
QUIC is a transport protocol built on UDP that integrates TLS 1.3 encryption, multiplexed streams, and per-stream loss recovery into one handshake. It is the foundation of HTTP/3.

## Why you care
QUIC reduces connection latency (1-RTT, 0-RTT on resumption), removes TCP head-of-line blocking, and survives IP changes via Connection IDs — big wins for mobile clients and lossy links.

## How it works, step by step
1. QUIC packet includes a Connection ID so the connection is not bound to IP/port.
2. The initial handshake piggybacks TLS 1.3 → encryption + transport setup in 1 RTT.
3. Multiple bidirectional/unidirectional streams multiplex with independent sequence spaces.
4. Each stream retransmits only its own lost packets; a loss in one does not block others.
5. Congestion control (CUBIC/BBR) operates at the connection level; 0-RTT resumption reuses cached secrets.

## Picture the flow
```text
UDP -> QUIC (Connection ID, TLS 1.3 built-in, per-stream frames)
   -> Stream A loss: only A retransmits; Stream B keeps flowing
   -> IP change: same Connection ID keeps connection alive
```

## A concrete example
A video call over QUIC keeps streaming when the user switches networks because the Connection ID persists, and a lost audio packet does not stall the video stream.

## Common mistakes
- Treating QUIC as "unreliable UDP" — it provides reliable, ordered streams per stream.
- Allowing 0-RTT on non-idempotent operations without replay protection.
- Blocking UDP/443 in corporate firewalls, forcing fallback to TCP.

## What to watch (metrics)
- Handshake RTT, 0-RTT success rate, packet/stream loss recovery time, connection migration count, UDP reachability.

## 30-second interview answer
"QUIC is a UDP-based transport that embeds TLS 1.3, supports 1-RTT/0-RTT handshakes, multiplexes independently reliable streams (no TCP HOL blocking), and identifies connections by ID so they survive IP changes. HTTP/3 is HTTP over QUIC."
