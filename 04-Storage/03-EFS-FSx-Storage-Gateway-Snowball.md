# AWS Storage Extras — Advanced Storage Services Guide

> **Notion tip:** Type /table of contents at the top of this page to get a clickable outline of all sections.

---

## FUNDAMENTAL CONCEPTS — BEYOND S3 AND EBS

### Why AWS Has So Many Storage Services

```
S3 and EBS cover the basics, but many workloads need something different:

Problem 1: "Multiple EC2 instances need the same files"
├─ EBS: Attached to ONE instance only
├─ S3: Object storage, not a mountable file system
├─ Solution: EFS (Elastic File System) — shared NFS mount
└─ Solution: FSx (Windows file shares, HPC with Lustre)

Problem 2: "On-premises apps need to access cloud storage"
├─ Can't rewrite the app to use S3 API
├─ App expects NFS/SMB/iSCSI (traditional protocols)
├─ Solution: Storage Gateway (translates protocols → S3/Glacier)
└─ Presents cloud storage as local NFS/SMB/iSCSI

Problem 3: "Need to move terabytes/petabytes of data to AWS"
├─ Internet: 10TB over 100Mbps = 9+ days
├─ Solution (online): DataSync (10x faster than rsync)
├─ Solution (offline): Snowball (ship physical device)
├─ Solution (massive): Snowmobile (ship a literal truck)
└─ Rule: If transfer takes >7 days on your line → physical device

Problem 4: "Need centralized backup across all AWS services"
├─ Each service has its own backup mechanism
├─ Hard to manage backup policies across RDS + EBS + EFS + DynamoDB
├─ Solution: AWS Backup (one policy, all services)
└─ Cross-region, cross-account, compliance retention

The exam tests: "Given THIS storage requirement, which service?"
├─ Shared file system → EFS or FSx
├─ Hybrid (on-prem + cloud) → Storage Gateway
├─ Large data transfer → DataSync or Snowball
├─ Centralized backup → AWS Backup
├─ HPC storage → FSx for Lustre
├─ Windows file server → FSx for Windows
└─ Tape replacement → Storage Gateway (Tape Gateway)
```

---

## EFS (ELASTIC FILE SYSTEM)

### What is EFS?

**EFS** = Network File System (NFS) shared file storage

```
Think of it as:
├─ Shared drive accessible from multiple EC2 instances
├─ Auto-scaling (grows as you add files)
├─ Highly available across AZs
├─ Pay for what you use (no pre-provisioning)
└─ Performance mode or cost-optimized mode

Different from EBS:
- EBS: Block storage (one instance only)
- EFS: File system (multiple instances)
```

### EFS vs EBS

| Feature | EBS | EFS |
|---------|-----|-----|
| **Access** | Single instance | Multiple instances |
| **Protocol** | Block storage | NFS (network) |
| **Type** | Block device | File system |
| **Cost** | $0.10/GB/month | $0.30/GB/month |
| **Scalability** | Resizable | Auto-scaling |
| **Multi-AZ** | Via Multi-AZ | Native |
| **Use** | OS, databases | Shared data, NFS |

### Use Cases

```
✅ Shared application files
✅ Machine learning training (multiple instances read same data)
✅ Container orchestration (Kubernetes, Docker)
✅ Development environments (shared code)
✅ CMS file uploads (shared across servers)
✅ Collaborative workspaces
```

### Creating EFS

