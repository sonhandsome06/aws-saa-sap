# AWS Databases — Complete Guide (RDS, Aurora, DynamoDB, Redshift, Neptune, DocumentDB)

> **Notion tip:** Type /table of contents at the top of this page to get a clickable outline of all sections.

---

## FUNDAMENTAL CONCEPTS — AWS DATABASES

### Why AWS Has So Many Database Services

```
AWS has 15+ database services. This is NOT because AWS likes confusion.
Each database type solves a DIFFERENT problem optimally.

The core insight: There is no "best database."
There is only "best database FOR THIS workload."

On-premises thinking:
├─ "We use Oracle for everything"
├─ One database handles transactions, analytics, caching, graphs
├─ Works, but: Expensive, slow for some workloads, hard to scale
└─ You pay for the most demanding workload across all use cases

Cloud thinking (purpose-built databases):
├─ Transactions (orders, users) → Aurora / RDS (relational, ACID)
├─ Key-value lookups (sessions, carts) → DynamoDB (millisecond, any scale)
├─ Caching (hot data, sessions) → ElastiCache (sub-millisecond)
├─ Analytics (BI reports) → Redshift (petabyte-scale columnar)
├─ Full-text search → OpenSearch (inverted index)
├─ Relationships (social graphs) → Neptune (graph queries)
├─ Time-series (metrics, IoT) → Timestream (auto-tiered)
├─ Document store (content, catalog) → DocumentDB (MongoDB-compatible)
└─ Each optimized for its workload → cheaper and faster combined

Exam principle: "Use the right tool for the job"
├─ WRONG: "Put everything in Aurora" (over-engineers simple cases)
├─ WRONG: "Put everything in DynamoDB" (can't do complex joins)
├─ RIGHT: "Orders in Aurora, sessions in ElastiCache, analytics in Redshift"
```

### Key Database Concepts for the Exam

```
OLTP vs OLAP (must understand):
├─ OLTP (Online Transaction Processing):
│  ├─ What: Individual read/write operations (insert order, update user)
│  ├─ Pattern: Many small, fast queries
│  ├─ Latency: Milliseconds
│  ├─ Scale: Thousands of concurrent users
│  ├─ AWS: RDS, Aurora, DynamoDB
│  └─ Example: "INSERT INTO orders VALUES (...)" — one row at a time
├─ OLAP (Online Analytical Processing):
│  ├─ What: Aggregate queries across large datasets (sum, avg, group by)
│  ├─ Pattern: Few large, complex queries
│  ├─ Latency: Seconds to minutes
│  ├─ Scale: Petabytes of data
│  ├─ AWS: Redshift, Athena
│  └─ Example: "SELECT region, SUM(revenue) GROUP BY region" — scan millions

Managed vs Self-managed:
├─ Self-managed: EC2 + install MySQL yourself
│  ├─ You handle: Installation, patching, backups, scaling, HA, monitoring
│  ├─ Pro: Full control (custom plugins, OS-level tuning)
│  ├─ Con: Operational burden (you are the DBA)
│  └─ Use when: Exotic database or OS-level access needed
├─ Managed: RDS / Aurora / DynamoDB
│  ├─ AWS handles: Patching, backups, HA, hardware, replication
│  ├─ Pro: Less ops, built-in HA, automatic backups
│  ├─ Con: Less control (can't SSH into RDS)
│  └─ Use when: Almost always (exam default = managed)

Scaling approaches:
├─ Vertical: Bigger instance (db.r5.large → db.r5.4xlarge)
│  └─ Works for RDS/Aurora, requires brief downtime
├─ Horizontal reads: Add read replicas
│  └─ Works for RDS (5 replicas), Aurora (15 replicas)
├─ Horizontal writes: Sharding / partitioning
│  └─ DynamoDB does this automatically; RDS requires application logic
└─ Serverless: Auto-scale compute (Aurora Serverless, DynamoDB on-demand)
   └─ No capacity planning, pay per request/ACU
```

### Types of Databases

```
Relational (SQL):
├─ Data in tables (rows, columns)
├─ ACID transactions (consistent)
├─ JOIN queries across tables
├─ Examples: RDS, Aurora
└─ Use: E-commerce, banking, apps

NoSQL (Document):
├─ Data in documents (JSON-like)
├─ High scalability
├─ Less consistency (eventual)
├─ Examples: DynamoDB, DocumentDB
└─ Use: Real-time analytics, user profiles

Time-Series:
├─ Data over time (metrics, logs)
├─ High write throughput
├─ Aggregation queries
├─ Examples: Timestream, InfluxDB
└─ Use: Monitoring, IoT, metrics

Graph:
├─ Data as relationships
├─ Query patterns (friends, recommendations)
├─ Examples: Neptune
└─ Use: Social networks, recommendations

Data Warehouse:
├─ Large-scale analytics
├─ Aggregate data
├─ OLAP queries (not OLTP)
├─ Examples: Redshift
└─ Use: BI, analytics, reporting
```

### ACID vs BASE

```
ACID (Strong Consistency):
├─ Atomicity: All or nothing
├─ Consistency: Data always valid
├─ Isolation: No interference
├─ Durability: Persistent
├─ Use: Financial transactions
├─ Examples: RDS, Aurora

BASE (Eventually Consistent):
├─ Basically Available
├─ Soft state (may change)
├─ Eventually consistent
├─ Use: Real-time analytics, scale-out
├─ Examples: DynamoDB, DocumentDB
├─ Faster, more scalable
```

---

## RDS (RELATIONAL DATABASE SERVICE)

### What is RDS?

**RDS** = Managed relational database (MySQL, PostgreSQL, MariaDB, SQL Server, Oracle)

```
Choose engine:
├─ MySQL: Popular, free, good all-around
├─ PostgreSQL: Advanced, feature-rich, JSON support
├─ MariaDB: MySQL fork, improved performance
├─ SQL Server: Windows/.NET ecosystem
└─ Oracle: Enterprise, expensive

Advantages:
✅ Fully managed (AWS handles backups, patching, replication)
✅ Multi-AZ failover (2-minute recovery)
✅ Read replicas (load distribution)
✅ Automated backups (35 days retention)
✅ Easy scaling
```

### Instance Types

```
db.t3.micro (Burstable):
├─ 1 vCPU, 1 GB RAM
├─ ~$20/month
├─ Good for: Dev/test, low traffic
└─ Bursts available

db.t3.small (Burstable):
├─ 1 vCPU, 2 GB RAM
├─ ~$40/month
├─ Good for: Small production

db.m5.large (General Purpose):
├─ 2 vCPU, 8 GB RAM
├─ ~$200/month
├─ Good for: Production web apps

db.r5.xlarge (Memory Optimized):
├─ 4 vCPU, 32 GB RAM
├─ ~$800/month
├─ Good for: In-memory heavy workloads
```

### Creating RDS Instance

