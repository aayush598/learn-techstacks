# System Design Interview Questions and Answers

## Q1: What is system design?
**A:** System design is the process of defining architecture, components, interfaces, data flow, and trade-offs to build a scalable, reliable, maintainable system that meets functional and non-functional requirements.

**Code:**
```text
Requirements -> High-level design -> Component design -> Scale & bottlenecks
```

## Q2: Functional vs non-functional requirements?
**A:** Functional: what the system does (features, APIs, behavior). Non-functional: how well it does it (scalability, availability, latency, consistency, security, maintainability).

**Code:**
```text
Functional: post a tweet
Non-functional: 1s p99 latency, 99.99% uptime
```

## Q3: What is scalability?
**A:** Ability to handle growing load by adding resources. Vertical scaling adds power to one machine; horizontal scaling adds more machines.

**Code:**
```text
Vertical: bigger box (limit)
Horizontal: more boxes (preferred)
```

## Q4: Vertical vs horizontal scaling?
**A:** Vertical is simpler but has hardware limits and downtime. Horizontal is more resilient and elastic but requires statelessness, load balancing, and coordination.

**Code:**
```text
Stateless app servers behind a load balancer
```

## Q5: What is load balancing?
**A:** Distributing incoming traffic across multiple servers to improve throughput, availability, and latency.

**Code:**
```text
Client -> LB -> [app1, app2, app3]
```

## Q6: L4 vs L7 load balancer?
**A:** L4 balances at transport (TCP/UDP, fast, no content inspection). L7 balances at application layer (HTTP, can route by host/path/header, TLS termination).

**Code:**
```text
L4: TCP; L7: /api vs /static, sticky sessions
```

## Q7: Load balancing algorithms?
**A:** Round robin, weighted round robin, least connections, least response time, IP hash (sticky), consistent hashing.

**Code:**
```text
Least connections for long-lived requests
```

## Q8: What is caching?
**A:** Storing frequently accessed data in fast storage (memory) to reduce latency and load on slower backend/database.

**Code:**
```text
App -> Cache (Redis) -> DB on miss
```

## Q9: Cache hit vs cache miss?
**A:** Hit: data found in cache (fast). Miss: not found, fetched from origin, then usually stored in cache for next time.

**Code:**
```text
hit ratio = hits / (hits + misses)
```

## Q10: Cache-aside (lazy loading)?
**A:** App checks cache; on miss reads DB and populates cache. Most common pattern.

**Code:**
```text
read cache -> miss -> read DB -> set cache
```

## Q11: Write-through vs write-back vs write-around?
**A:** Write-through: write to cache and DB synchronously. Write-back: write to cache, flush to DB later. Write-around: write directly to DB, bypass cache.

**Code:**
```text
Write-through: strong consistency, slower writes
Write-back: fast writes, risk of loss
```

## Q12: Cache eviction policies?
**A:** LRU (least recently used), LFU (least frequently used), FIFO, TTL expiration, random.

**Code:**
```text
Redis: maxmemory-policy allkeys-lru
```

## Q13: Cache stampede / thundering herd?
**A:** Many requests miss an expired hot key simultaneously and hit the DB. Mitigate with locking/single-flight, jittered TTL, or stale-while-revalidate.

**Code:**
```text
Only one rebuild per key + serve stale during refresh
```

## Q14: What is CDN?
**A:** Content Delivery Network caches static/edge content in geographically distributed locations close to users, reducing latency and origin load.

**Code:**
```text
User -> nearest Edge PoP -> Origin on miss
```

## Q15: What is database replication?
**A:** Maintaining copies of data on multiple nodes for read scaling, availability, and disaster recovery.

**Code:**
```text
Primary (writes) -> Replicas (reads)
```

## Q16: Sync vs async replication?
**A:** Sync waits for replica ack before confirming write (stronger consistency, higher latency). Async confirms immediately (faster, possible data loss on failover).

**Code:**
```text
Sync = consistency; Async = performance
```

## Q17: What is sharding (partitioning)?
**A:** Splitting data across multiple DB instances/shards by a shard key so each node holds a subset, enabling horizontal write scale.