```bash
# Step 1: Create EFS
aws efs create-file-system \
  --performance-mode generalPurpose \
  --throughput-mode bursting \
  --encrypted \
  --tags Key=Name,Value=my-efs

# Output: FileSystemId: fs-12345678

# Step 2: Create mount targets (one per AZ)
aws efs create-mount-target \
  --file-system-id fs-12345678 \
  --subnet-id subnet-us-east-1a \
  --security-groups sg-efs

aws efs create-mount-target \
  --file-system-id fs-12345678 \
  --subnet-id subnet-us-east-1b \
  --security-groups sg-efs

# Step 3: Mount on EC2 instance
ssh -i key.pem ec2-user@54.123.45.67

# Inside instance:
sudo yum install -y nfs-utils
sudo mkdir -p /mnt/efs
sudo mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2 \
  fs-12345678.efs.us-east-1.amazonaws.com:/ /mnt/efs

# Verify
mount | grep efs
# Output: fs-12345678.efs.us-east-1.amazonaws.com:/ on /mnt/efs type nfs4

# Use EFS
touch /mnt/efs/shared-file.txt
# File accessible from other EC2 instances mounted to same EFS
```

### EFS Performance & Throughput

```
Performance Modes:
├─ General Purpose (default)
│  └─ Recommended for most workloads
│  └─ Low latency, consistent performance
│
└─ Max IO
   └─ Higher latency but better aggregate throughput
   └─ For parallel heavy workloads

Throughput Modes:
├─ Bursting (default)
│  └─ $0.30/GB/month
│  └─ Baseline: 1MB/s per GB stored
│  └─ Burst: up to 100MB/s
│  └─ Good for: Intermittent workloads
│
└─ Provisioned
   └─ $6 per 100MB/s provisioned throughput
   └─ Guaranteed throughput (not burst)
   └─ Good for: Consistent high-throughput workloads
```

### EFS Cost

```
Storage: $0.30/GB/month (expensive!)
Provisioned throughput: $6 per 100MB/s/month

Example: 100GB, bursting mode
- Storage: 100GB × $0.30 = $30/month
- Throughput: Included (bursting)
- Total: ~$30/month

Compare to EBS:
- 100GB EBS: 100GB × $0.10 = $10/month (3× cheaper!)

When EFS cost justified:
✅ Multiple instances need same data
✅ Auto-scaling (growth isn't predictable)
✅ Shared storage requirement (no alternative)
```

---

## FSX (FILE SERVERS)

### What is FSx?

**FSx** = Managed file servers (Windows or Lustre)

```
Like hiring a managed file server admin

FSx for Windows File Server:
├─ SMB/CIFS protocol (Windows shares)
├─ Active Directory integration
├─ DFS (Distributed File System)
├─ Great for: Windows environments
└─ Cost: $0.42/GB/month + throughput

FSx for Lustre:
├─ Lustre file system (Linux)
├─ Optimized for HPC (high performance computing)
├─ Great for: Machine learning, simulations
└─ Cost: $0.165/GB/month + provisioned throughput
```

### EFS vs FSx

| Feature | EFS | FSx Windows | FSx Lustre |
|---------|-----|------------|-----------|
| **Protocol** | NFS | SMB/CIFS | Lustre (HPC) |
| **OS** | Linux | Windows | Linux |
| **Cost** | $0.30/GB | $0.42/GB | $0.165/GB |
| **Performance** | Good | Excellent | Extreme (HPC) |
| **AD Integration** | No | Yes | No |
| **Use** | Linux shared | Windows shares | Machine learning |

### FSx for Windows File Server

```
Use case: Windows environments with shared files

Features:
✅ SMB 2.0, 3.0 support
✅ Active Directory integration
✅ DFS (multiple file server replication)
✅ Backups included
✅ Accessible from Windows, Mac, Linux

Example setup:
1. Create FSx for Windows File Server
2. Join to Active Directory
3. Create SMB shares
4. Mount from EC2/On-premises
5. Share files like traditional Windows file server
```

**Creating FSx for Windows**:
```bash
aws fsx create-file-system \
  --file-system-type WINDOWS \
  --storage-capacity 100 \
  --subnet-ids subnet-12345 \
  --security-group-ids sg-12345 \
  --windows-configuration '{
    "ActiveDirectoryId": "d-12345",
    "ThroughputCapacity": 8
  }'

Result: Managed Windows file server
Cost: ~$44/month (100GB) + throughput
```

