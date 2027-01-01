# Module 3 — Networking Fundamentals for Distributed Systems

Fast, plain-language notes for all 58 topics. Each file explains one idea from first principles with step-by-step mechanics, a flow sketch, a concrete example, common mistakes, metrics, and a 30-second interview answer. Use this README as a checklist and jump to any topic.

## How to learn this module fastest
Read in order 01 → 58 the first time: layers and addressing (01–15), TCP transport (16–24), HTTP/TLS/streaming (25–36), discovery and proxies (37–41), then real-world failure modes and cloud networking (42–58). If you only have 15 minutes, read the "Plain-English idea" and "30-second interview answer" of each file.

## Contents
- [01. OSI model](01_OSI_model.md) — 7-layer map that turns "the network is broken" into a specific layer to debug.
- [02. TCP and IP model](02_TCP_and_IP_model.md) — The real 4-layer internet stack: IP routes, TCP repairs loss and ordering.
- [03. Ethernet and IP addressing](03_Ethernet_and_IP_addressing.md) — MAC delivers on the local link; IP delivers across networks; ARP links them.
- [04. IPv4 and IPv6](04_IPv4_and_IPv6.md) — 32-bit scarce vs 128-bit plentiful; dual-stack and Happy Eyeballs bridge them.
- [05. Public vs private IP](05_Public_vs_private_IP.md) — Public is internet-routable; private stays inside VPC/LAN behind NAT.
- [06. Subnets and CIDR](06_Subnets_and_CIDR.md) — `/N` prefix notation carves a VPC into sized, isolated address blocks.
- [07. Routing and switching](07_Routing_and_switching.md) — Switches forward by MAC inside a subnet; routers forward by IP longest-prefix match.
- [08. NAT](08_NAT.md) — Rewrites private addresses to a public IP with a connection-tracking table.
- [09. Firewalls](09_Firewalls.md) — Default-deny allow-lists at trust boundaries; stateful vs stateless.
- [10. DNS and DNS resolution](10_DNS_and_DNS_resolution.md) — Name → IP through root, TLD, authoritative, with caching.
- [11. DNS caching and TTL](11_DNS_caching_and_TTL.md) — TTL trades failover speed against query load and latency.
- [12. Reverse DNS](12_Reverse_DNS.md) — IP → hostname via PTR records; FCrDNS for mail and auditing.
- [13. DHCP](13_DHCP.md) — DORA lease gives devices an IP, mask, gateway, and DNS automatically.
- [14. ARP](14_ARP.md) — Broadcasts "who has this IP?" to learn the local MAC address.
- [15. Network interfaces](15_Network_interfaces.md) — The NIC/virtual endpoint holding IPs, routes, MTU, and error counters.
- [16. TCP vs UDP](16_TCP_vs_UDP.md) — Reliable ordered stream vs fast best-effort datagrams.
- [17. TCP three-way handshake](17_TCP_three_way_handshake.md) — SYN, SYN-ACK, ACK cost one RTT before data flows.
- [18. TCP connection termination](18_TCP_connection_termination.md) — Four-way FIN/ACK teardown plus TIME_WAIT.
- [19. TCP retransmission](19_TCP_retransmission.md) — RTO and fast retransmit recover lost segments, adding tail latency.
- [20. TCP congestion control](20_TCP_congestion_control.md) — `cwnd` grows on success and backs off on loss/delay (CUBIC, BBR).
- [21. TCP flow control](21_TCP_flow_control.md) — Receiver-advertised `rwnd` applies backpressure to a fast sender.
- [22. TCP keepalive](22_TCP_keepalive.md) — Probes detect half-open connections left by crashed peers or expired NAT.
- [23. Connection pooling](23_Connection_pooling.md) — Reuse open TCP/TLS connections to skip handshakes and slow start.
- [24. Head of line blocking](24_Head_of_line_blocking.md) — One stalled packet or item delays everything queued behind it.
- [25. HTTP and 1.1](25_HTTP_and_11.md) — Text request/response with persistent, sequential connections and chunking.
- [26. HTTP and 2](26_HTTP_and_2.md) — Binary multiplexed frames over one TCP connection + HPACK header compression.
- [27. HTTP and 3](27_HTTP_and_3.md) — HTTP over QUIC/UDP: 1-RTT setup, no TCP HOL, connection migration.
- [28. QUIC](28_QUIC.md) — UDP transport with built-in TLS 1.3, per-stream reliability, and Connection IDs.
- [29. HTTPS](29_HTTPS.md) — HTTP over TLS for confidentiality, integrity, and server authentication.
- [30. TLS handshake](30_TLS_handshake.md) — Negotiates ciphers, verifies certs, and derives keys in 1 RTT (TLS 1.3).
- [31. Certificates and certificate authorities](31_Certificates_and_certificate_authorities.md) — CA-signed chain binds a domain to a public key.
- [32. WebSockets](32_WebSockets.md) — HTTP upgrade to a persistent full-duplex message channel.
- [33. Server Sent Events](33_Server_Sent_Events.md) — One-way server → client event stream over plain HTTP with auto-reconnect.
- [34. Long polling](34_Long_polling.md) — Hold an HTTP request open until data arrives, then reconnect with a cursor.
- [35. gRPC](35_gRPC.md) — Schema-driven RPC over HTTP/2 + Protobuf with streaming and deadlines.
- [36. Protocol Buffers](36_Protocol_Buffers.md) — Compact binary serialization with numbered, evolvable fields.
- [37. DNS based service discovery](37_DNS_based_service_discovery.md) — Resolve service names to healthy instance IPs via A/SRV + TTL.
- [38. East west vs north south traffic](38_East_west_vs_north_south_traffic.md) — External client traffic vs internal service-to-service fan-out.
- [39. Load balancing at L4 and L7](39_Load_balancing_at_L4_and_L7.md) — IP/port forwarding vs HTTP-aware routing and TLS termination.
- [40. Reverse proxies](40_Reverse_proxies.md) — Front servers for TLS, routing, caching, and hiding internal topology.
- [41. Forward proxies](41_Forward_proxies.md) — Act for clients to control, cache, and anonymize outbound traffic.
- [42. Network partitions](42_Network_partitions.md) — Split networks force CP vs AP choices and split-brain prevention.
- [43. Packet loss](43_Packet_loss.md) — Congestion/link drops trigger retransmits and tail-latency spikes.
- [44. Network jitter](44_Network_jitter.md) — Variation in delay that breaks real-time media and tight timeouts.
- [45. Bandwidth vs latency](45_Bandwidth_vs_latency.md) — Capacity vs delay; throughput bound by `window / RTT` (BDP).
- [46. Round trip time RTT](46_Round_trip_time_RTT.md) — The floor cost of every synchronous call and TCP's RTO basis.
- [47. Connection timeout](47_Connection_timeout.md) — Caps DNS + TCP + TLS setup before any request is sent.
- [48. Read timeout](48_Read_timeout.md) — Caps waiting for response bytes from a stalled backend.
- [49. Write timeout](49_Write_timeout.md) — Caps sending a request body when the receiver's window closes.
- [50. Idle timeout](50_Idle_timeout.md) — Silent connection drops from LBs/NAT that break stale pooled sockets.
- [51. MTU and fragmentation](51_MTU_and_fragmentation.md) — Max packet size; PMTUD, ICMP feedback, and overlay overhead.
- [52. Network bottleneck analysis](52_Network_bottleneck_analysis.md) — Find the real limiting factor before scaling blindly.
- [53. Cross region networking](53_Cross_region_networking.md) — Latency-floor WAN links, async replication, and regional failover.
- [54. Private networking](54_Private_networking.md) — Keep internal traffic off the public internet with private DNS/endpoints.
- [55. VPC and VNet](55_VPC_and_VNet.md) — Isolated regional virtual networks with subnets, routes, and security rules.
- [56. NAT gateways](56_NAT_gateways.md) — Managed outbound internet for private subnets with connection limits.
- [57. Network policies](57_Network_policies.md) — Label-based allow-lists that micro-segment workload traffic.
- [58. Zero trust networking](58_Zero_trust_networking.md) — Authenticate, authorize, and encrypt every connection, never trust location.

## One-page cheat sheet
- **Latency formula:** `RTT = propagation + transmission + queueing + processing`; `throughput ≤ min(bandwidth, cwnd / RTT)`.
- **Handshake cost:** TCP 1 RTT, TLS 1.3 +1 RTT (0-RTT resume), TLS 1.2 +2 RTT; QUIC combines them in 1 RTT.
- **Reliability ladder:** IP best-effort → TCP reliable bytes → HTTP semantics → idempotency keys → retries with jitter + deadline.
- **Timeout layering:** `connect_timeout` < `read/write timeout` < total request deadline; keepalive < idle timeout < max connection age.
- **Failure triad:** loss, latency, partition — all three are indistinguishable from a plain timeout, so design for all three.
