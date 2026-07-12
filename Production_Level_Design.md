# Production Webhook Architecture

One of the biggest mistakes beginners make is thinking:

> **"Webhook comes → Process it immediately → Update DB → Return 200 OK."**

That approach may work for small projects, but it is **not suitable for production systems**.

Let's understand why.

---

# Simple Architecture (Not Production)

```text
Stripe
   │
   │ POST /webhook
   ▼
Webhook API
   │
   ├── Process Payment
   ├── Update Inventory
   ├── Send Email
   ├── Generate Invoice
   │
Return HTTP 200
```

## Problems

Imagine processing takes **15 seconds**.

During those 15 seconds:

- Database is slow
- Email service is down
- Inventory service times out

Stripe waits for the response.

After its timeout period, Stripe assumes:

> "Webhook delivery failed."

So Stripe retries the same webhook.

Now your server receives the same event twice.

Possible consequences:

- Two invoices generated
- Two emails sent
- Inventory updated twice

This is why **business logic should never run directly inside the webhook endpoint**.

---

# Production Architecture

```text
                 External Service
                     (Stripe)
                         │
                  POST /webhook
                         │
                         ▼
                 Load Balancer
                         │
                         ▼
               Webhook Receiver Service
               (Lightweight Stateless API)
                         │
              ┌───────────────────────┐
              │ Verify Signature      │
              │ Validate JSON         │
              │ Check Timestamp       │
              │ Store Event           │
              └───────────────────────┘
                         │
                         ▼
                 Publish to Queue
                         │
             RabbitMQ / Kafka / Amazon SQS
                         │
          ┌──────────┬──────────┬──────────┐
          ▼          ▼          ▼
      Worker 1   Worker 2   Worker 3
          │          │          │
          └──────────┴──────────┘
                     │
                     ▼
               Business Logic
                     │
          ├── Update Database
          ├── Send Email
          ├── Update Inventory
          └── Notify User
```

## Notice Something Important

The **Webhook Receiver** performs only lightweight operations:

- Verify signature
- Validate payload
- Check timestamp
- Publish event to a queue
- Return **HTTP 200 OK**

Everything else happens **asynchronously**.

---

# Why Use a Queue?

Suppose Stripe sends:

- **1,000 payment events**

## Without a Queue

```text
Stripe
   │
   ▼
Webhook
   │
   ▼
Database
   │
   ▼
Email
   │
   ▼
Inventory
   │
   ▼
SMS
```

The webhook server becomes busy.

Eventually:

- Requests timeout
- Stripe retries
- Duplicate events occur

---

## With a Queue

```text
Stripe
   │
   ▼
Webhook
   │
   ▼
RabbitMQ
   │
 ┌─┼─────┬─────┬─────┐
 ▼ ▼     ▼     ▼     ▼
W1 W2    W3    W4    W5
```

The webhook returns immediately, while workers process events in the background.

---

# What Exactly Does RabbitMQ Do?

Think of RabbitMQ as a **waiting room**.

Imagine a hospital.

Patients arrive faster than doctors can treat them.

```text
Patient
   │
   ▼
Reception
   │
   ▼
Waiting Room
   │
   ▼
Doctor
```

RabbitMQ works similarly.

Instead of patients, it stores **events**.

Examples:

- Payment Success
- Order Created
- Refund Issued
- Subscription Cancelled
- Shipment Delivered

These events wait safely until workers process them.

---

# What Is a Local Message Queue?

```text
Webhook Receiver
        │
        ▼
Local Message Queue
        │
        ▼
Worker
```

"Local" simply means the queue belongs to **your application**, not the webhook provider.

Example:

```text
Stripe
   │
   ▼
Your Server
   │
   ▼
RabbitMQ
```

RabbitMQ runs within your own infrastructure or cloud environment.

---

# What Goes Inside RabbitMQ?

Example event:

```json
{
  "eventId": "evt_123",
  "type": "payment.success",
  "orderId": "ORD123",
  "amount": 1000
}
```

The webhook receiver simply publishes this message.

RabbitMQ stores it.

Workers consume it later.

---

# What Does the Worker Do?

The worker performs all heavy processing.

```text
Receive Event
      │
      ▼
Check Duplicate
      │
      ▼
Update Payment Table
      │
      ▼
Update Order Table
      │
      ▼
Reduce Inventory
      │
      ▼
Send Email
      │
      ▼
Send SMS
      │
      ▼
Generate Invoice
```

This may take:

- 10 seconds
- 30 seconds
- 1 minute

That's perfectly fine because the webhook has already returned **HTTP 200 OK**.

---

# Why Multiple Workers?

Suppose:

- **10,000 webhooks arrive**

### One Worker

```text
Worker

↓

1 Event/Second
```

Very slow.

### Multiple Workers

