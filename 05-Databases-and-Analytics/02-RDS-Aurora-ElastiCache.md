# RDS, Aurora & ElastiCache — Database & Caching Guide

> **Notion tip:** Type /table of contents at the top of this page to get a clickable outline of all sections.

---

## FUNDAMENTAL CONCEPTS — MANAGED DATABASES & CACHING

### Why Use Managed Databases Instead of Self-Managed

```
Self-managed database (EC2 + MySQL):
├─ You install MySQL on EC2
├─ You configure replication
├─ You set up backups (cron + mysqldump)
├─ You patch MySQL when security updates come out
├─ You handle failover (write scripts, test them)
├─ You monitor disk space, connections, slow queries
├─ You troubleshoot at 3 AM when it crashes
└─ Estimated ops time: 20-40 hours/month

Managed database (RDS):
├─ AWS installs and configures the engine
├─ AWS handles patching (automated maintenance window)
├─ AWS runs automated backups (point-in-time recovery)
├─ AWS provides Multi-AZ failover (automatic, <2 minutes)
├─ AWS provides read replicas (one click to create)
├─ AWS provides monitoring (CloudWatch integration)
├─ You focus on: Schema, queries, application logic
└─ Estimated ops time: 2-5 hours/month

Trade-off:
├─ RDS costs ~20% more than raw EC2 + self-managed
├─ But saves 80% of ops time
├─ Net result: Almost always cheaper total cost of ownership
└─ Exam default: ALWAYS choose managed unless question
   specifically requires OS-level access or exotic engine
```

### RDS vs Aurora vs ElastiCache — When to Use Each

```
These three services solve DIFFERENT problems:

RDS = "I need a traditional SQL database"
├─ Standard relational database (MySQL, PostgreSQL, Oracle, SQL Server)
├─ ACID transactions, complex queries, JOINs
├─ Up to 5 read replicas
├─ Multi-AZ for HA (synchronous standby)
├─ Cost: Moderate
└─ Use when: Standard web app, existing schema, familiar engines

Aurora = "I need a BETTER SQL database"
├─ AWS-reimplemented MySQL/PostgreSQL (compatible, not identical)
├─ 5x faster than MySQL, 3x faster than PostgreSQL (AWS claims)
├─ Up to 15 read replicas (vs 5 for RDS)
├─ 6 copies of data across 3 AZs (vs 2 for RDS Multi-AZ)
├─ Auto-scaling storage (up to 128 TB, no pre-provisioning)
├─ Aurora Serverless: Auto-scales compute too (pay per ACU-second)
├─ Aurora Global: Cross-region replication <1 second lag
├─ Cost: 20-30% more than RDS, but higher performance
└─ Use when: Need more performance, more replicas, or global reach

ElastiCache = "My database is too slow for repeated reads"
├─ In-memory cache (Redis or Memcached)
├─ Sub-millisecond latency (100x faster than database)
├─ NOT a database replacement — sits IN FRONT of database
├─ Reduces database load by caching frequent queries
├─ Also: Session storage, real-time leaderboards, pub/sub
├─ Cost: Pay for cache node instances
└─ Use when: Same data read repeatedly, need <1ms response

Combined pattern (most production apps):
├─ Aurora: Primary database (transactions, writes)
├─ ElastiCache Redis: Cache layer (frequent reads, sessions)
├─ Read flow: App → Cache hit? → Yes: Return cached (0.5ms)
│                              → No: Query Aurora (5ms) → Cache it → Return
├─ Write flow: App → Write to Aurora → Invalidate cache
└─ Result: 90%+ cache hit rate, database load reduced by 10x
```

---

## RDS OVERVIEW

### What is RDS?

**RDS** = Relational Database Service (managed SQL databases)

