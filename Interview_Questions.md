# Webhook Interview Questions

## 1. What is a Webhook?

### Answer

A **Webhook** is an HTTP callback where one system automatically sends data to another system whenever a specific event occurs.

Instead of repeatedly asking (**polling**) whether something changed, the server **pushes** the event immediately.

### Example

```text
Customer Pays
      │
      ▼
Stripe Detects Payment
      │
      ▼
POST /payment-webhook
      │
      ▼
Merchant Updates Order
```

---

## 2. Difference Between Webhook and API

| API                         | Webhook                     |
| --------------------------- | --------------------------- |
| Client requests data        | Server pushes data          |
| Pull model                  | Push model                  |
| Requires polling            | Event-driven                |
| Request initiated by client | Request initiated by server |
| Can fetch current state     | Sends event notifications   |

---

## 3. Why Use Webhooks Instead of Polling?

### Polling

```text
Every 5 Seconds

Merchant ─────────► Payment Gateway

"Has payment happened?"

"No"

Merchant ─────────► Again

"No"

Merchant ─────────► Again

"Yes"
```

### Problems

- Wastes API calls
- Higher latency
- Increased infrastructure cost

### Webhook

```text
Payment Success
      │
      ▼
POST /webhook
```

### Advantages

- Real-time updates
- Less network traffic
- Lower cost
- Faster notifications

---

# 4. Explain Webhook Architecture

```text
User
 │
 ▼
Payment
 │
 ▼
Stripe
 │
 ▼
Event Created
 │
 ▼
Webhook Dispatcher
 │
 ▼
HTTP POST
 │
 ▼
Merchant Server
 │
 ▼
Verify Signature
 │
 ▼
Store Event
 │
 ▼
Return HTTP 200
```

---

# 5. What HTTP Method Do Webhooks Use?

### Answer

Most webhooks use:

- **POST**

Because data is sent to another system.

Less commonly:

- PUT
- PATCH

---

# 6. What Is Inside a Webhook Request?

### Example Payload

```json
{
  "event": "payment.success",
  "paymentId": "123",
  "amount": 1000,
  "currency": "USD",
  "timestamp": "2025-01-01T10:00:00Z"
}
```

### Common Headers

- `Content-Type`
- `Signature`
- `Timestamp`
- `Event-ID`

---

# 7. Why Do Webhooks Retry?

### Possible Reasons

- Receiver is down
- Request timeout
- Network failure
- Server crash

Webhook providers retry until delivery succeeds.

### Example

```text
Attempt 1
   │
 500
   │
Retry After 1 Minute
   │
 500
   │
Retry After 5 Minutes
   │
 200 OK
```

---

# 8. What Retry Strategy Is Commonly Used?

### Answer

**Exponential Backoff**

```text
1 sec

↓

2 sec

↓

4 sec

↓

8 sec

↓

16 sec
```

### Advantages

- Prevents overwhelming servers
- Handles temporary failures gracefully

---

# 9. Should Webhooks Be Idempotent?

### Answer

**Yes.**

Providers may send the same event multiple times.

### Without Idempotency

```text
Payment Success

↓

Received Twice

↓

Order Shipped Twice ❌
```

### Correct Solution

Store the `event_id`.

If already processed:

```text
Ignore
```

---

# 10. How Do You Implement Idempotency?

Maintain a table like:

| event_id | status | timestamp |
| -------- | ------ | --------- |

### Flow

```text
Receive Event

↓

Check event_id

↓

Exists?

├── Yes → Ignore
└── No  → Process
```

---

# 11. How Do You Secure Webhooks?

### Common Techniques

#### Signature Verification

Using **HMAC SHA-256**

```text
Payload

+

Secret Key

↓

Generate Signature

↓

Compare
```

#### Secret Token

Example Header:

```http
X-Webhook-Secret: <secret>
```

#### HTTPS

Always use HTTPS.

#### IP Whitelisting

Accept requests only from trusted IP addresses.

---

# 12. Explain HMAC Signature Verification

```text
Provider

Payload

+

Secret

↓

HMAC

↓

Signature

=======================

Receiver

Payload

+

Same Secret

↓

HMAC

↓

Compare

↓

Match?

↓

Accept
```

---

