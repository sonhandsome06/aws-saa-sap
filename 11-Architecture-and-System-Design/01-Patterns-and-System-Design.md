# AWS Solution Architect Patterns — Advanced Architecture Guide

> **Notion tip:** Type /table of contents at the top of this page to get a clickable outline of all sections.

---

## FUNDAMENTAL CONCEPTS — ARCHITECTURE PATTERNS

### What Is a Solutions Architect?

```
A Solutions Architect designs HOW to build systems on AWS.
Not just "which service?" but "how do services fit together?"

The job is TRADE-OFF analysis:
├─ Cost vs Performance: Cheaper or faster?
├─ Simplicity vs Flexibility: Quick launch or future-proof?
├─ Security vs Usability: Locked down or easy access?
├─ Reliability vs Cost: Multi-region or save money?
└─ Every architecture is a set of trade-offs — the exam tests
   whether you pick the RIGHT trade-off for the given scenario.
```

### How to Think About Architecture Patterns

```
A pattern is a REUSABLE SOLUTION to a common problem.

Pattern categories in AWS:

1. Event Processing — "Something happened, now react"
   ├─ Problem: Components need to communicate without tight coupling
   ├─ Tools: SQS, SNS, EventBridge, Kinesis, Step Functions
   └─ Example: Order placed → process payment → send email → update inventory

2. Caching — "Don't compute the same thing twice"
   ├─ Problem: Database/API calls are slow and expensive
   ├─ Tools: CloudFront, ElastiCache, DAX, API Gateway cache
   └─ Example: Product page → cache in Redis → serve from memory (1ms vs 50ms)

3. Security at the Edge — "Stop bad traffic before it reaches your app"
   ├─ Problem: DDoS, bots, SQL injection, unauthorized access
   ├─ Tools: WAF, Shield, CloudFront, Security Groups
   └─ Example: Block IPs from specific countries, rate-limit API calls

4. High Availability — "Keep running when things fail"
   ├─ Problem: Servers crash, AZs fail, regions go down
   ├─ Tools: ELB, ASG, Multi-AZ, Route53 failover
   └─ Example: Web app survives AZ failure with zero downtime

5. Data Processing — "Transform and analyze large volumes"
   ├─ Problem: Millions of events/records to process efficiently
   ├─ Tools: Kinesis, Glue, EMR, Athena, Redshift
   └─ Example: 1M clickstream events/sec → real-time dashboard

6. Microservices — "Split monolith into independent services"
   ├─ Problem: Monolith is hard to scale, deploy, and maintain
   ├─ Tools: ECS, EKS, Lambda, API Gateway, App Mesh
   └─ Example: Auth service + Payment service + Catalog service (independent)

The SAP exam doesn't ask "what does SQS do?" — it asks
"which combination of services solves THIS business problem
with THESE constraints at the LOWEST cost?"
```

---

## EVENT PROCESSING

### What is Event Processing?

```
Event-driven architecture:
├─ Component A emits event
├─ Event published (SQS, SNS, Kinesis, EventBridge)
├─ Component B listens and reacts
├─ Decoupled, scalable, async

Examples:
├─ Order placed → Payment processed → Email sent
├─ File uploaded → Image resized → Thumbnail created
├─ User signed up → Welcome email → Analytics recorded
└─ Database changed → Cache invalidated
```

### Event Processing Services

```
SQS (Queue):
├─ Point-to-point (one message = one consumer)
├─ Pull model (consumer asks)
├─ FIFO (exactly-once) or Standard (at-least-once)
├─ Up to 14 days retention
└─ $0.40 per million requests

SNS (Topic):
├─ Pub/Sub (one message = many subscribers)
├─ Push model (SNS sends)
├─ Multiple subscriber types (email, SMS, SQS, Lambda)
├─ No retention
└─ $0.50 per million published

Kinesis (Stream):
├─ Real-time high-throughput (1M+ events/sec)
├─ Multiple consumers, same data
├─ 24-hour retention (replay capable)
├─ ~$0.40/million records (on-demand)
└─ Ordered per shard

EventBridge (Event Bus):
├─ Rule-based routing
├─ Cross-service integration (200+ targets)
├─ Event schema registry
├─ $0.35 per million events
└─ Good for: Multi-service orchestration
```

### Event Processing Patterns

```
Pattern 1: Fan-Out (SNS + SQS)
Publisher → SNS Topic ─→ SQS Queue 1 → Consumer 1
                    ├─→ SQS Queue 2 → Consumer 2
                    └─→ Lambda → Consumer 3

Use: Order placed → Email, inventory, analytics

Pattern 2: Stream Processing (Kinesis)
Producers → Kinesis Stream ─→ Lambda 1 (real-time alerts)
                          ├─→ Lambda 2 (aggregation)
                          └─→ Kinesis Analytics (dashboard)

Use: Real-time metrics, anomaly detection

Pattern 3: Event Sourcing (DynamoDB Streams)
DynamoDB → Stream → Lambda → Update cache, trigger workflow

Use: Audit trail, CQRS pattern

Pattern 4: Orchestration (Step Functions)
Lambda 1 → Step Function ─→ Lambda 2 (if success)
                       └─→ Lambda 3 (if failure)

Use: Complex workflows, retries, error handling
```

### Building Event Processor

```python
import json
import boto3

sqs = boto3.client('sqs')
lambda_client = boto3.client('lambda')

def process_events():
    """Poll SQS, process events, trigger workflow"""
    
    # 1. Poll for messages
    response = sqs.receive_message(
        QueueUrl='https://sqs.us-east-1.amazonaws.com/ACCOUNT/orders',
        MaxNumberOfMessages=10,
        WaitTimeSeconds=20  # Long poll
    )
    
    for message in response.get('Messages', []):
        try:
            event = json.loads(message['Body'])
            
            # 2. Process event
            order_id = event['orderId']
            user_id = event['userId']
            total = event['total']
            
            print(f"Processing order {order_id}")
            
            # 3. Trigger workflow (Step Functions)
            lambda_client.invoke(
                FunctionName='ProcessOrderWorkflow',
                InvocationType='Event',  # Async
                Payload=json.dumps(event)
            )
            
            # 4. Delete message (mark as processed)
            sqs.delete_message(
                QueueUrl='https://sqs.us-east-1.amazonaws.com/ACCOUNT/orders',
                ReceiptHandle=message['ReceiptHandle']
            )
            
            print(f"Order {order_id} queued for processing")
            
        except Exception as e:
            print(f"Error processing message: {e}")
            # Don't delete = retry (visibility timeout)

if __name__ == '__main__':
    process_events()
```

### Event-Driven Workflow

```
Step Functions workflow for complex event processing:

OrderPlace Event
    ↓
[Validate Order] (Lambda)
    ├─→ Invalid: Send error email, end
    └─→ Valid
       ↓
[Process Payment] (Lambda)
    ├─→ Failed: Retry 3x, then refund
    └─→ Success
       ↓
[Update Inventory] (Lambda)
    ├─→ Out of stock: Cancel, refund
    └─→ Success
       ↓
[Send Confirmation] (Lambda)
    ↓
[Done]

Cost:
├─ Transitions: $0.000025 per transition
├─ 1M transitions/month = $25
└─ Very cheap for orchestration
```

---

## CACHING STRATEGIES

### Caching Layers

```
Multiple layers:

Layer 1: Client cache (browser, app)
├─ HTTP cache headers
├─ Expires, Cache-Control
└─ 1-24 hours

Layer 2: CDN cache (CloudFront)
├─ Edge locations (600+)
├─ TTL: 1 min - 1 year
└─ Reduces origin load 80-90%

Layer 3: Application cache (ElastiCache)
├─ Redis/Memcached
├─ In-memory (fast)
├─ TTL: 1 min - 1 day
└─ Reduces database hits 90%+

Layer 4: Database optimization
├─ Indexes
├─ Query optimization
├─ Read replicas
└─ Last resort (slowest)
```

### Cache Invalidation

```
Problem: Cache becomes stale

Strategies:

1. Time-based (TTL)
   ├─ Automatic expiration
   ├─ Good for: Non-critical data
   ├─ TTL: 5 min - 1 hour
   └─ Risk: Serving stale data

2. Event-based (on-demand)
   ├─ Update cache when data changes
   ├─ Good for: Critical data
   ├─ Method: Lambda on DynamoDB change
   └─ Risk: Cache miss if not updated

3. Versioned keys
   ├─ Cache key includes version
   ├─ Old version auto-expires (TTL)
   ├─ New version served immediately
   └─ Example: /profile-v1, /profile-v2

4. LRU (Least Recently Used)
   ├─ Remove least used items
   ├─ Automatic in Redis cluster mode
   └─ Good for: Limited memory

Recommended: Combination (TTL + event-based)
```

### Caching Patterns

```
Pattern 1: Cache-Aside (Lazy Loading)
1. Check cache
2. If miss: Query database
3. Store in cache
4. Return to user

Good for: Read-heavy, optional caching

Code:
```python
def get_user(user_id):
    # Check cache
    cached = cache.get(f'user:{user_id}')
    if cached:
        return json.loads(cached)
    
    # Cache miss, query DB
    user = db.query('SELECT * FROM users WHERE id = ?', user_id)
    
    # Store in cache (1 hour TTL)
    cache.setex(f'user:{user_id}', 3600, json.dumps(user))
    
    return user
```

Pattern 2: Write-Through
1. Update database
2. Update cache
3. Return to user

Good for: Write-heavy, critical consistency

Code:
```python
def update_user(user_id, data):
    # Update database
    db.execute('UPDATE users SET ... WHERE id = ?', user_id, data)
    
    # Update cache
    cache.set(f'user:{user_id}', json.dumps(data))
    
    return data
```

Pattern 3: Write-Behind (Write-Back)
1. Write to cache
2. Return immediately
3. Async write to database (batch)

Good for: High-throughput writes, accepting temporary inconsistency

Pattern 4: Refresh-Ahead
1. Monitor TTL
2. If approaching expiration: Refresh from database
3. Extend TTL

Good for: Predictable access patterns
```

### ElastiCache Redis

