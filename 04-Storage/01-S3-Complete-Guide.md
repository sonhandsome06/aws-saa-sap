# Amazon S3 — Simple Storage Service Complete Guide

> **Notion tip:** Type /table of contents at the top of this page to get a clickable outline of all sections.

---

## FUNDAMENTAL CONCEPTS — WHAT IS S3

### Why S3 Is the Most Important AWS Service

```
S3 is the FOUNDATION of AWS. Almost everything connects to it:
├─ Store application assets (images, videos, documents)
├─ Host static websites (HTML, CSS, JS)
├─ Store backups and snapshots (EC2, RDS)
├─ Data lake (analytics, ML training data)
├─ Log storage (CloudTrail, ALB, VPC Flow Logs)
├─ Artifact storage (CI/CD build outputs)
├─ Archive (compliance, legal retention)
└─ Intermediate storage (ETL pipelines, data transfer)

S3 appears in almost every AWS architecture and every exam question.

Key properties that make S3 unique:
├─ 99.999999999% durability (11 nines — virtually indestructible)
│  └─ This means: If you store 10 million objects, you'd expect
│     to lose ONE object every 10,000 years
├─ 99.99% availability (data is accessible almost always)
├─ Unlimited storage (no capacity planning needed)
├─ Object sizes: 0 bytes to 5 TB per object
├─ Strongly consistent (since Dec 2020): Read-after-write for all operations
└─ Serverless: No servers to manage, no IOPS to provision
```

### Object Storage vs Block Storage vs File Storage

```
Three fundamentally different storage types (must know for exam):

OBJECT STORAGE (S3):
├─ Store: Files as "objects" with metadata and unique key
├─ Access: HTTP API (GET, PUT, DELETE)
├─ Modify: Must replace entire object (can't edit in place)
├─ Scale: Unlimited (no capacity planning)
├─ Use for: Images, videos, backups, logs, data lakes
├─ NOT for: Databases (can't do random reads/writes efficiently)
└─ Analogy: A warehouse with labeled boxes (retrieve by label)

BLOCK STORAGE (EBS):
├─ Store: Raw blocks of data (like a hard disk)
├─ Access: Attached to ONE EC2 instance (like a physical drive)
├─ Modify: Read/write individual blocks (fast, random access)
├─ Scale: Fixed size (resize requires manual action)
├─ Use for: Databases, OS boot volumes, applications needing disk
├─ NOT for: Sharing between instances (use EFS for that)
└─ Analogy: A hard drive in your computer

FILE STORAGE (EFS, FSx):
├─ Store: Files in directories (traditional file system)
├─ Access: Mount via NFS/SMB (shared across instances)
├─ Modify: Read/write files and parts of files
├─ Scale: Auto-grows as you add files (EFS)
├─ Use for: Shared data between instances, home directories, CMS
├─ NOT for: Huge datasets (expensive per GB vs S3)
└─ Analogy: A network drive (shared folder everyone mounts)

Exam decision:
├─ "Store files, access via HTTP" → S3
├─ "Database needs a disk" → EBS
├─ "Multiple instances need same files" → EFS
├─ "Windows file share" → FSx for Windows
├─ "Archive for 7 years" → S3 Glacier
└─ "High-performance computing" → FSx for Lustre
```

## S3 BASICS

### What is S3?

**S3** = Simple Storage Service (object storage in the cloud)

```
Think of it as:
├─ Unlimited storage (no capacity limits)
├─ Pay only for what you use
├─ Access via HTTP (web-based)
├─ Highly available (99.99%)
└─ Infinitely scalable

NOT a file system:
├─ No traditional directories
├─ Flat structure with keys (but "/" in names simulates folders)
└─ Each object is independent (no directory listing, only key prefix search)
```

### Buckets vs Objects

```
Bucket: Container (like a folder or project)
├─ Bucket name: Must be globally unique
├─ Region: us-east-1, eu-west-1, etc.
└─ Example: my-photos-bucket

Object: File stored in bucket
├─ Key: Unique identifier (path/filename)
├─ Value: Actual file data
├─ Metadata: Properties (size, date, etc.)
└─ Example: photos/2024/vacation.jpg
```

**Naming example**:
```
Bucket:  my-company-photos
Objects:
├─ photos/2024/vacation.jpg
├─ photos/2024/family.png
├─ documents/invoice-001.pdf
└─ videos/presentation.mp4

Full URL:
https://my-company-photos.s3.amazonaws.com/photos/2024/vacation.jpg
```

