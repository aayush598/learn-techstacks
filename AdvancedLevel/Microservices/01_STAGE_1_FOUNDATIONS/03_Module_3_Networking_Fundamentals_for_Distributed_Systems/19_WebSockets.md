# WebSockets

> **WebSockets** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
WebSockets provide a persistent, full-duplex connection over a single TCP connection, allowing client and server to send messages anytime after handshake.

## Why you care (senior lens)
They're useful for chat, live dashboards, multiplayer, collaborative editing, and notifications where low-latency bidirectional updates matter. They add stateful connection management challenges at scale.

## How it works, step by step
1. Client sends HTTP Upgrade request to WebSocket.
2. Server accepts (101 Switching Protocols).
3. Connection stays open; both sides send frames asynchronously.
4. Heartbeats/pings detect dead connections.
5. Load balancer/proxy must support sticky/connection-aware routing.
6. Scale with connection limits, pub/sub backplane, and reconnect logic.

## Picture the flow
```mermaid
flowchart TD
  N577d706882["Client"]
  N91975c8a6d["HTTP GET /ws Upgrade: websocket"]
  N9aa1b03934["Server"]
  Naf816bbd39["101 Switching Protocols"]
  N74a496519d["Client &lt;"]
  N684e8624f8["Server: message frames (bidirectional)"]
  Nc0b5082b92["Ping/Pong keeps alive; reconnect on drop"]
  N577d706882 --> N91975c8a6d
  N91975c8a6d --> N9aa1b03934
  N9aa1b03934 --> Naf816bbd39
  Naf816bbd39 --> N74a496519d
  N74a496519d --> N684e8624f8
  N684e8624f8 --> Nc0b5082b92
```

## A concrete example
A trading dashboard uses WebSockets to push price updates every 100ms. HTTP polling caused high latency and load. With WebSockets, server pushes only changes. They add Redis pub/sub to broadcast across instances and use exponential backoff reconnect on mobile networks.

## Design decisions and trade-offs
- Use WebSockets when true bidirectional low-latency is needed; otherwise SSE/polling may be simpler.
- Implement heartbeats, backpressure, and reconnect with jitter.
- Authenticate on connect and revalidate as needed.
- Plan horizontal scaling (sticky or shared pub/sub).

## Common mistakes (and how to avoid them)
- Using WebSockets for simple request/response.
- No heartbeat; dead connections consume resources.
- No reconnect/backoff strategy on clients.
- Stateful connections without scaling plan.
- Missing authz per message/channel.

## Production checklist
- Define SLOs/alerts for websockets signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Active connections, connection churn.
- Message rate/latency, dropped messages.
- Reconnect rate, heartbeat timeout rate.
- Memory/FD usage per node.

## Senior-level interview answer
"WebSockets enable full-duplex real-time communication after an HTTP upgrade. I use them when server push and low latency are required, and I design for reconnects, heartbeats, auth, and horizontal scaling via pub/sub. Senior engineers watch connection density and failure recovery because stateful realtime systems fail differently than stateless HTTP."

## Quick self-check
- Can I draw the websockets path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
