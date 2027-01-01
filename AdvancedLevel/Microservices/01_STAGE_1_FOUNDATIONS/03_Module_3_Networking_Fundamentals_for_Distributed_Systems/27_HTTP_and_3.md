# HTTP and 3

> **HTTP and 3** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
HTTP/3 is the newest HTTP version, running over QUIC (UDP) instead of TCP. It keeps HTTP semantics but moves stream reliability into QUIC so packet loss in one stream no longer stalls the others.

## Why you care
For mobile, cross-region, and lossy networks, HTTP/3 cuts latency: faster connection setup (1-RTT or 0-RTT resumption), no TCP head-of-line blocking, and connection migration when the client's IP changes (Wi-Fi → cellular).

## How it works, step by step
1. Client negotiates `h3` via ALPN over TLS 1.3 on QUIC (UDP port 443).
2. QUIC combines handshake and encryption into 1-RTT; resumption can send data in 0-RTT.
3. Each HTTP stream has independent loss recovery and flow control inside QUIC.
4. Connections are identified by a Connection ID, not IP/port, so they survive network changes.
5. QPACK compresses headers while avoiding HPACK's HOL blocking across streams.

## Picture the flow
```text
HTTP/3 semantics (GET/POST, status, headers)
   -> QPACK header compression
   -> QUIC over UDP (per-stream reliability, 1-RTT/0-RTT, Connection ID migration)
```

## A concrete example
A phone walking from Wi-Fi to 5G keeps its in-flight HTTP/3 download alive because QUIC's Connection ID stays the same even though the source IP changes.

## Common mistakes
- Assuming HTTP/3 requires HTTP/2-style TCP tuning — it runs on UDP, so firewalls must allow UDP/443.
- Enabling 0-RTT for non-idempotent requests (replay risk).
- Expecting universal backend support; many internal service meshes still speak HTTP/1.1 or HTTP/2.

## What to watch (metrics)
- QUIC handshake time, 0-RTT acceptance rate, stream-level loss recovery, migration events, UDP block rate.

## 30-second interview answer
"HTTP/3 runs HTTP semantics over QUIC on UDP, giving 1-RTT/0-RTT setup, independent per-stream reliability that eliminates TCP head-of-line blocking, and connection migration across IP changes. QPACK handles headers without cross-stream HOL."