### Creating Bucket & Objects

```bash
# Create bucket
aws s3 mb s3://my-photos-bucket --region us-east-1

# Upload file (object)
aws s3 cp vacation.jpg s3://my-photos-bucket/photos/2024/

# List objects
aws s3 ls s3://my-photos-bucket/photos/

# Download file
aws s3 cp s3://my-photos-bucket/photos/2024/vacation.jpg .

# Delete file
aws s3 rm s3://my-photos-bucket/photos/2024/vacation.jpg

# Sync directory (upload all files)
aws s3 sync ./local-photos s3://my-photos-bucket/photos/

# Delete entire bucket (must be empty first)
aws s3 rb s3://my-photos-bucket
```

### S3 Pricing

```
Storage:        $0.023/GB/month (first 50TB)
Requests:       $0.0004 per PUT, $0.00008 per GET
Data transfer:  First 1GB/month free, then $0.09/GB
Retrieval:      $0 for Standard, $0.01/GB for Glacier

Example: 1TB bucket with 10k requests/month
- Storage:     1000GB × $0.023 = $23/month
- Requests:    10k × $0.00008 = $0.80/month
- Data transfer: ~$0 (if accessed <100GB)
- Total:       ~$24/month
```

---

## STORAGE CLASSES

### Comparison Table

| Class | Availability | Latency | Cost | Use Case |
|-------|--------------|---------|------|----------|
| **Standard** | 99.99% | Immediate | $$$ | Frequently accessed |
| **Standard-IA** | 99.9% | Immediate | $$ | Infrequent access |
| **Glacier Instant** | 99.99% | Minutes | $ | Backup/archive |
| **Glacier Flexible** | 99.99% | Hours | $ | Long-term archive |
| **Deep Archive** | 99.99% | 12+ hours | $ | Compliance archives |
| **Intelligent Tiering** | 99.9% | Variable | $$$ | Unknown access patterns |

### 1. S3 Standard (Default)

```
Availability:     99.99% (four nines)
Durability:       99.999999999% (11 nines!)
Access speed:     Immediate
Cost:             $0.023/GB/month (highest)

Use:
✅ Websites, photos, videos
✅ Frequently accessed data
✅ Development/testing

Example: Website with 100GB of images
Cost: $2.30/month
```

### 2. S3 Standard-IA (Infrequent Access)

```
Availability:     99.9%
Access speed:     Immediate (same as Standard)
Cost:             $0.0125/GB/month (save 46%)
Retrieval fee:    $0.01/GB (first access)
Minimum:          30 days (leave for 30+ days or pay penalty)

Use:
✅ Backups accessed occasionally
✅ Disaster recovery files
✅ Old logs/archives

Example: 100GB backup accessed 4 times/month
Cost:
- Storage: $1.25/month
- Retrieval: 4 × (100GB × $0.01) = $4/month
- Total: $5.25/month (vs $2.30 for Standard)
- Break-even: Only if accessed < 4 times/month
```

### 3. S3 Glacier Instant Retrieval

```
Availability:     99.99%
Access speed:     Milliseconds (instant like Standard)
Cost:             $0.004/GB/month (save 83% vs Standard!)
Retrieval fee:    $0.03/GB
Minimum:          90 days
Use:
✅ Quarterly backup reviews
✅ Archive accessed infrequently but quickly
```

### 4. S3 Glacier Flexible Retrieval

```
Availability:     99.99%
Access speed:     3-5 hours (exponential retrieval)
Cost:             $0.0036/GB/month (cheapest!)
Retrieval fee:    $0.01/GB
Minimum:          90 days

Use:
✅ Long-term archives
✅ Rarely accessed (1-2 times/year)
✅ Compliance archives (7+ years)

Example: 1TB archive accessed once/year
Cost:
- Storage: 1000GB × $0.0036 = $3.60/month × 12 = $43/year
- Retrieval: 1000GB × $0.01 = $10 (once/year)
- Total: ~$53/year
```

### 5. S3 Deep Archive

```
Availability:     99.99%
Access speed:     12+ hours (very slow)
Cost:             $0.00099/GB/month (ultra-cheap!)
Retrieval fee:    $0.0025/GB
Minimum:          180 days

Use:
✅ Legal/compliance archives (retain for years)
✅ Almost never accessed
✅ Maximum cost savings

Example: 10TB legal archive (7-year retention)
Annual cost: (10,000GB × $0.00099 × 12) + $25/retrieval = $144/year
```

