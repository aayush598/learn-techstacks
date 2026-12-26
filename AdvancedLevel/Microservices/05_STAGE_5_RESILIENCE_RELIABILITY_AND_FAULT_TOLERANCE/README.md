# **STAGE 5 — RESILIENCE, RELIABILITY, AND FAULT TOLERANCE**



Advanced to Principal Engineer

Complete technical study notes



This stage covers one of the most important areas of senior, Staff, Principal Engineer, and Distributed Systems Architect interviews.

**Objective:** Learn how to design, build, operate, and maintain distributed systems that continue functioning when individual services, databases, networks, infrastructure components, or entire geographical regions fail.

This is not just about making services highly available. It is about engineering systems that can:

- Survive partial failures.
- Prevent cascading failures.
- Recover automatically.
- Continue providing critical functionality during outages.
- Maintain data correctness during failures.
- Meet availability and latency targets.
- Recover from regional disasters.
- Handle unexpected traffic spikes.
- Minimize downtime and business impact.
- Provide measurable reliability guarantees.

## **Stage 5 syllabus**

**Module 20 — Fault Tolerance Patterns**

- 20.1 Distributed system failures
- 20.2 Fault tolerance fundamentals
- 20.3 Failure detection and isolation
- 20.4 Timeout patterns
- 20.5 Retry patterns
- 20.6 Exponential backoff and jitter
- 20.7 Circuit breaker
- 20.8 Bulkhead
- 20.9 Fallback and graceful degradation
- 20.10 Rate limiting and throttling
- 20.11 Load shedding
- 20.12 Adaptive concurrency
- 20.13 Hedged requests
- 20.14 Health checks
- 20.15 Failover and failback
- 20.16 Redundancy
- 20.17 Chaos engineering
- 20.18 Fault injection
- 20.19 Resilience anti-patterns

**Module 21 — Reliability Engineering and SRE**

- 21.1 Reliability fundamentals
- 21.2 Availability and durability
- 21.3 SLA, SLO, SLI
- 21.4 Error budgets
- 21.5 Reliability mathematics
- 21.6 MTBF, MTTR, MTTD, MTTA
- 21.7 RTO and RPO
- 21.8 Incident management
- 21.9 Root cause analysis
- 21.10 Blameless postmortems
- 21.11 Capacity planning
- 21.12 Toil reduction
- 21.13 Production readiness
- 21.14 Reliability testing
- 21.15 SRE maturity

**Module 22 — High Availability and Disaster Recovery**

- 22.1 High availability architecture
- 22.2 Single points of failure
- 22.3 Active-active architecture
- 22.4 Active-passive architecture
- 22.5 Multi-AZ architecture
- 22.6 Multi-region architecture
- 22.7 Traffic routing and failover
- 22.8 Database failover
- 22.9 Replication strategies
- 22.10 Disaster recovery strategies
- 22.11 Backup and restoration
- 22.12 Point-in-time recovery
- 22.13 Split-brain prevention
- 22.14 Disaster recovery testing
- 22.15 Multi-region consistency
- 22.16 Availability vs cost trade-offs

# **MODULE 20 — FAULT TOLERANCE PATTERNS**

## **20.1 Understanding failures in distributed systems**

Before learning resilience patterns, understand why distributed systems fail.

In a monolithic application, different components might execute within the same process. In microservices, components communicate over networks and depend on independently operated infrastructure.

Consider this architecture:

