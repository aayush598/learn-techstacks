# TCP and IP model

> **TCP and IP model** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
The TCP/IP model is the practical 4-layer networking model the internet actually runs on: Link, Internet, Transport, and Application. IP handles addressing and routing; TCP handles reliable delivery on top of it.

## Why you care
Every microservice call uses this stack. Knowing that IP can lose, reorder, or duplicate packets while TCP fixes those problems explains why connections stall, retransmit, and need timeouts.

## How it works, step by step
1. **Application layer:** HTTP, gRPC, DNS, TLS produce the message.
2. **Transport layer:** TCP adds ports, sequence numbers, and checksums; UDP adds only ports.
3. **Internet layer:** IP adds source and destination addresses and routes packets hop by hop.
4. **Link layer:** Ethernet/Wi-Fi frames the packet for the local network segment.
5. At the destination, each layer strips its header and passes the payload upward.

## Picture the flow
```text
HTTP/gRPC -> TCP (ports, seq, ack) -> IP (addresses, hops) -> Ethernet (MAC)
                 ... reverse on receiver ...
```

## A concrete example
A browser requests `https://payments.internal:8443/charge`. DNS resolves the name to an IP, TCP opens a connection to port 8443, IP routes each packet through switches and routers, and the response comes back as a stream of ordered bytes.

## Common mistakes
- Thinking IP guarantees delivery — it does not; it is best-effort.
- Confusing TCP's reliability with application-level correctness (you still need idempotency).
- Ignoring that TLS lives between Application and Transport, so the server name is not visible to plain TCP.

## What to watch (metrics)
- Retransmission rate and TCP connection setup time.
- Packet loss and RTT between services.

## 30-second interview answer
"TCP/IP is the real 4-layer internet model — Link, Internet, Transport, Application. IP gives best-effort addressing and routing; TCP sits above it to add reliable, ordered byte streams with flow and congestion control. UDP skips that reliability when latency matters more than perfection."