### Intelligent Tiering (Auto-Switch)

```
Automatically moves objects between tiers based on access:

Frequent Tier (30 days):  Standard pricing
Infrequent Tier (90 days): Standard-IA pricing
Archive Tier (180 days):   Glacier pricing
Deep Archive (365 days):   Deep Archive pricing

Use:
✅ Unknown access patterns
✅ Automatic optimization

Cost:
- Small monitoring fee ($0.0025/1k objects)
- Saves manual tier management
```

---

## ACCESS CONTROL & SECURITY

### Bucket Policies (Public/Private)

```bash
# Block all public access (RECOMMENDED)
aws s3api put-public-access-block \
  --bucket my-bucket \
  --public-access-block-configuration \
    "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"

# Make bucket publicly readable (rarely needed)
aws s3api put-bucket-policy --bucket my-bucket --policy '{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::my-bucket/*"
  }]
}'

# Best practice: Keep private, use IAM/signed URLs for access
```

### IAM Permissions (Application Access)

```bash
# Create policy for app (read-only)
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": [
      "s3:GetObject",
      "s3:ListBucket"
    ],
    "Resource": [
      "arn:aws:s3:::my-bucket",
      "arn:aws:s3:::my-bucket/*"
    ]
  }]
}

# Attach to EC2 instance role
# Application gets credentials automatically
```

### Encryption

#### Server-Side Encryption (SSE)

```
Data encrypted at rest on AWS

SSE-S3 (Default):
├─ AWS-managed keys
├─ Free
├─ Automatic

SSE-KMS (Recommended):
├─ Customer-managed KMS keys
├─ Pay for KMS requests (~$0.03 per 10k)
├─ Better control

Enable:
aws s3api put-bucket-encryption --bucket my-bucket \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "AES256"
      }
    }]
  }'
```

#### Client-Side Encryption

```
Encrypt before uploading to S3

aws s3 cp vacation.jpg s3://my-bucket/ \
  --sse-c AES256 --sse-c-key fileb://./key.bin

Use: Extra security (S3 can't read data)
```

### Versioning & MFA Delete

```bash
# Enable versioning (keep all versions)
aws s3api put-bucket-versioning --bucket my-bucket \
  --versioning-configuration Status=Enabled

# Result: Delete = mark as deleted, can restore old version
# List all versions: aws s3api list-object-versions

# Enable MFA delete (require MFA to permanently delete)
# Security measure for compliance archives
```

### Access Logging

```bash
# Enable logging (track all access)
aws s3api put-bucket-logging --bucket my-bucket \
  --logging-enabled '{
    "TargetBucket": "my-logs-bucket",
    "TargetPrefix": "s3-access-logs/"
  }'

# Result: Every access logged to my-logs-bucket
# Use for: Compliance, debugging, security
```

---

## PERFORMANCE & OPTIMIZATION

### Request Rate

```
S3 automatically scales to handle:
- 3,500 PUT/DELETE requests/sec
- 5,500 GET requests/sec
- Per prefix (partition key)

If you exceed limits:
→ Add more prefixes (partitioning)
→ Use CloudFront (caching)
→ Use transfer acceleration
```

### Transfer Acceleration

```
Standard upload:    User → S3 (direct)
                    └─ 50-100 Mbps typical

Transfer Acceleration: User → CloudFront edge → S3
                       └─ 200-300 Mbps (faster!)

Enable:
aws s3api put-bucket-accelerate-configuration --bucket my-bucket \
  --accelerate-configuration Status=Enabled

Upload URL: https://my-bucket.s3-accelerate.amazonaws.com/key

Use for:
✅ Large file uploads (GB+)
✅ Multi-gigabit connections
✅ International uploads

Cost: $0.04 per GB transferred (additional)
```

### Multipart Upload (Large Files)

```
Standard upload:    User → S3 (one connection)
                    └─ If fails = restart

Multipart upload:   File split into 5MB chunks
                    └─ Upload in parallel (faster, resumable)

Example: 1GB file
- Standard: 100 Mbps = 80 seconds, if fails restart
- Multipart: 4 parallel chunks = 20 seconds, resume from chunk

Automatic with: aws s3 cp
Manual: aws s3api upload-part, complete-multipart-upload
```

