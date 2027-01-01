# OSI model

> **OSI model** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
The OSI model is a 7-layer map that explains how a message travels from one program to another across a network. Each layer has one job and hands its output to the layer below it.

## Why you care
When a distributed call fails, the OSI model tells you *where* to look: bad cable or Wi-Fi (Layer 1), wrong MAC or switch (Layer 2), wrong IP or route (Layer 3), broken TCP connection (Layer 4), bad HTTP status (Layer 7). It turns "the network is broken" into a precise diagnosis.

## How it works, step by step
1. **Layer 7 — Application:** your app creates data (an HTTP request, a gRPC call).
2. **Layer 6 — Presentation:** formats and encrypts it (JSON, TLS encoding).
3. **Layer 5 — Session:** opens, keeps, and closes the conversation.
4. **Layer 4 — Transport:** splits data into segments, adds ports, uses TCP or UDP.
5. **Layer 3 — Network:** adds source/destination IP, chooses the next hop (router).
6. **Layer 2 — Data Link:** adds MAC addresses for the local segment (switch).
7. **Layer 1 — Physical:** turns bits into electrical, optical, or radio signals.

On the receiver, the layers run in reverse — from signals back up to application data.

## Picture the flow
```text
App data -> [7 Application] -> [6 Presentation] -> [5 Session]
         -> [4 Transport: port + TCP/UDP] -> [3 Network: IP + route]
         -> [2 Data Link: MAC + frame] -> [1 Physical: bits on wire]
         ... receiver unwraps 1 -> 7 ...
```

## A concrete example
You call `GET /orders/42` on `api.shop.com`. Layer 7 builds the HTTP request, Layer 4 wraps it in a TCP segment with destination port 443, Layer 3 adds the server's IP, Layer 2 addresses the next router's MAC, and Layer 1 sends the bits. Your response travels back up the same stack.

## Common mistakes
- Memorizing layer names without knowing which real protocol or device lives at each layer.
- Assuming the model is a strict implementation — TCP/IP is the practical 4-layer model used on the internet.
- Blaming Layer 7 when the real problem is DNS (Layer 7 helper) or a Layer 3 route.

## What to watch (metrics)
- Errors broken down by layer: link errors, packet loss, retransmits, HTTP 5xx.
- Latency added at each hop so you can isolate the slow layer.

## 30-second interview answer
"The OSI model is a 7-layer reference — Physical, Data Link, Network, Transport, Session, Presentation, Application — that separates networking concerns so each layer can change independently. In practice I use it to localize failures: physical/link for NIC and switch, network for IP and routing, transport for TCP/UDP and ports, and application for HTTP, TLS, and DNS."
