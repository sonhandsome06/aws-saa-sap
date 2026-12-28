# AWS Decoupling Applications — SQS, SNS, Kinesis, and ActiveMQ Guide

> **Notion tip:** Type /table of contents at the top of this page to get a clickable outline of all sections.

---

## FUNDAMENTAL CONCEPTS — DECOUPLING & MESSAGING

### What Decoupling Means and Why It's Critical

```
Coupling = How much one component DEPENDS on another

Tightly coupled system:
├─ Component A calls Component B directly (synchronous HTTP)
├─ If B is down → A fails too
├─ If B is slow → A is slow too
├─ If B changes its API → A must change too
├─ Scaling B requires also scaling A
└─ One failure cascades to entire system

Loosely coupled (decoupled) system:
├─ Component A sends message to a QUEUE or TOPIC
├─ Component B reads from queue when ready
├─ If B is down → Messages wait in queue (no data loss)
├─ If B is slow → Messages buffer, A is unaffected
├─ A and B can change independently
├─ Each scales independently
└─ Failure is ISOLATED — doesn't cascade

The fundamental insight:
├─ Synchronous = "I need an answer NOW" (phone call)
├─ Asynchronous = "Here's a message, handle it when you can" (email)
├─ Most operations DON'T need an instant response
│  ├─ Sending confirmation email: Can wait 5 seconds
│  ├─ Processing a payment: Can wait 2 seconds
│  ├─ Generating a report: Can wait minutes
│  └─ Resizing an image: Can wait 30 seconds
└─ Making these async = more resilient, more scalable, cheaper
```

### Messaging Patterns (Must Know for Exam)

```
Pattern 1: QUEUE (Point-to-point)
├─ One producer → Queue → One consumer
├─ Each message processed by EXACTLY one consumer
├─ Message deleted after successful processing
├─ Use for: Task processing, job queues, work distribution
├─ AWS: SQS
└─ Analogy: A line at the bank (each person served by one teller)

Pattern 2: TOPIC (Pub/Sub — Publish/Subscribe)
├─ One publisher → Topic → MANY subscribers
├─ Each message delivered to ALL subscribers
├─ Subscribers can filter which messages they receive
├─ Use for: Notifications, event fan-out
├─ AWS: SNS
└─ Analogy: A radio station (everyone tuned in hears the broadcast)

Pattern 3: STREAM (Ordered, replayable)
├─ Producers → Stream → Multiple consumers read independently
├─ Messages retained for hours/days (can replay)
├─ Strictly ordered within partition/shard
├─ Each consumer has its own position (cursor)
├─ Use for: Real-time analytics, log processing, event sourcing
├─ AWS: Kinesis Data Streams
└─ Analogy: A DVR recording (multiple people can watch, rewind, replay)

Pattern 4: EVENT BUS (Content-based routing)
├─ Producers → Bus → Rules route to targets
├─ Rules match on event content (not just topic)
├─ Built-in scheduling and third-party integration
├─ Use for: Microservice event routing, cross-account events
├─ AWS: EventBridge
└─ Analogy: A mail sorting center (routes letters by address/content)

Combined pattern (most common in production):
├─ SNS Topic → SQS Queues (fan-out + buffering)
│  ├─ Order placed event → SNS topic
│  ├─ SNS → SQS-email queue (send confirmation)
│  ├─ SNS → SQS-inventory queue (update stock)
│  ├─ SNS → SQS-analytics queue (track metrics)
│  └─ Each queue processed independently by different services
└─ This is the "SNS fan-out" pattern — appears on nearly every SAP exam
```

### Why Decouple Applications?

```
Tightly Coupled (Monolith):
Client → Server → Database
         ↓ Immediate response
         
Problems:
├─ Server must be available (single point of failure)
├─ Slow downstream blocks upstream
├─ No retry on failure (request lost)
├─ Everything scales together (wasteful)
└─ One bad deployment takes down everything
```

```
Decoupled (Async Messaging):
Client → Queue/Topic → Server processes when ready
         ↓ Immediate acknowledgment
         ↓ Can process later
         
Benefits:
├─ Server can be temporarily down (queue buffers)
├─ Clients don't wait (immediate ack)
├─ Automatic retries (message redelivered on failure)
├─ Each component scales independently
├─ Traffic spikes buffered (queue absorbs burst)
└─ Deploy components independently (no big-bang releases)
```

### Decoupling Services in AWS

```
SQS (Queue):
├─ Point-to-point messaging
├─ One message = one consumer
├─ FIFO and Standard queues
└─ Pull model (consumer asks for messages)

SNS (Topic):
├─ Pub/Sub messaging
├─ One message = many subscribers
├─ HTTP/HTTPS, Email, SMS, SQS, Lambda
└─ Push model (SNS sends to subscribers)

Kinesis (Stream):
├─ Real-time data streams
├─ Process terabytes/day
├─ Multiple consumers read same data
├─ Retain data for 24 hours (replay)
└─ Ordered processing per shard

ActiveMQ (Message Broker):
├─ Traditional message broker
├─ JMS (Java Message Service)
├─ Queue + Topic support
├─ On-premises or AWS-hosted
└─ Complex routing rules
```

---

## SQS (SIMPLE QUEUE SERVICE)

### What is SQS?

**SQS** = Managed message queue (asynchronous communication)

```
Producer → SQS Queue → Consumer
          ↓ Stores messages
          ↓ Guarantees delivery
          ↓ At-least-once semantics
```

### How SQS Works

```
1. Producer sends message to queue
   → Message stored (up to 14 days)
   
2. Consumer polls queue for messages
   → Receives up to 10 messages at once
   → Processes messages
   
3. Consumer deletes message from queue
   → If not deleted, becomes visible again (visibility timeout)
   → If consumer crashes, other consumers can retry
```

### Queue Types

#### Standard Queue (Default)

```
Characteristics:
├─ Unlimited throughput
├─ At-least-once delivery (may receive duplicates)
├─ Best-effort ordering
├─ Lower cost

Use:
✅ High-volume, order not critical
✅ Can handle duplicates
✅ E-commerce orders, logs, notifications
```

**Create**:
```bash
aws sqs create-queue --queue-name my-queue

# Output: QueueUrl: https://sqs.us-east-1.amazonaws.com/ACCOUNT/my-queue
```

#### FIFO Queue (First In, First Out)

```
Characteristics:
├─ Exactly-once delivery (no duplicates)
├─ Strict ordering maintained
├─ Limited to 3,000 messages/sec
├─ Higher cost

Use:
✅ Order matters (financial transactions)
✅ No duplicates allowed (bank transfers)
✅ Inventory management, ticket processing
```

**Create**:
```bash
aws sqs create-queue --queue-name my-queue.fifo \
  --attributes FifoQueue=true,ContentBasedDeduplication=true
```

### Sending Messages

```bash
# Send single message
aws sqs send-message \
  --queue-url https://sqs.us-east-1.amazonaws.com/ACCOUNT/my-queue \
  --message-body '{"orderId": "123", "amount": 99.99}'

# Send batch (cheaper, faster)
aws sqs send-message-batch \
  --queue-url ... \
  --entries '[
    {"Id": "1", "MessageBody": "{\"order\": 1}"},
    {"Id": "2", "MessageBody": "{\"order\": 2}"}
  ]'
```

### Receiving Messages (Consumer)

