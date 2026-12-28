# AWS Disaster Recovery & Migrations — Complete Guide

> **Notion tip:** Type /table of contents at the top of this page to get a clickable outline of all sections.

---

## FUNDAMENTAL CONCEPTS — DR & MIGRATION

### What Is Disaster Recovery and Why It Matters

```
Disaster Recovery (DR) = Plan for getting back to normal after something goes wrong

This is NOT about preventing failures (that's High Availability).
This IS about recovering AFTER a failure that HA couldn't prevent.

Real-world disasters:
├─ 2017: S3 outage took down half the internet (us-east-1, 4 hours)
├─ 2020: Kinesis outage cascaded to CloudWatch, Lambda, etc.
├─ Every year: Companies lose data from accidental deletion
├─ Ransomware: Encrypts your data, demands payment
└─ These aren't hypothetical — they happen to real businesses

Without DR plan:
├─ Data lost permanently (no backup to restore from)
├─ Downtime of days or weeks (rebuilding from scratch)
├─ Revenue loss (customers can't use your service)
├─ Reputation damage (trust lost)
└─ Legal liability (compliance violations)

With DR plan:
├─ Data recoverable (backups exist, tested regularly)
├─ Downtime measured in minutes/hours (not days)
├─ Automated failover (Route53, RDS, Aurora)
├─ Documented runbooks (team knows what to do)
└─ Regular testing (you KNOW the plan works)
```

### What Is Cloud Migration

```
Migration = Moving workloads from on-premises (or other cloud) to AWS

Why migrate:
├─ Cost: Eliminate data center costs (power, cooling, hardware)
├─ Scale: Auto-scale instead of buying hardware months ahead
├─ Speed: Launch in minutes instead of weeks (procurement)
├─ Resilience: Built-in Multi-AZ, managed backups
├─ Innovation: Use ML, analytics, serverless without building from scratch
└─ Global reach: Deploy in 30+ regions worldwide

Migration is NOT just "move servers to EC2."
It's a spectrum from simple lift-and-shift to full re-architecture.

The 7Rs framework (know for SAP exam):
├─ Rehost: Lift and shift (move as-is to EC2)
├─ Replatform: Lift and reshape (move to managed service, same engine)
├─ Refactor: Re-architect (rewrite for cloud-native)
├─ Repurchase: Buy SaaS instead (replace with commercial product)
├─ Relocate: Move with VMware Cloud on AWS
├─ Retain: Keep on-premises (not everything moves)
└─ Retire: Decommission (turn off what's not needed)

Exam principle: Start with Rehost (fastest, lowest risk),
then optimize later. Don't refactor everything on day one.
```

### RPO & RTO

```
RPO (Recovery Point Objective):
├─ How much data loss is acceptable?
├─ Time between last backup and disaster
├─ Example: 1-hour RPO = lose max 1 hour of data
├─ Measured in time (minutes, hours)
└─ Lower RPO = more frequent backups = higher cost

RTO (Recovery Time Objective):
├─ How quickly must systems be restored?
├─ Maximum acceptable downtime
├─ Example: 4-hour RTO = service down for max 4 hours
├─ Measured in time (minutes, hours)
└─ Lower RTO = more expensive infrastructure

Relationship:
├─ Both increase cost as they decrease
├─ Active-active = lowest RTO (0)
├─ Tape backup = high RTO, low cost
└─ Business requirement determines targets
```

### Disaster Types

```
Failure scenarios:
├─ Single component fails (database, server)
├─ Entire Availability Zone down
├─ Entire region unavailable
├─ Cybersecurity incident (ransomware, breach)
├─ Data corruption
└─ Human error (accidental deletion)

Protection needed:
├─ Backup: Guard against corruption/deletion
├─ High Availability: Guard against single failures
├─ Multi-Region: Guard against regional outages
└─ Cybersecurity: Guard against ransomware/breach
```

---

## RECOVERY STRATEGIES

### Strategy Comparison

```
Strategy          | RTO    | RPO     | Cost   | Complexity
──────────────────────────────────────────────────────────
Backup & Restore  | Hours  | Hours   | $$$   | Low
Pilot Light       | 30min  | 15min   | $$    | Medium
Warm Standby      | 15min  | 5min    | $$$   | Medium
Active-Active     | 0sec   | 0sec    | $$$$ | High
```

### Backup & Restore

```
Backup & Restore:
├─ Regular backups to separate region/account
├─ On disaster: Restore from backup
├─ Slowest recovery (hours to days)
├─ Cheapest option
├─ Good for: Non-critical apps, large data

Process:
1. Regular snapshots (daily, weekly)
2. Store in S3 (cross-region)
3. On disaster: Restore to new infrastructure
4. Update DNS
5. Users reconnect

Cost: Backup storage only (~$0.023/GB/month)
```

### Pilot Light

```
Pilot Light:
├─ Minimal infrastructure in standby region
├─ Can quickly scale up if needed
├─ Replicated data but small compute
├─ RTO: 30 minutes
├─ RPO: 15 minutes

Process:
1. Small EC2 instance running in standby
2. Database read replica in standby region
3. On disaster:
   - Promote read replica to primary
   - Scale up compute
   - Update Route 53 (3-5 minutes)
4. Traffic failover

Cost: Small infrastructure (~$50/month) + replication
```