```bash
# Create PostgreSQL instance
aws rds create-db-instance \
  --db-instance-identifier my-database \
  --db-instance-class db.t3.micro \
  --engine postgres \
  --engine-version 14.6 \
  --master-username admin \
  --master-user-password MyPassword123! \
  --allocated-storage 100 \
  --storage-type gp3 \
  --storage-encrypted \
  --backup-retention-period 30 \
  --multi-az \
  --publicly-accessible false \
  --vpc-security-group-ids sg-12345

# Multi-AZ creates replica in another AZ
# Auto-failover if primary fails (< 2 minutes)

# Connect
psql --host my-database.c9akciq32.us-east-1.rds.amazonaws.com \
  --user admin \
  --password \
  --port 5432
```

### Read Replicas (Load Distribution)

```
Primary database (write operations)
    ├─ Read replica 1 (async copy, same AZ)
    ├─ Read replica 2 (async copy, different AZ)
    └─ Read replica 3 (async copy, different region)

Benefits:
✅ Scale reads to multiple replicas
✅ Cross-region for disaster recovery
✅ Promote replica to new primary (failover)

Setup:
```bash
# Create read replica
aws rds create-db-instance-read-replica \
  --db-instance-identifier my-database-replica \
  --source-db-instance-identifier my-database

# Latency: Same AZ < 10ms, Cross-AZ 100-500ms
```

### RDS Pricing

```
Instance: db.t3.micro (1 vCPU, 1 GB RAM)
- On-demand: ~$0.017/hour = ~$12/month
- Reserved (1 year): ~$110/year

Storage: 100 GB gp3
- $0.115 per GB/month = $11.50/month

Backups: Included (7 days default)
- Extended: $0.095/GB/month

Total: ~$25/month (very cheap!)

Multi-AZ premium: +100% cost (for high availability)
```

### RDS Performance Insights

```bash
# Monitor database performance
aws pi describe-dimension-keys \
  --service-type RDS \
  --identifier-arn arn:aws:rds:us-east-1:ACCOUNT:db:my-database \
  --start-time 2024-11-01T00:00:00Z \
  --end-time 2024-11-01T01:00:00Z \
  --partition-by '{"Group": "DB_USER"}' \
  --metric db.load.avg

# Identifies slow queries, expensive operations
# Built into AWS Console
```

---

## AURORA (CLOUD-NATIVE RELATIONAL)

### What is Aurora?

**Aurora** = AWS-built relational database (MySQL/PostgreSQL compatible)

```
Benefits over RDS:
✅ 5-10× faster than MySQL/PostgreSQL
✅ Up to 15 read replicas (vs 5 for RDS)
✅ 99.99% availability without Multi-AZ cost
✅ Automatic scaling (storage grows as needed)
✅ Global Database (cross-region replication)
✅ Cluster mode (primary + replicas)

Cost: Slightly more than RDS but worth it
```

### Aurora Architecture

```
Aurora Cluster:
├─ Primary instance (write)
├─ Read replica 1 (async)
├─ Read replica 2 (async)
└─ ... up to 15 replicas

Shared storage (across AZs):
├─ Automatically replicated 3 times
├─ Distributed across availability zones
├─ Heals automatically on failure
```

### Creating Aurora Cluster

```bash
# Create Aurora cluster
aws rds create-db-cluster \
  --db-cluster-identifier my-aurora-cluster \
  --engine aurora-postgresql \
  --engine-version 14.6 \
  --master-username admin \
  --master-user-password MyPassword123! \
  --database-name myapp \
  --backup-retention-period 30 \
  --storage-encrypted \
  --deletion-protection

# Create primary instance
aws rds create-db-instance \
  --db-instance-identifier my-aurora-primary \
  --db-instance-class db.t3.small \
  --engine aurora-postgresql \
  --db-cluster-identifier my-aurora-cluster

# Create read replica (auto-scales if needed)
aws rds create-db-instance \
  --db-instance-identifier my-aurora-replica1 \
  --db-instance-class db.t3.small \
  --engine aurora-postgresql \
  --db-cluster-identifier my-aurora-cluster

# Connection endpoints:
# - Writer endpoint: my-aurora-cluster.cluster-c9akciq32.us-east-1.rds.amazonaws.com (writes)
# - Reader endpoint: my-aurora-cluster.cluster-ro-c9akciq32.us-east-1.rds.amazonaws.com (reads)
```

### Aurora Global Database

```
Region 1 (Primary):
├─ Write instance
├─ Read replicas
└─ Shared storage

    ↓ Cross-region replication (< 1 second)

Region 2 (Secondary):
├─ Read-only instances
└─ Shared storage

Use:
✅ Disaster recovery (failover to another region)
✅ Read scaling (users read from nearest region)
✅ Can promote secondary to primary (RPO < 1 sec, RTO < 1 min)
```

**Setup**:
```bash
# Create global database
aws rds create-db-cluster \
  --db-cluster-identifier my-global-db \
  --engine aurora-postgresql \
  --global-write-forwarding-status enabled

# Add secondary region
aws rds create-db-cluster \
  --db-cluster-identifier my-global-db-secondary \
  --engine aurora-postgresql \
  --db-cluster-identifier my-global-db  # Links to primary
```

### Aurora Pricing

```
db.t3.small (1 vCPU, 2 GB RAM):
- On-demand: ~$0.17/hour = ~$120/month

Storage (shared, auto-grows):
- $0.10 per GB/month

I/O operations:
- $0.20 per 1 million IOs

Global replication:
- $1.00 per million replicated IOs

Total: ~$150-200/month (vs $100 for RDS)
But 5-10× faster!
```

---

## DYNAMODB (NOSQL/KEY-VALUE)

### What is DynamoDB?

**DynamoDB** = Fully managed NoSQL database

```
Data model (Key-Value + JSON):
├─ Partition Key (unique identifier)
├─ Sort Key (optional, range)
├─ Attributes (JSON documents)
└─ Example:
   {
     "UserId": "user123",              // Partition key
     "Timestamp": "2024-11-01T10:00",  // Sort key
     "Email": "user@example.com",
     "Name": "John Doe",
     "Profile": {...}                  // Nested JSON
   }

Scales to:
✅ Millions of requests per second
✅ Petabytes of data
✅ Automatic scaling
✅ No provisioning
```

### Capacity Modes

```
Provisioned (Default):
├─ Read capacity units (RCU): 1 RCU = 1 read/sec (4KB)
├─ Write capacity units (WCU): 1 WCU = 1 write/sec (1KB)
├─ Manual or auto-scale
├─ Cost: Pay for capacity (even unused)
└─ Best for: Predictable workloads

On-Demand:
├─ Auto-scales with usage
├─ Pay per request
├─ No provisioning
├─ Higher per-operation cost
└─ Best for: Variable/unpredictable load
```

### Creating Table

```bash
# Create table (provisioned)
aws dynamodb create-table \
  --table-name Users \
  --attribute-definitions \
    AttributeName=UserId,AttributeType=S \
    AttributeName=Timestamp,AttributeType=S \
  --key-schema \
    AttributeName=UserId,KeyType=HASH \
    AttributeName=Timestamp,KeyType=RANGE \
  --billing-mode PROVISIONED \
  --provisioned-throughput ReadCapacityUnits=100,WriteCapacityUnits=100 \
  --stream-specification StreamViewType=NEW_AND_OLD_IMAGES \
  --tags Key=Environment,Value=production