**Code:**
```text
user_id % 4 -> shard 0..3
```

## Q18: Range vs hash partitioning?
**A:** Range partitions by ordered key (supports range queries, risk of hotspots). Hash distributes evenly (good balance, range queries scatter).

**Code:**
```text
Range: orders by date; Hash: tenant_id
```

## Q19: Consistent hashing?
**A:** Hashing both keys and nodes onto a ring so adding/removing a node remaps only ~K/N keys instead of everything. Widely used in distributed caches/shards.

**Code:**
```text
key -> ring -> next node clockwise
```

## Q20: What is CAP theorem?
**A:** In a distributed data store under network partition (P), you must choose between Consistency (C) and Availability (A); you cannot guarantee both simultaneously.

**Code:**
```text
Partition happens -> choose CP or AP
```

## Q21: CP vs AP systems?
**A:** CP prioritizes consistency (rejects requests if cannot guarantee correct answer, e.g., HBase/ZooKeeper). AP prioritizes availability (may serve stale data, e.g., Cassandra/Dynamo-style).

**Code:**
```text
Banking balances: CP; Social feed likes: AP
```

## Q22: What is consistency models spectrum?
**A:** Strong (linearizable), sequential, causal, eventual, and weak consistency — trading off guarantees vs latency/availability.

**Code:**
```text
Strong: read sees latest write; Eventual: converges later
```

## Q23: What is eventual consistency?
**A:** If no new updates occur, all replicas eventually converge to the same value; reads may temporarily return stale data.

**Code:**
```text
Write to A -> read from B may lag
```

## Q24: What is linearizability?
**A:** Strongest single-object consistency: every operation appears to take effect atomically at one point between invocation and completion, respecting real-time order.

**Code:**
```text
Once write completes, all subsequent reads see it
```

## Q25: What is a quorum (read/write)?
**A:** Minimum number of nodes that must acknowledge a read/write. With N replicas, W + R > N ensures read overlaps at least one node with latest write.

**Code:**
```text
N=3, W=2, R=2 -> W+R>N
```

## Q26: What is a leader/follower model?
**A:** One leader handles writes and replicates to followers; followers serve reads. Simplifies consistency but leader is a write bottleneck/failover point.

**Code:**
```text
All writes -> Leader; Reads -> Followers
```

## Q27: What is leader election?
**A:** Process of choosing a single coordinator/leader among nodes (e.g., Raft, Paxos, ZooKeeper) to avoid split-brain and coordinate writes.

**Code:**
```text
Raft: term + majority vote
```

## Q28: What is split-brain?
**A:** Two nodes/groups both believe they are leader and accept conflicting writes, usually after a network partition. Prevented by quorum/leases/fencing.

**Code:**
```text
Majority quorum prevents two leaders
```

## Q29: What is a fencing token?
**A:** Monotonically increasing token issued to a lock/leader holder so stale holders' writes are rejected by resources, preventing split-brain damage.

**Code:**
```text
Only writes with highest token accepted
```

## Q30: What is Raft consensus?
**A:** Consensus algorithm for replicated state machines using leader election, log replication, and safety via majority quorum. Used by etcd, Consul, TiKV.

**Code:**
```text
Leader appends log entry -> replicate -> majority commit
```

## Q31: What is idempotency?
**A:** Property that applying the same operation multiple times has the same effect as once. Critical for retries in distributed systems.

**Code:**
```text
PUT /orders/123 or Idempotency-Key header
```

## Q32: How to implement idempotent APIs?
**A:** Use idempotency keys stored with results, natural idempotent operations (PUT/DELETE), or unique constraints/deduplication.

**Code:**
```http
POST /payments
Idempotency-Key: 9f2a...
```

## Q33: What is rate limiting?
**A:** Restricting request rate per user/IP/tenant to protect services from overload, abuse, and noisy neighbors.

**Code:**
```text
100 req/min per API key -> 429 Too Many Requests
```

## Q34: Rate limiting algorithms?
**A:** Token bucket, leaky bucket, fixed window, sliding window log/counter.

