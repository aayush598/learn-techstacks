# Read timeout

> **Read timeout** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
A read timeout is the maximum time a client waits for the server to send the next byte of a response after the request was sent. It catches a server that accepted the connection but never replies (or stalls mid-reply).

## Why you care
Read timeouts are where most "hanging request" incidents surface — a deadlocked thread, slow query, or overloaded backend leaves the client waiting. Without one, threads and connections leak until the whole service stalls.

## How it works, step by step
1. Client finishes sending the request and starts waiting for response bytes.
2. A read timer resets each time new data arrives (socket idle time), or bounds the entire response depending on the library.
3. If no byte arrives before expiry, the client aborts the call.
4. The client decides whether to fail fast, fall back, or retry (if idempotent and within budget).
5. Set read timeout relative to the backend's p99 work time plus network jitter.

## Picture the flow
```text
Request sent -> wait for response bytes
   -> bytes arrive: reset/idle timer -> keep reading
   -> silence > read_timeout: abort + fail/fallback/retry
```

## A concrete example
A checkout service calls inventory with a 2 s read timeout; a slow DB query makes inventory exceed it, so checkout returns a cached availability estimate instead of hanging.

## Common mistakes
- Confusing per-read idle timeout with total request deadline (a slow trickle can evade an idle timeout).
- Setting read timeout smaller than the backend's real p99, causing self-inflicted failures.
- Retrying a non-idempotent write after a read timeout without knowing if it committed.

## What to watch (metrics)
- Read timeout rate by dependency, response latency p99, in-flight request age, retry amplification.

## 30-second interview answer
"A read timeout bounds how long the client waits for response data after sending a request, protecting against hung backends. I pair it with a total deadline, size it above backend p99, and use idempotency keys before retrying writes on timeout."