### FSx for Lustre (Machine Learning)

```
Use case: Machine learning, HPC, data processing

Features:
✅ Optimized for parallel workloads
✅ 100 GB/s throughput possible
✅ Auto-linking to S3 (read data directly from S3)
✅ Great for: ML training, simulations

Example setup:
1. Create FSx for Lustre
2. Link to S3 bucket with training data
3. Training instances access like local filesystem
4. ML framework reads files (Lustre backend = S3)
5. Write results back to S3

Cost: $0.165/GB + provisioned throughput
```

---

## STORAGE GATEWAY

### What is Storage Gateway?

**Storage Gateway** = Hybrid cloud storage

```
Connects on-premises data center to AWS

Use case: Gradually migrate to cloud

Gateway Types:
├─ File Gateway (NFS/SMB)
├─ Volume Gateway (iSCSI block storage)
└─ Tape Gateway (archival)
```

### File Gateway

```
Use case: NFS/SMB access to S3

How it works:
1. Install Storage Gateway on-premises
2. Mount NFS/SMB share (appears as local)
3. Write files → Cached locally, backed up to S3
4. Read files → From local cache or S3
5. Bandwidth optimized (delta sync)

Benefits:
✅ On-premises apps see it as local filesystem
✅ Data backed up in S3
✅ Low latency (cached locally)
✅ Gradual migration path
```

**Setup**:
```bash
# 1. Install Storage Gateway (on-premises)
# Download: AWS Storage Gateway appliance
# Configure: Activate, select region, create S3 bucket

# 2. Create NFS share
aws storagegateway create-nfs-file-share \
  --gateway-arn arn:aws:storagegateway:us-east-1:ACCOUNT:gateway/GATEWAY-ID \
  --role-arn arn:aws:iam::ACCOUNT:role/storagegateway-role \
  --location-arn arn:aws:s3:::my-bucket
  --client-list 192.168.1.0/24  # On-premises network

# 3. Mount on-premises
mount -t nfs -o nolock 192.168.1.100:/arn:aws:s3:::my-bucket /mnt/s3

# Files on /mnt/s3 sync to S3
```

### Volume Gateway

```
Use case: iSCSI block storage backed by EBS/S3

How it works:
1. Install gateway on-premises
2. Present iSCSI LUNs (block devices)
3. On-premises apps see as SAN storage
4. Data synced to AWS EBS snapshots

Use: Disaster recovery (snapshots in AWS)
```

### Tape Gateway

```
Use case: Virtual tape library for archival

How it works:
1. Replaces physical tape drives
2. Write to virtual tapes (appears as tape)
3. Virtual tapes backed by S3 Glacier
4. Lowest cost archival

Cost: Fraction of physical tape infrastructure
Use: Compliance, long-term retention
```

---

## AWS BACKUP

### What is AWS Backup?

**AWS Backup** = Centralized backup management

```
One dashboard to manage all backups:
├─ EC2 instances
├─ RDS databases
├─ EFS file systems
├─ DynamoDB tables
├─ S3 objects
└─ On-premises data (via Storage Gateway)

Benefits:
✅ Centralized policy management
✅ Scheduled backups
✅ Compliance reporting
✅ Cross-region backup
✅ Retention policies
```

### Creating Backup Plans

```bash
# Create backup plan (daily backups, 30 day retention)
aws backup create-backup-plan \
  --backup-plan '{
    "BackupPlanName": "daily-backups",
    "Rules": [{
      "RuleName": "daily",
      "TargetBackupVaultName": "default",
      "ScheduleExpression": "cron(0 2 * * ? *)",
      "StartWindowMinutes": 60,
      "CompletionWindowMinutes": 120,
      "Lifecycle": {
        "DeleteAfterDays": 30,
        "MoveToColdStorageAfterDays": 7
      }
    }]
  }'

# Assign resources to plan
aws backup create-backup-selection \
  --backup-plan-id my-plan-id \
  --backup-selection '{
    "SelectionName": "my-resources",
    "Type": "RESOURCES",
    "Resources": [
      "arn:aws:ec2:us-east-1:ACCOUNT:instance/i-123456",
      "arn:aws:rds:us-east-1:ACCOUNT:db:mydb"
    ]
  }'

Result: Daily automated backups
Cost: Small per GB (varies by service)
```