**Code:**
```text
Token bucket allows bursts up to capacity
```

## Q35: Token bucket vs leaky bucket?
**A:** Token bucket refills tokens and allows bursts up to bucket size. Leaky bucket outputs at a fixed steady rate, smoothing bursts.

**Code:**
```text
Burst tolerance: token; steady outflow: leaky
```

## Q36: What is backpressure?
**A:** Mechanism for a downstream component to signal/slow upstream producers when it is overloaded, avoiding collapse.

**Code:**
```text
Queue full -> reject/slow producer
```

## Q37: What is load shedding?
**A:** Intentionally dropping low-priority or excess requests when overloaded to preserve core functionality.

**Code:**
```text
Return 503 for non-critical traffic
```

## Q38: What is circuit breaker?
**A:** Pattern that stops calling a failing dependency after threshold failures, fails fast, then periodically probes for recovery. States: closed, open, half-open.

**Code:**
```text
Closed -> Open (failures) -> Half-open (probe) -> Closed
```

## Q39: What is bulkhead isolation?
**A:** Partitioning resources (pools, threads, queues) so failure in one component doesn't exhaust shared resources and crash everything.

**Code:**
```text
Separate connection pools per downstream service
```

## Q40: What is timeout and retry strategy?
**A:** Set bounded timeouts on every call; retry transient failures with exponential backoff + jitter, and cap retries to avoid amplifying outages.

**Code:**
```text
delay = base * 2^attempt + random jitter
```

## Q41: Why exponential backoff with jitter?
**A:** Prevents synchronized retry storms from many clients hammering a recovering service at the same instant.

**Code:**
```text
Randomize delays to spread load
```

## Q42: What is retry storm?
**A:** Overload caused by many clients retrying simultaneously during a failure, preventing recovery. Mitigate with backoff, jitter, circuit breakers, rate limits.

**Code:**
```text
Retry amplification turns blip into outage
```

## Q43: What is database connection pooling?
**A:** Reusing a pool of established DB connections instead of opening new ones per request, reducing overhead and protecting DB from connection exhaustion.

**Code:**
```text
App -> pool (max 50 conns) -> PostgreSQL
```

## Q44: What is a message queue?
**A:** Asynchronous middleware that buffers messages between producers and consumers, decoupling services and smoothing traffic spikes.

**Code:**
```text
Producer -> Queue -> Consumer
```

## Q45: Point-to-point queue vs pub/sub topic?
**A:** Queue delivers a message to one consumer (competing consumers). Pub/sub topic delivers to all subscribed consumer groups.

**Code:**
```text
SQS queue vs SNS topic / Kafka topic
```

## Q46: What is Kafka?
**A:** Distributed event streaming platform with partitioned, replicated append-only logs; high throughput, durable, supports multiple consumers and replay.

**Code:**
```text
Topic -> Partitions (ordered per partition) -> Consumer groups
```

## Q47: Why partition a Kafka topic?
**A:** Enables parallelism (multiple consumers across partitions) and horizontal scale; ordering is guaranteed only within a partition.

**Code:**
```text
key -> partition -> preserves per-key order
```

## Q48: Kafka consumer group?
**A:** Set of consumers sharing partitions of a topic so each partition is processed by one consumer in the group, enabling load-balanced parallel processing.

**Code:**
```text
Group of 3 consumers over 6 partitions
```

## Q49: At-most-once vs at-least-once vs exactly-once delivery?
**A:** At-most-once may drop messages; at-least-once may duplicate; exactly-once aims for single effect (often via idempotency/transactions).

**Code:**
```text
At-least-once + idempotent consumer is common
```

## Q50: What is dead-letter queue (DLQ)?
**A:** Queue holding messages that repeatedly fail processing so they don't block the main queue and can be inspected/reprocessed.

**Code:**
```text
Fail > maxRetries -> DLQ
```

## Q51: What is an event-driven architecture?
**A:** Services produce and react to events asynchronously via a broker, enabling loose coupling, scalability, and auditability.

**Code:**
```text
OrderPlaced event -> Inventory, Billing, Notify
```

