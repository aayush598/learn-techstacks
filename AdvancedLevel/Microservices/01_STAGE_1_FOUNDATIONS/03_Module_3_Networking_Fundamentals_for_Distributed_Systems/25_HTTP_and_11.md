# HTTP and 1.1

> **HTTP and 1.1** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
HTTP/1.1 is the classic text-based request/response protocol on the web. A client sends a method, path, headers, and optional body; a server replies with a status code, headers, and body over TCP.

## Why you care
It is still everywhere (APIs, debugging with `curl`, proxies). Knowing its limits — one response at a time per connection, repeated headers, no header compression — explains why HTTP/2 and HTTP/3 exist.

## How it works, step by step
1. Client opens (or reuses) a TCP connection.
2. Client sends a textual request: method + path + `Host` + headers + body.
3. Server parses it, runs application logic, and returns status + headers + body.
4. With `Connection: keep-alive` (default in 1.1), the same connection handles another request in order.
5. Chunked transfer encoding streams the response body without knowing length up front.

## Picture the flow
```text
TCP -> "GET /orders/42 HTTP/1.1\r\nHost: api.shop.com\r\n..."
   -> "HTTP/1.1 200 OK\r\nContent-Type: application/json\r\n...{...}"
   -> next request on same conn (sequential)
```

## A concrete example
`curl -v https://api.shop.com/orders/42` shows the literal HTTP/1.1 request and response lines, headers, and status — the simplest way to debug an API contract.

## Common mistakes
- Forgetting `Host` is required in HTTP/1.1 (enables virtual hosting).
- Assuming parallel requests on one HTTP/1.1 connection — they are serialized; browsers open multiple connections (6 per host).
- Not setting `Content-Length` or chunked encoding correctly, causing hangs.

## What to watch (metrics)
- Requests per connection, connection churn, bytes of header overhead, 4xx/5xx by status.

## 30-second interview answer
"HTTP/1.1 is a text-based, sequential request/response protocol over TCP with persistent connections and chunked encoding. Its limits — no multiplexing and repeated uncompressed headers — motivated HTTP/2's binary frames and HTTP/3's QUIC transport."