### Warm Standby

```
Warm Standby:
├─ Fully functional infrastructure at reduced capacity
├─ Can handle partial traffic immediately
├─ Scales to full capacity if needed
├─ RTO: 15 minutes
├─ RPO: 5 minutes

Process:
1. Production region: Full infrastructure
2. Standby region: Same infrastructure at 10-25% capacity
3. Continuous replication (databases, caches)
4. On disaster:
   - Auto-scaling triggers
   - Route 53 failover
5. Standby becomes primary

Cost: 10-25% duplicate infrastructure + replication
```

### Active-Active (Zero Downtime)

```
Active-Active:
├─ Both regions handle traffic simultaneously
├─ Automatic failover (no detection delay)
├─ Zero RTO (continuous service)
├─ Lowest RPO (real-time replication)
├─ Highest cost

Process:
1. Production: Handles traffic
2. Standby: Handles traffic simultaneously
3. Global accelerator/Route 53 routes to nearest
4. If primary fails:
   - Traffic automatically to standby
   - No user impact

Use: Financial systems, e-commerce, SaaS

Cost: 2× infrastructure + global replication + Route 53
```

---

## AWS BACKUP & RESTORE

### AWS Backup

```
AWS Backup:
├─ Centralized backup service
├─ Covers: EC2, RDS, Aurora, DynamoDB, EFS, S3
├─ Scheduled backups (daily, weekly, monthly)
├─ Retention policies (30 days, 1 year, 7 years)
├─ Cross-account backup
├─ Cross-region backup
└─ Point-in-time recovery (for some services)
```

**Setup**:
```bash
# Create backup plan
aws backup create-backup-plan \
  --backup-plan '{
    "BackupPlanName": "daily-backup",
    "Rules": [{
      "RuleName": "daily",
      "TargetBackupVaultName": "default",
      "ScheduleExpression": "cron(0 2 * * ? *)",  # 2 AM daily
      "StartWindowMinutes": 60,
      "CompletionWindowMinutes": 120,
      "Lifecycle": {
        "DeleteAfterDays": 30,
        "MoveToColdStorageAfterDays": 7
      }
    }]
  }'

# Assign resources
aws backup create-backup-selection \
  --backup-plan-id plan-id \
  --backup-selection '{
    "SelectionName": "my-resources",
    "Type": "RESOURCES",
    "Resources": [
      "arn:aws:ec2:us-east-1:ACCOUNT:instance/i-123",
      "arn:aws:rds:us-east-1:ACCOUNT:db:mydb"
    ]
  }'

# Run on-demand backup
aws backup start-backup-job \
  --backup-vault-name default \
  --resource-arn arn:aws:ec2:us-east-1:ACCOUNT:instance/i-123

# List backups
aws backup list-backup-jobs

# Restore
aws backup start-restore-job \
  --recovery-point-arn arn:aws:backup:us-east-1:ACCOUNT:recovery-point:...
```

### Pricing

```
Backup charges:
- EC2: $0.05 per GB/month
- RDS: $0.10 per GB/month
- EFS: $0.03 per GB/month
- S3: $0.005 per GB/month (only incremental)

On-demand restore:
- $0.005 per GB restored

Example: 100GB EC2 backup, restore once per month
- Storage: 100GB × $0.05 = $5/month
- Restore: 100GB × $0.005 × 1 = $0.50/month
- Total: ~$5.50/month
```

---

## MULTI-REGION FAILOVER

### Aurora Global Database

```
Aurora Global Database:
├─ Primary region (read/write)
├─ Secondary regions (read-only, auto-replicated)
├─ Replication lag: < 1 second
├─ Can promote secondary to primary (1 minute)
├─ RPO: < 1 second
├─ RTO: < 1 minute
└─ Good for: Databases needing DR

Architecture:
Primary Region:         Secondary Region 1:
├─ Aurora cluster       ├─ Read-only replicas
├─ Read/write          └─ Auto-replicated
└─ Backup              Secondary Region 2:
                       ├─ Read-only replicas
                       └─ Auto-replicated

On primary failure:
1. Secondary promoted to primary
2. Applications update connection string
3. New secondary may be created in third region
```

**Setup**:
```bash
# Create Global Database
aws rds create-db-cluster \
  --db-cluster-identifier global-db \
  --engine aurora-postgresql \
  --global-write-forwarding-status enabled

# Add secondary region
aws rds create-db-cluster \
  --db-cluster-identifier global-db-secondary \
  --engine aurora-postgresql \
  --db-cluster-identifier global-db  # Links to primary

# Promote secondary to primary (on disaster)
aws rds modify-global-cluster \
  --global-cluster-identifier global-db \
  --primary-region us-west-2  # New primary
```

### DynamoDB Global Tables

```
DynamoDB Global Tables:
├─ Multi-region, fully replicated
├─ Write to any region
├─ Eventual consistency (milliseconds)
├─ Automatic sync
├─ RPO: 0 (real-time)
├─ RTO: 0 (automatic failover)

Use: High-availability applications
```