### CloudFront (CDN)

```
S3 → CloudFront edge locations → Users

Benefits:
✅ Cache at edge (100+ locations worldwide)
✅ Lower latency (user reads from nearby edge)
✅ Reduces S3 costs (fewer S3 requests)
✅ DDoS protection included

Setup:
1. Create S3 bucket
2. Create CloudFront distribution pointing to S3
3. Users access via CloudFront URL
4. CloudFront caches objects, serves from edge

Cost:
- CloudFront: $0.085/GB (varies by region)
- S3: $0.023/GB (only for misses)
- Typical: 80% cheaper with CloudFront
```

---

## LIFECYCLE & REPLICATION

### Lifecycle Policies (Auto-Transition)

```
Automatically move objects between storage classes

Policy example:
Day 0:   Upload → S3 Standard
Day 30:  Auto-move → Standard-IA
Day 90:  Auto-move → Glacier
Day 365: Auto-move → Deep Archive

Benefits:
✅ No manual work
✅ Optimize cost automatically
✅ Keep recent data fast, old data cheap
```

**Setup**:
```bash
aws s3api put-bucket-lifecycle-configuration --bucket my-bucket \
  --lifecycle-configuration '{
    "Rules": [{
      "Id": "archive-old-data",
      "Status": "Enabled",
      "Transitions": [
        {
          "Days": 30,
          "StorageClass": "STANDARD_IA"
        },
        {
          "Days": 90,
          "StorageClass": "GLACIER"
        },
        {
          "Days": 365,
          "StorageClass": "DEEP_ARCHIVE"
        }
      ],
      "Expiration": {
        "Days": 2555
      }
    }]
  }'

# Result: Auto cost optimization!
```

### Cross-Region Replication (CRR)

```
Automatically copy objects to another region

Use cases:
✅ Disaster recovery (backup in different region)
✅ Local copies (EU users read from EU bucket)
✅ Compliance (data residency requirements)

Setup:
Source bucket (us-east-1)
    ↓ Automatic replication
Destination bucket (eu-west-1)

Latency: Real-time (immediate sync)
Cost: $0.02/1k objects (for replication)
```

**Enable CRR**:
```bash
# Enable versioning on both buckets (required for replication)
aws s3api put-bucket-versioning --bucket source-bucket \
  --versioning-configuration Status=Enabled

aws s3api put-bucket-versioning --bucket dest-bucket \
  --versioning-configuration Status=Enabled

# Create replication rule
aws s3api put-bucket-replication --bucket source-bucket \
  --replication-configuration '{
    "Role": "arn:aws:iam::ACCOUNT:role/s3-replication",
    "Rules": [{
      "Status": "Enabled",
      "Priority": 1,
      "Filter": {"Prefix": ""},
      "Destination": {
        "Bucket": "arn:aws:s3:::dest-bucket",
        "ReplicationTime": {"Status": "ENABLED", "Time": {"Minutes": 15}}
      }
    }]
  }'

# Result: All new objects replicated within 15 minutes
```

---

## PRACTICAL EXAMPLES

### Example 1: Website Hosting (Static)

```bash
# Create bucket for website
aws s3 mb s3://my-website

# Upload files
aws s3 cp ./index.html s3://my-website/
aws s3 cp ./styles.css s3://my-website/
aws s3 cp ./images/ s3://my-website/images/ --recursive

# Enable website hosting
aws s3api put-bucket-website --bucket my-website \
  --website-configuration '{
    "IndexDocument": {"Suffix": "index.html"},
    "ErrorDocument": {"Key": "error.html"}
  }'

# Make public (allow anyone to read)
aws s3api put-bucket-policy --bucket my-website --policy '{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::my-website/*"
  }]
}'

# Add CloudFront for caching + DDoS protection
# Result: www.example.com → CloudFront → S3

Cost:
- S3 storage: $0.023/GB/month
- S3 requests: ~$1/month (low traffic)
- CloudFront: ~$2/month (popular site)
- Total: ~$3-5/month
```

### Example 2: Backup Solution (Auto-Tiering)

