# **Complete Microservices Engineering Notes**

## **Beginner to Senior, Staff, Principal Engineer and Software Architect**

This is a consolidated technical reference covering the syllabus from the previous response. The objective is to maximize learning density: understand the concept, internal working, practical application, failure modes, and interview trade-offs without reading dozens of separate tutorials.

**Important scope note:** The earlier syllabus contains hundreds of individual concepts. A genuinely complete textbook treatment of every concept would require multiple volumes. This response provides condensed but technically substantial notes across all 49 modules, prioritizing the knowledge most useful for senior and principal-level interviews.

Use this as your master revision document. For each topic, learn the definition, architecture, decision criteria, limitations, and a practical example.

# **SECTION 1 — SOFTWARE ARCHITECTURE FUNDAMENTALS**

## **1. Software Architecture**

Software architecture defines the fundamental structure of a software system, its components, their responsibilities, interactions, constraints, and evolution.

An architecture answers:

- What components exist?
- What responsibilities does each component have?
- How do components communicate?
- Where does data live?
- How does the system scale?
- What happens when components fail?
- How is security enforced?
- How can the system evolve?

### **Functional vs non-functional requirements**

| Functional requirements | Non-functional requirements        |
| ----------------------- | ---------------------------------- |
| What system does        | How well system performs           |
| Create order            | 99.99% availability                |
| Process payment         | P99 latency below 200 ms           |
| Search products         | Support 1 million concurrent users |
| Send notification       | Secure communication               |
| Register users          | Regulatory compliance              |

NFRs often determine architecture more strongly than functional requirements.

### **Important quality attributes**

**1. Availability**

Percentage of time a system is operational.

\\[ Availability = \frac{Uptime}{Uptime+Downtime} \\]

| Availability | Approximate annual downtime |
| ------------ | --------------------------- |
| 99%          | 3.65 days                   |
| 99.9%        | 8.76 hours                  |
| 99.99%       | 52.56 minutes               |
| 99.999%      | 5.26 minutes                |

**2. Reliability:** Probability that a system performs correctly over a specified period.

**3. Scalability:** Ability to handle increased workload.

**4. Maintainability:** Ease of modifying and maintaining software.

**5. Extensibility:** Ability to add capabilities without major architectural changes.

**6. Resilience:** Ability to recover from failures and continue operating.

**7. Performance:** Ability to meet latency and throughput requirements.

**8. Security:** Protection of confidentiality, integrity, and availability.

### **Architectural principles**

- High cohesion: related responsibilities stay together.
- Low coupling: components minimize dependencies.
- Separation of concerns: each component handles a focused responsibility.
- Encapsulation: hide implementation details.
- Abstraction: expose essential behavior, hide complexity.
- Dependency inversion: high-level business logic should not depend directly on low-level implementation details.
- Single responsibility: a module should have one coherent reason to change.
- Information hiding: internal implementation should not leak unnecessarily.

### **Common architecture styles**

| Architecture       | Main idea                                       | Typical use                  |
| ------------------ | ----------------------------------------------- | ---------------------------- |
| Layered            | Organize by technical layers                    | Traditional applications     |
| Monolith           | Single deployable application                   | Small and medium systems     |
| Modular monolith   | One deployment, independent internal modules    | Growing products             |
| SOA                | Reusable enterprise services                    | Enterprise integration       |
| Microservices      | Independently deployable business services      | Complex distributed products |
| Event-driven       | Events trigger asynchronous processing          | Streaming and workflows      |
| Serverless         | Managed execution units                         | Variable workloads           |
| Hexagonal          | Business logic separated from external adapters | Maintainable applications    |
| Clean architecture | Dependencies point inward                       | Domain-centric applications  |

### **Hexagonal architecture**