### Backup Lifecycle

```
Day 1: Daily backup → Backup vault (hot storage)
Day 7: Move to cold storage (cheaper)
Day 30: Delete (retention expires)

Cost:
- Hot storage: $0.05/GB/month
- Cold storage: $0.01/GB/month (80% savings!)
```

---

## DATASYNC

### What is DataSync?

**DataSync** = Fast data transfer service

```
Move large amounts of data between:
├─ On-premises → AWS
├─ AWS → On-premises
├─ AWS region → AWS region
└─ AWS service → AWS service

Speed:
- Standard: ~100 Mbps
- Optimized: Can use full network bandwidth
```

### Use Cases

```
✅ Data migration (on-premises → AWS)
✅ Data distribution (AWS → multiple sites)
✅ Disaster recovery (backup to another region)
✅ Hybrid cloud operations
✅ One-time large data transfers
```

**Example: Migrate 100TB on-premises to S3**

```bash
# Traditional copy via internet
100TB ÷ 100 Mbps = 1M seconds = 12 days!

# With DataSync
- DataSync agent on-premises
- Direct connect or internet (still optimized)
- Multi-threaded transfer
- Bandwidth: 400 Mbps+ (with optimization)
- Time: 100TB ÷ 400 Mbps = ~260K seconds = 3 days
- Plus DataSync cost: ~$0.0125/GB = $1.25M
```

---

## SNOWBALL & PHYSICAL TRANSFER

### What is Snowball?

**Snowball** = Physical data transfer appliance

```
For massive data (100TB+):

Snowball Device:
├─ Physical device (briefcase-sized)
├─ 50TB or 80TB capacity
├─ Ship via FedEx/UPS
├─ Plug into on-premises network
├─ Fill with data
├─ Ship back to AWS
└─ AWS loads into S3

Cost:
- Device: $200-300 per device
- Shipping: Included
- Per TB: ~$0.005-0.01
```

### When to Use Snowball

```
Calculate transfer time:

Internet (100 Mbps):
100TB ÷ 100 Mbps = 1M seconds = 12 days
Cost: DataSync $1.25M + internet

Snowball:
- Fill device: 1 day
- Ship to AWS: 5 days
- AWS processing: 2 days
- Total: ~1 week
- Cost: $300 device + shipping (~$500)
- Total cost: ~$800 (vs $1.25M!)

Break-even: > 10TB (usually worth it for 50TB+)
```

### Snowball Edge

```
Snowball Edge (more powerful):
├─ 100TB storage
├─ Compute capability (EC2, Lambda)
├─ Run applications on device
├─ Useful for: Remote sites without connectivity
└─ Cost: Similar to standard Snowball
```

### Snowmobile (Massive Scale)

```
For exabyte-scale transfers:

Snowmobile:
├─ 100PB capacity (100,000TB!)
├─ Actual truck that comes to your site
├─ Load data, truck drives to AWS
├─ Used by: Enterprises with massive migration
└─ Cost: Negotiated (very expensive devices)

Example: AWS migrated Foxwoods Casino Resort
- 100+ petabytes of data
- Snowmobiles sent to their data center
```

---

## COMPARISON — WHEN TO USE

### Storage by Use Case