```bash
# Create backup bucket
aws s3 mb s3://my-backups

# Enable versioning (keep all versions)
aws s3api put-bucket-versioning --bucket my-backups \
  --versioning-configuration Status=Enabled

# Upload daily backups (automated)
aws s3 cp ./database-backup-2024-10-28.sql s3://my-backups/

# Set lifecycle: Standard → IA (30 days) → Glacier (90 days) → Deep Archive (1 year)
aws s3api put-bucket-lifecycle-configuration --bucket my-backups \
  --lifecycle-configuration '{
    "Rules": [{
      "Status": "Enabled",
      "Transitions": [
        {"Days": 30, "StorageClass": "STANDARD_IA"},
        {"Days": 90, "StorageClass": "GLACIER"},
        {"Days": 365, "StorageClass": "DEEP_ARCHIVE"}
      ]
    }]
  }'

# Enable MFA delete (compliance)
# Enable cross-region replication (disaster recovery)

Cost per year:
- Recent backups (0-30 days): $0.023/GB = Small
- Medium backups (30-90 days): $0.0125/GB = Tiny
- Old backups (90-365 days): $0.004/GB = Minimal
- Archive (365+ days): $0.00099/GB = Negligible
- Total: ~$0.10-0.50/month per 100GB
```

### Example 3: Application Data Storage

```python
# Python application accessing S3

import boto3

s3 = boto3.client('s3')

# Upload user profile photo
s3.put_object(
    Bucket='my-app-data',
    Key=f'users/{user_id}/profile.jpg',
    Body=photo_bytes,
    ServerSideEncryption='AES256'
)

# List user files
response = s3.list_objects_v2(
    Bucket='my-app-data',
    Prefix=f'users/{user_id}/'
)
for obj in response['Contents']:
    print(f"File: {obj['Key']}, Size: {obj['Size']} bytes")

# Download file
response = s3.get_object(
    Bucket='my-app-data',
    Key=f'users/{user_id}/profile.jpg'
)
photo_bytes = response['Body'].read()

# Generate signed URL (temporary access)
url = s3.generate_presigned_url(
    'get_object',
    Params={'Bucket': 'my-app-data', 'Key': f'users/{user_id}/profile.jpg'},
    ExpiresIn=3600  # Valid for 1 hour
)
# Share URL with user (no credentials needed)

# Delete file
s3.delete_object(
    Bucket='my-app-data',
    Key=f'users/{user_id}/profile.jpg'
)
```

### Example 4: Data Lake (Petabyte Scale)

```bash
# Create data lake bucket
aws s3 mb s3://data-lake

# Organize by date/department (partitioning improves performance)
# s3://data-lake/dept=sales/year=2024/month=10/28/data.csv
# s3://data-lake/dept=eng/year=2024/month=10/28/logs.json

# Enable versioning & logging
aws s3api put-bucket-versioning --bucket data-lake \
  --versioning-configuration Status=Enabled

# Enable intelligent tiering
aws s3api put-bucket-intelligent-tiering-configuration \
  --bucket data-lake \
  --id auto-tier \
  --intelligent-tiering-configuration '{
    "Id": "auto-tier",
    "Filter": {"Prefix": ""},
    "Status": "Enabled",
    "Tierings": [
      {"Days": 90, "AccessTier": "ARCHIVE_ACCESS"},
      {"Days": 180, "AccessTier": "DEEP_ARCHIVE_ACCESS"}
    ]
  }'

# Query with Athena (SQL queries on S3 data)
# aws athena start-query-execution --query-string "SELECT * FROM sales"

Cost: ~$0.02-0.05/GB/month (depends on access patterns)
```

---

## COST OPTIMIZATION

### Storage Cost Analysis

```
Scenario: 100GB of company data

Option 1: S3 Standard only
Cost: 100GB × $0.023 = $2.30/month

Option 2: Lifecycle policy
- Days 0-30: Standard = 10GB × $0.023 = $0.23/month
- Days 30-90: Standard-IA = 20GB × $0.0125 = $0.25/month
- Days 90+: Glacier = 70GB × $0.004 = $0.28/month
- Total: $0.76/month (save $1.54!)

Option 3: Intelligent Tiering
- Monitoring fee: 100GB × $0.0025/1k = $0.25/month
- Auto-optimization saves: ~$1.00/month
- Net: Similar to option 2 but automatic
```

### Request Cost Optimization

```
Expensive:
❌ Many individual GET requests → $0.00008 each
❌ Many small PUT requests

Optimized:
✅ Batch operations (list_objects_v2 returns 1000 at a time)
✅ Multipart upload (combine small uploads)
✅ CloudFront caching (reduces S3 requests 80%)

Example: Website with 10M requests/month
- Direct S3: 10M × $0.00008 = $800/month
- With CloudFront (20% cache hit): 2M × $0.00008 = $160/month
- Savings: $640/month!
```

