# WebSockets

> **WebSockets** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
WebSockets upgrade an HTTP connection into a persistent, full-duplex bidirectional channel so client and server can both send messages at any time without reopening connections.

## Why you care
Chat, live collaboration, trading tickers, and multiplayer games need low-latency push in both directions. WebSockets avoid the overhead and delays of repeated HTTP polling.

## How it works, step by step
1. Client sends an HTTP `GET` with `Upgrade: websocket` and `Sec-WebSocket-Key`.
2. Server replies `101 Switching Protocols` with `Sec-WebSocket-Accept`.
3. The TCP connection stays open and switches to a framed message protocol (text or binary frames).
4. Either side sends frames anytime; frames include masking (client→server), opcode, and length.
5. Close handshake (`Close` frame) terminates cleanly; ping/pong frames act as keepalive.

## Picture the flow
```text
HTTP/1.1 GET + Upgrade: websocket
   -> 101 Switching Protocols
   -> full-duplex frames: client <==> server (no new TCP per message)
```

## A concrete example
A chat app opens one WebSocket per connected user; when a message arrives, the server pushes it instantly over that socket, and heartbeats detect dropped clients.

## Common mistakes
- Assuming WebSockets bypass proxies/load balancers — they need upgrade support and idle-timeout tuning.
- Not handling reconnects with backoff and message replay/idempotency.
- Confusing WebSockets (bidirectional) with SSE (server→client only).

## What to watch (metrics)
- Active sockets, disconnect/reconnect rate, message latency, ping/pong RTT, proxy idle timeouts.

## 30-second interview answer
"WebSockets start as an HTTP upgrade (101) then become a persistent full-duplex framed channel over one TCP connection, ideal for low-latency bidirectional apps like chat. In production I plan for proxy upgrade support, heartbeats, and reconnect/replay logic."