```
Redis cluster modes:

Disabled (single-threaded):
├─ Single primary + replicas
├─ All writes to primary
├─ Replicas for reads/failover
├─ Max 6.2 TB per node

Enabled (sharded):
├─ Multiple shards
├─ Each shard: primary + replicas
├─ Writes distributed
├─ Scales to 3.55 TB × 500 = petabytes!

Pricing (cache.t3.medium, 3.26 GB):
├─ Disabled: ~$0.103/hour = $75/month
├─ Enabled: ~$0.155/hour = $113/month (per shard)
```

**Redis operations**:
```python
import redis

cache = redis.Redis(host='redis-endpoint.amazonaws.com', port=6379)

# String
cache.set('key', 'value', ex=3600)  # TTL 1 hour
value = cache.get('key')

# Hash (for objects)
cache.hset('user:123', mapping={'name': 'Alice', 'age': 30})
user = cache.hgetall('user:123')

# List (queue)
cache.rpush('queue', 'task1', 'task2', 'task3')
task = cache.lpop('queue')  # FIFO

# Set (unique items)
cache.sadd('tags', 'python', 'aws', 'redis')
cache.smembers('tags')

# Sorted Set (leaderboard)
cache.zadd('leaderboard', {'alice': 1500, 'bob': 1200, 'charlie': 1800})
cache.zrange('leaderboard', 0, -1, withscores=True)  # All scores

# Pub/Sub
publisher = cache.pubsub()
publisher.subscribe('notifications')  # Listen for events
```

### Caching Best Practices

```
1. ✅ Cache read-heavy data (80% reads, 20% writes)
2. ✅ Don't cache:
   - Rapidly changing data
   - Small objects (overhead > benefit)
   - Complex queries (cache results instead)
3. ✅ Use TTL (auto-expiration)
4. ✅ Monitor cache hit ratio (aim for 80%+)
5. ✅ Implement cache warming (pre-populate)
6. ✅ Use DAX for DynamoDB (transparent caching)
7. ✅ ElastiCache for RDS (10-100x faster)
8. ✅ CloudFront for static content (global)
9. ✅ Implement cache bypass for admins (always fresh)
10. ✅ Monitor memory usage (eviction policy)
```

---

## IP BLOCKING & SECURITY

### IP Blocking Methods

```
Layer 1: WAF (Web Application Firewall)
├─ IP whitelist/blacklist
├─ CloudFront, ALB, API Gateway
├─ $5/month + $1/rule/month
└─ Good for: Application-level blocking

Layer 2: Security Group
├─ Inbound rules restrict IPs
├─ EC2-level filtering
├─ Free
└─ Good for: Instance-level blocking

Layer 3: NACL (Network ACL)
├─ Subnet-level blocking
├─ Stateless rules
├─ Free
└─Good for: Subnet-wide blocking (rare)

Layer 4: Shield (DDoS Protection)
├─ Automatic DDoS mitigation
├─ Built-in (free) or Advanced ($3k/month)
└─ Good for: DDoS attacks
```

### WAF IP Blocking

```bash
# Create IP set
aws wafv2 create-ip-set \
  --name blocked-ips \
  --scope REGIONAL \
  --ip-address-version IPV4 \
  --addresses ["203.0.113.0/24", "198.51.100.5/32"]

# Create WAF rule
aws wafv2 create-web-acl \
  --name block-ips-waf \
  --scope REGIONAL \
  --default-action Allow={} \
  --rules file://waf-rules.json

# waf-rules.json:
[
  {
    "Name": "BlockBadIPs",
    "Priority": 1,
    "Action": {"Block": {}},
    "Statement": {
      "IPSetReferenceStatement": {
        "Arn": "arn:aws:wafv2:us-east-1:ACCOUNT:regional/ipset/blocked-ips/..."
      }
    },
    "VisibilityConfig": {
      "SampledRequestsEnabled": true,
      "CloudWatchMetricsEnabled": true,
      "MetricName": "BlockBadIPs"
    }
  }
]

# Associate with ALB
aws wafv2 associate-web-acl \
  --web-acl-arn arn:aws:wafv2:us-east-1:ACCOUNT:regional/webacl/block-ips-waf/... \
  --resource-arn arn:aws:elasticloadbalancing:us-east-1:ACCOUNT:loadbalancer/app/my-alb/...
```

### Security Group IP Blocking

```bash
# Deny specific IP (using explicit deny)
aws ec2 authorize-security-group-ingress \
  --group-id sg-12345678 \
  --protocol tcp \
  --port 443 \
  --cidr 203.0.113.5/32 \
  --rule-action Deny  # ← Explicit deny (if supported)

# Alternative: Only allow good IPs (whitelist)
aws ec2 authorize-security-group-ingress \
  --group-id sg-12345678 \
  --protocol tcp \
  --port 443 \
  --cidr 203.0.113.0/24  # Only this range

# Remove rule
aws ec2 revoke-security-group-ingress \
  --group-id sg-12345678 \
  --protocol tcp \
  --port 443 \
  --cidr 203.0.113.0/24
```

### Geo-Blocking

```
Scenario: Block traffic from specific countries

WAF Geo-blocking:
```bash
aws wafv2 create-web-acl \
  --rules file://geo-block.json

# geo-block.json:
[
  {
    "Name": "GeoBlockRule",
    "Priority": 1,
    "Action": {"Block": {}},
    "Statement": {
      "GeoMatchStatement": {
        "CountryCodes": ["CN", "RU", "KP"]  # Block these countries
      }
    },
    "VisibilityConfig": {
      "SampledRequestsEnabled": true,
      "CloudWatchMetricsEnabled": true,
      "MetricName": "GeoBlockRule"
    }
  }
]
```

CloudFront geo-restriction:
```bash
aws cloudfront create-distribution \
  --restrictions file://geo-restriction.json

# geo-restriction.json:
{
  "Restriction": {
    "RestrictionType": "blacklist",
    "Locations": {
      "Quantity": 3,
      "Items": ["CN", "RU", "KP"]
    }
  }
}
```

---

## HIGH PERFORMANCE COMPUTING

### HPC Services

```
HPC Use Cases:
├─ Machine learning (training models on massive data)
├─ Scientific simulations
├─ Financial modeling
├─ Weather forecasting
├─ Big data analytics

AWS HPC Stack:

Compute:
├─ EC2 GPU instances (p3, p4, g4, g5)
├─ Graviton processors
├─ Spot instances (70% discount)
└─ Infiniband networking (low latency)

Storage:
├─ FSx for Lustre (high-performance file system)
├─ EBS io2 (IOPS-optimized)
├─ S3 (data lake)

Networking:
├─ VPC with placement groups
├─ Enhanced networking (10-100 Gbps)
├─ Direct Connect (private, low-latency)
```

### GPU Instance Types

```
P-Series (GPU compute):
├─ p3.2xlarge: 1 GPU, 8 vCPU, $3.06/hour
├─ p3.8xlarge: 4 GPU, 32 vCPU, $12.24/hour
├─ p4d.24xlarge: 8 GPU, 96 vCPU, $32.77/hour (latest)
└─ Use: Deep learning, training

G-Series (Graphics/Gaming):
├─ g4dn.xlarge: 1 GPU, 4 vCPU, $0.526/hour
├─ g4dn.12xlarge: 4 GPU, 48 vCPU, $7.48/hour
└─ Use: Inference, graphics

T-Series (Inference):
├─ t4 GPU
├─ Lower cost than P/G
└─ Use: Real-time inference

Graviton (CPU-only):
├─ c7g.metal: 64 vCPU, $2.19/hour
├─ Cheaper than Intel/AMD
├─ 20% better price/performance
```

### HPC Optimization

```
1. Cluster Placement Group
   ├─ Low latency (10-100 Gbps)
   ├─ Same AZ
   └─ Good for: Tightly coupled HPC

2. Distributed ML Training
   ├─ SageMaker for managed training
   ├─ Custom training with distributed frameworks
   └─ Auto-scale compute

3. Spot Instances (70% savings)
   ├─ Spare capacity (can be interrupted)
   ├─ Checkpoints for resuming
   └─ Good for: Fault-tolerant workloads

4. FSx for Lustre (High-performance FS)
   ├─ 100 GB/s throughput
   ├─ Auto-link to S3
   └─ Good for: ML training data

5. AWS Batch (Job Scheduling)
   ├─ Submit batch jobs
   ├─ Auto-scale compute
   ├─ Orchestrate workflows
   └─ Good for: Large-scale simulations
```

### HPC Architecture

```
Machine Learning Training Pipeline:

1. Data preparation (EMR, Lambda)
   └─ Clean, normalize data
   └─ Store in S3

2. Data transfer (DataSync or Snowball)
   └─ Move to FSx Lustre

3. Training (EC2 GPU or SageMaker)
   ├─ p4d.24xlarge with 8 GPUs
   ├─ Distributed training (multiple GPUs/instances)
   ├─ Checkpoints to S3
   └─ Train model

4. Evaluation
   ├─ Validate accuracy
   └─ Hyperparameter tuning

5. Deployment
   ├─ Save model to S3
   ├─ Deploy to SageMaker endpoint or EC2
   └─ Inference at scale

Cost:
├─ p4d.24xlarge: $32.77/hour = $23,800/month
├─ Training time: 100 hours = $3,277
├─ Storage + data transfer: ~$500
├─ Total: ~$3,800 for one training run

ROI:
├─ Trained model value >> $3,800
├─ Can reuse model forever
└─ Incremental training cheaper
```

---

## EC2 INSTANCE HIGH AVAILABILITY

### Single Instance Failures

```
Failure scenarios:

1. Instance crashes
   ├─ Detected by health checks (< 1 min)
   ├─ ASG terminates, launches new
   └─ RTO: 1-2 minutes

2. AZ failure
   ├─ All instances in AZ unavailable
   ├─ ASG launches in different AZ
   └─ RTO: 2-5 minutes

3. Network partition
   ├─ Instance can't communicate
   ├─ Assumed dead, terminated
   └─ RTO: 1-2 minutes

4. Hardware failure
   ├─ AWS detects, migrates instance
   ├─ Automatic (transparent)
   └─ RTO: < 1 minute
```

### Auto Scaling for HA

```
Auto Scaling Group (ASG):
├─ Maintains desired capacity
├─ Launches replacement if instance fails
├─ Distributes across AZs
├─ Scales up/down on demand
└─ High availability built-in