### Egress Cost Optimization

```
Egress (data out) is expensive:
- First 1GB/month: Free
- Next GB: $0.09/GB
- 100GB: ~$9/month

Optimization:
✅ Use CloudFront (usually cheaper)
✅ Keep frequently accessed data on EC2/EBS
✅ Use S3 for archival, not streaming
✅ Cross-region transfer: ~$0.02/GB
```

---

## STORAGE CLASS SELECTION ALGORITHM (SAP Theory)

### Decision Framework

```
Step 1: How often is data accessed?

Multiple times per day → S3 Standard
├─ Cost: $0.023/GB/month, no retrieval fee
└─ Examples: Website assets, app data, active datasets

A few times per month → S3 Standard-IA
├─ Cost: $0.0125/GB/month + $0.01/GB retrieval
├─ Break-even vs Standard: <1 access/month per object
└─ Examples: Backups, DR copies, monthly reports

Once per quarter → Glacier Instant Retrieval
├─ Cost: $0.004/GB/month + $0.03/GB retrieval
├─ Break-even vs Standard-IA: <1 access/quarter
├─ Instant access (milliseconds)
└─ Examples: Quarterly audits, compliance snapshots

1-2 times per year → Glacier Flexible Retrieval
├─ Cost: $0.0036/GB/month + $0.01/GB retrieval
├─ Access: 3-5 hours (expedited: 1-5 min at higher cost)
└─ Examples: Annual audit, legal discovery

Almost never → Deep Archive
├─ Cost: $0.00099/GB/month + $0.0025/GB retrieval
├─ Access: 12-48 hours
└─ Examples: 7-year compliance retention, raw backups

Don't know access pattern → Intelligent Tiering
├─ Automatically moves objects between tiers
├─ Monitoring fee: $0.0025 per 1,000 objects/month
├─ No retrieval fees when auto-tiered
└─ Best for: Data lakes, mixed-use datasets

Step 2: How fast do you need retrieval?

Milliseconds → Standard, Standard-IA, Glacier Instant
Minutes → Glacier Flexible (expedited)
Hours → Glacier Flexible (standard retrieval)
12+ hours → Deep Archive
```

### Cost Calculation at Scale

```
Example: Media company with 500TB total data

Analysis:
├─ 50TB active content (accessed daily) → Standard
├─ 100TB recent content (accessed monthly) → Standard-IA
├─ 150TB archive (accessed quarterly) → Glacier Instant
├─ 200TB deep archive (legal retention) → Deep Archive

Monthly cost:
├─ Standard: 50TB × $0.023 × 1024 = $1,178
├─ Standard-IA: 100TB × $0.0125 × 1024 = $1,280
├─ Glacier Instant: 150TB × $0.004 × 1024 = $614
├─ Deep Archive: 200TB × $0.00099 × 1024 = $203
├─ Total: $3,275/month

If ALL in Standard: 500TB × $0.023 × 1024 = $11,776/month
Savings from tiering: $8,501/month (72% reduction)

Lifecycle policy automation:
├─ Day 0: Standard (new uploads)
├─ Day 30: Transition to Standard-IA
├─ Day 90: Transition to Glacier Instant
├─ Day 365: Transition to Deep Archive
├─ Day 2555 (7 years): Delete (compliance met)
└─ Fully automated, no manual intervention
```

---

## MULTI-REGION S3 STRATEGY

### Cross-Region Replication (CRR)

```
What it does:
├─ Asynchronous replication between S3 buckets in different regions
├─ Objects replicated within seconds to minutes
├─ Versioning required on both source and destination
├─ Can replicate to same or different account

Replication rules:
├─ Entire bucket or prefix-based (folder)
├─ Filter by tag (e.g., replicate only "critical" tagged objects)
├─ Change storage class during replication (save cost in DR region)
├─ Change ownership (for cross-account)

What IS replicated:
├─ New objects (after rule is enabled)
├─ Object metadata and tags
├─ ACL updates (if configured)
└─ Object Lock retention settings

What is NOT replicated:
├─ Objects that existed before the rule (use S3 Batch Replication)
├─ Objects in Glacier/Deep Archive
├─ Encrypted objects (unless you configure KMS key access)
├─ Deletes (by default — can enable delete marker replication)
└─ Lifecycle transition actions

EXAM TRAP: "Pre-existing objects not replicated"
├─ CRR only replicates NEW objects after rule creation
├─ For existing objects: Use S3 Batch Replication (one-time job)
├─ This catches many candidates on the exam

Cost:
├─ Replication requests: $0.005 per 1,000 requests
├─ Data transfer: $0.02/GB (inter-region)
├─ Storage in destination: Normal storage class pricing
├─ Example: 1TB replicated → $20 transfer + destination storage
```

