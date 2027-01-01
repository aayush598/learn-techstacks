# Long polling

> **Long polling** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Long polling is a push workaround over plain HTTP: the client sends a request and the server holds it open until it has new data (or a timeout), then responds; the client immediately reconnects.

## Why you care
It works everywhere HTTP works (old browsers, strict proxies) without WebSocket upgrade support. It is a useful fallback, but it costs more connections and latency than WebSockets or SSE.

## How it works, step by step
1. Client sends `GET /messages?since=42` with a long client timeout.
2. Server holds the request open, waiting for new data for that client.
3. When data arrives (or server timeout nears), server responds with the new messages.
4. Client processes them and immediately issues the next long poll with an updated cursor.
5. Heartbeats/empty responses prevent proxies from killing idle requests.

## Picture the flow
```text
Client: GET /poll?since=42 --------> (server holds open)
   <-------- 200 [new events] (when available or timeout)
Client: GET /poll?since=50 --------> ...repeat
```

## A concrete example
A legacy dashboard polls `/updates?cursor=99`; the server waits up to 30 s and returns as soon as an update lands, avoiding the constant churn of short 1-second polls.

## Common mistakes
- Letting a request pile up per client on every server instance without shared state, missing updates after reconnect.
- No cursor/sequence, causing duplicate or lost messages.
- Ignoring connection and thread consumption (each pending poll holds server resources).

## What to watch (metrics)
- Number of held-open requests, server thread/FD usage, average wait time, reconnect rate.

## 30-second interview answer
"Long polling holds an HTTP request open until data arrives or a timeout, then the client reconnects with a cursor. It gives near-push behavior through plain HTTP as a WebSocket/SSE fallback, but consumes a connection per waiting client."
