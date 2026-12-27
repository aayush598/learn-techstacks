# **CIRCUIT BREAKER STATES — COMPLETE MASTER NOTES**

Circuit breakers use states to control whether requests are allowed to reach a dependency. The state determines how the breaker reacts to incoming calls, how it evaluates dependency health, and when it permits normal traffic again.

The three core states are:

1. **CLOSED** — requests are allowed; failures are monitored.
2. **OPEN** — requests are rejected immediately; the dependency is temporarily protected.
3. **HALF_OPEN** — a limited number of test requests are allowed to determine whether the dependency has recovered.

Some implementations, including Resilience4j, also expose special states such as `METRICS_ONLY`, `DISABLED`, `FORCED_OPEN`, and `UNKNOWN`.

## **1. State overview**

**CLOSED**

Normal operation

Requests reach the downstream service. The breaker records outcomes and evaluates failure and slow-call thresholds.

Failure or slow-call threshold exceeded

**OPEN**

Traffic blocked

Requests fail fast without invoking the downstream service. The breaker waits for its configured open duration.

Open duration expires

**HALF_OPEN**

Recovery testing

A limited number of calls are permitted. Their outcomes determine whether the breaker closes or opens again.

Successful probes → CLOSED

Failed probes → OPEN

## **2. CLOSED state**

Normal operation

### **What happens?**

In the CLOSED state:

- Incoming requests are permitted.
- The downstream service is invoked normally.
- The circuit breaker records successful and failed calls.
- Slow calls may also be recorded.
- The breaker continuously evaluates its configured thresholds.

The name CLOSED means the circuit is closed, allowing traffic to flow.

### **Example**

Suppose an e-commerce application calls a payment service.

```plaintext
Order Service
     |
     v
Circuit Breaker (CLOSED)
     |
     v
Payment Service
```

Assume the breaker has these illustrative settings:

| Configuration            | Value     |
| ------------------------ | --------- |
| Failure rate threshold   | 50%       |
| Minimum number of calls  | 10        |
| Sliding window size      | 10 calls  |
| Slow-call threshold      | 2 seconds |
| Slow-call rate threshold | 50%       |

Suppose the last 10 calls produce:

| Outcome          | Count |
| ---------------- | ----- |
| Successful calls | 6     |
| Failed calls     | 4     |
| Total calls      | 10    |

Failure rate:

\\[ \text{Failure Rate} = \frac{4}{10}\times100 = 40\\% \\]

Since 40% is below the configured 50% threshold, the breaker remains CLOSED.

Now suppose the next evaluation window contains:

| Outcome          | Count |
| ---------------- | ----- |
| Successful calls | 4     |
| Failed calls     | 6     |
| Total calls      | 10    |

\\[ \text{Failure Rate} = \frac{6}{10}\times100 = 60\\% \\]

Since 60% exceeds the configured threshold, the breaker transitions to OPEN.

### **Important conditions**

A breaker does not necessarily open after one failed request.

It generally needs:

1. The minimum number of calls to be reached.
2. The failure or slow-call rate to cross its configured threshold.
3. The implementation's evaluation rules to determine that the threshold has been exceeded.

**Interview point:** The CLOSED state does not mean the downstream service is healthy. It means the breaker is allowing requests while monitoring the observed outcomes.

## **3. OPEN state**

Traffic blocked

### **What happens?**

When the breaker enters OPEN:

- New calls are rejected immediately.
- The downstream service is not invoked.
- The caller receives a circuit-breaker-open exception or equivalent rejection.
- A configured fallback may execute.
- The breaker starts or observes its configured open-wait duration.

Example:

```plaintext
Order Service
     |
     v
Circuit Breaker (OPEN)
     |
     X
     |
Payment Service
```

The payment service receives no new calls through this breaker while it remains OPEN.

### **Why is OPEN important?**

Imagine a payment service is experiencing severe latency.

Without a circuit breaker:

```plaintext
1000 incoming requests
        |
        v
1000 payment requests
        |
        v
Payment service overloaded
        |
        v
Requests become slower
        |
        v
More threads and connections remain occupied
        |
        v
Order service may also become unhealthy
```

With an OPEN circuit breaker:

```plaintext
1000 incoming requests
        |
        v
Circuit Breaker (OPEN)
        |
        +----> Fast rejection
        |
        +----> Fallback / controlled response
```

This reduces additional load on the unhealthy dependency.

### **What happens to requests during OPEN?**

Consider an order request:

```java
public Order createOrder(OrderRequest request) {
    return paymentClient.charge(request);
}
```