```python
import boto3
import json

sqs = boto3.client('sqs')
queue_url = 'https://sqs.us-east-1.amazonaws.com/ACCOUNT/my-queue'

# Poll for messages (long polling)
response = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=10,  # Get up to 10 messages
    WaitTimeSeconds=20       # Long poll (wait 20 sec if empty)
)

for message in response.get('Messages', []):
    body = json.loads(message['Body'])
    print(f"Processing: {body}")
    
    # Process message...
    
    # Delete message (mark as processed)
    sqs.delete_message(
        QueueUrl=queue_url,
        ReceiptHandle=message['ReceiptHandle']
    )
```

### Visibility Timeout (Retry Mechanism)

```
Problem: Consumer receives message but crashes before deleting

Solution: Visibility Timeout
1. Consumer receives message (hidden from others)
2. Visibility timeout starts (default 30 seconds)
3. Consumer processes (need ≤ 30 sec)
4. Consumer deletes message
   └─ Success!
   
If crash:
3. Consumer crashes (doesn't delete)
4. Timeout expires (after 30 sec)
5. Message becomes visible again
6. Another consumer can retry
```

**Configure**:
```bash
# Set visibility timeout to 5 minutes
aws sqs set-queue-attributes \
  --queue-url ... \
  --attributes VisibilityTimeout=300
```

### Message Delay

```
Problem: Don't want to process message immediately

Solution: DelaySeconds
- Message invisible for N seconds after sent
- After N seconds, becomes available for consumers

Use:
✅ Scheduled tasks (send SMS in 1 hour)
✅ Rate limiting (process X messages per minute)
✅ Batch processing (wait for batch size)
```

**Set delay**:
```bash
aws sqs send-message \
  --queue-url ... \
  --message-body '{"task": "send-email"}' \
  --delay-seconds 300  # Wait 5 minutes before consumer sees
```

### Dead Letter Queue (DLQ)

```
Problem: Message failed to process multiple times

Solution: Dead Letter Queue
1. Consumer receives message
2. Process fails
3. Message sent back to main queue
4. Consumer receives again (max-receives limit reached)
5. Message moved to DLQ
6. Team reviews DLQ for debugging
```

**Setup**:
```bash
# Create DLQ
aws sqs create-queue --queue-name my-queue-dlq

# Configure main queue to use DLQ
aws sqs set-queue-attributes \
  --queue-url https://sqs.us-east-1.amazonaws.com/ACCOUNT/my-queue \
  --attributes '{
    "RedrivePolicy": {
      "deadLetterTargetArn": "arn:aws:sqs:us-east-1:ACCOUNT:my-queue-dlq",
      "maxReceiveCount": 3
    }
  }'
```

### SQS Pricing

```
Requests:
- Standard: $0.40 per million requests
- FIFO: $0.50 per million requests

Data transfer:
- Free within AWS
- $0.09/GB between regions

Example: 10 million messages/month
- Standard: 10M × $0.40/1M = $4/month
- Very cheap!
```

---

## SNS (SIMPLE NOTIFICATION SERVICE)

### What is SNS?

**SNS** = Managed Pub/Sub messaging (one message → many subscribers)

```
Publisher → SNS Topic → Multiple Subscribers
             ├─ SQS queue
             ├─ Lambda function
             ├─ HTTP endpoint
             ├─ Email
             └─ SMS
```

### How SNS Works

```
1. Publisher publishes message to topic
   → Immediately distributed to ALL subscribers
   
2. Each subscriber receives copy
   → SQS adds to queue
   → Lambda invokes function
   → HTTP posts to endpoint
   → Email sent
   
3. Different subscribers can process differently
   ├─ SQS → Batch processing
   ├─ Lambda → Real-time processing
   └─ Email → Human notification
```

### Creating Topic & Subscribing

```bash
# Create topic
aws sns create-topic --name my-topic
# Output: TopicArn: arn:aws:sns:us-east-1:ACCOUNT:my-topic

# Subscribe SQS queue
aws sns subscribe \
  --topic-arn arn:aws:sns:us-east-1:ACCOUNT:my-topic \
  --protocol sqs \
  --notification-endpoint arn:aws:sqs:us-east-1:ACCOUNT:my-queue

# Subscribe Lambda function
aws sns subscribe \
  --topic-arn arn:aws:sns:us-east-1:ACCOUNT:my-topic \
  --protocol lambda \
  --notification-endpoint arn:aws:lambda:us-east-1:ACCOUNT:function:my-function

# Subscribe HTTP endpoint
aws sns subscribe \
  --topic-arn arn:aws:sns:us-east-1:ACCOUNT:my-topic \
  --protocol https \
  --notification-endpoint https://example.com/webhook

# Subscribe Email
aws sns subscribe \
  --topic-arn arn:aws:sns:us-east-1:ACCOUNT:my-topic \
  --protocol email \
  --notification-endpoint alice@example.com
  # Email sent to alice, requires confirmation
```

### Publishing Messages

```python
import boto3
import json

sns = boto3.client('sns')
topic_arn = 'arn:aws:sns:us-east-1:ACCOUNT:my-topic'

# Publish message (to all subscribers)
response = sns.publish(
    TopicArn=topic_arn,
    Subject='Order Placed',
    Message=json.dumps({
        'orderId': '12345',
        'amount': 99.99,
        'status': 'pending'
    }),
    MessageStructure='json'  # Different messages per protocol
)

# Different format per subscription protocol
message_structure = {
    'default': 'This is the default message',
    'sqs': json.dumps({'type': 'order', 'id': 123}),
    'lambda': json.dumps({'action': 'process_order'}),
    'email': 'Your order has been placed'
}

response = sns.publish(
    TopicArn=topic_arn,
    Message=json.dumps(message_structure),
    MessageStructure='json'
)
```

### Message Filtering

```
Problem: All subscribers get all messages

Solution: Filter Policy
- Subscriber only gets messages matching criteria
- Reduces unnecessary processing
```

**Setup**:
```bash
# Subscribe with filter
aws sns subscribe \
  --topic-arn arn:aws:sns:us-east-1:ACCOUNT:orders \
  --protocol sqs \
  --notification-endpoint arn:aws:sqs:us-east-1:ACCOUNT:urgent-orders \
  --attributes FilterPolicy='{"priority":["urgent"]}'

# Only receive messages with priority=urgent in attributes
```

**Publish with attributes**:
```python
sns.publish(
    TopicArn=topic_arn,
    Message='Order placed',
    MessageAttributes={
        'priority': {'StringValue': 'urgent', 'DataType': 'String'},
        'amount': {'StringValue': '500', 'DataType': 'Number'}
    }
)
```

### SNS + SQS Pattern (Fan-Out)

```
Publisher → SNS Topic ─→ SQS Queue 1 ─→ Consumer 1
              ├─→ SQS Queue 2 ─→ Consumer 2
              └─→ SQS Queue 3 ─→ Consumer 3

Benefits:
✅ One message processed multiple ways
✅ Each consumer processes independently
✅ Consumers can process at own pace
✅ Can add new consumer without changing publisher
```

**Setup**:
```bash
# Create topic
aws sns create-topic --name orders

# Create 3 queues (for different processing)
aws sqs create-queue --queue-name order-email
aws sqs create-queue --queue-name order-inventory
aws sqs create-queue --queue-name order-analytics

# Subscribe all queues to topic
for queue in order-email order-inventory order-analytics; do
  queue_arn=$(aws sqs get-queue-attributes \
    --queue-url https://sqs.us-east-1.amazonaws.com/ACCOUNT/$queue \
    --attribute-names QueueArn --query 'Attributes.QueueArn' --output text)
  
  aws sns subscribe \
    --topic-arn arn:aws:sns:us-east-1:ACCOUNT:orders \
    --protocol sqs \
    --notification-endpoint $queue_arn
done

# Now: Publisher sends to orders topic
# → Automatically fanned out to 3 queues
# → 3 independent consumers
```