| Use Case | Service | Cost | Speed | Complexity |
|----------|---------|------|-------|------------|
| **Single instance storage** | EBS | $0.10/GB | Block | Low |
| **Shared Linux files** | EFS | $0.30/GB | Network | Medium |
| **Shared Windows files** | FSx | $0.42/GB | Network | Medium |
| **ML training data** | FSx Lustre | $0.165/GB | Extreme | High |
| **Hybrid on-prem** | Storage Gateway | $0.05/GB | Slow | Medium |
| **Regular backups** | AWS Backup | $0.05/GB | Auto | Low |
| **Fast cloud transfer** | DataSync | $0.0125/GB | Medium | Medium |
| **Massive migration** | Snowball | $0.005/GB | Physical | Medium |

---

## PRACTICAL EXAMPLES

### Example 1: Machine Learning Training (EFS)

```bash
# Multiple training instances share data

# Setup EFS
aws efs create-file-system --performance-mode generalPurpose

# Mount on 10 training instances
for i in {1..10}; do
  ssh ec2-user@training-$i "sudo mount -t nfs4 fs-12345.efs.us-east-1.amazonaws.com:/ /mnt/training-data"
done

# Training code (Python)
import torch
from torch.utils.data import DataLoader

dataset = torch.utils.data.ImageFolder('/mnt/training-data/images')
loader = DataLoader(dataset, batch_size=32, num_workers=4)

for epoch in range(10):
  for batch in loader:
    # Train model
    pass

# All 10 instances read same data from EFS
# Cost: 500GB × $0.30 = $150/month for shared data
```

### Example 2: Windows File Sharing (FSx)

```bash
# Windows environment with shared files

# Create FSx for Windows
aws fsx create-file-system \
  --file-system-type WINDOWS \
  --storage-capacity 100 \
  --windows-configuration '{
    "ActiveDirectoryId": "d-12345",
    "ThroughputCapacity": 8
  }'

# On Windows machine
# Map network drive: \\fs-12345.mydomain.com\share

# Result: Traditional Windows file sharing
# Cost: ~$44/month + throughput
```

### Example 3: Hybrid Cloud (Storage Gateway)

```bash
# On-premises app with cloud backup

# On-premises: Install Storage Gateway
# Create NFS share pointing to S3

# App writes files to local NFS mount
/mnt/s3/documents/report.pdf → Cached locally
                             → Synced to S3

# Disaster recovery
# Files in S3 can be accessed from cloud
# Gradual cloud migration (cold storage tier)

# Cost: $0.05/GB hot + $0.01/GB cold
```

### Example 4: Massive Migration (Snowball)

```bash
# Migrate 200TB on-premises database to AWS

# Without Snowball
- Internet transfer: 2M seconds = 24 days
- Cost: DataSync + internet bandwidth

# With Snowball
- Order 3 Snowball devices (50TB each)
- Ship device to site, load 50TB each
- Ship back to AWS (3-5 days)
- AWS loads into S3 + restore to RDS
- Total time: ~2 weeks
- Cost: 3 × $300 device + shipping + DataSync

# Result: Massive time savings + lower cost
```

---

## COST OPTIMIZATION

### Storage Cost Comparison (100GB)

```
EBS: 100GB × $0.10 = $10/month
EFS: 100GB × $0.30 = $30/month (3× more!)
FSx: 100GB × $0.42 = $42/month (4× more!)
S3 Standard: 100GB × $0.023 = $2.30/month
S3 Glacier: 100GB × $0.004 = $0.40/month
Snowball: $300 device for 50TB = $0.006/GB (very cheap!)
```

### Cost by Scenario

```
Shared data (Linux):
EFS needed → Cheaper than EC2 storage per instance

Shared data (Windows):
FSx Windows → No alternative

Machine Learning:
FSx Lustre → But only if compute-intensive

Backups:
AWS Backup + Glacier → Cheapest long-term

One-time migration (100TB+):
Snowball → Much cheaper than DataSync/internet
```

---

## HYBRID STORAGE ARCHITECTURE (SAP Theory)