### Route 53 Health Checks & Failover

```
Route 53 Failover:
├─ Primary endpoint (active)
├─ Secondary endpoint (standby)
├─ Health checks (every 30 seconds)
├─ If primary unhealthy: Route to secondary
├─ TTL: 60 seconds (failover in < 2 minutes)

Setup:
```bash
# Create health check
aws route53 create-health-check \
  --type HTTP \
  --resource-path /health \
  --fully-qualified-domain-name primary.example.com \
  --port 80

# Output: HealthCheckId: abc123

# Create failover record (primary)
aws route53 change-resource-record-sets \
  --hosted-zone-id Z12345 \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "app.example.com",
        "Type": "A",
        "SetIdentifier": "Primary",
        "Failover": "PRIMARY",
        "HealthCheckId": "abc123",
        "TTL": 60,
        "ResourceRecords": [{"Value": "203.0.113.1"}]
      }
    }]
  }'

# Create failover record (secondary)
aws route53 change-resource-record-sets \
  --hosted-zone-id Z12345 \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "app.example.com",
        "Type": "A",
        "SetIdentifier": "Secondary",
        "Failover": "SECONDARY",
        "TTL": 60,
        "ResourceRecords": [{"Value": "198.51.100.1"}]
      }
    }]
  }'

# Route 53 automatically failover if primary health check fails
```

---

## DATABASE DISASTER RECOVERY

### RDS Multi-AZ

```
RDS Multi-AZ:
├─ Primary database in AZ1
├─ Synchronous standby replica in AZ2
├─ Automatic failover (2 minutes)
├─ Same database engine
├─ RPO: 0 (synchronous)
├─ RTO: 2 minutes

Process:
1. Primary fails
2. Health check detects (60 sec)
3. Standby promoted (60-120 sec)
4. DNS updated (Route 53)
5. Total: 2-3 minutes

Cost: +100% (double compute)
```

### RDS Read Replicas (for DR)

```
Read Replicas:
├─ Separate database instance
├─ Async replication (milliseconds lag)
├─ Can promote to standalone DB (5-10 minutes)
├─ Same-AZ, cross-AZ, cross-region options
├─ Can be used for scale-out reads

DR use:
1. Read replica in different region
2. On primary failure:
   - Promote replica to standalone
   - Update connection strings
3. Can redirect applications to replica

RTO: 5-10 minutes
RPO: 1-5 seconds (async replication)
```

### Automated Backups

```
RDS Automated Backups:
├─ Daily full snapshot
├─ Transaction logs (5 minutes granularity)
├─ Point-in-time recovery (35 days back)
├─ Cross-region copy (optional)
├─ Free (included in storage cost)

Process:
1. Database fails
2. Restore from snapshot
3. Apply logs to specific point in time
4. Can take 30 minutes - 1 hour

RTO: 30+ minutes
RPO: 5 minutes
Cost: Backup storage (~$0.095/GB/month)
```

---

## MIGRATION OVERVIEW

### Migration Types

```
Rehost (Lift & Shift):
├─ Move VM to EC2 (minimal changes)
├─ Fastest migration
├─ Cost: ~$1/month per instance + licensing
├─ Example: Windows Server on EC2

Replatform (Lift, Tinker, Shift):
├─ Minimal optimization (managed services)
├─ Faster than refactor
├─ Example: Oracle DB → RDS
├─ Cost: Reduced (managed service benefits)

Refactor (Cloud-native):
├─ Rewrite for cloud (Lambda, microservices)
├─ Best cost/performance
├─ Time-intensive
├─ Example: Monolith → containerized

Repurchase (SaaS):
├─ Switch to SaaS solution
├─ Example: On-prem email → Office 365
├─ Cost: SaaS pricing

Retire:
├─ Turn off unused applications
├─ Cost: Zero (no longer run)
```

### Migration Phases

```
Phase 1: Assess
├─ Identify applications
├─ Assess compatibility
├─ Estimate costs/timeline
├─ Timeline: 1-2 months

Phase 2: Plan
├─ Define migration strategy
├─ Set network/security
├─ Train team
├─ Timeline: 1 month

Phase 3: Pilot
├─ Migrate 1-2 small applications
├─ Test infrastructure
├─ Fine-tune approach
├─ Timeline: 1-2 months

Phase 4: Production
├─ Migrate remaining applications
├─ Monitor, optimize
├─ Timeline: 3-12 months
```

---

## AWS MIGRATION SERVICES

### AWS Application Discovery Service

```
Discover on-premises applications:
├─ Collect system/network/process data
├─ Identify dependencies
├─ Estimate EC2 instance types
├─ Build migration plan

Process:
1. Deploy discovery agent
2. Collect data (1-2 weeks)
3. Analyze dependencies
4. Generate recommendations
```

### AWS Database Migration Service (DMS)

```
DMS:
├─ Migrate databases with minimal downtime
├─ Supports 100+ source/target combinations
├─ Continuous replication (for cutover)
├─ Schema conversion (heterogeneous)
├─ Full load + CDC (change data capture)