## Q52: Event sourcing?
**A:** Persisting state as a sequence of immutable events rather than only current state; state is reconstructed by replaying events.

**Code:**
```text
Events: Created, Paid, Shipped -> rebuild state
```

## Q53: CQRS?
**A:** Command Query Responsibility Segregation: separate models/paths for writes (commands) and reads (queries), allowing independent scaling/optimization.

**Code:**
```text
Write DB (normalized) -> Read DB/materialized view
```

## Q54: Saga vs 2PC?
**A:** Saga uses local transactions + compensations (eventual consistency, scalable). 2PC gives atomic commit but is blocking and less scalable.

**Code:**
```text
Microservices usually prefer Saga
```

## Q55: What is a monolith?
**A:** Single unified application and often single database deployed together. Simple to start, but can become hard to scale/change at large size.

**Code:**
```text
One codebase, one deploy, one DB
```

## Q56: Monolith vs microservices?
**A:** Monolith: simpler dev/deploy, shared DB, tight coupling. Microservices: independent deploy/scale/teams, but adds network, ops, consistency, and debugging complexity.

**Code:**
```text
Start monolith, split when needed
```

## Q57: When to choose microservices?
**A:** When teams are large, need independent deploys/scaling, distinct domains, and can invest in DevOps/observability; avoid for small teams/early products.

**Code:**
```text
Domain boundaries + independent ownership
```

## Q58: What is API gateway?
**A:** Single entry point that routes requests to backend services and can handle auth, rate limiting, TLS, logging, caching, and request transformation.

**Code:**
```text
Client -> API Gateway -> microservices
```

## Q59: API gateway vs load balancer?
**A:** LB distributes traffic to instances of a service; gateway is application-aware (routing, auth, throttling, composition) at the edge.

**Code:**
```text
LB = traffic distribution; Gateway = edge platform
```

## Q60: What is service discovery?
**A:** Mechanism for services to find each other dynamically (DNS, registry like Consul/Eureka, or Kubernetes Service DNS).

**Code:**
```text
http://orders.default.svc.cluster.local
```

## Q61: What is health check?
**A:** Endpoint/mechanism reporting whether a service is alive and ready, used by LB/orchestrator to route only to healthy instances.

**Code:**
```http
GET /healthz -> 200 OK
GET /readyz -> 200 OK
```

## Q62: Liveness vs readiness probe?
**A:** Liveness: is the app alive (restart if not). Readiness: is it ready to serve traffic (remove from LB if not).

**Code:**
```text
Liveness fail -> restart; Readiness fail -> no traffic
```

## Q63: What is graceful shutdown?
**A:** Allowing an instance to finish in-flight requests and deregister from LB before terminating, avoiding abrupt errors during deploys/scaling.

**Code:**
```text
SIGTERM -> stop accepting -> drain -> exit
```

## Q64: What is blue-green deployment?
**A:** Maintain two environments (blue=live, green=new). Deploy new version to green, test, then switch traffic instantly; easy rollback.

**Code:**
```text
Switch LB from blue to green
```

## Q65: What is canary deployment?
**A:** Gradually route a small percentage of traffic to the new version, monitor, and ramp up or roll back on issues.

**Code:**
```text
1% -> 5% -> 25% -> 100%
```

## Q66: What is rolling deployment?
**A:** Replace old instances with new ones incrementally until all run the new version, with no separate environment.

**Code:**
```text
Update batch by batch
```

## Q67: Canary vs blue-green?
**A:** Canary exposes a small slice of live users progressively (fine-grained risk). Blue-green switches all traffic at once between two full environments (fast rollback).

**Code:**
```text
Canary = gradual; Blue-green = atomic switch
```

## Q68: What is feature flag / feature toggle?
**A:** Config that enables/disables features at runtime without redeploying, allowing gradual rollout, A/B tests, and quick kill switches.

**Code:**
```text
if (flags.isEnabled('new-checkout')) ...
```

## Q69: What is observability?
**A:** Ability to understand internal system state from external outputs using the three pillars: logs, metrics, and traces.

**Code:**
```text
Metrics + Logs + Traces
```