### Storage Gateway Patterns

```
Problem: On-premises applications need to access AWS storage
without rewriting the application

Storage Gateway types:

1. S3 File Gateway
   ├─ Presents: NFS/SMB file shares to on-prem servers
   ├─ Backend: S3 (files stored as objects)
   ├─ Cache: Frequently accessed data cached locally
   ├─ Use for: File shares, backups, media processing
   ├─ Migration: Gradually move files to S3
   └─ Exam signal: "On-prem NFS/SMB access to cloud storage"

2. FSx File Gateway
   ├─ Presents: SMB file shares backed by FSx for Windows
   ├─ Cache: Local cache for low-latency access
   ├─ Use for: Windows file shares with cloud backup
   └─ Exam signal: "Windows file server in cloud, local cache"

3. Volume Gateway (Stored)
   ├─ Presents: iSCSI block volumes
   ├─ Data: Stored locally, backed up to S3 as EBS snapshots
   ├─ Use for: Primary data on-prem, DR copy in AWS
   └─ Exam signal: "Block storage with cloud backup"

4. Volume Gateway (Cached)
   ├─ Presents: iSCSI block volumes
   ├─ Data: Stored in S3, frequently accessed data cached locally
   ├─ Use for: Extend storage capacity to cloud
   └─ Exam signal: "Expand storage without buying hardware"

5. Tape Gateway
   ├─ Presents: Virtual tape library (VTL) via iSCSI
   ├─ Backend: S3 Glacier / Deep Archive
   ├─ Use for: Replace physical tape backup
   ├─ Compatible: Veeam, Veritas, Commvault, etc.
   └─ Exam signal: "Replace tape backup", "archive"

Decision: Which gateway type?
├─ File access (NFS/SMB): S3 File Gateway or FSx File Gateway
├─ Block access (iSCSI): Volume Gateway (cached or stored)
├─ Tape replacement: Tape Gateway
├─ Windows SMB: FSx File Gateway
└─ Linux NFS: S3 File Gateway
```

### Data Transfer Decision

```
How to move data to AWS (by volume):

< 10 GB: Internet transfer (AWS CLI, SDK)
├─ Time: Minutes to hours
├─ Cost: Data transfer out (free in)
└─ Tools: aws s3 cp, aws s3 sync

10 GB - 10 TB: DataSync
├─ Time: Hours to days (depends on bandwidth)
├─ Speed: Up to 10 Gbps per agent
├─ Features: Incremental, scheduled, verification
├─ Cost: $0.0125 per GB transferred
└─ Tools: DataSync agent on-prem + AWS console

10 TB - 80 TB: Snowball Edge
├─ Time: 1-2 weeks (ship device)
├─ Capacity: 80TB per device
├─ Cost: ~$300 per device (10-day use)
├─ Features: Local compute, encryption, ruggedized
└─ Tools: Snowball client, S3 adapter

80 TB - 1 PB: Multiple Snowballs or Snowmobile
├─ Snowball: Order multiple devices in parallel
├─ Cost: Multiple × $300
└─ Time: 2-3 weeks per batch

> 1 PB: Snowmobile
├─ Capacity: 100 PB per truck
├─ Time: Weeks (physical shipping)
├─ Cost: Significant (contact AWS)
├─ Use for: Data center migration
└─ Exam: This is a literal shipping container truck

Online ongoing sync: DataSync or Storage Gateway
├─ DataSync: Scheduled sync (hourly, daily)
├─ Storage Gateway: Real-time caching + background sync
└─ For continuous replication: DMS (databases), CRR (S3)

Exam formula: "Transfer time calculation"
├─ Bandwidth: 1 Gbps = ~125 MB/s = ~10 TB/day
├─ 100 TB over 1 Gbps: ~10 days (assuming 100% utilization)
├─ 100 TB over 100 Mbps: ~100 days
├─ If > 1 week to transfer: Consider Snowball
└─ Rule of thumb: If transfer takes >7 days on your line → physical device
```

