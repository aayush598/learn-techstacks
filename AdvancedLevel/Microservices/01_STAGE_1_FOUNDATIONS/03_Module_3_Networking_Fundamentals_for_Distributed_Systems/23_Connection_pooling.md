# Connection pooling

> **Connection pooling** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Connection pooling keeps a set of already-open connections ready to reuse instead of opening and closing a new one for every request. It avoids paying repeated TCP handshakes, TLS negotiation, and slow start.

## Why you care
Creating a connection costs an RTT (plus TLS), consumes ephemeral ports, and adds `TIME_WAIT` sockets. Pooling cuts latency dramatically and protects databases and backends from connection storms.

## How it works, step by step
1. On startup (or lazily), the client opens a number of connections to a backend.
2. A request borrows an idle connection from the pool.
3. After the response, the connection is returned and marked idle (not closed).
4. The pool enforces min/max size, idle timeout, and max lifetime.
5. Health checks evict stale or broken connections; overflow requests wait or fail fast.

## Picture the flow
```text
Request -> Borrow idle conn -> Send over existing TCP+TLS -> Return to pool
        (skip SYN/SYN-ACK/ACK + TLS handshake on every request)
```

## A concrete example
A service making 1,000 calls/sec to a database over a 5 ms RTT: without pooling that is 5 s of pure handshake time per second; with a 50-connection pool, handshakes happen rarely and p99 latency drops.

## Common mistakes
- Pool too small (requests queue, tail latency spikes) or too large (backend exhausted, memory wasted).
- Letting idle connections outlive NAT or firewall timeouts, so the first reuse fails.
- Pooling per request instead of per application lifetime.

## What to watch (metrics)
- Active/idle connection count, borrow wait time, connection acquire errors, evictions.

## 30-second interview answer
"Connection pooling reuses established TCP/TLS connections, avoiding handshake RTT, TLS cost, and `TIME_WAIT` churn. I tune min/max pool size, idle timeout, and max lifetime against backend limits and NAT timeouts, and watch borrow wait time."
