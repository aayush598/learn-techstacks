# Server Sent Events

> **Server Sent Events** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Server-Sent Events (SSE) is a simple way for a server to push a stream of text updates to a browser over one long-lived HTTP connection. It is one-way: server → client only.

## Why you care
For live feeds, notifications, progress bars, and dashboards where the client only needs to receive updates, SSE is far simpler than WebSockets: it uses plain HTTP, works through proxies, and has built-in automatic reconnect with `Last-Event-ID`.

## How it works, step by step
1. Client opens `GET /events` with `Accept: text/event-stream`.
2. Server responds `200 OK`, `Content-Type: text/event-stream`, and keeps the connection open.
3. Server writes events as `data: ...\n\n`, optionally with `id:` and `event:`.
4. Browser's `EventSource` dispatches each event to JS handlers.
5. On disconnect, `EventSource` reconnects automatically and sends `Last-Event-ID` for catch-up.

## Picture the flow
```text
Browser EventSource -> GET /events (text/event-stream)
   <- data: {"price": 102}\n\n
   <- id: 42\nevent: update\ndata: {...}\n\n   (one-way stream)
```

## A concrete example
A live score board streams `event: score\ndata: {"home":2,"away":1}` to all viewers over SSE; a reconnecting client resumes from its last event ID.

## Common mistakes
- Using SSE when the client needs to send frequent upstream messages (use WebSockets instead).
- Letting idle proxy timeouts kill the stream (send periodic comment heartbeats `: keepalive\n\n`).
- Opening too many SSE connections per browser origin (HTTP/1.1 limits 6 per host; HTTP/2 lifts this).

## What to watch (metrics)
- Active streams, reconnect rate, event delivery latency, proxy idle disconnects, buffer memory.

## 30-second interview answer
"SSE is a one-way server-to-client event stream over plain HTTP `text/event-stream`, with native `EventSource` auto-reconnect and `Last-Event-ID` catch-up. I pick it over WebSockets when communication is purely downstream and simplicity matters."