## Q70: Monitoring vs observability?
**A:** Monitoring answers 'is it broken?' with known checks/alerts. Observability lets you investigate unknown/unexpected failures by exploring telemetry.

**Code:**
```text
Unknown unknowns -> observability
```

## Q71: What are SLI, SLO, SLA?
**A:** SLI: indicator of reliability (e.g., success rate). SLO: target for SLI (e.g., 99.9%). SLA: external contract with consequences if SLO missed.

**Code:**
```text
SLI 99.95% < SLO 99.9% < SLA 99.5%
```

## Q72: What is an error budget?
**A:** Allowed unreliability derived from SLO (e.g., 99.9% uptime = 0.1% = ~43 min/month). Used to balance release velocity vs stability.

**Code:**
```text
Budget spent -> freeze risky deploys
```

## Q73: What is MTTR and MTTF/MTBF?
**A:** MTTR: mean time to recover. MTTF: mean time to failure (non-repairable). MTBF: mean time between failures (repairable).

**Code:**
```text
Improve MTTR with alerts, runbooks, automation
```

## Q74: What is distributed tracing?
**A:** Tracking a request across multiple services via a trace ID and spans to see latency breakdown and locate bottlenecks/failures.

**Code:**
```text
Trace ID propagated in headers (W3C traceparent)
```

## Q75: What is a span?
**A:** A unit of work in a trace with start time, duration, parent, and metadata, representing an operation in one service.

**Code:**
```text
Span: GET /orders -> db.query (45ms)
```

## Q76: Active-active vs active-passive?
**A:** Active-active: multiple sites/regions serve traffic simultaneously (better utilization, complex consistency). Active-passive: standby takes over on failure (simpler, some failover delay).

**Code:**
```text
Active-active needs geo-routing +Conflict handling
```

## Q77: RPO and RTO?
**A:** RPO: max acceptable data loss (how often you back up/replicate). RTO: max acceptable downtime to recover.

**Code:**
```text
RPO=5min (sync repl), RTO=30min (failover)
```

## Q78: What is geo-routing / DNS failover?
**A:** Routing users to nearest or healthy region using latency/geolocation DNS or global load balancer, with health-checked failover.

**Code:**
```text
Nearest region; failover if unhealthy
```

## Q79: What is a stateless service?
**A:** Service that stores no per-session state on the instance, so any instance can handle any request and scale/replace trivially. Session state goes to external store/cache.

**Code:**
```text
Session in Redis, not local memory
```

## Q80: Why statelessness helps scaling?
**A:** Any request can go to any instance, enabling simple load balancing, elastic autoscaling, and easy replacement without sticky sessions.

**Code:**
```text
LB round-robin works with no affinity
```

## Q81: REST vs gRPC?
**A:** REST is HTTP/JSON, human-readable, widely supported. gRPC uses HTTP/2 + Protocol Buffers, compact and fast, ideal for internal service-to-service communication.

**Code:**
```text
External: REST/JSON; Internal: gRPC/protobuf
```

## Q82: What is pagination?
**A:** Returning large result sets in pages rather than all at once. Offset pagination is simple but slow on deep pages; cursor/keyset pagination scales better.

**Code:**
```sql
WHERE id > :last_id ORDER BY id LIMIT 20
```

## Q83: Offset vs cursor pagination?
**A:** Offset (`LIMIT 20 OFFSET 10000`) scans/skips rows (degrades, shifts on inserts). Cursor uses last key (`WHERE id > last`) — stable and fast.

**Code:**
```text
Cursor preferred for large/dynamic datasets
```

## Q84: What is N+1 query problem?
**A:** Fetching a list (1 query) then issuing one query per item for related data (N queries). Fix with JOINs/batch loading/eager loading.

**Code:**
```text
1 query for users + N for each user's orders -> use JOIN or IN (...)
```

## Q85: Database normalization vs denormalization?
**A:** Normalization reduces redundancy and improves integrity; denormalization duplicates data to avoid joins and speed reads at the cost of consistency/storage.

**Code:**
```text
Read-heavy feed -> denormalized/cached view
```