If the breaker is OPEN, the call to `paymentClient.charge()` is not executed through the breaker-protected invocation.

The application may handle the rejection:

```java
try {
    return paymentService.charge(request);
} catch (CallNotPermittedException ex) {
    return Order.pendingPayment();
}
```

This is illustrative; the correct response depends on payment semantics. A rejected call must not be interpreted as a successful payment.

### **Does OPEN mean the downstream service is definitely down?**

No.

OPEN means the breaker has detected enough evidence of failures or slow calls to stop sending traffic.

The dependency might already have recovered, but the breaker will continue blocking calls until its recovery policy permits testing.

### **Open wait duration**

Suppose:

```plaintext
waitDurationInOpenState = 30 seconds
```

The breaker remains OPEN for the configured duration before becoming eligible to transition to HALF_OPEN.

This is a protection interval, not proof that the dependency has recovered.

**Interview point:** OPEN protects the dependency and the caller by rejecting new requests quickly. It does not itself repair the dependency or cancel requests already in flight.

## **4. HALF_OPEN state**

Recovery testing

### **Why do we need HALF_OPEN?**

Consider this sequence:

1. Payment service starts failing.
2. Circuit breaker becomes OPEN.
3. Payment service recovers.
4. Circuit breaker remains OPEN.
5. No requests reach the payment service.

If the breaker never tested the dependency, it could remain open indefinitely.

HALF_OPEN solves this problem by allowing a limited number of trial requests.

### **What happens?**

When the OPEN wait duration expires:

- The breaker becomes eligible to enter HALF_OPEN.
- It allows a limited number of calls.
- It evaluates the outcomes of those calls.
- It decides whether to return to CLOSED or go back to OPEN.

Example:

```plaintext
Order Service
     |
     v
Circuit Breaker (HALF_OPEN)
     |
     v
Limited test requests
     |
     v
Payment Service
```

### **Example configuration**

| Configuration                | Value                        |
| ---------------------------- | ---------------------------- |
| Permitted calls in HALF_OPEN | 5                            |
| Successful calls required    | Depends on configured policy |
| Open wait duration           | 30 seconds                   |

Suppose five trial calls are allowed.

**Scenario A: Dependency recovered**

| Trial call | Result  |
| ---------- | ------- |
| 1          | Success |
| 2          | Success |
| 3          | Success |
| 4          | Success |
| 5          | Success |

The breaker determines that the dependency has recovered and transitions to CLOSED.

**Scenario B: Dependency still unhealthy**

| Trial call | Result  |
| ---------- | ------- |
| 1          | Failure |
| 2          | Failure |
| 3          | Success |
| 4          | Failure |
| 5          | Failure |

The breaker determines that the dependency remains unhealthy and transitions back to OPEN.

The precise evaluation depends on the implementation and configuration. Some breakers use failure and slow-call rates; others may have different policies.

### **Why limit the number of HALF_OPEN requests?**

Suppose a payment service was previously receiving 10,000 requests per second.

If the breaker allows all 10,000 requests immediately when the service recovers, it can overload the service again.

Instead:

```plaintext
Previously:
10,000 requests/sec
       |
       v
Payment service overloaded

During recovery:
5 permitted test requests
       |
       v
Payment service

After successful recovery:
Normal traffic resumes
```

This provides controlled recovery rather than an immediate traffic surge.

### **Important HALF_OPEN considerations**

- Trial requests should be limited.
- The test load should not overwhelm the dependency.
- Slow responses should be considered, not just exceptions.
- The trial window should provide enough evidence to make a decision.
- The application should handle rejected calls when the permitted trial-call limit is exhausted.

**Interview point:** HALF_OPEN is a controlled recovery mechanism. It prevents a recovering service from immediately receiving unrestricted traffic.

## **5. State transition conditions**

| Current state | Condition                        | Next state |
| ------------- | -------------------------------- | ---------- |
| CLOSED        | Failure rate exceeds threshold   | OPEN       |
| CLOSED        | Slow-call rate exceeds threshold | OPEN       |
| OPEN          | Configured wait duration expires | HALF_OPEN  |
| HALF_OPEN     | Recovery criteria satisfied      | CLOSED     |
| HALF_OPEN     | Failure criteria exceeded        | OPEN       |

The exact conditions and timing are implementation-specific.

### **Important distinction: threshold versus timer**

Two different mechanisms are involved:

- **Failure/slow-call thresholds:** Determine whether the breaker should stop allowing traffic.
- **Open wait duration:** Determines how long the breaker stays OPEN before recovery testing becomes eligible.