[Monolith vs Microservices vs Modular Monoliths](https://images.openai.com/static-rsc-4/2T01ntI7prvHV_cu9vkuMivHv3UMBq1M-cKC5jYl8XQODEnrxEcHeVZjWRxAg7kTcZY1O0LRwe7JLTf1i-sFpcEXZaXJK0auA_Wq76otdRorcIXD73ulKbVJK3esXLIvfERvMpeVCdftAuyYf2DeOq2ecnG0XWeNXpZ6S24he2Q?purpose=inline)

[blog.algomaster.io](https://blog.algomaster.io/p/monolith-vs-microservices-vs-modular-monoliths?utm_source=chatgpt.com)

An order service depends on:

- User Service.
- Payment Service.
- Inventory Service.
- Shipping Service.
- Notification Service.

Every dependency introduces another potential failure point.

For example:

1. A customer places an order.
2. Order Service calls Payment Service.
3. Payment Service calls an external payment provider.
4. The provider becomes slow.
5. Payment Service threads remain occupied.
6. Order Service threads also remain occupied.
7. API Gateway requests start timing out.
8. Incoming requests accumulate.
9. The entire application becomes unavailable.

This is a cascading failure.

### **20.1.1 Types of failures**

**A. Infrastructure failures**

- Server crash.
- VM termination.
- Container crash.
- Kubernetes node failure.
- Disk failure.
- Memory exhaustion.
- CPU exhaustion.
- Network interface failure.
- Availability Zone failure.
- Data center outage.
- Cloud region outage.

**B. Application failures**

- Unhandled exceptions.
- Memory leaks.
- Deadlocks.
- Infinite loops.
- Thread starvation.
- Connection pool exhaustion.
- Resource leaks.
- Incorrect configuration.
- Deployment bugs.
- Dependency incompatibilities.

**C. Network failures**

- Packet loss.
- High latency.
- Network partition.
- DNS failure.
- Connection reset.
- Connection timeout.
- TLS handshake failure.
- Routing failure.
- Firewall misconfiguration.
- Intermittent connectivity.

**D. Dependency failures**

- Database unavailable.
- Kafka unavailable.
- Redis unavailable.
- External API unavailable.
- Authentication provider unavailable.
- Third-party payment gateway unavailable.

**E. Capacity failures**

- Traffic spikes.
- CPU saturation.
- Memory pressure.
- Database connection exhaustion.
- Thread pool exhaustion.
- Kafka consumer lag.
- Storage exhaustion.
- Hot partitions.
- Queue buildup.

**F. Logical failures**

These are especially dangerous because the infrastructure may appear healthy.

- Incorrect business logic.
- Corrupted data.
- Invalid events.
- Duplicate payments.
- Incorrect retry behavior.
- Infinite workflow loops.
- Bad schema migrations.
- Incorrect authorization.
- Configuration mistakes.

### **20.1.2 Partial failure**

A partial failure occurs when some components of a distributed system fail while other components continue operating.

Example:

- Order Service: Healthy.
- Payment Service: Healthy.
- Inventory Service: Unavailable.
- Notification Service: Healthy.
- Database: Healthy.

The entire application is not necessarily down, but some workflows cannot complete.

**Principal-level insight:** Distributed systems must assume that partial failures are normal, not exceptional.

You should never design an architecture that assumes every dependency will always be available.

### **20.1.3 Failures vs faults vs errors**

These terms are related but different.

| Term    | Meaning                                     | Example              |
| ------- | ------------------------------------------- | -------------------- |
| Fault   | Underlying defect or cause                  | Bug in code          |
| Error   | Incorrect internal system state             | Invalid memory state |
| Failure | Observable deviation from expected behavior | API returns 500      |

A fault may create an error, which may eventually cause a failure.

Not every fault becomes an observable failure because fault-tolerance mechanisms may contain it.

### **20.1.4 Failure models**

Understand these categories:

- Crash failure: A process stops functioning.
- Omission failure: A process or network fails to send or receive messages.
- Timing failure: A response arrives outside its required timing bounds.
- Byzantine failure: A component behaves arbitrarily or inconsistently, potentially maliciously.
- Network partition: Components cannot communicate across part of the network.
- Fail-stop failure: A process stops and its failure can be reliably detected.

These models are important when designing distributed databases, consensus systems, and fault-tolerant platforms.

## **20.2 Fault tolerance fundamentals**

### **20.2.1 What is fault tolerance?**

Fault tolerance is the ability of a system to continue providing its required functionality even when some components fail.

The objective is not necessarily to prevent failures.

The objective is to prevent individual failures from becoming system-wide failures.

Example:

Suppose an e-commerce platform has ten microservices.

If Notification Service fails, customers should still be able to place orders and complete payments.

The system may delay notifications, but it should not stop checkout.

This is fault tolerance.

### **20.2.2 Fault tolerance vs reliability vs availability**

These concepts are related but not interchangeable.

| Concept         | Meaning                                                  |
| --------------- | -------------------------------------------------------- |
| Fault tolerance | Continue operating despite component failures            |
| Reliability     | Probability of performing correctly over a period        |
| Availability    | Probability that the system is operational when required |
| Resilience      | Ability to withstand disruption and recover              |
| Durability      | Ability to preserve committed data                       |
| Recoverability  | Ability to restore normal operation                      |

A system can be highly available but unreliable in terms of correctness.

For example, a banking service that always responds but occasionally produces incorrect balances is not reliable.

### **20.2.3 Fault tolerance techniques**

The major techniques are:

1. Redundancy.
2. Replication.
3. Failure isolation.
4. Failover.
5. Retries.
6. Timeouts.
7. Circuit breakers.
8. Bulkheads.
9. Graceful degradation.
10. Load shedding.
11. Health checks.
12. Automatic recovery.
13. Data recovery.
14. Chaos engineering.

### **20.2.4 Fault tolerance design principles**

**Principle 1: Assume failure**

Every external dependency can become unavailable.

**Principle 2: Isolate failures**

A failed service should not exhaust resources in healthy services.

**Principle 3: Fail fast**

Do not allow requests to wait indefinitely for unavailable dependencies.

**Principle 4: Recover safely**

Recovery mechanisms must not create additional failures.

**Principle 5: Preserve correctness**

Never sacrifice critical data correctness merely to maintain availability.

**Principle 6: Degrade gracefully**

Preserve essential business functionality when optional capabilities fail.

**Principle 7: Design for observability**

A system should expose enough information to identify failures and understand their impact.

## **20.3 Failure detection and failure isolation**

### **Failure detection**

Failure detection is the process of determining whether a component is healthy, unhealthy, or potentially unavailable.

Common mechanisms:

- Health checks.
- Heartbeats.
- TCP connection checks.
- Application probes.
- Dependency checks.
- Timeout-based detection.
- Metrics-based detection.
- Failure detectors.
- Kubernetes probes.

### **Heartbeat mechanism**

A service periodically sends a heartbeat to another component.

Example:

```plaintext
Service A ---- heartbeat ----> Monitoring System
Service A ---- heartbeat ----> Monitoring System
Service A ---- heartbeat ----> Monitoring System

No heartbeat received
          |
          v
Mark Service A as suspected unhealthy
```

However, no heartbeat does not prove that a service has crashed.

The service might be alive but temporarily unable to communicate because of a network partition or overloaded CPU.

This is called the failure detection problem.

### **Failure isolation**

Failure isolation prevents one component's failure from affecting other components.

Example:

```plaintext
                 API Gateway
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
        Order      Payment     Inventory
        Service    Service      Service
          |           |           |
          v           v           v
        DB-1        DB-2         DB-3
```

If Inventory Service fails:

- Order Service should not exhaust its threads.
- Payment Service should not be affected.
- Other independent workflows should continue.
- Inventory requests should fail within bounded time.

Isolation is achieved using:

- Separate thread pools.
- Connection pool limits.
- Bulkheads.
- Circuit breakers.
- Timeouts.
- Resource quotas.
- Separate deployment units.
- Independent databases.
- Queue isolation.

### **Failure domains**

A failure domain is a set of components that can be affected by the same failure event.

Examples:

- Process failure domain.
- Container failure domain.
- Host failure domain.
- Rack failure domain.
- Availability Zone failure domain.
- Region failure domain.
- Cloud provider failure domain.

**Interview question:** Why deploy replicas across different Availability Zones?

Because placing every replica in the same zone creates a shared failure domain. A zone-level outage could eliminate all replicas simultaneously.

## **20.4 Timeout patterns**

Extremely important interview topic

### **What is a timeout?**

A timeout defines the maximum time a component is willing to wait for an operation to complete.

Without timeouts, a service may wait indefinitely for an unavailable dependency.

Example:

```plaintext
Order Service
     |
     | Request
     v
Payment Service
     |
     | Waiting...
     |
     | Waiting...
     |
     | Waiting...
     v
No response
```

This can exhaust threads and connection pools.

### **Types of timeouts**

**1. Connection timeout**

Maximum time allowed to establish a network connection.

**2. Read timeout**

Maximum time allowed to receive data after establishing a connection.

**3. Write timeout**

Maximum time allowed for a write operation.

**4. Request timeout**

Maximum total time allowed for an API request.

**5. Database query timeout**

Maximum time allowed for a database query.

**6. Transaction timeout**

Maximum time allowed for a transaction.

**7. Idle timeout**

Maximum time a connection can remain inactive.

**8. Lock acquisition timeout**

Maximum time allowed to acquire a lock.

**9. Message processing timeout**

Maximum time allowed to process a message.

### **Timeout propagation**

Consider:

```plaintext
Client
  |
  | 3000 ms
  v
API Gateway
  |
  | 2500 ms
  v
Order Service
  |
  | 2000 ms
  v
Payment Service
  |
  | 1500 ms
  v
Payment Provider
```

The total downstream deadline must fit inside the remaining upstream deadline.

A request should not start a downstream operation when insufficient time remains to finish useful work.

### **Deadline propagation**

Instead of giving every service a new independent timeout, propagate an absolute deadline or remaining time budget.

Example:

- Original request deadline: 3 seconds.
- Gateway consumes 200 ms.
- Order Service consumes 300 ms.
- Payment Service receives 2.5 seconds remaining.

The downstream service should honor that deadline.

### **Timeout configuration principles**

- Use explicit timeouts for network calls.
- Use different timeout budgets for different operations.
- Account for tail latency.
- Propagate deadlines.
- Avoid excessive timeout durations.
- Avoid extremely aggressive timeouts.
- Include retry time in the overall request budget.
- Cancel unnecessary downstream work where supported.
- Measure actual latency distributions.

**Common interview trap:** Increasing a timeout does not necessarily fix a slow service. It may simply increase the number of blocked requests and worsen an outage.

## **20.5 Retry pattern**

### **What is a retry?**

A retry is the process of attempting an operation again after a failure.

Example:

```plaintext
Order Service
      |
      v
Payment Service
      |
      v
Temporary network error
      |
      v
Wait
      |
      v
Retry request
      |
      v
Success
```

Retries are useful for transient failures.

Examples:

- Temporary network interruption.
- Connection reset.
- Temporary database unavailability.
- HTTP 503.
- Rate-limit response with retry guidance.

### **When should you retry?**

Potentially retry:

- Temporary network errors.
- Connection failures.
- Temporary service overload.
- Certain 5xx errors.
- Rate-limited operations when the server provides a retry delay.

Generally do not retry:

- Invalid requests.
- Authentication failures.
- Authorization failures.
- Business validation failures.
- Permanent not-found errors.
- Non-recoverable schema errors.

The correct behavior depends on the API contract and error semantics.

### **Retry strategies**

**1. Immediate retry**

```plaintext
Attempt 1 → Failure
Attempt 2 → Failure
Attempt 3 → Success
```

Useful for very brief transient failures, but can create additional load.

**2. Fixed interval retry**

```plaintext
Attempt 1 → Failure
Wait 1 second
Attempt 2 → Failure
Wait 1 second
Attempt 3
```

**3. Exponential backoff**

The wait time increases after every failure.

**4. Exponential backoff with jitter**

Adds randomness to retry intervals.

**5. Bounded retry**

Limits the maximum number of attempts.

**6. Retry with deadline**

Stops retrying when the original request deadline expires.

### **Retry amplification**

Suppose:

- Service A calls Service B.
- Service B calls Service C.
- Each layer retries three times.

The number of calls can multiply.

For example:

\\[ 3 \times 3 \times 3 = 27 \\]

A single user request can potentially trigger 27 downstream attempts.

This is retry amplification.

### **Retry storm**

A retry storm occurs when a large number of clients repeatedly retry an overloaded or unavailable dependency.

This creates more traffic precisely when the system has the least capacity to handle it.

### **Retry best practices**

- Retry only transient failures.
- Limit attempts.
- Use exponential backoff.
- Add jitter.
- Set an overall deadline.
- Use idempotency for side-effecting operations.
- Respect server-provided retry instructions.
- Monitor retry rates.
- Avoid retrying at every architectural layer.
- Use retry budgets.
- Do not retry indefinitely.

### **Idempotency and retries**

This is particularly important in payment systems.

Suppose:

1. Customer initiates a payment.
2. Payment Service sends a request.
3. Payment provider processes the payment.
4. Provider response is lost.
5. Payment Service assumes failure.
6. Payment Service retries.

Without idempotency, the customer might be charged twice.

Use an idempotency key:

```http
POST /payments
Idempotency-Key: order-123-payment-1
```

The server records the operation's result and returns the same result for a repeated request with the same key, according to a well-defined idempotency contract.

**Important:** An idempotency key is not sufficient by itself. The key and operation result must be stored safely, with appropriate uniqueness constraints and transaction boundaries.

## **20.6 Exponential backoff and jitter**

### **Exponential backoff**

A retry delay grows exponentially.

Formula:

\\[ D_n = \min(D\_{\max},D_0 \times 2^{n-1}) \\]

Where:

- \\(D_n\\): Delay before attempt \\(n\\).
- \\(D_0\\): Initial delay.
- \\(D\_{\max}\\): Maximum delay.
- \\(n\\): Attempt number.

Example:

Initial delay = 1 second.

| Attempt | Delay      |
| ------- | ---------- |
| 1       | 1 second   |
| 2       | 2 seconds  |
| 3       | 4 seconds  |
| 4       | 8 seconds  |
| 5       | 16 seconds |

### **What is jitter?**

Jitter introduces randomness into retry delays.

Why?

Imagine 100,000 services all fail at the same time.

If all retry after exactly two seconds, they create a synchronized traffic spike.

This is called the thundering herd problem.

Jitter spreads retry attempts over time.

### **Common jitter algorithms**

**1. Full jitter**

\\[ D_n = Random(0,\min(D\_{\max},D_0 \times 2^n)) \\]

**2. Equal jitter**

Take approximately half the exponential delay as fixed and randomize the remaining half.

**3. Decorrelated jitter**

The next delay depends on the previous delay, with a random multiplier and an upper bound.

### **Interview question**

Why is exponential backoff with jitter better than fixed interval retries?

Because it:

- Reduces synchronized retries.
- Reduces traffic spikes.
- Gives overloaded systems recovery time.
- Reduces repeated contention.
- Improves stability during widespread transient failures.

## **20.7 Circuit Breaker pattern**

Must master for senior and above

### **What is a circuit breaker?**

A circuit breaker prevents a service from continuously calling a failing dependency.

It temporarily stops requests when the dependency is considered unhealthy.

It is inspired by electrical circuit breakers.

### **Why is it needed?**

Suppose:

```plaintext
Order Service → Payment Service
```

Payment Service becomes unavailable.

Without a circuit breaker:

- Every order attempts a payment call.
- Every request waits for a timeout.
- Threads accumulate.
- Connection pools become exhausted.
- Order Service may also become unavailable.

A circuit breaker prevents repeated calls during the failure period.

### **Three circuit breaker states**

[Designing for Failure: Mastering Timeouts, Retries, and Circuit Breakers](https://images.openai.com/static-rsc-4/4JKxNG1nRJ3-6-VtME-4yTyXF5C0fDEdYXnLY40P8ZRsFri0NcqKxLvmz8akOruGivVYu6H9tT8mqSWA6xpPx0-FHNX0MnBwiYaF-bkfeoRA4W7gCmcdNEWBd7TVVY3VWg_2mOf1XvB1veb1Ov79-9odGrdWwb6njkO5ni0Hauc?purpose=inline)

[systemdr.systemdrd.com](https://systemdr.systemdrd.com/p/designing-for-failure-mastering-timeouts?utm_source=chatgpt.com)

**1. Closed state**

Requests are allowed.

The circuit breaker monitors failures.

**2. Open state**

Requests are rejected immediately, or a configured fallback is executed.

The failing dependency is temporarily protected from additional traffic.

**3. Half-open state**

After a configured recovery interval, a limited number of test requests are allowed.

- If test requests succeed, the circuit closes.
- If test requests fail, it opens again.

### **Circuit breaker flow**

```plaintext
Request
   |
   v
Circuit Breaker
   |
   v
Is circuit closed?
   |
  Yes
   |
   v
Call downstream service
   |
   +---- Success ----> Return response
   |
   +---- Failure ----> Record failure
                          |
                          v
                 Threshold reached?
                          |
                         Yes
                          |
                          v
                     Open circuit
```

### **Circuit breaker configuration**

Common configuration parameters:

- Failure threshold.
- Failure rate threshold.
- Minimum request volume.
- Slow-call threshold.
- Slow-call duration.
- Open-state duration.
- Half-open permitted calls.
- Sliding window size.
- Sliding window type.
- Automatic transition behavior.

### **Types of circuit breaker metrics**

**Count-based window**

Measures failures across the last N calls.

**Time-based window**

Measures failures over a time period.

### **Circuit breaker vs retry**

| Retry                       | Circuit breaker                       |
| --------------------------- | ------------------------------------- |
| Attempts operation again    | Stops repeated calls                  |
| Useful for transient errors | Useful for persistent failures        |
| Can increase traffic        | Protects failing dependencies         |
| Usually short-lived         | Can remain open for a recovery period |

They can be combined carefully.

### **Important considerations**

- Do not open a circuit because of client validation errors.
- Distinguish dependency failure from application failure.
- Use separate breakers for independent dependencies.
- Configure half-open traffic carefully.
- Avoid synchronized recovery traffic.
- Do not treat every HTTP 500 as the same failure.
- Ensure fallbacks do not overload another dependency.

### **Real-world use cases**

- Payment gateway.
- External shipping API.
- Recommendation service.
- Search service.
- Fraud detection service.
- Third-party authentication provider.

## **20.8 Bulkhead pattern**

### **What is a bulkhead?**

A bulkhead isolates resources so that failure or overload in one workload does not consume resources needed by other workloads.

It is inspired by compartments in ships.

### **Problem without bulkheads**

Suppose an Order Service uses one shared thread pool for all downstream dependencies.

```plaintext
Order Service
      |
      v
Shared Thread Pool (100 threads)
      |
      +------ Payment Service
      |
      +------ Inventory Service
      |
      +------ Shipping Service
```

If Payment Service becomes extremely slow, it occupies all 100 threads.

Inventory and Shipping requests cannot execute.

### **Solution: Resource isolation**

```plaintext
Order Service
      |
      +---- Payment Pool (30 threads)
      |
      +---- Inventory Pool (30 threads)
      |
      +---- Shipping Pool (20 threads)
      |
      +---- Other Pool (20 threads)
```

If Payment Service fails, only its allocated resources are affected.

### **Types of bulkheads**

**1. Thread pool bulkhead**

Separate thread pools for dependencies.

**2. Semaphore bulkhead**

Limits the number of concurrent operations.

**3. Connection pool bulkhead**

Separate database or HTTP connection pools.

**4. Process bulkhead**

Run workloads in separate processes.

**5. Container bulkhead**

Use separate containers with resource limits.

**6. Node-level bulkhead**

Isolate workloads across different nodes.

**7. Availability Zone bulkhead**

Distribute critical services across zones.

**8. Tenant bulkhead**

Prevent one customer from consuming resources intended for others.

### **Bulkhead vs circuit breaker**

- Bulkhead isolates resources.
- Circuit breaker stops calls to failing dependencies.

They solve different problems and often work together.

### **Interview scenario**

A recommendation engine consumes excessive CPU and memory during peak traffic.

How would you prevent it from affecting checkout?

Possible solution:

- Separate deployment.
- Separate resource limits.
- Independent autoscaling.
- Separate worker pools.
- Request timeout.
- Circuit breaker.
- Graceful fallback.
- Lower priority than checkout.

## **20.9 Fallback and graceful degradation**

### **What is a fallback?**

A fallback provides an alternative response when the primary operation fails.

Example:

```plaintext
Product Service
      |
      v
Recommendation Service
      |
      v
Failure
      |
      v
Return popular products
```

Instead of failing the complete product page, the application displays generic popular products.

### **Types of fallback**

1. Cached response.
2. Default response.
3. Alternative service.
4. Static content.
5. Reduced functionality.
6. Previously computed result.
7. Queue for later processing.
8. Manual processing.
9. Read-only mode.

### **Graceful degradation**

Graceful degradation means reducing nonessential functionality while preserving critical system behavior.

Example: E-commerce platform.

| Functionality        | During dependency outage                       |
| -------------------- | ---------------------------------------------- |
| Browse products      | Available                                      |
| View product details | Available                                      |
| Checkout             | Available if required dependencies are healthy |
| Recommendations      | Disabled                                       |
| Product reviews      | Temporarily disabled                           |
| Email notifications  | Delayed                                        |
| Analytics            | Delayed                                        |

### **Priority-based degradation**

Classify features into three categories:

- Critical: Must remain operational.
- Important: Can operate with reduced functionality.
- Optional: Can be disabled temporarily.

### **Fallback design considerations**

- Cached data may be stale.
- Default data may not satisfy business rules.
- Alternative services may also be overloaded.
- Fallback responses must be clearly identified.
- Financial operations should not silently fall back to incorrect behavior.
- Security checks must never be bypassed as a fallback.

### **Fail open vs fail closed**

**Fail open:** Allow an operation when a dependency fails.

**Fail closed:** Reject an operation when a dependency fails.

Example:

- Optional recommendations: Fail open with no recommendations.
- Payment authorization: Fail closed if authorization cannot be verified.
- Access control: Generally fail closed.
- Noncritical analytics: Fail open by dropping or buffering events.

The correct choice depends on the security and business consequences.

## **20.10 Rate limiting and throttling**

### **What is rate limiting?**

Rate limiting controls how many requests a client, user, tenant, or service can make during a specified period.

Example:

```plaintext
API Gateway
     |
     v
Rate Limiter
     |
     +---- Within limit ----> Backend Service
     |
     +---- Exceeded limit --> HTTP 429
```

Why is rate limiting needed?

- Protect services from excessive traffic.
- Prevent abuse.
- Prevent accidental traffic spikes.
- Protect databases.
- Control infrastructure costs.
- Ensure fair resource allocation.
- Protect shared multi-tenant infrastructure.
- Prevent denial-of-service conditions.

### **Rate limiting vs throttling**

| Rate limiting                    | Throttling                                       |
| -------------------------------- | ------------------------------------------------ |
| Defines an allowed request rate  | Controls or slows request processing             |
| Can reject excess requests       | Can delay, queue, or reject requests             |
| Often enforced at API boundaries | Often enforced at service or resource boundaries |

### **Rate limiting algorithms**

**1. Fixed Window Counter**

Allows N requests within a fixed time window.

Example:

- 100 requests per minute.
- Counter resets at the start of each minute.

Problem: Boundary bursts.

A client can send 100 requests immediately before the window ends and another 100 immediately after it resets.

**2. Sliding Window Log**

Stores timestamps of requests.

Only requests within the last specified time interval are counted.

Advantages:

\- Accurate sliding-window enforcement.

Disadvantages:

- Memory overhead.
- Timestamp storage overhead.

**3. Sliding Window Counter**

Combines the previous and current window counters using a weighted approximation.

A simplified formula:

\\[ C = C\_{current} + C\_{previous}\times(1-\alpha) \\]

Where \\(\alpha\\) represents the fraction of the current window elapsed.

Advantages:

- Lower memory overhead.
- Smoother enforcement than fixed windows.

**4. Token Bucket**

[A Guide to Rate Limiting Strategies - ByteByteGo Newsletter](https://images.openai.com/static-rsc-4/mnMOV5atSYYaUQdzHAG4o5b0wqILN6oB0uoeb58BIforka7v2zTesRl3yD0cemGjimVkBZjDR-a_MQ8yDMLh2QZdaHR43daKGih7g5Np6LP8VpU4N65QX87QHApEFwWGWHLp7TNqP1dAXbSVwLHyLLNNE7wKM-VRMuXcpaOHWVw?purpose=inline)

[blog.bytebytego.com](https://blog.bytebytego.com/p/a-guide-to-rate-limiting-strategies?utm_source=chatgpt.com)

A bucket contains tokens.

- Tokens are added at a fixed rate.
- Each request consumes one or more tokens.
- If enough tokens exist, the request is accepted.
- If no tokens exist, the request is rejected or delayed.

Example:

- Bucket capacity: 100 tokens.
- Refill rate: 10 tokens/second.
- Each request consumes one token.

The system allows short bursts while controlling average traffic.

**5. Leaky Bucket**

Requests enter a queue and leave at a controlled processing rate.

```plaintext
Incoming Requests
       |
       v
   Queue/Bucket
       |
       | Fixed processing rate
       v
   Backend Service
```

Unlike a token bucket, which permits bursts up to bucket capacity, a leaky bucket smooths outgoing traffic.

### **Token bucket vs leaky bucket**

| Token bucket                  | Leaky bucket                  |
| ----------------------------- | ----------------------------- |
| Allows controlled bursts      | Smooths request output        |
| Tokens represent permission   | Queue represents pending work |
| Controls average request rate | Controls processing rate      |
| Useful for API quotas         | Useful for traffic shaping    |

### **Distributed rate limiting**

A single API gateway instance can enforce limits locally.

However, when multiple gateway instances exist, local counters can result in inconsistent global limits.

Example:

```plaintext
                 Load Balancer
                       |
             +---------+---------+
             |         |         |
             v         v         v
          Gateway 1 Gateway 2 Gateway 3
             |         |         |
             +---------+---------+
                       |
                    Redis
             Shared rate-limit state
```

Redis can maintain distributed counters using atomic operations and scripts.

Important challenges:

- Atomic increments.
- Counter expiration.
- Network latency.
- Redis availability.
- Hot keys.
- Clock synchronization.
- Multi-region enforcement.
- Fail-open vs fail-closed behavior.

### **Rate limiting dimensions**

Rate limits can be applied by:

- IP address.
- User ID.
- API key.
- Tenant ID.
- Service identity.
- Endpoint.
- Geographic region.
- Subscription plan.
- Global infrastructure capacity.

### **Advanced interview topics**

- Hierarchical rate limiting.
- Per-user and global limits.
- Weighted rate limiting.
- Adaptive rate limiting.
- Distributed quota allocation.
- Rate-limit fairness.
- Priority-based rate limiting.
- Rate limiting across regions.
- Rate limiting with Redis Cluster.
- Rate limiting under Redis failure.

## **20.11 Load shedding**

### **What is load shedding?**

Load shedding is the intentional rejection or dropping of some work when a system is overloaded.

The objective is to protect critical operations and prevent complete system failure.

Example:

A service can handle 10,000 requests per second, but incoming traffic suddenly increases to 50,000 requests per second.

Instead of accepting everything and crashing, it rejects lower-priority requests.

### **Load shedding architecture**

```plaintext
Incoming Traffic: 50,000 RPS
           |
           v
     Load Shedding
           |
      +----+----+
      |         |
      v         v
  Critical   Optional
  Requests   Requests
      |         |
      v         v
  Processed   Rejected
```

### **Load shedding strategies**

**1. Priority-based shedding**

Preserve high-priority operations.

Example:

- Payment: High priority.
- Checkout: High priority.
- Product recommendations: Low priority.
- Analytics: Low priority.

**2. Random shedding**

Reject a proportion of incoming requests.

**3. Probabilistic shedding**

Increase rejection probability as resource utilization rises.

**4. Deadline-based shedding**

Reject requests that are unlikely to complete before their deadline.

**5. Queue-based shedding**

Reject requests when queues exceed configured limits.

**6. Resource-based shedding**

Reject work when CPU, memory, thread pools, or connection pools approach dangerous utilization levels.

### **Load shedding vs rate limiting**

Rate limiting controls how much traffic a client can send.

Load shedding protects the system when actual processing capacity is insufficient.

### **Load shedding vs graceful degradation**

- Load shedding rejects selected work.
- Graceful degradation reduces functionality.

They can be combined.

### **Principal-level consideration**

Load shedding should be business-aware.

A system should not randomly reject high-value payment transactions while preserving optional recommendation requests.

## **20.12 Adaptive concurrency control**

### **What is concurrency?**

Concurrency is the number of operations being processed or in progress at a particular time.

Example:

A service processes 100 concurrent database requests.

If the database becomes slow, those requests occupy connections and application resources for longer.

Eventually, the system can become overloaded.

### **What is adaptive concurrency?**

Adaptive concurrency dynamically adjusts the maximum number of concurrent requests based on observed system performance.

Instead of using a fixed concurrency limit, the system learns how much concurrency the dependency can safely handle.

### **Example**

Initially:

- Maximum concurrency: 100.
- Average latency: 50 ms.

Database latency increases to 500 ms.

The concurrency controller detects increased latency and reduces permitted concurrency.

After recovery, it cautiously increases concurrency.

### **Common approaches**

- AIMD: Additive Increase, Multiplicative Decrease.
- Gradient-based concurrency limits.
- Latency-based controllers.
- Queue-depth-based controllers.
- Resource utilization-based controllers.

### **AIMD**

AIMD has two main behaviors:

**Additive increase:** Increase concurrency gradually when the system is healthy.

**Multiplicative decrease:** Reduce concurrency significantly when congestion is detected.

This avoids aggressively overwhelming a dependency.

### **Where to use it**

- Database connection management.
- HTTP clients.
- API gateways.
- RPC systems.
- Kafka consumers.
- High-throughput backend services.

### **Important distinction**

Rate limiting controls requests over time.

Concurrency limiting controls requests currently in progress.

A service may receive only 100 requests per second but still have 10,000 concurrent operations if each operation takes a very long time.

## **20.13 Hedged requests**

### **What are hedged requests?**

Hedged requests are duplicate requests sent to alternative replicas when the original request is taking longer than expected.

The system uses the first successful response and cancels unnecessary duplicate work where possible.

### **Example**

Suppose a read request is sent to Replica A.

Normally it responds in 30 ms.

But this particular request is taking 200 ms.

The client sends another request to Replica B.

```plaintext
                Read Request
                     |
                +----+----+
                |         |
                v         v
             Replica A  Replica B
              200 ms      40 ms
                |          |
                |          v
                |       Response
                |          |
                +------> Return first
                         successful result
```

### **Why is it useful?**

Distributed systems often experience tail latency.

Even if most requests are fast, a small percentage may be extremely slow.

Hedged requests can reduce P99 latency for suitable operations.

### **Risks**

- Duplicate work.
- Additional infrastructure load.
- Increased database reads.
- Resource contention.
- Duplicate side effects.
- Unnecessary requests after the first response succeeds.

### **Best practices**

- Use only for suitable operations, usually idempotent reads.
- Hedge only after a latency threshold.
- Limit duplicate requests.
- Cancel losing requests where possible.
- Use only when replicas are sufficiently independent.
- Monitor extra load.
- Avoid hedging during system-wide overload.

**Interview distinction:** Retries usually happen after a failure or timeout. Hedged requests are initiated because an operation is unusually slow, potentially before it has failed.

## **20.14 Health checks**

Health checks allow infrastructure and orchestration systems to determine whether an application is operating correctly.

### **Three important Kubernetes probes**

Must know for Kubernetes interviews

**1. Liveness probe**

Determines whether the container should be restarted.

Example:

An application enters a deadlocked state and cannot process requests.

The liveness probe fails repeatedly, so Kubernetes restarts the container.

**2. Readiness probe**

Determines whether the application is ready to receive traffic.

Example:

A service has started, but it is still loading configuration and warming its cache.

It should not receive production traffic until it is ready.

**3. Startup probe**

Provides additional startup time for applications that take a long time to initialize.

It prevents liveness and readiness checks from incorrectly treating a slow startup as a failure.

### **Comparison**

| Probe     | Purpose                       | Failure consequence                                               |
| --------- | ----------------------------- | ----------------------------------------------------------------- |
| Liveness  | Is the application alive?     | Container restart                                                 |
| Readiness | Can it receive traffic?       | Removed from ready endpoints                                      |
| Startup   | Has initialization completed? | Startup checks continue; configured failure can restart container |

### **Health check implementation**

A service can expose endpoints such as:

```http
GET /health/live
GET /health/ready
GET /health/startup
```

The exact endpoint names are application-specific.

### **Shallow vs deep health checks**

**Shallow health check**

Checks whether the application process is functioning.

**Deep health check**

Checks important dependencies such as:

- Database.
- Cache.
- Message broker.
- External APIs.

### **Important design consideration**

Do not make every health check depend on every downstream dependency.

Suppose Redis is unavailable, but your service can still serve database-backed operations.

If the liveness check depends on Redis, Kubernetes may repeatedly restart a perfectly functional application.

That can make the incident worse.

A good design distinguishes:

- Process health.
- Traffic readiness.
- Dependency health.
- Business capability health.

### **Advanced topics**

- Health check aggregation.
- Dependency health propagation.
- Readiness during deployments.
- Health check flapping.
- Probe thresholds.
- Probe intervals.
- Probe timeouts.
- Startup grace periods.
- Synthetic health checks.
- Health checks in multi-region deployments.

## **20.15 Failover and failback**

### **Failover**

Failover is the process of switching from a failed primary component to an alternative healthy component.

Example:

```plaintext
                 Application
                      |
                      v
                Primary DB
                      |
                   Failure
                      |
                      v
                Standby DB
                      |
                      v
                  Failover
```

### **Types of failover**

**1. Automatic failover**

The system detects failure and switches automatically.

**2. Manual failover**

An operator initiates the switch.

**3. Planned failover**

Used for maintenance or controlled migrations.

**4. Unplanned failover**

Triggered by unexpected failures.

### **Failback**

Failback is the process of returning to the preferred or original infrastructure after recovery.

Example:

- Primary database fails.
- Standby database takes over.
- Original primary is repaired.
- Data synchronization is verified.
- Roles are switched back if appropriate.

### **Failover challenges**

- Split-brain.
- Data loss.
- Replication lag.
- Stale DNS records.
- Connection pool failures.
- Duplicate writes.
- Client retry behavior.
- In-flight transactions.
- Failover detection delays.
- Recovery sequencing.

### **Failover design considerations**

Before failing over, determine:

1. Is the original primary truly unavailable?
2. Is the replacement sufficiently up to date?
3. Can only one component accept writes?
4. What happens to in-flight transactions?
5. Can applications reconnect?
6. How is data integrity validated?
7. How will failback work?

**Important:** Failover is not automatically safe just because another replica exists. You must understand the consistency and data-loss implications.

## **20.16 Redundancy and replication**

### **Redundancy**

Redundancy means having additional components that can take over if primary components fail.

Types:

- Hardware redundancy.
- Network redundancy.
- Compute redundancy.
- Storage redundancy.
- Database redundancy.
- Application redundancy.
- Geographic redundancy.

### **Replication**

Replication maintains copies of data or system state across multiple components.

Types:

**Synchronous replication**

The primary waits for the required replica acknowledgments before considering the write committed.

Advantages:

\- Can provide stronger durability guarantees.

Disadvantages:

- Higher write latency.
- Reduced write availability when required replicas are unavailable.

**Asynchronous replication**

The primary acknowledges the write before replicas necessarily receive it.

Advantages:

- Lower write latency.
- Less dependency on remote replicas.

Disadvantages:

- Replication lag.
- Potential loss of recently acknowledged writes during certain failures.

**Semi-synchronous replication**

The primary waits for a limited acknowledgment condition rather than full synchronization with all replicas.

### **Replication topology**

- Primary-replica.
- Multi-primary.
- Leaderless.
- Chain replication.
- Quorum-based replication.

### **Redundancy does not guarantee availability**

Two replicas can fail together if they share:

- The same availability zone.
- The same network.
- The same power supply.
- The same credentials.
- The same faulty software release.
- The same configuration error.

This is called correlated failure.

### **Advanced interview concept: N+1 redundancy**

A system has enough spare capacity to continue functioning after one component fails.

For example, four nodes are sufficient to handle normal traffic, but the cluster has five nodes to tolerate the loss of one node without exceeding capacity limits.

You must distinguish between having redundant nodes and having enough redundant capacity.

## **20.17 Chaos engineering**

Very important for Staff and Principal interviews

### **What is chaos engineering?**

Chaos engineering is the disciplined practice of intentionally introducing controlled failures to understand how a system behaves under adverse conditions.

The objective is to discover weaknesses before real incidents expose them.

### **Why is it necessary?**

A system may appear reliable during normal operation but fail unexpectedly when:

- A database becomes unavailable.
- Kafka loses a broker.
- Network latency increases.
- A service crashes.
- A region becomes inaccessible.
- Traffic increases dramatically.

Chaos engineering tests these assumptions.

### **Chaos engineering process**

[Your First Chaos Engineering Experiment With ChaosToolkit | DevLearnOps](https://images.openai.com/static-rsc-4/4QEntAI2d9pTM2vq868f98D6Dzz973ReHZfy3y9BlZPxe7Vu0S00ufngnD9ywBQsNeWnyHwsXrgeRuEjHDCyVDlzCkO7BTFXZcqHPAbEnBZqSrYLuLGYY99K4d0v45QYk9dR10aCTyQ_1J4r61XVpTEZrFbQAplNuuabaoHtwTI?purpose=inline)

[devlearnops.com](https://devlearnops.com/first-chaos-experiment-with-chaostoolkit?utm_source=chatgpt.com)

**Step 1: Define steady state**

Establish what normal operation looks like.

Example:

- API availability: 99.9%.
- P99 latency: below 300 ms.
- Error rate: below 0.1%.

**Step 2: Form a hypothesis**

Example:

"If Inventory Service becomes unavailable, customers can still browse products, and checkout requests fail safely without affecting payment processing."

**Step 3: Introduce controlled failure**

Examples:

- Kill a container.
- Introduce latency.
- Drop packets.
- Stop a database replica.
- Terminate a Kafka broker.
- Exhaust CPU resources.

**Step 4: Observe behavior**

Measure:

- Error rates.
- Latency.
- Availability.
- Recovery time.
- Queue depth.
- Resource utilization.
- Customer impact.

**Step 5: Compare results with the hypothesis**

Determine whether the system behaved as expected.

**Step 6: Fix weaknesses**

Introduce architectural improvements.

**Step 7: Repeat**

Make chaos testing a continuous engineering practice.

### **Types of chaos experiments**

| Experiment           | Failure simulated               |
| -------------------- | ------------------------------- |
| Process kill         | Application crash               |
| Container kill       | Container failure               |
| Node termination     | Host failure                    |
| Network latency      | Slow network                    |
| Packet loss          | Network degradation             |
| DNS failure          | Name resolution outage          |
| CPU stress           | CPU exhaustion                  |
| Memory stress        | Memory pressure                 |
| Database failure     | Database outage                 |
| Kafka broker failure | Messaging infrastructure outage |
| Zone failure         | Availability Zone disruption    |
| Region failure       | Regional disaster               |

### **Chaos engineering tools**

- Chaos Mesh.
- LitmusChaos.
- Gremlin.
- AWS Fault Injection Service.

### **Chaos engineering vs fault injection**

Fault injection is the act of deliberately introducing faults.

Chaos engineering is broader: it includes hypotheses, controlled experiments, measurement, analysis, and improvement.

### **Advanced chaos engineering topics**

- GameDays.
- Production chaos experiments.
- Blast radius control.
- Experiment scheduling.
- Steady-state hypothesis.
- Failure injection automation.
- Chaos testing in Kubernetes.
- Multi-region failure experiments.
- Dependency failure testing.
- Chaos engineering governance.
- Continuous resilience verification.

### **Safety requirements**

- Start in development and staging.
- Obtain operational approval for production experiments.
- Define an abort condition.
- Limit the blast radius.
- Protect critical workloads.
- Monitor customer impact.
- Have recovery procedures ready.
- Do not run uncontrolled failure experiments.

## **20.18 Fault injection and resilience testing**

Fault injection is used to verify specific failure-handling behavior.

Examples:

**Application-level injection**

- Throw exceptions.
- Simulate slow method execution.
- Return HTTP 500.
- Return malformed responses.

**Network-level injection**

- Add latency.
- Drop packets.
- Reset connections.
- Introduce bandwidth limitations.

**Infrastructure-level injection**

- Kill processes.
- Stop containers.
- Terminate nodes.
- Exhaust disk space.

**Data-level injection**

- Introduce duplicate events.
- Send malformed messages.
- Deliver events out of order.
- Simulate stale reads.

### **Fault injection vs load testing**

- Load testing measures performance under workload.
- Fault injection tests behavior under failure.
- Chaos engineering tests resilience through controlled experiments.

They can be combined.

Example:

Generate 10,000 requests per second while randomly terminating application instances.

Measure whether the system continues meeting its availability objective.

## **20.19 Common resilience anti-patterns**

These are particularly important interview topics.

| Anti-pattern                    | Why it is dangerous                | Better approach                              |
| ------------------------------- | ---------------------------------- | -------------------------------------------- |
| No timeouts                     | Requests wait indefinitely         | Explicit bounded timeouts                    |
| Infinite retries                | Retry storms                       | Bounded retries                              |
| Retry at every layer            | Traffic amplification              | Controlled retry ownership                   |
| No jitter                       | Synchronized traffic spikes        | Randomized backoff                           |
| One shared thread pool          | Resource exhaustion                | Bulkheads                                    |
| One shared database             | Failure coupling                   | Independent data ownership where appropriate |
| No circuit breakers             | Repeated calls to failing services | Circuit breakers                             |
| Excessive circuit breakers      | Unnecessary failures               | Evidence-based thresholds                    |
| Deep health checks for liveness | Restart cascades                   | Separate liveness and readiness              |
| Unbounded queues                | Memory exhaustion                  | Bounded queues and backpressure              |
| No load shedding                | Total system collapse              | Priority-based shedding                      |
| Blind fallback                  | Incorrect business results         | Explicit fallback contracts                  |
| Duplicate side effects          | Double payments or orders          | Idempotency                                  |
| Single-region replicas          | Shared failure domain              | Multi-zone or multi-region redundancy        |
| Untested failover               | Recovery surprises                 | Regular failover drills                      |

### **Module 20 — Interview questions**

1. What is fault tolerance?
2. What is the difference between fault tolerance and resilience?
3. What is a partial failure?
4. What is a cascading failure?
5. Explain timeout propagation.
6. Why are retries dangerous?
7. Explain exponential backoff with jitter.
8. How does a circuit breaker work?
9. Explain all circuit breaker states.
10. Circuit breaker vs retry?
11. Bulkhead vs circuit breaker?
12. What is graceful degradation?
13. Fail open vs fail closed?
14. Token bucket vs leaky bucket?
15. Sliding window vs fixed window?
16. Rate limiting vs concurrency limiting?
17. What is load shedding?
18. What are hedged requests?
19. How do you avoid duplicate payments during retries?
20. Explain Kubernetes liveness, readiness, and startup probes.
21. What is failover vs failback?
22. What is correlated failure?
23. What is chaos engineering?
24. How would you test an entire region's failure?
25. How would you prevent a downstream outage from taking down your platform?

# **MODULE 21 — RELIABILITY ENGINEERING AND SITE RELIABILITY ENGINEERING (SRE)**

## **21.1 What is reliability engineering?**

Reliability engineering is the discipline of designing, building, testing, and operating systems so that they perform their intended functions consistently over time.

It focuses on:

- Preventing failures.
- Detecting failures.
- Reducing failure impact.
- Recovering quickly.
- Measuring reliability.
- Continuously improving operational performance.

### **Reliability vs availability**

Reliability asks:

"Will the system continue to perform correctly over a given period?"

Availability asks:

"Is the system operational and accessible when needed?"

Consider two systems.

**System A**

- Rare failures.
- When it fails, recovery takes 10 hours.

**System B**

- Frequent short interruptions.
- Recovery takes 10 seconds.

System B could have higher availability despite having more frequent failures.

Reliability and availability are therefore different dimensions.

## **21.2 Availability**

Availability measures the proportion of time a system is operational and accessible according to a defined measurement.

Formula:

\\[ Availability = \frac{Uptime}{Uptime + Downtime} \\]

Alternatively:

\\[ Availability = 1 - \frac{Downtime}{Total\ Time} \\]

### **Availability percentages**

**Downtime budget comparison**

Assuming a 365-day year and continuous measurement.

**99%**

3 days 15 hours 36 minutes

**99.9%**

8 hours 45 minutes 36 seconds

**99.95%**

4 hours 22 minutes 48 seconds

**99.99%**

52 minutes 33.6 seconds

**99.999%**

5 minutes 15.36 seconds

**99.9999%**

31.536 seconds

### **Availability calculation example**

Suppose a service is down for 43.2 minutes in a 30-day month.

Total monthly time:

\\[ 30 \times 24 \times 60 = 43200 \text{ minutes} \\]

Downtime:

\\[ 43.2 \text{ minutes} \\]

Availability:

\\[ 1-\frac{43.2}{43200}=0.999 \\]

Therefore:

\\[ Availability=99.9\\% \\]

### **Important interview point**

Always clarify:

- What counts as downtime?
- Is availability measured externally or internally?
- Is planned maintenance excluded?
- Is the metric per request or per unit of time?
- What is the measurement window?
- Does degraded functionality count as unavailable?

A system can be technically up while failing most customer requests.

## **21.3 Reliability mathematics**

### **Reliability function**

For a system with a constant failure rate and an exponential failure-time distribution:

\\[ R(t)=e^{-\lambda t} \\]

Where:

- \\(R(t)\\): Probability of surviving until time \\(t\\).
- \\(\lambda\\): Constant failure rate.
- \\(t\\): Time.

This is a simplified reliability model; real systems often have nonconstant failure rates.

### **Series system reliability**

In a series system, every component must work for the complete system to work.

Suppose:

- Service A availability = 99.9%.
- Service B availability = 99.9%.
- Service C availability = 99.9%.

Assuming independent failures:

\\[ A\_{system}=A_1 \times A_2 \times A_3 \\]

\\[ =0.999^3 \\]

\\[ =99.7003\\% \\]

This demonstrates why excessive synchronous dependencies can reduce end-to-end availability.

### **Parallel system reliability**

In an ideal independent redundant system, the system works if at least one component works.

\\[ A\_{system}=1-(1-A_1)(1-A_2) \\]

Suppose two independent replicas each have 99% availability.

\\[ A\_{system}=1-(0.01 \times 0.01) \\]

\\[ =99.99\\% \\]

### **Important limitation**

The formula assumes independent failures and effective failover.

Real systems may have correlated failures due to:

- Shared infrastructure.
- Shared software bugs.
- Shared configuration.
- Shared network.
- Shared power.
- Shared control planes.

Redundancy is less valuable when failures are correlated.

## **21.4 SLA, SLO, and SLI**

One of the most frequently tested SRE topics

These three concepts are fundamental to reliability engineering.

### **SLI — Service Level Indicator**

An SLI is a quantitative measurement of service behavior.

Examples:

- Request success rate.
- API latency.
- Availability.
- Error rate.
- Durability.
- Freshness.
- Throughput.

Example:

```plaintext
Successful eligible requests
--------------------------------
Total eligible requests
```

This is an availability-oriented SLI.

### **SLO — Service Level Objective**

An SLO is the target value for an SLI over a defined measurement period.

Example:

"99.9% of eligible API requests should succeed over a rolling 30-day period."

### **SLA — Service Level Agreement**

An SLA is a formal agreement with users or customers that defines service commitments and potential consequences for failing to meet them.

It may include:

- Availability commitments.
- Measurement rules.
- Exclusions.
- Support obligations.
- Service credits.
- Contractual remedies.

### **Comparison**

| SLI                     | SLO                         | SLA                                 |
| ----------------------- | --------------------------- | ----------------------------------- |
| Measurement             | Internal or external target | Formal commitment                   |
| What happened?          | What do we aim for?         | What do we promise?                 |
| Metric                  | Objective                   | Agreement                           |
| Example: 99.95% success | Target: 99.9%               | Contractual availability commitment |

### **Types of SLIs**

**Availability SLI**

Percentage of valid requests that succeed.

**Latency SLI**

Percentage of eligible requests completed within a latency threshold.

**Throughput SLI**

Requests or operations successfully processed per unit time.

**Durability SLI**

Probability that committed data remains intact and retrievable.

**Freshness SLI**

How quickly data becomes available to consumers.

**Correctness SLI**

Percentage of operations producing correct results.

### **Multi-dimensional SLOs**

A production service should not have only one SLO.

Example:

| Indicator                     | Target                                    |
| ----------------------------- | ----------------------------------------- |
| Availability                  | 99.95%                                    |
| P99 latency                   | Below 300 ms                              |
| Data freshness                | Below 5 seconds                           |
| Successful payment processing | 99.99% for eligible transactions          |
| Recovery time                 | Within 15 minutes for a specified failure |

These are illustrative targets, not universal recommendations.

### **Request-based vs time-based SLIs**

**Time-based SLI**

Measures the percentage of time a system is operational.

**Request-based SLI**

Measures the percentage of eligible requests meeting defined criteria.

Request-based measurement is often more meaningful for APIs because a service may be reachable while individual requests fail.

## **21.5 Error budgets**

### **What is an error budget?**

An error budget is the amount of unreliability permitted by an SLO.

If your SLO is 99.9%, the error budget is 0.1%.

Formula:

\\[ Error\ Budget=1-SLO \\]

For an SLO of 99.9%:

\\[ 1-0.999=0.001 \\]

That means 0.1% of eligible requests may fail within the measurement window, under the defined SLI.

### **Example**

Suppose:

- Monthly requests = 10 million.
- SLO = 99.9%.
- Error budget = 0.1%.

Allowed unsuccessful requests:

\\[ 10,000,000 \times 0.001 \\]

\\[ =10,000 \\]

The service has a budget of 10,000 unsuccessful eligible requests for that measurement period.

### **Error budget policies**

When the error budget is healthy:

- Continue planned feature development.
- Run controlled experiments.
- Introduce changes using normal release safeguards.

When the error budget is nearly exhausted:

- Reduce risky releases.
- Prioritize reliability improvements.
- Investigate major incidents.
- Increase testing and deployment safeguards.

When the error budget is exhausted:

- Follow the organization's agreed reliability policy.
- Potentially pause nonessential risky releases.
- Prioritize reliability work until the service returns to an acceptable state.

### **Why error budgets matter**

Without error budgets, teams often face two extremes:

1. Developers prioritize feature delivery without considering reliability.
2. Operations teams attempt to prevent every possible failure, slowing delivery excessively.

Error budgets provide a measurable way to balance reliability and engineering velocity.

### **Error budget burn rate**

Burn rate measures how quickly the service consumes its error budget relative to the expected rate.

A burn rate of 1 means the budget is being consumed at the rate expected by the SLO.

A burn rate of 10 means it is being consumed ten times faster.

A fast burn can indicate a serious incident even when the overall monthly availability still appears acceptable.

### **Advanced topics**

- Multi-window burn-rate alerting.
- Fast-burn alerts.
- Slow-burn alerts.
- Error budget policies.
- Per-service error budgets.
- Platform-level error budgets.
- Cross-service SLOs.
- Dependency error budgets.
- Error budget ownership.
- Error budget forecasting.

## **21.6 MTBF, MTTR, MTTD, MTTA**

These metrics help engineering organizations measure failure frequency and incident response.

### **MTBF — Mean Time Between Failures**

Average operating time between failures.

For repairable systems, it is commonly calculated as:

\\[ MTBF=\frac{Total\ Operating\ Time}{Number\ of\ Failures} \\]

Example:

A service operates for 1,000 hours and experiences five failures.

\\[ MTBF=\frac{1000}{5}=200\ hours \\]

### **MTTR — Mean Time To Repair / Recover**

MTTR has multiple interpretations depending on the organization.

It can mean mean time to repair, recover, or restore service.

Always clarify the exact start and end events.

Example:

An incident is detected at 10:00 AM and service is restored at 10:30 AM.

Recovery time = 30 minutes.

### **MTTD — Mean Time To Detect**

Average time between incident occurrence and detection.

### **MTTA — Mean Time To Acknowledge**

Average time between alert generation and an engineer acknowledging the incident.

### **Comparison**

| Metric | What it measures            |
| ------ | --------------------------- |
| MTBF   | Failure frequency           |
| MTTR   | Repair or recovery duration |
| MTTD   | Detection speed             |
| MTTA   | Acknowledgment speed        |

### **How to improve these metrics**

**Improve MTBF**

- Better testing.
- Better architecture.
- Safer deployments.
- Dependency isolation.
- Configuration validation.
- Preventive maintenance.

**Improve MTTD**

- Better monitoring.
- SLO-based alerts.
- Synthetic checks.
- Distributed tracing.
- Anomaly detection.

**Improve MTTA**

- Effective alert routing.
- Clear ownership.
- On-call schedules.
- Escalation automation.

**Improve MTTR**

- Runbooks.
- Automated rollback.
- Automated failover.
- Incident command.
- Better diagnostics.
- Recovery automation.

### **Important distinction**

A high MTBF does not automatically imply high availability.

A system may fail infrequently but take several days to recover.

## **21.7 RTO and RPO**

Essential for disaster recovery interviews

### **RTO — Recovery Time Objective**

RTO defines the maximum acceptable duration for restoring a system after a disruption.

Example:

RTO = 30 minutes.

The business expects the service to be restored within 30 minutes after a qualifying disaster.

### **RPO — Recovery Point Objective**

RPO defines the maximum acceptable amount of data loss measured in time.

Example:

RPO = 5 minutes.

The business can tolerate losing up to five minutes of recent data under the agreed recovery scenario.

### **RTO vs RPO**

| RTO                          | RPO                                  |
| ---------------------------- | ------------------------------------ |
| How quickly must we recover? | How much data can we afford to lose? |
| Time to restore service      | Acceptable data-loss window          |
| Recovery capability          | Data protection capability           |

### **Example**

A banking service requires:

- RTO: 5 minutes.
- RPO: 0 seconds for committed ledger transactions.

This implies extremely strong recovery and data durability requirements.

It is much more expensive and difficult than an analytics system that tolerates:

- RTO: 24 hours.
- RPO: 12 hours.

### **RTO/RPO design implications**

RTO influences:

- Standby infrastructure.
- Automated failover.
- Recovery automation.
- Deployment readiness.
- Infrastructure provisioning.

RPO influences:

- Replication strategy.
- Backup frequency.
- Transaction logging.
- Commit acknowledgment.
- Replication lag.
- Data durability guarantees.

### **Recovery tiers**

| Tier               | Example recovery approach                     |
| ------------------ | --------------------------------------------- |
| Backup and restore | Restore infrastructure and data after failure |
| Pilot light        | Minimal core infrastructure running           |
| Warm standby       | Reduced-capacity environment ready            |
| Hot standby        | Fully provisioned standby environment         |
| Active-active      | Multiple live regions serving traffic         |

These are broad patterns; actual recovery times depend on implementation and testing.

## **21.8 Incident management**

An incident is an event that causes or threatens an unacceptable impact on a service, customer, or business operation.

Examples:

- API outage.
- Database outage.
- Payment processing failure.
- Data corruption.
- Security breach.
- Regional infrastructure outage.
- Severe latency degradation.

### **Incident management lifecycle**

[Medium](https://images.openai.com/static-rsc-4/uQQT-iXTol9D0kaaJBB2FYQXjwqRIXwonxDnoIoYelTqgNgEf55fdsxuYE5PKk4vssIg2yf6TcmW9M9x284M-Z_44wmSfS9bZie_o3WIa0LrdA80vEj-D2dToJ71ZLXpZDD9WnXtf93osi_yV6aKg_tlt-CurbncZQA0xyEt0do?purpose=inline)

[medium.com](https://medium.com/illuminate-financial/beyond-dashboards-how-ai-is-redefining-the-sre-playbook-93cfe4bef33d?utm_source=chatgpt.com)

**Phase 1: Detection**

Incident identified through:

- Alerts.
- Monitoring.
- Customer reports.
- Synthetic tests.
- Automated anomaly detection.

**Phase 2: Triage**

Determine:

- What is failing?
- Which users are affected?
- What is the business impact?
- Which services are affected?
- Is the issue growing?

**Phase 3: Classification**

Assign severity based on:

- Customer impact.
- Business impact.
- Data integrity.
- Security implications.
- Scope.
- Duration.

**Phase 4: Response**

Assign roles and coordinate investigation.

**Phase 5: Mitigation**

Restore service or reduce customer impact.

Possible actions:

- Rollback.
- Failover.
- Disable a feature flag.
- Shed load.
- Scale infrastructure.
- Disable an unhealthy dependency.
- Restore from backup.

**Phase 6: Resolution**

Confirm that the system is operating correctly.

**Phase 7: Learning**

Conduct a postmortem and track corrective actions.

### **Incident roles**

**Incident Commander**

Coordinates incident response and makes sure work is organized.

**Technical Lead**

Directs technical investigation and remediation.

**Communications Lead**

Communicates status to stakeholders and customers.

**Operations / SRE Responders**

Execute operational actions and monitor recovery.

For smaller incidents, one engineer may fulfill multiple roles.

### **Incident severity**

A common model is:

- SEV-1: Critical widespread business or customer impact.
- SEV-2: Major degradation or substantial impact.
- SEV-3: Limited impact with workaround.
- SEV-4: Minor issue or low-priority defect.

Exact definitions vary by company.

### **Incident communication**

A good incident update includes:

1. Current impact.
2. Affected services.
3. Scope of affected customers.
4. Current mitigation.
5. Next update time.
6. Known limitations.

Do not speculate about root cause before sufficient evidence exists.

## **21.9 Root cause analysis (RCA)**

### **What is RCA?**

Root cause analysis is a systematic process of understanding the underlying factors that contributed to an incident.

Example:

Incident:

Checkout service becomes unavailable.

Possible chain:

```plaintext
Traffic spike
     |
     v
Database connection exhaustion
     |
     v
Requests block waiting for connections
     |
     v
Application thread pool exhausted
     |
     v
Checkout requests fail
```

The immediate symptom is application unavailability.

The contributing causes may include:

- Insufficient connection limits.
- Slow queries.
- Missing load shedding.
- Lack of autoscaling.
- No concurrency protection.

### **RCA techniques**

**1. Five Whys**

Repeatedly ask why an event occurred.

Example:

- Why did checkout fail? Database connections were exhausted.
- Why were they exhausted? Requests held connections too long.
- Why did requests hold them? Database queries became slow.
- Why were queries slow? A new query caused a full table scan.
- Why was it deployed? Query performance testing did not cover production-scale data.

The result identifies process and technical improvements.

**2. Fishbone diagram**

Categorizes contributing factors:

- People.
- Process.
- Technology.
- Environment.
- Infrastructure.
- Dependencies.

**3. Fault tree analysis**

Starts with a failure event and breaks down the combinations of conditions that can produce it.

**4. Failure Mode and Effects Analysis (FMEA)**

Identifies potential failure modes and assesses:

- Severity.
- Occurrence.
- Detectability.

**5. Timeline analysis**

Reconstructs events using logs, metrics, traces, deployment records, and operator actions.

### **Important distinction**

RCA should not simply identify the last engineer who made a change.

It should identify the system conditions that allowed the failure to occur and spread.

## **21.10 Blameless postmortems**

A blameless postmortem focuses on learning rather than punishment.

### **Postmortem structure**

1. Incident summary.
2. Impact.
3. Timeline.
4. Detection method.
5. Root causes.
6. Contributing factors.
7. What worked well.
8. What did not work.
9. Recovery actions.
10. Preventive actions.
11. Action owners.
12. Deadlines.
13. Follow-up review.

### **Example**

**Incident:** Payment API experienced elevated latency.

**Impact:** Some customers could not complete checkout.

**Trigger:** External payment provider latency increased.

**Contributing factors:**

- Long timeout configuration.
- No dependency-specific bulkhead.
- Excessive retries.
- Missing load shedding.

**Corrective actions:**

- Introduce deadline propagation.
- Configure circuit breaker.
- Add concurrency limits.
- Add retry budget.
- Add provider-specific SLO.
- Conduct resilience testing.

### **What makes a good postmortem?**

- Accurate timeline.
- Evidence-based conclusions.
- Clear customer impact.
- No personal blame.
- Actionable remediation.
- Named owners.
- Measurable completion criteria.
- Follow-up verification.

### **Advanced concepts**

- Near-miss analysis.
- Repeated incident detection.
- Corrective action prioritization.
- Postmortem quality measurement.
- Organizational learning.
- Reliability improvement tracking.

## **21.11 Capacity planning**

Capacity planning determines the resources required to handle expected and unexpected workloads.

### **Why capacity planning matters**

A system can be architecturally correct and still fail because it lacks enough:

- CPU.
- Memory.
- Database connections.
- Network bandwidth.
- Storage.
- Kafka partitions.
- Consumer capacity.
- Cache memory.

### **Capacity planning process**

**Step 1: Measure current workload**

Collect:

- Requests per second.
- Concurrent users.
- Average request size.
- CPU utilization.
- Memory usage.
- Database throughput.
- Network throughput.
- Queue depth.
- Latency percentiles.

**Step 2: Understand growth**

Forecast:

- Daily growth.
- Monthly growth.
- Seasonal demand.
- Marketing campaigns.
- Product launches.
- Geographic expansion.

**Step 3: Estimate resource requirements**

Suppose:

- Average throughput: 2,000 RPS.
- One instance safely handles 500 RPS.
- Required capacity: 4 instances.

If you also require N+1 capacity:

\\[ Instances=4+1=5 \\]

This is a simplified calculation. Real sizing must include headroom, request variability, tail latency, autoscaling delay, and failure scenarios.

**Step 4: Define headroom**

Avoid running infrastructure at maximum capacity under normal conditions.

**Step 5: Validate through load testing**

Test realistic and peak workloads.

**Step 6: Plan scaling**

- Horizontal scaling.
- Vertical scaling.
- Database scaling.
- Partition scaling.
- Queue scaling.
- Cache scaling.

### **Advanced capacity topics**

- Peak-to-average ratio.
- Seasonal capacity planning.
- Capacity forecasting.
- Queueing theory.
- Little's Law.
- Saturation detection.
- Autoscaling lag.
- Failure capacity.
- N+1 planning.
- Cost-aware capacity planning.
- Multi-region capacity reservation.

## **21.12 Toil reduction and automation**

### **What is toil?**

Toil is repetitive operational work that is manual, automatable, and does not create lasting value proportional to the effort.

Examples:

- Manually restarting services.
- Manually clearing queues.
- Repeatedly scaling clusters.
- Manually creating environments.
- Repetitive deployment work.
- Manual certificate renewal.
- Repeatedly resolving known incidents.

### **Toil reduction techniques**

- Automated deployments.
- Self-healing infrastructure.
- Automated failover.
- Infrastructure as Code.
- Runbook automation.
- Automated incident response.
- Self-service developer platforms.
- Automatic certificate rotation.
- Automated backups.
- Automated recovery validation.

### **Principal-level consideration**

Reducing toil is not merely about saving engineering time.

It increases operational consistency, reduces human error, and allows engineers to focus on architectural improvements.

## **21.13 Production readiness review**

Before deploying a service to production, evaluate whether it is operationally ready.

### **Production readiness checklist**

**Architecture**

- Clear service ownership.
- Documented dependencies.
- Failure isolation.
- Capacity assumptions.
- Defined failure modes.

**Reliability**

- SLOs.
- Error budgets.
- Timeouts.
- Retry policies.
- Circuit breakers.
- Graceful degradation.
- Failover strategy.

**Observability**

- Structured logs.
- Metrics.
- Distributed traces.
- Dashboards.
- Actionable alerts.

**Security**

- Authentication.
- Authorization.
- Secrets management.
- Encryption.
- Audit logs.
- Vulnerability scanning.

**Operations**

- Deployment process.
- Rollback strategy.
- Runbooks.
- On-call ownership.
- Incident escalation.

**Data**

- Backup strategy.
- Recovery procedure.
- Migration plan.
- Data consistency guarantees.
- Retention policies.

**Performance**

- Load testing.
- Capacity estimates.
- Latency objectives.
- Resource limits.

### **Production readiness anti-patterns**

- Service deployed without an owner.
- No dashboards.
- No alerts.
- No rollback strategy.
- No load testing.
- No database recovery plan.
- No dependency documentation.
- No incident runbook.

## **21.14 Reliability testing**

Reliability testing verifies whether the system can meet reliability requirements under normal, peak, and adverse operating conditions.

### **Types of reliability testing**

**1. Load testing**

Validates performance at expected workloads.

**2. Stress testing**

Pushes the system beyond its expected operating capacity.

**3. Soak testing**

Runs the system under sustained load to detect:

- Memory leaks.
- Resource exhaustion.
- Connection leaks.
- Gradual performance degradation.

**4. Spike testing**

Tests sudden increases and decreases in workload.

**5. Failover testing**

Verifies switching between primary and standby components.

**6. Recovery testing**

Validates that the system can recover after failures.

**7. Chaos testing**

Tests behavior under controlled failures.

**8. Disaster recovery testing**

Validates complete recovery procedures, including data restoration and infrastructure recreation.

### **Reliability test scenarios**

- Kill one application instance.
- Kill an entire Kubernetes node.
- Stop a database primary.
- Stop one Kafka broker.
- Introduce network latency.
- Make Redis unavailable.
- Exhaust connection pools.
- Simulate DNS failures.
- Trigger a traffic spike.
- Deploy a faulty release.
- Simulate a region outage.
- Restore from backup.

## **21.15 SRE maturity and operating models**

A mature SRE organization does more than monitor infrastructure.

It integrates reliability into software design, deployment, and business decisions.

### **SRE maturity levels**

| Level   | Characteristics                                                         |
| ------- | ----------------------------------------------------------------------- |
| Level 1 | Reactive incident handling                                              |
| Level 2 | Basic monitoring and alerting                                           |
| Level 3 | Defined SLOs and incident processes                                     |
| Level 4 | Automated recovery and reliability testing                              |
| Level 5 | Continuous reliability engineering and organization-wide SLO governance |

These are an illustrative maturity model, not a universal standard.

### **SRE vs DevOps**

| SRE                                                   | DevOps                                                              |
| ----------------------------------------------------- | ------------------------------------------------------------------- |
| Engineering discipline for reliability and operations | Broader culture and practices connecting development and operations |
| SLOs and error budgets                                | Collaboration and delivery automation                               |
| Reliability engineering                               | Continuous delivery and operational ownership                       |
| Incident response and toil reduction                  | Shared responsibility                                               |

### **Module 21 — Interview questions**

1. Explain SLI, SLO, and SLA.
2. How would you define an SLO for a payment service?
3. What is an error budget?
4. What happens when an error budget is exhausted?
5. Explain availability calculations.
6. What is the difference between reliability and availability?
7. Explain series and parallel reliability.
8. What is MTBF?
9. What is MTTR?
10. How would you reduce MTTD?
11. Explain RTO and RPO.
12. How would you design a 99.99% availability service?
13. What is a blameless postmortem?
14. Explain the five-whys method.
15. How would you investigate a cascading failure?
16. How do you perform capacity planning?
17. What is toil?
18. What is a production readiness review?
19. How do you prevent alert fatigue?
20. How would you introduce SRE practices into an organization with 200 engineering teams?

# **MODULE 22 — HIGH AVAILABILITY AND DISASTER RECOVERY**

## **22.1 What is High Availability (HA)?**

High Availability is the ability of a system to remain accessible and operational for a specified percentage of time, even when individual infrastructure components fail.

The primary objective is to minimize service downtime.

Example:

An e-commerce platform should continue accepting customer requests even if:

- One application server crashes.
- One Kubernetes node fails.
- One database replica becomes unavailable.
- One Availability Zone experiences an outage.

### **High Availability objectives**

- Eliminate single points of failure.
- Provide redundancy.
- Enable automatic failover.
- Minimize downtime.
- Maintain sufficient spare capacity.
- Detect failures quickly.
- Recover automatically.
- Preserve data integrity.

### **HA vs Fault Tolerance vs Disaster Recovery**

| Concept             | Main objective                         |
| ------------------- | -------------------------------------- |
| High Availability   | Minimize service downtime              |
| Fault Tolerance     | Continue functioning despite failures  |
| Resilience          | Withstand disruption and recover       |
| Disaster Recovery   | Restore service after a major disaster |
| Business Continuity | Maintain essential business operations |

### **High Availability architecture**

[API Development Series Part 13: Performance & Rate Limiting - Wasil Zafar](https://images.openai.com/static-rsc-4/dDLM6g6DeqyvR_DfZL152EaxKvGcnTHj6luMUvwjQCES-t2o39vUwh6G2AyM4cSZqpwKhwEYX0zguXnoaAq6tcRn5pD5aIL29lwtSiapY00-TdAzdadkQeHUyNIZKoJPOtpTd-oKu5XBRU9Jpbapaksu2WcTA6M6C3njshckT4c?purpose=inline)

[wasilzafar.com](https://www.wasilzafar.com/pages/series/api-development/api-dev-performance-rate-limiting.html?utm_source=chatgpt.com)

A typical HA architecture includes:

1. Redundant application instances.
2. Load balancers.
3. Multiple database replicas.
4. Multiple Availability Zones.
5. Health checks.
6. Automatic failover.
7. Monitoring and alerting.
8. Backup and recovery mechanisms.

**Important:** HA is an end-to-end property. Having three application replicas does not make a system highly available if all three depend on one database that has no failover capability.

## **22.2 Single Point of Failure (SPOF)**

A Single Point of Failure is a component whose failure can make an entire system or critical workflow unavailable.

### **Example**

```plaintext
             Load Balancer
                   |
                   v
             Application
                   |
                   v
              Database
                   |
                   v
              Disk Storage
```

Suppose the database is a single instance.

Even if the application has ten replicas, database failure can bring down the entire application.

The database is the SPOF.

### **Common SPOFs**

- Single API gateway.
- Single database.
- Single Redis instance.
- Single Kafka broker.
- Single DNS dependency.
- Single load balancer.
- Single Kubernetes control plane.
- Single network path.
- Single authentication provider.
- Single-region deployment.

### **SPOF elimination strategy**

For every component, ask:

1. What happens if it crashes?
2. What happens if its network becomes unavailable?
3. What happens if it becomes overloaded?
4. Is there an independent replacement?
5. How is failover triggered?
6. How much data can be lost?
7. How long does recovery take?

### **Dependency graph analysis**

Create a graph of service dependencies.

Identify:

- Critical dependencies.
- Shared dependencies.
- Cyclic dependencies.
- Common infrastructure.
- Centralized control planes.
- Shared failure domains.

A component used by every service deserves special reliability attention.

### **Advanced topic: Common Mode Failure**

A common mode failure occurs when multiple supposedly independent components fail because of the same underlying cause.

Example:

- Five replicas run the same faulty release.
- All five crash because of the same software bug.

Other examples:

- Identical configuration errors.
- Shared expired certificates.
- Shared IAM permissions.
- Common DNS failures.
- Shared regional dependencies.

**Principal-level lesson:** Redundancy without failure independence is often false redundancy.

## **22.3 Active-Active Architecture**

### **Definition**

In an active-active architecture, multiple instances or locations simultaneously serve production traffic.

Both are operational and capable of handling requests.

### **Basic architecture**

[Designing Multi-Region Kubernetes for Active-Active Workloads | by VCloudLabs by Vibhor Chhabra | Medium](https://images.openai.com/static-rsc-4/j4AAkhWtzKy_HPW-NZ9zojktNfqxVU2WvbnhvFzdhtMVL6PQnpCtkm235vuVtsqtfgAtJHjpnvYBIsVTtlwrridsTiPAvnxx2v0EZtr0BepxVBaGmCJESuG0q9VA6FydwSwGDOTvhUyr0RdlqJPJIdPcLSzW078DOURzDWb6szU?purpose=inline)

[vcloudlabs.medium.com](https://vcloudlabs.medium.com/designing-multi-region-kubernetes-for-active-active-workloads-3a711dee62f1?utm_source=chatgpt.com)

Example:

- Region A serves traffic.
- Region B serves traffic.
- Global load balancing distributes requests.
- Both regions have independent application infrastructure.
- Data is replicated or coordinated across regions.

### **Advantages**

- High availability.
- Better geographic distribution.
- Lower latency for global users.
- Better utilization of infrastructure.
- Reduced dependence on one location.
- Potentially faster regional recovery.

### **Challenges**

**1. Data consistency**

Both regions may receive writes to the same record.

How do you resolve conflicting updates?

**2. Split-brain**

Both regions may believe they are the authoritative writer.

**3. Duplicate processing**

The same event may be processed in multiple regions.

**4. Global coordination**

Some operations require globally coordinated state.

**5. Traffic routing**

Traffic must be distributed and rerouted intelligently.

**6. Cost**

Infrastructure runs continuously in multiple locations.

### **Active-active database strategies**

- Single-writer with multi-region readers.
- Multi-writer replication.
- Conflict-free replicated data types.
- Partition ownership.
- Region-based write ownership.
- Globally coordinated transactions.
- Quorum-based writes.

### **Example: E-commerce platform**

Suppose a customer in India uses Region A and another customer in Europe uses Region B.

Both regions serve local product browsing requests.

However, an inventory item has only one remaining unit.

Two users may attempt to purchase it simultaneously.

The architecture must prevent overselling.

Possible approaches:

- Assign inventory ownership to one authoritative region.
- Use strongly consistent transactional storage.
- Use reservation-based workflows.
- Partition inventory by ownership.
- Use a globally coordinated transaction mechanism where justified.

### **When to use active-active**

- Global low-latency requirements.
- Very high availability requirements.
- Large international customer base.
- Critical business operations.
- Workloads that can safely manage multi-region data semantics.

### **When to avoid it**

- Low availability requirements.
- Small applications.
- Strictly centralized business workflows.
- High cross-region coordination costs.
- Systems that cannot tolerate conflicting writes.
- Organizations without the operational maturity to manage it.

## **22.4 Active-Passive Architecture**

### **Definition**

In active-passive architecture, one location serves production traffic while another location remains available as a standby.

The standby takes over when the active location fails.

[Low-code Process Automation > Automation - Test and Production environments > Automation Service Overview > Reliability > Disaster Recovery](https://images.openai.com/static-rsc-4/s6Uh_Vd9ZEx31bAj17jVk9ulNeFRJFTTCQUuAPleAUKaW7LK8EhmFIq5unopnuAlpR9rDlU3zyXJUUdIB5q60d1UWXYhy6BHP7jR65XvJRYog7RQecpXyUQFuwAn7nt1x-hIitgA9-9jh1IROEDD7T2dIqkknts5kHL2sAWp6No?purpose=inline)

[help.bizagi.com](https://help.bizagi.com/platform/en/cloud_dr_as.htm?utm_source=chatgpt.com)

### **Components**

**Primary region**

- Active application servers.
- Primary database.
- Production traffic.
- Messaging infrastructure.

**Standby region**

- Replicated data.
- Standby application infrastructure.
- Recovery configuration.
- Failover procedures.

### **Advantages**

- Easier data ownership.
- Simpler write coordination.
- Lower cost than fully active-active in many designs.
- Easier operational model.
- Useful for disaster recovery.

### **Disadvantages**

- Standby resources may be underutilized.
- Failover introduces recovery delay.
- Replication lag may cause data loss.
- Failback requires careful coordination.
- Standby capacity may be insufficient.

### **Active-active vs active-passive**

| Dimension            | Active-active                             | Active-passive               |
| -------------------- | ----------------------------------------- | ---------------------------- |
| Production traffic   | Multiple locations                        | Primarily one location       |
| Failover             | Traffic shifts away from failed locations | Standby takes over           |
| Complexity           | High                                      | Generally lower              |
| Resource utilization | Both sides active                         | Standby may be underutilized |
| Data consistency     | Often more complex                        | Often simpler                |
| Cost                 | Usually higher                            | Can be lower                 |
| Recovery             | Potentially very fast                     | Depends on standby readiness |

## **22.5 Multi-Availability Zone architecture**

### **What is an Availability Zone?**

An Availability Zone (AZ) is an isolated infrastructure location within a cloud region.

A region typically contains multiple Availability Zones designed to provide fault isolation.

### **Multi-AZ architecture**

[AWS Identity and Access Management (IAM) | AWS Architecture Blog](https://images.openai.com/static-rsc-4/mXAEcEsCNP4vCuk1U03pVvZl1rIhZv3OP3U13CNA1k7TytsKdLEMEeYI6_PHsveqrRX3teN26SCUmlMlvt8jNBnVh61FANV5XE8ypFwkwopyXCn8tFp11c1QT4OADVLbAxApRpuLtrUJ2MQizMdDJDid1gDP3_q2E-97eu1i-oY?purpose=inline)

[aws.amazon.com](https://aws.amazon.com/blogs/architecture/category/security-identity-compliance/aws-identity-and-access-management-iam/?utm_source=chatgpt.com)

Example:

**AZ 1**

- Application instances.
- Database primary.
- Cache nodes.

**AZ 2**

- Application instances.
- Database standby.
- Cache replicas.

**AZ 3**

- Additional application capacity.
- Additional infrastructure redundancy.

Traffic is distributed across available zones.

### **Benefits**

- Protection from a single-zone outage.
- Better infrastructure fault isolation.
- Reduced downtime.
- High availability.
- Better placement of redundant components.

### **Multi-AZ considerations**

- Cross-AZ latency.
- Cross-AZ networking costs.
- Database replication mode.
- Quorum availability.
- Failover behavior.
- Zone capacity.
- Subnet capacity.
- Storage replication.
- Application reconnection.
- Dependency availability.

### **Kubernetes multi-AZ deployment**

A Kubernetes cluster can distribute worker nodes and application replicas across different zones.

Important Kubernetes features:

- Pod anti-affinity.
- Topology spread constraints.
- Pod disruption budgets.
- Node affinity.
- Zone-aware scheduling.
- Multiple replicas.
- Zone-aware storage.

Example conceptual topology:

```plaintext
Kubernetes Cluster
        |
   +----+----+
   |         |
   v         v
  AZ-1      AZ-2
   |         |
 App-1     App-2
 App-2     App-1
   |         |
   +----+----+
        |
   Load Balancer
```

A deployment should be configured so that losing one zone does not eliminate all replicas.

### **Important limitation**

A multi-AZ architecture protects against many zone-level failures, but not necessarily against:

- Complete regional outages.
- Global control-plane failures.
- Software defects affecting all zones.
- Shared credential compromise.
- Data corruption replicated across zones.

## **22.6 Multi-Region architecture**

### **What is multi-region architecture?**

A multi-region architecture deploys application infrastructure in multiple geographically separated cloud regions.

Example:

[Distribuer des données globalement - Azure Cosmos DB | Microsoft Learn](https://images.openai.com/static-rsc-4/yFthAgbA-EHVh5Umy_bEFLVP8k4RieDlXAfFwJKRMAtceuEfFIi-JQjUr5MCqjkydffBw7aOxC90aHHEex3rQPlE542VEfl-hugvPsXwrhMGwIa2hnmY3BKuusn7CAfxbc-ptqYMisPXvVU7jbKw1-Ect3iLV-SdGWDVd6fjO94?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/fr-fr/azure/cosmos-db/distribute-data-globally?utm_source=chatgpt.com)

Possible deployment:

- Asia region.
- Europe region.
- North America region.

Each region may contain:

- Application services.
- Databases.
- Caches.
- Message brokers.
- Load balancers.
- Monitoring agents.
- Regional gateways.

### **Why use multi-region?**

- Protect against regional outages.
- Reduce geographic latency.
- Meet data residency requirements.
- Improve global service availability.
- Support disaster recovery.
- Improve regional capacity.

### **Multi-region deployment models**

1. Active-active.
2. Active-passive.
3. Pilot light.
4. Warm standby.
5. Backup and restore.

We will cover the last three in the disaster recovery section.

### **Important architecture decisions**

**Data replication**

- Synchronous or asynchronous?
- Single writer or multiple writers?
- How are conflicts resolved?
- How is replication lag measured?

**Traffic management**

- Geo-routing?
- Latency-based routing?
- Health-based routing?
- Weighted routing?

**Service dependencies**

- Can each region operate independently?
- Does Region A depend on Region B?
- Is there a centralized global database?

**Recovery**

- How is a region declared unavailable?
- Who authorizes failover?
- How are writes redirected?
- How is the original region recovered?

### **Avoid cross-region dependencies**

A common mistake is deploying services in two regions but making both dependent on one centralized database or one region-specific control service.

This weakens the architecture's regional independence.

AWS explicitly recommends avoiding unnecessary dependencies between regions because they increase failure coupling. See [AWS multi-location reliability guidance](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_fault_isolation_multiaz_region_system.html?utm_source=chatgpt.com).

## **22.7 Global traffic routing**

In multi-region architectures, incoming traffic must be routed to healthy regions.

### **Routing strategies**

**1. Geographic routing**

Route users according to geographical location.

Example:

- India → Asia region.
- Germany → Europe region.
- United States → North America region.

**2. Latency-based routing**

Route users to a region expected to provide lower network latency.

**3. Weighted routing**

Distribute traffic according to configured weights.

Example:

- Region A: 70%.
- Region B: 30%.

**4. Failover routing**

Send traffic to a primary region while healthy and switch to a secondary region when the primary becomes unhealthy.

**5. Anycast routing**

Advertise the same IP address from multiple network locations, allowing routing infrastructure to direct traffic toward an appropriate location.

### **Global traffic management components**

- DNS.
- Global load balancer.
- CDN.
- Anycast networking.
- Health checks.
- Regional load balancers.
- Traffic policies.
- Failover controller.

### **Important problem: DNS caching**

DNS changes are not necessarily observed immediately by all clients.

Factors include:

- TTL.
- Recursive resolver caching.
- Client-side caching.
- Connection reuse.
- Stale DNS records.

Therefore, DNS-based failover should not be assumed to provide instantaneous recovery.

### **Global traffic routing interview scenario**

Region A fails.

How do you redirect users to Region B?

A robust answer should cover:

1. Health detection.
2. Failure confirmation.
3. Traffic policy update.
4. DNS or load-balancer routing.
5. Connection draining.
6. Database write authority.
7. Capacity availability.
8. Monitoring after failover.
9. Recovery of Region A.
10. Failback strategy.

## **22.8 Database failover**

Database failure is one of the most important HA scenarios.

### **Primary-replica architecture**

[Designing a High Availability PostgreSQL Architecture for Production | by Duygu Eroglu | Mar, 2026 | Medium](https://images.openai.com/static-rsc-4/3lJSlcHPwETXsOgAQjMn7TPqts0WMQcSK3UVNngR7WYXBDUxOos4XUcEp_70BfKl87W4FGaJAoloQt5pudspJnGyU4mKxWfthqc3iBll813mQvH-M8nu46JrV8b_zIJ1j35GIkPZNhqhWnPv9SuS56g-tixe5qjsQg0aHi7zfwY?purpose=inline)

[medium.com](https://medium.com/%40duyguerogluu/designing-a-high-availability-postgresql-architecture-for-production-fd8c3d421c16?utm_source=chatgpt.com)

- Primary accepts writes.
- Replicas receive replicated changes.
- Reads may be served by replicas.
- A healthy replica can be promoted when the primary fails.

### **Automatic database failover**

Typical sequence:

1. Detect primary failure.
2. Verify failure.
3. Select an eligible replica.
4. Promote replica.
5. Update the database endpoint or routing.
6. Reconnect application clients.
7. Resume writes.
8. Monitor replication and consistency.
9. Rebuild or reconfigure the former primary.

### **Challenges**

**Replication lag**

The promoted replica may not contain the latest acknowledged writes if replication is asynchronous.

**Split-brain**

The old primary may still accept writes if fencing is inadequate.

**Connection management**

Applications may continue using stale connections.

**Transaction interruption**

In-flight transactions may be rolled back or have uncertain outcomes.

**Recovery time**

Promotion and client reconnection take time.

### **Database failover strategies**

- Managed database failover.
- Leader election.
- Synchronous replication.
- Quorum-based promotion.
- Automated fencing.
- DNS or proxy-based endpoint switching.
- Connection pool refresh.

### **Important interview question**

What happens if a payment database primary fails immediately after acknowledging a transaction but before replicating that transaction to the standby?

Answer:

With asynchronous replication, the promoted replica may not contain the transaction. This can cause data loss or an inconsistent business state.

Solutions depend on the durability requirements:

- Synchronous replication.
- Durable commit acknowledgments.
- Transaction logs.
- Quorum-based acknowledgment.
- Recovery reconciliation.
- Idempotent business workflows.

## **22.9 Replication strategies**

### **Synchronous replication**

The write is acknowledged only after the required replicas confirm the write.

Benefits:

- Stronger durability.
- Lower risk of losing acknowledged writes.

Costs:

- Higher latency.
- Availability dependence on required replicas.
- Cross-region network sensitivity.

### **Asynchronous replication**

The primary acknowledges writes without waiting for all replicas.

Benefits:

- Lower latency.
- Better write availability under certain network conditions.

Costs:

- Replication lag.
- Potential loss of recent writes.
- More complex failover reconciliation.

### **Semi-synchronous replication**

Waits for a configured acknowledgment condition, often from at least one replica, without requiring every replica to acknowledge before the write proceeds.

Exact durability guarantees depend on the database implementation.

### **Replication comparison**

| Property                          | Synchronous                         | Asynchronous    |
| --------------------------------- | ----------------------------------- | --------------- |
| Write latency                     | Generally higher                    | Generally lower |
| Replication lag at acknowledgment | Stronger synchronization guarantee  | May be nonzero  |
| Risk of recent write loss         | Lower, depending on commit protocol | Higher          |
| Network dependency                | Stronger                            | Weaker          |
| Cross-region suitability          | Depends on latency requirements     | Commonly used   |

### **Advanced topics**

- Quorum replication.
- Multi-leader replication.
- Leaderless replication.
- Read-after-write consistency.
- Replication lag monitoring.
- Conflict resolution.
- Replication topology.
- Replica promotion.
- Replication loop prevention.
- Replication recovery.
- Data divergence detection.

## **22.10 Disaster Recovery (DR)**

Critical for Principal Engineer interviews

### **What is Disaster Recovery?**

Disaster Recovery is the set of processes, technologies, and procedures used to restore systems and data after a major disruptive event.

Examples:

- Complete region outage.
- Data center destruction.
- Database corruption.
- Accidental data deletion.
- Ransomware attack.
- Major infrastructure misconfiguration.
- Critical cloud service failure.

### **High Availability vs Disaster Recovery**

High availability generally focuses on keeping services operating during component failures.

Disaster recovery focuses on restoring operations after a larger disruptive event.

A system may have multi-AZ HA but no regional disaster recovery strategy.

### **DR architecture**

A disaster recovery architecture generally includes:

- Primary infrastructure.
- Secondary infrastructure.
- Data replication or backups.
- Recovery automation.
- Failover mechanisms.
- Traffic routing.
- Recovery runbooks.
- Data validation.
- Recovery testing.

### **Four major DR strategies**

[Cost-Effective Multi-Region DR Architectures | Hokstad Consulting](https://images.openai.com/static-rsc-4/Araln2tzxMcDZNsUAuzVhmN6R9QdOSTrYJ9Ex-eXQf7WfJ1xjNtBlhE6xh_1LTJcmwUo_kX_erX75lmA5YloDB0ukX1IC17rmz8aua88FNMnc0_Qfd8cnwe-RBYMnkK0gDZUHV0alfONGLwmFZm13vEmPjrrXytkxB0eaSkZvpI?purpose=inline)

[hokstadconsulting.com](https://www.hokstadconsulting.com/blog/cost-effective-multi-region-dr-architectures?utm_source=chatgpt.com)

**1. Backup and Restore**

- Infrastructure is created or restored after disaster.
- Data is restored from backups.
- Lowest infrastructure cost.
- Usually longest recovery time.

**2. Pilot Light**

- Critical infrastructure remains provisioned.
- Data is continuously or periodically replicated.
- Additional compute resources are started during disaster.
- Faster recovery than backup and restore.

**3. Warm Standby**

- A functional but reduced-capacity environment runs in the recovery region.
- During disaster, it is scaled up.
- Faster recovery than pilot light.

**4. Multi-site Active-Active**

- Multiple regions actively serve production traffic.
- Traffic can be shifted away from a failed region.
- Potentially lowest recovery time.
- Highest operational complexity and cost.

### **Comparison**

| Strategy           | Cost        | Recovery speed      | Typical use               |
| ------------------ | ----------- | ------------------- | ------------------------- |
| Backup and restore | Lowest      | Slowest             | Noncritical workloads     |
| Pilot light        | Low–medium  | Faster              | Important systems         |
| Warm standby       | Medium–high | Fast                | Business-critical systems |
| Active-active      | Highest     | Potentially fastest | Critical global systems   |

These are relative comparisons, not guaranteed recovery times. Actual RTO and RPO must be measured through testing.

For implementation guidance, see [AWS disaster recovery strategies](https://docs.aws.amazon.com/wellarchitected/2025-02-25/framework/rel_planning_for_recovery_disaster_recovery.html?utm_source=chatgpt.com).

## **22.11 Backup and restore**

### **What is a backup?**

A backup is a protected copy of data that can be used to restore the system after data loss or corruption.

### **Types of backups**

**1. Full backup**

Copies the entire dataset.

**2. Incremental backup**

Copies changes since the last backup.

**3. Differential backup**

Copies changes since the last full backup.

**4. Snapshot**

Captures a point-in-time representation of data or storage state.

**5. Transaction log backup**

Preserves database transaction log information for recovery.

### **Backup strategy**

Example:

- Full backup: Weekly.
- Incremental backup: Daily.
- Transaction logs: Every few minutes.
- Cross-region backup: Continuous or scheduled.
- Retention: According to business and regulatory requirements.

This is only an illustrative schedule; actual backup frequency must follow the RPO.

### **Backup best practices**

- Automate backups.
- Encrypt backups.
- Store backups separately from production.
- Use cross-region copies where required.
- Protect backup credentials.
- Use immutable backups where appropriate.
- Apply retention policies.
- Test restores.
- Monitor backup failures.
- Validate restored data.
- Document recovery procedures.

### **Important distinction**

A successful backup does not prove that recovery is possible.

Only a successful restore test provides evidence that the backup is usable.

### **Backup vs replication**

| Backup                                  | Replication                                  |
| --------------------------------------- | -------------------------------------------- |
| Historical recovery copy                | Continuously or periodically maintained copy |
| Helps recover deleted or corrupted data | Helps maintain availability                  |
| May have recovery delay                 | Often supports faster failover               |
| Can preserve earlier clean states       | Can replicate corruption and deletion        |

**Principal-level insight:** Replication is not a substitute for backup. A corrupted record can be replicated to every replica.

## **22.12 Point-in-Time Recovery (PITR)**

### **What is PITR?**

Point-in-Time Recovery allows a database to be restored to a specific historical moment within its supported recovery window.

Example:

- 10:00 AM: Database is healthy.
- 10:15 AM: Accidental data deletion occurs.
- 10:30 AM: Incident is detected.

You may restore a recovery copy to a point shortly before the deletion, depending on backup and log availability.

### **How PITR works**

Typically:

1. Take a base backup or snapshot.
2. Preserve transaction logs or equivalent change history.
3. Restore the base backup.
4. Replay changes up to the desired point.
5. Validate data.
6. Promote or reconnect the restored database.

### **PITR requirements**

- Base backup.
- Transaction logs.
- Log retention.
- Recovery tooling.
- Consistent backup metadata.
- Restore validation.

### **Important challenges**

- Long recovery duration.
- Large database sizes.
- Missing transaction logs.
- Corrupted backups.
- Incorrect recovery timestamp.
- Cross-region log availability.
- Consistency across multiple databases.

### **Distributed system PITR**

Restoring only one microservice database can cause inconsistency with other service databases.

Example:

- Order database restored to 10:00 AM.
- Payment database remains at 10:30 AM.

The payment may exist without its corresponding order state.

Solutions can include:

- Coordinated recovery points.
- Event replay.
- Business reconciliation.
- Saga recovery.
- Cross-service consistency validation.
- Idempotent reprocessing.

## **22.13 Split-brain prevention**

### **What is split-brain?**

Split-brain occurs when multiple nodes or regions independently believe they are the authoritative leader or writer.

This can cause conflicting writes and data corruption.

### **Example**

```plaintext
              Network Partition
                     |
            +--------+--------+
            |                 |
            v                 v
        Region A           Region B
        Primary            Primary
            |                 |
         Write X            Write Y
            |                 |
            +--------+--------+
                     |
              Conflicting data
```

### **Why does split-brain happen?**

- Network partition.
- Incorrect leader election.
- Failure detection errors.
- Inadequate fencing.
- Incorrect failover automation.
- Independent recovery controllers.

### **Prevention mechanisms**

**1. Quorum**

Require a majority of voting members for leadership decisions.

**2. Fencing tokens**

Issue monotonically increasing tokens to leaders.

A resource rejects operations from stale leaders.

**3. Leases**

Allow leadership only while a valid lease is held.

**4. Consensus**

Use a consensus protocol to coordinate leadership.

**5. Single-writer ownership**

Ensure only one region or component can perform authoritative writes.

**6. Network and access fencing**

Revoke the former primary's ability to accept writes before promoting a replacement.

### **Important distinction: Quorum**

For a cluster of N voting members, a simple majority quorum is:

\\[ Quorum=\left\lfloor\frac{N}{2}\right\rfloor+1 \\]

Examples:

| Nodes | Majority quorum |
| ----- | --------------- |
| 3     | 2               |
| 5     | 3               |
| 7     | 4               |

A majority quorum helps prevent two independent majorities from making conflicting decisions, assuming the consensus protocol is implemented correctly.

## **22.14 Disaster Recovery testing**

A DR plan that has never been tested is an unverified assumption.

### **Types of DR tests**

**1. Tabletop exercise**

Walk through a disaster scenario without actually failing infrastructure.

**2. Backup restoration test**

Restore backups and validate the data.

**3. Component recovery test**

Fail over a database or service.

**4. Regional failover test**

Move traffic to a recovery region.

**5. Full disaster simulation**

Simulate the complete loss of a production region in a controlled environment.

**6. Failback test**

Restore the original environment and safely return operations.

### **DR test checklist**

- Can we detect the disaster?
- Can we declare the disaster?
- Is the recovery region accessible?
- Are backups available?
- Is data sufficiently current?
- Can infrastructure be provisioned?
- Can application services start?
- Can traffic be redirected?
- Are credentials available?
- Are external dependencies accessible?
- Can transactions resume safely?
- Can the system meet its RTO?
- Can the system meet its RPO?
- Is data integrity verified?

### **DR test success criteria**

A successful test should demonstrate:

1. Actual recovery time.
2. Actual data loss.
3. Application functionality.
4. Data consistency.
5. Business workflow correctness.
6. Recovery team readiness.
7. Documentation accuracy.

## **22.15 Multi-region consistency trade-offs**

This is one of the most challenging Principal Engineer topics.

Suppose two regions accept writes simultaneously.

How do you ensure that all users eventually observe a valid state?

### **Problem 1: Replication lag**

A write in Region A may take time to reach Region B.

Users in Region B may temporarily see old data.

### **Problem 2: Concurrent writes**

Two regions may update the same record simultaneously.

### **Problem 3: Conflict resolution**

Which update should win?

Possible strategies:

- Last-write-wins.
- Version vectors.
- Application-level conflict resolution.
- CRDTs.
- Single-writer ownership.
- Consensus-based coordination.

### **Problem 4: Network partitions**

Regions may become temporarily disconnected.

The system must decide whether to:

- Continue accepting writes locally.
- Reject some writes.
- Queue writes.
- Restrict certain business operations.

### **Example: Inventory**

Suppose available stock is one unit.

Region A and Region B both receive a purchase request.

If both regions independently accept the purchase, inventory becomes negative or oversold.

Possible solutions:

- Route inventory writes to an authoritative region.
- Partition inventory ownership.
- Use strong transactional coordination.
- Implement reservations.
- Use a business workflow that guarantees allocation.

### **CAP theorem connection**

During a network partition, a distributed system cannot simultaneously guarantee both linearizable consistency and availability for all operations under the standard CAP model.

The correct architecture depends on the operation's correctness requirements.

For example:

- Product recommendations may tolerate stale data.
- Shopping cart updates may tolerate eventual consistency.
- Bank ledger writes usually require much stronger consistency.

### **Principal-level interview expectation**

You should be able to explain why different data domains may need different consistency models rather than forcing the entire application to use one global consistency strategy.

## **22.16 Availability vs cost trade-offs**

High availability is not free.

Every additional layer of redundancy introduces infrastructure and operational costs.

### **Cost dimensions**

- Additional compute instances.
- Additional databases.
- Cross-region replication.
- Network transfer.
- Storage duplication.
- Load balancing.
- Monitoring.
- Backup storage.
- Operational staffing.
- Testing infrastructure.
- Engineering complexity.

### **Example**

A single-region application may cost $10,000 per month.

A multi-region active-active architecture may cost significantly more because it needs additional compute, storage, networking, replication, and operational capacity.

But whether that investment is justified depends on the financial impact of downtime.

### **Business impact analysis**

Before selecting an HA/DR architecture, calculate:

- Revenue loss per minute.
- Number of affected customers.
- Regulatory impact.
- Data loss tolerance.
- Customer trust impact.
- Recovery cost.
- Infrastructure cost.
- Operational complexity.

### **Architecture selection principle**

Do not automatically choose the most complex architecture.

Choose the least complex architecture that satisfies the business's availability, durability, latency, and recovery objectives.

AWS makes a similar distinction: multi-AZ is sufficient for many workloads, while multi-region is justified by stronger availability or disaster-recovery requirements. See [AWS multi-location architecture](https://docs.aws.amazon.com/wellarchitected/2025-02-25/framework/rel_fault_isolation_multiaz_region_system.html?utm_source=chatgpt.com) and [AWS multi-region decision guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/multi-region-architecture.html?utm_source=chatgpt.com).

# **PART 11 — PRINCIPAL ENGINEER CASE STUDIES**

Now apply all three modules to practical situations.

## **Case Study 1: Payment Service Failure**

**Scenario:** Payment Service becomes unavailable for 10 minutes during peak traffic.

Questions to answer:

- How does Order Service behave?
- What happens to pending orders?
- Are requests retried?
- How do you prevent duplicate payments?
- Does the circuit breaker open?
- What happens to payment events?
- Are failed operations reconciled?
- What does the customer see?

Recommended architecture:

- Bounded request timeouts.
- Circuit breaker.
- Bulkhead.
- Idempotency keys.
- Durable payment state.
- Transactional Outbox.
- Retry with exponential backoff.
- Reconciliation process.
- SLO-based alerting.

## **Case Study 2: Database Primary Failure**

**Scenario:** The primary database crashes while processing transactions.

Questions:

- How do you detect the failure?
- How do you select a replica?
- What happens to in-flight transactions?
- Can acknowledged writes be lost?
- How do you prevent split-brain?
- How do application instances reconnect?
- How do you validate recovered data?

Recommended architecture:

- Replication.
- Health monitoring.
- Automated or controlled failover.
- Fencing.
- Durable transaction logs.
- Connection pool refresh.
- Idempotent request handling.
- Data integrity validation.

## **Case Study 3: Complete Availability Zone Failure**

**Scenario:** One Availability Zone becomes unavailable.

Questions:

- Can the remaining zones handle full production traffic?
- Are all replicas distributed correctly?
- Is the database available?
- Can load balancers detect the failure?
- Are there cross-zone dependencies?
- Can autoscaling provision capacity?

Recommended architecture:

- Multi-AZ deployment.
- Zone-aware scheduling.
- Sufficient spare capacity.
- Replicated storage.
- Health-based routing.
- Pod anti-affinity.
- Automated recovery.
- Failure simulation.

## **Case Study 4: Complete Region Failure**

**Scenario:** A production cloud region becomes unavailable.

Questions:

- How do you detect the outage?
- Is the secondary region ready?
- Is the database replicated?
- What is the actual RPO?
- How do you redirect traffic?
- How do you prevent split-brain?
- Can the secondary region handle 100% traffic?
- How do you recover the original region?

Recommended architecture:

- Multi-region deployment.
- Defined recovery objectives.
- Replication or backups.
- Independent regional infrastructure.
- Global traffic management.
- Controlled failover.
- Data reconciliation.
- Disaster recovery runbooks.

## **Case Study 5: Sudden 100x Traffic Spike**

**Scenario:** A marketing campaign increases traffic from 10,000 to 1 million requests per second.

Questions:

- Can autoscaling react quickly enough?
- What happens to databases?
- What happens to Kafka consumers?
- Are queues bounded?
- Can caches handle the load?
- Which requests should be rejected?
- Can critical operations be prioritized?

Recommended architecture:

- CDN caching.
- Autoscaling.
- Rate limiting.
- Adaptive concurrency.
- Load shedding.
- Queue limits.
- Backpressure.
- Database protection.
- Capacity reservations.
- Graceful degradation.

# **PART 12 — PRACTICAL IMPLEMENTATION LAB**

You should implement these patterns rather than only reading about them.

| Lab | What to implement        | Suggested tools                |
| --- | ------------------------ | ------------------------------ |
| 1   | Timeout management       | Java / Go                      |
| 2   | Retry and backoff        | Resilience4j                   |
| 3   | Circuit breaker          | Resilience4j                   |
| 4   | Bulkhead                 | Resilience4j                   |
| 5   | Rate limiter             | Redis                          |
| 6   | Distributed rate limiter | Redis + Lua                    |
| 7   | Health checks            | Spring Boot Actuator           |
| 8   | Graceful degradation     | Spring Boot                    |
| 9   | Load shedding            | Envoy / application middleware |
| 10  | Adaptive concurrency     | Envoy / custom controller      |
| 11  | Chaos experiments        | Chaos Mesh                     |
| 12  | Multi-AZ deployment      | Kubernetes                     |
| 13  | Database failover        | PostgreSQL replication         |
| 14  | Backup and PITR          | PostgreSQL                     |
| 15  | Multi-region failover    | AWS / GCP                      |
| 16  | SLO monitoring           | Prometheus + Grafana           |
| 17  | Error budget monitoring  | Prometheus                     |
| 18  | Incident simulation      | Kubernetes + observability     |

### **Recommended end-to-end implementation**

Build an e-commerce platform with:

```plaintext
                 Global Load Balancer
                         |
                +--------+--------+
                |                 |
                v                 v
             Region A          Region B
                |                 |
          API Gateway       API Gateway
                |                 |
        +-------+-------+ +-------+-------+
        |       |       | |       |       |
       Order  Payment Inventory Order  Payment
        |       |       | |       |       |
        +-------+-------+ +-------+-------+
                |                 |
             Databases        Replicas
                |                 |
                +--------+--------+
                         |
                  Monitoring / SRE
```

Implement and test:

- Circuit breaker.
- Retry.
- Timeout.
- Bulkhead.
- Rate limiting.
- Load shedding.
- Idempotency.
- Health checks.
- Multi-AZ deployment.
- Database failover.
- Multi-region recovery.
- SLO dashboards.
- Error budget tracking.
- Chaos experiments.

Do not claim this architecture is production-ready merely because it runs in Kubernetes. Verify the failure and recovery behavior experimentally.

# **PART 13 — ADVANCED PRINCIPAL ENGINEER INTERVIEW QUESTIONS**

These are deeper than definition-based questions. Practice answering them with architecture diagrams, failure scenarios, quantitative reasoning, and explicit trade-offs.

## **A. Fault tolerance and resilience**

1. Design a system that can tolerate the failure of any individual microservice.
2. How would you prevent cascading failures across 500 microservices?
3. How would you design a retry strategy for a globally distributed application?
4. How do you prevent retry amplification?
5. How would you implement circuit breakers across thousands of services?
6. How do you choose circuit breaker thresholds?
7. How would you implement adaptive concurrency?
8. How would you prevent one tenant from affecting all other tenants?
9. How would you handle a dependency that is intermittently available?
10. How would you design graceful degradation for a payment platform?
11. How do you handle a dependency that is slow but not failing?
12. How do you decide between fallback, retry, and rejection?
13. How do you prevent synchronized recovery traffic?
14. How do you handle a downstream service that returns success but performs an incorrect operation?
15. How do you make an application resilient to DNS failures?

## **B. Reliability and SRE**

1. How would you define SLOs for a complex microservices platform?
2. Should every microservice have its own SLO?
3. How would you calculate an end-to-end SLO?
4. How do you allocate an error budget across dependent services?
5. How do you handle a service that repeatedly exhausts its error budget?
6. How do you design an organization-wide incident management process?
7. How would you reduce MTTR across hundreds of teams?
8. How would you prevent alert fatigue?
9. How do you prioritize reliability work against feature delivery?
10. How do you prove that a reliability improvement worked?
11. How would you build a reliability scorecard?
12. How would you create a production readiness standard?
13. How would you introduce SRE practices across an organization?
14. How would you calculate the cost of downtime?
15. How would you determine whether a 99.999% SLO is economically justified?

## **C. High availability and disaster recovery**

1. Design a 99.99% available architecture.
2. Design a globally available payment system.
3. Active-active vs active-passive: how would you choose?
4. When is multi-AZ sufficient?
5. When is multi-region necessary?
6. How do you prevent split-brain?
7. How do you implement automatic regional failover?
8. How do you handle data loss during failover?
9. How do you recover from a region outage?
10. How do you design a zero-data-loss recovery strategy for committed ledger transactions?
11. How do you test disaster recovery without disrupting production?
12. How do you safely perform failback?
13. How do you recover from corrupted data that has already been replicated?
14. How do you handle a regional outage when both regions have accepted writes?
15. How do you maintain service availability when a global authentication provider fails?

## **D. Business and organizational architecture**

1. How do you define reliability standards for 500 engineering teams?
2. How would you introduce a common resilience library across an organization?
3. How do you enforce reliability without creating excessive governance?
4. How would you establish an organization-wide DR strategy?
5. How do you prioritize reliability investments?
6. How would you reduce infrastructure cost while improving availability?
7. How would you establish ownership for shared infrastructure?
8. How do you measure the reliability maturity of an engineering organization?
9. How do you convince leadership to fund disaster recovery infrastructure?
10. How do you balance technical correctness with business continuity?

# **PART 14 — STAGE 5 REVISION SHEET**

Use this as a last-minute revision reference.

| Topic                | Must remember                                    |
| -------------------- | ------------------------------------------------ |
| Fault tolerance      | Continue operating despite component failure     |
| Partial failure      | Some components fail while others work           |
| Cascading failure    | Failure spreads through dependencies             |
| Timeout              | Bound waiting time                               |
| Retry                | Repeat transiently failed operations             |
| Exponential backoff  | Increase retry delays                            |
| Jitter               | Randomize retry delays                           |
| Circuit breaker      | Stop calls to unhealthy dependencies             |
| Bulkhead             | Isolate resource pools                           |
| Fallback             | Provide alternative behavior                     |
| Graceful degradation | Preserve critical features                       |
| Rate limiting        | Control request frequency                        |
| Throttling           | Control processing rate                          |
| Load shedding        | Reject excess work                               |
| Adaptive concurrency | Dynamically control in-flight requests           |
| Hedged request       | Send a duplicate request to reduce tail latency  |
| Liveness             | Determines whether a container needs restarting  |
| Readiness            | Determines whether it should receive traffic     |
| Failover             | Switch to a replacement                          |
| Failback             | Return to preferred infrastructure               |
| Chaos engineering    | Controlled resilience experiments                |
| SLI                  | Measured reliability indicator                   |
| SLO                  | Target for an SLI                                |
| SLA                  | Formal service commitment                        |
| Error budget         | Allowed unreliability                            |
| MTBF                 | Average operating time between failures          |
| MTTR                 | Average repair/recovery time                     |
| MTTD                 | Average detection time                           |
| MTTA                 | Average acknowledgment time                      |
| RTO                  | Maximum acceptable recovery time                 |
| RPO                  | Maximum acceptable data-loss window              |
| Active-active        | Multiple locations actively serve traffic        |
| Active-passive       | One location serves; another is standby          |
| Multi-AZ             | Fault isolation across availability zones        |
| Multi-region         | Geographic redundancy                            |
| Split-brain          | Multiple components act as authoritative leaders |
| PITR                 | Restore database to a historical point           |
| DR                   | Restore systems after major disruption           |

# **PART 15 — RECOMMENDED REFERENCE MATERIAL**

These resources are worth studying alongside the notes.

[Betsy Beyer · Site Reliability Engineering: How Google Runs Production Systems (Taschenbuch) \[2 Revised edition\] (2026)](https://images.openai.com/static-rsc-4/KK5FaPr7Avb9sbZkDHSh9L6_MCUb3AEjooITC1kENxHeNVVKkrDklODUaiqo-2SYYUNFy5WXseNQbo9hWK2mdDd-XhVlp-O9KF7TLBqF6nh5f5qOEYeOMhIcotLgvoAANnapTYxp__mUP6MNP_c1lj86PV8MHkZI5noL8xHsmfY?purpose=inline)

**1. Site Reliability Engineering**

Study monitoring, alerting, SLOs, error budgets, incident management, and production operations.

[Google SRE resources](https://sre.google/?utm_source=chatgpt.com)

[The Site Reliability Workbook eBook by Betsy Beyer - EPUB | Rakuten Kobo 9781492029458](https://images.openai.com/static-rsc-4/p3e3AQNdEgLdI_veeKrhZaK5fskN7FREp5Cy_pCj_nDsmNNzaMpRXHRXFpwXhUto88UP8-UPKXXyYC4z-0KK4WA3rjLF8XWBKIHvflINnXARU0I0CSlUgZZAilqQU3SPubMe0QzSgxNPLOwDjn1NfzKsSNjTWZCpWKU9n8X7yd4?purpose=inline)

**2. The Site Reliability Workbook**

Practical implementation of SRE principles.

[Book: Release it! (second edition) | BitBox](https://images.openai.com/static-rsc-4/kL3aIw-kxy8o_9Ln6x7Bb86j2Lktsc3EhnJeeieFAu1Q5xUEIABd6Ts9-InAHvRLGjw-geipG_TV1fPf35s06YrW3hfpDti-mIIZu_p1F7C1r4OwmOgN4uEvLZSJufYg5mwnLU8OfEi5dvQFyo7ysD07X4gzL2oKV0Oz0Flj4VA?purpose=inline)

**3. Release It!**

Circuit breakers, stability patterns, and production failure modes.

[Introduction to the AWS Well-Architected Framework | AWS](https://images.openai.com/static-rsc-4/Dmbr5uqusMADBCRlgk4_86ADnqc5CG_vM62fSbVZmKSxazkqYLNX_Z0yzMwQIdzK9KOxyU-mGKOhHPF1vJA16B0JF0whizotBu8hkYHCMtp0fWAiC9xh35j6m4Xwxcz7iYhar-7pv1De8KqMthuV7im-QUKtMWSjN9SLBs_NjRM?purpose=inline)

**4. AWS Well-Architected Framework — Reliability Pillar**

[Read the reliability pillar](https://docs.aws.amazon.com/wellarchitected/latest/framework/reliability.html?WT.mc_id=ravikirans\&utm_source=chatgpt.com)

[Architecting disaster recovery for cloud infrastructure outages  |  Cloud Architecture Center  |  Google Cloud Documentation](https://images.openai.com/static-rsc-4/WgE9KEXoHYYAH9Yq4ZwIYqQAKjIZRHKGCJ8HkoRfJTfBKBgPUreEc6ERWeOi55A2dTyfU3dHMeroQH1lNrTWPx19PrEEhMwc2limusVc-kURmmRj6nW5DR24PvkCE7FMW2ptFCjMAAX7Uih8pgLi-sKLimZxD90DG6I7yowVnks?purpose=inline)

**5. Google Cloud Disaster Recovery**

[Disaster recovery architecture guide](https://docs.cloud.google.com/architecture/disaster-recovery?utm_source=chatgpt.com)

# **PART 16 — FINAL STAGE 5 MASTERY CHECKLIST**

Use this as your completion criteria. Do not mark a topic complete simply because you have read it.

**Stage 5 mastery**

# **0%**

0 / 39 competencies demonstrated

**Module 20 — Fault Tolerance**

Explain partial and cascading failures

Implement timeout and deadline propagation

Implement retry with exponential backoff and jitter

Implement circuit breakers

Implement bulkheads

Implement graceful degradation

Implement rate limiting

Implement load shedding

Explain adaptive concurrency

Implement hedged requests safely

Configure Kubernetes health probes

Design failover and failback

Run chaos experiments

**Module 21 — Reliability and SRE**

Calculate availability and reliability

Explain series and parallel reliability

Define SLIs, SLOs and SLAs

Calculate error budgets and burn rates

Understand MTBF, MTTR, MTTD and MTTA

Define RTO and RPO

Lead an incident response

Perform root cause analysis

Write a blameless postmortem

Perform capacity planning

Reduce operational toil

Conduct production readiness reviews

**Module 22 — High Availability and DR**

Identify single points of failure

Design active-active architecture

Design active-passive architecture

Design multi-AZ architecture

Design multi-region architecture

Implement health-based global traffic routing

Design database failover

Compare synchronous and asynchronous replication

Implement backup and restoration

Implement point-in-time recovery

Prevent split-brain

Conduct disaster recovery exercises

Explain multi-region consistency trade-offs

Evaluate availability versus cost

Reset checklist

## **What you should be able to do before moving to Stage 6**

You should be capable of designing an e-commerce platform that:

1. Continues serving critical requests when individual services fail.
2. Prevents cascading failures.
3. Uses retries, timeouts, circuit breakers, and bulkheads correctly.
4. Maintains business correctness during duplicate requests.
5. Meets explicitly defined availability and latency SLOs.
6. Measures and manages its error budget.
7. Recovers from database and infrastructure failures.
8. Survives an Availability Zone outage.
9. Has a tested disaster recovery strategy.
10. Can explain its recovery time, data-loss tolerance, and infrastructure cost.

**The Principal Engineer standard:** You should not just know which resilience pattern to use. You should be able to explain when it is inappropriate, what failure it introduces, how it interacts with other patterns, and how you would prove that the complete system behaves correctly.

That is the level of understanding to target before moving to Stage 6 — Cloud-Native Engineering and Infrastructure.