### SNS Pricing

```
Published messages:
- $0.50 per million messages

Email notifications:
- $2 per 100,000 emails

SMS:
- $0.645-1.00 per SMS (varies by country)

HTTP/HTTPS:
- $0.50 per million messages

Example: 10 million messages to SQS
- SNS: 10M × $0.50/1M = $5
- SQS: 10M × $0.40/1M = $4
- Total: $9/month
```

---

## KINESIS (REAL-TIME STREAMING)

### What is Kinesis?

**Kinesis** = Managed real-time data streaming (process terabytes/day)

```
Producers → Kinesis Stream → Consumers (real-time)
           ├─ Retain data 24 hours
           ├─ Multiple consumers read same data
           ├─ Ordered per shard
           └─ Replay capability

Use:
✅ Real-time analytics
✅ Log processing (1000s events/sec)
✅ Anomaly detection
✅ Live dashboards
```

### Kinesis vs SQS vs SNS

```
SQS:
├─ Messages delivered once per consumer
├─ Messages deleted after consumed
├─ No replay
├─ Good for: Asynchronous tasks

SNS:
├─ Messages delivered to all subscribers
├─ Messages not retained
├─ No replay
├─ Good for: Notifications

Kinesis:
├─ Messages retained 24 hours
├─ Multiple consumers read same data
├─ Can replay entire stream
├─ Good for: Real-time processing
```

### Shards (Partitions)

```
Stream = Collection of shards

Each shard:
├─ 1,000 PUT records/sec
├─ 1 MB/sec throughput
├─ Ordered messages within shard
├─ Messages retained 24 hours

Example: 100,000 events/sec
└─ Need: 100,000 ÷ 1,000 = 100 shards
```

**Create stream**:
```bash
aws kinesis create-stream --stream-name my-stream --shard-count 5
# Creates 5 shards (5,000 records/sec capacity)

# Auto-scaling
aws application-autoscaling register-scalable-target \
  --service-namespace kinesis \
  --resource-id stream/my-stream:desiredReadCapacityUnits \
  --scalable-dimension kinesis:stream:DesiredReadCapacityUnits \
  --min-capacity 1 --max-capacity 100
```

### Putting Records (Producer)

```python
import boto3
import json
import time

kinesis = boto3.client('kinesis')
stream_name = 'my-stream'

# Put single record
response = kinesis.put_record(
    StreamName=stream_name,
    Data=json.dumps({'event': 'user_login', 'userId': 123}),
    PartitionKey='user123'  # Determines which shard
)

# PartitionKey:
# - Determines which shard receives record
# - Use user_id, device_id, etc. for even distribution
# - Same partition key = same shard = ordered processing

# Batch records (faster)
kinesis.put_records(
    StreamName=stream_name,
    Records=[
        {
            'Data': json.dumps({'event': 'click', 'userId': 1}),
            'PartitionKey': 'user1'
        },
        {
            'Data': json.dumps({'event': 'click', 'userId': 2}),
            'PartitionKey': 'user2'
        }
    ]
)
```

### Getting Records (Consumer)

```python
import boto3
import json
import time

kinesis = boto3.client('kinesis')
stream_name = 'my-stream'

# Get shard iterator
response = kinesis.describe_stream(StreamName=stream_name)
shard_id = response['StreamDescription']['Shards'][0]['ShardId']

iterator_response = kinesis.get_shard_iterator(
    StreamName=stream_name,
    ShardId=shard_id,
    ShardIteratorType='LATEST'  # Start from latest
    # Or: 'TRIM_HORIZON' = from oldest (replay)
    # Or: 'AT_TIMESTAMP' = from specific time
)

shard_iterator = iterator_response['ShardIterator']

# Consume records
while True:
    # Get records
    response = kinesis.get_records(ShardIterator=shard_iterator)
    
    for record in response['Records']:
        data = json.loads(record['Data'])
        print(f"Processing: {data}")
        # Process record...
    
    # Get next iterator
    shard_iterator = response['NextShardIterator']
    
    # Wait before polling again
    time.sleep(1)
```

### Kinesis with Lambda (Auto-scaling)

```
Lambda automatically scales with Kinesis stream

Setup:
1. Create Kinesis stream
2. Create Lambda function
3. Add Lambda as consumer
4. Lambda auto-invokes on new records
```

**Lambda handler**:
```python
def lambda_handler(event, context):
    # event contains Kinesis records
    for record in event['Records']:
        payload = json.loads(record['kinesis']['data'])
        print(f"Processing: {payload}")
        
        # Process...
    
    return {'statusCode': 200}
```

**Create Lambda consumer**:
```bash
aws lambda create-event-source-mapping \
  --event-source-arn arn:aws:kinesis:us-east-1:ACCOUNT:stream/my-stream \
  --function-name my-function \
  --enabled \
  --batch-size 100 \
  --starting-position LATEST
```

### Kinesis Data Analytics (Stream Processing)

```
Real-time processing of Kinesis streams

Use cases:
✅ Real-time dashboard
✅ Anomaly detection
✅ Stream aggregation
✅ Continuous analytics
```

**Example (SQL)**:
```sql
CREATE OR REPLACE STREAM "DESTINATION_SQL_STREAM" (
    user_id INT,
    event_count INT
);

CREATE OR REPLACE PUMP "PUMP_NAME" AS 
    SELECT STREAM 
        user_id,
        COUNT(*) as event_count
    FROM SOURCE_SQL_STREAM_001
    GROUP BY user_id, TUMBLE(ROWTIME, INTERVAL '1' MINUTE);

INSERT INTO "DESTINATION_SQL_STREAM" 
    SELECT * FROM "PUMP_NAME";
```

### Kinesis Pricing

```
On-demand mode:
- $0.40 per million records ingested
- $0.08 per million records retrieved

Provisioned mode:
- $0.36 per shard-hour = ~$260/shard/month
- $0.02 per million records

Example: 100 million records/month
- On-demand: (100M × $0.40/1M) + (100M × $0.08/1M) = $48
- Provisioned (1 shard): $260 (for 3.6B records)
- Use on-demand for < 9B records/month
```

---

## ACTIVEMQ (MESSAGE BROKER)

### What is ActiveMQ?

**ActiveMQ** = Open-source message broker (traditional enterprise messaging)

```
Features:
├─ JMS (Java Message Service) API
├─ Queue + Topic support
├─ Advanced routing rules
├─ Persistence to disk
├─ On-premises or AWS-hosted (managed service)

Use:
✅ Complex enterprise workflows
✅ Legacy system integration
✅ Advanced message routing
✅ Transaction support
```

### ActiveMQ vs AWS Native

```
SQS:
✅ Fully managed
✅ Serverless
✅ Simple
❌ Limited features

SNS:
✅ Fully managed
✅ Serverless
✅ Pub/Sub
❌ Limited routing

ActiveMQ:
✅ Advanced features (JMS, transactions, routing)
✅ Rich API
✅ Plugins available
❌ More operational overhead
❌ More expensive
```

### Managed ActiveMQ (AWS MQ)

```
AWS MQ = Managed ActiveMQ service

Setup:
aws mq create-broker \
  --broker-name my-broker \
  --engine-type ACTIVEMQ \
  --engine-version 5.15.15 \
  --host-instance-type mq.t2.micro \
  --publicly-accessible false \
  --user '{Username: admin, Password: MyPassword123!}'

Result: Fully managed ActiveMQ broker
```