```text
RabbitMQ
   │
 ┌─┼─────┬─────┬─────┐
 ▼ ▼     ▼     ▼     ▼
W1 W2    W3    W4    W5
```

Events are processed in parallel.

---

# Why Not Directly Update the Database?

Suppose the database crashes.

## Without Queue

```text
Stripe
   │
   ▼
Webhook
   │
   ▼
Database Down
   │
   ▼
500 Internal Server Error
```

Stripe retries.

Retries may create duplicates.

---

## With Queue

```text
Stripe
   │
   ▼
Webhook
   │
   ▼
RabbitMQ
   │
   ▼
HTTP 200 OK
```

The database can recover later.

Workers retry processing.

No events are lost.

---

# What If a Worker Crashes?

```text
RabbitMQ
     │
     ▼
 Worker
     │
   Crash
```

Since no acknowledgment (ACK) was received,

RabbitMQ delivers the message to another worker.

Nothing is lost.

---

# What If Processing Fails?

Example:

```text
Worker
   │
   ▼
Inventory API Timeout
```

RabbitMQ retries.

```text
Attempt 1

↓

Fail

↓

Attempt 2

↓

Fail

↓

Attempt 3

↓

Success
```

---

# What Is ACK?

After successful processing, the worker sends an **Acknowledgment (ACK)**.

```text
Worker
   │
ACK
   │
RabbitMQ
   │
Delete Message
```

Without an ACK, RabbitMQ assumes processing failed and redelivers the message.

---

# What Is a Dead Letter Queue (DLQ)?

Suppose processing keeps failing.

```text
Worker

↓

Retry 10 Times

↓

Still Failed

↓

Dead Letter Queue (DLQ)
```

Messages in the DLQ are inspected manually.

No events disappear silently.

---

# Idempotency

Suppose Stripe retries.

```text
event123

event123
```

## Without Idempotency

```text
Payment Updated

↓

Payment Updated Again

↓

Inventory Reduced Again
```

Incorrect.

## Correct Approach

Check whether the event has already been processed.

```text
Database

processed_events
-----------------------
event_id
processed_time
```

If the event exists,

**ignore it**.

---

# Real Production Flow

```text
Customer Clicks Pay
        │
        ▼
Stripe Payment Success
        │
        ▼
POST /webhook
        │
        ▼
Webhook Receiver
──────────────────────────────
1. Verify Signature
2. Validate JSON
3. Check Timestamp
4. Check Duplicate
5. Publish to RabbitMQ
6. Return HTTP 200 OK
──────────────────────────────
        │
        ▼
RabbitMQ Queue
        │
        ▼
Worker Service
──────────────────────────────
1. Read Message
2. Update Payment Database
3. Update Order Status
4. Reduce Inventory
5. Send Email
6. Generate Invoice
7. Notify Customer
8. Send ACK
──────────────────────────────
```

---

# Which Message Queue Should You Use?

| Queue | Best Use Case | Pros | Cons |
|--------|---------------|------|------|
| RabbitMQ | Background jobs, webhooks, email processing | Routing, ACKs, retries, DLQ | Not ideal for massive event streams |
| Apache Kafka | Event streaming, analytics, millions of events/day | Highly scalable, durable, replayable | More operational complexity |
| Amazon SQS | AWS cloud applications | Fully managed, scalable | Limited routing features |
| Google Pub/Sub | Google Cloud Platform | Fully managed | GCP-specific |
| Azure Service Bus | Azure applications | Enterprise messaging | Azure-specific |

---

# Which Queue Is Best for Webhooks?

### RabbitMQ

Recommended for:

- Background jobs
- Email processing
- Payment webhooks
- Most backend interview scenarios

### Apache Kafka

Recommended for:

- Millions of events per day
- Event streaming
- Analytics
- Event sourcing
- High-throughput distributed systems

---

# Interview Tip

If an interviewer asks:

> **"Design a production webhook system."**

Draw this architecture:

```text
External Service (Stripe/GitHub)
              │
              ▼
        Load Balancer
              │
              ▼
Webhook Receiver (Stateless)
              │
              ├── Verify HMAC Signature
              ├── Validate Payload
              ├── Idempotency Check
              ├── Publish Event
              └── Return HTTP 200 OK (<1 second)
              │
              ▼
     RabbitMQ / Kafka
              │
              ▼
       Worker Services
              │
              ├── Update Database
              ├── Call Other Services
              ├── Send Notifications
              ├── Retry on Failure
              └── Move to DLQ After Max Retries
              │
              ▼
   Monitoring + Logging + Alerts
```

## Why This Design?

This architecture is:

- Resilient
- Horizontally scalable
- Fault tolerant
- Asynchronous
- Highly available
- Production-ready

It closely matches the webhook architectures used by companies like **Stripe**, **GitHub**, **Shopify**, and many other large-scale backend platforms.