Sources:
├─ On-premises (Oracle, SQL Server, MySQL)
├─ RDS
└─ Non-AWS cloud

Targets:
├─ RDS (Aurora, PostgreSQL, MySQL)
├─ Redshift
├─ DynamoDB
└─ S3

Cost: Replication instance (t3.medium ~$0.30/hour)
```

### AWS DataSync

```
DataSync:
├─ Fast data transfer (on-prem → AWS)
├─ Automated, optimized
├─ Bandwidth limiting
├─ Encrypts in-transit
├─ $0.0125/GB transferred

Use:
├─ 100GB+ data transfer
├─ Regular sync (NAS → S3)
└─ Faster than manual copy
```

### AWS Snowball (Massive Data)

```
Snowball:
├─ Physical device (50TB or 80TB)
├─ Ship to your data center
├─ Load data offline
├─ Ship back to AWS
├─ AWS loads into S3

Cost:
├─ Device: $200-300
├─ Shipping: ~$500 (included in US)
├─ Per TB: ~$0.005 (vs $0.0125 DataSync)

Use: Petabyte-scale migrations
```

### AWS Application Migration Service (MGN)

```
MGN (formerly CloudEndure):
├─ Automated server migration
├─ Minimal downtime
├─ Replication to EBS
├─ Test migration before cutover

Process:
1. Install replication agent
2. Continuous replication to AWS
3. Test in isolated environment
4. Cutover (1-hour downtime)
5. Application runs on EC2

Cost: Free (use MGN, pay for EC2)
```

---

## DATABASE MIGRATION

### Oracle to Aurora PostgreSQL

```
Migration path:
1. Assess schema (differences)
2. Convert schema (AWS SCT)
3. Full load (DMS)
4. CDC replication (live sync)
5. Validation & testing
6. Cutover

Timeline: 2-4 weeks
Downtime: 1-2 hours
```

**Process**:
```bash
# 1. Create DMS replication instance
aws dms create-replication-instance \
  --replication-instance-identifier oracle-to-aurora \
  --replication-instance-class dms.t3.medium \
  --allocated-storage 100 \
  --vpc-security-group-ids sg-12345678

# 2. Create source/target endpoints
aws dms create-endpoint \
  --endpoint-type source \
  --engine-name oracle \
  --server-name oracle.example.com \
  --port 1521 \
  --username admin \
  --password secret

aws dms create-endpoint \
  --endpoint-type target \
  --engine-name aurora-postgresql \
  --server-name aurora-cluster.us-east-1.rds.amazonaws.com \
  --username postgres \
  --password secret

# 3. Create migration task
aws dms create-replication-task \
  --replication-task-identifier oracle-aurora \
  --source-endpoint-arn arn:aws:dms:us-east-1:ACCOUNT:endpoint/oracle \
  --target-endpoint-arn arn:aws:dms:us-east-1:ACCOUNT:endpoint/aurora \
  --replication-instance-arn arn:aws:dms:us-east-1:ACCOUNT:rep:oracle-to-aurora \
  --migration-type cdc  # Change data capture (live sync)

# 4. Start task
aws dms start-replication-task \
  --replication-task-arn arn:aws:dms:us-east-1:ACCOUNT:task:oracle-aurora

# 5. Monitor
aws dms describe-replication-tasks \
  --filters Name=replication-task-arn,Values=...
```

### SQL Server to RDS

```
Simpler migration (homogeneous):
├─ Native backup & restore
├─ DMS for zero-downtime
└─ Direct copy of schemas

Process:
1. Backup SQL Server
2. Upload to S3
3. DMS restores to RDS
4. Live replication for final sync
5. Cutover

Timeline: 1-2 weeks
Downtime: 30 minutes - 1 hour
```

---

## DATA MIGRATION

### S3 Migration (On-premises NAS)

```
Migration path:
1. DataSync agent (on-premises)
2. DataSync → S3 (optimized transfer)
3. S3 lifecycle → Glacier (if archival)

Speed: 400+ Mbps (with optimization)
Cost: $0.0125/GB + EC2 (DataSync agent)
```

### Database Snapshot Migration

```
Scenario: Migrate large RDS database

Process:
1. Create RDS snapshot
2. Copy snapshot to target region (cross-region)
3. Restore snapshot to new RDS instance
4. Update applications

Timeline: Depends on size (large = hours)
Downtime: Can be done live (read-only)
```

---

## APPLICATION MIGRATION

### Monolith to Microservices

```
Approach:
1. Strangler Pattern:
   ├─ Keep monolith running
   ├─ Extract services one by one
   ├─ Route requests to service if exists, else monolith
   └─ Over time, monolith shrinks

2. Container Migration:
   ├─ Containerize monolith (Dockerfile)
   ├─ Deploy to ECS/EKS
   ├─ Still monolith, but containerized
   └─ Easier to refactor later

Timeline: 6-12 months (per monolith)
```

### Legacy App to Lambda

```
Not all apps can move to Lambda:
✓ Can use Lambda:
  ├─ API endpoints (REST)
  ├─ Background jobs
  ├─ Scheduled tasks
  ├─ Event-driven