Configuration:
```bash
# Create launch template
aws ec2 create-launch-template \
  --launch-template-name web-server \
  --version-description "Version 1" \
  --launch-template-data '{
    "ImageId": "ami-1234567",
    "InstanceType": "t3.medium",
    "KeyName": "my-key",
    "SecurityGroupIds": ["sg-12345678"],
    "UserData": "IyEvYmluL2Jhc2gKZWNobyBcImhlbGxvXCI="  # base64 encoded
  }'

# Create ASG (HA across AZs)
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name web-asg \
  --launch-template LaunchTemplateName=web-server,Version=$Latest \
  --min-size 3 \
  --max-size 10 \
  --desired-capacity 3 \
  --availability-zones us-east-1a us-east-1b us-east-1c \
  --health-check-type ELB \
  --health-check-grace-period 300 \
  --termination-policies OldestInstance

# Attach load balancer
aws autoscaling attach-load-balancers \
  --auto-scaling-group-name web-asg \
  --load-balancer-names my-elb

# Result: 3 instances, distributed across 3 AZs, auto-replaced on failure
```

### Health Checks

```
Health check types:

EC2 (default):
├─ Instance status (system/instance checks)
├─ Interval: 30 seconds
├─ Failure detection: 2 checks = terminate
├─ RTO: 1 minute

ELB (recommended):
├─ Application-level (HTTP 200)
├─ Interval: 30 seconds
├─ Failure detection: 2 checks = terminate
├─ Good for: Application-level HA

Custom (CloudWatch):
├─ Custom metrics (CPU, memory, etc.)
├─ Interval: 60 seconds
├─ Failure detection: 3 checks = terminate
└─ Good for: Business logic checks

Grace period:
├─ First 300 seconds: Don't mark unhealthy
├─ Allows application startup time
└─ Prevents cascading failures
```

### Rolling Updates (Zero Downtime)

```
Problem: Update instance without downtime

Solution: Rolling update via ASG

Process:
1. New launch template version
2. ASG terminates 1 old instance
3. ASG launches 1 new instance
4. Wait for health check (pass)
5. Repeat until all updated

Configuration:
```bash
# Update launch template
aws ec2 create-launch-template-version \
  --launch-template-id lt-12345678 \
  --source-version 1 \
  --launch-template-data '{
    "ImageId": "ami-new-version"
  }'

# Version 2 created, but ASG still using version 1

# Update ASG to new version
aws autoscaling update-auto-scaling-group \
  --auto-scaling-group-name web-asg \
  --launch-template LaunchTemplateName=web-server,Version=2

# Start instance refresh (rolling update)
aws autoscaling start-instance-refresh \
  --auto-scaling-group-name web-asg \
  --preferences '{
    "MinHealthyPercentage": 90,
    "InstanceWarmupSeconds": 300
  }'

# Result:
# Instance 1: terminated, replaced with new version
# Wait 300 sec for startup
# Instance 2: terminated, replaced
# Instance 3: terminated, replaced
# All updated, zero downtime!
```

### Multi-AZ Deployment

```
Architecture:

          Route 53 (DNS)
                ↓
         Application Load Balancer
          ↙        ↓        ↖
       
AZ-1 (us-east-1a):  AZ-2 (us-east-1b):  AZ-3 (us-east-1c):
├─ EC2-1            ├─ EC2-3            ├─ EC2-5
├─ EC2-2            ├─ EC2-4            └─ EC2-6
└─ ASG (min 2)      └─ ASG (min 2)      └─ ASG (min 2)

Benefits:
├─ If AZ-1 fails: EC2-1, 2 terminated + replaced in AZ-2 or 3
├─ If EC2-1 crashes: Replaced in same/different AZ
└─ Always >= min capacity running

Availability:
├─ Single instance: ~99.9% (0.1% downtime = ~43 min/year)
├─ 2 instances, same AZ: ~99.99% (0.01% = 4 min/year)
├─ 3 instances, 3 AZs: ~99.9999% (0.0001% = 26 sec/year)
```

---

## ADVANCED PATTERNS

### Circuit Breaker Pattern

```
Problem: Cascading failure (Service A → B → C all fail)

Solution: Circuit Breaker

States:
1. CLOSED (normal)
   ├─ Requests pass through
   └─ Failures tracked

2. OPEN (failing)
   ├─ Requests fail immediately (no timeout)
   └─ Protects downstream service

3. HALF-OPEN (recovery)
   ├─ Allow limited requests
   └─ If pass: CLOSED, if fail: OPEN

Implementation (Lambda):
```python
import time
from datetime import datetime, timedelta

class CircuitBreaker:
    def __init__(self, failure_threshold=5, timeout=60):
        self.failure_threshold = failure_threshold
        self.timeout = timeout
        self.failures = 0
        self.last_failure = None
        self.state = 'CLOSED'  # CLOSED, OPEN, HALF_OPEN
    
    def call(self, func, *args, **kwargs):
        if self.state == 'OPEN':
            if datetime.now() - self.last_failure > timedelta(seconds=self.timeout):
                self.state = 'HALF_OPEN'
            else:
                raise Exception('Circuit breaker is OPEN')
        
        try:
            result = func(*args, **kwargs)
            self.on_success()
            return result
        except Exception as e:
            self.on_failure()
            raise e
    
    def on_success(self):
        self.failures = 0
        self.state = 'CLOSED'
    
    def on_failure(self):
        self.failures += 1
        self.last_failure = datetime.now()
        if self.failures >= self.failure_threshold:
            self.state = 'OPEN'

# Usage
breaker = CircuitBreaker()

def call_payment_api():
    return breaker.call(requests.post, 'https://payment-api.com/charge')

try:
    result = call_payment_api()
except Exception as e:
    print(f"Payment failed: {e}")
    # Fallback: queue for later retry
```

### Bulkhead Pattern

```
Problem: One slow component brings down entire system

Solution: Bulkhead (isolation)

Implementation (thread pools):

Regular (shared pool):
├─ 10 threads total
├─ API: uses 5, Processing: uses 5
├─ If API slow: Processing starved

Bulkhead (isolated pools):
├─ API pool: 6 threads (won't starve processing)
├─ Processing pool: 4 threads (independent)
└─ If API slow: Processing unaffected

Code:
```python
from concurrent.futures import ThreadPoolExecutor

# Bulkhead: separate thread pools
api_executor = ThreadPoolExecutor(max_workers=6, thread_name_prefix='api-')
processor_executor = ThreadPoolExecutor(max_workers=4, thread_name_prefix='processor-')

def handle_api_request():
    # Uses api_executor pool
    api_executor.submit(call_external_service)

def process_data():
    # Uses processor_executor pool
    processor_executor.submit(expensive_computation)

# If call_external_service slow: 6 threads busy, but processor_executor unaffected
```

### Retry with Exponential Backoff

```
Problem: Transient failures (network blip, temporary service downtime)

Solution: Retry with backoff

Backoff:
├─ Attempt 1: Immediate
├─ Attempt 2: Wait 1 second
├─ Attempt 3: Wait 2 seconds
├─ Attempt 4: Wait 4 seconds
├─ Attempt 5: Wait 8 seconds
├─ Attempt 6: Wait 16 seconds
└─ Total: 31 seconds

Implementation:
```python
import time
import random

def retry_with_backoff(func, max_retries=5):
    for attempt in range(max_retries):
        try:
            return func()
        except Exception as e:
            if attempt == max_retries - 1:
                raise  # Last attempt, fail
            
            # Exponential backoff + jitter
            wait_time = (2 ** attempt) + random.uniform(0, 1)
            print(f"Attempt {attempt + 1} failed, retry in {wait_time:.2f}s")
            time.sleep(wait_time)

# Usage
def call_api():
    return requests.get('https://api.example.com/data')

result = retry_with_backoff(call_api)
```

---

## PRACTICAL EXAMPLES

### Example 1: Real-time Event Processing Pipeline

```
Architecture:

IoT Devices (1000s sensors) 
    ↓
Kinesis Data Streams (real-time ingestion)
    ├─ Shard 1: 1000 records/sec
    └─ Shard 2: 1000 records/sec
    ↓
Lambda (consuming from Kinesis)
    ├─ Anomaly detection (ML model)
    ├─ Aggregation (1-minute windows)
    └─ Cache updates (ElastiCache)
    ↓
SNS (alerts on anomalies)
    ├─ Email to ops team
    ├─ PagerDuty trigger
    └─ CloudWatch metric
    ↓
DynamoDB (store events)
    └─ Time-series data

Latency:
├─ Sensor → Kinesis: 1 sec
├─ Lambda processing: 100-500 ms
├─ Alert sent: 1-5 sec
└─ Total: 2-7 seconds (near real-time)

Cost:
├─ Kinesis (2 shards): 2 × $0.36/day = $21.60/month
├─ Lambda: 2M invocations/month × $0.20/1M = $0.40/month
├─ ElastiCache (t3.small): $27/month
├─ DynamoDB (on-demand): ~$50/month
└─ Total: ~$99/month
```

### Example 2: Multi-Region Active-Active with Caching

```
Architecture:

User in US → Route 53 (latency-based) → us-east-1 ALB
User in EU → Route 53 (latency-based) → eu-west-1 ALB

Each region:
├─ ALB (load balancer)
├─ ASG (3 instances, 99.99% HA)
├─ ElastiCache Redis (session + cache)
├─ Aurora (multi-master replication)
└─ CloudFront (static content)

Data flow:
1. User request → Route 53 (picks nearest region)
2. ALB distributes across 3 instances
3. App checks ElastiCache (cache hit, return in 1ms)
4. If cache miss: Query Aurora (read replica local)
5. Store in cache for next user
6. Static assets via CloudFront (global edge)

Availability:
├─ Single instance fails: Replaced in < 1 min
├─ Entire region fails: Traffic goes to other region < 30 sec
└─ Overall: 99.99% availability (4 min downtime/year)

Cost:
├─ Per region: $5,000-10,000/month
├─ 2 regions: $10,000-20,000/month
├─ Data replication: ~$500/month
└─ Total: ~$20,500/month

vs single region:
├─ Cost: $5,000-10,000/month
├─ Trade-off: Availability (99.9% vs 99.99%)
└─ Justification: $10k/month worth 43 min/year downtime prevention
```