### Queue vs Topic in ActiveMQ

```
Queue:
├─ Point-to-point
├─ One message = one consumer
├─ Persistent (survives broker restart)
└─ Similar to SQS

Topic:
├─ Pub/Sub
├─ One message = all subscribers
├─ Requires active subscribers (no persistence)
└─ Similar to SNS
```

### Message Routing (Advanced Feature)

```
ActiveMQ supports complex routing:

Example:
- Route customer.order → email, inventory, analytics
- Route customer.cancel → email, refund, inventory
- Route admin.* → ops_team

Routing rules (XML):
<bean class="org.apache.activemq.broker.region.CompositeDestinationFilter">
  <property name="forwardOnly" value="false"/>
  <property name="routingRules">
    <list>
      <bean class="org.apache.activemq.broker.region.routing.DestinationRoute">
        <property name="destination" value="customer.order"/>
        <property name="destinations">
          <list>
            <value>queue://email</value>
            <value>queue://inventory</value>
            <value>queue://analytics</value>
          </list>
        </property>
      </bean>
    </list>
  </property>
</bean>
```

### ActiveMQ Pricing

```
AWS MQ (managed):
- Single-AZ (t2.micro): ~$150/month
- Multi-AZ: ~$300/month
- +$0.10/GB storage
- +$0.02/hour for additional instances

vs Self-managed:
- EC2 instance: ~$30/month
- Operational overhead: High
- Availability: Your responsibility
```

---

## ARCHITECTURE PATTERNS

### Pattern 1: Simple Queue (Request-Response)

```
Client → SQS Queue → Worker → Process
         ↓
    Returns confirmation
```

**Use**: Async task processing, email sending, file uploads

```python
# Producer (API)
sqs.send_message(
    QueueUrl=queue_url,
    MessageBody=json.dumps({'task': 'send_email', 'email': 'user@example.com'})
)

# Consumer (Worker)
while True:
    messages = sqs.receive_message(QueueUrl=queue_url, MaxNumberOfMessages=10)
    for msg in messages.get('Messages', []):
        task = json.loads(msg['Body'])
        send_email(task['email'])
        sqs.delete_message(QueueUrl=queue_url, ReceiptHandle=msg['ReceiptHandle'])
```

### Pattern 2: Fan-Out (SNS + SQS)

```
Publisher → SNS Topic ─→ SQS Queue 1 → Consumer 1
              ├─→ SQS Queue 2 → Consumer 2
              └─→ SQS Queue 3 → Consumer 3
```

**Use**: Multi-step workflows, order processing, event distribution

```
Order placed:
1. SNS receives event
2. Fans out to:
   - email_queue (send confirmation)
   - inventory_queue (update stock)
   - analytics_queue (log event)
3. Each consumer processes independently
```

### Pattern 3: Real-time Stream

```
Producers → Kinesis Stream ─→ Lambda 1
              ├─→ Lambda 2
              └─→ Kinesis Analytics (dashboard)
```

**Use**: Real-time logs, metrics, dashboards, anomaly detection

```
100 web servers → Kinesis stream (5,000 events/sec)
↓
Lambda functions analyze in real-time
↓
Anomaly detected → Alert operations team
```

### Pattern 4: Dead Letter Queue (Retry)

```
Producer → Queue → Consumer ─→ DLQ (after 3 failures)
            ↓
         Retry logic
```

**Use**: Error handling, failure recovery, monitoring

```
Message flow:
1. Receive → Process → Success (delete)
2. Receive → Process → Fail → Back to queue (retry counter++)
3. Retry 3 times → Fail → Move to DLQ
4. Ops team reviews DLQ for debugging
```

---

## COMPARISON — WHEN TO USE

### Feature Comparison

| Feature | SQS | SNS | Kinesis | ActiveMQ |
|---------|-----|-----|---------|----------|
| **Throughput** | Unlimited | Unlimited | Per-shard | High |
| **Model** | Queue | Pub/Sub | Stream | Queue/Topic |
| **Retention** | 14 days | Immediate | 24 hours | Configurable |
| **Ordering** | Best-effort (FIFO) | No | Per-shard | Yes |
| **Latency** | Seconds | Instant | Milliseconds | Milliseconds |
| **Consumer type** | Pull | Push | Pull | Push/Pull |
| **Replay** | No | No | Yes (24h) | Configurable |
| **Complexity** | Simple | Simple | Medium | High |
| **Cost** | $ | $$ | $$ | $$$$ |

### Decision Tree

```
What do you need?

One-off async tasks?
├─ YES → SQS
└─ NO

Multiple subscribers?
├─ YES → SNS
└─ NO

Real-time stream processing?
├─ YES → Kinesis
└─ NO

Complex routing / advanced features?
├─ YES → ActiveMQ
└─ NO → SQS (default)
```

### Quick Choice Guide

| Use Case | Service | Why |
|----------|---------|-----|
| Email queue | SQS | Simple, cheap, reliable |
| Order notifications | SNS + SQS | Notify multiple systems |
| Real-time dashboard | Kinesis | High-throughput, replay |
| Log analysis | Kinesis + Lambda | Stream 1000s/sec |
| Batch jobs | SQS | Process in bulk |
| Legacy system integration | ActiveMQ | Enterprise features |
| Anomaly detection | Kinesis Analytics | Real-time aggregation |
| SMS/Email alerts | SNS | Push to multiple channels |

---

## PRACTICAL EXAMPLES

### Example 1: Order Processing (SNS + SQS)

```python
import boto3
import json

sns = boto3.client('sns')
sqs = boto3.client('sqs')

# Topic and queues
orders_topic_arn = 'arn:aws:sns:us-east-1:ACCOUNT:orders'
email_queue = 'https://sqs.us-east-1.amazonaws.com/ACCOUNT/order-email'
inventory_queue = 'https://sqs.us-east-1.amazonaws.com/ACCOUNT/order-inventory'
analytics_queue = 'https://sqs.us-east-1.amazonaws.com/ACCOUNT/order-analytics'

# 1. Order placed (publisher)
def place_order(order):
    sns.publish(
        TopicArn=orders_topic_arn,
        Subject='New Order',
        Message=json.dumps({
            'orderId': order['id'],
            'customerId': order['customer'],
            'amount': order['amount'],
            'timestamp': str(datetime.now())
        })
    )
    return {'status': 'order_queued'}

# 2. Email consumer
def consume_email():
    messages = sqs.receive_message(QueueUrl=email_queue, MaxNumberOfMessages=10)
    for msg in messages.get('Messages', []):
        order = json.loads(msg['Body'])
        send_email(order['customerId'], f"Order {order['orderId']} confirmed")
        sqs.delete_message(QueueUrl=email_queue, ReceiptHandle=msg['ReceiptHandle'])

# 3. Inventory consumer
def consume_inventory():
    messages = sqs.receive_message(QueueUrl=inventory_queue, MaxNumberOfMessages=10)
    for msg in messages.get('Messages', []):
        order = json.loads(msg['Body'])
        update_inventory(order['orderId'])
        sqs.delete_message(QueueUrl=inventory_queue, ReceiptHandle=msg['ReceiptHandle'])

# 4. Analytics consumer
def consume_analytics():
    messages = sqs.receive_message(QueueUrl=analytics_queue, MaxNumberOfMessages=100)
    for msg in messages.get('Messages', []):
        order = json.loads(msg['Body'])
        log_order_analytics(order)
        sqs.delete_message(QueueUrl=analytics_queue, ReceiptHandle=msg['ReceiptHandle'])
```