✗ Can't use Lambda:
  ├─ Long-running (>15 min)
  ├─ Require persistent connection
  ├─ High memory (>10GB)
  ├─ Real-time (< 100ms)

Migration:
1. Extract API endpoints
2. Convert to Lambda functions
3. API Gateway routes
4. Migrate database
```

---

## PRACTICAL EXAMPLES

### Example 1: Lift & Shift Migration (Rehost)

```
Scenario: Move 100 Windows servers on-premises → EC2

Timeline: 6 weeks
Downtime per server: 2-3 hours (cutover window)

Process:

Week 1: Assess
├─ Inventory servers
├─ Estimate EC2 instance types
├─ Calculate costs

Week 2-3: Plan
├─ Set up VPC, subnets, security groups
├─ Plan network connectivity (VPN)
├─ Train team on AWS

Week 4: Pilot
├─ Migrate 2 non-critical servers
├─ Test connectivity, performance
├─ Fine-tune approach

Week 5-6: Production Migration
├─ Migrate 10-20 servers per day
├─ Monitor, validate
├─ Keep on-prem running (parallel)
├─ Once all validated, decommission on-prem

Total cost:
├─ m5.xlarge x 100: 100 × $0.17/hour = $17/hour = ~$122/month
├─ Licensing: Windows ~$5/instance/month = $500/month
├─ Total: ~$622/month ongoing

vs On-premises:
├─ Server hardware: ~$100k (5-year amortization = $20k/year)
├─ Licensing (Windows, SQL): ~$50k/year
├─ Staff: ~$100k/year
├─ Total: ~$170k/year

Savings: $170k - $622×12 = ~$162k/year! (though need network optimization)
```

### Example 2: Database Rehost with DMS

```
Scenario: Oracle 12c on-premises → Aurora PostgreSQL on AWS

Timeline: 4 weeks
Downtime: 1-2 hours

Costs:
├─ DMS replication instance: $0.30/hour × 168 = ~$50/month (run for pilot week)
├─ Aurora PostgreSQL: db.r5.xlarge = $2/hour = ~$1,460/month
├─ DMS data transfer: ~$0.0125/GB (one-time)
│  └─ 500GB × $0.0125 = $6.25

vs On-premises Oracle:
├─ Server hardware: ~$50k
├─ Oracle licensing: ~$20k/year
├─ Staff support: ~$50k/year
└─ Total: ~$70k/year

AWS Aurora:
├─ Instance: $1,460/month × 12 = $17,520/year
├─ Backup/storage: ~$500/year
└─ Total: ~$18k/year

Savings: $70k - $18k = $52k/year! + No hardware capex
```

### Example 3: Multi-Region Disaster Recovery

```
Scenario: Financial application needs 99.99% uptime

Requirements:
├─ RPO: 15 minutes
├─ RTO: 15 minutes
└─ Multiple regions

Architecture:
Primary (us-east-1):          Standby (us-west-2):
├─ EC2 ASG (app servers)      ├─ EC2 ASG (1-2 instances)
├─ Aurora cluster             ├─ Aurora read replica
├─ RDS (transactions)         ├─ DMS continuous replication
├─ ElastiCache                ├─ ElastiCache replica
└─ ALB                        └─ ALB

Replication:
├─ Aurora Global Database (< 1 sec lag)
├─ DMS CDC (< 15 sec lag)
├─ ElastiCache replication (async)
└─ S3 cross-region replication

On primary failure:
1. Route 53 health check detects (30 sec)
2. Route 53 failover to standby (instant)
3. Standby auto-scales
4. Aurora replica promoted (1 min)
5. DMS replicates back to primary (when recovered)

Cost:
Primary + Standby = 2× infrastructure
├─ Compute: $5,000/month
├─ Database: $2,000/month
├─ Replication: $500/month
├─ Route 53: $50/month
└─ Total: $7,550/month

vs single region:
├─ Compute: $2,500/month
├─ Database: $1,000/month
└─ Total: $3,500/month

Additional DR cost: $4,050/month (~115% increase)

Justification: 99.99% uptime = 52.6 min downtime/year
- One hour downtime = $X cost in lost transactions
- If > $4,050/month in lost value, DR justified
```

---

## COST OPTIMIZATION

### Backup Costs

```
Backup strategies by cost:

Strategy 1: Daily snapshots (30-day retention)
├─ Backup storage: 100GB × $0.05/month = $5/month
├─ Data transfer: $0/month (within AWS)
└─ Total: ~$5/month

Strategy 2: Full + incremental (30-day retention)
├─ Backup storage: 100GB × $0.023/month (S3 Standard) = $2.30/month
├─ Lifecycle to Glacier after 30 days: $0.004/GB = minimal
└─ Total: ~$2.30/month

Strategy 3: No backup (risk!)
├─ Cost: $0/month
├─ Risk: Data loss = very expensive

