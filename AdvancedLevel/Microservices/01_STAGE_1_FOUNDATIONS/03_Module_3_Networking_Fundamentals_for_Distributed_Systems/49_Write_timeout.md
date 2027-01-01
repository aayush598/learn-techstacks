# Write timeout

> **Write timeout** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
A write timeout is the maximum time a client waits to finish sending the request body to the socket before giving up. It fires when the server (or network) stops accepting data — for example, a full receive buffer.

## Why you care
Large uploads or payloads can stall mid-send when a slow receiver's TCP window shrinks to zero. Without a write timeout, the sending thread blocks indefinitely holding memory and a socket.

## How it works, step by step
1. Client begins writing request bytes to the socket.
2. Kernel buffers data and transmits as the receiver advertises window space (`rwnd`).
3. If the receiver stops ACKing or advertises zero window, the send buffer fills and write() blocks.
4. If writing does not complete within write_timeout, the client aborts the request.
5. For small requests that fit in the send buffer, write timeout rarely triggers; it matters for large bodies and slow links.

## Picture the flow
```text
Client write(payload) -> kernel buffer -> receiver rwnd
   -> rwnd=0: writer blocks -> exceeds write_timeout -> abort
```

## A concrete example
Uploading a 200 MB report to an overloaded ingestion service: its receive window collapses, and the uploader's 30 s write timeout aborts instead of hanging forever.

## Common mistakes
- Omitting write timeout on upload paths and leaking connections/goroutines.
- Setting write timeout below the time needed to send the payload over a slow link.
- Retrying a large non-idempotent upload after write timeout without deduplication.

## What to watch (metrics)
- Write timeout rate, zero-window events, upload throughput, blocked writer count.

## 30-second interview answer
"A write timeout caps how long sending a request body can take, protecting against a receiver whose TCP window has closed. It matters most for large uploads; I set it with a total deadline and deduplicate retried uploads."