# 13. Why Return HTTP 200 Quickly?

### Wrong Approach

```text
Receive

↓

Process for 30 Seconds

↓

Timeout

↓

Retry
```

### Correct Approach

```text
Receive

↓

Validate

↓

Store in Queue

↓

Return HTTP 200

↓

Background Processing
```

---

# 14. Why Use a Queue After Receiving a Webhook?

### Benefits

- Fast response
- Prevents timeouts
- Retry support
- Better scalability

### Architecture

```text
Webhook

↓

Kafka

↓

Worker

↓

Database

↓

Notification
```

---

# 15. Can Webhooks Be Asynchronous?

### Answer

Yes.

**Best Practice**

```text
Webhook

↓

Queue

↓

Workers

↓

Business Logic
```

---

# 16. Design a Payment Webhook System

### Requirements

- Receive payment events
- Retry failures
- Secure endpoint
- Prevent duplicate processing
- High throughput

### Architecture

```text
Stripe

↓

Load Balancer

↓

Webhook Service

↓

Signature Verification

↓

Kafka

↓

Consumers

↓

Payment Database

↓

Notification
```

---

# 17. How Do You Avoid Duplicate Events?

Use the `event_id`.

### Example

```text
Database

event_id

PRIMARY KEY
```

Duplicate inserts fail automatically.

---

# 18. How Do You Scale Webhooks?

- Load Balancer
- Multiple Webhook Servers
- Queue
- Stateless Services
- Multiple Consumers

---

# 19. What If the Database Is Down?

Never lose events.

### Flow

```text
Webhook

↓

Queue

↓

Database Down

↓

Retry Consumer

↓

Success
```

---

# 20. What If the Receiver Returns HTTP 500?

The provider retries.

```text
500

↓

Retry

↓

Retry

↓

Retry

↓

Dead Letter Queue
```

---

# 21. What Is a Dead Letter Queue (DLQ)?

After the maximum retry limit:

```text
Queue

↓

Retry 5 Times

↓

Still Failed

↓

Dead Letter Queue (DLQ)
```

Used for manual investigation and recovery.

---

# 22. How Do You Ensure Event Ordering?

Sometimes ordering matters.

Example:

```text
Order Created

↓

Order Paid

↓

Order Delivered
```

### Techniques

- Partition by Order ID
- Kafka Partitioning
- FIFO Queues

---

# 23. What If Events Arrive Out of Order?

Maintain:

- Version number
- Timestamp

### Example

```text
Payment Success

↓

Payment Pending
```

Ignore older events.

---

# 24. How Do You Monitor Webhooks?

### Metrics

- Success rate
- Retry count
- Failure rate
- Processing latency
- Queue length
- Average response time

---

# 25. Explain Exactly-Once Processing

### Answer

True **exactly-once** processing is very difficult in distributed systems.

Preferred approach:

- At-least-once delivery
- Idempotent processing

---

# 26. At-Least-Once vs At-Most-Once

| At-Most-Once       | At-Least-Once             |
| ------------------ | ------------------------- |
| No retries         | Retries enabled           |
| Events may be lost | Duplicate events possible |
| Faster             | More reliable             |

Most webhook systems use:

- **At-least-once delivery**
- **Idempotent processing**

---

# 27. Why Shouldn't Heavy Business Logic Run Inside the Webhook Handler?

Heavy processing increases response time.

Webhook providers may assume the request failed and retry it, leading to duplicate events.

### Recommended Flow

```text
Receive

↓

Validate

↓

Queue

↓

Return HTTP 200 OK

↓

Background Worker

↓

Business Logic
```

---

# 28. How Would You Design a Webhook Service for 1 Million Events per Day?

### High-Level Architecture

```text
Webhook Provider
       │
       ▼
Load Balancer
       │
       ▼
Webhook API (Stateless)
       │
       ▼
Authentication + Signature Verification
       │
       ▼
Message Queue
(Kafka / RabbitMQ / Amazon SQS)
       │
       ▼
Worker Pool
       │
       ▼
Database
       │
       ▼
Notification / Analytics
```

### Key Design Considerations

- Horizontal scaling
- Idempotency
- Retry with exponential backoff
- Dead Letter Queue (DLQ)
- Monitoring and alerting
- High availability