### Example 3: Cost-Optimized ML Training with HA

```
Scenario: Train ML model daily, tolerant to interruptions

Solution: Spot instances + checkpoints

Architecture:
1. SageMaker Job (managed training)
2. p3.8xlarge Spot instance (70% discount: $3.67/hour vs $12.24)
3. Training script with checkpoints every 5 minutes
4. Interruption → resume from checkpoint
5. Results saved to S3

Cost:
├─ On-demand: $12.24/hour × 100 hours = $1,224
├─ Spot: $3.67/hour × 100 hours = $367 (70% savings!)
├─ Annual: $367 × 365 = $133,955 saved!

Implementation:
```python
import sagemaker
from sagemaker.tensorflow import TensorFlow

estimator = TensorFlow(
    entry_point='train.py',
    instance_type='ml.p3.8xlarge',
    instance_count=1,
    use_spot_instances=True,
    max_wait=3600,  # Wait up to 1 hour for spot
    max_run=86400,  # Max job time
    framework_version='2.10',
    py_version='py39',
    script_mode=True
)

estimator.fit('s3://my-bucket/training-data')

# Training script handles interruption gracefully
# Checkpoints saved every epoch
# If interrupted, new spot instance resumes
```

---

## COMPARISON & DECISION TREES

### Event Processing Decision Tree

```
What's your use case?

Simple async task (email, resize image)?
├─ YES → SQS (simple, cheap)
└─ NO

Multiple systems need to know (order → email, inventory, analytics)?
├─ YES → SNS + SQS (fan-out)
└─ NO

Real-time stream (1000+ events/sec, need ordering)?
├─ YES → Kinesis (stream processing)
└─ NO

Complex workflow (payment → inventory → shipping)?
├─ YES → Step Functions (orchestration)
└─ NO

Cross-service event routing (200+ targets)?
├─ YES → EventBridge (rule-based)
└─ NO

Default → SQS (simplest, cheapest)
```

### Caching Decision Tree

```
What needs caching?

User sessions?
├─ YES → ElastiCache (1ms latency)
└─ NO

Database queries (frequently repeated)?
├─ YES → ElastiCache (Redis/Memcached)
└─ NO

Static website content?
├─ YES → CloudFront (global, cheap)
└─ NO

API responses (cacheable)?
├─ YES → CloudFront + Cache-Control headers
└─ NO

Database-level caching?
├─ YES → DAX for DynamoDB, ElastiCache for RDS
└─ NO

App-level caching?
├─ YES → In-memory cache (Redis)
└─ NO

Default → No caching (unless performance issue)
```

---

## WELL-ARCHITECTED FRAMEWORK MAPPING (SAP Critical)

### Six Pillars Applied to Architecture Decisions

```
Every architecture decision involves trade-offs across pillars.
SAP exam tests your ability to identify the RIGHT trade-off.

Pillar 1: Operational Excellence
├─ Question: "Can we operate this in production?"
├─ Favors: Managed services, automation, IaC
├─ Trade-off: Managed services cost more but reduce ops burden
├─ Example: Aurora Serverless vs self-managed MySQL on EC2
│  ├─ Aurora: Higher cost, zero patching, auto-scaling
│  └─ EC2 MySQL: Lower cost, YOU patch, YOU scale
├─ Exam signal: "Reduce operational overhead" → managed service

Pillar 2: Security
├─ Question: "Is this secure by default?"
├─ Favors: Encryption everywhere, least privilege, private networking
├─ Trade-off: Security controls add latency and complexity
├─ Example: VPC endpoints vs NAT Gateway
│  ├─ VPC endpoint: More secure (no internet), per-service setup
│  └─ NAT Gateway: Simpler, but traffic traverses internet
├─ Exam signal: "Sensitive data", "compliance" → encrypt + private

Pillar 3: Reliability
├─ Question: "Will this survive failures?"
├─ Favors: Multi-AZ, auto-recovery, health checks, circuit breakers
├─ Trade-off: Reliability costs money (redundant resources)
├─ Example: RDS Single-AZ vs Multi-AZ
│  ├─ Multi-AZ: 2x DB cost, automatic failover
│  └─ Single-AZ: Cheaper, manual recovery, downtime
├─ Exam signal: "Highly available", "minimal downtime" → Multi-AZ

Pillar 4: Performance Efficiency
├─ Question: "Is this the right resource for the workload?"
├─ Favors: Right-sizing, caching, CDN, read replicas
├─ Trade-off: Performance optimization requires monitoring + tuning
├─ Example: EC2 on-demand vs Graviton instances
│  ├─ Graviton: 20% cheaper, 40% better perf/$ for many workloads
│  └─ x86: Broader software compatibility
├─ Exam signal: "Improve performance", "reduce latency" → cache + CDN

Pillar 5: Cost Optimization
├─ Question: "Are we spending wisely?"
├─ Favors: Right-sizing, Reserved/Savings Plans, serverless, spot
├─ Trade-off: Cost savings often reduce flexibility or add complexity
├─ Example: On-Demand vs Reserved vs Spot
│  ├─ On-Demand: Flexible, expensive
│  ├─ Reserved: 30-72% savings, 1-3 year commitment
│  └─ Spot: 60-90% savings, can be interrupted
├─ Exam signal: "Cost-effective", "minimize cost" → reserved + spot

Pillar 6: Sustainability
├─ Question: "Are we minimizing environmental impact?"
├─ Favors: Right-sizing, serverless, efficient regions
├─ Trade-off: Minimal — sustainability often aligns with cost
├─ Example: Over-provisioned EC2 vs Auto Scaling
│  ├─ Over-provisioned: Wastes compute, energy, money
│  └─ Auto Scaling: Uses only what's needed
├─ Exam signal: "Environmental", "carbon footprint" → serverless + right-size
```

### Pillar Trade-off Matrix

```
Common exam trade-offs (pick TWO pillars, choose one):

Security vs Performance:
├─ Encryption adds latency (~1-5% overhead)
├─ VPN/PrivateLink adds network hops
├─ Exam default: Security wins (unless question says "latency-critical")
└─ Pattern: Encrypt everything, optimize later

Reliability vs Cost:
├─ Multi-AZ doubles infrastructure cost
├─ Multi-region triples cost
├─ Exam default: Match to business requirement
│  ├─ "Mission-critical" → reliability wins (Multi-AZ/region)
│  └─ "Development environment" → cost wins (single AZ)
└─ Pattern: Prod = Multi-AZ minimum, Dev = single AZ

Performance vs Cost:
├─ Bigger instances = more performance = more money
├─ Caching reduces DB load but adds component
├─ Exam default: Use caching first (cheapest perf gain)
└─ Pattern: CloudFront + ElastiCache before scaling up

Operational Excellence vs Cost:
├─ Managed services (RDS, Fargate) cost more than DIY
├─ But: DIY requires ops team, on-call, patching
├─ Exam default: Managed services (reduces total cost of ownership)
└─ Pattern: Favor managed unless cost constraints are explicit

When exam gives conflicting requirements:
├─ Read the question for the PRIORITY signal word
├─ "Most cost-effective" → Cost pillar wins
├─ "Most secure" → Security pillar wins
├─ "Highest availability" → Reliability pillar wins
├─ "Best performance" → Performance pillar wins
├─ "Least operational overhead" → Operational Excellence wins
└─ If two signals: Usually one is a constraint, one is the goal
```

### SAP Scenario Walkthroughs

```
Scenario 1: Global SaaS Application
Requirements: Low latency worldwide, 99.99% uptime,
handle 10M users, GDPR compliance for EU data

Architecture:
├─ Compute: ECS Fargate (managed, auto-scaling)
├─ Database: DynamoDB Global Tables (multi-region, low latency)
├─ Caching: ElastiCache Global Datastore + CloudFront
├─ DNS: Route53 latency-based routing
├─ EU compliance: Dedicated EU region, data stays in eu-west-1
├─ Monitoring: CloudWatch + X-Ray across regions

Trade-offs applied:
├─ Reliability > Cost (99.99% requires multi-region = expensive)
├─ Performance > Simplicity (caching + CDN + latency routing)
├─ Security > Performance (GDPR = data residency constraint)
└─ Operational Excellence: Fargate (no servers to manage)

Scenario 2: Financial Trading Platform
Requirements: <10ms latency, zero data loss (RPO=0),
audit trail, encryption, 50k transactions/sec

Architecture:
├─ Compute: EC2 cluster placement group (lowest latency)
├─ Database: Aurora Multi-AZ (RPO=0 synchronous)
├─ Caching: ElastiCache Redis (sub-millisecond reads)
├─ Messaging: Kinesis (ordered stream, replay capability)
├─ Audit: CloudTrail + DynamoDB (immutable log)
├─ Network: Enhanced Networking, jumbo frames

Trade-offs applied:
├─ Performance > Cost (placement group, big instances)
├─ Reliability > Simplicity (RPO=0 requires synchronous replication)
├─ Security > Performance (encryption mandatory, slight overhead)
└─ NOT serverless: Lambda cold starts violate <10ms requirement

Scenario 3: Startup MVP (Budget-Constrained)
Requirements: <$500/month, deploy fast, handle 10k users,
can tolerate 1 hour downtime

Architecture:
├─ Compute: Lambda + API Gateway (pay per request)
├─ Database: DynamoDB on-demand (pay per request)
├─ Frontend: S3 + CloudFront (static hosting)
├─ Auth: Cognito (managed, free tier)
├─ Monitoring: CloudWatch basic (free tier)

Trade-offs applied:
├─ Cost > Reliability (single region, no Multi-AZ DB)
├─ Operational Excellence > Control (all serverless/managed)
├─ Simplicity > Performance (Lambda cold starts acceptable)
└─ Scale-up path: Add Multi-AZ, caching, CDN as revenue grows

Scenario 4: Healthcare Data Platform
Requirements: HIPAA compliance, PHI encryption, audit logging,
multi-tenant, disaster recovery