Do not confuse the failure threshold with the OPEN duration.

## **6. What happens when requests arrive in each state?**

| Behavior              | CLOSED                     | OPEN                             | HALF_OPEN                            |
| --------------------- | -------------------------- | -------------------------------- | ------------------------------------ |
| New requests allowed? | Yes                        | No                               | Limited                              |
| Downstream invoked?   | Yes                        | No                               | Yes, for permitted calls             |
| Outcomes monitored?   | Yes                        | No downstream call occurs        | Yes                                  |
| Failure evaluation    | Continuous                 | Not applicable to rejected calls | Recovery evaluation                  |
| Fallback may execute? | If configured for failures | Often                            | If configured for failed trial calls |
| Main purpose          | Normal operation           | Protect dependency               | Test recovery                        |

## **7. Concurrent requests and state transitions**

This is an important senior-level topic.

Consider a situation where 100 requests arrive simultaneously while the breaker is CLOSED.

The first few requests fail, and the breaker crosses its configured failure threshold.

What happens to the other requests?

The answer depends on the implementation's concurrency behavior and the exact moment at which each request is admitted.

Important principles:

1. Requests already admitted may continue executing.
2. A state transition to OPEN prevents subsequent calls from being permitted.
3. The breaker does not automatically cancel already-running requests.
4. Multiple requests may be in flight when the transition occurs.
5. HALF_OPEN must limit the number of permitted trial calls, including under concurrency.

### **Example**

```plaintext
Time T1:
100 requests admitted while CLOSED

Time T2:
Failures push breaker above threshold

Time T3:
Breaker transitions to OPEN

Time T4:
New requests are rejected

Time T5:
Previously admitted requests may still complete
```

This is why circuit breakers should be combined with timeouts and bulkheads.

A circuit breaker alone is not a complete concurrency or resource-isolation solution.

## **8. Special states in Resilience4j**

Beyond the three core states, Resilience4j supports special operational states.

| State          | Purpose                                                               |
| -------------- | --------------------------------------------------------------------- |
| `CLOSED`       | Normal traffic; monitor outcomes                                      |
| `OPEN`         | Reject calls                                                          |
| `HALF_OPEN`    | Permit limited trial calls                                            |
| `METRICS_ONLY` | Permit calls while recording metrics; do not open based on thresholds |
| `DISABLED`     | Disable circuit-breaker protection                                    |
| `FORCED_OPEN`  | Force rejection of calls                                              |
| `UNKNOWN`      | Internal or uninitialized state representation                        |

### **METRICS_ONLY**

Useful when you want to observe what the breaker would detect without actually blocking requests.

Example:

You deploy a new circuit-breaker policy and want to observe whether its thresholds are too sensitive.

With METRICS_ONLY, you can gather metrics without enforcing OPEN transitions.

### **DISABLED**

The breaker does not enforce its normal protection behavior.

Use cases may include controlled testing or operational configuration.

### **FORCED_OPEN**

The breaker rejects calls regardless of the normal failure-rate evaluation.

Use case:

An operator wants to stop traffic to a problematic downstream service immediately.

**Important:** These special states are not additional steps in the ordinary CLOSED → OPEN → HALF_OPEN recovery cycle.

## **9. Resilience4j implementation**

### **Configuration**

```yaml
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        slidingWindowType: COUNT_BASED
        slidingWindowSize: 10
        minimumNumberOfCalls: 10

        failureRateThreshold: 50

        slowCallDurationThreshold: 2s
        slowCallRateThreshold: 50

        waitDurationInOpenState: 30s

        permittedNumberOfCallsInHalfOpenState: 5

        automaticTransitionFromOpenToHalfOpenEnabled: true
```

These are illustrative settings. Exact property names and supported options should be checked against the Resilience4j version being used.

### **Java example**

```java
CircuitBreaker circuitBreaker =
    circuitBreakerRegistry.circuitBreaker("paymentService");

Supplier<PaymentResponse> decoratedSupplier =
    CircuitBreaker.decorateSupplier(
        circuitBreaker,
        () -> paymentClient.processPayment()
    );

try {
    return decoratedSupplier.get();
} catch (CallNotPermittedException ex) {
    // The breaker did not permit the call.
    return PaymentResponse.pending();
}
```

### **Observe state changes**

```java
circuitBreaker.getEventPublisher()
    .onStateTransition(event -> {
        log.info(
            "Circuit breaker state transition: {}",
            event.getStateTransition()
        );
    });
```

This helps operators identify when a breaker opens, enters recovery testing, or closes.

## **10. Production scenarios**