# Create table (on-demand)
aws dynamodb create-table \
  --table-name Users \
  --attribute-definitions AttributeName=UserId,AttributeType=S \
  --key-schema AttributeName=UserId,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST
```

### Querying Data

```python
import boto3
import json
from decimal import Decimal

dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('Users')

# Put item (write)
table.put_item(Item={
    'UserId': 'user123',
    'Timestamp': '2024-11-01T10:00',
    'Email': 'user@example.com',
    'Name': 'John Doe',
    'Tags': ['premium', 'verified'],
    'Metadata': {'source': 'mobile', 'os': 'iOS'}
})

# Get item (read by key)
response = table.get_item(
    Key={'UserId': 'user123', 'Timestamp': '2024-11-01T10:00'}
)
print(response['Item'])

# Query (find by partition key + sort key range)
response = table.query(
    KeyConditionExpression='UserId = :uid AND Timestamp BETWEEN :t1 AND :t2',
    ExpressionAttributeValues={
        ':uid': 'user123',
        ':t1': '2024-11-01T00:00',
        ':t2': '2024-11-01T23:59'
    }
)

# Scan (full table scan - expensive!)
response = table.scan(
    FilterExpression='Email = :email',
    ExpressionAttributeValues={':email': 'user@example.com'}
)

# Update item
table.update_item(
    Key={'UserId': 'user123', 'Timestamp': '2024-11-01T10:00'},
    UpdateExpression='SET Email = :email, #n = :name',
    ExpressionAttributeNames={'#n': 'Name'},
    ExpressionAttributeValues={
        ':email': 'newemail@example.com',
        ':name': 'Jane Doe'
    }
)

# Delete item
table.delete_item(
    Key={'UserId': 'user123', 'Timestamp': '2024-11-01T10:00'}
)

# Batch operations (cheaper)
with table.batch_writer() as batch:
    for i in range(1000):
        batch.put_item(Item={'UserId': f'user{i}'})
```

### Secondary Indexes (Query Flexibility)

```
Main table:
├─ Partition key: UserId
├─ Sort key: Timestamp

Global Secondary Index (GSI):
├─ Partition key: Email (query by email!)
├─ Sort key: Timestamp
└─ Use: Find user by email instead of ID

Local Secondary Index (LSI):
├─ Partition key: UserId (same as main table)
├─ Sort key: Email
└─ Use: Query user by email within same UserId
```

**Create GSI**:
```bash
aws dynamodb update-table \
  --table-name Users \
  --attribute-definitions \
    AttributeName=Email,AttributeType=S \
  --global-secondary-index-updates '[{
    "Create": {
      "IndexName": "EmailIndex",
      "KeySchema": [
        {"AttributeName": "Email", "KeyType": "HASH"}
      ],
      "Projection": {"ProjectionType": "ALL"},
      "ProvisionedThroughput": {"ReadCapacityUnits": 100, "WriteCapacityUnits": 100}
    }
  }]'

# Query by email
response = table.query(
    IndexName='EmailIndex',
    KeyConditionExpression='Email = :email',
    ExpressionAttributeValues={':email': 'user@example.com'}
)
```

### DynamoDB Streams & Lambda

```
DynamoDB Stream: Captures changes (new/old data)

Use case: Real-time processing
1. User added/updated in DynamoDB
2. Stream captures change
3. Lambda function triggered automatically
4. Lambda processes (send email, update cache, etc.)
```

**Lambda handler**:
```python
def lambda_handler(event, context):
    for record in event['Records']:
        if record['eventName'] == 'INSERT':
            new_item = record['dynamodb']['NewImage']
            user_id = new_item['UserId']['S']
            email = new_item['Email']['S']
            
            # Send welcome email
            send_welcome_email(email)
            
        elif record['eventName'] == 'MODIFY':
            old_item = record['dynamodb']['OldImage']
            new_item = record['dynamodb']['NewImage']
            
            # User updated, sync to cache
            sync_to_cache(new_item)
    
    return {'statusCode': 200}
```

### DynamoDB Pricing

```
Provisioned mode (100 RCU + 100 WCU):
- Read: 100 RCU × $0.00013 = $13/month
- Write: 100 WCU × $0.00065 = $65/month
- Storage: 1 GB × $0.25 = $0.25/month
- Total: ~$78/month

On-demand mode (1 million requests):
- Read: 1M × $0.00013 = $130/month
- Write: 1M × $0.00013 = $130/month
- Storage: 1 GB × $0.25 = $0.25/month
- Total: ~$260/month