### S3 for Compliance (Data Residency)

```
Problem: GDPR requires EU data stays in EU, but US users need access

Solution 1: Regional buckets with CloudFront
├─ Bucket in eu-west-1 (data residency met)
├─ CloudFront distributes globally (caching at edge)
├─ Origin: eu-west-1 bucket
├─ Users see low latency (cached at nearest edge)
└─ Data at rest: Only in EU

Solution 2: Separate regional buckets
├─ EU data → eu-west-1 bucket
├─ US data → us-east-1 bucket
├─ Application logic routes by user region
├─ No cross-region replication for regulated data
└─ More complex application logic

Object Lock (WORM — Write Once Read Many):
├─ Governance mode: Privileged users can delete/overwrite
├─ Compliance mode: NO ONE can delete (even root account)
├─ Legal hold: Prevents deletion until hold removed
├─ Retention period: 1 day to unlimited
├─ Use for: Financial records, healthcare data, legal evidence

Exam scenario: "Regulatory requirement: data must not be deletable for 7 years"
├─ Answer: S3 Object Lock in Compliance mode, 7-year retention
├─ NOT: Governance mode (can be overridden)
├─ NOT: Bucket policy deny (can be changed by admin)
├─ NOT: MFA delete (protects versions, not retention)
```

---

## BEST PRACTICES

```
1. ✅ Enable versioning (recover from accidental delete)
2. ✅ Block public access by default (security)
3. ✅ Encrypt with SSE-KMS (better control)
4. ✅ Enable logging (audit trail)
5. ✅ Use lifecycle policies (auto cost optimization)
6. ✅ Enable MFA delete for critical data
7. ✅ Use CloudFront for web content (faster + cheaper)
8. ✅ Monitor bucket size (CloudWatch)
9. ✅ Enable cross-region replication (disaster recovery)
10. ✅ Use IAM policies, not bucket policies (more secure)
```

### Security Checklist

```
- [ ] Bucket is not publicly readable (Block Public Access ON)
- [ ] Encryption enabled (SSE-S3 or SSE-KMS)
- [ ] Versioning enabled (recover from delete)
- [ ] Logging enabled (audit trail)
- [ ] MFA delete enabled (compliance archives)
- [ ] Access via IAM roles (not bucket policy)
- [ ] CloudTrail logging (API audits)
- [ ] Bucket replication enabled (DR)
```

---

## TROUBLESHOOTING

### Problem: Bucket name already exists

```
Cause: S3 bucket names are globally unique

Solution:
1. Choose different name
2. Or add random suffix: my-photos-2024-xyz123

Naming rules:
- 3-63 characters
- Lowercase letters, numbers, hyphens
- Start/end with letter or number
```

### Problem: Access denied uploading

```
Cause: IAM permissions or public access block

Solutions:
1. Check IAM policy allows s3:PutObject
2. Check bucket is not blocking public access
3. Check security group (if from EC2)

Verify: aws s3 cp test.txt s3://my-bucket/test.txt
```

### Problem: High S3 costs

```
Causes:
1. Large unused objects (old versions, backups)
2. Excessive requests
3. High egress (data transfer)

Solutions:
1. Enable lifecycle policies (auto-transition)
2. Delete old versions (aws s3api delete-object-versions)
3. Use CloudFront (reduce S3 requests)
4. Combine small files (reduce requests)
5. Use S3 Intelligent Tiering (auto-optimize)
```

---

## Summary: S3 Decision Matrix

| Use Case | Storage Class | Tier Strategy |
|----------|---------------|----------------|
| Website static files | Standard | No change needed |
| Application data | Standard | Lifecycle after 30 days |
| Backups | Standard-IA | Lifecycle: Standard-IA → Glacier |
| Archives | Glacier | Fixed, no transition |
| Compliance (7+ yrs) | Deep Archive | Fixed, long-term |
| Unknown pattern | Intelligent Tiering | Auto-optimize |