**What AWS manages** (you don't have to):
```
✅ Hardware provisioning
✅ Database patching & updates
✅ Automated backups
✅ Multi-AZ failover
✅ Read replicas
✅ Monitoring & alarms
✅ Encryption at rest/transit
```

**What you manage**:
```
✅ Database schema
✅ User accounts & permissions
✅ SQL queries
✅ Application connection strings
✅ Performance tuning (indexes, etc.)
```

### Supported Databases

```
Open-source:
├─ MySQL (most popular)
├─ PostgreSQL (feature-rich)
├─ MariaDB (MySQL drop-in replacement)
└─ Amazon Aurora (AWS-optimized, higher cost)

Commercial:
├─ Oracle Database
└─ Microsoft SQL Server
```

### Instance Types

```
Burstable (Moderate load, cost-optimized):
├─ db.t3.micro    (1 vCPU, 1 GB RAM)  → $0.017/hour
├─ db.t3.small    (1 vCPU, 2 GB RAM)  → $0.034/hour
├─ db.t3.medium   (2 vCPU, 4 GB RAM)  → $0.068/hour
└─ db.t3.large    (2 vCPU, 8 GB RAM)  → $0.136/hour

General Purpose (Balanced, most common):
├─ db.m5.large    (2 vCPU, 8 GB RAM)   → $0.203/hour
├─ db.m5.xlarge   (4 vCPU, 16 GB RAM)  → $0.406/hour
└─ db.m5.2xlarge  (8 vCPU, 32 GB RAM)  → $0.812/hour

Memory Optimized (High performance):
├─ db.r5.large    (2 vCPU, 16 GB RAM)  → $0.384/hour
├─ db.r5.xlarge   (4 vCPU, 32 GB RAM)  → $0.768/hour
└─ db.r5.2xlarge  (8 vCPU, 64 GB RAM)  → $1.536/hour
```

### Storage Types

```
General Purpose (gp3, default):
├─ Cost: $0.115/GB/month
├─ IOPS: 3,000-16,000
├─ Throughput: 125-1,000 MB/s
└─ Best for: Most workloads

Provisioned IOPS (io1, high-performance):
├─ Cost: $0.125/GB/month + $0.10/IOPS/month
├─ IOPS: 64,000-256,000
├─ Throughput: 256-4,000 MB/s
└─ Best for: High-transaction databases

Magnetic (gp2, legacy):
├─ Cost: $0.10/GB/month
├─ Performance: Lower (not recommended)
└─ Legacy, use gp3 instead
```

### Creating RDS Instance

```bash
# Step 1: Create security group
aws ec2 create-security-group --group-name rds-sg \
  --description "RDS security group"
# sg-rds

# Step 2: Allow inbound from application
aws ec2 authorize-security-group-ingress --group-id sg-rds \
  --protocol tcp --port 3306 --source-security-group-id sg-web
  # Allows web server security group to connect

# Step 3: Create RDS instance
aws rds create-db-instance \
  --db-instance-identifier mydb \
  --db-instance-class db.t3.micro \
  --engine mysql \
  --master-username admin \
  --master-user-password MyPassword123! \
  --allocated-storage 100 \
  --storage-type gp3 \
  --iops 3000 \
  --vpc-security-group-ids sg-rds \
  --db-subnet-group-name default \
  --multi-az \
  --backup-retention-period 7 \
  --storage-encrypted \
  --enable-cloudwatch-logs-exports error,general,slowquery

# Step 4: Wait for creation (5-10 minutes)
aws rds describe-db-instances --db-instance-identifier mydb \
  --query 'DBInstances[0].DBInstanceStatus'
# Output: creating → available

# Step 5: Get connection endpoint
aws rds describe-db-instances --db-instance-identifier mydb \
  --query 'DBInstances[0].Endpoint'
# Output: {
#   "Address": "mydb.c9akciq32.us-east-1.rds.amazonaws.com",
#   "Port": 3306
# }

# Step 6: Connect from application
mysql -h mydb.c9akciq32.us-east-1.rds.amazonaws.com \
  -u admin -p MyPassword123!
```

### Multi-AZ Deployment

**What it is**: Primary database + synchronous replica in different AZ

```
Normal (Single AZ):
Application → Primary DB (us-east-1a)
             └─ Backup in S3

If instance fails:
- Manual failover needed (30+ min downtime)
- Or launch new instance from backup

Multi-AZ (Recommended):
Application → Primary DB (us-east-1a)
             ↓ Synchronous replication
             Standby Replica (us-east-1b)
             └─ Automatic failover (2 min)

If primary fails:
- Automatic failover to standby (2 minutes downtime)
- DNS updated automatically
- Application reconnects seamlessly
```

**Cost impact**:
```
Single AZ:      $100/month
Multi-AZ:       $200/month (+100%, but worth it!)

Includes:
✅ Automatic failover
✅ Synchronous replication
✅ Better availability (99.95%)
```

**Enable Multi-AZ**:
```bash
# At creation
aws rds create-db-instance --db-instance-identifier mydb \
  --multi-az

# On existing instance (causes brief downtime)
aws rds modify-db-instance --db-instance-identifier mydb \
  --multi-az --apply-immediately
```

### Read Replicas

**What it is**: Asynchronous copy of database for read-only access

```
Primary DB (us-east-1a)
├─ Handles writes
├─ Async replication
└─ Read Replicas:
   ├─ Replica 1 (us-east-1b) - Async copy, read-only
   ├─ Replica 2 (us-west-2) - Across region
   └─ Replica 3 (us-west-1) - Cross-region

Use case: Distribute read traffic
- Analytics queries → Replica 1 (no impact on primary)
- Reporting → Replica 2 (separate region)
- Backup → Replica 3 (disaster recovery)
```

**Creating read replicas**:

```bash
# Create read replica in same AZ
aws rds create-db-instance-read-replica \
  --db-instance-identifier mydb-replica \
  --source-db-instance-identifier mydb \
  --availability-zone us-east-1b

# Create cross-region read replica (disaster recovery)
aws rds create-db-instance-read-replica \
  --db-instance-identifier mydb-replica-west \
  --source-db-instance-identifier mydb \
  --region us-west-2
```

**Replication lag**:
```
Same AZ:         < 10ms (essentially real-time)
Cross-AZ:        10-50ms
Cross-region:    100-500ms (eventually consistent)

Use for:
✅ Read replicas in same AZ: Load distribution
✅ Cross-region replicas: Disaster recovery, local reads
```

**Promoting read replica (failover)**:

```bash
# If primary fails, promote read replica to standalone
aws rds promote-read-replica --db-instance-identifier mydb-replica

# Result: Replica becomes standalone (read+write enabled)
# DNS updated: Now primary for writes
# Original primary: Can keep running or delete
```

### Backups

```
Automated Backups (default):
├─ Retention: 1-35 days (default 7)
├─ Cost: Free (charges for storage)
├─ Frequency: Daily
├─ Point-in-time recovery: Yes (to any second)
└─ Stored in: S3 (behind scenes)

Manual Snapshots:
├─ Created on-demand
├─ Cost: ~$0.10/GB/month (stored until deleted)
├─ Retention: Until deleted (won't auto-delete)
└─ Use for: Long-term retention, compliance
```

**Creating snapshots**:

```bash
# Create manual snapshot
aws rds create-db-snapshot \
  --db-snapshot-identifier mydb-backup-2024-01-15 \
  --db-instance-identifier mydb

# List snapshots
aws rds describe-db-snapshots \
  --query 'DBSnapshots[].[DBSnapshotIdentifier,CreateTime,SnapshotCreateTime]'

# Restore from snapshot
aws rds restore-db-instance-from-db-snapshot \
  --db-instance-identifier mydb-restored \
  --db-snapshot-identifier mydb-backup-2024-01-15

# Delete snapshot (free up storage)
aws rds delete-db-snapshot \
  --db-snapshot-identifier mydb-backup-2024-01-10
```

---

## AURORA OVERVIEW

### What is Aurora?

**Aurora** = AWS's high-performance, cloud-optimized relational database

**Compatibility**:
```
MySQL-compatible: Drop-in replacement for MySQL 8.0
PostgreSQL-compatible: Drop-in replacement for PostgreSQL 15

Difference from RDS:
✅ Better performance (5-10x faster writes)
✅ Better availability (99.99% with no Multi-AZ cost)
✅ Auto-scaling storage (grows with data)
✅ Instant failover (< 30 sec vs 2 min RDS)
✅ Read replicas included (up to 15)
❌ More expensive

When to use:
✅ Mission-critical apps (high availability needed)
✅ High-performance apps (write-heavy)
✅ Scaling beyond single database
❌ Simple apps (RDS cheaper)
```

### Aurora Instance Types

```
Similar to RDS but:
├─ db.t3.medium   (2 vCPU, 4 GB)  → $0.085/hour (cheaper than RDS!)
├─ db.r5.large    (2 vCPU, 16 GB) → $0.384/hour
└─ db.r5.2xlarge  (8 vCPU, 64 GB) → $1.536/hour

Key difference: No storage cost!
Aurora: $0.385/hour for instance only
RDS MySQL: $0.136/hour + $0.115/GB storage

So 1TB database:
RDS: $0.136/hour + ($0.115 × 1000GB)/730 = $0.295/hour total
Aurora: $0.385/hour (cheaper for large databases!)
```

### Aurora Clusters

**What it is**: Cluster of Aurora nodes with shared storage

```
Aurora Cluster:
├─ Primary Instance (write-only)
│  └─ Accepts all writes
├─ Aurora Replicas 1-14 (read-only)
│  └─ Read-only copies, automatic failover
└─ Shared Storage Layer
   └─ All nodes access same data (no replication lag!)

Features:
✅ Instant failover (< 30 sec)
✅ No read replication lag (shared storage)
✅ Auto-scaling: Up to 15 read replicas
✅ Built-in read/write splitting
```

**Creating Aurora cluster**:

```bash
# Step 1: Create Aurora cluster
aws rds create-db-cluster \
  --db-cluster-identifier my-aurora \
  --engine aurora-mysql \
  --engine-version 8.0.mysql_aurora.3.02.0 \
  --master-username admin \
  --master-user-password MyPassword123! \
  --database-name mydb \
  --storage-encrypted

# Step 2: Create primary instance
aws rds create-db-instance \
  --db-instance-identifier my-aurora-primary \
  --db-instance-class db.r5.large \
  --engine aurora-mysql \
  --db-cluster-identifier my-aurora

# Step 3: Create read replicas (for load distribution)
for i in {1..2}; do
  aws rds create-db-instance \
    --db-instance-identifier my-aurora-replica-$i \
    --db-instance-class db.r5.large \
    --engine aurora-mysql \
    --db-cluster-identifier my-aurora
done

# Result: Aurora cluster with 1 primary + 2 read replicas
```

**Read/Write splitting**:

```
Application code:

# Write endpoint (always primary)
db = mysql.connect(
  host='my-aurora.cluster-c9akciq32.us-east-1.rds.amazonaws.com',
  user='admin'
)
db.execute('INSERT INTO users ...')  # Primary

# Read endpoint (load balances across replicas)
db_read = mysql.connect(
  host='my-aurora.cluster-ro-c9akciq32.us-east-1.rds.amazonaws.com',  # -ro = read-only
  user='admin'
)
result = db_read.query('SELECT * FROM users')  # Replica 1 or 2
```

### Aurora Auto Scaling

**What it is**: Automatically add/remove read replicas based on load

```bash
aws application-autoscaling create-scalable-target \
  --service-namespace rds \
  --resource-id cluster:my-aurora \
  --scalable-dimension rds:cluster:DesiredReadReplicaCount \
  --min-capacity 1 \
  --max-capacity 15

aws application-autoscaling put-scaling-policy \
  --service-namespace rds \
  --scalable-target-action file://policy.json
```

### Aurora Global Database

**What it is**: Database replicated across regions (disaster recovery)

```
Primary Region (us-east-1):
├─ Primary Cluster
└─ Accepts all writes

Secondary Regions (eu-west-1, ap-southeast-1):
├─ Read-only replicas
├─ Replication lag: < 1 second
└─ Can promote to primary if region fails
```

**Use case**:
```
✅ Mission-critical apps
✅ Disaster recovery (entire region failure)
✅ Local read access (EU users read from EU)
❌ Expensive (replicated across regions)
```

---

## ELASTICACHE OVERVIEW

### What is ElastiCache?

**ElastiCache** = Managed in-memory caching service

**What it caches**:
```
Database queries (expensive to recalculate)
API responses (don't re-fetch every time)
Session data (user login info)
Frequently accessed data
```

**Performance**:
```
Database query:     100-500ms (slow)
Cache hit:          < 1ms (fast!)

With caching:
First request:      Query DB (100ms) → Store in cache
Second request:     Cache hit (< 1ms) → Return cached
Third request:      Cache hit (< 1ms) → Return cached
Fourth request:     Cache hit (< 1ms) → Return cached
...
```

### Two Types of ElastiCache

#### 1. Redis

```
What it is: In-memory data store with advanced features

Data types:
├─ Strings (simple key-value)
├─ Lists (ordered collections)
├─ Sets (unique collections)
├─ Sorted Sets (ranked collections)
├─ Hashes (like objects/dicts)
└─ HyperLogLog (cardinality estimation)

Features:
✅ Atomic operations (safe concurrent updates)
✅ Expiration (auto-delete old keys)
✅ Transactions (MULTI/EXEC)
✅ Pub/Sub messaging
✅ Persistence to disk
✅ Replication (high availability)

Use cases:
✅ Session storage
✅ Cache layer
✅ Leaderboards (sorted sets)
✅ Real-time analytics
✅ Message queues (lists)
```

#### 2. Memcached

```
What it is: Simpler, older caching system

Data types:
└─ Strings only (key-value)

Features:
✅ Simple (fast, fewer bugs)
✅ Multi-threaded (better on multi-core)
❌ No persistence
❌ No transactions
❌ No replication (no HA)

Use cases:
✅ Simple caching (objects, HTML fragments)
✅ Session storage (stateless)
❌ Complex data structures
❌ High availability needed
```

### Redis vs Memcached

| Feature | Redis | Memcached |
|---------|-------|----------|
| Data Types | Complex | Strings only |
| Persistence | Yes (disk) | No |
| Replication | Yes | No |
| Expiration | Yes | Yes |
| Performance | Slightly slower | Fastest |
| HA | Yes (cluster mode) | No |
| Use Case | Complex scenarios | Simple caching |
| **Recommendation** | ⭐ Use Redis | Memcached if you know why |

### Creating ElastiCache (Redis)

```bash
# Step 1: Create security group
aws ec2 create-security-group --group-name redis-sg \
  --description "Redis security group"
# sg-redis

# Step 2: Allow inbound from application
aws ec2 authorize-security-group-ingress --group-id sg-redis \
  --protocol tcp --port 6379 --source-security-group-id sg-web

# Step 3: Create cache subnet group
aws elasticache create-cache-subnet-group \
  --cache-subnet-group-name default \
  --cache-subnet-group-description "Default subnet group" \
  --subnet-ids subnet-public-1a subnet-public-1b

# Step 4: Create Redis cluster
aws elasticache create-cache-cluster \
  --cache-cluster-id my-redis \
  --cache-node-type cache.t3.micro \
  --engine redis \
  --engine-version 7.0 \
  --num-cache-nodes 1 \
  --cache-parameter-group-name default.redis7 \
  --engine-log-types "slow-log" \
  --log-delivery-configurations enabled=true,destination-type=cloudwatch-logs,destination-name=redis-logs

# Step 5: Wait for creation
aws elasticache describe-cache-clusters --cache-cluster-id my-redis \
  --show-cache-node-info \
  --query 'CacheClusters[0].CacheNodes[0].Endpoint'
# Output: {
#   "Address": "my-redis.c9akciq32.ng.0001.use1.cache.amazonaws.com",
#   "Port": 6379
# }

# Step 6: Connect from application
redis-cli -h my-redis.c9akciq32.ng.0001.use1.cache.amazonaws.com \
  -p 6379
```

### ElastiCache Cluster Mode

**Disabled (single node or multi-node single shard)**:
```
Single node:
└─ 1 primary + 0 replicas
   └─ No failover, simple

Multi-node (recommended):
└─ 1 primary + 2-5 replicas
   └─ Automatic failover if primary fails
   ├─ But all nodes store SAME data (no sharding)
   └─ Limited by single node memory
```

**Enabled (sharding across multiple nodes)**:
```
Multiple shards:
├─ Shard 1: Primary + 2 replicas (keys 0-16,383)
├─ Shard 2: Primary + 2 replicas (keys 16,384-32,767)
├─ Shard 3: Primary + 2 replicas (keys 32,768-49,151)
└─ ... (up to 250 shards)

Benefits:
✅ Scales beyond single node memory
✅ Distributed across multiple servers
✅ Automatic failover per shard
✅ No single point of failure

Drawbacks:
❌ Application must understand sharding
❌ More complex to manage
❌ Some operations span shards (slower)
```

**Enable cluster mode**:

```bash
aws elasticache create-replication-group \
  --replication-group-description "Redis cluster" \
  --engine redis \
  --cache-node-type cache.r6g.xlarge \
  --num-cache-clusters 3 \
  --automatic-failover-enabled \
  --engine-version 7.0 \
  --cache-parameter-group-name default.redis7 \
  --at-rest-encryption-enabled \
  --transit-encryption-enabled
```

### Using Redis from Application

```python
# Python example with Redis

import redis

# Connect to Redis
r = redis.Redis(
    host='my-redis.c9akciq32.ng.0001.use1.cache.amazonaws.com',
    port=6379,
    decode_responses=True
)

# Set value with expiration (1 hour)
r.setex('user:123:profile', 3600, '{"name": "John", "email": "john@example.com"}')

# Get value
profile = r.get('user:123:profile')
# Returns JSON string

# Lists (cache latest searches)
r.lpush('searches:recent', 'python', 'aws', 'redis')
recent = r.lrange('searches:recent', 0, -1)
# Returns: ['redis', 'aws', 'python']

# Sorted Sets (leaderboard)
r.zadd('leaderboard', {'user1': 1000, 'user2': 1500, 'user3': 900})
top3 = r.zrevrange('leaderboard', 0, 2, withscores=True)
# Returns: [('user2', 1500), ('user1', 1000), ('user3', 900)]

# Increment counter (atomic)
views = r.incr('page:123:views')
# Returns: 1 (then 2, 3, 4, ...)

# Cache invalidation (when data changes)
r.delete('user:123:profile')

# Expiration countdown
ttl = r.ttl('user:123:profile')
# Returns: seconds until expiration
```

---

## COMPARISON — When to Use

### Database Choice Decision Tree

```
Need relational database?
│
├─ YES
│  ├─ Simple app (blog, startup)
│  │  └─ Use RDS MySQL/PostgreSQL
│  │
│  ├─ Mission-critical (high availability)
│  │  ├─ Multi-AZ RDS needed
│  │  └─ Or use Aurora (better HA)
│  │
│  └─ High performance (many users)
│     └─ Use Aurora (5-10x faster)
│
└─ NO (NoSQL needed)
   ├─ Document database → DynamoDB
   ├─ Graph database → Neptune
   └─ Time-series → Timestream
```

### Database Type Comparison

| Feature | RDS MySQL | Aurora | ElastiCache |
|---------|-----------|--------|-------------|
| **Type** | SQL | SQL | Cache |
| **HA** | Multi-AZ | Built-in (99.99%) | Optional |
| **Performance** | Good | Excellent (5-10x) | Ultra-fast |
| **Persistence** | Yes | Yes | No (memory) |
| **Cost** | $$ | $$$$ | $ (cache only) |
| **Use** | Standard apps | High-performance | Cache layer |
| **Failover** | 2-3 min | 30 sec | N/A |

### Total Cost Comparison (Same Data)

**Scenario: E-commerce site with 50GB database, 1M daily users**

**Option 1: RDS MySQL only**
```
db.m5.large: $0.203/hour × 730 = $148/month
Storage: 50GB × $0.115 = $6/month
Backup: Included
Multi-AZ: Add $148 (total $302)
─────────────────────────────
Total: $302/month
```

**Option 2: RDS MySQL + Redis cache**
```
db.t3.micro: $0.017/hour × 730 = $12/month
Storage: 50GB × $0.115 = $6/month
Multi-AZ: $12 (total $30)
Redis cache.t3.micro: $0.017/hour × 730 = $12/month
─────────────────────────────
Total: $42/month (87% cheaper!)
Why? Caching reduces database load 90%
```

**Option 3: Aurora (high performance)**
```
db.r5.large primary: $0.384/hour × 730 = $280/month
db.r5.large replica ×2: $0.384 × 2 × 730 = $560/month
Storage: 50GB × $0.10 = $5/month (cheaper than RDS)
─────────────────────────────
Total: $845/month (expensive but handles 10x more users)
```

---

## PRACTICAL EXAMPLES

### Example 1: WordPress with RDS + ElastiCache

```bash
# Architecture:
# EC2 (WordPress) → RDS (MySQL) + ElastiCache (Redis)

# Step 1: Create RDS instance
aws rds create-db-instance \
  --db-instance-identifier wordpress-db \
  --db-instance-class db.t3.micro \
  --engine mysql \
  --master-username admin \
  --master-user-password MyWordPressPass123! \
  --allocated-storage 50 \
  --multi-az \
  --storage-encrypted

# Step 2: Create ElastiCache Redis
aws elasticache create-cache-cluster \
  --cache-cluster-id wordpress-cache \
  --cache-node-type cache.t3.micro \
  --engine redis \
  --num-cache-nodes 1

# Step 3: Get connection details
RDS_HOST=$(aws rds describe-db-instances --db-instance-identifier wordpress-db \
  --query 'DBInstances[0].Endpoint.Address' --output text)

CACHE_HOST=$(aws elasticache describe-cache-clusters --cache-cluster-id wordpress-cache \
  --show-cache-node-info --query 'CacheClusters[0].CacheNodes[0].Endpoint.Address' --output text)

# Step 4: Install WordPress on EC2 with caching plugin
# SSH to EC2 instance
ssh -i key.pem ec2-user@54.123.45.67

# Install WordPress caching plugin
# wp plugin install redis-cache
# wp plugin activate redis-cache
# wp config set WP_REDIS_HOST $CACHE_HOST
# wp redis status
# Status: Connected to Redis

# Result:
# ✅ Database: RDS Multi-AZ (automatic failover)
# ✅ Cache: ElastiCache Redis (1ms response)
# ✅ Cost: ~$40/month (cheap!)
```

### Example 2: eCommerce with Aurora + Redis Cluster

```bash
# Architecture:
# Application → Aurora Cluster + ElastiCache Cluster

# Step 1: Create Aurora cluster
aws rds create-db-cluster \
  --db-cluster-identifier ecommerce-db \
  --engine aurora-mysql \
  --master-username admin \
  --master-user-password MySecurePass123! \
  --database-name ecommerce

# Create primary instance
aws rds create-db-instance \
  --db-instance-identifier ecommerce-primary \
  --db-instance-class db.r5.large \
  --engine aurora-mysql \
  --db-cluster-identifier ecommerce-db

# Create read replicas (for reports, analytics)
for i in {1..3}; do
  aws rds create-db-instance \
    --db-instance-identifier ecommerce-replica-$i \
    --db-instance-class db.r5.large \
    --engine aurora-mysql \
    --db-cluster-identifier ecommerce-db
done

# Step 2: Create ElastiCache Redis cluster (sharding)
aws elasticache create-replication-group \
  --replication-group-description "eCommerce cache" \
  --engine redis \
  --cache-node-type cache.r6g.xlarge \
  --num-cache-clusters 3 \
  --automatic-failover-enabled \
  --engine-version 7.0 \
  --at-rest-encryption-enabled

# Step 3: Connect from application
# Write endpoint (primary)
PRIMARY_ENDPOINT="ecommerce-db.cluster-c9akciq32.us-east-1.rds.amazonaws.com"

# Read-only endpoint (load balanced across replicas)
READONLY_ENDPOINT="ecommerce-db.cluster-ro-c9akciq32.us-east-1.rds.amazonaws.com"

# Cache cluster
CACHE_ENDPOINT="ecommerce-cache.cluster-c9akciq32.ng.0001.use1.cache.amazonaws.com"

# Application code
db_primary = mysql.connect(PRIMARY_ENDPOINT)  # Writes
db_read = mysql.connect(READONLY_ENDPOINT)    # Reads
cache = redis.connect(CACHE_ENDPOINT)         # Cache

# Caching pattern
def get_product(product_id):
    # Check cache first
    cached = cache.get(f'product:{product_id}')
    if cached:
        return cached
    
    # Cache miss, query read replica
    product = db_read.query(f'SELECT * FROM products WHERE id = {product_id}')
    
    # Store in cache (1 hour expiration)
    cache.setex(f'product:{product_id}', 3600, product)
    
    return product

# Result:
# ✅ High availability (Aurora multi-replica)
# ✅ Fast writes (primary only)
# ✅ Fast reads (read replicas)
# ✅ Ultra-fast caching (Redis cluster)
# ✅ Scale to millions of users
```

### Example 3: Session Storage with ElastiCache

```python
# Store user sessions in Redis (instead of database)

from flask import Flask, session
from flask_session import Session
import redis

app = Flask(__name__)
app.config['SESSION_TYPE'] = 'redis'
app.config['SESSION_REDIS'] = redis.from_url(
    'redis://my-redis.c9akciq32.ng.0001.use1.cache.amazonaws.com:6379/0'
)

Session(app)

@app.route('/login', methods=['POST'])
def login():
    user_id = authenticate_user(request.form)
    
    # Store session in Redis (not database)
    session['user_id'] = user_id
    session['username'] = get_username(user_id)
    session.permanent = True  # Persistent across requests
    
    return redirect('/dashboard')

@app.route('/dashboard')
def dashboard():
    # Retrieve from Redis (< 1ms)
    user_id = session['user_id']
    
    # No database query needed!
    return render_template('dashboard.html', user_id=user_id)

# Benefits:
# ✅ Fast session access (< 1ms vs 50-100ms from DB)
# ✅ Stateless instances (can scale horizontally)
# ✅ Automatic expiration (Redis handles cleanup)
# ✅ Reduces database load
```

---

## CONSISTENCY & DURABILITY GUARANTEES (SAP Theory)

### RDS Consistency Model

```
Single instance (no replicas):
├─ Strong consistency: Every read returns latest write
├─ ACID transactions: Full support
├─ Isolation levels: Read Committed (default), Repeatable Read, Serializable
└─ No replication lag (single copy)

Multi-AZ (standby replica):
├─ Writes: Synchronous to standby (RPO = 0)
├─ Reads: Primary only (standby is NOT readable)
├─ Failover: Automatic, 1-2 minutes
├─ After failover: Strong consistency (standby was synchronous)
└─ Exam: Multi-AZ is for HA, NOT for read scaling

Read replicas:
├─ Replication: Asynchronous (eventual consistency)
├─ Replication lag: Seconds (MySQL) to minutes (under heavy write load)
├─ Reads from replica: May return stale data
├─ Exam trap: "Read replica provides strong consistency" → FALSE
├─ Monitor: CloudWatch ReplicaLag metric
└─ Use for: Read scaling + analytics (not for transactions)

Durability:
├─ EBS-backed: 99.999% durability (replicated within AZ)
├─ Multi-AZ: Survives AZ failure (synchronous standby)
├─ Automated backups: Point-in-time recovery (5-minute granularity)
├─ Snapshots: Manual, stored in S3 (11 nines durability)
└─ Encryption: AES-256 at rest, TLS in transit
```

### Aurora Consistency Model

```
Aurora storage architecture:
├─ 6 copies of data across 3 AZs (automatically)
├─ Write quorum: 4 of 6 copies
├─ Read quorum: 3 of 6 copies
├─ Self-healing: Detects and repairs corrupt data
├─ Continuous backup to S3 (no performance impact)
└─ 99.99% availability (by design)

Writer instance (primary):
├─ Strong consistency: Always latest data
├─ All writes go here
├─ Full ACID support
└─ Single writer per cluster (except Multi-Master)

Reader instances (replicas):
├─ Replication lag: Typically <100ms (much less than RDS)
├─ Aurora uses shared storage (not streaming replication)
├─ Eventual consistency but very fast convergence
├─ Up to 15 replicas
├─ Auto Scaling: Add/remove readers based on CPU/connections
└─ Reader endpoint: Load balances across all readers

Aurora Global Database:
├─ Primary region: Read-write
├─ Secondary regions (up to 5): Read-only
├─ Replication lag: Typically <1 second
├─ Managed failover: Promote secondary in <1 minute
├─ Write forwarding: Secondary can forward writes to primary
│  ├─ Latency: Adds cross-region round trip (~100-200ms)
│  └─ Useful for: Local reads + occasional writes
└─ Exam: Best managed option for multi-region relational

Aurora vs RDS durability comparison:
├─ RDS: 2 copies (primary + standby) in 2 AZs
├─ Aurora: 6 copies across 3 AZs
├─ RDS backup: 5-minute RPO
├─ Aurora backup: Continuous, point-in-time recovery to the second
├─ Aurora can tolerate: Loss of 2 copies without read impact
│  Loss of 3 copies without write impact
└─ RDS cannot survive loss of standby (single failover target)
```

### ElastiCache Consistency Model

```
Redis:
├─ Single node: Strong consistency
├─ Primary + replica(s): Eventual consistency
│  ├─ Replication: Asynchronous
│  ├─ Lag: Typically <1ms (in-memory, fast)
│  ├─ Risk: If primary fails before replication → data loss
│  └─ Multi-AZ: Automatic failover to replica
├─ Cluster Mode Enabled:
│  ├─ Data sharded across multiple primary nodes
│  ├─ Each shard: Primary + replicas
│  ├─ Cross-shard: Eventual consistency
│  └─ Within shard: Same as single node model
├─ Global Datastore:
│  ├─ Cross-region replication (asynchronous)
│  ├─ Lag: Typically <1 second
│  └─ Use for: DR + read scaling across regions

Memcached:
├─ No replication (data on single node)
├─ No persistence (data lost on restart)
├─ Consistent hashing: Client decides which node has data
├─ Node failure: Data on that node is lost
└─ Use for: Simple caching where loss is acceptable

Caching patterns:
├─ Cache-aside (Lazy loading):
│  ├─ App checks cache → miss → query DB → populate cache
│  ├─ Stale data possible (TTL controls freshness)
│  └─ Most common pattern
├─ Write-through:
│  ├─ App writes to cache AND DB simultaneously
│  ├─ Cache always fresh (no stale data)
│  ├─ Higher write latency (two writes)
│  └─ Unused data in cache (wastes memory)
├─ Write-behind:
│  ├─ App writes to cache, cache async writes to DB
│  ├─ Lowest write latency
│  ├─ Risk: Cache fails before DB write → data loss
│  └─ Use for: High-write workloads tolerant of loss

Exam scenario: "Data in cache doesn't match database"
├─ Cause: Cache-aside with long TTL (stale)
├─ Fix 1: Shorter TTL (more DB queries but fresher)
├─ Fix 2: Write-through (always consistent, more writes)
├─ Fix 3: Cache invalidation on write (delete key, next read populates)
└─ Fix 4: Event-driven invalidation (DynamoDB Streams → Lambda → delete key)
```

### Replication Lag Impact Analysis

```
Where replication lag matters:

Scenario: E-commerce inventory
├─ User buys last item (write to primary)
├─ Another user reads inventory (from replica)
├─ Replica shows "1 in stock" (stale)
├─ Both users think they bought it
├─ Fix: Read inventory from primary for checkout
│  OR: Use DynamoDB conditional write (atomic decrement)

Scenario: User profile update
├─ User changes email (write to primary)
├─ User refreshes page (read from replica)
├─ Sees old email (confusing)
├─ Fix: Return updated data in write response (skip read)
│  OR: Read from primary for N seconds after write

Scenario: Analytics dashboard
├─ Dashboard reads from replica
├─ 5-second lag: Shows slightly old numbers
├─ Acceptable: Analytics don't need real-time precision
├─ Fix: None needed (eventual consistency is fine here)

Rule of thumb:
├─ Transactions / money: Read from primary (strong consistency)
├─ User-facing after write: Read from primary for 5 seconds
├─ Analytics / reporting: Read from replica (eventual is fine)
├─ Caching: TTL-based freshness (seconds to minutes)
└─ Search: Index lag acceptable (seconds to minutes)
```

---

## RDS PROXY (SAA + SAP Critical)

### What It Is

```
RDS Proxy = Managed connection pooler between your app and RDS/Aurora

Problem: Lambda functions open database connections
├─ Lambda scales to 1,000 concurrent executions
├─ Each opens a database connection
├─ RDS max connections: ~100-500 (depending on instance size)
├─ Result: "Too many connections" error → database overwhelmed
└─ This is the #1 problem with Lambda + RDS

Solution: RDS Proxy sits between Lambda and RDS
├─ Lambda connects to Proxy (thousands of connections OK)
├─ Proxy maintains POOL of connections to RDS (dozens)
├─ Multiplexes: Many Lambda connections → few DB connections
├─ Connection reuse: Don't open/close for each Lambda invocation
└─ Result: RDS stays healthy even with 1,000+ concurrent Lambdas
```

### How It Works

```
Architecture:
Lambda → RDS Proxy → RDS/Aurora

Features:
├─ Connection pooling: Shares DB connections across clients
├─ Failover: Detects RDS failover, reconnects automatically (~30% faster)
├─ IAM authentication: Lambda authenticates with IAM (no DB password needed)
├─ Secrets Manager: Proxy retrieves DB credentials from Secrets Manager
├─ Security: Enforces TLS, runs in VPC
├─ Multi-AZ: Highly available across AZs
└─ Cost: 20% premium on top of RDS compute cost

Supported:
├─ MySQL (RDS + Aurora)
├─ PostgreSQL (RDS + Aurora)
├─ MariaDB (RDS)
└─ SQL Server (RDS)

Exam scenario: "Lambda functions getting 'too many connections' to RDS"
├─ Answer: RDS Proxy
├─ NOT: Increase RDS max_connections (doesn't scale with Lambda)
├─ NOT: Add read replicas (doesn't fix connection count)
├─ NOT: Move to DynamoDB (might not be feasible for relational data)

Exam scenario: "Reduce RDS failover time"
├─ Answer: RDS Proxy (automatically handles reconnection ~30% faster)
├─ Application doesn't need to implement retry logic
```

---

## AURORA SERVERLESS (SAA + SAP)

### What It Is

```
Aurora Serverless = Aurora database that auto-scales compute

Traditional Aurora:
├─ Choose instance type (db.r6g.large, etc.)
├─ Pay 24/7 whether idle or not
├─ Scale manually (change instance class → downtime)
└─ Right-sizing is guesswork

Aurora Serverless v2:
├─ Scales automatically: 0.5 ACU to 128 ACU
│  (1 ACU = ~2 GB RAM + proportional CPU)
├─ Scales in SECONDS (not minutes)
├─ Scales during active transactions (no disruption)
├─ Pay per ACU-second used
├─ Can scale to zero? NO (v2 minimum is 0.5 ACU)
└─ Cost: $0.12 per ACU-hour (~$0.000033/ACU-second)

Aurora Serverless v1 (older, limited):
├─ CAN scale to zero (pauses after inactivity)
├─ But: Cold start = 25-30 seconds to wake up
├─ Limited: Fewer features than v2
├─ Being phased out in favor of v2
└─ Exam: If "scale to zero" is mentioned → v1 (but v2 is preferred)

When to use Serverless vs Provisioned:
├─ Unpredictable/spiky workload → Serverless v2
├─ Dev/test (idle much of time) → Serverless v2 (save money)
├─ Steady 24/7 workload → Provisioned (cheaper when fully utilized)
├─ Need to pause completely → Serverless v1 (scale to zero)
└─ Exam default: Serverless for variable, Provisioned for steady

Production tip: Can mix Serverless + Provisioned in same cluster
├─ Writer: Provisioned (predictable performance)
├─ Readers: Serverless v2 (scale with read demand)
└─ Best of both: Consistent writes + elastic reads
```

---

## MEMORYDB FOR REDIS & KEYSPACES (SAP)

```
MemoryDB for Redis:
├─ What: Redis-compatible database with DURABILITY
├─ Difference from ElastiCache Redis:
│  ├─ ElastiCache: In-memory CACHE (data can be lost on failure)
│  ├─ MemoryDB: In-memory DATABASE (data persisted, durable)
│  ├─ ElastiCache: Sub-millisecond reads, writes may lose on failover
│  ├─ MemoryDB: Sub-millisecond reads AND durable writes
│  └─ MemoryDB uses transaction log for durability (like a real database)
├─ Use for: Primary database (not just cache), session store that can't lose data
├─ Cost: More expensive than ElastiCache (durability has a cost)
└─ Exam signal: "Redis as primary database" or "durable in-memory store" = MemoryDB

Amazon Keyspaces:
├─ What: Managed Apache Cassandra (wide-column NoSQL)
├─ Compatible with Cassandra Query Language (CQL)
├─ Serverless: No clusters to manage, auto-scales
├─ Use for: Migrate existing Cassandra workloads to AWS
├─ Durability: Replicated across 3 AZs
├─ Cost: Pay per read/write (like DynamoDB on-demand pricing)
└─ Exam signal: "Cassandra" or "wide-column" or "CQL" = Keyspaces

Decision:
├─ "Need Redis as a durable database" → MemoryDB
├─ "Need Redis as a cache layer" → ElastiCache
├─ "Have Cassandra workload" → Keyspaces
├─ "Need key-value at any scale" → DynamoDB (most common answer)
└─ "Need sub-ms cache for SQL database" → ElastiCache Redis
```

---

## BEST PRACTICES

### RDS Best Practices

```
1. ✅ Always use Multi-AZ (automatic failover)
2. ✅ Enable automated backups (7-35 days)
3. ✅ Enable encryption at rest (KMS keys)
4. ✅ Use read replicas for analytics (don't impact primary)
5. ✅ Monitor slow queries (CloudWatch Logs)
6. ✅ Regular patching (minor versions auto-apply)
7. ✅ Use security groups (restrict access)
8. ✅ Enable CloudTrail (audit API calls)
```

### Aurora Best Practices

```
1. ✅ Use cluster mode (automatic failover)
2. ✅ Create multiple read replicas (up to 15)
3. ✅ Use read/write endpoints (automatic load balancing)
4. ✅ Enable auto-scaling (add/remove replicas)
5. ✅ Use Global Database (disaster recovery)
6. ✅ Monitor replication lag (should be < 1sec)
7. ✅ Set appropriate parameter groups
8. ✅ Regular backups to S3
```

### ElastiCache Best Practices

```
1. ✅ Use Redis (unless you know why you need Memcached)
2. ✅ Enable Multi-AZ (automatic failover)
3. ✅ Use encryption (at rest + in transit)
4. ✅ Set appropriate TTL (expire old data)
5. ✅ Monitor eviction policy (what to delete when full)
6. ✅ Use cluster mode for scaling (multiple shards)
7. ✅ Implement cache invalidation (update on data change)
8. ✅ Monitor hit ratio (should be > 80%)
```

### Caching Strategy (Cache-Aside)

```
def get_data(key):
    # Step 1: Check cache
    result = cache.get(key)
    if result:
        return result  # Cache hit!
    
    # Step 2: Cache miss, fetch from source
    result = database.query(key)
    
    # Step 3: Store in cache (1 hour expiration)
    cache.set(key, result, expire=3600)
    
    return result

def update_data(key, value):
    # Step 1: Update database
    database.update(key, value)
    
    # Step 2: Invalidate cache (remove old value)
    cache.delete(key)
    
    # Next read will fetch fresh data from database
```

---

## TROUBLESHOOTING

### RDS Issues

**Problem: "Can't connect to RDS instance"**
```
Causes:
1. Security group not allowing traffic
2. Instance not in correct subnet
3. Wrong host/port

Solutions:
aws ec2 describe-security-groups --group-ids sg-rds
# Check inbound rules allow port 3306

aws rds describe-db-instances --db-instance-identifier mydb \
  --query 'DBInstances[0].PubliclyAccessible'
# If false, instance not internet-accessible
```

**Problem: "RDS replication lag high"**
```
Causes:
1. Heavy writes overwhelming replication
2. Network issue
3. Replica too small for load

Solutions:
# Check replication lag
aws rds describe-db-instances --query 'DBInstances[].[DBInstanceIdentifier,DBInstanceStatus]'

# Upgrade replica instance type
aws rds modify-db-instance --db-instance-identifier mydb-replica \
  --db-instance-class db.r5.large --apply-immediately
```

### ElastiCache Issues

**Problem: "Redis memory full, evictions happening"**
```
Solutions:
1. Increase cache node size
2. Add more nodes (cluster mode)
3. Reduce TTL (expire data sooner)
4. Change eviction policy (LRU, LFU, etc.)

Check current policy:
aws elasticache describe-cache-parameters \
  --cache-parameter-group-name default.redis7 \
  --query 'Parameters[?ParameterName==`maxmemory-policy`]'

# Set to LRU (Least Recently Used)
aws elasticache modify-cache-parameter-group \
  --cache-parameter-group-name default.redis7 \
  --parameter-name-values ParameterName=maxmemory-policy,ParameterValue=allkeys-lru
```

**Problem: "Cache hit ratio very low (< 50%)"**
```
Causes:
1. TTL too short (data expires too fast)
2. Cache key strategy poor
3. Data not cacheable

Solutions:
# Increase TTL
# Update cache strategy
# Profile cache access patterns
# Use CloudWatch metrics: CacheHits, CacheMisses
```

---

## COST OPTIMIZATION

```
1. Right-size instances
   ✅ Start small (t3.micro), upgrade if needed
   ✅ Don't over-provision

2. Use Read Replicas wisely
   ✅ Distribute analytics queries
   ✅ Don't create replicas for every scale level

3. Cache aggressively
   ✅ Redis cache reduces RDS load 90%
   ✅ Saves more than it costs

4. Reserved instances
   ✅ RDS: -30-40% for 1-year commitment
   ✅ ElastiCache: -40-50% for 1-year commitment

5. Delete unused snapshots
   ✅ Each snapshot costs storage (~$0.10/GB/month)
   ✅ Audit and delete old backups

6. Monitor unused replicas
   ✅ Each replica costs same as primary
   ✅ Delete if not needed
```

---

## Summary Decision Matrix

| Scenario | Solution |
|----------|----------|
| Simple blog / startup | RDS MySQL t3.micro |
| High traffic website | Aurora + Redis cache |
| E-commerce platform | Aurora cluster + Redis cluster |
| Real-time analytics | RDS read replicas + ElastiCache |
| Session storage | ElastiCache Redis only |
| Data warehouse | Aurora + RDS read replicas |
| Disaster recovery | Multi-region Aurora |
| Microservices db | Aurora (per service) |