### Example 2: Real-Time Log Processing (Kinesis + Lambda)

```python
# Producer: Web server logs
import boto3

kinesis = boto3.client('kinesis')

def log_event(event_type, user_id, action):
    kinesis.put_record(
        StreamName='web-logs',
        Data=json.dumps({
            'event_type': event_type,
            'user_id': user_id,
            'action': action,
            'timestamp': time.time()
        }),
        PartitionKey=user_id  # Group by user
    )

# Consumer: Lambda function (real-time processing)
def lambda_handler(event, context):
    for record in event['Records']:
        log_entry = json.loads(record['kinesis']['data'])
        
        # Detect anomalies
        if log_entry['event_type'] == 'login_failed' and count_failures(log_entry['user_id']) > 5:
            alert_security_team(f"Possible brute force: {log_entry['user_id']}")
        
        # Update real-time dashboard
        update_dashboard(log_entry)
    
    return {'statusCode': 200}
```

### Example 3: Fan-Out with Message Filtering

```python
# Subscribe with filter policy
filter_policy = {
    "priority": ["urgent"],
    "department": ["sales", "support"]
}

subscription = sns.subscribe(
    TopicArn='arn:aws:sns:us-east-1:ACCOUNT:tickets',
    Protocol='sqs',
    Endpoint='arn:aws:sqs:us-east-1:ACCOUNT:urgent-tickets',
    Attributes={'FilterPolicy': json.dumps(filter_policy)}
)

# Publish message
sns.publish(
    TopicArn='arn:aws:sns:us-east-1:ACCOUNT:tickets',
    Message='Customer needs urgent support',
    MessageAttributes={
        'priority': {'StringValue': 'urgent', 'DataType': 'String'},
        'department': {'StringValue': 'sales', 'DataType': 'String'}
    }
)
# Only sent to urgent-tickets queue (matches filter)
```

---

## COST OPTIMIZATION

### SQS vs SNS + SQS

```
Scenario: 10M messages/month, 3 processing paths

Option 1: SQS only (3 queues)
- 10M messages sent to queue 1
- Need to poll each queue separately
- Cost: 10M × $0.40/1M × 3 = $12/month

Option 2: SNS + 3 SQS
- 10M messages to SNS topic
- Auto-fan-out to 3 SQS queues
- Cost: (10M × $0.50/1M) + (30M × $0.40/1M) = $17/month
- Benefit: Automatic fan-out, decoupling

Difference: $5/month premium for SNS (worth it!)
```

### Kinesis vs SQS at Scale

```
Scenario: 1 billion events/day

SQS approach:
- Cost: 1B × $0.40/1M = $400/month
- Problems: No replay, polling overhead

Kinesis approach:
- On-demand: 1B × $0.40/1M = $400/month
- Provisioned: 100 shards × $260 = $26,000/month
- Benefits: Replay, real-time, analytics
- Use on-demand pricing!
```

### Cost Optimization Tips

```
1. ✅ Use batch operations (cheaper per message)
2. ✅ Delete messages after processing (saves retention)
3. ✅ Use message filtering (SNS) to reduce processing
4. ✅ Long poll (SQS) to reduce requests
5. ✅ Choose Kinesis on-demand for variable load
6. ✅ Use SQS FIFO only if ordering required
7. ✅ Archive messages to S3 (cheaper long-term)
```

---

## DELIVERY GUARANTEES & ORDERING (SAP Critical)

### Message Delivery Semantics

```
Three levels of delivery guarantee:

At-most-once:
├─ Message delivered 0 or 1 times
├─ May be lost (no retry)
├─ Fastest, simplest
├─ Use for: Non-critical notifications, metrics
└─ AWS: SNS (without SQS subscriber, message gone if delivery fails)

At-least-once:
├─ Message delivered 1 or MORE times
├─ Never lost, but may be duplicated
├─ Consumer MUST handle duplicates (idempotency required)
├─ AWS services:
│  ├─ SQS Standard: At-least-once delivery
│  ├─ Kinesis: At-least-once per consumer
│  ├─ SNS → SQS: At-least-once
│  └─ EventBridge → targets: At-least-once
└─ Use for: Most applications (with idempotent consumers)

Exactly-once:
├─ Message delivered exactly 1 time
├─ No loss, no duplicates
├─ Most complex, highest latency
├─ AWS services:
│  ├─ SQS FIFO: Exactly-once processing (deduplication)
│  └─ Kinesis: NOT exactly-once (at-least-once by default)
├─ Kinesis + idempotent consumer = effectively exactly-once
└─ Use for: Financial transactions, inventory updates

Idempotency pattern (critical for at-least-once):
├─ What it means: Processing the same message twice = same result
├─ Example: "Set balance to $100" is idempotent
├─ Example: "Add $10 to balance" is NOT idempotent (doubles)
├─ Implementation:
│  ├─ Track processed message IDs (DynamoDB, Redis)
│  ├─ Check before processing: "Did I already process this?"
│  ├─ If yes → skip, acknowledge
│  └─ If no → process, record ID, acknowledge
└─ Cost: One extra read per message (DynamoDB: negligible)
```

### Ordering Guarantees

```
SQS Standard Queue:
├─ Ordering: Best-effort (mostly in order, NOT guaranteed)
├─ At large scale: Messages WILL arrive out of order
├─ Why: Distributed across multiple servers for throughput
└─ Use when: Order doesn't matter (email notifications, image resize)

SQS FIFO Queue:
├─ Ordering: Strict within message group
├─ MessageGroupId: "customer-123" → all messages for this customer in order
├─ Different groups: Processed in parallel (independent ordering)
├─ Throughput: 300 msg/sec per group, 3000 msg/sec per queue (batched)
├─ Exactly-once: Deduplication within 5-minute window
└─ Use when: Order matters per entity (order processing, state machines)

FIFO MessageGroupId patterns:
├─ One group per customer: "customer-123"
│  ├─ All that customer's orders processed in order
│  ├─ Different customers processed in parallel
│  └─ Scale: Thousands of customers = thousands of parallel streams
├─ One group per order: "order-456"
│  ├─ All events for that order in sequence
│  ├─ Different orders processed in parallel
│  └─ Use for: Order state machine (created → paid → shipped)
├─ Single group: "all"
│  ├─ Everything in strict global order
│  ├─ Throughput: Limited to 300 msg/sec
│  └─ Use only if truly need global ordering (rare)

Kinesis:
├─ Ordering: Strict within shard (partition key → shard mapping)
├─ Partition key: "device-id-123" → all events for this device in order
├─ Different shards: Processed in parallel
├─ Throughput: 1000 records/sec per shard, 1MB/sec per shard
├─ Resharding: Split/merge shards (order maintained within shard)
└─ Use when: High-volume ordered stream (IoT, clickstream, logs)

EventBridge:
├─ Ordering: NOT guaranteed
├─ Events may arrive out of order
├─ At-least-once delivery
└─ Use when: Event routing, not strict ordering

Exam scenario: "Process customer orders in sequence"
├─ Answer: SQS FIFO with MessageGroupId = customer_id
├─ NOT: SQS Standard (order not guaranteed)
├─ NOT: Kinesis (overkill for simple ordering)
├─ UNLESS: >3000 orders/sec → then Kinesis with partition key

Exam scenario: "Process 100k events/sec in order per device"
├─ Answer: Kinesis with partition key = device_id
├─ NOT: SQS FIFO (3000 msg/sec limit)
├─ Shards needed: 100k / 1000 = 100 shards
```