Optimization:
1. ✅ Use Glacier for long-term (7+ years)
2. ✅ Delete old backups
3. ✅ Copy to Glacier after 30 days
4. ✅ Automated lifecycle policies
```

### Migration Costs

```
Rehost (Lift & Shift):
├─ Application Discovery Service: Free
├─ Application Migration Service (MGN): Free
├─ EC2 instances: On-demand or Reserved
└─ Network (VPN): $36/month

Replatform (to managed services):
├─ DMS: $0.30/hour × 8 hours = $2.40 (pilot)
├─ RDS: ~$200-500/month (replace on-prem)
└─ Savings from reduced staff: ~$50k/year

Refactor (cloud-native):
├─ Development time: $100k-500k (significant)
├─ Lambda: Pay per invocation
├─ DynamoDB: ~$100-200/month
└─ Savings: Reduced operations, auto-scaling

Optimization:
1. ✅ Rehost first (fastest, cheapest to migrate)
2. ✅ Replatform to managed services (reduce ops)
3. ✅ Refactor only if ROI justifies
4. ✅ Decommission on-prem quickly
```

---

## DR TESTING STRATEGIES (SAP Critical)

### Why DR Testing Matters

```
Untested DR plans fail 75% of the time in real disasters.

Testing types (least to most rigorous):

1. Plan Review (Table-top exercise)
   ├─ Walk through the runbook with the team
   ├─ Identify gaps in documentation
   ├─ No systems affected
   ├─ Frequency: Quarterly
   └─ Cost: Team time only

2. Walkthrough Test
   ├─ Simulate failure, execute steps on paper
   ├─ Verify: Can we reach on-call? Do we have credentials?
   ├─ No systems affected
   ├─ Frequency: Quarterly
   └─ Cost: Team time only

3. Simulation Test
   ├─ Inject simulated failure (FIS — Fault Injection Simulator)
   ├─ Test: Does monitoring detect it? Does alerting work?
   ├─ Partial system impact (controlled)
   ├─ Frequency: Bi-annually
   └─ Cost: FIS charges + team time

4. Parallel Test
   ├─ Activate DR environment alongside production
   ├─ Route test traffic to DR
   ├─ Verify: Can DR handle the load?
   ├─ Production unaffected
   ├─ Frequency: Annually
   └─ Cost: DR environment running during test

5. Full Interruption Test (Chaos Engineering)
   ├─ Actually fail over to DR (production moves)
   ├─ Measure: Real RTO and RPO achieved
   ├─ Production risk: If DR fails, real outage
   ├─ Frequency: Annually (critical systems)
   └─ Cost: Highest (risk + resources)

AWS Fault Injection Simulator (FIS):
├─ Stop EC2 instances in specific AZ
├─ Throttle API calls
├─ Inject latency into network
├─ Failover RDS to standby
├─ Safety: Automatic stop conditions (rollback if impact exceeds threshold)
└─ Cost: $0.10 per action-minute

Exam scenario: "Company has DR plan but never tested"
├─ Risk: Plan may not work when needed
├─ Answer: Start with simulation tests (FIS), graduate to parallel
├─ NOT: Full interruption first (too risky without prior tests)
```

### Measuring DR Effectiveness

```
After DR test, measure:

1. Actual RTO achieved
   ├─ Time from failure signal to service restored
   ├─ Compare to target RTO
   ├─ If actual > target: Improve automation or resources

2. Actual RPO achieved
   ├─ Amount of data lost during failover
   ├─ Compare to target RPO
   ├─ If actual > target: Increase replication frequency

3. Automation coverage
   ├─ What percentage of steps were automated?
   ├─ Manual steps = slower recovery + human error risk
   ├─ Target: >80% automated for production

4. Team readiness
   ├─ Did on-call respond within SLA?
   ├─ Did team know the runbook?
   ├─ Were credentials and tools accessible?
   └─ Fix: Update runbook, train team, automate access
```

---

## ORGANIZATIONAL READINESS FOR DR & MIGRATION

### Migration Readiness Assessment

```
Before migrating to AWS, assess:

1. Business case
   ├─ Total Cost of Ownership (TCO): On-prem vs AWS
   ├─ AWS Pricing Calculator: Estimate AWS costs
   ├─ Migration Investment: One-time costs
   └─ ROI timeline: When does AWS become cheaper?

2. Application portfolio
   ├─ AWS Application Discovery Service: Inventory servers
   ├─ Identify: Dependencies between applications
   ├─ Classify: Which apps migrate first?
   ├─ Prioritize: Quick wins first (stateless web apps)
   └─ Defer: Complex monoliths (last wave)

3. Skills assessment
   ├─ Does team know AWS? (Training needed?)
   ├─ Cloud skills: IAM, VPC, EC2, RDS minimum
   ├─ DevOps skills: IaC, CI/CD, monitoring
   └─ AWS Training: Skill Builder, certification paths

4. Compliance & legal
   ├─ Data residency requirements (GDPR, local laws)
   ├─ Industry regulations (HIPAA, PCI, SOC2)
   ├─ Existing vendor contracts (can you move?)
   └─ Shared responsibility understanding

