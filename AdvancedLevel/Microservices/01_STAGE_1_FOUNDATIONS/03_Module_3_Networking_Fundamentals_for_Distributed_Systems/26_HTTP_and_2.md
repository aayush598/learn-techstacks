# HTTP and 2

> **HTTP and 2** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
HTTP/2 keeps the same semantics as HTTP/1.1 (methods, status codes, headers) but changes the wire format to binary frames, multiplexing many streams over one TCP connection and compressing headers with HPACK.

## Why you care
One connection instead of six, lower latency from multiplexing, and far less header overhead — especially for APIs with many small requests and repeated headers (tokens, cookies, user agents).

## How it works, step by step
1. Client negotiates HTTP/2 over TLS via ALPN (`h2`), or over cleartext with prior knowledge (`h2c`).
2. Connection carries bidirectional **streams**, each split into HEADERS and DATA frames with a stream ID.
3. Frames from different streams interleave on one TCP connection (multiplexing).
4. HPACK compresses headers using a shared dynamic table, eliminating repeated header bytes.
5. Streams have priorities and flow control; settings govern max concurrent streams.

## Picture the flow
```text
One TCP+TLS connection
  stream 1: HEADERS+DATA | stream 3: HEADERS+DATA | stream 5: ... (interleaved)
  HPACK index replaces repeated "authorization: Bearer ..." with a tiny integer
```

## A concrete example
A page loading 50 assets opens one HTTP/2 connection instead of six HTTP/1.1 connections, with headers like `cookie` and `user-agent` sent once and referenced by index thereafter.

## Common mistakes
- Assuming HTTP/2 removes TCP head-of-line blocking — packet loss still stalls all streams on the connection.
- Overusing many tiny streams without flow-control awareness.
- Expecting `h2c` on the public internet; browsers require TLS (`h2` via ALPN).

## What to watch (metrics)
- Streams per connection, HPACK compression ratio, `SETTINGS_MAX_CONCURRENT_STREAMS`, HOL stalls on loss.

## 30-second interview answer
"HTTP/2 is binary and multiplexed: many streams share one TCP connection via interleaved frames, and HPACK compresses headers. It removes HTTP-level HOL blocking and header bloat, but still inherits TCP's HOL blocking on packet loss — which HTTP/3 fixes with QUIC."