---

## FAILURE MODES & ERROR HANDLING

### Dead Letter Queues (DLQ)

```
What: Queue that catches messages that fail processing N times

SQS DLQ:
├─ After maxReceiveCount failures → message moves to DLQ
├─ DLQ is a separate SQS queue (Standard or FIFO)
├─ You monitor DLQ for stuck messages
├─ Replay: Move messages from DLQ back to source queue
├─ DLQ redrive: AWS Console feature (one-click replay)

Configuration:
├─ maxReceiveCount: 3-5 (how many retries before DLQ)
├─ DLQ retention: 14 days (maximum)
├─ Alarm: CloudWatch alarm on DLQ message count > 0
└─ Processing: Lambda or manual investigation

SNS DLQ:
├─ For failed deliveries to subscriptions
├─ Each subscription can have its own DLQ
├─ Use for: HTTP endpoint down, Lambda throttled
└─ Messages that couldn't be delivered go to DLQ

Kinesis error handling:
├─ No built-in DLQ (different model)
├─ Consumer failure: Checkpoint not advanced, records re-read
├─ Poison pill: One bad record blocks entire shard
├─ Solution:
│  ├─ bisectBatchOnFunctionError: Split batch, isolate bad record
│  ├─ maxRetryAttempts: Limit retries per record
│  ├─ onFailure destination: Send failed records to SQS/SNS
│  └─ Skip bad records after N retries
└─ Lambda event source: Configure all of the above
```

### Failure Patterns

```
Pattern 1: Consumer too slow
├─ Symptom: Messages pile up, age increases
├─ Cause: Consumer can't keep up with producer
├─ Detection: CloudWatch ApproximateAgeOfOldestMessage increasing
├─ Fix: Scale consumers (more Lambda concurrency, more ECS tasks)
├─ Fix: Increase batch size (process more per invocation)
└─ Fix: Optimize processing logic

Pattern 2: Poison pill (unprocessable message)
├─ Symptom: Same message received repeatedly, never processed
├─ Cause: Message format invalid or processing always fails
├─ Detection: maxReceiveCount exceeded, message in DLQ
├─ Fix: DLQ captures it, investigate manually
├─ Prevention: Validate messages at producer side
└─ Prevention: Set maxReceiveCount low (3-5)

Pattern 3: Thundering herd (burst after outage)
├─ Symptom: Consumer recovers, processes huge backlog, overwhelms DB
├─ Cause: Queue built up during outage, all processed at once
├─ Fix: Set Lambda reserved concurrency (limit parallel processing)
├─ Fix: Use SQS batch window (batch messages before invoking)
└─ Fix: Rate limiting in consumer logic

Pattern 4: Message ordering violation
├─ Symptom: Events processed out of order (created before paid)
├─ Cause: Using SQS Standard (no ordering guarantee)
├─ Fix: Switch to SQS FIFO with MessageGroupId
├─ OR: Add sequence number, consumer reorders
└─ OR: Use Kinesis with partition key

Pattern 5: Duplicate processing
├─ Symptom: Customer charged twice, email sent twice
├─ Cause: At-least-once delivery (message received twice)
├─ Fix: Idempotent consumer (check if already processed)
├─ Implementation: Store processed message IDs in DynamoDB
└─ TTL: Auto-expire processed IDs after retention period
```

---

## COST MODEL COMPARISON (SAP)

### Detailed Cost Analysis

```
Scenario: Process 10 million messages/day

SQS Standard:
├─ 10M messages × $0.40/million = $4/day
├─ Monthly: ~$120/month
├─ Plus: Lambda invocations (~$2/month)
├─ Total: ~$122/month
├─ Scaling: Automatic, no limit
└─ Best for: Simple async tasks, variable load

SQS FIFO:
├─ 10M messages × $0.50/million = $5/day
├─ Monthly: ~$150/month
├─ Plus: Lambda invocations (~$2/month)
├─ Total: ~$152/month
├─ Scaling: 3000 msg/sec limit (batched)
└─ Best for: Ordered processing, exactly-once

Kinesis Data Streams (provisioned):
├─ Shards needed: 10M/day ÷ 86400 = ~116 msg/sec → 1 shard
├─ 1 shard × $0.015/hour × 730h = $10.95/month
├─ PUT units: 10M × $0.014/million = $0.14/month
├─ Extended retention (7 days): +$0.023/shard/hour = $16.79
├─ Total: ~$28/month
├─ But: If you need 1000 msg/sec bursts → need more shards
└─ Best for: High-throughput, replay needed, analytics

Kinesis Data Streams (on-demand):
├─ $0.080 per GB ingested
├─ $0.040 per GB retrieved
├─ 10M messages × 1KB = 10GB/day
├─ Ingestion: 10GB × 30 × $0.08 = $24/month
├─ Retrieval: 10GB × 30 × $0.04 = $12/month
├─ Total: ~$36/month
├─ No shard management
└─ Best for: Variable load, don't want to manage shards

EventBridge:
├─ 10M events × $1.00/million = $10/day
├─ Monthly: ~$300/month
├─ More expensive per message
├─ But: Built-in filtering, routing, schema registry
├─ No consumer infrastructure needed (direct to Lambda/SQS/etc.)
└─ Best for: Event routing with complex rules, cross-account

SNS:
├─ 10M notifications × $0.50/million = $5/day
├─ Monthly: ~$150/month
├─ Plus subscriber costs (SQS, Lambda, HTTP)
├─ Fan-out: One message → N subscribers at same cost
└─ Best for: Pub/sub pattern, multiple consumers

Cost comparison summary:
├─ Cheapest: Kinesis provisioned (~$28/month for 10M msg/day)
├─ Simplest: SQS Standard (~$122/month)
├─ Ordered: SQS FIFO (~$152/month)
├─ Routing: EventBridge (~$300/month but includes routing logic)
├─ Fan-out: SNS + SQS (~$150 + per-subscriber SQS costs)

Decision by cost priority:
├─ Budget-critical: Kinesis (if technical team can manage)
├─ Simple + cheap: SQS Standard
├─ Need ordering: SQS FIFO (slight premium over Standard)
├─ Need routing: EventBridge (premium but reduces custom code)
└─ Need fan-out: SNS (cheapest for 1-to-many)
```

### EventBridge vs SNS vs SQS Decision

```
"When do I use which?"

Use SQS when:
├─ Point-to-point (one producer → one consumer)
├─ Buffering between services
├─ Rate limiting (consumer controls pace)
├─ Retry with DLQ
└─ Example: Order processing queue

Use SNS when:
├─ One-to-many (one event → multiple consumers)
├─ Fan-out pattern
├─ Push notification (email, SMS, HTTP)
├─ Message filtering (each subscriber gets subset)
└─ Example: Order placed → email + inventory + analytics

Use EventBridge when:
├─ Complex routing rules (content-based)
├─ Cross-account event sharing
├─ Schema registry (track event formats)
├─ Scheduled events (cron-like)
├─ Third-party integrations (Zendesk, Datadog, etc.)
├─ Archive + replay capability
└─ Example: Multi-service event bus with filtering

Use Kinesis when:
├─ High throughput (>1000 events/sec sustained)
├─ Need replay (re-process historical events)
├─ Ordered within partition
├─ Real-time analytics
├─ Multiple consumers reading same stream
└─ Example: Clickstream analytics, IoT sensor data

Combined patterns:
├─ SNS + SQS: Fan-out with buffering
├─ EventBridge + SQS: Routed events with rate limiting
├─ Kinesis + Lambda: Stream processing with auto-scaling
├─ EventBridge + Step Functions: Complex event-driven workflows
└─ SNS + Lambda: Simple event processing with filtering
```