### **Scenario A: Payment service outage**

```plaintext
CLOSED
  |
  | Payment failures exceed threshold
  v
OPEN
  |
  | Wait duration expires
  v
HALF_OPEN
  |
  | Trial requests succeed
  v
CLOSED
```

Business consideration: Never assume a rejected or timed-out payment request means the payment failed. The payment provider may have processed it even if the response was lost. Use idempotency and payment-status reconciliation.

### **Scenario B: Search service degradation**

The search service becomes slow rather than completely unavailable.

The breaker detects excessive slow calls and opens.

The application can respond with cached results or a degraded search experience.

When the open wait duration expires, it permits limited test calls.

### **Scenario C: Third-party API outage**

An external API returns server errors.

The breaker opens, preventing repeated calls to the external provider. The application serves a controlled response or queues work for later processing, where appropriate.

## **11. Common interview traps**

| Question                                              | Correct answer                                                                         |
| ----------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Does OPEN mean the service is down?                   | No. It means the breaker has detected unhealthy behavior.                              |
| Does HALF_OPEN allow all traffic?                     | No. It permits a limited number of trial calls.                                        |
| Does CLOSED mean the service is healthy?              | No. It means requests are permitted while outcomes are monitored.                      |
| Does OPEN cancel in-flight requests?                  | No.                                                                                    |
| Does HALF_OPEN guarantee recovery?                    | No. It tests whether the dependency appears healthy.                                   |
| Does the breaker automatically retry failed requests? | No. Retry is a separate mechanism.                                                     |
| Does the breaker wait for the dependency to recover?  | It waits for its configured open duration before recovery testing becomes eligible.    |
| Can a breaker be forced OPEN?                         | Yes, in implementations such as Resilience4j.                                          |
| Is the state shared across all application instances? | Usually not for an in-process breaker. Each instance commonly maintains its own state. |

## **12. Principal-level design considerations**

At principal level, the important question is not just how the states work. It is how state transitions affect the entire system.

**1. State scope**

Should there be one breaker per downstream service, endpoint, operation, tenant, or region?

A single breaker can unnecessarily block healthy operations if unrelated operations share it.

**2. Recovery traffic**

How many HALF_OPEN calls should be permitted?

Too few may make recovery detection slow. Too many may overload the recovering dependency.

**3. Open duration**

A very short duration can cause repeated OPEN/HALF_OPEN cycles. A very long duration can delay recovery detection.

**4. Instance-level behavior**

If an application has 20 replicas, each may have its own breaker.

One instance can be OPEN while another remains CLOSED. This is not necessarily a bug; it is a consequence of local observations.

**5. Monitoring**

Monitor state transitions, failure rate, slow-call rate, rejected calls, and fallback outcomes.

**6. Business correctness**

For payments, orders, inventory reservations, and other state-changing operations, a fallback must preserve business correctness. A rejected call must not be mistaken for a completed operation.

## **13. Interview questions — test your understanding**

**State knowledge check**

0/5 answered

**1. A breaker is CLOSED. The failure rate exceeds its configured threshold. What happens?**

It immediately transitions to OPEN

It moves directly to HALF_OPEN

It retries all failed requests

**2. A breaker is OPEN and its wait duration expires. What is the next state in the normal recovery cycle?**

CLOSED

HALF_OPEN

DISABLED

**3. The breaker enters OPEN. What happens to requests already executing?**

All are automatically cancelled

They may continue executing

They are automatically retried

**4. Why limit calls in HALF_OPEN?**

To reduce application logging

To prevent a recovering dependency from being overloaded

To guarantee every trial succeeds

**5. A breaker is CLOSED. Does that prove the downstream service is healthy?**

Yes

No; calls are permitted and outcomes are monitored

Yes, if there were no failures in the last request

Check answersReset

## **14. Final revision summary**

| State     | Remember this                                 |
| --------- | --------------------------------------------- |
| CLOSED    | Allow traffic and monitor failures            |
| OPEN      | Reject new traffic and protect the dependency |
| HALF_OPEN | Allow limited calls to test recovery          |

The essential state cycle:

\\[ \boxed{ CLOSED \rightarrow OPEN \rightarrow HALF\\\_OPEN } \\]

Then:

- Successful recovery evaluation → CLOSED.
- Unsuccessful recovery evaluation → OPEN.

**Principal-level takeaway:** A circuit breaker is a traffic-admission and failure-containment mechanism. Its states control whether calls are permitted; timeouts, retries, bulkheads, idempotency, and fallback policies address separate concerns that must be designed alongside it.