Architecture:
├─ Compute: ECS Fargate in private subnets
├─ Database: Aurora encrypted (KMS CMK), Multi-AZ
├─ Storage: S3 with SSE-KMS, Object Lock for retention
├─ Network: VPC endpoints (no internet for data path)
├─ Auth: Cognito + IAM roles (tenant isolation)
├─ Audit: CloudTrail Organization trail + Config rules
├─ DR: Aurora Global DB (cross-region, RPO <1 sec)
├─ Compliance: Config conformance pack (HIPAA)

Trade-offs applied:
├─ Security > Everything (HIPAA is non-negotiable)
├─ Reliability > Cost (PHI loss = legal liability)
├─ Compliance drives architecture (not performance or cost)
└─ BAA signed with AWS before any work begins

Scenario 5: Real-time Analytics Pipeline
Requirements: Ingest 1M events/sec, process in <5 sec,
dashboard refresh every 10 sec, 30-day retention

Architecture:
├─ Ingestion: Kinesis Data Streams (1M events/sec)
├─ Processing: Kinesis Data Analytics (Flink) or Lambda
├─ Storage: S3 (raw events), DynamoDB (aggregated results)
├─ Dashboard: OpenSearch (Kibana) or QuickSight
├─ Buffering: Kinesis Data Firehose → S3 (batch for cold storage)
├─ Replay: Kinesis 7-day retention (re-process if logic changes)

Trade-offs applied:
├─ Performance > Cost (Kinesis at scale is expensive)
├─ Reliability: Kinesis multi-AZ by default
├─ Operational Excellence: Managed services (no Kafka/Spark ops)
└─ Why not SQS: No replay, no ordering guarantee at this scale
```

---

## AWS ML & AI SERVICES (SAP — Know What They Do)

### Machine Learning Service Map

```
You don't need to know ML theory for SAP.
You need to know WHICH SERVICE for WHICH USE CASE.

Pre-built AI services (no ML expertise needed):
├─ Rekognition: Image and video analysis
│  ├─ Face detection, object recognition, content moderation
│  ├─ Use for: Photo tagging, security cameras, age verification
│  └─ Exam: "Detect inappropriate content in images" = Rekognition
├─ Transcribe: Speech to text
│  ├─ Audio/video → Text transcript
│  └─ Exam: "Transcribe call center recordings" = Transcribe
├─ Polly: Text to speech
│  ├─ Text → Natural-sounding audio
│  └─ Exam: "Read articles aloud" = Polly
├─ Translate: Language translation
│  └─ Exam: "Translate user reviews to English" = Translate
├─ Comprehend: Natural language processing (NLP)
│  ├─ Sentiment analysis, entity extraction, topic modeling
│  └─ Exam: "Analyze customer feedback sentiment" = Comprehend
├─ Textract: Document text extraction (OCR)
│  ├─ Forms, tables, handwriting
│  └─ Exam: "Extract data from scanned invoices" = Textract
├─ Lex: Chatbot engine (powers Alexa)
│  └─ Exam: "Build a conversational chatbot" = Lex
├─ Personalize: Recommendation engine
│  └─ Exam: "Product recommendations like Amazon.com" = Personalize
├─ Forecast: Time-series forecasting
│  └─ Exam: "Predict future sales" = Forecast
└─ Kendra: Intelligent search (enterprise)
   └─ Exam: "Search across company documents" = Kendra

Custom ML (need data science expertise):
├─ SageMaker: Full ML platform
│  ├─ Build, train, deploy custom ML models
│  ├─ Notebook instances, training jobs, endpoints
│  ├─ Built-in algorithms + custom code
│  ├─ Cost: Instance-based (training + hosting)
│  └─ Exam: "Train custom ML model" = SageMaker
└─ Bedrock: Foundation models (generative AI)
   ├─ Access: Claude, Llama, Titan, and others
   ├─ No training needed (prompt-based)
   └─ Exam: "Add generative AI to application" = Bedrock

Exam principle: Use pre-built services FIRST
├─ "Detect faces" → Rekognition (not custom SageMaker model)
├─ "Transcribe audio" → Transcribe (not custom)
├─ "Custom fraud detection model on proprietary data" → SageMaker
└─ Pre-built = cheaper, faster, no ML expertise required
```

---

## NETWORKING ADVANCED PATTERNS (SAP)

### Transit Gateway Advanced Routing

```
Transit Gateway is the HUB for multi-VPC networking.
SAP tests advanced TGW patterns:

Pattern 1: Shared Services VPC
├─ One VPC with shared services (AD, DNS, monitoring)
├─ All other VPCs route to shared VPC via TGW
├─ TGW route table: Shared services VPC → all attachments
└─ Benefit: Deploy shared services once, available everywhere

Pattern 2: Network Segmentation
├─ Production VPCs: Can only reach prod + shared services
├─ Dev VPCs: Can only reach dev + shared services
├─ No dev-to-prod communication (TGW route tables isolate)
├─ TGW: Multiple route tables with different associations
└─ Exam: "Isolate environments while sharing services" = TGW segmentation

Pattern 3: Inspection VPC
├─ All VPC-to-VPC traffic routed through inspection VPC
├─ AWS Network Firewall in inspection VPC
├─ Stateful inspection, IDS/IPS, domain filtering
├─ TGW appliance mode: Ensures symmetric routing
└─ Exam: "Inspect all inter-VPC traffic" = TGW + Network Firewall

AWS Network Firewall vs WAF vs Security Groups:
├─ Security Groups: Instance-level, Layer 4 (TCP/UDP/port)
├─ NACLs: Subnet-level, Layer 4, stateless
├─ WAF: Layer 7 (HTTP), on ALB/CloudFront/API Gateway
│  ├─ SQL injection, XSS, rate limiting, geo-blocking
│  └─ Exam: "Block SQL injection attacks" = WAF
├─ Network Firewall: VPC-level, Layer 3-7
│  ├─ Stateful inspection, domain filtering, IDS/IPS
│  ├─ Suricata-compatible rules
│  └─ Exam: "Inspect all network traffic in VPC" = Network Firewall
└─ Shield: DDoS protection
   ├─ Standard: Free, automatic L3/L4 protection
   ├─ Advanced: $3,000/month, DRT team, cost protection
   └─ Exam: "DDoS protection" = Shield (Standard free, Advanced for critical)
```

### EBS Deep Dive (SAA Critical)

```
EBS volume types (must memorize for exam):

gp3 (General Purpose SSD) — DEFAULT CHOICE:
├─ IOPS: 3,000 baseline, up to 16,000 (configurable independently)
├─ Throughput: 125 MB/s baseline, up to 1,000 MB/s
├─ Size: 1 GB - 16 TB
├─ Cost: $0.08/GB/month
├─ IOPS NOT tied to size (unlike gp2)
└─ Use for: Boot volumes, dev/test, most workloads

gp2 (older General Purpose SSD):
├─ IOPS: 3 per GB (100 IOPS minimum, 16,000 max)
├─ Burst: Up to 3,000 IOPS (using I/O credits)
├─ 100GB volume = 300 IOPS, 1TB = 3,000 IOPS, 5.3TB = 16,000 IOPS
├─ EXAM TRAP: gp2 IOPS tied to volume size
│  "Need more IOPS on gp2?" → Make volume bigger OR switch to gp3/io2
└─ Being replaced by gp3 (gp3 is better in every way)

io2 / io2 Block Express (Provisioned IOPS SSD):
├─ IOPS: Up to 64,000 (io2) or 256,000 (Block Express)
├─ Throughput: Up to 4,000 MB/s
├─ Multi-Attach: Attach to multiple EC2 instances (io2 only)
├─ Cost: $0.125/GB + $0.065 per provisioned IOPS
├─ 99.999% durability (vs 99.8-99.9% for gp2/gp3)
└─ Use for: Critical databases (Oracle, SQL Server), I/O-intensive

st1 (Throughput Optimized HDD):
├─ Throughput: Up to 500 MB/s
├─ IOPS: Low (not for random I/O)
├─ Cost: $0.045/GB/month (cheapest SSD is 2x more)
├─ Cannot be boot volume
└─ Use for: Big data, data warehousing, log processing (sequential reads)

sc1 (Cold HDD):
├─ Throughput: Up to 250 MB/s
├─ Cost: $0.015/GB/month (cheapest EBS)
├─ Cannot be boot volume
└─ Use for: Infrequently accessed, lowest cost storage

EBS Snapshots:
├─ Point-in-time backup to S3
├─ Incremental (only changed blocks)
├─ Cross-region copy (for DR)
├─ Create AMI from snapshot (launch identical instances)
├─ Fast Snapshot Restore: Pre-warm for immediate full performance ($)
├─ Recycle Bin: Protect against accidental deletion (retention 1-365 days)
└─ Cost: $0.05/GB/month

Exam decision:
├─ "General workload, boot volume" → gp3
├─ "Database, high IOPS" → io2
├─ "Big data, sequential reads" → st1
├─ "Cheapest, infrequent access" → sc1
├─ "Need to attach to multiple instances" → io2 Multi-Attach
└─ "Need more IOPS on gp2" → Switch to gp3 (or increase volume size)
```

---

## AWS APPSYNC (GraphQL API — SAA)

```
What: Managed GraphQL API service

REST API (API Gateway) vs GraphQL (AppSync):
├─ REST: Multiple endpoints, client fetches what server provides
│  ├─ GET /users/123 → Returns ALL user fields (even ones not needed)
│  ├─ GET /users/123/orders → Separate call for orders
│  └─ Over-fetching (too much data) or under-fetching (too many calls)
├─ GraphQL: Single endpoint, client specifies EXACTLY what it needs
│  ├─ Query: { user(id: 123) { name, email, orders { total } } }
│  ├─ One call returns exactly: name, email, and order totals
│  └─ No over-fetching, no multiple round trips

AppSync features:
├─ Real-time: WebSocket subscriptions (live data updates)
├─ Offline: Mobile apps work offline, sync when reconnected
├─ Data sources: DynamoDB, Aurora, Lambda, HTTP, OpenSearch
├─ Auth: Cognito, IAM, API keys, OIDC
├─ Caching: Built-in caching layer
└─ Cost: $4 per million query/mutation operations