### Storage Performance Comparison

```
Service        | Latency    | Throughput      | IOPS           | Use Case
───────────────────────────────────────────────────────────────────────────
Instance Store | <0.1ms     | 3.5 GB/s        | 400k+          | Temp/cache
EBS gp3        | <1ms       | 1 GB/s          | 16,000         | General
EBS io2        | <1ms       | 4 GB/s          | 256,000        | Databases
EFS Standard   | <1ms       | 10+ GB/s        | 55,000         | Shared files
EFS One Zone   | <1ms       | 10+ GB/s        | 55,000         | Non-critical
FSx Lustre     | <1ms       | 1+ TB/s         | Millions       | HPC
FSx Windows    | <1ms       | 2+ GB/s         | 350,000        | Windows
S3             | 50-100ms   | 100+ Gbps       | 5,500 PUT/s    | Objects
S3 Express     | <10ms      | High            | High           | Analytics

Exam decision by performance need:
├─ Highest IOPS: Instance store (ephemeral) or io2 (persistent)
├─ Highest throughput: FSx Lustre
├─ Shared across instances: EFS (Linux) or FSx Windows
├─ Object storage: S3 (Standard or Express One Zone)
├─ Cheapest persistent: EBS gp3
└─ Cheapest archive: S3 Glacier / Deep Archive
```

---

## AWS TRANSFER FAMILY (SAA)

```
What: Managed SFTP/FTPS/FTP/AS2 server backed by S3 or EFS

Problem: Partners send files via SFTP, your team uses S3
├─ Build custom SFTP server on EC2? → Operational burden
├─ Transfer Family: Managed SFTP endpoint → Files land in S3
└─ Partners keep using SFTP, you work with S3

How it works:
├─ Create Transfer Family server (SFTP/FTPS/FTP endpoint)
├─ Map users to IAM roles (each user → specific S3 path)
├─ Partners connect via standard SFTP client
├─ Files automatically stored in S3 (or EFS)
├─ Trigger: S3 event → Lambda (process uploaded files)
└─ Cost: $0.30/hour (~$219/month) + $0.04/GB transferred

Authentication:
├─ Service-managed: Transfer Family manages users + SSH keys
├─ Custom: Lambda function validates credentials (use existing directory)
├─ AD integration: Microsoft Active Directory via AWS Directory Service
└─ Exam: "Migrate existing SFTP workflow to AWS" = Transfer Family

Exam scenario: "Partners upload files via SFTP, need to process in S3"
├─ Answer: Transfer Family (SFTP → S3) + Lambda (process)
├─ NOT: EC2 running SFTP server (operational burden)
```

---

## BEST PRACTICES

```
1. ✅ EFS only for multiple-instance sharing (not single instance)
2. ✅ FSx Lustre for HPC (not general purpose)
3. ✅ Enable encryption on all storage
4. ✅ Use backup plans for automatic recovery
5. ✅ Move cold data to Glacier (lifecycle policies)
6. ✅ Snowball for 50TB+ migrations (not small transfers)
7. ✅ Storage Gateway for hybrid environments
8. ✅ Monitor storage growth (CloudWatch)
9. ✅ Test restore procedures regularly
10. ✅ Use DataSync for fast cloud-to-cloud transfers
```

---

## Decision Tree

```
What storage do I need?

Single instance?
├─ YES → EBS (block storage)
└─ NO
   └─ Multiple instances need same files?
      ├─ Linux? → EFS
      ├─ Windows? → FSx Windows
      └─ HPC/ML? → FSx Lustre

On-premises hybrid?
├─ YES → Storage Gateway
└─ NO

Need backups?
├─ YES → AWS Backup
└─ NO

Massive data transfer (100TB+)?
├─ YES → Snowball
└─ NO → DataSync or internet
```

