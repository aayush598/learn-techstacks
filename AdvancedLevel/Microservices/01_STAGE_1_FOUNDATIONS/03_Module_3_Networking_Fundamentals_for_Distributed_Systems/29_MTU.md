# MTU

> **MTU** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
MTU (Maximum Transmission Unit) is the largest packet/frame payload that can be sent on a link without fragmentation. Common Ethernet MTU is 1500 bytes; tunnels/overlays reduce effective MTU.

## Why you care (senior lens)
MTU mismatches cause fragmentation, drops, or mysterious hangs (especially with PMTUD blackholes). In Kubernetes/overlay networks, MTU is a frequent source of 'small requests work, large payload fails' incidents.

## How it works, step by step
1. Link advertises MTU (e.g., 1500).
2. Sender sends packet up to MTU minus headers.
3. If packet is too large and DF set, router drops and may send ICMP Fragmentation Needed.
4. Path MTU Discovery adjusts sender MSS/packet size.
5. Overlays (VXLAN, IPsec) add headers, reducing usable MTU.

## Picture the flow
```mermaid
flowchart TD
  Ne392ccd00f["Physical MTU 1500"]
  N15c6bb0f9d["VXLAN overhead ~50 bytes =&gt; effective 1450"]
  N57c9da8e59["Pod sends 1500-byte packet DF=1"]
  N31a64f75a4["dropped at tunnel"]
  N1903e084e1["Symptoms: TCP handshake ok, large response hangs"]
  Ne392ccd00f --> N15c6bb0f9d
  N15c6bb0f9d --> N57c9da8e59
  N57c9da8e59 --> N31a64f75a4
  N31a64f75a4 --> N1903e084e1
```

## A concrete example
A service worked for small JSON but hung on large responses after moving to an overlay network. ICMP 'fragmentation needed' was blocked, so PMTUD failed. Fix: lower MTU in CNI to 1450 or enable proper PMTUD/ICMP, and test with large payloads.

## Design decisions and trade-offs
- Set consistent MTU across path including overlays.
- Allow needed ICMP for PMTUD (or clamp MSS).
- Test with large payloads and DF packets.
- Document MTU for each network segment/tunnel.

## Common mistakes (and how to avoid them)
- Ignoring overlay overhead.
- Blocking ICMP and breaking PMTUD.
- Mismatched MTU across nodes/subnets.
- Assuming 'it pings so MTU is fine' (small packets pass).

## Production checklist
- Define SLOs/alerts for mtu signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Fragmentation counters, PMTU failures.
- ICMP fragmentation needed messages.
- Large-packet drops/timeouts.
- Retransmits for large responses.

## Senior-level interview answer
"MTU is max packet size per link; overlays reduce it. MTU/PMTUD issues cause classic 'connects but hangs on big payload' failures. I standardize MTU in CNI/cloud networks, allow ICMP or MSS clamping, and include large-payload tests in rollout checks."

## Quick self-check
- Can I draw the mtu path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