Exam scenario: "Mobile app needs real-time data sync + offline support"
├─ Answer: AppSync (GraphQL with subscriptions + offline)
├─ NOT: API Gateway + WebSocket (more complex to build)
├─ NOT: Polling (inefficient, not real-time)
```

---

## CI/CD ON AWS (SAP — Deployment Pipeline)

### AWS CI/CD Services

```
CodeCommit: Git repository hosting (like GitHub but on AWS)
├─ Private Git repos inside your AWS account
├─ Integrates with IAM for access control
├─ Triggers: EventBridge/SNS on push events
├─ Note: AWS deprecated new customers Jan 2025
└─ Alternative: GitHub, GitLab, Bitbucket

CodeBuild: Build and test code (like Jenkins/GitHub Actions)
├─ Fully managed build service
├─ buildspec.yml: Define build commands
├─ Runs in Docker containers (custom or AWS-managed images)
├─ No servers to manage
├─ Cost: Pay per build minute ($0.005/min for general)
└─ Cache: S3 for dependencies (faster rebuilds)

CodeDeploy: Deploy to EC2, Lambda, ECS
├─ Deployment strategies:
│  ├─ In-place (EC2): Update existing instances
│  ├─ Blue/Green (EC2): Launch new ASG, switch traffic
│  ├─ Blue/Green (Lambda): Shift traffic between versions
│  └─ Blue/Green (ECS): Replace task set
├─ appspec.yml: Define deployment steps
├─ Hooks: BeforeInstall, AfterInstall, ValidateService
├─ Rollback: Automatic on failure (health check based)
└─ Cost: Free for EC2, $0.02 per Lambda/ECS deployment

CodePipeline: Orchestrate the full CI/CD pipeline
├─ Source: CodeCommit/GitHub/S3 → Build: CodeBuild → Deploy: CodeDeploy
├─ Stages: Source → Build → Test → Deploy (customizable)
├─ Manual approval gates (require human approval before prod)
├─ Cross-account: Deploy to prod account from CI/CD account
├─ Cost: $1/month per active pipeline
└─ Integrates: SNS notifications, CloudWatch Events

Deployment strategies (exam-critical):

Blue/Green:
├─ Two identical environments (Blue = current, Green = new)
├─ Deploy to Green, test, switch traffic
├─ Rollback: Switch traffic back to Blue instantly
├─ Zero downtime
├─ Cost: 2x resources during deployment
└─ Exam default for "zero downtime deployment"

Canary:
├─ Route small % of traffic to new version (e.g., 10%)
├─ Monitor for errors
├─ If healthy: Gradually increase (25%, 50%, 100%)
├─ If unhealthy: Rollback (route 100% back to old)
├─ Minimal risk, real user testing
└─ Exam: "Gradually roll out with monitoring"

Rolling:
├─ Update instances in batches (1 at a time, or %)
├─ Some instances running old, some new during deployment
├─ Reduced capacity during deployment
├─ Slower rollback (must redeploy old version)
└─ Exam: "Update in batches, tolerate reduced capacity"

All-at-Once:
├─ Update everything simultaneously
├─ Fast but risky (broken deployment = full outage)
├─ Use only for dev/test
└─ NOT for production

AMI Cross-Region Copy:
├─ Build AMI in one region → Copy to other regions
├─ Launch identical instances in any region
├─ Encrypted AMI: Must share KMS key or re-encrypt in target region
├─ Automation: EventBridge → Lambda → Copy AMI on new AMI created
└─ Exam: "Deploy same application across multiple regions" → AMI copy
```

---

## SYSTEM DESIGN — HANDS-ON PRACTICE

### How to Approach System Design (Exam + Real World)

```
The SAA/SAP exam gives you a SCENARIO and asks you to pick the BEST architecture.
Real-world system design interviews follow the same pattern.

5-Step Method (use this for every question):

Step 1: REQUIREMENTS — What exactly do they need?
├─ Functional: What does the system DO? (store data, serve API, process events)
├─ Non-functional: What constraints? (latency, availability, budget, compliance)
├─ Scale: How many users? How much data? Requests per second?
└─ Read the question TWICE — the constraint words are the answer clues

Step 2: IDENTIFY THE SIGNAL WORDS
├─ "Cost-effective" → Spot, Serverless, S3 lifecycle, right-sizing
├─ "Highly available" → Multi-AZ, Auto Scaling, Route53 failover
├─ "Minimal operational overhead" → Managed services, serverless
├─ "Lowest latency" → CloudFront, ElastiCache, placement groups
├─ "Durable" → S3, Multi-AZ RDS, cross-region replication
├─ "Secure" → Encryption, private subnets, VPC endpoints, IAM
├─ "Decouple" → SQS, SNS, EventBridge, Step Functions
├─ "Real-time" → Kinesis, WebSocket, DynamoDB Streams
├─ "Compliance" → Specific region, encryption, CloudTrail, Config
└─ "Migrate" → DMS, MGN, Snowball, Transfer Family

Step 3: DRAW THE ARCHITECTURE (mentally or on paper)
├─ Start from the user: How does the request flow?
├─ Identify each layer: DNS → CDN → Load Balancer → Compute → Database
├─ Add supporting: Caching, messaging, monitoring, security
└─ Check: Does every component serve a purpose from the requirements?