## Q86: Indexing trade-offs?
**A:** Indexes speed up reads/lookups but slow down writes and consume storage/disk. Choose based on query patterns; composite index order matters.

**Code:**
```sql
CREATE INDEX idx_orders_user ON orders(user_id, created_at);
```

## Q87: URL shortener design summary?
**A:** Generate short unique IDs (base62/hash/snowflake), store mapping in DB with cache, redirect via 301/302, handle collisions, rate limiting, and analytics.

**Code:**
```text
POST /shorten -> key -> GET /{key} -> 302 Location
```

## Q88: News feed design summary?
**A:** Fan-out on write (push to followers' feeds) for normal users, fan-out on read for celebrities; cache feed timelines, use message queues for async fan-out, denormalize post data.

**Code:**
```text
Push for regular users; pull/merge for celebrities
```

## Q89: Rate limiter design summary?
**A:** Store counters/tokens in Redis with atomic Lua scripts, use sliding window/token bucket, key by user/IP/API key, apply at edge/gateway, return 429 with Retry-After.

**Code:**
```text
Redis INCR + EXPIRE / Lua token bucket
```

## Q90: Design a chat system summary?
**A:** WebSockets for real-time delivery, message service + storage (wide-column/Kafka), per-conversation ordering, presence via TTL store, push notifications for offline users, fan-out via broker.

**Code:**
```text
Client <-> WS gateway -> Chat service -> DB + Kafka
```

## Q91: System design interview approach?
**A:** Clarify requirements/scale, estimate traffic/storage, design high-level architecture, deep-dive components/data model/APIs, identify bottlenecks, and discuss trade-offs and failure modes.

**Code:**
```text
Requirements -> Estimates -> API/Data -> Architecture -> Bottlenecks
```

## Q92: What is aggregation/centralized logging?
**A:** Collecting logs from all services into one system (ELK/OpenSearch/Loki/CloudWatch) for search, dashboards, and alerting.

**Code:**
```text
App -> Fluent Bit -> Loki/Elasticsearch
```

## Q93: Backup vs replication?
**A:** Replication copies data live for availability and fast failover (also propagates corruption/deletes). Backups are point-in-time snapshots for recovery from corruption/accidental deletion.

**Code:**
```text
Replication != backup; keep immutable backups
```

## Q94: Session management at scale?
**A:** Use stateless signed tokens (JWT) or store sessions in shared cache/DB (Redis) so requests can hit any server.

**Code:**
```text
JWT or Redis session store
```

## Q95: OAuth2 vs JWT?
**A:** OAuth2 is an authorization framework/protocol for delegating access (with access tokens). JWT is a token format often used as OAuth2 access tokens.

**Code:**
```text
OAuth2 = flow/protocol; JWT = token encoding
```

## Q96: Database read replica lag?
**A:** Replicas may lag behind primary due to async replication; reading right after a write can return stale data. Mitigate by reading from primary for read-your-writes or waiting for replication.

**Code:**
```text
Write -> read primary (or route by session consistency)
```

## Q97: What is a materialized view?
**A:** Precomputed stored result of a query refreshed periodically/on demand, speeding up expensive aggregations at the cost of staleness.

**Code:**
```sql
CREATE MATERIALIZED VIEW daily_sales AS SELECT ...;
```

## Q98: 3PC vs 2PC?
**A:** Three-phase commit adds a CanCommit/PreCommit phase to reduce blocking risk, but still not fully partition-tolerant.

**Code:**
```text
2PC blocking; 3PC reduces blocking
```

## Q99: What is Paxos?
**A:** Family of consensus protocols for agreeing on values in a distributed system despite failures; foundational but complex to implement.

**Code:**
```text
Proposers/Acceptors/Learners -> consensus
```

## Q100: System design interview summary?
**A:** Clarify scope and scale, then design for load balancing, caching, replication/sharding, async messaging, fault tolerance, observability, and security—always articulating trade-offs (CAP, consistency, latency, cost) and failure modes.

**Code:**
```text
Requirements -> Back-of-envelope -> API/Data model -> Architecture -> Bottlenecks & Trade-offs
```