5. Network readiness
   ├─ Bandwidth: Can you transfer data to AWS?
   ├─ Latency: Will users notice the move?
   ├─ Connectivity: VPN or Direct Connect needed?
   └─ DNS: Cutover strategy

Migration wave planning:
├─ Wave 1: Simple stateless apps (web servers, APIs)
├─ Wave 2: Stateful apps with simple databases
├─ Wave 3: Complex apps with multiple dependencies
├─ Wave 4: Mission-critical apps (most testing)
├─ Wave 5: Legacy/complex systems (may refactor)
└─ Each wave: 2-4 weeks including testing
```

### Change Risk Calculation

```
Risk factors for migration/DR decisions:

Risk = Impact × Probability × (1 - Mitigation)

Impact scoring (1-5):
├─ 1: No customer impact
├─ 2: Degraded performance (<5% users)
├─ 3: Partial outage (some features down)
├─ 4: Major outage (most features down)
├─ 5: Complete outage (all users affected)

Probability scoring (1-5):
├─ 1: Very unlikely (<5%)
├─ 2: Unlikely (5-20%)
├─ 3: Possible (20-50%)
├─ 4: Likely (50-80%)
├─ 5: Very likely (>80%)

Risk matrix:
            Impact
            1    2    3    4    5
Prob 5    | 5  | 10 | 15 | 20 | 25 |  ← High risk
     4    | 4  | 8  | 12 | 16 | 20 |
     3    | 3  | 6  | 9  | 12 | 15 |  ← Medium risk
     2    | 2  | 4  | 6  | 8  | 10 |
     1    | 1  | 2  | 3  | 4  | 5  |  ← Low risk

Risk thresholds:
├─ 1-6: Accept (proceed with standard change)
├─ 7-12: Mitigate (proceed with rollback plan)
├─ 13-19: Escalate (requires VP/director approval)
├─ 20-25: Reject (too risky without redesign)

Mitigation strategies:
├─ Blue-green deployment: Instant rollback capability
├─ Canary deployment: Gradual rollout, catch issues early
├─ Feature flags: Disable feature without redeploy
├─ Database rollback: Point-in-time recovery
├─ DNS failover: Route53 weighted routing (shift traffic gradually)
└─ Parallel run: Keep old system running during cutover
```

---

## AWS MIGRATION SERVICES (Deep Dive for SAP)

### Migration Hub

```
Migration Hub = Central dashboard to track migration progress across tools

What it does:
├─ Single view: See all migrations regardless of tool used
├─ Tracks: Which servers discovered, which migrated, which remaining
├─ Integrates: Application Discovery, DMS, MGN, CloudEndure
├─ Groups: Organize servers into applications
├─ Status: Not started → In progress → Complete
└─ Cost: Free (the hub itself, pay for migration tools)

Exam: "Track migration progress across multiple tools" = Migration Hub
```

### Application Discovery Service

```
Problem: "What servers do we have on-premises and what do they run?"

Two discovery modes:

Agentless Discovery (VMware only):
├─ Deploy OVA appliance in vCenter
├─ Discovers: VMs, CPU, memory, disk, network
├─ No software installed on servers
├─ Limited: Configuration data only (no dependency mapping)
└─ Use for: Initial inventory count

Agent-based Discovery:
├─ Install AWS agent on each server
├─ Discovers: Processes, network connections, performance data
├─ Dependency mapping: Which servers talk to which
├─ Deeper: Running processes, inbound/outbound connections
└─ Use for: Detailed migration planning, application grouping

Output:
├─ Server inventory (CPU, RAM, disk, OS)
├─ Dependency map (server A talks to server B on port 3306)
├─ Utilization data (average/peak CPU, memory)
├─ Application grouping (these 5 servers = "order system")
└─ Export to: Migration Hub, Athena (for SQL queries)

Exam scenario: "Need to understand on-prem dependencies before migration"
├─ Answer: Application Discovery Service (agent-based)
├─ NOT: Manual inventory (too slow, misses dependencies)
```

### AWS Application Migration Service (MGN)

```
MGN (formerly CloudEndure) = Automated lift-and-shift migration

How it works:
├─ Install replication agent on source server
├─ Agent continuously replicates data to AWS (block-level)
├─ Staging area: Low-cost EC2 instances (not production-ready)
├─ Test: Launch test instances from replicated data
├─ Cutover: Launch production instances, switch DNS
├─ Rollback: Source server still running until cutover confirmed
└─ Downtime: Minutes (just DNS switch)

Supported:
├─ Physical servers, VMware, Hyper-V, cloud VMs
├─ Windows and Linux
├─ Any application (OS-level replication, app-agnostic)
└─ Cost: Free for first 90 days per server, then $0.042/hour

vs DMS:
├─ MGN: Migrates ENTIRE SERVERS (OS + apps + data)
├─ DMS: Migrates DATABASES ONLY (data + schema)
├─ For database migration: Use DMS
├─ For application migration: Use MGN
└─ For both: MGN for app servers + DMS for database