Step 4: EVALUATE TRADE-OFFS
├─ Is this the SIMPLEST solution that meets ALL requirements?
├─ Am I over-engineering? (Don't add Multi-Region if single region is fine)
├─ Am I under-engineering? (Don't skip Multi-AZ if HA is required)
├─ Cost: Can I use serverless/managed to save?
└─ The exam often has 2 correct answers — pick the one that best fits constraints

Step 5: VALIDATE
├─ Does it meet EVERY requirement in the question?
├─ Is there a single point of failure? (If HA required → fix it)
├─ What happens when load increases? (If scalable required → verify)
├─ What happens when a component fails? (If reliable required → verify)
└─ Is there a simpler option that still works? (AWS prefers managed/serverless)
```

---

### Practice 1: E-Commerce Platform (SAA Level)

```
REQUIREMENTS:
├─ Web store with product catalog, shopping cart, checkout
├─ 50,000 daily users, peak 500 concurrent
├─ Product images served globally with low latency
├─ Cart must not be lost if server restarts
├─ Payment processing must be reliable (no lost orders)
├─ Budget: Moderate (startup, needs to scale)
├─ 99.9% availability

STEP-BY-STEP SOLUTION:

1. Frontend & Static Assets
   ├─ S3: Host product images, CSS, JS
   ├─ CloudFront: CDN for global low-latency image delivery
   ├─ Why not EC2 for images? S3+CloudFront = cheaper, faster, auto-scales
   └─ Cache-Control: Long TTL for images (versioned filenames)

2. Web/API Tier
   ├─ ALB: Distribute traffic across instances
   ├─ ECS Fargate: Container-based API (no server management)
   │  ├─ Why Fargate? "Moderate budget" + "needs to scale" = serverless compute
   │  ├─ Alternative: EC2 + ASG (cheaper if steady load)
   │  └─ Alternative: Lambda + API Gateway (cheapest if traffic is spiky)
   ├─ Auto Scaling: Min 2, Max 10 (Multi-AZ)
   └─ Security: Private subnets, ALB in public subnet

3. Shopping Cart (Stateful — must not lose)
   ├─ ElastiCache Redis: Cart stored in Redis (sub-ms access)
   ├─ Why Redis not DynamoDB? Sub-millisecond latency for cart operations
   ├─ Why not session on instance? "Must not lose if server restarts"
   ├─ Multi-AZ Redis: Automatic failover, cart survives AZ failure
   └─ TTL: Cart expires after 24 hours (auto-cleanup)

4. Product Database
   ├─ Aurora MySQL: Product catalog (relational, ACID)
   ├─ Read Replicas: 2 replicas for read scaling (catalog is read-heavy)
   ├─ Multi-AZ: Automatic failover for writes
   └─ Why Aurora over RDS? More replicas, faster failover, auto-scaling storage

5. Order Processing (Must be reliable)
   ├─ SQS Queue: Checkout → SQS → Order processor
   ├─ Why SQS? "No lost orders" — SQS guarantees delivery + retries
   ├─ DLQ: Failed orders go to Dead Letter Queue for manual review
   ├─ Order processor: Lambda reads from SQS → Write to database → Charge payment
   └─ Why async? Decouple checkout from payment processing (faster checkout UX)

6. Payment
   ├─ Lambda: Process payment (call Stripe/PayPal API)
   ├─ Idempotency: Order ID as dedup key (prevent double charges)
   ├─ Secrets Manager: Store payment API keys (auto-rotate)
   └─ Why Lambda? Short execution, event-driven, scales with orders

7. Monitoring & Security
   ├─ CloudWatch: Metrics + Alarms (CPU, error rate, queue depth)
   ├─ CloudTrail: API audit log
   ├─ WAF: On ALB (block SQL injection, rate limiting)
   ├─ ACM: TLS certificate on ALB (HTTPS)
   └─ KMS: Encrypt Aurora, ElastiCache, S3

ARCHITECTURE DIAGRAM:
Users → CloudFront → S3 (images)
     → Route53 → ALB → Fargate (API) → Aurora (products)
                                      → ElastiCache (cart)
                                      → SQS → Lambda (payment)

COST ESTIMATE (~monthly):
├─ CloudFront: ~$20 (100GB transfer)
├─ Fargate: ~$150 (2 tasks, 1vCPU/2GB)
├─ Aurora: ~$200 (db.r6g.large + 1 replica)
├─ ElastiCache: ~$50 (cache.t3.medium Multi-AZ)
├─ SQS + Lambda: ~$5 (pay per request)
├─ ALB: ~$25
└─ Total: ~$450/month
```

---

### Practice 2: Real-Time Analytics Dashboard (SAA/SAP Level)

```
REQUIREMENTS:
├─ Ingest clickstream data from web/mobile (500,000 events/second peak)
├─ Real-time dashboard updated every 10 seconds
├─ Historical queries on past 90 days of data
├─ Data scientists need to run SQL queries on raw data
├─ Cost-conscious (large data volume)
├─ 99.9% availability for ingestion (no data loss)

SOLUTION:

1. Ingestion
   ├─ Kinesis Data Streams: 500K events/sec
   │  ├─ Why Kinesis not SQS? Need ordering, replay, multiple consumers
   │  ├─ Shards: 500K / 1000 per shard = 500 shards
   │  ├─ Or: Kinesis On-Demand (auto-scales shards)
   │  └─ Retention: 7 days (replay if processing fails)
   └─ SDK: Web/mobile apps send events directly to Kinesis

2. Real-Time Processing (dashboard data)
   ├─ Kinesis Data Analytics (Flink): SQL/Flink on the stream
   │  ├─ Aggregate: Events per page, per region, per 10-second window
   │  ├─ Output: Aggregated metrics to DynamoDB
   │  └─ Why Flink? Real-time windowed aggregation at scale
   ├─ DynamoDB: Store aggregated dashboard metrics
   │  ├─ Partition key: metric_name#timestamp
   │  ├─ Low latency reads for dashboard API
   │  └─ TTL: Auto-delete metrics older than 24 hours
   └─ API: Lambda + API Gateway → Read from DynamoDB → Return to dashboard

3. Raw Data Storage (historical + SQL queries)
   ├─ Kinesis Data Firehose: Stream → S3 (batch every 60 seconds)
   │  ├─ Format: Parquet (columnar, compressed, 10x cheaper to query)
   │  ├─ Partitioning: year/month/day/hour (efficient Athena queries)
   │  ├─ Compression: Snappy (fast decompression)
   │  └─ Why Firehose? Managed delivery to S3, no code needed
   ├─ S3: Raw event data lake (90-day retention)
   │  ├─ Lifecycle: S3 Standard → S3 IA after 30 days
   │  └─ Cost: ~$0.023/GB/month (Standard)
   └─ Glue Crawler: Auto-discover schema → Glue Data Catalog

4. Historical Queries
   ├─ Athena: SQL queries directly on S3 (data scientists)
   │  ├─ No infrastructure to manage
   │  ├─ Parquet format → scan 10x less data → 10x cheaper
   │  ├─ $5 per TB scanned
   │  └─ Example: "SELECT page, COUNT(*) FROM clicks WHERE date = '2026-12-25'"
   └─ QuickSight: BI dashboards connected to Athena
      ├─ SPICE: In-memory engine for fast dashboard loads
      └─ Scheduled refresh: Hourly from Athena

ARCHITECTURE:
Mobile/Web → Kinesis Streams → Kinesis Analytics → DynamoDB → API → Dashboard
                             → Kinesis Firehose → S3 (Parquet) → Athena → QuickSight

COST ESTIMATE (500K events/sec, 1KB each = 43TB/day):
├─ Kinesis Streams (on-demand): ~$3,500/month
├─ Kinesis Analytics: ~$500/month (4 KPU)
├─ Firehose: ~$600/month (delivery)
├─ S3 (90 days retention): ~$30,000/month (1.3PB)
├─ Athena queries: ~$500/month (depending on query volume)
├─ DynamoDB: ~$100/month (aggregated metrics only)
└─ Total: ~$35,000/month (this is a large-scale system)

COST OPTIMIZATION:
├─ S3 lifecycle: Move to S3 IA after 30 days (save 45%)
├─ Parquet format: Saves 80% on Athena scan costs
├─ Kinesis: Use provisioned if traffic is predictable (save 30%)
└─ Downsample old data: Aggregate hourly after 7 days (reduce storage)
```

---

### Practice 3: Multi-Region Disaster Recovery (SAP Level)

```
REQUIREMENTS:
├─ Financial application (banking)
├─ Regulatory: Data must stay in US (us-east-1 primary)
├─ RPO: <1 minute (can lose max 1 minute of data)
├─ RTO: <5 minutes (must recover in 5 minutes)
├─ 99.99% availability
├─ All data encrypted at rest and in transit
├─ Full audit trail of every access
├─ Budget: Not constrained (critical system)

SOLUTION:

1. Primary Region (us-east-1)
   ├─ VPC: Private subnets for app/data, public for ALB only
   ├─ Compute: ECS Fargate (Multi-AZ, 3 AZs)
   ├─ Database: Aurora PostgreSQL (Multi-AZ, encrypted with CMK)
   │  ├─ Aurora Global Database → us-west-2 (RPO <1 second)
   │  └─ Why Aurora Global? <1 sec replication lag meets RPO <1 min
   ├─ Cache: ElastiCache Redis Multi-AZ (session store)
   │  └─ Global Datastore → Redis in us-west-2
   ├─ Secrets: Secrets Manager (multi-region, auto-rotation)
   └─ Monitoring: CloudWatch + X-Ray + GuardDuty

2. DR Region (us-west-2) — Warm Standby
   ├─ VPC: Mirror of primary (same CIDR is OK — not peered directly)
   ├─ Compute: ECS Fargate (scaled to 25% of primary)
   │  ├─ ASG Min: 2 tasks (handle health checks + test traffic)
   │  ├─ On failover: Scale to 100% (Auto Scaling responds in 1-2 min)
   │  └─ Same container images from shared ECR
   ├─ Database: Aurora Global secondary (read-only, auto-promoted)
   │  ├─ Failover: Promote secondary → becomes writer in <1 minute
   │  ├─ RPO: <1 second (Aurora Global replication lag)
   │  └─ Automated via Lambda or manual via console
   ├─ Cache: ElastiCache Global Datastore replica
   └─ DNS: Route53 health check on primary → failover to secondary

3. DNS & Traffic Routing
   ├─ Route53 Failover routing:
   │  ├─ Primary: us-east-1 ALB (health check attached)
   │  ├─ Secondary: us-west-2 ALB (standby)
   │  ├─ Health check: HTTPS to /health endpoint every 10 seconds
   │  ├─ Failure threshold: 3 consecutive failures = failover
   │  └─ Total failover time: 30s detection + 60s DNS = ~90 seconds
   └─ Global Accelerator (optional): Static IP, faster failover

4. Security & Compliance
   ├─ Encryption at rest: KMS CMK (multi-region key)
   │  ├─ Aurora: Encrypted with CMK
   │  ├─ EBS: Encrypted with CMK
   │  ├─ S3: SSE-KMS with CMK
   │  └─ ElastiCache: At-rest encryption enabled
   ├─ Encryption in transit: TLS 1.2+ everywhere
   │  ├─ ACM certificate on ALB
   │  ├─ RDS: Force SSL connections
   │  └─ ElastiCache: In-transit encryption enabled
   ├─ Access control:
   │  ├─ IAM roles for all services (no access keys)
   │  ├─ VPC endpoints for S3, KMS, Secrets Manager (no internet)
   │  ├─ Security Groups: Minimal port access
   │  └─ Private subnets: No direct internet access for app/data
   ├─ Audit:
   │  ├─ CloudTrail: Organization trail → S3 (security account)
   │  ├─ CloudTrail log integrity validation enabled
   │  ├─ S3 Object Lock: WORM for audit logs (compliance mode)
   │  ├─ Config: Conformance pack (financial services)
   │  ├─ GuardDuty: Threat detection both regions
   │  └─ Security Hub: Centralized findings

5. Failover Procedure (Runbook)
   ├─ AUTOMATED:
   │  1. Route53 detects primary unhealthy (30s)
   │  2. DNS switches to us-west-2 ALB (60s)
   │  3. Aurora Global DB promoted automatically (60s)
   │  4. ECS Auto Scaling scales to 100% (1-2 min)
   │  5. ElastiCache Global Datastore promoted
   ├─ TOTAL RTO: ~3-4 minutes (meets <5 min requirement)
   ├─ TOTAL RPO: <1 second (Aurora Global replication)
   └─ TEST: Monthly DR drill using this runbook

ARCHITECTURE:
                    Route53 (Failover)
                   /                  \
           us-east-1              us-west-2
         (PRIMARY)              (WARM STANDBY)
     ┌──────────────┐       ┌──────────────┐
     │ ALB          │       │ ALB          │
     │ Fargate(100%)│       │ Fargate(25%) │
     │ Aurora(write)│──────→│ Aurora(read) │
     │ Redis(primary)│─────→│ Redis(replica)│
     │ CloudTrail   │       │ CloudTrail   │
     └──────────────┘       └──────────────┘
            │
      Security Account
     ┌──────────────┐
     │ CloudTrail S3 │
     │ Config Aggr.  │
     │ Security Hub  │
     │ GuardDuty     │
     └──────────────┘

COST ESTIMATE:
├─ Primary: ~$2,500/month (Fargate + Aurora + ElastiCache + networking)
├─ DR: ~$800/month (25% Fargate + Aurora replica + Redis replica)
├─ Security: ~$200/month (GuardDuty + Config + CloudTrail)
├─ Route53: ~$5/month
└─ Total: ~$3,500/month for a fully redundant financial system
```

---

### Practice 4: Serverless SaaS Application (SAA Level)

```
REQUIREMENTS:
├─ Multi-tenant SaaS (each customer = tenant)
├─ REST API serving mobile and web clients
├─ User authentication with social login (Google, Apple)
├─ Per-tenant data isolation (tenant A can't see tenant B's data)
├─ File upload (profile photos, documents)
├─ Minimal operational overhead (small team, 3 developers)
├─ Budget: <$200/month to start, must scale to 100K users

SOLUTION:

1. Authentication
   ├─ Cognito User Pool: Sign up, sign in, social login (Google, Apple)
   ├─ JWT tokens: Returned on sign-in, sent with every API call
   ├─ Cognito handles: MFA, password reset, email verification
   └─ Cost: Free for first 50K monthly active users

2. API
   ├─ API Gateway (HTTP API): $1/million requests (cheapest)
   ├─ Cognito authorizer: Validates JWT on every request (no code)
   ├─ Lambda: Business logic per endpoint
   │  ├─ GET /items → Lambda → Query DynamoDB
   │  ├─ POST /items → Lambda → Write to DynamoDB
   │  └─ Each Lambda: 128-512MB, <1 second execution
   └─ CORS: Configured in API Gateway (for web clients)

3. Database (Multi-Tenant Isolation)
   ├─ DynamoDB: Single table design
   │  ├─ Partition key: TENANT#tenant-id
   │  ├─ Sort key: ITEM#item-id (or USER#, ORDER#, etc.)
   │  ├─ Tenant isolation: Lambda ALWAYS filters by tenant_id from JWT
   │  ├─ No tenant can query another tenant's partition
   │  └─ On-Demand pricing: Pay per request (no provisioning)
   ├─ Why DynamoDB not Aurora?
   │  ├─ Serverless: No connection management (Lambda + RDS = problems)
   │  ├─ Scale: Handles millions of requests without tuning
   │  ├─ Cost: On-demand is perfect for variable SaaS load
   │  └─ Single-table design handles multiple entity types
   └─ GSI: For cross-tenant queries (admin dashboard)

4. File Upload
   ├─ S3: Store files per tenant
   │  ├─ Bucket: saas-uploads
   │  ├─ Key: tenants/{tenant-id}/files/{filename}
   │  ├─ Upload: Presigned URL (Lambda generates, client uploads directly to S3)
   │  │  └─ Why presigned? Client uploads DIRECTLY to S3 (no Lambda in the middle)
   │  ├─ Download: Presigned URL with expiration (1 hour)
   │  └─ Security: Bucket policy blocks public access
   ├─ CloudFront: Serve uploaded files with low latency
   └─ S3 lifecycle: Move old files to IA after 90 days

5. Notifications
   ├─ SNS: Push notifications to mobile
   ├─ SES: Transactional email (welcome, password reset, receipts)
   └─ EventBridge: Internal events (user signed up → send welcome email)

ARCHITECTURE:
Mobile/Web → Cognito (auth) → API Gateway → Lambda → DynamoDB
                                                    → S3 (via presigned URL)
                                           → SNS/SES (notifications)

COST AT DIFFERENT SCALES:
├─ 1,000 users:  ~$5/month (all in free tier)
├─ 10,000 users: ~$30/month
├─ 100,000 users: ~$150/month
├─ 1,000,000 users: ~$1,500/month
└─ This is the power of serverless — cost scales linearly with users
```

---

### Practice 5: Hybrid Enterprise Migration (SAP Level)

```
REQUIREMENTS:
├─ Large enterprise with 500 on-prem servers
├─ Active Directory for 10,000 employees
├─ Mix of Windows and Linux workloads
├─ 50TB of file shares (Windows SMB)
├─ Oracle database (5TB, mission-critical)
├─ Compliance: SOC2 required, some data must stay on-prem
├─ Timeline: 12 months
├─ Must maintain connectivity during migration

SOLUTION:

Phase 1: Foundation (Month 1-2)
├─ AWS Organizations: Multi-account structure
│  ├─ Management account
│  ├─ Shared Services (AD, DNS, logging)
│  ├─ Production, Staging, Development OUs
│  └─ Security account (CloudTrail, Config, GuardDuty)
├─ Control Tower: Automated landing zone with guardrails
├─ Networking:
│  ├─ Direct Connect: 10 Gbps dedicated connection (order early — takes weeks)
│  ├─ VPN: Backup connectivity (immediate, while DX is provisioned)
│  ├─ Transit Gateway: Hub for all VPCs
│  └─ VPC design: Shared Services VPC + Workload VPCs
├─ Identity:
│  ├─ AWS Managed Microsoft AD: Trust with on-prem AD
│  ├─ IAM Identity Center (SSO): Employees sign in with AD credentials
│  └─ AD Connector: Proxy to on-prem for apps that can't move yet

Phase 2: Discovery & Planning (Month 2-3)
├─ Application Discovery Service: Agent-based on all 500 servers
├─ Output: Dependency map, utilization data, application grouping
├─ Migration Hub: Central tracking
├─ Categorize by 7Rs:
│  ├─ Wave 1 (Month 3-4): 100 stateless web servers → Rehost (MGN)
│  ├─ Wave 2 (Month 5-6): 150 app servers → Rehost/Replatform
│  ├─ Wave 3 (Month 7-8): File shares → FSx for Windows
│  ├─ Wave 4 (Month 9-10): Oracle DB → Replatform (RDS Oracle or Aurora PostgreSQL)
│  ├─ Wave 5 (Month 11-12): Remaining + cleanup
│  └─ Retain: 20 servers that must stay on-prem (compliance)

Phase 3: File Share Migration (Month 7-8)
├─ FSx for Windows File Server: Managed Windows SMB in AWS
├─ DataSync: Transfer 50TB from on-prem to FSx
│  ├─ Install DataSync agent on-prem
│  ├─ Incremental sync: Initial bulk + ongoing changes
│  ├─ Bandwidth: Throttle to not impact production
│  └─ Verification: Automatic data integrity checks
├─ Storage Gateway (File Gateway): Interim solution
│  ├─ On-prem servers access FSx via local cache
│  ├─ Gradual transition (not big-bang cutover)
│  └─ Remove Gateway after all servers migrated

Phase 4: Database Migration (Month 9-10)
├─ Option A: RDS Oracle (Replatform — same engine)
│  ├─ DMS: Continuous replication from on-prem Oracle
│  ├─ Minimal application changes
│  ├─ Cost: Oracle licensing on RDS (expensive)
│  └─ Timeline: 2-3 weeks + testing
├─ Option B: Aurora PostgreSQL (Refactor — different engine)
│  ├─ SCT: Convert Oracle schema → PostgreSQL
│  ├─ DMS: Migrate data
│  ├─ Application changes: Some SQL differences
│  ├─ Cost: No Oracle license (save 50-70%)
│  ├─ Timeline: 2-3 months + extensive testing
│  └─ Recommended if timeline allows (long-term savings)

Phase 5: Security & Compliance
├─ CloudTrail: Organization trail (all accounts)
├─ Config: Conformance pack (SOC2)
├─ GuardDuty: All accounts and regions
├─ Security Hub: Centralized findings
├─ Audit Manager: Collect SOC2 evidence automatically
├─ S3 Object Lock: Immutable audit logs
└─ KMS: CMK for all encryption (centrally managed)

TOTAL COST ESTIMATE:
├─ Direct Connect: $219/month + data transfer
├─ Transit Gateway: ~$500/month (attachments)
├─ Compute (after migration): ~$8,000/month (varies by workload)
├─ FSx: ~$1,000/month (50TB)
├─ Database: ~$2,000/month (Aurora) or ~$4,000/month (RDS Oracle)
├─ Security/monitoring: ~$500/month
├─ Migration tools (one-time): MGN free 90 days, DMS ~$500/month during migration
└─ Total steady-state: ~$12,000-14,000/month
   On-prem equivalent: ~$30,000-50,000/month (including staff, hardware, power)
```

---

### System Design Cheat Sheet

```
QUICK REFERENCE — Match requirement to service:

"Users need to log in"              → Cognito (end users) or IAM Identity Center (employees)
"Store files"                       → S3 (objects) or EFS (shared mount) or EBS (attached disk)
"Relational database"               → Aurora (best) or RDS (standard)
"Key-value at scale"                → DynamoDB
"Cache frequent reads"              → ElastiCache Redis
"Serve static content globally"     → CloudFront + S3
"REST API"                          → API Gateway + Lambda (serverless) or ALB + ECS
"Process async tasks"               → SQS + Lambda
"Notify multiple systems"           → SNS (fan-out) or EventBridge (routing)
"Real-time streaming"               → Kinesis Data Streams
"Batch data to S3"                  → Kinesis Firehose
"Coordinate workflow"               → Step Functions
"Search"                            → OpenSearch
"SQL on S3"                         → Athena
"BI dashboards"                     → QuickSight
"ETL/Transform"                     → Glue
"Big data processing"               → EMR (Spark/Hadoop)
"ML model"                          → SageMaker (custom) or Bedrock (generative AI)
"Detect faces/objects"              → Rekognition
"Text from documents"               → Textract
"Deploy web app easily"             → Elastic Beanstalk
"Container workload"                → ECS Fargate (simple) or EKS (complex)
"Zero downtime deployment"          → Blue/Green with CodeDeploy
"Migrate servers"                   → MGN (Application Migration Service)
"Migrate database"                  → DMS + SCT
"Move >10TB physically"             → Snowball
"Connect on-prem to AWS"            → Direct Connect (best) or VPN (fastest)
"DNS routing"                       → Route53
"DDoS protection"                   → Shield (Standard free, Advanced paid)
"WAF/SQL injection protection"      → WAF on ALB or CloudFront
"Encrypt data"                      → KMS (99% of cases) or CloudHSM (FIPS Level 3)
"Store secrets"                     → Secrets Manager (auto-rotate) or Parameter Store (simple)
"Monitor infrastructure"            → CloudWatch
"Audit API calls"                   → CloudTrail
"Configuration compliance"          → Config + Config Rules
"Threat detection"                  → GuardDuty
"Security posture dashboard"        → Security Hub
"Multi-account governance"          → Organizations + Control Tower
"Share resources across accounts"   → RAM (Resource Access Manager)
```

---

## BEST PRACTICES

### Event Processing

```
1. ✅ Use async for non-critical operations
2. ✅ Implement Dead Letter Queue (retry failures)
3. ✅ Idempotent processing (duplicate safety)
4. ✅ Monitor queue depth (CloudWatch alarm)
5. ✅ Visibility timeout = process time + buffer
6. ✅ Batch messages (cheaper API calls)
7. ✅ Log events (audit trail)
8. ✅ Test failure scenarios
9. ✅ Circuit breaker for external calls
10. ✅ Alert on failed events
```

### Caching

```
1. ✅ Cache read-heavy data (80/20 rule)
2. ✅ Don't cache session state (unless persistent)
3. ✅ Monitor hit ratio (aim for 80%+)
4. ✅ Implement TTL (avoid stale data)
5. ✅ Event-based invalidation (optional)
6. ✅ Warm cache on startup
7. ✅ Bypass for testing (always fresh)
8. ✅ Track memory usage
9. ✅ Handle cache misses gracefully
10. ✅ Cost/benefit analysis (don't over-cache)
```

### High Availability

```
1. ✅ Multi-AZ deployment (minimum)
2. ✅ Auto Scaling (replacement on failure)
3. ✅ Health checks (ELB-based, not EC2)
4. ✅ Load balancer (distribute traffic)
5. ✅ Database Multi-AZ (automatic failover)
6. ✅ Regular failover tests (quarterly)
7. ✅ Monitor and alert on failures
8. ✅ Graceful degradation (shed load)
9. ✅ Rolling updates (zero downtime)
10. ✅ Immutable infrastructure (containers)
```