Choice:
- Predictable load → Provisioned (cheaper)
- Variable load → On-demand (simpler)
```

### DynamoDB Best Practices

```
1. ✅ Design access patterns upfront (queries you'll run)
2. ✅ Use partition key evenly (avoid hot partitions)
3. ✅ Keep items small (DynamoDB charges per KB)
4. ✅ Use batch operations (cheaper than individual)
5. ✅ Denormalize data (avoid multiple queries)
6. ✅ Use TTL for auto-expiring items
7. ✅ Enable point-in-time recovery
8. ✅ Monitor consumed capacity (CloudWatch)
9. ✅ Use DAX for caching hot data (99.99% cache hit)
10. ✅ Enable encryption (at rest + in transit)
```

---

## REDSHIFT (DATA WAREHOUSE)

### What is Redshift?

**Redshift** = Petabyte-scale data warehouse (OLAP)

```
RDS (OLTP - Online Transaction Processing):
├─ Individual transactions
├─ Few rows
├─ Real-time
└─ Example: Customer adds order

Redshift (OLAP - Online Analytics Processing):
├─ Aggregate queries
├─ Millions of rows
├─ Historical analysis
└─ Example: Total sales by region last quarter
```

### Redshift Architecture

```
Cluster:
├─ Leader node (coordinates queries)
└─ Compute nodes (execute queries)

Data distribution:
├─ Compressed storage (10-50× compression)
├─ Columnar storage (efficient for analytics)
├─ Replication across nodes (fault tolerance)

Performance:
✅ 100s of GB/s throughput
✅ 100× faster than traditional data warehouse
✅ Petabyte-scale queries
```

### Creating Cluster

```bash
# Create Redshift cluster
aws redshift create-cluster \
  --cluster-identifier analytics-cluster \
  --node-type ra3.xlplus \
  --number-of-nodes 2 \
  --master-username admin \
  --master-user-password MyPassword123! \
  --db-name analytics \
  --publicly-accessible false \
  --encrypted

# Node types:
# ra3.xlplus: 32 vCPU, 128 GB RAM, 32 TB storage (latest)
# dc2.large: 2 vCPU, 160 GB RAM, SSD
# ds2.xlarge: 2 vCPU, 2 TB HDD (legacy)

# Connect
psql --host analytics-cluster.c9akciq32.us-east-1.redshift.amazonaws.com \
  --user admin \
  --port 5439 \
  --dbname analytics
```

### Loading Data (S3)

```bash
# Upload CSV to S3
aws s3 cp sales.csv s3://my-bucket/redshift/sales.csv

# Create table
psql -h cluster.redshift.amazonaws.com -U admin -d analytics <<EOF
CREATE TABLE sales (
    sale_id INT,
    customer_id INT,
    amount DECIMAL(10, 2),
    sale_date DATE
);
EOF

# Copy from S3 to Redshift (very fast!)
redshift-sql -c "
COPY sales FROM 's3://my-bucket/redshift/sales.csv'
IAM_ROLE 'arn:aws:iam::ACCOUNT:role/RedshiftRole'
CSV
IGNOREHEADER 1
"

# Query
SELECT customer_id, SUM(amount) as total_sales
FROM sales
GROUP BY customer_id
ORDER BY total_sales DESC
LIMIT 10;
```

### Redshift Spectrum (Query S3 Directly)

```
Store data in S3, query in Redshift without copying!

Benefits:
✅ Keep cold data in S3 (cheap: $0.023/GB)
✅ Query with Redshift (fast)
✅ Auto-scale with Spectrum layer
```

**Setup**:
```bash
# Create external schema
CREATE EXTERNAL SCHEMA spectrum_schema
FROM DATA CATALOG
DATABASE 'spectrum_db'
IAM_ROLE 'arn:aws:iam::ACCOUNT:role/RedshiftRole';

# Query S3 directly
SELECT * FROM spectrum_schema.large_dataset
WHERE year = 2024;
```

### Redshift Pricing

```
On-demand node:
- ra3.xlplus: $5.03/hour = ~$3,600/month per node
- 2 nodes: ~$7,200/month

Reserved (1 year):
- ~$5,200/year per node = ~$433/month
- 2 nodes: ~$866/month (77% discount!)

Storage (Managed Storage):
- First 32 TB included in node price
- Additional: $0.02/GB/month

Total: ~$1,000-7,500/month depending on size
```

---

## NEPTUNE (GRAPH DATABASE)

### What is Neptune?

**Neptune** = Managed graph database

```
Relational (RDS):
Users table, Orders table
→ JOIN to connect

Graph (Neptune):
User node ─→ purchased ─→ Product node
  ↓ friend_with
User node

Perfect for:
✅ Social networks (friend connections)
✅ Recommendations (product similarity)
✅ Fraud detection (transaction patterns)
✅ Knowledge graphs
```

### Graph Model

```
Nodes (entities):
├─ User: {"id": "user123", "name": "John", "age": 30}
├─ Product: {"id": "prod456", "title": "Laptop"}
└─ Review: {"id": "rev789", "rating": 5}

Edges (relationships):
├─ user123 ─PURCHASED─→ prod456
├─ user123 ─REVIEWED─→ rev789
├─ user123 ─FRIEND_WITH─→ user456
└─ prod456 ─SIMILAR_TO─→ prod789
```

### Querying Neptune

```gremlin
# Gremlin query language (graph traversal)

// Find user's friends
g.V('user123')
  .out('FRIEND_WITH')
  .values('name')

// Find products user's friends bought
g.V('user123')
  .out('FRIEND_WITH')
  .out('PURCHASED')
  .dedup()
  .values('title')

// Product recommendations (similar to what you bought)
g.V('user123')
  .out('PURCHASED')
  .in('SIMILAR_TO')
  .where(P.neq(g.V('user123')))
  .values('title')

// Find suspicious transaction patterns
g.V('transaction123')
  .out('FROM_ACCOUNT')
  .in('SENT_TO')
  .count()
  // If > 100 in 1 minute = fraud alert
```

### Creating Neptune Cluster

```bash
aws neptune create-db-cluster \
  --db-cluster-identifier graph-cluster \
  --engine neptune \
  --engine-version 1.1.0.0 \
  --iam-database-authentication-enabled

aws neptune create-db-instance \
  --db-instance-identifier graph-primary \
  --db-instance-class db.t3.medium \
  --engine neptune \
  --db-cluster-identifier graph-cluster
```

### Neptune Pricing

```
db.t3.medium (2 vCPU, 4 GB RAM):
- ~$0.233/hour = ~$170/month

Storage:
- $0.25 per GB/month

Backups:
- Included

Total: ~$200-500/month
```

---

## DOCUMENTDB (MONGODB ALTERNATIVE)

### What is DocumentDB?

**DocumentDB** = MongoDB-compatible database

```
MongoDB:
├─ Popular document database
├─ JSON documents
├─ Scalable
└─ Open source

DocumentDB:
├─ AWS-managed MongoDB alternative
├─ Drop-in replacement (same API)
├─ AWS monitoring/backups
├─ Fully managed
```

### Document Model

```json
{
  "_id": "user123",
  "name": "John Doe",
  "email": "john@example.com",
  "profile": {
    "age": 30,
    "city": "NYC",
    "interests": ["tech", "gaming"]
  },
  "orders": [
    {"orderId": "order1", "amount": 99.99},
    {"orderId": "order2", "amount": 149.99}
  ]
}
```

### CRUD Operations

```python
from pymongo import MongoClient

client = MongoClient('mongodb://admin:password@docdb-cluster.us-east-1.docdb.amazonaws.com:27017')
db = client['myapp']
users = db['users']

# Create (insert)
users.insert_one({
    '_id': 'user123',
    'name': 'John Doe',
    'email': 'john@example.com',
    'profile': {'age': 30}
})

# Read
user = users.find_one({'_id': 'user123'})

# Update
users.update_one(
    {'_id': 'user123'},
    {'$set': {'profile.age': 31}}
)

# Delete
users.delete_one({'_id': 'user123'})

# Query
young_users = users.find({'profile.age': {'$lt': 25}})
for user in young_users:
    print(user['name'])

# Aggregation
pipeline = [
    {'$match': {'profile.age': {'$gte': 20}}},
    {'$group': {'_id': '$profile.city', 'count': {'$sum': 1}}},
    {'$sort': {'count': -1}}
]
results = users.aggregate(pipeline)
```

### DocumentDB Pricing

```
db.t3.medium (2 vCPU, 4 GB RAM):
- ~$0.207/hour = ~$150/month

Storage:
- $1.00 per GB/month (expensive!)

I/O:
- $0.20 per 1 million I/Os

Total: ~$200-500/month
```

---

## ELASTICACHE (IN-MEMORY CACHING)

### What is ElastiCache?

**ElastiCache** = Managed in-memory cache (Redis or Memcached)

```
Database (slow):
Users → Query RDS → 100ms response

With cache (fast):
Users → Check ElastiCache → Cache hit (1ms!)
                         → Cache miss → Query RDS → Store in cache
```

### Redis vs Memcached

```
Redis:
✅ Data structures (lists, sets, sorted sets)
✅ Persistence (survives restarts)
✅ Transactions
✅ Pub/Sub messaging
└─ More features, slightly slower

Memcached:
✅ Simple key-value only
✅ Ultra-fast
✅ Multi-threaded
└─ Simpler, no persistence
```

### Setting Up Redis Cache

```python
import redis
import json

cache = redis.Redis(
    host='my-cache.abc123.ng.0001.use1.cache.amazonaws.com',
    port=6379,
    decode_responses=True
)

# Cache user data
def get_user(user_id):
    # Check cache first
    cached = cache.get(f'user:{user_id}')
    if cached:
        return json.loads(cached)
    
    # Cache miss - fetch from database
    user = fetch_from_database(user_id)
    
    # Store in cache for 1 hour
    cache.setex(
        f'user:{user_id}',
        3600,  # 1 hour TTL
        json.dumps(user)
    )
    
    return user

# Leaderboard (Redis sorted set)
def update_score(user_id, score):
    cache.zadd('leaderboard', {user_id: score})

def get_top_10():
    return cache.zrange('leaderboard', 0, 9, withscores=True, rev=True)

# Session storage
def store_session(session_id, data):
    cache.setex(f'session:{session_id}', 86400, json.dumps(data))

def get_session(session_id):
    return cache.get(f'session:{session_id}')
```

### ElastiCache Pricing

```
cache.t3.micro (0.5 GB):
- ~$0.017/hour = ~$12/month

cache.t3.medium (3.26 GB):
- ~$0.103/hour = ~$75/month

cache.r6g.large (16.37 GB):
- ~$0.279/hour = ~$200/month

CloudFront data transfer:
- $0.09/GB out
```

---

## OTHER DATABASES

### Timestream (Time-Series)

```
High-throughput time-series database:
├─ 1 million metrics/sec
├─ Auto-scaling
├─ Auto-retention policies
├─ $0.125 per million ingested records

Use: IoT sensors, metrics, stock prices

Query example:
SELECT bin(time, 1h) as hour, avg(temperature)
FROM iot_data
WHERE device_id = 'sensor123'
GROUP BY hour
```

### QLDB (Quantum Ledger Database)

```
Immutable append-only ledger:
├─ Cryptographically verified history
├─ Can't delete/modify past records
├─ Complete audit trail
└─ $0.30 per million requests

Use: Financial transactions, compliance, audit logs
```

### DAX (DynamoDB Accelerator)

```
Cache layer for DynamoDB:
├─ Microsecond latency
├─ Reduces DynamoDB queries
├─ Automatic cache invalidation

Price: Cluster charge ~$0.38/hour + data transfer
Use when: DynamoDB queries are bottleneck
```

---

## COMPARISON — WHEN TO USE

### Database Selection Matrix

| Use Case | Service | Why |
|----------|---------|-----|
| **OLTP (transactions)** | RDS/Aurora | ACID, simple queries |
| **High-scale OLTP** | Aurora | 15 replicas, auto-scale |
| **Key-value store** | DynamoDB | Millions req/sec |
| **OLAP (analytics)** | Redshift | Petabyte-scale, columnar |
| **Document storage** | DocumentDB | JSON-like, flexible schema |
| **Graph queries** | Neptune | Relationships, patterns |
| **Caching** | ElastiCache | Microsecond latency |
| **Time-series** | Timestream | Metrics, IoT |
| **Audit log** | QLDB | Immutable history |

### Quick Decision Tree

```
What data pattern?

Transactions (ACID)?
├─ Low-scale → RDS
├─ High-scale → Aurora
└─ No

Key-value / NoSQL?
├─ Document → DocumentDB
├─ Key-value → DynamoDB
└─ No

Analytics / OLAP?
├─ YES → Redshift
└─ No

Relationships / Graphs?
├─ YES → Neptune
└─ No

Use caching?
├─ YES → ElastiCache
└─ No
```

---

## PRACTICAL EXAMPLES

### Example 1: E-commerce (Multi-database)

```
User registration:
├─ RDS/Aurora (users table, ACID)
└─ ElastiCache (session storage)

Product catalog:
├─ Aurora (products table)
├─ ElastiCache (hot products cache)
└─ Redshift (analytics on product views)

Orders:
├─ Aurora (orders table, ACID transactions)
├─ DynamoDB (order status stream)
└─ Neptune (product recommendations)

Shopping cart:
├─ ElastiCache Redis (fast, expires on checkout)

Analytics:
├─ Redshift (historical sales data)
├─ Timestream (real-time metrics)
```

### Example 2: Real-time Gaming

```
Player data:
├─ Aurora (player profiles, persistent)
├─ ElastiCache Redis (session data, fast)
└─ DynamoDB (leaderboard, scoreboard)

Analytics:
├─ Redshift (player statistics)
├─ Timestream (frame rate, latency metrics)

Social features:
├─ Neptune (friend graph, group membership)
└─ ElastiCache (friend list cache)

Economy:
├─ Aurora (transaction log, ACID)
├─ DynamoDB (wallet/balance, fast)
```

### Example 3: Social Network

```
Core data:
├─ Aurora (user profiles, posts)
├─ ElastiCache (feed cache, 15-30 min)

Relationships:
├─ Neptune (friend graph, follow graph)
└─ Recommendations (similar users)

Real-time metrics:
├─ Timestream (post engagement, likes)

Analytics:
├─ Redshift (user growth, engagement trends)

Content search:
├─ ElastiCache Redis (trending topics)
├─ Redshift Spectrum (historical content)
```

---

## COST OPTIMIZATION

### Total Cost Comparison (1 Million Users)

```
Database approach 1 (RDS only):
- db.r5.xlarge (8 vCPU, 64 GB): ~$2,400/month
- Multi-AZ (x2): ~$4,800/month
- Total: ~$4,800/month

Database approach 2 (Aurora + ElastiCache):
- Aurora 2 nodes (db.t3.small): ~$240/month
- ElastiCache (cache.r6g.xlarge): ~$600/month
- Total: ~$840/month (82% savings!)

Approach 3 (Full stack):
- Aurora: $240/month
- ElastiCache: $600/month
- Redshift (2 nodes): $7,200/month
- Total: ~$8,040/month (but much better performance)
```

### Cost Optimization Tips

```
1. ✅ Use RDS auto-pause (dev/test environments)
2. ✅ Reserved Instances (1-3 year commitment)
3. ✅ Right-size instances (don't over-provision)
4. ✅ Use read replicas instead of vertical scaling
5. ✅ Archive to S3 (cheaper long-term storage)
6. ✅ Use Redshift Spectrum for cold data
7. ✅ DynamoDB on-demand for variable load
8. ✅ ElastiCache only for hot data
9. ✅ Auto-scale DynamoDB based on metrics
10. ✅ Use DAX before scaling DynamoDB
```

---

## CONSISTENCY MODELS (SAP Theory)

### CAP Theorem Applied to AWS

```
CAP Theorem: A distributed system can guarantee at most 2 of 3:
├─ Consistency: Every read returns the latest write
├─ Availability: Every request gets a response
├─ Partition tolerance: System works despite network failures
└─ In practice: Network partitions WILL happen, so choose C or A

AWS database mapping:

CP (Consistency + Partition tolerance): Sacrifice availability
├─ Aurora: Strong consistency within region (synchronous replication)
├─ RDS Multi-AZ: Synchronous standby (consistent, brief failover)
├─ DynamoDB Transactions: Serializable isolation
└─ Trade-off: May return errors during partition/failover

AP (Availability + Partition tolerance): Sacrifice consistency
├─ DynamoDB (default reads): Eventually consistent
├─ DynamoDB Global Tables: Last-writer-wins across regions
├─ S3: Eventually consistent for overwrites (was, now strong)
├─ ElastiCache: Available but may serve stale data during failover
└─ Trade-off: May return stale data briefly

CA (Consistency + Availability): Not partition tolerant
├─ Single-node databases (no replication)
├─ NOT possible in distributed systems
├─ Theoretical only — network partitions always possible
└─ AWS: No service claims CA (all are distributed)

Exam trap: "Need strong consistency for financial transactions"
├─ Answer: Aurora with read-after-write consistency
├─ OR: DynamoDB with strongly consistent reads
├─ NOT: DynamoDB default (eventually consistent)
├─ NOT: ElastiCache alone (stale data risk)
```

### Consistency Levels Per AWS Service

```
Aurora/RDS:
├─ Read from primary: Strong consistency (always latest data)
├─ Read from replica: Eventual consistency (replication lag)
│  ├─ Aurora replica lag: Typically <100ms
│  └─ RDS replica lag: Can be seconds under load
├─ Read-after-write: Supported on primary
└─ Exam: "Need latest data" → read from primary/writer endpoint

DynamoDB:
├─ Eventually consistent read (default):
│  ├─ May return stale data (usually <1 second)
│  ├─ 2x read throughput (half the cost)
│  └─ Use for: Product catalogs, user profiles
├─ Strongly consistent read:
│  ├─ Always returns latest write
│  ├─ 1x read throughput (full cost)
│  ├─ Only available on table's region (not global)
│  └─ Use for: Financial records, inventory counts
├─ Transactional reads/writes:
│  ├─ ACID transactions across multiple items/tables
│  ├─ 2x cost of standard reads/writes
│  ├─ Serializable isolation level
│  └─ Use for: Order processing, account transfers
└─ Global Tables: Eventually consistent across regions
   ├─ Replication lag: Typically <1 second
   ├─ Conflict resolution: Last-writer-wins
   └─ No cross-region strongly consistent reads

ElastiCache Redis:
├─ Standalone: Strong consistency (single node)
├─ Cluster mode: Eventually consistent across shards
├─ Replicas: Asynchronous (eventual consistency)
└─ Use pattern: Cache-aside with TTL (accept staleness)

S3:
├─ Read-after-write: Strong consistency (since Dec 2020)
├─ All operations: Strongly consistent (PUT, DELETE, LIST)
├─ Exam trap: OLD exam questions may say S3 is eventually consistent
│  This was true before Dec 2020, now WRONG
└─ Exception: Bucket configuration changes (eventual, seconds)
```

### Read Your Own Writes (RYOW)

```
Problem: User writes data, immediately reads, gets OLD data

Scenario:
1. User updates profile (write to primary)
2. App reads profile from replica (stale data)
3. User sees OLD profile → confusion

Solutions per service:

RDS/Aurora:
├─ Solution 1: Read from writer endpoint after writes
├─ Solution 2: Use proxy with read-write splitting awareness
├─ Aurora: Reader endpoint may return stale for ~100ms
└─ Pattern: Write → Read from primary → Return → Cache

DynamoDB:
├─ Solution: Use ConsistentRead=true after writes
├─ Cost: 2x read capacity consumed
├─ Or: Return the written data directly (skip read)
└─ Pattern: Write → Return written data to caller

ElastiCache:
├─ Solution: Write-through cache (update cache on write)
├─ Or: Cache invalidation (delete cache key on write)
├─ Or: Short TTL (accept brief staleness)
└─ Pattern: Write DB → Invalidate cache → Next read populates

Exam scenario: "Users see stale data after updating profile"
├─ Cause: Reading from replica, not primary
├─ Fix 1: Read from writer endpoint (simple, more load on primary)
├─ Fix 2: Session affinity to primary for N seconds after write
├─ Fix 3: Return written data directly in API response
└─ NOT: "Add more replicas" (makes it worse)
```

---

## DYNAMODB STREAMS (SAP — Event-Driven Data)

```
What: Ordered log of every change to a DynamoDB table (insert, update, delete)

How it works:
├─ Enable Streams on a DynamoDB table
├─ Every write → Record appears in stream
├─ Record contains: Old image (before), New image (after), or both
├─ Stream retained for 24 hours
├─ Consumers: Lambda (most common), Kinesis Data Streams, custom
└─ Ordering: Per-item ordering guaranteed (same partition key = ordered)

Stream view types:
├─ KEYS_ONLY: Only the partition key and sort key
├─ NEW_IMAGE: Entire item after the change
├─ OLD_IMAGE: Entire item before the change
├─ NEW_AND_OLD_IMAGES: Both before and after (most useful)
└─ Exam: "Need to know what changed" → NEW_AND_OLD_IMAGES

Common patterns:

1. Cross-region replication (DynamoDB Global Tables use this internally)
2. Event-driven processing:
   ├─ Item inserted → Lambda → Send welcome email
   ├─ Item updated → Lambda → Invalidate cache
   └─ Item deleted → Lambda → Archive to S3
3. Audit log: Stream every change to S3 (complete history)
4. Materialized views: Build aggregated table from changes
5. Search sync: Stream changes to OpenSearch for full-text search

Lambda + DynamoDB Streams:
├─ Lambda polls stream automatically (event source mapping)
├─ Batch size: 1-10,000 records per invocation
├─ Parallelization: Up to 10 concurrent Lambda per shard
├─ Error handling: Retry entire batch, bisect on failure, DLQ
└─ Cost: DynamoDB Streams reads are free, Lambda invocation charged

Exam scenario: "Need to trigger action when DynamoDB item changes"
├─ Answer: DynamoDB Streams + Lambda
├─ NOT: Polling DynamoDB repeatedly (expensive, inefficient)
├─ NOT: SNS (DynamoDB doesn't natively publish to SNS)

Exam scenario: "Replicate DynamoDB changes to OpenSearch for search"
├─ Answer: DynamoDB Streams → Lambda → OpenSearch
├─ Near real-time search indexing
```

---

## SHARDING & PARTITIONING STRATEGIES (SAP)

### DynamoDB Partition Strategy

```
DynamoDB automatically partitions data by partition key.

Good partition key:
├─ High cardinality (many unique values)
├─ Uniform distribution (requests spread evenly)
├─ Examples: user_id, order_id, device_id
└─ Each partition: 10GB storage, 3000 RCU, 1000 WCU

Bad partition key:
├─ Low cardinality (few values)
├─ Hot partition (one key gets most traffic)
├─ Examples: status (active/inactive), date, country
└─ Hot partition: Throttling even with capacity available

Hot partition problem:
├─ Table has 10,000 WCU total
├─ 10 partitions → 1,000 WCU each
├─ One partition key gets 5,000 writes/sec
├─ Throttled! Even though table has capacity
└─ Fix: Better partition key design

Strategies for even distribution:

1. Composite key: partition_key + sort_key
   ├─ user_id (PK) + timestamp (SK)
   ├─ Spreads per-user data across time
   └─ Query: Get all items for user_id, sorted by time

2. Write sharding (scatter pattern):
   ├─ Append random suffix to partition key
   ├─ date#1, date#2, date#3 (instead of just date)
   ├─ Spreads writes across N partitions
   ├─ Cost: Must query all N suffixes for aggregation
   └─ Use for: High-volume time-series, counters

3. GSI overloading:
   ├─ Single GSI with generic attributes (GSI1PK, GSI1SK)
   ├─ Reuse GSI for multiple access patterns
   ├─ Single-table design (all entities in one table)
   └─ Advanced: Reduces cost (fewer tables/indexes)
```

### RDS/Aurora Read Scaling

```
Scaling reads (not sharding, but exam-relevant):

Vertical scaling:
├─ Bigger instance → more connections, more IOPS
├─ Limit: Largest instance available
├─ Downtime: Yes (instance class change)
└─ Use when: Single queries are slow (CPU-bound)

Read replicas:
├─ Up to 5 (RDS) or 15 (Aurora) replicas
├─ Asynchronous replication
├─ Read traffic distributed across replicas
├─ Aurora Auto Scaling: Add/remove replicas based on load
└─ Use when: Read-heavy workload (80%+ reads)

Aurora Serverless v2:
├─ Auto-scales compute (0.5 to 128 ACUs)
├─ No replica management needed
├─ Scales in seconds (not minutes)
├─ Cost: Pay per ACU-hour used
└─ Use when: Unpredictable workload, spiky traffic

Caching layer:
├─ ElastiCache in front of database
├─ Cache-aside pattern: Check cache → miss → query DB → populate cache
├─ Reduces DB load by 80-95%
├─ Sub-millisecond reads
└─ Use when: Same data read repeatedly (product pages, user sessions)

Exam decision tree for read scaling:
├─ "Database CPU high, mostly reads" → Add read replicas
├─ "Same queries repeated" → Add ElastiCache caching
├─ "Unpredictable spikes" → Aurora Serverless v2
├─ "Reads from multiple regions" → Aurora Global Database
└─ "Single slow query" → Optimize query/indexes first
```

---

## DATABASE MIGRATION DECISION TREE (SAP)

### The 7Rs of Migration

```
Applied to databases specifically:

1. Rehost (Lift and Shift)
   ├─ Move database AS-IS to AWS
   ├─ EC2 + self-managed DB (same engine)
   ├─ DMS for data migration
   ├─ Fastest, lowest risk
   ├─ No optimization benefit
   └─ Example: Oracle on-prem → Oracle on EC2

2. Replatform (Lift and Reshape)
   ├─ Move to managed service, same engine
   ├─ RDS for the same engine type
   ├─ Moderate effort, reduced ops
   ├─ DMS + SCT for schema conversion
   └─ Example: MySQL on-prem → RDS MySQL

3. Refactor (Re-architect)
   ├─ Change engine or database type entirely
   ├─ Highest effort, highest benefit
   ├─ May require application changes
   └─ Example: Oracle → Aurora PostgreSQL, or SQL Server → DynamoDB

4. Repurchase
   ├─ Switch to SaaS (not self-hosted)
   └─ Example: Self-hosted analytics → Redshift Serverless

5. Retire
   ├─ Decommission database no longer needed
   └─ Often found during migration assessment

6. Retain
   ├─ Keep on-premises (not everything moves)
   ├─ Compliance, latency, or dependency reasons
   └─ Hybrid: Connect via VPN/Direct Connect

7. Relocate
   ├─ VMware Cloud on AWS (move VM as-is)
   └─ Minimal changes
```

### Migration Service Selection

```
AWS DMS (Database Migration Service):
├─ Continuous data replication (CDC — Change Data Capture)
├─ Supports: Homogeneous (MySQL → MySQL) and heterogeneous
├─ Minimal downtime (replicates while source is live)
├─ Cost: Instance running DMS + data transfer
└─ Use for: Most database migrations

AWS SCT (Schema Conversion Tool):
├─ Converts schema between different engines
├─ Example: Oracle stored procedures → PostgreSQL functions
├─ Generates conversion report (% automated, % manual)
├─ Free tool (runs locally)
└─ Use for: Heterogeneous migrations (different engines)

Migration patterns:

Homogeneous (same engine):
├─ DMS alone (no schema conversion needed)
├─ Or: Native tools (mysqldump, pg_dump, Oracle Data Pump)
├─ Or: Aurora migration (direct RDS snapshot import)
└─ Easiest path

Heterogeneous (different engine):
├─ SCT converts schema first
├─ DMS migrates data
├─ Application testing (SQL differences)
├─ Higher risk, more testing needed
└─ Example: Oracle → PostgreSQL

Large database (>10TB):
├─ DMS may be too slow over network
├─ Snowball Edge: Physical device for initial load
├─ DMS for ongoing CDC (changes since Snowball shipped)
├─ Or: S3 as staging (export → S3 → import)
└─ Timeline: Snowball ships in days, DMS syncs remaining

Decision:
├─ Same engine + simple: Native tools or DMS
├─ Same engine + minimal downtime: DMS with CDC
├─ Different engine: SCT + DMS
├─ Very large (>10TB): Snowball + DMS CDC
├─ Real-time sync needed: DMS ongoing replication
└─ One-time migration: DMS full load, then cutover
```

---

## DATA ANALYTICS SERVICES (SAA + SAP)

### Analytics Service Map

```
AWS has a complete analytics stack. Know WHICH service for WHICH job:

Data Sources → Ingestion → Storage → Processing → Analysis → Visualization

INGESTION (get data into AWS):
├─ Kinesis Data Streams: Real-time streaming (custom consumers)
├─ Kinesis Data Firehose: Streaming → S3/Redshift/OpenSearch (managed delivery)
├─ AWS DMS: Database replication/migration
├─ AWS DataSync: File transfer (on-prem → S3/EFS)
└─ Direct upload: S3 API, CLI

STORAGE (data lake):
├─ S3: Central data lake (cheapest, most scalable)
├─ Lake Formation: Governance layer on top of S3 data lake
│  ├─ Fine-grained access control (column/row level)
│  ├─ Data catalog (what data exists, where, who owns it)
│  ├─ Cross-account sharing
│  └─ Exam: "Data lake governance" = Lake Formation
└─ Redshift: Structured data warehouse (SQL analytics)

PROCESSING (transform data):
├─ AWS Glue: Serverless ETL (Extract, Transform, Load)
│  ├─ Crawlers: Auto-discover schema in S3 (create table definitions)
│  ├─ ETL jobs: Transform data (Python/Spark)
│  ├─ Data Catalog: Metadata store (table definitions, schema)
│  ├─ Cost: Per DPU-hour (~$0.44/DPU/hour)
│  └─ Exam: "Serverless ETL" = Glue, "Schema discovery" = Glue Crawler
├─ EMR (Elastic MapReduce): Managed Hadoop/Spark cluster
│  ├─ For: Heavy data processing (petabyte-scale)
│  ├─ Frameworks: Spark, Hive, Presto, HBase, Flink
│  ├─ Cost: EC2 instances + EMR premium (~15%)
│  └─ Exam: "Hadoop", "Spark cluster", "big data processing" = EMR
└─ Kinesis Data Analytics: Real-time SQL/Flink on streams
   └─ Exam: "Real-time aggregation on streaming data" = Kinesis Analytics

ANALYSIS (query data):
├─ Athena: Serverless SQL queries directly on S3
│  ├─ No infrastructure to manage
│  ├─ Pay per query ($5 per TB scanned)
│  ├─ Uses Glue Data Catalog for table definitions
│  ├─ Supports: CSV, JSON, Parquet, ORC, Avro
│  ├─ Optimization: Use Parquet/ORC (columnar → scan less data → cheaper)
│  └─ Exam: "Query S3 data with SQL, no servers" = Athena
├─ Redshift: Data warehouse for structured analytics
│  ├─ Columnar storage, massively parallel processing
│  ├─ Petabyte-scale
│  ├─ Redshift Spectrum: Query S3 directly from Redshift (no loading)
│  └─ Exam: "Data warehouse", "BI analytics" = Redshift
└─ OpenSearch (Elasticsearch): Full-text search + log analytics
   ├─ Kibana dashboards (visualization)
   └─ Exam: "Search", "log analytics", "clickstream analysis" = OpenSearch

VISUALIZATION:
├─ QuickSight: Managed BI dashboards
│  ├─ Connects to: Athena, Redshift, RDS, S3
│  ├─ SPICE: In-memory engine for fast dashboards
│  ├─ Cost: $9-18/user/month
│  └─ Exam: "Dashboard", "visualization", "BI" = QuickSight
└─ Third-party: Tableau, Grafana (also supported)
```

### Common Analytics Patterns

```
Pattern 1: Ad-hoc S3 queries (cheapest)
├─ S3 (data) → Glue Crawler (schema) → Athena (SQL query)
├─ Cost: Pay per query only ($5/TB scanned)
├─ Use for: Occasional analysis, CloudTrail log queries
└─ Optimization: Store data as Parquet (10x less scanning)

Pattern 2: Data warehouse (structured analytics)
├─ Sources → Glue ETL → Redshift → QuickSight dashboards
├─ Cost: Redshift cluster ($0.25/hour minimum)
├─ Use for: Business intelligence, regular reporting
└─ Alternative: Redshift Serverless (pay per RPU-hour)

Pattern 3: Real-time analytics
├─ Kinesis Streams → Kinesis Analytics → Real-time dashboard
├─ OR: Kinesis Streams → Lambda → DynamoDB → API → Dashboard
├─ Cost: Per shard + per analytics processing unit
└─ Use for: Fraud detection, live metrics, IoT monitoring

Pattern 4: Data lake with governance
├─ S3 (raw data) → Lake Formation (access control, catalog)
├─ Athena + Redshift Spectrum query through Lake Formation
├─ Fine-grained: Column-level security, row-level filtering
└─ Use for: Enterprise data lake, compliance, multi-team data sharing

Exam scenario: "Analyze CloudTrail logs across all accounts"
├─ Answer: S3 (log storage) + Athena (SQL queries)
├─ NOT: Redshift (overkill for log queries)
├─ Cost: Nearly free (pay per query, logs already in S3)

Exam scenario: "Build BI dashboard refreshed daily"
├─ Answer: Glue ETL → Redshift → QuickSight
├─ NOT: Athena (too slow for dashboard queries on large datasets)

Exam scenario: "Real-time fraud detection on payment stream"
├─ Answer: Kinesis Data Streams → Kinesis Data Analytics (SQL/Flink)
├─ NOT: Athena (not real-time, batch only)
├─ NOT: EMR (too much overhead for streaming)
```

---

## BEST PRACTICES

```
1. ✅ Multi-AZ for production databases
2. ✅ Automated backups enabled
3. ✅ Encryption at rest (KMS)
4. ✅ Encryption in transit (TLS)
5. ✅ Parameter groups for config management
6. ✅ Read replicas for scaling reads
7. ✅ CloudWatch monitoring + alarms
8. ✅ Enhanced Monitoring (database metrics)
9. ✅ Regular backup testing (restore verification)
10. ✅ Database Activity Streams (audit logs)
```

### Performance Best Practices

```
RDS/Aurora:
1. ✅ Indexes on foreign keys
2. ✅ Avoid N+1 queries
3. ✅ Use connection pooling
4. ✅ Batch inserts
5. ✅ Archive old data

DynamoDB:
1. ✅ Design access patterns first
2. ✅ Use partition key wisely
3. ✅ Denormalize data
4. ✅ Use batch operations
5. ✅ Monitor hot partitions

Redshift:
1. ✅ Create sort keys
2. ✅ Compress columns
3. ✅ Use distribution keys
4. ✅ Vacuum regularly
5. ✅ Analyze query plans
```

### Security Best Practices

```
1. ✅ VPC (not publicly accessible)
2. ✅ Security groups (restrict IP ranges)
3. ✅ IAM database authentication
4. ✅ Encryption at rest (KMS)
5. ✅ Encryption in transit (TLS)
6. ✅ Database Activity Streams (audit)
7. ✅ CloudTrail logging
8. ✅ Regular security patches
9. ✅ Strong passwords (unique per user)
10. ✅ Enable backtrack (Aurora)
```

---

## MONITORING & TROUBLESHOOTING

### CloudWatch Metrics

```bash
# CPU utilization
aws cloudwatch get-metric-statistics \
  --namespace AWS/RDS \
  --metric-name CPUUtilization \
  --dimensions Name=DBInstanceIdentifier,Value=my-database \
  --start-time 2024-11-01T00:00:00Z \
  --end-time 2024-11-02T00:00:00Z \
  --period 3600 \
  --statistics Average

# Database connections
aws cloudwatch get-metric-statistics \
  --namespace AWS/RDS \
  --metric-name DatabaseConnections \
  --dimensions Name=DBInstanceIdentifier,Value=my-database \
  --statistics Average

# Replication lag
aws cloudwatch get-metric-statistics \
  --namespace AWS/RDS \
  --metric-name AuroraBinlogReplicaLag \
  --statistics Average
```

### Common Issues & Solutions

```
High CPU:
- Add read replica (distribute reads)
- Optimize slow queries (EXPLAIN ANALYZE)
- Increase instance size

High latency:
- Enable query cache (ElastiCache)
- Add indexes on WHERE/JOIN columns
- Increase IOPS

Replication lag:
- Increase read replica instance size
- Reduce write load
- Check network connectivity

Connection errors:
- Check security group rules
- Verify database is running
- Check connection pool exhaustion
```