Exam scenario: "Migrate 200 on-prem servers to AWS with minimal downtime"
├─ Answer: AWS MGN (Application Migration Service)
├─ Continuous replication → cutover in minutes
├─ NOT: Manual AMI creation (too slow, more downtime)
```

### Migration Strategies Decision Tree

```
Which migration tool for which workload?

Entire server (OS + apps): MGN
├─ Rehost (lift and shift)
├─ Block-level replication
└─ Minimal changes

Database only: DMS
├─ Rehost (same engine) or Replatform (different engine)
├─ Continuous replication (CDC)
├─ Add SCT for schema conversion

Large data transfer (>10TB): Snowball + DMS
├─ Physical device for initial load
├─ DMS for ongoing changes (CDC)
└─ Combine both for minimal downtime

VMware workloads: VMware Cloud on AWS
├─ Relocate (move VMs as-is)
├─ Same VMware tools, same management
└─ Fastest path, least change

SAP workloads: AWS Launch Wizard for SAP
├─ Automated SAP deployment on AWS
├─ Handles HANA, NetWeaver, S/4HANA
└─ Pre-configured best practices

Unknown portfolio: Start with Discovery
├─ Application Discovery Service → Inventory
├─ Migration Hub → Track progress
├─ Then choose per-workload: MGN, DMS, or refactor
```

---

## BEST PRACTICES

### Disaster Recovery

```
1. ✅ Define RPO/RTO upfront
2. ✅ Test failover regularly (quarterly)
3. ✅ Document runbook
4. ✅ Automate failover (Route 53)
5. ✅ Monitor replication lag
6. ✅ Keep backup separate (different account)
7. ✅ Encrypt backups
8. ✅ Version retention policy (7+ years for compliance)
9. ✅ Cross-region backup for critical data
10. ✅ Regular restore test (verify backups work)
```

### Migration

```
1. ✅ Start with assessment (Application Discovery)
2. ✅ Plan network (VPN, peering)
3. ✅ Pilot with 1-2 small apps
4. ✅ Use parallel run (keep on-prem running)
5. ✅ Automate where possible (CloudFormation)
6. ✅ Test thoroughly (integration tests)
7. ✅ Plan cutover (maintenance window)
8. ✅ Monitor closely post-migration
9. ✅ Document lessons learned
10. ✅ Decommission on-prem after validation
```

### Multi-Region Strategy

```
1. ✅ Active-Active for zero downtime (if RTO critical)
2. ✅ Warm Standby for balance
3. ✅ Pilot Light for cost-conscious
4. ✅ Route 53 health checks (automatic failover)
5. ✅ Global Accelerator for optimal routing
6. ✅ CloudFront for static content
7. ✅ Cross-region replication for data
8. ✅ Secrets Manager cross-region
9. ✅ Regular failover tests
10. ✅ Document regional dependencies
```

---

## CHECKLISTS

### Pre-Migration

```
- [ ] Business requirements defined (RPO/RTO)
- [ ] Network connectivity planned (VPN/Direct Connect)
- [ ] Security groups/NACLs configured
- [ ] IAM roles created
- [ ] DNS planning (Route 53)
- [ ] Backup strategy defined
- [ ] Compliance requirements documented
- [ ] Cost estimates validated
- [ ] Team trained
- [ ] Rollback plan documented
```

### During Migration

```
- [ ] Replication status monitored
- [ ] Performance baselines captured
- [ ] Parallel systems running
- [ ] Testing completed successfully
- [ ] Cutover window scheduled
- [ ] Communication sent to stakeholders
- [ ] Runbook available
- [ ] On-call team standing by
- [ ] Monitoring dashboards active
- [ ] Backup of old system ready
```

### Post-Migration

```
- [ ] Applications validated
- [ ] Performance acceptable
- [ ] Backups working
- [ ] DR failover tested
- [ ] On-premises decommissioned
- [ ] Licensing optimized
- [ ] Cost tracking enabled
- [ ] Documentation updated
- [ ] Knowledge transfer completed
- [ ] Lessons learned captured
```

---

## Recovery Scenario Planning

### "Database Corrupted" Scenario

```
Incident: Production database corrupted (ransomware attack)

Response:
1. Detect (5 min)
2. Alert on-call (2 min)
3. Assess damage (5 min)
4. Initiate restore from backup before attack
5. Restore from AWS Backup (30 min)
6. Restore full database (1 hour)
7. Validate data integrity
8. Cut traffic to restored database
9. RTO: 1.5 hours, RPO: 1-4 hours (lost recent data)

Improvements:
- More frequent backups (hourly)
- Point-in-time recovery enabled
- Backup in separate account (ransomware-proof)
- Automated anomaly detection
```

### "Region Down" Scenario

```
Incident: Entire us-east-1 region unavailable (AWS issue)

Response (Warm Standby):
1. Monitor detects (1 min)
2. Route 53 health check fails (30 sec)
3. Route 53 failover to us-west-2 (instant)
4. Auto-scaling triggers in us-west-2 (2 min)
5. Users redirected to west coast (DNS propagation ~30 sec)
6. RTO: 3-5 minutes, RPO: 0 (real-time replication)

Improvements:
- Active-Active (zero downtime)
- Regional failover testing monthly
```