---

## AWS LAMBDA (Serverless Compute — SAA Critical, ~15% of Exam)

### What Is Lambda

```
Lambda = Run code WITHOUT managing servers

Traditional: Write code → Deploy to EC2 → Manage server → Pay 24/7
Lambda:      Write code → Upload to Lambda → AWS runs it → Pay per invocation

Key properties:
├─ No servers to manage (AWS handles everything)
├─ Auto-scales: 0 to thousands of concurrent executions
├─ Pay per request + compute duration (not idle time)
├─ Supports: Python, Node.js, Java, Go, .NET, Ruby, custom runtime
├─ Max execution: 15 minutes per invocation
├─ Max memory: 10,240 MB (scales CPU proportionally)
├─ Max package size: 50 MB (zipped), 250 MB (unzipped), 10 GB (container)
└─ Stateless: Each invocation is independent (no local state between calls)
```

### Lambda Execution Model

```
Invocation types:

Synchronous (request-response):
├─ Caller waits for result
├─ API Gateway → Lambda → Response to user
├─ ALB → Lambda → Response
├─ SDK invoke (RequestResponse)
└─ Errors returned to caller

Asynchronous (fire-and-forget):
├─ Caller doesn't wait
├─ S3 event → Lambda (S3 doesn't wait for result)
├─ SNS → Lambda
├─ EventBridge → Lambda
├─ Built-in retry: 2 retries on failure
├─ DLQ/destination for failed events
└─ Errors handled by retry + DLQ

Event source mapping (stream/queue polling):
├─ Lambda polls SQS, Kinesis, DynamoDB Streams
├─ Batch processing (up to 10,000 records per batch)
├─ Lambda manages the polling (you don't)
├─ Concurrency: Scales with number of shards/queues
└─ Error: Entire batch retried (or bisect on failure)
```

### Lambda Concurrency & Scaling

```
Concurrency = Number of Lambda instances running simultaneously

Default: 1,000 concurrent executions per region (soft limit, can increase)

Scaling behavior:
├─ Request arrives → Lambda checks for warm instance
├─ Warm instance available → Reuse (fast, no cold start)
├─ No warm instance → Cold start (initialize new instance)
├─ Cold start time: 100ms-10s (depends on runtime, package size, VPC)
└─ After invocation → Instance stays warm for ~5-15 minutes

Cold start causes:
├─ First invocation (no warm instances exist)
├─ Scaling up (all warm instances busy)
├─ After idle period (warm instances recycled)
├─ VPC-attached Lambda (ENI creation adds 1-10s — improved with Hyperplane)
└─ Java/C# (.NET): Slower cold start than Python/Node.js

Cold start mitigation:
├─ Provisioned Concurrency: Pre-warm N instances (always ready)
│  ├─ Cost: Pay for provisioned even when idle
│  ├─ Use for: Latency-sensitive APIs, predictable traffic
│  └─ Can auto-scale provisioned concurrency on schedule
├─ SnapStart (Java only): Snapshot initialized state → faster cold start
├─ Keep package small: Fewer dependencies = faster init
├─ Avoid VPC unless needed: VPC adds cold start overhead
└─ Use Python/Node.js: Fastest cold start runtimes

Reserved Concurrency:
├─ Guarantees N instances available for this function
├─ Also LIMITS this function to N (prevents consuming all account concurrency)
├─ Use for: Critical function that must always have capacity
├─ AND: Throttle function that shouldn't consume too much
└─ Cost: Free (just a configuration setting)

Exam scenario: "Lambda function intermittently slow (first request)"
├─ Cause: Cold start
├─ Fix: Provisioned Concurrency (guaranteed warm instances)
├─ NOT: Increase memory (doesn't fix cold start)
├─ NOT: Increase timeout (doesn't fix cold start, just waits longer)
```

### Lambda Common Patterns

```
Pattern 1: API Backend
├─ API Gateway → Lambda → DynamoDB
├─ Serverless REST/HTTP API
├─ Auto-scales to any traffic level
├─ Pay per request (zero cost when idle)
└─ SAA most-tested Lambda pattern

Pattern 2: Event Processing
├─ S3 upload → Lambda → Process file → Store result
├─ Image resize, video transcode, PDF generation
├─ Scales with upload volume
└─ No servers to manage

Pattern 3: Stream Processing
├─ Kinesis/DynamoDB Streams → Lambda → Transform → Store
├─ Real-time data processing
├─ Lambda polls stream automatically
└─ Batch size configurable

Pattern 4: Scheduled Tasks (Cron)
├─ EventBridge Schedule → Lambda → Run task
├─ Cleanup jobs, report generation, health checks
├─ No EC2 running 24/7 for a 5-minute job
└─ Cost: Fraction of a cent per execution

Pattern 5: Orchestration
├─ Step Functions → Lambda A → Lambda B → Lambda C
├─ Complex workflows with branching, retries, error handling
├─ Visual workflow designer
└─ Each step is a separate Lambda function

Lambda limits (exam-tested):
├─ Timeout: 15 minutes max
├─ Memory: 128 MB to 10,240 MB
├─ /tmp storage: 512 MB (configurable to 10 GB)
├─ Environment variables: 4 KB total
├─ Concurrent executions: 1,000 default (adjustable)
├─ Deployment package: 50 MB zipped, 250 MB unzipped
├─ Container image: 10 GB
└─ If workload exceeds these → NOT Lambda (use ECS/EC2)
```

### Lambda Pricing

```
Free tier: 1M requests + 400,000 GB-seconds per month (generous)

Pricing:
├─ $0.20 per 1M requests
├─ $0.0000166667 per GB-second (compute duration)
├─ Provisioned Concurrency: $0.0000041667 per GB-second (pre-warmed)
└─ Arm64 (Graviton): 20% cheaper compute

Example: API with 10M requests/month, 200ms avg, 256MB memory
├─ Requests: 10M × $0.20/1M = $2.00
├─ Compute: 10M × 0.2s × 0.25GB × $0.0000166667 = $8.33
├─ Total: ~$10.33/month
├─ Same on EC2 (t3.small, 24/7): ~$15/month
└─ Lambda wins when traffic is variable (zero cost when idle)

When Lambda is cheaper:
├─ Variable/spiky traffic (idle periods = $0)
├─ <1M requests/day
├─ Short executions (<1 second average)
└─ Startup/small projects (free tier covers most)

When EC2 is cheaper:
├─ Steady high traffic 24/7
├─ Long-running processes (>15 minutes)
├─ Heavy compute (GPU, sustained CPU)
└─ With Reserved Instances (70% discount)
```

### Lambda Layers & VPC Configuration (SAP)