[聊聊Ports and Adapters architecture-腾讯云开发者社区-腾讯云](https://images.openai.com/static-rsc-4/RvLAUhuE7r2RRO3YMCO5LDjGW4wvGp2m-5HfL003shlnY9nbcAytqerlU2kpLuvmvrzZIvB525hACFfl2fe9Q_p49qXGcQO5fwI0jwu3w443N4HHM5Yf3cixPt04OTtV6WdX_wVh8bCjncO49rPKpaNTiQbqMwPNUNs0KRoE3r0?purpose=inline)

[cloud.tencent.com](https://cloud.tencent.com/developer/article/1801082?utm_source=chatgpt.com)

Core concepts:

- Domain contains business rules.
- Application layer contains use cases.
- Ports define interfaces.
- Adapters connect databases, APIs, queues, and external systems.
- Infrastructure implements technical capabilities.

The objective is to prevent infrastructure dependencies from controlling business logic.

### **Architecture Decision Records (ADR)**

An ADR documents an important architectural decision.

Recommended structure:

1. Context.
2. Problem.
3. Constraints.
4. Considered alternatives.
5. Decision.
6. Consequences.
7. Risks.
8. Review date.

Example: Choosing Kafka instead of synchronous HTTP for order-processing events.

Document the expected throughput, ordering requirements, delivery guarantees, operational complexity, and alternatives.

# **SECTION 2 — MICROSERVICES FUNDAMENTALS**

## **2. What are microservices?**

Microservices architecture structures an application as a collection of small, independently deployable services aligned with business capabilities.

Each service:

- Owns a specific business responsibility.
- Exposes a defined interface.
- Controls its own data.
- Can be deployed independently.
- Can scale independently.
- Can be maintained by an autonomous team.

Example: E-commerce architecture.

[Designing an E-commerce Platform in 45 Minutes: A Complete System Design Interview Guide](https://images.openai.com/static-rsc-4/NPRJxSE_cIsiPiefcQV2TWyRq8cxqtmpeG1dmZWV-6V1xiSb3-53LKhHdrrd5YmL4Yfp6jgoOo5BKut_3K5fuOq9wEiV7Xmb_jlCSRHE39JefwOvSeYenT0trBczo2VyJUWvtdpvddWW0k-Zp2PjbfaD5t3lWMy5g_SofmAMLUs?purpose=inline)

[designgurus.substack.com](https://designgurus.substack.com/p/designing-an-e-commerce-platform?utm_source=chatgpt.com)

Services:

1. User Service.
2. Product Service.
3. Inventory Service.
4. Cart Service.
5. Order Service.
6. Payment Service.
7. Shipping Service.
8. Notification Service.

### **Monolith vs microservices**

| Dimension         | Monolith                     | Microservices                      |
| ----------------- | ---------------------------- | ---------------------------------- |
| Deployment        | Usually one unit             | Multiple units                     |
| Scaling           | Often application-wide       | Per service                        |
| Communication     | In-process                   | Network                            |
| Data              | Often shared database        | Independent ownership              |
| Complexity        | Lower operational complexity | Higher distributed complexity      |
| Fault isolation   | More limited                 | Better when designed correctly     |
| Technology choice | Usually standardized         | Can vary by service                |
| Debugging         | Usually simpler              | Requires distributed observability |
| Transactions      | Easier local transactions    | Distributed coordination           |

### **Modular monolith vs microservices**

A modular monolith provides independent internal business modules but keeps them in one deployment.

It is frequently a better starting point than microservices because it preserves clear boundaries without introducing network communication, distributed transactions, and operational overhead.

### **Distributed monolith**

A distributed monolith is a system that has multiple services but still behaves like one tightly coupled application.

Symptoms:

- Services must deploy together.
- Services share databases.
- One request requires many synchronous calls.
- A single service failure breaks the entire workflow.
- Teams cannot make independent changes.
- Cyclic dependencies exist.

**Interview insight:** Microservices are not automatically scalable, reliable, or maintainable. Poor boundaries can make them worse than a monolith.

### **When should you use microservices?**

Use them when:

- Different business capabilities require independent scaling.
- Teams need independent release cycles.
- Domains have stable boundaries.
- Operational maturity is sufficient.
- Different services have substantially different reliability or security requirements.

Avoid premature adoption when:

- The domain is poorly understood.
- The engineering team is small.
- The application has low complexity.
- Deployment infrastructure is immature.
- Distributed consistency is critical and difficult to manage.

# **SECTION 3 — NETWORKING FUNDAMENTALS**

## **3. How service communication actually works**

When Service A calls Service B:

1. Service A identifies the destination.
2. DNS resolves the hostname.
3. The operating system selects a network route.
4. A TCP connection is established, unless an existing pooled connection is reused.
5. TLS may establish encryption and peer authentication.
6. An HTTP or RPC request is transmitted.
7. The receiving service processes the request.
8. A response returns over the connection.
9. The caller processes the response.

[Zero to Production: .NET in 2026: 35 Lessons on How to Master the Stack with .NET 10 and Azure | by Vineet Sharma | Feb, 2026 | Medium](https://images.openai.com/static-rsc-4/ZQh3_oHS6ebLhFy7J5gDCCqAZdTmGG4rJGGmeAWDWyNE5budS-9ZLrrBPvdfJjf2k0dSXvtndA2Q_pcs1TjQrQ60cDhzgySYcBDpf4SpJMjrBRMezJfi7j9msUBJPgDNvm1OajZQQ2AMvqDgEXakff3rztPbbSoGK9L2CbywXpQ?purpose=inline)

[mvineetsharma.medium.com](https://mvineetsharma.medium.com/zero-to-production-net-in-2026-35-lessons-on-how-to-master-the-stack-with-net-10-and-azure-de5ed25bb135?utm_source=chatgpt.com)

### **TCP vs UDP**

| TCP                         | UDP                           |
| --------------------------- | ----------------------------- |
| Connection-oriented         | Connectionless                |
| Reliable byte stream        | Best-effort datagrams         |
| Ordered delivery            | No inherent ordering          |
| Retransmission              | No built-in retransmission    |
| Congestion control          | Application-dependent         |
| Used by HTTP/1.1 and HTTP/2 | Used by QUIC/HTTP/3 transport |

### **HTTP versions**

**HTTP/1.1**

- Persistent connections.
- Multiple requests can reuse a connection.
- Application-level pipelining has practical limitations.

**HTTP/2**

- Binary framing.
- Multiplexing streams over one connection.
- Header compression.
- Still subject to TCP-level head-of-line blocking.

**HTTP/3**

- Uses QUIC over UDP.
- Independent stream-level loss handling.
- Faster connection establishment in many situations.

### **TLS**

TLS provides:

- Encryption.
- Integrity.
- Authentication, depending on certificate and configuration.

Typical handshake:

1. Client sends supported parameters.
2. Server presents certificate and key agreement information.
3. Client validates the certificate.
4. Both sides establish shared cryptographic secrets.
5. Encrypted communication begins.

### **Latency vs throughput**

- Latency: time required for an operation.
- Throughput: number of operations completed per unit time.
- Bandwidth: maximum data transfer capacity.
- Jitter: variation in latency.

A system may have high throughput but poor tail latency.

### **L4 vs L7 load balancing**

| L4                        | L7                             |
| ------------------------- | ------------------------------ |
| Transport layer           | Application layer              |
| TCP/UDP information       | HTTP paths, headers, hostnames |
| Lower processing overhead | More application awareness     |
| Network-level routing     | Application-level routing      |

### **Common networking interview failures**

- DNS caching causes requests to use stale addresses.
- TCP connections remain open after an application is unhealthy.
- TLS certificate expires.
- Connection pool is exhausted.
- NAT port exhaustion occurs.
- Large payloads increase latency.
- Network partitions prevent communication.
- Timeout values are inconsistent across service boundaries.

# **SECTION 4 — DISTRIBUTED SYSTEMS**

## **4. Distributed systems fundamentals**

A distributed system consists of multiple independent computing nodes that communicate over a network to perform coordinated work.

The most important concept is **partial failure**.

In a local application, a method call either returns or throws an exception. In a distributed system, the caller may not know whether the remote operation completed.

Example:

1. Order Service sends a payment request.
2. Payment Service processes payment.
3. Network response is lost.
4. Order Service times out.

Did payment happen?

The caller cannot safely assume either outcome.

This is the fundamental reason distributed systems require idempotency, reconciliation, durable messaging, and explicit state management.

## **4.1 CAP theorem**

CAP concerns consistency, availability, and partition tolerance.

During a network partition, a distributed system cannot guarantee both strong consistency and availability for every operation.

- Consistency: operations behave according to the selected single-copy consistency model.
- Availability: requests to non-failing nodes receive responses.
- Partition tolerance: the system continues to operate despite communication failures.

CAP is often oversimplified. It does not mean a system simply chooses two properties permanently. Normal operation and partition-time behavior can differ.

## **4.2 PACELC**

PACELC extends CAP:

- If a partition occurs: choose between availability and consistency.
- Else: choose between latency and consistency.

This explains why a geographically distributed database may sacrifice latency to provide stronger consistency even without a network partition.

## **4.3 Consistency models**

| Model                  | Meaning                                                                        |
| ---------------------- | ------------------------------------------------------------------------------ |
| Strong consistency     | Reads observe the latest completed write according to the model                |
| Linearizability        | Operations appear to occur atomically in real-time order                       |
| Sequential consistency | All nodes observe one consistent order respecting each process's program order |
| Eventual consistency   | Replicas converge if updates stop and communication succeeds                   |
| Causal consistency     | Causally related operations preserve their ordering                            |
| Read-your-writes       | A client sees its own successful writes                                        |
| Monotonic reads        | A client does not observe older data after newer data                          |

### **Linearizability vs serializability**

- Linearizability is a real-time consistency property for concurrent operations.
- Serializability is a transaction isolation property.
- Strict serializability combines serializability with real-time ordering.

These concepts are not interchangeable.

## **4.4 Replication**

Replication stores copies of data on multiple nodes.

**Leader-follower replication**

- One leader accepts writes.
- Followers replicate changes.
- Reads may be served by followers.
- Failover promotes a follower.

Advantages: simple write coordination.

Problems:

- Replication lag.
- Leader failure.
- Stale reads.
- Split-brain risk.

**Multi-leader replication**

Multiple nodes accept writes.

Useful for geographically distributed workloads.

Problems:

- Concurrent writes.
- Conflict resolution.
- Duplicate updates.
- Complex consistency.

**Leaderless replication**

Multiple replicas accept reads and writes.

Quorum-based systems may use:

\\[ R+W>N \\]

Where:

- N = replica count.
- R = read quorum.
- W = write quorum.

This condition can provide read/write quorum intersection under suitable assumptions. It does not independently guarantee linearizability.

## **4.5 Partitioning and sharding**

Sharding divides a dataset across multiple machines.

Common strategies:

- Range-based sharding.
- Hash-based sharding.
- Consistent hashing.
- Directory-based sharding.
- Tenant-based sharding.

Example:

User ID 101 → Shard A

User ID 102 → Shard B

User ID 103 → Shard C

**Problems:**

- Hot shards.
- Cross-shard joins.
- Cross-shard transactions.
- Rebalancing.
- Uneven data distribution.
- Hot tenants.

A good shard key distributes load and matches common access patterns.

## **4.6 Consistent hashing**

Consistent hashing maps both nodes and keys onto a logical hash ring.

When nodes are added or removed, only a portion of keys need reassignment.

Virtual nodes improve distribution.

Used in:

- Distributed caches.
- Distributed storage.
- Partition assignment.
- Load distribution.

## **4.7 Logical clocks**

Physical clocks are imperfect because of clock drift and synchronization limitations.

**Lamport clocks**

Each process increments its logical clock for events and updates its clock when receiving messages.

They preserve the happens-before ordering:

\\[ a \rightarrow b \implies L(a)\<L(b) \\]

The reverse is not necessarily true.

**Vector clocks**

Track causal relationships using a vector of counters.

They can identify concurrent events, but require additional metadata.

## **4.8 Consensus**

Consensus allows distributed nodes to agree on a value or sequence of decisions.

Examples:

- Raft.
- Paxos.

Typical applications:

- Leader election.
- Replicated logs.
- Metadata management.
- Configuration coordination.

**Raft concepts:**

- Leader.
- Followers.
- Candidates.
- Terms.
- Log replication.
- Majority quorum.
- Commit index.
- Leader election.

Raft requires a majority quorum for progress. A five-node cluster can generally tolerate two unavailable nodes, assuming the remaining nodes can communicate.

**Important distinction:** Consensus does not solve every distributed transaction problem. It coordinates agreement within a replicated group.

## **4.9 Distributed locks**

A distributed lock coordinates access to a shared resource.

Risks:

- Lock holder crashes.
- Lock expires while work continues.
- Network delays create uncertainty.
- A stale holder writes after a new holder acquires the lock.

Use leases and fencing tokens.

A fencing token is a monotonically increasing number. The protected resource rejects operations carrying an older token.

This is safer than relying solely on lock expiration.

## **4.10 CRDTs**

Conflict-free Replicated Data Types allow replicas to converge through mathematically designed merge operations.

Examples:

- G-Counter.
- PN-Counter.
- OR-Set.
- LWW-Register.

Useful for distributed counters, collaborative systems, and replicated state.

Limitations:

- Additional metadata.
- Restricted data operations.
- Domain-specific merge semantics.

# **SECTION 5 — DOMAIN-DRIVEN DESIGN**

## **5. DDD fundamentals**

DDD aligns software architecture with the business domain.

### **Strategic DDD**

**Domain:** Overall business problem area.

**Subdomain:** A smaller area of business functionality.

Types:

- Core domain: competitive differentiator.
- Supporting subdomain: supports the core.
- Generic subdomain: common functionality.

**Bounded context:** A boundary within which a domain model and its language have a consistent meaning.

Example: In an e-commerce system, Customer in the Billing context may differ from Customer in the Marketing context.

### **Context mapping**

Important relationships:

- Shared Kernel.
- Customer-Supplier.
- Conformist.
- Anti-Corruption Layer.
- Open Host Service.
- Published Language.
- Partnership.
- Separate Ways.

### **Tactical DDD**

| Concept        | Meaning                                               |
| -------------- | ----------------------------------------------------- |
| Entity         | Object identified by identity                         |
| Value Object   | Object identified by attributes                       |
| Aggregate      | Consistency boundary around related objects           |
| Aggregate Root | Entry point for aggregate modifications               |
| Repository     | Collection-like abstraction for aggregate persistence |
| Domain Service | Domain behavior not naturally belonging to one entity |
| Domain Event   | Something meaningful that happened in the domain      |
| Factory        | Encapsulates complex object creation                  |

### **Aggregate design**

Aggregates should enforce invariants within their consistency boundary.

Example:

An Order aggregate owns:

- Order ID.
- Order items.
- Order status.
- Total amount.

External services should not directly modify internal aggregate state.

A useful rule: Keep aggregates small enough to avoid unnecessary transaction contention.

### **Event storming**

A collaborative modeling technique involving:

1. Domain events.
2. Commands.
3. Actors.
4. Policies.
5. Aggregates.
6. External systems.
7. Bounded contexts.

Useful when decomposing complex business domains.

### **Conway's Law**

System structures tend to reflect communication structures of the organization building them.

Architecture and team organization should therefore be designed together.

# **SECTION 6 — MICROSERVICE DECOMPOSITION AND COMMUNICATION**

## **6. Service decomposition**

A service should represent a cohesive business capability rather than merely a database table or technical layer.

Bad decomposition:

- User Controller Service.
- User Database Service.
- User Validation Service.

Better decomposition:

- Customer Management.
- Order Management.
- Payment Processing.
- Inventory Management.

### **Service boundary selection criteria**

Evaluate:

1. Business responsibility.
2. Data ownership.
3. Change frequency.
4. Team ownership.
5. Transaction boundaries.
6. Scalability requirements.
7. Security requirements.
8. Availability requirements.
9. Operational cost.
10. Dependency count.

### **Signs of bad boundaries**

- Frequent cross-service transactions.
- Shared database writes.
- Excessive synchronous calls.
- Cyclic dependencies.
- Coordinated deployments.
- Repeated duplicated business rules.

## **7. Synchronous communication**

### **REST**

REST is an architectural style for resource-oriented interactions.

Principles include:

- Client-server.
- Statelessness.
- Cacheability.
- Uniform interface.
- Layered system.
- Optional code-on-demand.

Typical HTTP methods:

| Method | Typical behavior |
| ------ | ---------------- |
| GET    | Read             |
| POST   | Create/process   |
| PUT    | Replace          |
| PATCH  | Partial update   |
| DELETE | Delete           |

### **gRPC**

Uses Protocol Buffers and HTTP/2.

Supports:

- Unary RPC.
- Server streaming.
- Client streaming.
- Bidirectional streaming.

Advantages:

- Compact serialization.
- Strong contracts.
- Code generation.
- Efficient communication.

### **GraphQL**

Clients request specific fields through a schema.

Advantages:

- Flexible data fetching.
- Avoids over-fetching in many use cases.
- Aggregates data across sources.

Problems:

- Query complexity.
- Resolver performance.
- N+1 queries.
- Caching complexity.
- Authorization complexity.

### **API Gateway**

An API gateway provides a controlled entry point for clients.

Responsibilities:

- Routing.
- Authentication.
- Rate limiting.
- TLS termination.
- Request transformation.
- Response aggregation.
- API analytics.

Avoid placing all business logic in the gateway.

### **Backend for Frontend**

A BFF provides client-specific APIs.

Example:

- Mobile BFF.
- Web BFF.
- Partner API.

It reduces client complexity but introduces additional services to maintain.

## **8. Asynchronous communication**

A producer sends messages without waiting for the consumer to finish processing.

Advantages:

- Decoupling.
- Better burst handling.
- Independent scaling.
- Improved resilience against temporary downstream outages.

Disadvantages:

- Eventual consistency.
- Duplicate delivery.
- Message ordering challenges.
- More complex debugging.
- Schema evolution.

### **Command vs event**

- Command: asks a system to perform an action.
- Event: announces that something happened.

Example:

`ReserveInventory` is a command.

`InventoryReserved` is an event.

Commands generally have an intended recipient. Events may have many subscribers.

## **9. Service discovery**

Service discovery enables dynamic identification of service instances.

Types:

**Client-side discovery:** Client queries registry and selects an instance.

**Server-side discovery:** Client contacts a load balancer that selects an instance.

Examples:

- Kubernetes DNS.
- Consul.
- etcd-based registries.

Consider registration, deregistration, health status, caching, and stale endpoints.

## **10. Configuration management**

Configuration should be externalized from application binaries.

Store:

- Feature flags.
- Environment configuration.
- Service endpoints.
- Resource limits.
- Non-secret operational settings.

Secrets should be managed separately.

Important principles:

- Validate configuration.
- Version configuration.
- Support rollback.
- Control dynamic updates.
- Audit sensitive changes.
- Avoid inconsistent configuration rollout.

# **SECTION 7 — MICROservices DESIGN PATTERNS**

## **11. Essential patterns**

| Pattern               | Problem solved                  | Main trade-off          |
| --------------------- | ------------------------------- | ----------------------- |
| API Gateway           | Multiple client entry points    | Central bottleneck      |
| BFF                   | Client-specific requirements    | More services           |
| Database per Service  | Data ownership                  | Cross-service queries   |
| Saga                  | Distributed workflow            | Compensation complexity |
| CQRS                  | Different read/write needs      | More models             |
| Event Sourcing        | Historical state reconstruction | Event management        |
| Outbox                | Database/event atomicity gap    | Relay complexity        |
| Inbox                 | Duplicate message processing    | Deduplication storage   |
| Circuit Breaker       | Repeated failed calls           | Fallback complexity     |
| Bulkhead              | Failure isolation               | Resource overhead       |
| Strangler Fig         | Incremental modernization       | Migration complexity    |
| Anti-Corruption Layer | Protect domain boundaries       | Translation overhead    |
| API Composition       | Cross-service query             | Runtime fan-out         |
| Materialized View     | Fast aggregated reads           | Projection lag          |
| Sidecar               | Cross-cutting capabilities      | Extra resource usage    |

### **Circuit breaker**

States:

1. Closed: requests allowed.
2. Open: requests rejected or sent to fallback.
3. Half-open: limited test requests allowed.

Purpose: stop repeated calls to unhealthy dependencies.

### **Bulkhead**

Separates resource pools so one failing dependency cannot exhaust all system resources.

Example:

Payment calls use a separate thread pool from product searches.

### **Retry**

Use retries only when:

- The operation is transiently failing.
- The operation is safe to retry or protected by idempotency.
- The retry budget is not exhausted.

Use exponential backoff with jitter.

Example:

\\[ Delay_n = \min(MaxDelay,BaseDelay \times 2^n) \\]

Then add randomized jitter.

Avoid retrying indefinitely.

### **Timeout hierarchy**

The downstream timeout should normally be shorter than the caller's remaining deadline.

Propagate deadlines rather than allowing every service to independently wait for the same full duration.

# **SECTION 8 — DATABASE ARCHITECTURE**

## **12. Relational databases**

Relational databases store structured data in tables and enforce relationships through constraints.

Examples: PostgreSQL, MySQL, SQL Server.

### **ACID properties**

- Atomicity: all transaction operations succeed or none do.
- Consistency: transactions preserve defined database invariants.
- Isolation: concurrent transactions behave according to the selected isolation level.
- Durability: committed changes survive supported failures.

### **Transaction isolation levels**

| Isolation        | Main guarantee                                          | Possible anomalies                   |
| ---------------- | ------------------------------------------------------- | ------------------------------------ |
| Read Uncommitted | Weakest isolation                                       | Dirty reads                          |
| Read Committed   | No dirty reads                                          | Non-repeatable reads, phantoms       |
| Repeatable Read  | Stable repeated reads, implementation-dependent details | Some anomalies may remain            |
| Serializable     | Equivalent to serial execution                          | Transaction aborts/retries may occur |

Always check the database's actual isolation implementation rather than assuming every engine behaves identically.

### **MVCC**

Multi-Version Concurrency Control maintains multiple versions of records.

Readers can access an appropriate snapshot without necessarily blocking writers.

Benefits:

- Better read/write concurrency.
- Reduced reader-writer blocking.
- Snapshot-based isolation.

Costs:

- Old versions require cleanup.
- Long-running transactions can retain old versions.
- Storage and vacuum/compaction overhead.

### **Indexes**

An index accelerates data lookup by maintaining an additional structure.

Types:

- B-tree.
- Hash.
- Bitmap.
- GiST.
- GIN.
- BRIN.
- Composite index.
- Partial index.
- Unique index.

Index trade-offs:

- Faster reads.
- Additional storage.
- Slower writes.
- Maintenance overhead.

Example:

```sql
CREATE INDEX idx_orders_customer_created
ON orders(customer_id, created_at);
```

Column order matters for composite indexes and query patterns.

### **Query optimization**

Understand:

- EXPLAIN.
- EXPLAIN ANALYZE.
- Sequential scans.
- Index scans.
- Nested loop joins.
- Hash joins.
- Merge joins.
- Cardinality estimation.
- Selectivity.
- Statistics.
- Query plan caching.

Never assume an index guarantees a faster query.

## **13. NoSQL databases**

NoSQL databases are optimized for different data models and access patterns.

| Database type | Data model               | Typical examples |
| ------------- | ------------------------ | ---------------- |
| Key-value     | Key and value            | Redis, DynamoDB  |
| Document      | JSON-like documents      | MongoDB          |
| Wide-column   | Rows and column families | Cassandra        |
| Graph         | Nodes and edges          | Neo4j            |
| Search        | Inverted indexes         | Elasticsearch    |
| Time-series   | Time-oriented records    | TimescaleDB      |

### **Database selection**

Choose based on:

- Access patterns.
- Read/write ratio.
- Consistency requirements.
- Query complexity.
- Data volume.
- Partitioning requirements.
- Operational maturity.
- Cost.

Do not choose NoSQL simply because an application uses microservices.

## **14. Database per service**

Each microservice owns its persistence model.

Example:

- Order Service → PostgreSQL.
- Product Service → PostgreSQL.
- Session Service → Redis.
- Event Service → Kafka.
- Search Service → Elasticsearch.

One service must not directly access another service's private database.

Instead use:

- APIs.
- Events.
- Read models.
- Data replication through controlled integration mechanisms.

### **Polyglot persistence**

Using different storage technologies for different workload requirements.

Advantages:

- Workload-specific optimization.
- Independent database scaling.
- Appropriate data modeling.

Disadvantages:

- More operational complexity.
- More skills required.
- More backup and recovery procedures.
- More consistency challenges.

## **15. Database replication**

**Synchronous replication:** Commit waits for required replica acknowledgment.

Advantages:

\- Stronger durability or consistency guarantees, depending on configuration.

Disadvantages:

- Higher latency.
- Reduced write availability during certain failures.

**Asynchronous replication:** Primary does not wait for replicas.

Advantages:

- Lower write latency.
- Better geographic flexibility.

Disadvantages:

- Replication lag.
- Potential data loss during failover.

### **Replication lag problems**

Example:

1. Customer updates profile.
2. Primary database commits.
3. Read replica has not received update.
4. Customer reads stale profile.

Solutions:

- Read from primary for critical read-after-write paths.
- Session consistency.
- Wait for replication position.
- Route sensitive reads to a sufficiently current replica.

## **16. Database sharding**

Sharding divides records among independent database instances.

Example:

```plaintext
User ID 1–1M       -> Shard A
User ID 1M–2M      -> Shard B
User ID 2M–3M      -> Shard C
```

Range sharding can create hotspots.

Hash sharding provides better distribution but makes range queries harder.

### **Resharding**

When a shard becomes too large:

1. Define the new partition strategy.
2. Allocate new capacity.
3. Copy existing data.
4. Capture concurrent changes.
5. Validate checksums and record counts.
6. Switch routing.
7. Monitor.
8. Retain rollback capability.

### **Online schema migration**

A safe migration usually follows expand-and-contract:

1. Add a backward-compatible field or table.
2. Deploy code supporting old and new schemas.
3. Dual-read or backfill where necessary.
4. Switch writes.
5. Validate.
6. Remove old code.
7. Remove obsolete schema later.

Never assume a database migration and application deployment happen atomically.

# **SECTION 9 — DISTRIBUTED TRANSACTIONS**

## **17. Why distributed transactions are difficult**

A local database transaction can atomically update several tables.

A microservice transaction may involve several independent databases.

Example:

```plaintext
Order Service
     |
     v
Inventory Service
     |
     v
Payment Service
     |
     v
Shipping Service
```

There is no automatic ACID transaction across all these databases.

The system must coordinate workflow state, failures, retries, and compensation.

## **18. Two-phase commit (2PC)**

[Don’t Build a Distributed System Until You Master These 5 Fundamentals | by Simranjeet Singh | Mar, 2026 | Medium](https://images.openai.com/static-rsc-4/B1Q1udlwiGmHfTJ8OaClhnXsCugqIeczstcK1ZThyhCavEL7lb7y1ncTEIaLHQKu0gSU7tZfHWhWpnAhciFq3LBnJS599VHf5HCE0npvG_eQIfUj9iP4eAnXDSYUOZLdyWvw_5wsLndubBU6dniVk_TSBo8Z9zmfto2xq1kTECQ?purpose=inline)

[medium.com](https://medium.com/%40simranjeetsingh1497/dont-build-a-distributed-system-until-you-master-these-5-fundamentals-ba7281ff5274?utm_source=chatgpt.com)

Phase 1: Prepare.

- Coordinator asks participants to prepare.
- Each participant checks whether it can commit.
- Participants prepare and hold required resources.

Phase 2: Commit or abort.

- Coordinator sends the final decision.
- Participants commit or roll back.

Problems:

- Coordinator failure.
- Blocking participants.
- Long-held locks.
- Network partitions.
- Operational complexity.

2PC can be appropriate when strong atomicity is essential and infrastructure supports it, but it is often unsuitable for long-running business workflows.

## **19. Saga pattern**

Saga decomposes a distributed transaction into local transactions.

Each successful step may have a compensating action.

Example:

| Step | Operation         | Compensation      |
| ---- | ----------------- | ----------------- |
| 1    | Create order      | Cancel order      |
| 2    | Reserve inventory | Release inventory |
| 3    | Charge payment    | Refund payment    |
| 4    | Create shipment   | Cancel shipment   |

[Distributed Transactions Are the Root of All Complexity](https://images.openai.com/static-rsc-4/M01z8mlYI4vjAeswra2ojXEoFP0WEhmuowO47vnWO7r7qZyi4UiGtjN_dUyx4JVb9D0q1PNAVoE4To4Bui-VzmIDMlH3myXiWyiiEXTlSXo7Nns-50cRoUaD7ONySr4lcz_bgkDwcc0Kjh_04ge17dceQvn0gmcO2kzpBq3un-s?purpose=inline)

[newsletter.systemdesignclassroom.com](https://newsletter.systemdesignclassroom.com/p/distributed-transactions-are-the-root-of-all-complexity?utm_source=chatgpt.com)

### **Choreography Saga**

Services react to events.

Example:

```plaintext
OrderCreated
     |
InventoryReserved
     |
PaymentCompleted
     |
ShipmentCreated
```

Advantages:

- Decentralized.
- Fewer orchestration dependencies.

Disadvantages:

- Complex workflow visibility.
- Event dependencies can become difficult to manage.
- Business process becomes distributed across services.

### **Orchestration Saga**

A central orchestrator controls the workflow.

Advantages:

- Explicit workflow state.
- Easier monitoring.
- Centralized failure handling.

Disadvantages:

- Orchestrator complexity.
- Additional infrastructure.
- Risk of creating a central business bottleneck.

### **Compensation is not rollback**

A compensation is a new business action that attempts to restore an acceptable state.

A payment refund is not identical to undoing a payment transaction.

This distinction is essential in financial workflows.

## **20. Transactional Outbox**

Problem:

1. Database transaction commits.
2. Event publishing fails.
3. Other services never learn about the change.

The Outbox pattern solves the atomicity gap.

Within one local database transaction:

```plaintext
BEGIN;

UPDATE orders
SET status = 'CONFIRMED'
WHERE id = 100;

INSERT INTO outbox_events (...);

COMMIT;
```

A separate publisher reads the Outbox and sends events to the broker.

Important:

- The publisher may send duplicates.
- Consumers should be idempotent.
- Outbox cleanup and monitoring are necessary.
- CDC can be used instead of polling.

## **21. Inbox and deduplication**

An Inbox records processed message identifiers.

```plaintext
BEGIN;

INSERT INTO processed_messages(message_id);

UPDATE business_data;

COMMIT;
```

The unique message ID prevents duplicate business processing.

The Inbox insertion and business update must share the same local transaction for the guarantee to hold.

### **Exactly-once processing**

Distinguish three things:

1. Exactly-once message delivery.
2. Exactly-once stream processing within a supported system.
3. Exactly-once business effect.

The third requires careful transactional boundaries and idempotency. A broker's exactly-once feature does not automatically guarantee exactly-once effects in an arbitrary external database or payment provider.

# **SECTION 10 — CQRS AND EVENT SOURCING**

## **22. CQRS**

Command Query Responsibility Segregation separates the write model from the read model.

[System Design Interview Cheat Sheet: The 12 API Design Patterns You Need to Know](https://images.openai.com/static-rsc-4/Ej1xrRAbaNBc_feaxADql1gkqaP06hZgJeeMV7xP2OTSGEYZ3qgdnSWYmGU-eUlVJvS9zFAZPHP2yE_FafmAAfFA7_caO14aeJ5-lIkDOXfUOYZJrBb-UYm6FOjE4nLM9-f_3NsVQyD8Gk_O5TkQDIaeqWpDbSrhqMdVJ4N_dVA?purpose=inline)

[designgurus.substack.com](https://designgurus.substack.com/p/12-essential-api-design-patterns?utm_source=chatgpt.com)

Command side:

- Validates commands.
- Enforces business rules.
- Updates domain state.

Query side:

- Provides optimized read models.
- Supports reporting.
- Supports denormalized queries.

Example:

An order is written to the transactional database. Events update a separate read model optimized for customer order history.

Advantages:

- Independent read/write scaling.
- Query-specific data structures.
- Separation of concerns.

Disadvantages:

- Eventual consistency.
- Projection management.
- More infrastructure.
- Rebuild complexity.

CQRS does not require event sourcing.

## **23. Event sourcing**

Instead of storing only current state, event sourcing stores the sequence of business events that produced the state.

Example:

```plaintext
AccountOpened
MoneyDeposited(1000)
MoneyWithdrawn(200)
MoneyDeposited(500)
```

Current balance:

\\[ 1000-200+500=1300 \\]

### **Important components**

- Event store.
- Aggregate.
- Event stream.
- Event append.
- Event replay.
- Snapshot.
- Projection.
- Event handler.
- Event schema.
- Upcaster.

### **Snapshot**

A snapshot stores an aggregate's state at a particular event position.

To reconstruct:

1. Load latest valid snapshot.
2. Read subsequent events.
3. Apply events.
4. Reconstruct current state.

### **Event sourcing problems**

- Event version evolution.
- Replay performance.
- Projection rebuilding.
- Duplicate event processing.
- Event retention.
- Sensitive data deletion.
- Event correction.
- Operational complexity.

Do not use event sourcing for every CRUD application.

# **SECTION 11 — CACHING ARCHITECTURE**

## **24. Why caching?**

Caching stores frequently accessed data in a faster layer to reduce latency and load on underlying systems.

Cache hierarchy:

```plaintext
Client
  |
Browser Cache
  |
CDN
  |
Application Cache
  |
Distributed Cache
  |
Database
```

## **25. Cache patterns**

| Pattern       | Read behavior                           | Write behavior                        |
| ------------- | --------------------------------------- | ------------------------------------- |
| Cache-aside   | Application checks cache, then database | Application invalidates/updates cache |
| Read-through  | Cache loads missing data                | Usually delegated                     |
| Write-through | Cache writes through to storage         | Synchronous storage update            |
| Write-behind  | Cache accepts writes first              | Asynchronous persistence              |
| Write-around  | Writes bypass cache                     | Cache populated on later read         |
| Refresh-ahead | Refresh before expiry                   | Background refresh                    |

### **Cache-aside example**

1. Application checks Redis.
2. Cache miss.
3. Application queries database.
4. Application populates Redis.
5. Application returns result.

### **Cache invalidation**

Hard problem because cached values can become stale.

Strategies:

- TTL.
- Explicit invalidation.
- Versioned keys.
- Event-driven invalidation.
- Write-through updates.
- Cache generation.

### **Common cache problems**

**Cache stampede:** Many requests regenerate the same expired value.

Solutions:

- Single-flight request coalescing.
- Staggered TTL.
- Refresh-ahead.
- Distributed locks, where appropriate.

**Cache penetration:** Repeated requests for nonexistent keys hit the database.

Solutions:

- Negative caching.
- Bloom filters.
- Input validation.

**Cache avalanche:** Many keys expire together.

Solutions:

- Randomized TTL.
- Gradual warming.
- Expiration spreading.

**Hot key:** One key receives disproportionate traffic.

Solutions:

- Local caching.
- Replicated cache reads.
- Key partitioning.
- Request coalescing.

### **Redis concepts**

Understand:

- Strings.
- Hashes.
- Lists.
- Sets.
- Sorted sets.
- Streams.
- Pub/Sub.
- Transactions.
- Lua scripting.
- Persistence.
- RDB.
- AOF.
- Replication.
- Sentinel.
- Cluster.
- Eviction.
- TTL.
- Memory fragmentation.

# **SECTION 12 — SEARCH AND DATA ACCESS**

## **26. Search architecture**

Search engines use inverted indexes.

An inverted index maps terms to the documents containing them.

Example:

```plaintext
"microservices" -> Document 1, Document 3
"distributed"   -> Document 1, Document 2
"database"      -> Document 2, Document 3
```

### **Search pipeline**

1. Data ingestion.
2. Text analysis.
3. Tokenization.
4. Index creation.
5. Query analysis.
6. Candidate retrieval.
7. Ranking.
8. Filtering.
9. Result presentation.

### **Elasticsearch/OpenSearch concepts**

- Cluster.
- Node.
- Index.
- Document.
- Shard.
- Replica.
- Mapping.
- Analyzer.
- Inverted index.
- Segment.
- Refresh.
- Merge.
- Query DSL.
- Aggregations.
- Reindexing.

### **CDC to search index**

Database changes can be captured through Change Data Capture.

Flow:

```plaintext
Database
   |
CDC
   |
Kafka
   |
Search Index Consumer
   |
Elasticsearch
```

The search index becomes an eventually consistent read model.

Important failure scenarios:

- Duplicate changes.
- Out-of-order changes.
- Deleted records.
- Index mapping changes.
- Consumer downtime.
- Full index rebuild.

# **SECTION 13 — MESSAGING AND KAFKA**

## **27. Messaging fundamentals**

A message broker decouples producers and consumers.

Main components:

- Producer.
- Broker.
- Queue or topic.
- Consumer.
- Consumer group.
- Offset.
- Partition.
- Acknowledgment.
- Retention.
- Dead-letter queue.

### **Delivery semantics**

**At-most-once:** A message may be lost but is not redelivered under the delivery model.

**At-least-once:** Messages are redelivered until acknowledged, so duplicates are possible.

**Exactly-once:** A narrowly defined processing guarantee supported by particular transactional mechanisms. It does not imply universal exactly-once business execution.

## **28. Kafka architecture**

[All things Kafka - DEV Community](https://images.openai.com/static-rsc-4/DqEEx-xDjrg5xHA14DxSX52W9GJHkrUypD-yPUoFpY9KkD5eA8pCHjWW8I54BlPfiagvxaX8lEElYTxs50EEeem53qqfevYzhlpkp6boL7E9CPD5rkGHcNHDkgfd-AKMLzUnihPTo3CSJ-X1XPWUaQAlBORYa1hIhbB9zzW5SZY?purpose=inline)

[dev.to](https://dev.to/alamfatima1999/all-things-kafka-3cdb?utm_source=chatgpt.com)

Kafka is a distributed event streaming platform built around partitioned, replicated append-only logs.

### **Core components**

**Topic:** Logical event stream.

**Partition:** Ordered log within a topic.

**Broker:** Kafka server.

**Producer:** Publishes records.

**Consumer:** Reads records.

**Consumer group:** Coordinates consumption among group members.

**Offset:** Position within a partition.

**Replication factor:** Number of copies of partition data.

**ISR:** In-sync replicas.

### **Kafka partitioning**

A topic contains multiple partitions.

Example:

```plaintext
Topic: orders

Partition 0 -> Order A, Order D, Order G
Partition 1 -> Order B, Order E, Order H
Partition 2 -> Order C, Order F, Order I
```

Ordering is guaranteed within a partition, not globally across the topic.

Use a business key such as order ID when events for one entity must remain ordered.

### **Producer acknowledgment**

- `acks=0`: no broker acknowledgment.
- `acks=1`: leader acknowledgment.
- `acks=all`: acknowledgment after required in-sync replicas acknowledge.

The actual durability guarantee also depends on replication factor, ISR configuration, minimum ISR, and failure assumptions.

### **Producer idempotence**

Kafka producer idempotence prevents certain duplicate writes caused by producer retries within the supported producer protocol.

It does not replace consumer-side business idempotency.

### **Consumer offset management**

Offsets indicate how far a consumer has progressed.

Commit only after processing has reached the required durable state.

Incorrect offset handling can cause:

- Lost processing.
- Duplicate processing.
- Repeated messages.

### **Consumer rebalancing**

Kafka redistributes partition assignments when group membership changes.

Causes:

- New consumer joins.
- Consumer leaves.
- Consumer fails.
- Subscription changes.
- Partition count changes.

Rebalances can pause processing and create latency.

### **Kafka log compaction**

Retains the latest value per key, subject to compaction behavior.

Useful for:

- Configuration snapshots.
- Entity state replication.
- Changelog topics.

### **Kafka retention**

Can be time-based or size-based.

Retention and consumer offsets are separate concerns. Consumers must handle data that has expired or become unavailable.

### **Kafka KRaft**

Modern Kafka uses KRaft for metadata management and consensus, replacing ZooKeeper-based metadata coordination in current architectures.

### **Kafka Connect**

Connectors integrate Kafka with databases and external systems.

### **Kafka Streams**

Provides stream-processing capabilities:

- Stateful transformations.
- Joins.
- Aggregations.
- Windowing.
- State stores.

### **Kafka scaling**

Monitor:

- Partition count.
- Broker disk utilization.
- Network throughput.
- Consumer lag.
- Under-replicated partitions.
- Request latency.
- Rebalance frequency.
- ISR shrink events.

### **Kafka interview scenarios**

**Consumer processes a message and crashes before committing its offset.**

The message may be delivered again. Use idempotent processing.

**Producer publishes an event but loses acknowledgment.**

A retry may duplicate the operation unless producer idempotence or business deduplication handles it.

**One partition is overloaded.**

Inspect key distribution and partitioning. A single hot key may limit parallelism.

**Consumer lag increases.**

Investigate processing latency, partition imbalance, consumer capacity, downstream dependencies, and broker throughput.

# **SECTION 14 — EVENT-DRIVEN ARCHITECTURE**

## **29. Event-driven design**

Event-driven systems communicate through events rather than requiring every component to call another synchronously.

[50 System Design Patterns Every Engineer Should Know in 90 Minutes \[2026 Edition\]](https://images.openai.com/static-rsc-4/pdePHCk2LEzS09TwaQ7UBkAzv3DZmVuBP4I4zdNp3c-tLtaqdkqV8jyWve6i1cXC39bgz8T4btAklKOuqIaRoQrIcfOUgLcT43weZrjfiPS8xRL65RqeUnXFy4KApKRRWJIAWqL7kWYfsHt1zdSFbVs9HZ5_yNxgCibKo4UPfVw?purpose=inline)

[designgurus.substack.com](https://designgurus.substack.com/p/50-system-design-patterns-every-engineer?utm_source=chatgpt.com)

### **Event types**

- Domain event: meaningful business occurrence.
- Integration event: event shared across service boundaries.
- Notification event: announces that something happened.
- Event-carried state transfer: event includes enough state for consumers to act without immediately querying the producer.

### **Event design best practices**

Include:

- Event ID.
- Event type.
- Schema version.
- Aggregate ID.
- Timestamp.
- Correlation ID.
- Causation ID.
- Producer.
- Payload.

Example:

```json
{
  "eventId": "evt-100",
  "eventType": "OrderConfirmed",
  "schemaVersion": 1,
  "aggregateId": "order-500",
  "correlationId": "request-200",
  "occurredAt": "2026-12-26T10:00:00Z",
  "payload": {
    "orderId": "order-500",
    "customerId": "customer-20"
  }
}
```

### **Event choreography vs orchestration**

Choreography: Services react to events independently.

Orchestration: A workflow controller coordinates actions.

Choose based on workflow complexity, visibility, compensation, and operational requirements.

### **Event schema evolution**

Prefer backward-compatible additive changes.

For example:

- Add optional fields.
- Avoid changing field meaning.
- Avoid reusing deleted field numbers in Protocol Buffers.
- Support multiple schema versions during migrations.

# **SECTION 15 — STREAM PROCESSING**

## **30. Stream processing fundamentals**

Stream processing continuously processes incoming records.

Unlike batch processing, it does not require the complete dataset before computation begins.

### **Time concepts**

- Event time: when event occurred.
- Processing time: when system processed event.
- Ingestion time: when system received event.
- Watermark: estimate that events up to a given event time are unlikely to arrive later.

### **Window types**

- Tumbling window: fixed, non-overlapping.
- Sliding window: overlapping.
- Session window: grouped by periods of activity.

### **Stream processing operations**

- Filtering.
- Mapping.
- Aggregation.
- Joining.
- Grouping.
- Windowing.
- Stateful processing.
- Deduplication.
- Enrichment.

### **Checkpointing**

Periodically saves processing state to durable storage.

On failure, the system restores state and resumes from a checkpoint.

### **Backpressure**

Occurs when downstream components cannot process data as quickly as upstream components produce it.

Solutions:

- Slow producers.
- Increase consumer capacity.
- Buffer carefully.
- Batch operations.
- Apply admission control.
- Reduce expensive processing.

### **Technologies**

- Apache Flink: sophisticated stateful streaming.
- Kafka Streams: Kafka-native stream processing.
- Spark Structured Streaming: streaming and batch data workloads.
- Apache Beam: unified programming model across execution engines.

# **SECTION 16 — RESILIENCE AND FAULT TOLERANCE**

## **31. Fault tolerance**

Fault tolerance means continuing to provide acceptable service despite component failures.

### **Failure categories**

- Process crash.
- Machine failure.
- Network partition.
- DNS failure.
- Database outage.
- Broker failure.
- Resource exhaustion.
- Dependency failure.
- Configuration error.
- Deployment failure.
- Data corruption.

### **Retry strategy**

Use:

- Bounded retries.
- Exponential backoff.
- Randomized jitter.
- Retry budgets.
- Idempotency.
- Retry classification.

Do not retry permanent failures such as invalid input or unauthorized requests.

### **Circuit breaker**

Protects services from repeatedly calling an unhealthy dependency.

### **Bulkhead**

Separates resource pools to prevent one dependency from consuming all resources.

### **Timeout**

Limits waiting time.

Always distinguish:

- Connection timeout.
- TLS handshake timeout.
- Read timeout.
- Write timeout.
- Overall request deadline.

### **Hedged requests**

Send a duplicate request to another replica if the original is slow.

Use carefully:

- Cancel losing requests where possible.
- Avoid multiplying backend load.
- Restrict to safe operations.
- Apply only where tail-latency improvement justifies extra cost.

### **Load shedding**

Reject low-priority or excess traffic before the entire system collapses.

### **Graceful degradation**

Provide reduced functionality when dependencies fail.

Example:

If recommendation service is unavailable, display popular products rather than failing the entire product page.

### **Health checks**

**Liveness:** Is the process alive?

**Readiness:** Can it accept traffic?

**Startup:** Has it completed initialization?

A health endpoint should not create a cascading dependency check that marks every service unhealthy because one downstream service is unavailable.

# **SECTION 17 — SRE AND RELIABILITY ENGINEERING**

## **32. SRE fundamentals**

Site Reliability Engineering applies software engineering principles to operations and reliability.

### **SLI**

Service Level Indicator: measured reliability or performance metric.

Examples:

- Request success ratio.
- P99 latency.
- Availability.
- Queue processing delay.

### **SLO**

Service Level Objective: target for an SLI.

Example:

99.9% of eligible requests succeed over a rolling 30-day period.

### **SLA**

Service Level Agreement: contractual or formal commitment, often with consequences for non-compliance.

### **Error budget**

If the availability SLO is 99.9%, the error budget is the remaining 0.1% of eligible service time or requests, depending on the SLI definition.

Error budgets balance reliability and release velocity.

### **Reliability metrics**

| Metric | Meaning                           |
| ------ | --------------------------------- |
| MTTR   | Mean time to repair/recover       |
| MTTD   | Mean time to detect               |
| MTTA   | Mean time to acknowledge          |
| MTBF   | Mean time between failures        |
| RTO    | Maximum targeted recovery time    |
| RPO    | Maximum targeted data loss window |

### **Incident management**

1. Detect.
2. Triage.
3. Assign incident commander.
4. Establish communication.
5. Mitigate.
6. Recover.
7. Validate.
8. Perform root cause analysis.
9. Write postmortem.
10. Track corrective actions.

### **Blameless postmortem**

Focus on:

- What happened?
- Why did defenses fail?
- Which conditions contributed?
- How was it detected?
- How long did recovery take?
- What systemic improvements are needed?

Do not stop at identifying the engineer who made a mistake.

### **FMEA**

Failure Mode and Effects Analysis identifies possible failure modes, their consequences, likelihood, and detection difficulty.

Use it for critical infrastructure and high-impact architecture decisions.

# **SECTION 18 — HIGH AVAILABILITY AND DISASTER RECOVERY**

## **33. High availability architectures**

### **Active-passive**

One region serves traffic; another is ready to take over.

Advantages:

- Easier operational model.
- Simpler write ownership.

Disadvantages:

- Standby infrastructure cost.
- Failover complexity.
- Potential data loss.

### **Active-active**

Multiple regions serve traffic concurrently.

Advantages:

- Regional latency optimization.
- Better utilization.
- Regional resilience.

Disadvantages:

- Conflict resolution.
- Global consistency.
- Traffic management.
- More complex failover.

### **Multi-AZ vs multi-region**

Multi-AZ protects against availability-zone failures.

Multi-region can protect against broader regional failures but introduces data replication, latency, and consistency challenges.

### **Disaster recovery strategies**

1. Backup and restore.
2. Pilot light.
3. Warm standby.
4. Multi-site active-active.

Recovery time and data loss targets become progressively more demanding and expensive.

### **Disaster recovery testing**

Test:

- Regional isolation.
- Database promotion.
- DNS changes.
- Message replication.
- Data integrity.
- Traffic restoration.
- Application dependencies.
- Rollback.

A backup that has never been restored is not a proven recovery strategy.

# **SECTION 19 — DOCKER AND CONTAINERS**

## **34. Container fundamentals**

Containers isolate processes while sharing the host operating system kernel.

Key Linux concepts:

- Namespaces: isolate process, network, mount, user, and other views.
- cgroups: control resource consumption.
- Capabilities: granular privileges.
- seccomp: restrict system calls.
- Linux security modules: additional security controls.

### **Docker image vs container**

- Image: immutable template.
- Container: running instance of an image.

### **Dockerfile**

```dockerfile
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/application.jar app.jar

USER 10001

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

### **Multi-stage builds**

Separate build and runtime environments to produce smaller runtime images.

### **Container best practices**

- Use minimal trusted base images.
- Pin image versions.
- Avoid root execution.
- Scan dependencies.
- Sign images.
- Keep secrets outside image layers.
- Use resource limits.
- Handle graceful shutdown.
- Configure health checks.
- Generate SBOMs.

### **Container networking**

Understand:

- Bridge networks.
- Host networking.
- Overlay networking.
- Port mapping.
- DNS.
- Service discovery.
- Network isolation.

### **Storage**

Containers are generally ephemeral.

Persistent state should live in:

- Volumes.
- External databases.
- Object storage.
- Persistent storage systems.

# **SECTION 20 — KUBERNETES**

## **35. Kubernetes architecture**

[Medium](https://images.openai.com/static-rsc-4/2vDFHqyK4Ad75qM6I0kvMzisyI8KXCe4CDNovVnj7h7ApF4WO5TFPnuIl19pZQdgtU9Ov4Lft6WFBmPw5P4WIKIoAr96je-FqmzhU0VBEJVQcofJwR9XP_0M3LDrRNiAuBIPZ2-stdAm_H46XxRLyIrAi4y0B_tMvgSs4tCe5f0?purpose=inline)

[medium.com](https://medium.com/%40vijaykumarbangaru45/medium-article-day-3-8989319f5f83?utm_source=chatgpt.com)

Kubernetes orchestrates containers across a cluster.

### **Control plane**

**API Server:** Main control-plane interface.

**etcd:** Distributed key-value store holding cluster state.

**Scheduler:** Assigns unscheduled Pods to nodes.

**Controller Manager:** Runs reconciliation controllers.

### **Worker nodes**

**Kubelet:** Ensures assigned Pods run.

**Container runtime:** Executes containers.

**Kube-proxy:** Implements Service networking behavior where used; modern networking implementations can differ.

### **Core objects**

| Object           | Purpose                               |
| ---------------- | ------------------------------------- |
| Pod              | Smallest deployable unit              |
| Deployment       | Manages stateless replicas            |
| ReplicaSet       | Maintains desired Pod count           |
| StatefulSet      | Manages stable identities and storage |
| DaemonSet        | Runs Pods on selected nodes           |
| Job              | Runs finite work                      |
| CronJob          | Schedules Jobs                        |
| Service          | Stable network endpoint               |
| ConfigMap        | Non-sensitive configuration           |
| Secret           | Sensitive configuration data          |
| Namespace        | Logical resource separation           |
| Ingress          | HTTP routing into a cluster           |
| PersistentVolume | Storage resource                      |
| PVC              | Storage request                       |

### **Declarative reconciliation**

Kubernetes continuously compares:

- Desired state.
- Actual state.

Controllers attempt to make actual state converge toward desired state.

This is the reconciliation loop.

### **Resource requests and limits**

Requests influence scheduling.

Limits constrain resource use.

CPU limits may cause throttling.

Memory limit breaches can cause OOM termination.

### **Scheduling**

- Node affinity.
- Pod affinity.
- Pod anti-affinity.
- Taints.
- Tolerations.
- Topology spread constraints.
- Priority classes.

### **Autoscaling**

**HPA:** Scales replicas.

**VPA:** Recommends or adjusts resource sizing.

**Cluster Autoscaler:** Adjusts cluster node capacity.

**KEDA:** Scales workloads based on external event-driven metrics.

### **Probes**

- Liveness.
- Readiness.
- Startup.

Misconfigured probes can cause restart loops or route traffic to unready applications.

### **Kubernetes networking**

Understand:

- Pod IPs.
- Cluster IP.
- Service discovery.
- CoreDNS.
- CNI.
- Network policies.
- Ingress.
- Gateway API.
- Egress routing.

### **Kubernetes storage**

- PersistentVolume.
- PersistentVolumeClaim.
- StorageClass.
- CSI.
- Volume snapshots.
- Stateful workloads.

### **Helm**

Helm packages Kubernetes manifests into reusable charts.

### **Operators**

Operators use custom resources and controllers to manage application-specific operational behavior.

### **GitOps**

Git is the declared source of truth for infrastructure and application configuration.

Tools:

- Argo CD.
- Flux CD.

### **Kubernetes failure scenarios**

| Failure             | What to investigate               |
| ------------------- | --------------------------------- |
| Pod crash           | Logs, exit code, events           |
| CrashLoopBackOff    | Startup failure, configuration    |
| OOMKilled           | Memory usage and limits           |
| Pending Pod         | Resources, scheduling constraints |
| ImagePullBackOff    | Registry credentials, image       |
| Service unavailable | Endpoints, selectors, readiness   |
| DNS failure         | CoreDNS, network                  |
| Node NotReady       | Kubelet, node health              |
| Deployment stuck    | Readiness, rollout events         |
| PVC Pending         | StorageClass and provisioning     |

### **Advanced topics**

- etcd backup and restoration.
- Control-plane high availability.
- Multi-cluster operations.
- Admission controllers.
- Custom Resource Definitions.
- Network policy enforcement.
- Runtime security.
- Cluster upgrades.
- Capacity planning.
- Multi-tenancy.
- Kubernetes cost management.

# **SECTION 21 — SERVICE MESH**

## **36. Service mesh architecture**

A service mesh manages service-to-service communication infrastructure.

[Service Mesh - KnowledgeShop](https://images.openai.com/static-rsc-4/72LSWrdqeRKdlyyhZoVwVZEldMoKePszjW3-X9x-hvjzn32I4ilu4lw3iMSflrETjhIHAktkr0zE1ZJ1vzVGxxiYjf1XxgMd21ItH2HLQcA39Ou9mfumOpGv42wj60hmbcB-WmObRgsJI6s_F4tlsnIESITNWNqu_2N65bJ28DI?purpose=inline)

[fizalihsan.github.io](https://fizalihsan.github.io/technology/servicemesh.html?utm_source=chatgpt.com)

### **Control plane**

Distributes:

- Routing rules.
- Certificates.
- Identity policies.
- Telemetry configuration.

### **Data plane**

Handles actual traffic through proxies or other supported data-plane mechanisms.

### **Common features**

- Service discovery.
- Traffic routing.
- mTLS.
- Retries.
- Circuit breaking.
- Telemetry.
- Authorization.
- Traffic splitting.
- Fault injection.

### **Envoy**

A high-performance proxy often used as a service mesh data-plane component.

### **Istio and Linkerd**

Provide service mesh functionality, with different operational models and feature sets.

### **Sidecar vs sidecarless**

Sidecar:

- Proxy runs alongside application container.
- Strong traffic interception model.
- Resource and lifecycle overhead.

Sidecarless:

- Uses alternative data-plane deployment approaches.
- Can reduce per-Pod overhead.
- Changes isolation and operational trade-offs.

### **When to use service mesh?**

Use when many services require consistent traffic management, workload identity, encryption, and telemetry.

Avoid introducing one when its operational overhead exceeds the benefits.

# **SECTION 22 — CLOUD ARCHITECTURE**

## **37. Cloud computing fundamentals**

### **Service models**

- IaaS: virtualized compute, storage, networking.
- PaaS: managed application runtime/platform.
- SaaS: complete software service.
- FaaS: event-triggered function execution.

### **Cloud design principles**

- Design for failure.
- Automate infrastructure.
- Use managed services where appropriate.
- Separate environments.
- Apply least privilege.
- Monitor resource consumption.
- Design for elasticity.
- Use infrastructure as code.
- Plan disaster recovery.

### **AWS service mapping**

| Requirement    | AWS             |
| -------------- | --------------- |
| Compute        | EC2             |
| Containers     | ECS, EKS        |
| Functions      | Lambda          |
| Object storage | S3              |
| Relational DB  | RDS, Aurora     |
| NoSQL          | DynamoDB        |
| Cache          | ElastiCache     |
| Queue          | SQS             |
| Pub/Sub        | SNS             |
| Streaming      | Kinesis, MSK    |
| API management | API Gateway     |
| Load balancing | ALB, NLB        |
| DNS            | Route 53        |
| Identity       | IAM             |
| Secrets        | Secrets Manager |
| Monitoring     | CloudWatch      |
| Audit          | CloudTrail      |

### **GCP mapping**

| Requirement              | GCP              |
| ------------------------ | ---------------- |
| Compute                  | Compute Engine   |
| Kubernetes               | GKE              |
| Serverless containers    | Cloud Run        |
| Object storage           | Cloud Storage    |
| Relational               | Cloud SQL        |
| Globally distributed SQL | Spanner          |
| Wide-column              | Bigtable         |
| Cache                    | Memorystore      |
| Messaging                | Pub/Sub          |
| Stream processing        | Dataflow         |
| Monitoring               | Cloud Monitoring |

### **Azure mapping**

| Requirement    | Azure            |
| -------------- | ---------------- |
| Compute        | Virtual Machines |
| Kubernetes     | AKS              |
| Serverless     | Azure Functions  |
| Object storage | Blob Storage     |
| Relational     | Azure SQL        |
| NoSQL          | Cosmos DB        |
| Messaging      | Service Bus      |
| Streaming      | Event Hubs       |
| Identity       | Entra ID         |
| Secrets        | Key Vault        |
| Monitoring     | Azure Monitor    |

### **VPC architecture**

A Virtual Private Cloud is an isolated logical network.

Important concepts:

- CIDR.
- Public subnets.
- Private subnets.
- Route tables.
- Internet gateway.
- NAT gateway.
- Security groups.
- Network ACLs.
- VPC peering.
- Private endpoints.
- VPN.
- Direct connectivity.

### **Multi-cloud vs hybrid cloud**

Hybrid cloud combines on-premises and cloud environments.

Multi-cloud uses multiple cloud providers.

Multi-cloud is not automatically more resilient. It increases identity, networking, governance, observability, and portability complexity.

# **SECTION 23 — INFRASTRUCTURE AS CODE AND PLATFORM ENGINEERING**

## **38. Infrastructure as Code**

IaC manages infrastructure through version-controlled definitions.

### **Declarative vs imperative**

Declarative:

- Specify desired state.
- Tool determines required actions.

Imperative:

\- Specify execution steps.

### **Terraform concepts**

- Providers.
- Resources.
- Data sources.
- Variables.
- Outputs.
- Modules.
- State.
- Backends.
- State locking.
- Plan.
- Apply.
- Destroy.

### **State management**

Terraform state maps declared resources to real infrastructure.

Protect state because it may contain sensitive values.

Use remote storage, access controls, locking, backups, and separate environments.

### **Drift detection**

Infrastructure drift occurs when actual infrastructure differs from declared configuration.

Detect and reconcile drift before it creates production surprises.

### **Platform engineering**

Platform engineering creates reusable internal infrastructure and workflows for developers.

A platform should offer:

- Self-service.
- Standardized deployment.
- Security defaults.
- Observability.
- Service templates.
- Golden paths.
- Developer portals.
- Infrastructure APIs.

### **Backstage**

An internal developer portal that can provide:

- Software catalog.
- Service ownership.
- Templates.
- Documentation.
- Developer workflows.

### **Team Topologies**

- Stream-aligned team.
- Platform team.
- Enabling team.
- Complicated subsystem team.

The objective is to optimize team interaction and cognitive load.

# **SECTION 24 — SECURITY ARCHITECTURE**

## **39. Security fundamentals**

The CIA triad:

- Confidentiality.
- Integrity.
- Availability.

### **Authentication vs authorization**

Authentication answers: Who are you?

Authorization answers: What are you allowed to do?

### **RBAC**

Role-Based Access Control assigns permissions through roles.

Example:

```plaintext
ADMIN -> Read, Write, Delete
USER  -> Read, Create
GUEST -> Read
```

### **ABAC**

Attribute-Based Access Control evaluates attributes of users, resources, actions, and context.

Useful for complex enterprise authorization.

## **40. OAuth 2.0 and OpenID Connect**

OAuth 2.0 is an authorization framework.

OpenID Connect adds authentication and identity information.

### **Important flows**

**Authorization Code with PKCE**

- Common for mobile and browser-based public clients.
- Uses a code challenge and verifier.

**Client Credentials**

- Used for machine-to-machine authorization.
- Suitable for service identities with appropriate scopes.

### **JWT**

A JSON Web Token commonly contains:

- Header.
- Payload.
- Signature.

Claims can include:

- `iss`: issuer.
- `sub`: subject.
- `aud`: audience.
- `exp`: expiration.
- `iat`: issued at.
- `nbf`: not before.

JWT is generally signed, not encrypted.

Do not place secrets or unnecessary personal information in its payload.

Validate:

- Signature.
- Algorithm allowlist.
- Issuer.
- Audience.
- Expiration.
- Not-before claim.
- Required scopes or roles.

### **Token security**

- Short access-token lifetime.
- Secure refresh-token handling.
- Token rotation.
- Revocation strategy.
- Audience restriction.
- Least privilege.
- Secure storage.
- TLS everywhere.

## **41. Service-to-service security**

### **mTLS**

Both client and server authenticate using certificates.

Provides:

- Mutual authentication.
- Encrypted transport.
- Workload identity when correctly configured.

### **SPIFFE/SPIRE**

SPIFFE defines a standard for workload identities.

SPIRE can issue and manage workload identities.

### **Zero trust**

Never assume network location establishes trust.

Verify:

- Identity.
- Device/workload.
- Permissions.
- Request context.
- Resource sensitivity.

## **42. Application security**

Important OWASP risks:

- Broken access control.
- Cryptographic failures.
- Injection.
- Insecure design.
- Security misconfiguration.
- Vulnerable components.
- Authentication failures.
- Integrity failures.
- Logging and monitoring failures.
- SSRF.

### **Additional controls**

- Input validation.
- Output encoding.
- Parameterized SQL.
- CSRF protection where applicable.
- Secure cookies.
- CSP.
- Rate limiting.
- Dependency scanning.
- SBOM.
- Container scanning.
- Image signing.
- Secrets rotation.
- Encryption at rest.
- Key management.
- Audit logging.

### **Compliance**

Understand:

- GDPR.
- PCI DSS.
- SOC 2.
- ISO 27001.
- Data residency.
- Data retention.
- Right to deletion.
- Auditability.
- Least privilege.

# **SECTION 25 — OBSERVABILITY**

## **43. Observability fundamentals**

Observability helps infer internal system behavior from external outputs.

Three main pillars:

1. Logs.
2. Metrics.
3. Traces.

### **Logging**

Prefer structured logs.

Example:

```json
{
  "timestamp": "2026-12-26T10:00:00Z",
  "level": "ERROR",
  "service": "payment-service",
  "traceId": "trace-100",
  "orderId": "order-500",
  "message": "Payment provider timeout"
}
```

Avoid:

- Logging passwords.
- Logging access tokens.
- Logging sensitive personal data.
- Unbounded high-volume debug logging.

### **Metrics**

**Counter:** Monotonically increasing measurement.

**Gauge:** Value that can increase or decrease.

**Histogram:** Distribution of observed values in buckets.

**Summary:** Statistical observations, often including quantiles.

### **RED method**

- Rate.
- Errors.
- Duration.

Useful for request-oriented services.

### **USE method**

- Utilization.
- Saturation.
- Errors.

Useful for infrastructure resources.

### **Golden signals**

- Latency.
- Traffic.
- Errors.
- Saturation.

### **Distributed tracing**

[What is Distributed Tracing? Full guide](https://images.openai.com/static-rsc-4/529RUaF_qMOmePBdyNKGvZxBo0DfzxunNgEFUDi_Ipi5o6DoAyuggbuHf8lWMyD_Vpu3Ot6cu0_7IrzCUGlcWfWcoEzV3oNiAv0yRM1W9PdHkc5ExIhck2GCR0_vWRyeCBzxw2nQUdsqSg2yyUG5fESdNRFTKf15kHKlDTbwSe4?purpose=inline)

[wallarm.com](https://www.wallarm.com/what/what-is-distributed-tracing-full-guide?utm_source=chatgpt.com)

A trace represents one logical operation across multiple components.

A span represents a unit of work.

Trace context propagates across:

- HTTP.
- gRPC.
- Messaging.
- Async workflows.

### **OpenTelemetry**

Provides vendor-neutral instrumentation and telemetry collection.

Understand:

- SDK.
- API.
- Collector.
- Exporters.
- Resource attributes.
- Context propagation.
- Sampling.
- Semantic conventions.

### **Sampling**

Head-based sampling makes decisions near trace creation.

Tail-based sampling makes decisions after observing trace information.

Tail sampling can preserve unusual or slow traces but requires buffering and more infrastructure.

### **Observability tools**

- Prometheus.
- Grafana.
- OpenTelemetry.
- Jaeger.
- Tempo.
- Loki.
- Elasticsearch.
- Datadog.
- New Relic.
- Dynatrace.

### **Alerting best practices**

Alert on user impact and actionable symptoms rather than every internal event.

Use:

- SLO-based alerts.
- Error budget burn alerts.
- Dependency health.
- Queue lag.
- Saturation.
- Latency percentiles.

# **SECTION 26 — PERFORMANCE ENGINEERING**

## **44. Performance fundamentals**

### **Latency percentiles**

Suppose 10,000 requests have the following distribution:

- P50 = 30 ms.
- P90 = 70 ms.
- P95 = 100 ms.
- P99 = 400 ms.
- P99.9 = 1,500 ms.

The average may look acceptable while a meaningful number of users experience very slow requests.

Always understand tail latency.

### **Little's Law**

\\[ L=\lambda W \\]

Where:

- L = average number of items in the system.
- λ = arrival rate.
- W = average time spent in the system.

Example:

If 100 requests arrive per second and average processing time is 0.2 seconds:

\\[ L=100\times0.2=20 \\]

Approximately 20 requests are in the system on average.

### **Amdahl's Law**

The maximum speedup from parallelization is limited by the sequential fraction.

\\[ Speedup=\frac{1}{(1-P)+P/N} \\]

Where P is the parallelizable portion and N is the number of processors.

### **Performance bottlenecks**

- CPU saturation.
- Memory pressure.
- Garbage collection.
- Lock contention.
- Slow database queries.
- Connection pool exhaustion.
- Network latency.
- Serialization.
- Disk I/O.
- Thread starvation.
- Queue buildup.
- External API latency.

### **Performance testing**

| Test               | Purpose                        |
| ------------------ | ------------------------------ |
| Load testing       | Expected workload              |
| Stress testing     | Find breaking point            |
| Spike testing      | Sudden traffic increase        |
| Soak testing       | Long-duration stability        |
| Capacity testing   | Determine sustainable capacity |
| Regression testing | Detect performance degradation |

### **Profiling**

Use:

- CPU profiles.
- Heap profiles.
- Allocation profiles.
- Thread dumps.
- Flame graphs.
- Continuous profiling.

### **Optimization process**

1. Establish baseline.
2. Define performance target.
3. Measure bottleneck.
4. Form hypothesis.
5. Change one major variable.
6. Benchmark.
7. Compare.
8. Validate under realistic traffic.
9. Monitor production.

Never optimize based only on intuition.

# **SECTION 27 — TESTING MICROservices**

## **45. Testing pyramid**

[Microservices Testing: Effective Strategies, Test Types & Tools | Cortex](https://images.openai.com/static-rsc-4/xEGxYwJgiLqgr1lMS4BhjW2X17hN9bC1LOhkT2IqvAgmMw1vIcYVb3WojzDH_lg6AmYVccnt30F57_MTC43TwEFIScHcXOQsfRtDvLfc6X8AR82528BHlqPKBe-31xhLVwS7uSgHUSd-fEHmDOovgVb1u5GWGqjyDZsfpgZ9z3E?purpose=inline)

[cortex.io](https://www.cortex.io/post/an-overview-of-the-key-microservices-testing-strategies-types-of-tests-the-best-testing-tools?utm_source=chatgpt.com)

### **Unit testing**

Tests a small isolated unit.

Fast and numerous.

### **Integration testing**

Tests interactions between components such as application and database.

### **Component testing**

Tests one service with its dependencies controlled or simulated.

### **Contract testing**

Verifies that service providers and consumers agree on interfaces.

Consumer-driven contract testing can detect incompatible changes before deployment.

### **End-to-end testing**

Tests complete business workflows.

Use selectively because end-to-end tests can be slow and fragile.

### **Testcontainers**

Runs real infrastructure dependencies in containers during tests.

Useful for:

- PostgreSQL.
- Kafka.
- Redis.
- RabbitMQ.
- Elasticsearch.

### **Chaos testing**

Introduces controlled faults to validate system behavior.

Examples:

- Kill a Pod.
- Delay network traffic.
- Block a dependency.
- Terminate a broker.
- Exhaust a resource.
- Introduce database latency.

Chaos experiments should have defined hypotheses, blast-radius controls, monitoring, and rollback procedures.

### **Distributed workflow testing**

Test:

- Duplicate events.
- Delayed events.
- Out-of-order events.
- Consumer restarts.
- Partial workflow completion.
- Compensation failures.
- Database failures.
- Broker outages.

# **SECTION 28 — CI/CD AND RELEASE ENGINEERING**

## **46. CI/CD**

Continuous Integration:

- Developers merge frequently.
- Automated builds run.
- Automated tests validate changes.

Continuous Delivery:

- Software remains deployable.
- Releases can be promoted through controlled stages.

Continuous Deployment:

\- Validated changes are automatically released to production.

### **Pipeline**

```plaintext
Commit
  |
Build
  |
Unit Tests
  |
Security Scanning
  |
Integration Tests
  |
Container Build
  |
Artifact Registry
  |
Deployment
  |
Smoke Tests
  |
Production Monitoring
```

### **Deployment strategies**

**Rolling deployment:** Replace instances progressively.

**Blue-green:** Maintain two environments and switch traffic.

**Canary:** Expose a small portion of traffic to a new version.

**Shadow:** Duplicate traffic to a new version without using its response for normal user behavior.

**Feature flags:** Separate feature activation from software deployment.

### **Zero-downtime deployments**

Require:

- Backward-compatible APIs.
- Database expand-and-contract migrations.
- Graceful connection draining.
- Readiness checks.
- Compatible event schemas.
- Safe rollback.
- Progressive traffic shifting.

### **Release metrics**

- Deployment frequency.
- Lead time for changes.
- Change failure rate.
- Time to restore service.

These are commonly used software delivery performance measures.

# **SECTION 29 — PRODUCTION OPERATIONS**

## **47. Production readiness**

Before releasing a service, verify:

**Architecture**

- Ownership.
- Dependency mapping.
- Capacity.
- Failure isolation.

**Reliability**

- SLO.
- Error budget.
- Timeout.
- Retry.
- Circuit breaker.
- Recovery.

**Observability**

- Metrics.
- Logs.
- Traces.
- Dashboards.
- Alerts.

**Security**

- Authentication.
- Authorization.
- Secret management.
- Encryption.
- Audit logging.

**Operations**

- Runbooks.
- On-call ownership.
- Deployment procedure.
- Rollback procedure.
- Backup and restore.

### **Incident response**

A useful production debugging sequence:

1. Identify affected users.
2. Determine affected service.
3. Establish incident severity.
4. Check recent deployments.
5. Inspect error rate and latency.
6. Inspect dependency health.
7. Check infrastructure saturation.
8. Mitigate.
9. Verify recovery.
10. Document findings.

### **Root cause analysis**

Avoid stopping at the first visible failure.

Example:

A service crashed because of memory exhaustion.

Deeper causes might include:

- Unbounded cache.
- Unexpected traffic.
- Memory leak.
- Incorrect resource limit.
- Excessive concurrency.

The goal is to remove systemic causes, not merely restart the service.

# **SECTION 30 — LARGE-SCALE DISTRIBUTED ARCHITECTURE**

## **48. Internet-scale architecture**

A large distributed system typically requires several layers:

[Cloud Networking & CDN Guide - Wasil Zafar](https://images.openai.com/static-rsc-4/GjVutHxkThwHH5c3bL31iejtNcHWkgiJlp_7XP2ytFt3yKdoL3FvUIrovsJq_UA-H8942dMcQzgrqZDiyiua8KFiSuJq4zqePFBL7xUZhwS-PdFREKSYgWAga0vMSsdGO-lzK82OaTHS7KWdtytJu3mKrLojNQ-qKbaqexgHtfQ?purpose=inline)

[wasilzafar.com](https://www.wasilzafar.com/pages/series/cloud-computing/cloud-networking-cdn-guide.html?utm_source=chatgpt.com)

```plaintext
Users
  |
Global DNS / Traffic Manager
  |
CDN / Edge
  |
Regional Load Balancer
  |
API Gateway
  |
Microservices
  |
Caches / Message Brokers / Databases
```

### **Global traffic management**

Routes users to suitable regions based on:

- Geography.
- Health.
- Capacity.
- Latency.
- Policy.

### **Cell-based architecture**

A cell is a relatively independent deployment unit containing the resources required to serve a portion of the workload.

Benefits:

- Failure containment.
- Reduced blast radius.
- Independent scaling.
- Controlled tenant placement.

### **Noisy neighbor**

One tenant consumes disproportionate shared resources.

Solutions:

- Per-tenant quotas.
- Fair scheduling.
- Rate limiting.
- Resource isolation.
- Dedicated infrastructure for large tenants.

### **Multi-region consistency**

Consider:

- Strongly consistent writes.
- Region-local reads.
- Asynchronous replication.
- Conflict resolution.
- Data residency.
- Failover.
- Recovery point objectives.

Not every application requires globally consistent writes.

### **Global unique IDs**

Common approaches:

- UUID.
- ULID.
- Snowflake-style IDs.
- Database-generated identifiers.
- Region-prefixed identifiers.

Consider uniqueness, ordering, clock dependency, collision probability, and index locality.

### **Edge computing**

Moves computation closer to users.

Useful for:

- Low-latency decisions.
- Content delivery.
- Edge authentication.
- IoT processing.
- Regional filtering.

Trade-offs:

- Distributed deployment complexity.
- Limited resources.
- Data synchronization.
- Security management.

# **SECTION 31 — ADVANCED DISTRIBUTED SYSTEMS**

## **49. Advanced concepts for Principal interviews**

### **Gossip protocols**

Nodes periodically exchange information with other nodes.

Used for:

- Membership.
- Failure detection.
- Metadata propagation.
- Distributed state dissemination.

Advantages:

- Decentralization.
- Scalability.
- Resilience.

Disadvantages:

- Eventual convergence.
- Temporary inconsistency.
- Network overhead.

### **Merkle trees**

Tree structures that summarize data using hashes.

Useful for:

- Efficient replica comparison.
- Anti-entropy.
- Data synchronization.
- Detecting changed ranges.

### **Distributed snapshots**

Capture a consistent global state of distributed processes and communication channels.

Useful in:

- Checkpointing.
- Recovery.
- Distributed debugging.

### **Hybrid logical clocks**

Combine physical clock information with logical counters.

Useful for preserving causal ordering while maintaining approximate wall-clock relationships.

### **Distributed rate limiting**

Algorithms:

- Fixed window.
- Sliding window log.
- Sliding window counter.
- Token bucket.
- Leaky bucket.

**Token bucket:** Tokens accumulate at a controlled rate. Requests consume tokens.

Allows controlled bursts.

**Leaky bucket:** Requests are processed at a controlled output rate.

### **Distributed scheduler**

Important requirements:

- Job ownership.
- Lease management.
- Deduplication.
- Retry.
- Dead-letter handling.
- Fairness.
- Priority.
- Durable state.
- Exactly-once business effects.

### **Global counters**

A centralized counter can become a bottleneck.

Alternatives:

- Sharded counters.
- Atomic database operations.
- CRDT counters.
- Periodic aggregation.

The correct approach depends on whether exact real-time values are required.

# **SECTION 32 — ARCHITECTURE MODERNIZATION**

## **50. Monolith-to-microservices migration**

Do not rewrite everything at once.

Use the Strangler Fig pattern.

[From Monolith to Microservices: Key Transition Patterns](https://images.openai.com/static-rsc-4/5_PZtntef4uF3wkKwUlpafniVrAo6W8CLeHzmUXXTzKGvvZIc7O83-6Br08r1LTwbNppncH3AK5mialSHfMIbW82PA_OQaLTE0Nktv0oavrxwJqmnIICGpXWwhQEYG5Zt0kXfvN42g422IjAgb6C2C5D8_gIzsmNeHqbOeWli2c?purpose=inline)

[blog.bytebytego.com](https://blog.bytebytego.com/p/from-monolith-to-microservices-key?utm_source=chatgpt.com)

### **Migration sequence**

1. Understand existing system.
2. Map business capabilities.
3. Identify domain boundaries.
4. Identify high-value extraction candidates.
5. Establish API boundaries.
6. Extract one capability.
7. Redirect traffic.
8. Move data ownership.
9. Monitor.
10. Repeat.

### **Database decomposition**

This is usually harder than extracting application code.

Challenges:

- Shared tables.
- Cross-domain joins.
- Stored procedures.
- Foreign-key dependencies.
- Transaction coupling.
- Reporting dependencies.

Strategies:

- Establish ownership.
- Publish domain events.
- Use CDC where appropriate.
- Build read models.
- Migrate incrementally.
- Remove shared writes.

### **Dual-write problem**

Writing to two independent databases can cause divergence if one succeeds and the other fails.

Prefer:

- Outbox.
- CDC.
- Durable event replication.
- Reconciliation.

Avoid relying on two independent application writes without recovery logic.

### **Shadow traffic**

Send copies of real requests to the new implementation without using its response for normal business behavior.

Compare:

- Response differences.
- Errors.
- Latency.
- Resource usage.
- Data correctness.

### **Architecture fitness functions**

Automated checks that verify architectural constraints.

Examples:

- Services cannot import another service's internal package.
- Domain modules cannot depend on infrastructure modules.
- APIs must have backward-compatible schemas.
- Services must expose health endpoints.
- Every production service must have an owner.

# **SECTION 33 — ENTERPRISE ARCHITECTURE AND GOVERNANCE**

## **51. Enterprise architecture**

Enterprise architecture connects technology decisions to business capabilities, strategy, risk, and operating models.

### **Architecture governance**

Important elements:

- Architecture principles.
- Reference architectures.
- Technology standards.
- Security standards.
- API governance.
- Data governance.
- Architecture reviews.
- ADRs.
- Exception processes.
- Technical debt tracking.

### **Build vs buy**

Evaluate:

| Factor           | Questions                            |
| ---------------- | ------------------------------------ |
| Cost             | Total cost over several years?       |
| Differentiation  | Is this core business capability?    |
| Security         | Can the vendor satisfy requirements? |
| Reliability      | What availability is supported?      |
| Integration      | How difficult is adoption?           |
| Lock-in          | How expensive is migration?          |
| Expertise        | Can the organization operate it?     |
| Opportunity cost | What else could the team build?      |

Do not build infrastructure simply because it is technically interesting.

### **Architecture roadmap**

A technical roadmap should include:

- Current state.
- Target state.
- Architecture gaps.
- Migration sequence.
- Dependencies.
- Risks.
- Funding.
- Success metrics.
- Rollback strategy.

# **SECTION 34 — ORGANIZATIONAL ARCHITECTURE AND LEADERSHIP**

## **52. Senior vs Staff vs Principal**

### **Senior Engineer**

Owns substantial technical problems within a team or service area.

Expected:

- Strong design.
- Good implementation.
- Production ownership.
- Mentoring.
- Technical judgment.

### **Staff Engineer**

Solves cross-team problems and drives technical direction across a broader domain.

Expected:

- Architecture influence.
- Multi-team execution.
- Technical strategy.
- Complex migrations.
- Alignment across stakeholders.

### **Principal Engineer**

Drives organization-wide or major business-unit technical direction.

Expected:

- Long-term architecture vision.
- Strategic technical investment.
- Platform standardization.
- Large-scale risk reduction.
- Business and engineering alignment.
- Cross-organization influence.

### **Technical leadership principles**

1. Start with business objectives.
2. Make constraints explicit.
3. Separate facts from assumptions.
4. Document trade-offs.
5. Seek input from affected teams.
6. Create a migration path.
7. Measure adoption.
8. Review outcomes.
9. Simplify where possible.
10. Avoid architecture for architecture's sake.

### **Influencing without authority**

Use:

- Technical RFCs.
- ADRs.
- Architecture workshops.
- Prototypes.
- Reference implementations.
- Quantitative evidence.
- Mentoring.
- Cross-team design reviews.

# **SECTION 35 — COST ENGINEERING AND FINOPS**

## **53. Infrastructure economics**

At scale, architecture is also a cost optimization problem.

### **Important cost metrics**

- Cost per request.
- Cost per transaction.
- Cost per customer.
- Cost per tenant.
- Cost per GB stored.
- Cost per GB transferred.
- Cost per event processed.

### **Major cost categories**

1. Compute.
2. Database.
3. Storage.
4. Networking.
5. Managed services.
6. Logging and monitoring.
7. Cross-region transfer.
8. Backup and recovery.

### **Optimization strategies**

**Compute**

- Right-size instances.
- Autoscale.
- Use appropriate instance types.
- Use spot capacity for interruption-tolerant workloads.

**Database**

- Optimize queries.
- Reduce unnecessary indexes.
- Cache frequent reads.
- Partition workloads.
- Right-size storage and compute.

**Networking**

- Reduce cross-region traffic.
- Compress payloads.
- Batch requests.
- Use regional processing.

**Observability**

- Tune log retention.
- Sample traces.
- Control metric cardinality.
- Avoid excessive telemetry.

### **FinOps**

FinOps is a collaborative operating model connecting engineering, finance, and business teams to maximize cloud value.

Three useful activities:

- Inform: understand spending.
- Optimize: reduce waste.
- Operate: continuously manage costs.

### **Reliability vs cost**

A five-nines system is not always economically justified.

Architecture must align reliability investment with business impact.

# **SECTION 36 — AI-NATIVE DISTRIBUTED ARCHITECTURE**

## **54. AI infrastructure**

Modern AI systems introduce new distributed-system workloads.

### **Inference architecture**

```plaintext
Client
  |
API Gateway
  |
Model Gateway
  |
Routing / Authentication / Quotas
  |
Inference Workers
  |
GPU Infrastructure
  |
Model
```

### **Important concepts**

**Model serving:** Hosting and executing trained models.

**Model gateway:** Routes requests to model providers or inference backends.

**Inference batching:** Combines multiple requests to improve hardware utilization.

**Semantic caching:** Reuses results for semantically similar queries, with correctness and privacy controls.

**Vector database:** Stores vector representations and supports similarity search.

**Embedding pipeline:** Converts text, images, or other content into vectors.

**RAG:** Retrieves relevant external information and supplies it to a model as context.

### **AI-specific challenges**

- GPU scheduling.
- GPU memory utilization.
- Model loading.
- Cold-start latency.
- Token throughput.
- Request batching.
- Model versioning.
- Model routing.
- Tenant isolation.
- Cost per token.
- Inference reliability.
- Rate limiting.
- Data privacy.
- Prompt and response observability.

### **Distributed agent architectures**

Important components:

- Agent runtime.
- Tool registry.
- Workflow engine.
- Durable execution.
- State management.
- Memory management.
- Authorization.
- Audit trail.
- Retry and timeout.
- Human approval.

For complex long-running workflows, durable execution systems such as Temporal can help preserve workflow state across process restarts and failures.

# **SECTION 37 — SYSTEM DESIGN INTERVIEW NOTES**

This section is especially important because top-tier companies frequently evaluate architecture through practical design exercises.

## **55. Standard system design interview framework**

Use this framework for almost every system design question.

## **8-step system design framework**

1. **Clarify requirements**

   Functional requirements, users, workflows, constraints.
2. **Define NFRs**

   Availability, latency, throughput, consistency, durability.
3. **Estimate scale**

   Requests per second, storage, bandwidth, concurrency.
4. **Design APIs**

   Endpoints, requests, responses, authentication.
5. **Design data model**

   Entities, indexes, partition keys, ownership.
6. **Draw high-level architecture**

   Gateways, services, databases, caches, brokers.
7. **Explore deep technical challenges**

   Failure handling, scaling, consistency, security, bottlenecks.
8. **Explain trade-offs**

   Alternatives, costs, limitations, future evolution.

## **56. Capacity estimation**

You should be comfortable with back-of-the-envelope calculations.

### **Requests per second**

Suppose:

- 10 million daily active users.
- Each user generates 100 requests daily.

Total daily requests:

\\[ 10M \times 100 = 1B \\]

Average RPS:

\\[ \frac{1B}{86400}\approx 11,574 \\]

If peak traffic is 5 times average:

\\[ Peak \approx 57,870 \ RPS \\]

### **Storage estimation**

Suppose:

- 10 million records daily.
- Average record size = 1 KB.
- Retention = 365 days.

Annual raw storage:

\\[ 10M \times 1KB \times 365 \\]

Approximately 3.65 TB using decimal units.

Add overhead for:

- Indexes.
- Replicas.
- Metadata.
- Backups.
- Compression.
- Retention policies.

### **Bandwidth estimation**

\\[ Bandwidth = RPS \times AveragePayloadSize \\]

At 50,000 RPS and 10 KB average response:

\\[ 500MB/s \\]

This is approximately 4 Gbps of payload bandwidth before protocol and network overhead.

### **Database capacity**

Estimate:

- Read QPS.
- Write QPS.
- Storage growth.
- Index overhead.
- Transaction complexity.
- Replication traffic.
- Connection count.

### **Cache sizing**

Estimate:

\\[ CacheSize = NumberOfEntries \times AverageEntrySize \\]

Then add metadata and memory overhead.

Always account for the fact that cache memory is not equal to the size of the original serialized payload.

# **SECTION 38 — REFERENCE ARCHITECTURES FOR COMMON SYSTEM DESIGN QUESTIONS**

## **57. URL Shortener**

[System Design Interview: URL Shortener CheatSheet | ADevGuide](https://images.openai.com/static-rsc-4/ygb3GkIVCOdTM0VmK3-o_kks4xB6el-QJIqK-fhg7z616TH6LhLs-q1iqA_7wjQonkYfWYADqDMckOybMDKbL6Yd4MOEyGrJNfADRSKfB8G-noNUNWpTHOUeQssT9e10XOcJg2PewmDwHiTeeUwPIX3vn3LB8OOLLWgaJql7MUw?purpose=inline)

[adevguide.com](https://adevguide.com/system-design/cheatsheets/url-shortener-system-design-cheatsheet/?utm_source=chatgpt.com)

Components:

- API Gateway.
- URL Service.
- ID generator.
- Database.
- Redis.
- Analytics pipeline.
- CDN.

Key decisions:

- Unique ID generation.
- Base62 encoding.
- Read-heavy workload.
- Cache-aside.
- Expiration.
- Hot URL management.
- Analytics asynchronously.

## **58. WhatsApp / Chat System**

[System Design Series Part 11: Real-World Case Studies - Wasil Zafar](https://images.openai.com/static-rsc-4/j-G1AtYFBKlPWEzOX-4gvfZgXfwCEpJJka5N2LiR2sEnkhRoL-cYUj18hqUzruytPQgmusWHgfARToaC1cKPe-3eojYfjQ1CeUSkpSzIVa42L9rRb_UiNW7T7tzEj7x9LUULul05E6U7rf83hwM7wQWUafZyi9GObhxYFXTuOks?purpose=inline)

[wasilzafar.com](https://www.wasilzafar.com/pages/series/system-design/system-design-real-world-case-studies.html?utm_source=chatgpt.com)

Components:

- Connection Gateway.
- WebSocket servers.
- User Service.
- Message Service.
- Presence Service.
- Message Queue.
- Message Database.
- Notification Service.

Key concepts:

- Persistent connections.
- Message ordering.
- Offline delivery.
- Delivery acknowledgment.
- Read receipts.
- Presence.
- Idempotency.
- Fan-out.
- End-to-end encryption.
- Multi-device synchronization.

## **59. Instagram / News Feed**

[News feed system design - by Fahim ul Haq](https://images.openai.com/static-rsc-4/Z4gquxpXszcArdi3lZURIFG0NThezQn0rubtHpKbjQ4i6AHbKFgHWwEVgxh8sO2SM-3lUjhe2Y8KczDojhbraJUVC6MfSF4w_pPoF7UGnGcorskArjMlDhlahZ74KjR6vvWvFNue-2wJvxSyj4NYcpRfuE1_ctx4PjjU4UcGcFo?purpose=inline)

[grokkingtechcareer.substack.com](https://grokkingtechcareer.substack.com/p/news-feed-system-design?utm_source=chatgpt.com)

Two major approaches:

**Fan-out on write**

- When user posts, distribute post references to followers' feed stores.
- Fast reads.
- Expensive writes for users with many followers.

**Fan-out on read**

- Generate feed when user requests it.
- Lower write amplification.
- More expensive reads.

Hybrid approach is often useful.

Also study:

- Ranking.
- Feed pagination.
- Media storage.
- CDN.
- Recommendation.
- Deduplication.
- Eventual consistency.

## **60. Netflix / Video Streaming**

[EP130: Design a System Like YouTube - ByteByteGo Newsletter](https://images.openai.com/static-rsc-4/p1XGmaVvbw0tUODJf06I8oNFnMNLmTEFnl4LvJ9MRIBsBjErDT1c4rBLP12RH79fPrAJs0AtI-TAEHvPzI4m5VxM_EK2SrnKqWe4sjEVcCNMqtA5ChGnawx-CNvjIWKb4ST7573lIHAE0r1mT60mzA115XHXCJNNeJLeM4O3bPA?purpose=inline)

[blog.bytebytego.com](https://blog.bytebytego.com/p/ep130-design-a-system-like-youtube?utm_source=chatgpt.com)

Components:

- Content ingestion.
- Transcoding.
- Metadata Service.
- Recommendation Service.
- Playback Service.
- Object Storage.
- CDN.
- DRM.
- Analytics.

Key concepts:

- Adaptive bitrate streaming.
- HLS.
- MPEG-DASH.
- Content encoding.
- CDN caching.
- Geographic distribution.
- Playback reliability.
- Recommendation pipelines.

## **61. Uber / Ride-Hailing**

[System Design Series Part 11: Real-World Case Studies - Wasil Zafar](https://images.openai.com/static-rsc-4/kFJX87rPRGL9aBAtinF2uav1BOlilEU-s2DDH-tfEMGbYFg9--e-pB00Z6AzvUMBPRx127fqMKiM6EzQD8g-bLfTMlTHxrFL3gt6fBTjRXyAW16n8CPUSM7u2BeNjNN35sNS-JxRKLQAmnuN7zy_fZ4yas5VRKqmRsyaXEuXgTI?purpose=inline)

[wasilzafar.com](https://www.wasilzafar.com/pages/series/system-design/system-design-real-world-case-studies.html?utm_source=chatgpt.com)

Components:

- Rider Service.
- Driver Service.
- Location Service.
- Matching Service.
- Pricing Service.
- Trip Service.
- Payment Service.
- Notification Service.

Key concepts:

- Geospatial indexing.
- Real-time location updates.
- Driver matching.
- ETA estimation.
- Dynamic pricing.
- State machines.
- Event streaming.
- Idempotent trip transitions.
- High availability.

## **62. Payment Platform**

[Payment Processing Architecture in FinTech: Gateways, Processors, Rails, and Reconciliation | by Shraddha Zope-Ladhe | Dec, 2025 | Medium](https://images.openai.com/static-rsc-4/uX14RhjPAxo8A9NcApmQLQOsrwh6KPMxWuFy1IBw1L-OZNy82sjuGMW10g7Z6Ohi5liGdzOF8PR_vFvv8zZ5MV06cxCw5ePrhgAkZZjZjRZMSbarFgOh6R3hKKYC9U5HB8IZtVwBM7GaDELlhWTEw3-eFWLQ6XTKd9JL6EtNAs0?purpose=inline)

[medium.com](https://medium.com/%40shraddhazladhe/payment-processing-architecture-in-fintech-gateways-processors-rails-and-reconciliation-e9bdc2be2a37?utm_source=chatgpt.com)

Components:

- Payment API.
- Payment Orchestrator.
- Fraud Service.
- Payment Provider Adapter.
- Ledger.
- Reconciliation.
- Notification Service.

Important principles:

- Idempotency keys.
- Immutable transaction records.
- Double-entry ledger.
- Explicit payment state machine.
- Durable events.
- Provider timeout recovery.
- Reconciliation.
- Refund compensation.
- Auditability.

Never assume a network timeout means a payment failed.

## **63. Notification Platform**

[Design a Notification System - System Design Interview | CodeJeet](https://images.openai.com/static-rsc-4/Qexrdr1Ik0HK4wM6wkeP2N2ZaaGIzVl1nt7oBMMeog2nXnMYP60MCERR38gbzP3_CxAX_NKprR7IPEyIEYnUi4jroOssRyQdpl0UQVCn_dJAbptyp2mtSN24uwG-kkCoA36qNekbWztADGUHcEZ7etOTx-gNP6JMrGysMgO7nnE?purpose=inline)

[codejeet.com](https://codejeet.com/system-design/design-a-notification-system?utm_source=chatgpt.com)

Components:

- Notification API.
- Preference Service.
- Template Service.
- Queue.
- Worker Pools.
- Email Provider.
- SMS Provider.
- Push Provider.
- Delivery Status Store.

Key concepts:

- Priority queues.
- Retry.
- Deduplication.
- Rate limiting.
- Provider fallback.
- Delivery tracking.
- User preferences.
- Template versioning.

## **64. Distributed Rate Limiter**

[Rate Limiting at Scale: Token Bucket & Sliding Window](https://images.openai.com/static-rsc-4/eFQvbs7e_IKBApvXu9OIuHAnVwPj6dyTZPKkKI8-uNSfP4m7hZ_bRnVImNFOtBoN5dTp4lXm5_N6lFYDcWgTx7arcR1_zQTq5yNM8wDpg5GYlM3WiFwfcWCm0agXLfsNFgCA4gJKoOC2X02-JsI3xdQ607G4uVboABoQjayTTLo?purpose=inline)

[cloudrps.com](https://cloudrps.com/blog/rate-limiting-algorithms-distributed-systems/?utm_source=chatgpt.com)

Approaches:

- Token bucket.
- Leaky bucket.
- Fixed window.
- Sliding window.

Requirements:

- Atomic updates.
- Distributed consistency.
- Tenant isolation.
- Low latency.
- High availability.
- Fail-open vs fail-closed decisions.

## **65. Distributed Job Scheduler**

Components:

- Scheduler.
- Job Registry.
- Durable Queue.
- Worker Pool.
- Lease Manager.
- Job State Store.
- Retry Manager.
- Dead-Letter Queue.

Critical concerns:

- Duplicate execution.
- Worker crashes.
- Lease expiration.
- Job prioritization.
- Fairness.
- Delayed scheduling.
- Idempotency.
- Recovery.

## **66. Global Configuration Platform**

Components:

- Configuration API.
- Configuration Database.
- Version Manager.
- Distribution Layer.
- Client SDK.
- Watch/Notification Mechanism.
- Audit Service.

Requirements:

- Versioning.
- Rollback.
- Validation.
- Atomic updates where required.
- Regional distribution.
- Cache consistency.
- Access control.
- Safe defaults.

# **SECTION 39 — PRINCIPAL ENGINEER INTERVIEW NOTES**

## **67. Architecture decision-making**

A Principal Engineer should not simply say:

"We should use Kafka because it is scalable."

A strong answer looks like this:

"We need to decouple order processing from inventory and payment workflows. The expected traffic is high and consumers must process independently. Kafka is a candidate because it provides durable partitioned event streams and replay. However, we must account for ordering, consumer lag, operational cost, duplicate processing, and eventual consistency. If the workload is a small independent task queue without replay requirements, a simpler queue could be a better choice."

This demonstrates:

- Problem understanding.
- Requirements.
- Alternatives.
- Trade-offs.
- Operational consequences.
- Business judgment.

## **68. Principal-level architecture review checklist**

For every major architecture decision, evaluate:

| Dimension   | Questions                               |
| ----------- | --------------------------------------- |
| Business    | What business outcome does this enable? |
| Scalability | What happens at 10x traffic?            |
| Reliability | What happens when a region fails?       |
| Consistency | Which guarantees are required?          |
| Security    | Where are trust boundaries?             |
| Performance | What is the tail latency?               |
| Cost        | What is the cost per transaction?       |
| Operations  | Who owns the system?                    |
| Evolution   | How will it change over five years?     |
| Migration   | How can we reach the target safely?     |
| Governance  | How will multiple teams adopt it?       |

## **69. Architecture trade-off examples**

| Decision      | Option A        | Option B           | Main trade-off                                       |
| ------------- | --------------- | ------------------ | ---------------------------------------------------- |
| Architecture  | Monolith        | Microservices      | Simplicity vs autonomy                               |
| Communication | REST            | Messaging          | Immediate response vs decoupling                     |
| Database      | SQL             | NoSQL              | Relational guarantees vs access-pattern optimization |
| Consistency   | Strong          | Eventual           | Consistency vs latency/availability trade-offs       |
| Deployment    | Shared platform | Dedicated services | Efficiency vs isolation                              |
| Data model    | Normalized      | Denormalized       | Integrity vs read performance                        |
| Deployment    | Active-passive  | Active-active      | Simplicity vs regional resilience                    |
| Query         | API composition | Materialized view  | Freshness vs performance                             |
| Coordination  | 2PC             | Saga               | Atomic coordination vs workflow compensation         |
| Compute       | Managed service | Self-hosted        | Convenience vs operational control                   |

## **70. Important architecture smells**

Recognize these in interviews and production systems:

1. Distributed monolith.
2. Shared database across services.
3. Excessive synchronous chaining.
4. Chatty APIs.
5. Giant services.
6. Excessive microservices.
7. Cyclic dependencies.
8. Unbounded retries.
9. Missing timeouts.
10. Missing idempotency.
11. Unbounded queues.
12. Poison messages.
13. No DLQ monitoring.
14. Global shared cache bottleneck.
15. Hot database partitions.
16. No observability.
17. No service ownership.
18. No disaster recovery testing.
19. No API compatibility strategy.
20. No cost attribution.
21. Overuse of service mesh.
22. Unnecessary event sourcing.
23. Unnecessary distributed transactions.
24. Synchronous fan-out.
25. No capacity planning.

# **SECTION 40 — INTERVIEW QUESTION BANK**

These are the questions you should be able to answer without notes.

## **A. Microservices architecture**

1. What is microservices architecture?
2. When would you choose a modular monolith?
3. What makes a distributed monolith?
4. How do you identify service boundaries?
5. How do you choose service granularity?
6. What is database per service?
7. Why is shared database access dangerous?
8. How do you handle cross-service queries?
9. How do you prevent cyclic dependencies?
10. How do you migrate a monolith?
11. What is the Strangler Fig pattern?
12. What is an anti-corruption layer?
13. How do you evolve APIs without breaking consumers?
14. How do you handle service versioning?
15. How do you design service ownership?

## **B. Distributed systems**

16. Explain CAP theorem.
17. Explain PACELC.
18. What is linearizability?
19. Linearizability vs serializability?
20. Eventual vs causal consistency?
21. How does leader election work?
22. Explain Raft.
23. Explain Paxos.
24. What is quorum?
25. What is split-brain?
26. How do you implement safe distributed locks?
27. Why are fencing tokens necessary?
28. Explain vector clocks.
29. What are CRDTs?
30. How do you handle network partitions?

## **C. Database architecture**

31. How does MVCC work?
32. How do database indexes work?
33. How do you identify a slow SQL query?
34. What is database sharding?
35. How do you choose a shard key?
36. How do you handle hot partitions?
37. How do you reshard online?
38. How do you handle replication lag?
39. How do you implement multi-region databases?
40. How do you migrate database schemas without downtime?

## **D. Messaging and event architecture**

41. Kafka vs RabbitMQ?
42. How does Kafka replication work?
43. What is ISR?
44. How do Kafka consumer groups work?
45. What causes consumer rebalancing?
46. How do you guarantee ordering?
47. How do you handle duplicate events?
48. What is transactional Outbox?
49. What is Inbox?
50. Explain exactly-once processing.
51. How do you handle poison messages?
52. How do you evolve event schemas?
53. How do you handle consumer lag?
54. What is event choreography?
55. What is event orchestration?

## **E. Distributed transactions**

56. Why is a distributed transaction difficult?
57. Explain 2PC.
58. What is a Saga?
59. Saga choreography vs orchestration?
60. What happens when compensation fails?
61. How do you implement payment idempotency?
62. How do you handle a timeout after successful payment?
63. How do you ensure event publishing after database commit?
64. How do you reconcile inconsistent state?
65. When would you use a distributed transaction coordinator?

## **F. Reliability and performance**

66. How does a circuit breaker work?
67. What is bulkhead isolation?
68. How do retries cause cascading failures?
69. How do you prevent retry storms?
70. What is tail latency?
71. Explain Little's Law.
72. What is backpressure?
73. How do you prevent cache stampede?
74. How do you design graceful degradation?
75. How do you achieve 99.99% availability?
76. How do you design regional failover?
77. How do you test disaster recovery?
78. How do you debug a P99 latency spike?
79. How do you perform capacity planning?
80. How do you reduce production incident frequency?

## **G. Kubernetes and cloud**

81. Explain Kubernetes architecture.
82. What happens when a Pod crashes?
83. How does Kubernetes scheduling work?
84. HPA vs VPA vs Cluster Autoscaler?
85. How does Kubernetes service discovery work?
86. How does a Service route traffic?
87. What is a service mesh?
88. Istio vs Linkerd?
89. How do you design multi-cluster Kubernetes?
90. How do you secure Kubernetes?
91. How do you deploy zero-downtime changes?
92. How do you implement GitOps?
93. How do you reduce cloud infrastructure cost?
94. How do you design multi-region cloud architecture?
95. How do you handle cloud provider outages?

## **H. Principal Engineer questions**

96. How would you define architecture direction for 200 engineering teams?
97. How would you reduce organizational technical debt?
98. How would you migrate hundreds of services?
99. How would you standardize platform architecture without reducing team autonomy?
100. How would you decide between build vs buy?
101. How would you handle disagreement between senior architects?
102. How would you justify a major infrastructure investment?
103. How would you reduce infrastructure costs by 40%?
104. How would you improve organizational engineering productivity?
105. How would you define a five-year architecture strategy?

# **SECTION 41 — RAPID REVISION: IMPORTANT FORMULAS**

Keep these formulas handy.

| Concept             | Formula                                                                  |
| ------------------- | ------------------------------------------------------------------------ |
| Availability        | Uptime / Total time                                                      |
| Error budget        | 1 − SLO target                                                           |
| Throughput          | Completed operations / Time                                              |
| Average RPS         | Daily requests / 86,400                                                  |
| Bandwidth           | RPS × Payload size                                                       |
| Storage             | Records × Average record size                                            |
| Little's Law        | L = λW                                                                   |
| Amdahl's Law        | 1 / ((1−P) + P/N)                                                        |
| Quorum intersection | R + W > N                                                                |
| Cache hit ratio     | Cache hits / Total requests                                              |
| Error rate          | Failed requests / Total requests                                         |
| CPU utilization     | Used CPU / Available CPU                                                 |
| Replication lag     | Primary position − Replica position, interpreted in the database's units |
| Cost per request    | Infrastructure cost / Request count                                      |

## **Useful sizing estimates**

These are rough interview assumptions, not universal constants.

- 1 day = 86,400 seconds.
- 1 year = approximately 31.5 million seconds.
- 1 KB = 1,000 bytes in decimal units.
- 1 GB = 1,000 MB in decimal units.
- 1 million requests per day ≈ 11.6 average RPS.
- 1 billion requests per day ≈ 11,574 average RPS.
- Peak traffic is often several times average traffic; derive the actual multiplier from workload patterns.

# **SECTION 42 — HOW TO STUDY THESE NOTES AT MAXIMUM SPEED**

Do not spend equal time on every topic.

Use this priority model:

## **Learning priority**

**Priority 1 — Master deeply**

Highest

- Distributed systems.
- Microservices decomposition.
- DDD.
- Database architecture.
- Kafka and messaging.
- Distributed transactions.
- Saga and Outbox.
- System design.
- Reliability and fault tolerance.

**Priority 2 — Advanced practical knowledge**

High

- Kubernetes.
- Cloud architecture.
- Security.
- Observability.
- Performance engineering.
- CI/CD.
- Caching.
- Multi-region systems.
- Platform engineering.

**Priority 3 — Broad architectural knowledge**

Supporting

- Enterprise governance.
- FinOps.
- Advanced AI infrastructure.
- Specialized databases.
- Advanced stream-processing engines.
- Multi-cloud strategies.
- Organizational architecture.

## **The fastest learning method**

For each major concept, use this cycle:

| Activity                    | Time allocation |
| --------------------------- | --------------- |
| Read and understand         | 25%             |
| Draw architecture           | 15%             |
| Implement or experiment     | 30%             |
| Study failure scenarios     | 15%             |
| Interview-style explanation | 15%             |

For example, when learning Saga:

1. Understand distributed transaction problems.
2. Draw choreography and orchestration diagrams.
3. Implement a checkout workflow.
4. Kill a service midway through execution.
5. Implement compensation and recovery.
6. Explain why Saga is preferable to 2PC for that workflow.

This develops actual engineering capability rather than memorization.

# **SECTION 43 — THE FINAL PRINCIPAL ENGINEER MASTERY CHECKLIST**

Before considering yourself ready for a Principal-level interview, verify that you can perform the following independently.

- Design a microservices architecture from business requirements.
- Identify bounded contexts and service boundaries.
- Explain distributed system failure models.
- Choose appropriate consistency guarantees.
- Design a sharded and replicated database.
- Explain Raft and consensus fundamentals.
- Design Kafka-based event processing.
- Implement an Outbox and Inbox.
- Design distributed transaction workflows.
- Handle duplicate, delayed, and out-of-order messages.
- Design a global API gateway.
- Design a distributed caching system.
- Design a multi-region application.
- Design reliable payment processing.
- Implement graceful degradation.
- Define meaningful SLOs and error budgets.
- Diagnose production performance bottlenecks.
- Operate Kubernetes at scale.
- Design zero-downtime migrations.
- Establish security and observability standards.
- Develop a platform strategy.
- Reduce technical debt across multiple teams.
- Evaluate architectural decisions financially.
- Lead architecture reviews.
- Influence multiple engineering teams.
- Explain long-term architecture evolution.

# **Recommended reference library**

Keep these resources bookmarked for deeper study and implementation details.

1. [Martin Kleppmann — Distributed Systems](https://martin.kleppmann.com/?utm_source=chatgpt.com)
2. [Microservices.io — Architecture Patterns](https://microservices.io/patterns/?utm_source=chatgpt.com)
3. [The Twelve-Factor App](https://12factor.net/?utm_source=chatgpt.com)
4. [Apache Kafka Documentation](https://kafka.apache.org/documentation/?utm_source=chatgpt.com)
5. [Kubernetes Documentation](https://kubernetes.io/docs/?utm_source=chatgpt.com)
6. [OpenTelemetry Documentation](https://opentelemetry.io/docs/?utm_source=chatgpt.com)
7. [Google SRE Books](https://sre.google/books/?utm_source=chatgpt.com)
8. [System Design Primer](https://github.com/donnemartin/system-design-primer?utm_source=chatgpt.com)
9. [AWS Architecture Center](https://aws.amazon.com/architecture/?utm_source=chatgpt.com)
10. [Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/?utm_source=chatgpt.com)

## **Final perspective**

There are three distinct levels of knowledge:

- **Knowledge:** You can explain Kafka, Kubernetes, Saga, CAP, and microservices.
- **Engineering capability:** You can implement these technologies, operate them, debug failures, and make them scale.
- **Principal-level judgment:** You can determine which technologies and patterns should be used, which should be avoided, how to migrate safely, and how the decision affects the entire organization.

Your objective should be to reach all three levels.

**The most important principle:** Do not optimize for the number of topics completed. Optimize for the number of complex architectural problems you can independently solve, defend, implement, and operate.