```
Lambda Layers:
├─ What: Shared code/libraries packaged separately from function
├─ Why: Don't duplicate libraries in every function's zip
├─ Example: numpy, pandas → Package as Layer → Reuse across all functions
├─ Max 5 layers per function
├─ Max 250 MB total unzipped (function + all layers)
├─ Versioned: Layer v1, v2 (functions reference specific version)
├─ Sharing: Layers can be shared across accounts (or public)
└─ Exam: "Share common libraries across Lambda functions" = Layers

Lambda in VPC:
├─ Why: Lambda needs to access resources in private VPC (RDS, ElastiCache)
├─ Default: Lambda runs outside VPC (can reach internet, not VPC resources)
├─ VPC-attached: Lambda creates ENI in your VPC subnet
├─ Consequence: Lambda CANNOT reach internet unless VPC has NAT Gateway
├─ Cold start: Historically slow (+10s), now fast with Hyperplane ENIs
├─ Setup: Specify VPC, subnets (2+ for HA), security group
└─ Cost: No extra charge for VPC, but need NAT if internet access needed

Exam trap: "Lambda in VPC can't reach S3"
├─ Cause: VPC-attached Lambda has no internet route
├─ Fix 1: NAT Gateway (adds cost, but Lambda can reach anything)
├─ Fix 2: S3 Gateway VPC Endpoint (free, private, faster)
├─ Exam default: VPC Endpoint for S3/DynamoDB, NAT for internet

Lambda function URL:
├─ Built-in HTTPS endpoint (no API Gateway needed)
├─ Simpler + cheaper for single-function APIs
├─ Auth: IAM or none (public)
├─ No features of API Gateway (no throttling, caching, auth)
└─ Use for: Webhooks, simple APIs, internal tools
```

---

## API GATEWAY (SAA Critical)

### What Is API Gateway

```
API Gateway = Managed service that creates, publishes, and manages APIs

What it does:
├─ Receives HTTP requests from clients
├─ Routes to backend (Lambda, EC2, any HTTP endpoint)
├─ Handles: Authentication, throttling, caching, CORS, request validation
├─ Returns response to client
└─ Fully managed (no servers, auto-scales)

API types:
├─ REST API: Full-featured, most common
│  ├─ Request validation, transformation
│  ├─ Caching, usage plans, API keys
│  ├─ WAF integration
│  └─ Cost: $3.50 per million requests + data transfer
├─ HTTP API: Simpler, cheaper, faster
│  ├─ Fewer features (no caching, no request transformation)
│  ├─ JWT authorizer built-in
│  ├─ 60% cheaper than REST API
│  └─ Cost: $1.00 per million requests
└─ WebSocket API: Real-time bidirectional
   ├─ Chat, gaming, real-time dashboards
   ├─ Persistent connections
   └─ Cost: $1.00 per million messages

Exam default: HTTP API unless question needs REST API features

Authentication options:
├─ IAM: AWS Signature V4 (service-to-service)
├─ Cognito User Pools: End-user auth (JWT tokens)
├─ Lambda Authorizer: Custom auth logic (token validation, OAuth)
├─ API Keys: Simple key-based access (not for security, for usage tracking)
└─ Exam trap: API Keys are NOT a security mechanism (easily leaked)

Throttling:
├─ Default: 10,000 requests/second per region
├─ Per-method throttling: Limit specific endpoints
├─ Usage plans + API keys: Per-customer rate limits
├─ 429 Too Many Requests: Returned when throttled
└─ Exam scenario: "API overwhelmed" → Enable throttling
```

---

## STEP FUNCTIONS (Workflow Orchestration)

### What Are Step Functions

```
Step Functions = Visual workflow engine for coordinating multiple AWS services

Problem it solves:
├─ Lambda A must run, then Lambda B, then Lambda C
├─ If B fails, retry 3 times, then notify
├─ If B succeeds, run C and D in parallel
├─ Track state across all steps
├─ WITHOUT: Custom retry/state code in every Lambda
└─ WITH Step Functions: Define the workflow visually, AWS handles the rest

State types:
├─ Task: Call a service (Lambda, ECS, DynamoDB, SQS, etc.)
├─ Choice: Branch based on condition (if/else)
├─ Parallel: Run multiple branches simultaneously
├─ Wait: Pause for time duration or timestamp
├─ Map: Loop over array (process each item)
├─ Pass: Transform data
├─ Succeed/Fail: End workflow with result

Workflow types:
├─ Standard: Up to 1 year duration, exactly-once, $0.025 per 1,000 transitions
├─ Express: Up to 5 minutes, at-least-once, $0.00001667 per GB-second
└─ Express is 10-50x cheaper for high-volume, short workflows

Common patterns:
├─ Order processing: Validate → Charge → Ship → Notify
├─ Data pipeline: Extract → Transform → Load → Validate
├─ Human approval: Submit → Wait for approval → Process or reject
├─ Error handling: Try → Catch → Retry → Alert on final failure
└─ Fan-out: Process list of items in parallel, aggregate results

Exam scenario: "Need to coordinate multiple Lambda functions with error handling"
├─ Answer: Step Functions
├─ NOT: Lambda calling Lambda (anti-pattern, loses error handling)
├─ NOT: SQS between Lambdas (no branching/parallel/state tracking)

Exam scenario: "Process 10,000 images, each through 3 Lambda functions"
├─ Answer: Step Functions Map state (parallel processing)
├─ Express workflow (short, high-volume)
```

---

## BEST PRACTICES

```
1. ✅ Always use Dead Letter Queue for error handling
2. ✅ Set appropriate visibility timeout (process time + buffer)
3. ✅ Use message filtering (SNS) to reduce subscribers
4. ✅ Enable CloudTrail logging (audit messages)
5. ✅ Implement idempotency (duplicate handling)
6. ✅ Monitor queue depth (CloudWatch)
7. ✅ Set alarms on DLQ depth (failures)
8. ✅ Use Kinesis for high-volume real-time
9. ✅ Long poll SQS (reduce API calls)
10. ✅ Implement exponential backoff on retries
```

### Idempotent Processing

```python
# Problem: Same message processed twice (network retry)
# Solution: Track message IDs (idempotency key)

processed_ids = set()

def process_message(message_id, data):
    if message_id in processed_ids:
        print("Already processed, skipping")
        return
    
    # Process...
    processed_ids.add(message_id)

# Store in database for persistence:
# Redis: SETEX idempotency_key 86400 1
# DynamoDB: PutItem with TTL
```

### Exponential Backoff

```python
import time

def retry_with_backoff(func, max_retries=5):
    for attempt in range(max_retries):
        try:
            return func()
        except Exception as e:
            if attempt == max_retries - 1:
                raise
            
            # Wait: 1s, 2s, 4s, 8s, 16s
            wait_time = 2 ** attempt
            print(f"Retry in {wait_time}s...")
            time.sleep(wait_time)

# Usage
retry_with_backoff(lambda: process_expensive_operation())
```

---

## MONITORING & ALERTS

### CloudWatch Metrics

```bash
# Monitor SQS queue depth
aws cloudwatch get-metric-statistics \
  --namespace AWS/SQS \
  --metric-name ApproximateNumberOfMessagesVisible \
  --dimensions Name=QueueName,Value=my-queue \
  --start-time 2024-10-20T00:00:00Z \
  --end-time 2024-10-28T00:00:00Z \
  --period 3600 \
  --statistics Average

# Monitor Kinesis iterator age
aws cloudwatch get-metric-statistics \
  --namespace AWS/Kinesis \
  --metric-name GetRecords.IteratorAgeMilliseconds \
  --dimensions Name=StreamName,Value=my-stream

# Alert on DLQ messages
aws cloudwatch put-metric-alarm \
  --alarm-name dlq-messages-high \
  --metric-name ApproximateNumberOfMessagesVisible \
  --namespace AWS/SQS \
  --dimensions Name=QueueName,Value=my-dlq \
  --comparison-operator GreaterThanThreshold \
  --threshold 100 \
  --alarm-actions arn:aws:sns:us-east-1:ACCOUNT:alerts
```

