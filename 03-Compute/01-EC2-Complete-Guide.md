# EC2, Networking & Storage — Complete Guide

## Quick Overview

| Component | Purpose | Use Case |
|-----------|---------|----------|
| **EC2** | Virtual machines in the cloud | Web servers, databases, applications |
| **Networking** | Connect EC2 instances securely | VPC, security groups, routing |
| **Storage** | Store data persistently | EBS (blocks), EFS (files), S3 (objects) |

---

## FUNDAMENTAL CONCEPTS — EC2, NETWORKING & STORAGE

### What EC2 Is and Why It's the Core of AWS

```
EC2 = Elastic Compute Cloud = Virtual machines in the cloud

Before EC2 (traditional IT):
├─ Buy server hardware (3-6 month procurement)
├─ Install in data center (racking, cabling, power)
├─ Install OS and software (days)
├─ Over-provision for peak (waste money 90% of the time)
├─ Hardware fails → buy replacement, wait weeks
└─ Total time from "need a server" to "running": MONTHS

With EC2:
├─ Launch instance in seconds (choose OS, size, region)
├─ Scale up: Bigger instance in minutes
├─ Scale out: 100 more instances in minutes
├─ Pay by the second (stop = stop paying)
├─ Instance fails → launch replacement in seconds
└─ Total time from "need a server" to "running": MINUTES

EC2 is not just "servers in the cloud." It's the building block for:
├─ Web servers, API servers, application servers
├─ Databases (self-managed MySQL, PostgreSQL, etc.)
├─ Batch processing, CI/CD, build servers
├─ Machine learning training (GPU instances)
├─ High-performance computing (cluster placement groups)
└─ Anything you'd run on a physical server

EC2 pricing models (critical for cost optimization):
├─ On-Demand: Pay per second, no commitment, full price
├─ Reserved: 1-3 year commitment, save 30-72%
├─ Savings Plans: Flexible commitment, save 30-72%
├─ Spot: Use spare capacity, save 60-90%, can be interrupted
└─ Dedicated: Physical server for you only (compliance, licensing)

Exam default: On-Demand for variable, Reserved/Savings Plans for steady,
Spot for fault-tolerant batch work (never Spot for databases or stateful)
```

### The Three Pillars: Compute, Network, Storage

```
Every EC2 workload needs all three:

COMPUTE (EC2 instance):
├─ CPU: Processing power (vCPUs)
├─ Memory: RAM (GiB)
├─ Instance type determines the ratio
└─ Choose based on workload: CPU-heavy, memory-heavy, balanced

NETWORK (VPC + ENI):
├─ Each instance lives in a VPC subnet
├─ Gets private IP (always) + optional public IP
├─ Security Groups control traffic (firewall)
├─ Bandwidth scales with instance size
└─ Enhanced Networking (ENA) for high performance

STORAGE (EBS + Instance Store):
├─ EBS: Persistent block storage (survives instance stop/terminate)
│  ├─ gp3: General purpose SSD (default, most workloads)
│  ├─ io2: High IOPS SSD (databases)
│  ├─ st1: Throughput HDD (big data)
│  └─ sc1: Cold HDD (infrequent access)
├─ Instance Store: Ephemeral storage (lost on stop/terminate)
│  ├─ Highest performance (physically attached)
│  └─ Use for: Cache, temporary files, scratch data
└─ EFS: Shared file system (mount from multiple instances)

Exam decision:
├─ "Need persistent data" → EBS
├─ "Need fastest possible I/O, data can be lost" → Instance Store
├─ "Need shared between instances" → EFS
├─ "Need object storage" → S3 (not attached to EC2 directly)
```

---

## PART 1: EC2 FUNDAMENTALS

### What is EC2?
**Amazon Elastic Compute Cloud** — Virtual machines (called instances) that you can launch, configure, and manage on AWS.

### Instance Types — Choosing the Right Size

**Why it matters**: Wrong instance type = wasted money or poor performance

#### Common Instance Families

| Family | Processor | Use Case | Examples |
|--------|-----------|----------|----------|
| **T-series** | Burstable CPU | Web apps, dev/test, low-traffic | t3.micro, t3.small |
| **M-series** | Balanced | General-purpose apps, APIs | m5.large, m6i.xlarge |
| **C-series** | High CPU | Compute-intensive, batch jobs | c5.large, c6i.2xlarge |
| **R-series** | High Memory | Databases, in-memory caching | r5.large, r6i.xlarge |
| **I-series** | NVMe Storage | Databases, data warehouses | i3.large |
| **G-series** | GPU | ML, graphics, video encoding | g4dn.xlarge |
| **Graviton** | ARM-based | Cost savings (20-30% cheaper) | t4g, m7g, c7g |

#### Size Naming
```
t3.micro → t = family, 3 = generation, micro = size
Sizes: nano < micro < small < medium < large < xlarge < 2xlarge < 4xlarge
```

### Instance Storage Types

#### 1. **EBS (Elastic Block Store)** — Persistent Block Storage
- ✅ Survives instance stop/reboot
- ✅ Can detach and reattach
- ✅ Independent snapshots
- ❌ Tied to one Availability Zone
- **Good for**: Root volumes, databases, file systems

#### 2. **Instance Store** — Ephemeral Local Storage
- ✅ Very fast (NVMe)
- ❌ Lost when instance stops/terminates/fails
- ❌ Cannot reboot without losing data
- **Good for**: Temporary data, caches, buffers

**Rule of thumb**: Use EBS for anything important, instance store for temporary data only

### Instance Storage vs EBS — Detailed Comparison

#### Instance Store (Ephemeral)

**What it is**: Local, directly-attached NVMe or HDD storage (not over network)

**Performance**:
```
Speed:        ⚡⚡⚡ Ultra-fast (NVMe: 1-2 million IOPS)
Latency:      Microseconds
Throughput:   Up to 432 GB/s
Network:      Direct to instance (not network-bound)
```

**Persistence**:
```
Data LOST when:
❌ Instance stops
❌ Instance terminates
❌ Hardware failure
❌ Instance type change
❌ Scheduled AWS maintenance

Data SURVIVES:
✅ Reboot only (running → rebooting → running)
```

**Cost**:
```
✅ FREE (included with instance)
No additional charges
```

**Use cases**:
```
✅ Cache layer (Redis, Memcached)
✅ Temporary data (batch processing)
✅ Session storage (ephemeral data)
✅ Buffer for log processing
✅ Non-critical state

❌ NOT for: Databases, persistent data, anything important
```

**Instance families with Instance Store**:

```
No Instance Store:
└─ t3, t3a, t4g (burstable)

With Instance Store (fast NVMe):
├─ i3, i3en (storage optimized - up to 60TB!)
├─ c5d, c6i, c7i (compute with storage)
├─ m5d, m6i, m7i (general with storage)
└─ r5d, r6i, r7i (memory with storage)

Example: i3en.3xlarge
- 30 vCPU
- 240 GB RAM
- 15 NVMe volumes × 1.9 TB = 28.5 TB instance store!
```

**Accessing instance store from inside instance**:

```bash
# List attached instance store volumes
lsblk
# Output:
# nvme0n1         259:0    0  100G  0 disk
# nvme1n1         259:1    0 1.9T  0 disk  ← Instance store
# nvme2n1         259:2    0 1.9T  0 disk  ← Instance store

# Or with df
df -h
# Look for volumes NOT mounted (raw)

# Format and mount instance store
sudo mkfs.ext4 /dev/nvme1n1
sudo mkdir -p /mnt/instance-store
sudo mount /dev/nvme1n1 /mnt/instance-store

# Add to fstab for persistence (survives reboot)
echo "/dev/nvme1n1 /mnt/instance-store ext4 defaults,nofail 0 2" | sudo tee -a /etc/fstab

# Verify
df -h /mnt/instance-store
# Instance store now ready to use for temporary data!
```

#### EBS (Persistent)

**What it is**: Network-attached block storage (over fast AWS network)

**Performance**:
```
Speed:        ⚡⚡ Fast (gp3: 3k-16k IOPS)
Latency:      Single-digit milliseconds
Throughput:   gp3: 125-1,000 MB/s
Network:      Over AWS internal network (low latency)
```

**Persistence**:
```
Data SURVIVES:
✅ Instance stop/start
✅ Instance reboot
✅ Instance terminate (if not set to delete on terminate)
✅ Hardware failure (replicated internally)
✅ Instance type change

Data INDEPENDENT:
✅ Can detach and reattach to different instance
✅ Can create snapshots
✅ Can share across instances (rare)
```

**Cost**:
```
❌ Charged per GB per month (~$0.10/GB)
❌ Charged for snapshots (~$0.10/GB)
❌ Additional IOPS charges (gp3: $0.005 per IOPS)

Example: 100GB gp3 with 5,000 IOPS
- Storage: $10/month
- Extra IOPS (2k): $10/month
- Total: ~$20/month
```

**Use cases**:
```
✅ Root volume (OS, applications)
✅ Databases (SQL, NoSQL)
✅ File systems
✅ Any persistent data
✅ Data needing backup/recovery
```

---

### Instance Storage + EBS Combination (Best of Both)

**Optimal strategy**: Use BOTH on instance

```
EC2 Instance (c5d.2xlarge example)
│
├─ Root Volume (EBS gp3 - 100GB)
│  └─ OS (Amazon Linux 2)
│  └─ Applications
│  └─ Persistent data
│  └─ Cost: ~$10/month
│
├─ Data Volume (EBS gp3 - 500GB)
│  └─ Databases
│  └─ Important files
│  └─ Backed up via snapshots
│  └─ Cost: ~$50/month
│
└─ Cache Volume (Instance Store NVMe - 400GB)
   └─ Redis cache
   └─ Temporary data
   └─ Fast access
   └─ Cost: FREE
   └─ Lost on stop → OK (cache can be regenerated)
```

**Benefits**:
```
✅ Persistent data on EBS (safe)
✅ High-speed cache on instance store (fast)
✅ Cost optimized (don't pay for temporary data)
```

---

### EBS Volume Management — Deep Dive

#### Root Volume vs Additional Volumes

**Root Volume** (/dev/xvda, /dev/sda1):
```
- Contains OS and applications
- Attached at launch
- Usually deleted when instance terminates
- Cannot detach while instance running (on some systems)

Default setup:
└─ /dev/xvda: 30-100GB EBS gp3 (root)
```

**Additional Volumes** (/dev/xvdb, /dev/xvdc, ...):
```
- Added after launch
- Can detach/reattach while running
- Persist after instance terminate
- Can move between instances

Example multi-volume setup:
├─ /dev/xvda: 100GB (root - OS)
├─ /dev/xvdb: 500GB (database data)
├─ /dev/xvdc: 200GB (backups)
└─ /dev/xvdd: 1TB (instance store cache)
```

#### Attaching/Detaching Volumes

**Attach EBS volume to running instance**:

```bash
# Step 1: Create or identify volume
aws ec2 create-volume --size 500 --volume-type gp3 \
  --availability-zone us-east-1a
# VolumeId: vol-data123

# Step 2: Attach to running instance
aws ec2 attach-volume \
  --volume-id vol-data123 \
  --instance-id i-production \
  --device /dev/sdf

# Device names mapping:
# /dev/sdf  → /dev/nvme1n1 inside instance
# /dev/sdg  → /dev/nvme2n1 inside instance
# /dev/sdh  → /dev/nvme3n1 inside instance

# Step 3: Inside instance, find the volume
lsblk
# nvme1n1  → This is /dev/sdf (newly attached)

# Step 4: Format if new volume
sudo mkfs.ext4 /dev/nvme1n1

# Step 5: Mount
sudo mkdir -p /data
sudo mount /dev/nvme1n1 /data
sudo chown ec2-user:ec2-user /data

# Step 6: Make persistent (survives reboot)
echo "/dev/nvme1n1 /data ext4 defaults,nofail 0 2" | sudo tee -a /etc/fstab

# Step 7: Verify
df -h
# /data should show 500GB
```

**Detach volume while instance running**:

```bash
# Step 1: Unmount inside instance (SSH first)
sudo umount /data

# Step 2: Detach from AWS
aws ec2 detach-volume --volume-id vol-data123

# Volume now detached but NOT deleted
# Can attach to another instance!
```

**Attach same volume to different instance**:

```bash
# Volume must be in AVAILABLE state
aws ec2 describe-volumes --volume-ids vol-data123 \
  --query 'Volumes[0].State'
# Output: available

# Attach to new instance
aws ec2 attach-volume \
  --volume-id vol-data123 \
  --instance-id i-backup \
  --device /dev/sdf

# Inside new instance
sudo mount /dev/nvme1n1 /mnt/recovered-data
# Data from previous instance now accessible!
```

#### Volume Sizing and Expansion

**Expand EBS volume (online, no downtime)**:

```bash
# Current volume: 100GB, need 500GB

# Step 1: Modify volume size
aws ec2 modify-volume \
  --volume-id vol-123 \
  --size 500

# Monitor modification
aws ec2 describe-volumes-modifications \
  --volume-ids vol-123
# Status: modifying → completed (takes 5-30 min)

# Step 2: Inside instance, expand filesystem
# Volume now 500GB but partition still 100GB

# For ext4
sudo growpart /dev/nvme1n1 1
sudo resize2fs /dev/nvme1n1

# For xfs
sudo growfs /

# Step 3: Verify
df -h /data
# Should show 500GB now
```

**Expand multiple volumes attached to instance**:

```bash
# Instance has 3 data volumes, all need expansion
for vol in vol-1 vol-2 vol-3; do
  aws ec2 modify-volume --volume-id $vol --size 1000
done

# Wait for all to complete
aws ec2 describe-volumes-modifications \
  --filters "Name=volume-id,Values=vol-1,vol-2,vol-3" \
  --query 'VolumesModifications[].State'
```

---

### EBS RAID Configurations

#### RAID 0 (Striping) — Performance

```
Purpose: Combine multiple volumes for speed

Setup:
├─ Volume 1 (100GB) ─┐
├─ Volume 2 (100GB) ─┼─ RAID 0 → 200GB with 2x throughput
└─ Volume 3 (100GB) ─┘

Data distribution:
Block 1 → Volume 1
Block 2 → Volume 2
Block 3 → Volume 3
Block 4 → Volume 1 (cycle)

Performance:
✅ Throughput: 2-3x faster (all volumes in parallel)
✅ IOPS: 2-3x faster
❌ Reliability: If ANY volume fails, all data lost!
❌ Use only if: Data can be regenerated (cache, temp)
```

**Creating RAID 0**:

```bash
# Step 1: Create 3 volumes
for i in {1..3}; do
  aws ec2 create-volume --size 100 --volume-type gp3 \
    --availability-zone us-east-1a
done
# vol-1, vol-2, vol-3

# Step 2: Attach to instance
aws ec2 attach-volume --volume-id vol-1 --instance-id i-123 --device /dev/sdf
aws ec2 attach-volume --volume-id vol-2 --instance-id i-123 --device /dev/sdg
aws ec2 attach-volume --volume-id vol-3 --instance-id i-123 --device /dev/sdh

# Step 3: Inside instance, create RAID 0
sudo mdadm --create /dev/md0 --level=0 --raid-devices=3 \
  /dev/nvme1n1 /dev/nvme2n1 /dev/nvme3n1

# Step 4: Format and mount
sudo mkfs.ext4 /dev/md0
sudo mkdir -p /raid0
sudo mount /dev/md0 /raid0

# Step 5: Check RAID status
sudo mdadm --detail /dev/md0
# State: clean
# Array UUID: 12345...

# Result: 300GB drive with 3x throughput!
# But: If any volume fails, data gone!
```

#### RAID 1 (Mirroring) — Redundancy

```
Purpose: Backup data on separate volume

Setup:
├─ Volume 1 (100GB) ─┐
└─ Volume 2 (100GB) ─┼─ RAID 1 → 100GB (mirrored)

Data replication:
All data written to BOTH volumes simultaneously

Performance:
✅ Reads: 2x faster (can read from either)
⚠️ Writes: Same speed (must write both)
✅ Reliability: Survives 1 volume failure!
❌ Cost: Double storage needed
```

**Creating RAID 1**:

```bash
# Step 1: Create 2 volumes
aws ec2 create-volume --size 100 --volume-type gp3 --availability-zone us-east-1a
aws ec2 create-volume --size 100 --volume-type gp3 --availability-zone us-east-1a
# vol-1, vol-2

# Step 2: Attach both to instance
aws ec2 attach-volume --volume-id vol-1 --instance-id i-123 --device /dev/sdf
aws ec2 attach-volume --volume-id vol-2 --instance-id i-123 --device /dev/sdg

# Step 3: Inside instance, create RAID 1
sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 \
  /dev/nvme1n1 /dev/nvme2n1

# Step 4: Format and mount
sudo mkfs.ext4 /dev/md0
sudo mkdir -p /raid1
sudo mount /dev/md0 /raid1

# Step 5: Check RAID status
sudo mdadm --detail /dev/md0
# State: clean

# Result: 100GB drive with redundancy!
# If /dev/nvme1n1 fails:
# - Data still accessible on /dev/nvme2n1
# - Replace failed volume automatically syncs
```

#### RAID 10 (1+0) — Performance + Redundancy

```
Purpose: Combine both speed and safety

Setup:
├─ Pair 1: Vol-1 ↔ Vol-2 (RAID 1)  ─┐
└─ Pair 2: Vol-3 ↔ Vol-4 (RAID 1)  ─┼─ RAID 0
                                    (stripe pairs)

Performance:
✅ 2x throughput (RAID 0 benefit)
✅ Survives 1 volume failure (RAID 1 benefit)
❌ Need 4 volumes minimum (doubles cost)
```

**Creating RAID 10** (complex):

```bash
# Not commonly used with EBS (complex to manage)
# Better alternatives:
# - EBS snapshots for backup
# - Multi-AZ setup with replication
# - Dedicated replication in application
```

---

### EBS-Optimized Instances — Dedicated Network

**What it is**: Dedicated network bandwidth for EBS separate from instance traffic

```
Non-optimized instance:
- Single network: Instance traffic + EBS traffic = Compete
- EBS performance: Unpredictable

EBS-optimized instance:
- Separate network: Instance traffic (ENI) + EBS traffic (dedicated)
- EBS performance: Consistent, predictable
```

**Enabling EBS optimization**:

```bash
# At launch
aws ec2 run-instances \
  --image-id ami-123 \
  --instance-type m5.large \
  --ebs-optimized

# Or modify running instance (needs stop/start)
aws ec2 modify-instance-attribute \
  --instance-id i-123 \
  --ebs-optimized

# Verify
aws ec2 describe-instances --instance-ids i-123 \
  --query 'Reservations[0].Instances[0].EbsOptimized'
# Output: true
```

**Supported instance types**:

```
✅ Most modern: m5, c5, r5, i3, m6, c6, r6, m7, c7, r7
❌ Older: t2, m4, c4
⚠️ Graviton: t4g, m7g (limited)
```

**Cost impact**:

```
EBS optimization:
- t3.micro: Free
- m5.large: ~$0.04/hour extra
- c5.4xlarge: ~$0.50/hour extra

Worth it if:
✅ Using high-performance volumes (io1, io2)
✅ Large EBS workloads
✅ Consistent performance critical

Not worth it if:
❌ Using gp3 with low IOPS
❌ Non-critical data
```

---

### Volume Attachment Limits

**Max volumes per instance**:

```
Most instances: 40-64 volumes

But practically limited by:
├─ Device naming (/dev/sdf through /dev/sdp, /dev/sdq, ...)
├─ Performance (each adds latency)
└─ OS driver support

Real-world: 4-8 volumes is reasonable per instance
```

**Mapping device names to Linux names**:

```
/dev/sdf  → /dev/nvme1n1
/dev/sdg  → /dev/nvme2n1
/dev/sdh  → /dev/nvme3n1
/dev/sdi  → /dev/nvme4n1
...

Check mapping:
sudo nvme list
sudo lsblk
```

---

### Practical Example: Database Server with Multiple Volumes

```bash
# Setup: Production MySQL database server

# Step 1: Create volumes
aws ec2 create-volume --size 100 --volume-type gp3 \
  --availability-zone us-east-1a --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=mysql-root}]'
# vol-root

aws ec2 create-volume --size 500 --volume-type io1 --iops 10000 \
  --availability-zone us-east-1a --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=mysql-data}]'
# vol-data

aws ec2 create-volume --size 200 --volume-type gp3 \
  --availability-zone us-east-1a --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=mysql-backup}]'
# vol-backup

# Step 2: Launch instance
aws ec2 run-instances --image-id ami-123 --instance-type m5.2xlarge \
  --block-device-mappings 'DeviceName=/dev/xvda,Ebs={VolumeSize=100,VolumeType=gp3,DeleteOnTermination=true}' \
  --ebs-optimized

# Step 3: Attach data and backup volumes
aws ec2 attach-volume --volume-id vol-data --instance-id i-123 --device /dev/sdf
aws ec2 attach-volume --volume-id vol-backup --instance-id i-123 --device /dev/sdg

# Step 4: Inside instance, format and mount
# Data volume (high IOPS)
sudo mkfs.ext4 /dev/nvme1n1
sudo mkdir -p /var/lib/mysql
sudo mount /dev/nvme1n1 /var/lib/mysql

# Backup volume
sudo mkfs.ext4 /dev/nvme2n1
sudo mkdir -p /backups
sudo mount /dev/nvme2n1 /backups

# Step 5: Add to fstab for persistence
sudo tee -a /etc/fstab << EOF
/dev/nvme1n1 /var/lib/mysql ext4 defaults,nofail 0 2
/dev/nvme2n1 /backups ext4 defaults,nofail 0 2
EOF

# Step 6: Enable backups (DLM)
aws dlm create-lifecycle-policy \
  --execution-role-arn arn:aws:iam::ACCOUNT:role/AWSDataLifecycleManagerDefaultRole \
  --description "Daily MySQL backups" \
  --state ENABLED \
  --policy-details '{
    "PolicyType":"EBS_SNAPSHOT_MANAGEMENT",
    "ResourceTypes":["VOLUME"],
    "TargetTags":[{"Key":"Name","Value":"mysql-data"}],
    "Schedules":[{
      "Name":"daily",
      "CreateRule":{"Interval":24,"IntervalUnit":"HOURS","Times":["03:00"]},
      "RetainRule":{"Count":7},
      "TagsToAdd":[{"Key":"Type","Value":"automated"}]
    }]
  }'

# Result: Production MySQL with:
# - 100GB root (gp3, OS + MySQL)
# - 500GB data (io1, 10k IOPS, actual DB files)
# - 200GB backup (gp3, incremental backups)
# - Daily snapshots of data volume (7-day retention)
# - EBS optimized for consistent performance
```

---

### Troubleshooting EBS Issues

**Problem: "InvalidVolume.NotFound"**
```
Reason: Volume doesn't exist or wrong region
Solution:
  aws ec2 describe-volumes --region us-east-1
  Verify volume exists in correct region
```

**Problem: Can't attach volume (status: available but attachment fails)**
```
Reason: Volume and instance in different AZs
Solution:
  Volumes must be in SAME AZ as instance
  aws ec2 describe-instances --instance-ids i-123 \
    --query 'Reservations[0].Instances[0].Placement.AvailabilityZone'
  aws ec2 describe-volumes --volume-ids vol-123 \
    --query 'Volumes[0].AvailabilityZone'
  Create new volume in instance's AZ
```

**Problem: Volume modification stuck on "modifying"**
```
Reason: Another modification in progress or AWS maintenance
Solution:
  Wait (AWS is working on it)
  Check status: aws ec2 describe-volumes-modifications --volume-ids vol-123
  Monitor CloudWatch for stuck modifications
```

**Problem: Can't see newly attached volume inside instance**
```
Reason: NVMe driver not loaded or volume not formatted
Solution:
  lsblk  # Should show it
  sudo nvme list
  If not visible: Detach/reattach, wait 30 sec
  If visible but can't mount: mkfs (will erase data!)
```

**Problem: "Device /dev/sdf already in use"**
```
Reason: Another volume already attached to that device
Solution:
  Use different device: /dev/sdg, /dev/sdh, etc.
  Or detach previous volume first
```

### Instance Lifecycle

```
pending → running ← starting
    ↓        ↓  ↑
   (launching) stopping
              ↓
            stopped ← stopping
              ↓
           terminated (destroyed)
```

### Instance States Explained

| State | What Happens | Charges | Use |
|-------|-------------|---------|-----|
| **pending** | Instance starting up (5-30 sec) | ✅ Yes | Initial launch |
| **running** | Instance active | ✅ Yes | Normal operation |
| **stopping** | Shutting down (1-2 min) | ✅ Yes | In transition |
| **stopped** | Powered down, EBS attached | ❌ No (EBS charged) | Pause work |
| **terminated** | Destroyed, can't recover | ❌ No | Final cleanup |
| **hibernated** | In hibernation mode | ✅ Small charge | See below |

### EC2 Hibernation — Pause and Resume Instances

**What it is**: Save instance memory (RAM) to disk, then pause/resume without boot time

#### Traditional Stop vs Hibernation

**Traditional Stop**:
```
running → stopping → stopped
          (1-2 min)
          
When restarted:
stopped → pending → running
          (2-5 min boot time)
```

**With Hibernation**:
```
running → hibernating → hibernated
          (30 sec save to disk)
          
When resumed:
hibernated → pending → running
             (30 sec restore from disk)
             
✅ All RAM contents restored
✅ Running applications resume instantly
✅ Much faster than cold boot
```

#### How Hibernation Works

```
1. Instance running with:
   - Application state in RAM
   - Open connections
   - Running processes

2. You trigger hibernate:
   → Freezes all processes
   → Writes entire RAM to EBS volume
   → Stops the instance

3. Later, you resume:
   → Restores EBS data to RAM
   → Resumes all processes
   → Applications continue like nothing happened
```

#### Hibernation Requirements

**Hardware requirements**:
```
✅ Supported families: M, C, R, I, T (most modern types)
❌ NOT supported: T1, T2, G (GPU), etc.
✅ Instance size: Minimum m5.large
❌ ARM-based Graviton: NOT supported (t4g, m7g, c7g)
```

**Storage requirements**:
```
✅ EBS root volume required (must be >= RAM size)
❌ Instance store root volume: NOT supported

Example:
- Instance: m5.2xlarge (32 GB RAM)
- EBS volume needed: >= 32 GB
- Typical: 100-200 GB gp3 volume
```

**Operating system requirements**:
```
✅ Amazon Linux 2
✅ Ubuntu 18.04+
✅ Windows Server 2019+
❌ Older OS versions may not support
```

**Network requirements**:
```
✅ Works with Elastic IP
✅ Works with security groups
❌ Cannot use instance store volumes
```

#### Enabling Hibernation

**At launch**:
```bash
aws ec2 run-instances \
  --image-id ami-0c55b159cbfafe1f0 \
  --instance-type m5.large \
  --hibernation-options Configured=true \
  --block-device-mappings 'DeviceName=/dev/xvda,Ebs={VolumeSize=30,VolumeType=gp3}'

# Result: Instance launches with hibernation enabled
```

**Important**: Hibernation must be enabled at launch, can't enable on running instance.

**AWS CLI to hibernate**:
```bash
# Hibernate instance
aws ec2 stop-instances --instance-ids i-123 --hibernate

# Resume from hibernation
aws ec2 start-instances --instance-ids i-123

# Check hibernation status
aws ec2 describe-instances --instance-ids i-123 \
  --query 'Reservations[0].Instances[0].HibernationOptions'
# Output: { Configured: true }
```

#### Hibernation Use Cases

**Perfect for**:
```
✅ Development/testing workstations
   → Save state, stop for day, resume next morning instantly
   
✅ Batch processing with long startup
   → Stop between jobs, keep expensive setup ready
   
✅ Machine learning training (checkpoints)
   → Pause training, save work, resume later
   
✅ Database backups
   → Freeze DB, save snapshot, resume
   
✅ Cost optimization
   → Hibernation state = minimal charges
   → Run expensive work, hibernate between bursts
```

**Not suitable for**:
```
❌ Web servers (always need to be on)
❌ Production real-time systems
❌ Databases with continuous connections
❌ Streaming applications
```

#### Hibernation Pricing

```
Hibernated instance (not running):
- EC2 instance charge: $0 ❌
- EBS volume charge: $0.10/month per GB ✅
- Elastic IP charge: $0.005/hour ⚠️
- Data transfer: $0

Example: m5.2xlarge hibernated with 100GB EBS:
- EBS: ~$10/month
- Elastic IP: ~$36/month (if used)
- Total: ~$46/month vs $700+/month running

Savings: 90%+ when hibernated
```

#### Hibernation vs Stop vs Terminate

| Action | RAM preserved | Boot time | Charges | Use |
|--------|---------------|-----------|---------|-----|
| **Stop** | ❌ Lost | 2-5 min | Minimal | Long pause |
| **Hibernate** | ✅ Saved | 30 sec | Low | Short pause |
| **Reboot** | ❌ Lost | 1-2 min | Continued | Restart only |
| **Terminate** | ❌ Lost | N/A (destroyed) | None | Final cleanup |

---

## ELASTIC NETWORK INTERFACE (ENI) — Virtual Network Card

**What it is**: Virtual network adapter that connects EC2 instance to VPC

Think of it like the network card in a physical server — it connects instance to network.

### ENI Attributes

Each ENI has:
```
├─ Primary private IP address (10.0.1.5)
├─ Secondary private IP addresses (10.0.1.6, 10.0.1.7, ...)
├─ Elastic IP address (198.51.100.5) [optional]
├─ Public IP address (54.123.45.67) [if applicable]
├─ MAC address (02:1a:2b:3c:4d:5e) [unique per ENI]
├─ Security groups (sg-123, sg-456)
├─ Source/Destination Check
└─ Tags (Name, Environment, etc.)
```

### Instance Network Interface Types

#### 1. **Primary ENI** (Must have)
```
- Every instance has at least one
- Cannot detach from running instance
- Deleted when instance terminates
- Gets primary private IP (always)
```

#### 2. **Secondary ENI** (Optional, can have multiple)
```
- Can attach/detach while instance running
- Can move between instances
- Survives instance termination if detached
- Cost: ~$0.10/hour per ENI (additional)
```

### Multiple ENIs — Use Cases

**Why have multiple ENIs?**
```
1. Multiple IP addresses needed
2. Multiple security groups needed
3. License tied to MAC address
4. Failover requirements
```

#### Use Case 1: Web Application with Separate Management Network

```
EC2 Instance
├─ Primary ENI (eth0): 10.0.1.5
│  └─ Security group: web-app-sg (allows 80, 443)
│  └─ Public IP: 54.123.45.67
│  └─ Purpose: Client traffic
│
└─ Secondary ENI (eth1): 10.0.2.10
   └─ Security group: management-sg (allows 22, 3389)
   └─ No public IP
   └─ Purpose: Admin access only
```

**Benefit**: Separate networks for different purposes

#### Use Case 2: Database with Multiple IPs for Failover

```
EC2 Instance (Primary DB)
├─ Primary ENI: 10.0.1.20 (Primary DB IP)
└─ Secondary ENI: 10.0.1.21 (Failover IP)

If instance fails:
1. Detach secondary ENI from primary instance
2. Attach secondary ENI to standby instance
3. Failover IP now points to standby
```

**Benefit**: Quick failover without changing DNS

#### Use Case 3: License Tied to MAC Address

```
Some software licenses tied to MAC address (hardware lock)

Multiple ENIs = Multiple MAC addresses

EC2 Instance
├─ ENI1 with License1
├─ ENI2 with License2
└─ ENI3 with License3

Each license sees different MAC address
```

### Managing ENIs

**Create additional ENI**:
```bash
aws ec2 create-network-interface \
  --subnet-id subnet-123 \
  --description "Secondary interface for DB" \
  --security-group-ids sg-456

# Output: 
# NetworkInterfaceId: eni-0987654321abcdef0
# PrivateIpAddress: 10.0.2.50
# SourceDestinationCheck: true
```

**Attach ENI to instance**:
```bash
aws ec2 attach-network-interface \
  --network-interface-id eni-0987654321abcdef0 \
  --instance-id i-123456 \
  --device-index 1  # 0=primary, 1=secondary, etc.

# Result: ENI now appears as eth1 inside instance
```

**Inside the instance**:
```bash
# View all network interfaces
ip link show
# Output:
# 1: lo: <LOOPBACK>
# 2: eth0: <BROADCAST>  <- Primary ENI
# 3: eth1: <BROADCAST>  <- Secondary ENI

# View IP addresses
ip addr show
# Output:
# 2: eth0: inet 10.0.1.5/24
# 3: eth1: inet 10.0.2.50/24
```

**Detach ENI from running instance**:
```bash
aws ec2 detach-network-interface \
  --attachment-id eni-attach-12345678

# Instance can keep running with remaining ENIs
```

**Assign secondary private IP to ENI**:
```bash
aws ec2 assign-private-ip-addresses \
  --network-interface-id eni-123 \
  --private-ip-addresses 10.0.1.6 10.0.1.7

# Now ENI has multiple IPs:
# Primary: 10.0.1.5
# Secondary: 10.0.1.6
# Secondary: 10.0.1.7
```

**Associate Elastic IP with secondary ENI**:
```bash
aws ec2 associate-address \
  --allocation-id eipalloc-123 \
  --network-interface-id eni-456 \
  --private-ip-address 10.0.2.50

# Now this ENI has public IP 54.200.100.50
```

### Enhanced Networking — ENA (Elastic Network Adapter)

**What it is**: Optimized network driver for high-performance networking

**Without ENA (Traditional)**:
```
Network throughput: 1-10 Gbps
Latency: 100-200 microseconds
CPU overhead: High
```

**With ENA (Enhanced)**:
```
Network throughput: 25-100 Gbps
Latency: 10-50 microseconds
CPU overhead: Low
```

**Supported instance types**:
```
✅ Most modern types: m5, c5, r5, i3, etc.
✅ High-performance: c5n, c6, m6, r6
❌ Older types: m4, c4, t2
❌ Burstable: t3, t4g (have ENA but limited)
```

**Enabling ENA**:
```bash
# At launch
aws ec2 run-instances \
  --image-id ami-123 \
  --instance-type c5.2xlarge \
  --eni-specification '[{
    "DeviceIndex": 0,
    "InterfaceType": "interface",
    "AssociatePublicIpAddress": true
  }]'

# ENA enabled by default on supported types
# No additional configuration needed
```

---

### IP Addressing on EC2

#### Private IP Address
```
Range: 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 (RFC 1918)
Example: 10.0.1.5

Characteristics:
- ✅ Assigned automatically from subnet
- ✅ Cannot be changed after launch
- ✅ Does NOT go to internet
- ✅ Free
- ✅ Always present

Primary use: Instance-to-instance communication within VPC
```

#### Public IP Address
```
Range: 1.0.0.0 - 255.255.255.255 (except private ranges)
Example: 54.123.45.67

Characteristics:
- ✅ Assigned automatically if subnet has "auto-assign public IP"
- ❌ Changes when instance stops/starts
- ✅ Can reach internet
- ❌ Limited availability
- ✅ Free (but NAT gateway charges apply if using NAT)

Primary use: External access, internet-facing services
```

#### Elastic IP Address
```
Range: Same as public IP
Example: 198.51.100.5

Characteristics:
- ✅ You allocate explicitly
- ✅ NEVER changes (elastic = persistent)
- ✅ Can move between instances
- ✅ Survives stop/start
- ✅ Costs $0.005/hour if not associated
- ✅ Can reach internet

Primary use: Static public IP for websites, DNS, failover
```

#### Secondary Private IPs
```
Multiple private IPs on single ENI
Example: 10.0.1.5 (primary), 10.0.1.6, 10.0.1.7 (secondary)

Characteristics:
- ✅ Multiple IPs per ENI
- ✅ All reachable from same interface
- ✅ Good for multiple services/licenses
- ✅ Can have elastic IP per IP

Primary use: Multiple websites, multiple services per instance
```

### IP Address Summary Table

| Type | Persists Stop/Start | Changes Automatically | Cost | Best For |
|------|-------|-----------|------|----------|
| **Private IP** | ✅ Yes | ❌ No | Free | Internal VPC communication |
| **Public IP** | ❌ No | ✅ Yes | Free | Temporary public access |
| **Elastic IP** | ✅ Yes | ❌ No | $0.005/hr | Persistent public access |
| **Secondary Private** | ✅ Yes | ❌ No | Free | Multiple IPs per ENI |

---

### Example: Setting Up Multiple Network Interfaces

```bash
# Scenario: Web server with separate management interface

# Step 1: Create two subnets
aws ec2 create-subnet --vpc-id vpc-123 \
  --cidr-block 10.0.1.0/24 --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=public}]'
# Subnet 1 (public): subnet-111

aws ec2 create-subnet --vpc-id vpc-123 \
  --cidr-block 10.0.2.0/24 --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=private}]'
# Subnet 2 (private): subnet-222

# Step 2: Create security groups
aws ec2 create-security-group --group-name web-sg --description "Web traffic"
# sg-web

aws ec2 create-security-group --group-name mgmt-sg --description "Management"
# sg-mgmt

# Step 3: Add inbound rules
aws ec2 authorize-security-group-ingress --group-id sg-web \
  --protocol tcp --port 80 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id sg-web \
  --protocol tcp --port 443 --cidr 0.0.0.0/0

aws ec2 authorize-security-group-ingress --group-id sg-mgmt \
  --protocol tcp --port 22 --cidr 10.0.0.0/16  # Only from VPC

# Step 4: Create secondary ENI
aws ec2 create-network-interface \
  --subnet-id subnet-222 \
  --groups sg-mgmt \
  --description "Management interface"
# eni-mgmt

# Step 5: Launch instance with primary ENI
aws ec2 run-instances \
  --image-id ami-123 \
  --instance-type t3.micro \
  --network-interfaces '[{
    "DeviceIndex": 0,
    "SubnetId": "subnet-111",
    "Groups": ["sg-web"],
    "AssociatePublicIpAddress": true,
    "Description": "Primary web interface"
  }]'
# Instance: i-123

# Step 6: Attach secondary ENI
aws ec2 attach-network-interface \
  --network-interface-id eni-mgmt \
  --instance-id i-123 \
  --device-index 1

# Result: Instance now has two interfaces:
# eth0: 10.0.1.X (public web traffic) + public IP
# eth1: 10.0.2.Y (private management only)

# Inside instance (SSH via public IP):
# ip addr show
# 2: eth0: inet 10.0.1.10/24 brd 10.0.1.255
# 3: eth1: inet 10.0.2.50/24 brd 10.0.2.255

# Web traffic: eth0 (0.0.0.0/0 allowed)
# SSH/Admin: eth1 (10.0.0.0/16 only)
```

---

### Troubleshooting ENI Issues

**Problem: Can't ping secondary IP address**
```
Reason: Secondary IP may need explicit route
Solution:
  1. Check route tables: ip route show
  2. Check ARP: arp -a
  3. Verify security group allows traffic
  4. Check source/destination check
```

**Problem: Instance lost network connectivity after attaching ENI**
```
Reason: May need to configure inside OS
Solution:
  1. Inside instance: ip link show (verify interface appears)
  2. Configure IP: sudo ip addr add 10.0.2.50/24 dev eth1
  3. Bring up interface: sudo ip link set eth1 up
  4. For persistence, edit /etc/network/interfaces (Linux)
```

**Problem: Can't move ENI between instances**
```
Reason: Source/Destination check blocking or not detached
Solution:
  1. Detach from source: aws ec2 detach-network-interface
  2. Wait for state=available
  3. Attach to target: aws ec2 attach-network-interface
  4. Configure inside target instance
```

**Problem: Elastic IP not working on secondary ENI**
```
Reason: Security group or routing issue
Solution:
  1. Verify security group allows outbound to 0.0.0.0/0
  2. Check routing table in subnet
  3. Verify ENI is properly associated
```

### Launch Template vs Launch Configuration

| Feature | Launch Template | Launch Configuration |
|---------|-----------------|----------------------|
| Multiple versions | ✅ Yes | ❌ No |
| Updates | ✅ Can update | ❌ Cannot update |
| T3/T4g support | ✅ Yes | ❌ No (deprecated) |
| Auto Scaling | ✅ Recommended | ❌ Deprecated |

**Use Launch Templates for everything new**.

### Security Groups — Firewall Rules

**What it does**: Controls inbound/outbound traffic at the instance level

**Key Points**:
- Default: **Allow all outbound**, **Deny all inbound**
- Rules are stateful (if inbound allowed, outbound response allowed)
- Can reference other security groups
- Can be applied/removed without stopping instance

**Example inbound rules**:
```
SSH (22):      From 0.0.0.0/0           (allow from anywhere)
HTTP (80):     From 0.0.0.0/0           (allow from anywhere)
HTTPS (443):   From 0.0.0.0/0           (allow from anywhere)
DB (3306):     From sg-12345            (allow from app SG)
```

### Accessing Instances

#### 1. **SSH (Port 22)** — Traditional Method
```bash
ssh -i my-key.pem ec2-user@18.206.1.200
```
**Requires**:
- Key pair created at launch
- Security group allows TCP 22
- Public IP or bastion host

#### 2. **Session Manager** — No SSH Keys Needed ⭐
```bash
aws ssm start-session --target i-0123456789abcdef0
```
**Requires**:
- Instance has IAM role with `AmazonSSMManagedInstanceCore`
- Security group NOT required (SSM handles internally)
- No key pair needed
- **Better**: CloudTrail logs all commands

**Recommendation**: Use Session Manager for production

### EC2 Instance Metadata

**What it is**: Information about the instance itself (accessible from inside the instance)

```bash
# Get instance ID
curl http://169.254.169.254/latest/meta-data/instance-id

# Get IAM role credentials (automatic!)
curl http://169.254.169.254/latest/meta-data/iam/security-credentials/ROLE-NAME
```

#### IMDSv2 (Metadata Service v2) — Security Enhancement
- **v1**: Vulnerable to SSRF attacks (anyone inside instance can fetch credentials)
- **v2**: Requires token, more secure
- **Recommendation**: Always use IMDSv2

### Auto Scaling Groups (ASGs)

**What it does**: Automatically launch/terminate instances based on demand

#### Key Components
- **Launch Template**: Instance configuration
- **Min/Max/Desired**: Scaling limits
- **Scaling Policy**: When to scale up/down
- **Health Check**: Terminate unhealthy instances

#### Types of Scaling Policies

```
1. Target Tracking: Keep metric (CPU, requests) at target level
   Example: Keep CPU at 70%

2. Step Scaling: Scale based on metric thresholds
   Example: Add 2 instances if CPU > 80%, remove if < 30%

3. Scheduled Scaling: Scale at specific times
   Example: Scale up at 9am, down at 5pm
```

#### Critical Setting: Health Check Type
```bash
# DEFAULT (EC2 Status Check) - Doesn't see load balancer failures!
--health-check-type EC2

# CORRECT for load-balanced apps
--health-check-type ELB
```

**Without `ELB`, unhealthy instances stay running!**

---

## PART 2: NETWORKING

### VPC (Virtual Private Cloud) — Your Isolated Network

**What it is**: Your private network within AWS (like a data center)

### Network Architecture

```
VPC (10.0.0.0/16)
│
├─ Public Subnet (10.0.1.0/24)
│  ├─ NAT Gateway
│  └─ EC2 instance (public IP)
│
├─ Private Subnet (10.0.2.0/24)
│  └─ EC2 instance (no public IP)
│
└─ Internet Gateway
   └─ Routes public traffic to internet
```

### Key Networking Components

#### 1. **Internet Gateway (IGW)**
- Routes traffic between VPC and internet
- Allows instances to reach internet (if public IP assigned)
- Requires route table entry: `0.0.0.0/0 → IGW`

#### 2. **NAT Gateway**
- Allows private instances to reach internet (one-way)
- Private instances can't be reached from internet
- Must be in public subnet
- Costs money per hour + data transfer

#### 3. **Subnets**
- **Public Subnet**: Has route to Internet Gateway (instances can reach internet)
- **Private Subnet**: No internet route (instances isolated unless using NAT)

#### 4. **Route Tables**
Routes traffic based on destination

```
Destination    Target        Example
0.0.0.0/0     → IGW         (all internet traffic to internet gateway)
10.0.0.0/16   → Local       (same VPC, use local routing)
10.1.0.0/16   → Peering     (different VPC, use peering)
```

### Security Groups vs NACLs

| Feature | Security Group | NACL |
|---------|----------------|------|
| Level | Instance | Subnet |
| Stateful | ✅ Yes | ❌ No |
| Allow/Deny | Allow only | Allow & Deny |
| Rules | Simple | Complex (numbered) |
| Use | Instance firewall | Subnet firewall |

**Recommendation**: Use Security Groups for most needs

### Elastic IP Addresses

**What it is**: Static public IP that persists through stop/start

```
Without EIP:
- Stop instance → Lose public IP
- Start instance → Get different public IP

With EIP:
- Stop/start → Keep same IP
- Move to another instance → Still works
```

**Costs**:
- FREE while associated with running instance
- Charged if associated with stopped instance or unassociated

### VPC Peering

**What it is**: Direct connection between two VPCs

```
VPC-A (10.0.0.0/16) ←→ VPC-B (10.1.0.0/16)
        Peering connection
```

**Requires**:
- Route table entries on both sides
- Non-overlapping CIDR blocks

### Placement Groups — Control Instance Location

**What it is**: Logical grouping that determines how EC2 instances are placed on physical hardware

#### Why Placement Groups Matter

**Without Placement Groups**:
- AWS spreads instances across hardware for isolation
- Good for availability but higher latency between instances
- Network latency: 1-2 milliseconds

**With Placement Groups**:
- You control how instances are physically placed
- Can optimize for performance or availability

#### Three Types of Placement Groups

### 1. **Cluster Placement Group** — Performance (Low Latency)

**What it does**: Places instances close together on same hardware

```
Cluster PG
├─ Instance 1 ──┐
├─ Instance 2 ──├─ Same physical hardware
├─ Instance 3 ──│   (1-10 microseconds latency)
└─ Instance 4 ──┘
```

**Characteristics**:
- ⚡ Ultra-low latency (1-10 microseconds!)
- 🚀 High bandwidth (10 Gbps+)
- ❌ All instances in same AZ (no multi-AZ)
- ❌ If one hardware fails, all fail
- ❌ Limited to certain instance types

**Use Cases**:
- HPC (High Performance Computing)
- Machine learning training
- Real-time data processing
- Financial modeling
- Tightly-coupled distributed applications

**Example**:
```bash
# Create cluster placement group
aws ec2 create-placement-group --group-name hpc-cluster \
  --strategy cluster

# Launch instances in cluster
aws ec2 run-instances --image-id ami-123 \
  --instance-type c5.2xlarge \
  --count 4 \
  --placement GroupName=hpc-cluster
```

**Limitations**:
- All instances must be same type
- Can't span multiple AZs
- If capacity exhausted, launch fails
- Can't move running instance into cluster

---

### 2. **Partition Placement Group** — Distributed (Fault Tolerance)

**What it does**: Spreads instances across partitions (racks) on different hardware

```
Partition PG (3 partitions)
│
├─ Partition 1          ├─ Partition 2          ├─ Partition 3
│  ├─ Instance 1        │  ├─ Instance 3        │  ├─ Instance 5
│  └─ Instance 2        │  └─ Instance 4        │  └─ Instance 6
│  (Separate rack)      │  (Separate rack)      │  (Separate rack)
```

**Characteristics**:
- 🔄 Good fault tolerance
- ✅ Span multiple AZs
- ⚡ Better latency than spread (but not cluster)
- 📊 Good for distributed systems
- Can scale to 100s of instances

**Use Cases**:
- Hadoop/big data clusters
- Cassandra/NoSQL clusters
- Kafka messaging clusters
- Distributed analytics
- Any distributed workload needing fault tolerance

**Example**:
```bash
# Create partition placement group (3 partitions)
aws ec2 create-placement-group --group-name bigdata-cluster \
  --strategy partition \
  --partition-count 3

# Launch instances (auto-distributed across partitions)
aws ec2 run-instances --image-id ami-123 \
  --instance-type m5.large \
  --count 9 \
  --placement GroupName=bigdata-cluster
# 3 instances per partition automatically
```

**How partitions work**:
```
9 instances requested across 3 partitions:
→ AWS auto-places 3 instances in partition 1
→ AWS auto-places 3 instances in partition 2
→ AWS auto-places 3 instances in partition 3
```

**Advantages over Cluster**:
- ✅ Can span multiple AZs
- ✅ Handles rack failures gracefully
- ✅ Better scalability
- ✅ Lower cost than cluster

**Limitations**:
- ⚠️ Lower bandwidth than cluster (5 Gbps)
- ⚠️ Higher latency than cluster (100-200 microseconds)
- Partition count is fixed at creation

---

### 3. **Spread Placement Group** — High Availability (Maximum Isolation)

**What it does**: Spreads instances across separate physical hardware (racks)

```
Spread PG (6 instances across 6 separate racks)
│
├─ Instance 1 (Rack 1)
├─ Instance 2 (Rack 2)
├─ Instance 3 (Rack 3)
├─ Instance 4 (Rack 4)
├─ Instance 5 (Rack 5)
└─ Instance 6 (Rack 6)

All on different hardware!
```

**Characteristics**:
- 🛡️ Maximum fault tolerance
- ✅ Span multiple AZs
- ✅ Low correlated failures
- ⚠️ Limited to 7 instances per AZ
- ⚠️ Higher latency (milliseconds)
- ⚠️ Lower throughput

**Use Cases**:
- Critical applications needing 99.99% uptime
- Database clusters (replication)
- Load balancing across AZs
- Small databases on separate hardware
- Email servers, DNS servers

**Example**:
```bash
# Create spread placement group
aws ec2 create-placement-group --group-name spread-critical \
  --strategy spread

# Launch instances (each on different rack)
aws ec2 run-instances --image-id ami-123 \
  --instance-type m5.large \
  --count 3 \
  --placement GroupName=spread-critical
# Instance 1 → Rack A
# Instance 2 → Rack B
# Instance 3 → Rack C
```

**Limitations**:
- Max 7 instances per AZ
- So multi-AZ max is 14 instances (7 per AZ)
- Can't launch more than 7 in single AZ
- Higher latency, lower throughput

---

## Placement Group Comparison

| Feature | Cluster | Partition | Spread |
|---------|---------|-----------|--------|
| **Purpose** | Performance | Fault tolerance | High availability |
| **Latency** | 1-10 μs | 100-200 μs | 1-2 ms |
| **Bandwidth** | 10 Gbps+ | 5 Gbps | 1 Gbps |
| **Multi-AZ** | ❌ No | ✅ Yes | ✅ Yes |
| **Max instances** | 100s | 100s | 7 per AZ (14 total) |
| **Failure impact** | High (all fail) | Medium (1 partition) | Low (1 instance) |
| **Use case** | HPC, ML | Hadoop, Kafka | Databases, email |
| **Cost** | $$ | $ | $ |

---

## When to Use Each Placement Group

### Use **Cluster** if:
- ✅ Need ultra-low latency (microseconds)
- ✅ Need maximum bandwidth
- ✅ Can tolerate single AZ risk
- ✅ Examples: HPC, ML training, financial modeling

### Use **Partition** if:
- ✅ Need distributed system fault tolerance
- ✅ Can tolerate some latency (100+ μs)
- ✅ Need to scale to 100s of instances
- ✅ Examples: Hadoop, Cassandra, Kafka

### Use **Spread** if:
- ✅ Need maximum isolation per instance
- ✅ Can tolerate higher latency (ms)
- ✅ Only need handful of instances
- ✅ Examples: Critical databases, DNS servers

### Use **No Placement Group** (Default) if:
- ✅ Building standard web applications
- ✅ Don't have specific latency/isolation needs
- ✅ Most common scenario

---

## Practical Examples

### Example 1: HPC Cluster (Cluster PG)

```bash
# Step 1: Create cluster placement group
aws ec2 create-placement-group --group-name scientific-hpc \
  --strategy cluster

# Step 2: Launch compute instances
aws ec2 run-instances \
  --image-id ami-0c55b159cbfafe1f0 \
  --instance-type c5.18xlarge \
  --count 8 \
  --placement GroupName=scientific-hpc \
  --iam-instance-profile Name=HPC-Role

# Step 3: Verify all in same AZ
aws ec2 describe-instances \
  --filters "Name=placement-group-name,Values=scientific-hpc" \
  --query 'Reservations[].Instances[].[InstanceId,Placement.AvailabilityZone]'
# Result: All in same AZ (e.g., us-east-1a)

# Performance: 1-10 microseconds between instances
# Latency test:
# Instance A pings Instance B: < 0.01 ms response time
```

### Example 2: Kafka Cluster (Partition PG)

```bash
# Step 1: Create partition group (4 partitions)
aws ec2 create-placement-group --group-name kafka-cluster \
  --strategy partition \
  --partition-count 4

# Step 2: Launch 12 Kafka broker instances
# AWS auto-distributes: 3 per partition
aws ec2 run-instances \
  --image-id ami-kafka-optimized \
  --instance-type m5.2xlarge \
  --count 12 \
  --placement GroupName=kafka-cluster \
  --iam-instance-profile Name=Kafka-Role

# Step 3: Check partition distribution
aws ec2 describe-instances \
  --filters "Name=placement-group-name,Values=kafka-cluster" \
  --query 'Reservations[].Instances[].[InstanceId,Placement.PartitionNumber]'
# Result:
# i-001 → Partition 0
# i-002 → Partition 0
# i-003 → Partition 0
# i-004 → Partition 1
# ... etc, 3 per partition

# Fault tolerance: If partition 1 fails, partitions 0,2,3 still running
```

### Example 3: Database Cluster (Spread PG)

```bash
# Step 1: Create spread placement group
aws ec2 create-placement-group --group-name db-spread \
  --strategy spread

# Step 2: Launch 3 database instances (separate racks)
aws ec2 run-instances \
  --image-id ami-database-optimized \
  --instance-type r5.2xlarge \
  --count 3 \
  --placement GroupName=db-spread \
  --availability-zone us-east-1a

# Result: Each instance on separate physical hardware (rack)
# If rack 1 fails → Instance 1 lost, others continue
# If rack 2 fails → Instance 2 lost, others continue
# If rack 3 fails → Instance 3 lost, others continue

# Multi-AZ version:
for az in us-east-1a us-east-1b; do
  aws ec2 run-instances \
    --image-id ami-database-optimized \
    --instance-type r5.2xlarge \
    --count 3 \
    --placement GroupName=db-spread,AvailabilityZone=$az
done
# Result: 3 instances in each AZ, 6 total
# Max 7 per AZ, so max 14 total
```

---

## Placement Group Constraints & Gotchas

### Important Limitations

```
1. Can't move running instance into/out of placement group
   → Must terminate and relaunch

2. Cluster PG: All same instance type required
   → Mix of m5.large + m5.xlarge = ERROR

3. Spread PG: Max 7 per AZ (14 multi-AZ)
   → 8th instance in same AZ fails

4. Can't create placement group with reserved capacity
   → Must be on-demand or spot

5. Some instance types don't support all placement groups
   → Check AWS documentation
```

### Error Handling

```bash
# Error: "InsufficientCapacity" launching cluster
# Reason: AWS doesn't have capacity of that type together
# Solutions:
#   1. Try different instance type
#   2. Try different AZ
#   3. Retry (capacity changes frequently)
#   4. Don't retry with older instance types (deprecated)

# Error: "Partition placement group exceeds capacity"
# Reason: Too many instances for partition count
# Solution: Increase partition count or use fewer instances

# Error: "Cannot modify placement group of running instance"
# Reason: Placement group is immutable for running instance
# Solution: 
#   1. Stop instance
#   2. Terminate and relaunch
```

---

## Monitoring Placement Groups

```bash
# List all placement groups
aws ec2 describe-placement-groups

# List instances in placement group
aws ec2 describe-instances \
  --filters "Name=placement-group-name,Values=my-group"

# Get details on specific group
aws ec2 describe-placement-groups \
  --group-names scientific-hpc \
  --query 'PlacementGroups[0]'

# Output shows:
# - GroupName
# - Strategy (cluster/partition/spread)
# - State (available/deleted/etc)
# - PartitionCount (if partition type)
```

---

## Cost Implications

| Placement Group | Additional Cost |
|-----------------|-----------------|
| Cluster PG | None (AWS-provided) |
| Partition PG | None (AWS-provided) |
| Spread PG | None (AWS-provided) |

**Cost = Instance costs only, no placement group fees**

However:
- Cluster PG tends to have less rack failures → slightly more stable
- Spread PG uses premium hardware → slightly higher instance cost
- Most organizations don't notice difference

---

## Summary: When to Actually Use Them

### **Cluster Placement Group**
🎯 **Real-world**: Scientific computing, machine learning training
```
Example: Training large ML model across 16 GPUs
Latency requirement: Sub-millisecond
Perfect for: p3.16xlarge instances (8 GPUs each)
```

### **Partition Placement Group**
🎯 **Real-world**: Hadoop clusters, message queues, databases
```
Example: Kafka cluster with 20 brokers
Fault tolerance: "Lose 1 partition, system still works"
Perfect for: m5.large (10 per partition)
```

### **Spread Placement Group**
🎯 **Real-world**: Critical single-purpose servers
```
Example: Database replicas, DNS servers, email servers
Fault tolerance: "Lose 1 server, 6 others continue"
Limited to: 7 instances (small scale)
```

### **No Placement Group** (Most Common)
🎯 **Real-world**: Web applications, APIs, standard deployments
```
Example: Auto Scaling Group of web servers
Why: Default AWS spreading is fine
Performance: Adequate for 99% of workloads
```

---

## PART 3: AMI (AMAZON MACHINE IMAGE) — Instance Templates

### What is an AMI?

**AMI** = Pre-configured template that contains:
```
├─ Operating system (Amazon Linux, Ubuntu, Windows, RHEL)
├─ Pre-installed software (Apache, Node.js, databases, etc.)
├─ Configuration (network settings, SSH keys)
├─ Permissions (who can use this AMI)
└─ Metadata (region, architecture, virtualization type)
```

Think of it as a **snapshot/template of a configured instance** that you can launch multiple times.

### Why Use AMI?

```
Without AMI:
- Launch instance → Install software → Configure → Ready (30 min)
- Launch another → Repeat → Another 30 min
- Inconsistent setups

With AMI:
- Create custom AMI once → Configure once
- Launch new instances in < 1 minute
- Every instance identical (consistent)
- Faster scaling, disaster recovery
```

### Types of AMI

#### 1. **AWS Managed AMIs** — Pre-built by AWS

```
Free/included:
├─ Amazon Linux 2 (AL2)
│  └─ Lightweight, optimized for AWS
├─ Ubuntu Server LTS (Free tier eligible)
│  └─ Popular, large community
├─ RHEL (Red Hat Enterprise Linux)
│  └─ Enterprise support
├─ Windows Server
│  └─ Full Windows OS
└─ macOS
   └─ For Apple development

Paid:
└─ SUSE, CentOS, Debian, etc.
```

**How to find**:
```bash
# List Amazon Linux 2 AMIs
aws ec2 describe-images \
  --owners amazon \
  --filters "Name=name,Values=amzn2-ami-hvm-*" \
  --query 'Images[0].[ImageId,Name]'
# Output: ami-0c55b159cbfafe1f0 | amzn2-ami-hvm-2.0.20241215.0-x86_64-gp3
```

#### 2. **Community AMIs** — User-created, free

```
Created by:
- Third-party vendors (Canonical, Red Hat)
- Community members
- Open source projects

Examples:
├─ bitnami-wordpress-XXX (WordPress pre-installed)
├─ docker-ee-XXX (Docker pre-installed)
└─ jupyter-XXX (Jupyter notebooks ready)

⚠️ Risk: May contain malware, not maintained
✅ Benefit: Pre-configured software
```

#### 3. **Marketplace AMIs** — Commercial, paid

```
Offered by:
- Software vendors
- SaaS companies
- Enterprise software companies

Examples:
├─ Salesforce CRM
├─ MongoDB Enterprise
├─ Fortinet FortiGate (firewall)
└─ Canonical Ubuntu Pro

Cost: Hourly fee on top of instance cost
```

#### 4. **Custom AMI** — Your own, created from instance

```
Process:
1. Launch instance
2. Install software
3. Configure settings
4. Create image (AMI)
5. Launch new instances from AMI

Perfect for:
✅ Your organization's standard configuration
✅ Disaster recovery (backup instances)
✅ Auto Scaling (consistent fleet)
✅ Multi-region deployment
```

### Creating a Custom AMI

**Step-by-step**:

```bash
# Step 1: Launch and configure instance
aws ec2 run-instances --image-id ami-123 --instance-type t3.micro
# Instance: i-abc123

# Step 2: SSH to instance and install software
ssh -i key.pem ec2-user@54.123.45.67
sudo yum update -y
sudo yum install httpd -y
sudo systemctl start httpd

# Step 3: Create custom AMI from instance
aws ec2 create-image \
  --instance-id i-abc123 \
  --name my-web-server \
  --description "Apache web server configured"

# Output: ImageId: ami-custom123

# Step 4: Wait for AMI creation
aws ec2 describe-images --image-ids ami-custom123 \
  --query 'Images[0].State'
# Output: available (wait for this)

# Step 5: Launch new instances from custom AMI
aws ec2 run-instances \
  --image-id ami-custom123 \
  --instance-type t3.micro \
  --count 3

# Result: 3 instances, all with Apache pre-installed!
```

### AMI Versioning

**Best practice**: Create new AMI each time you update software

```
AMI versioning strategy:
├─ v1.0 (Initial: Apache 2.4, PHP 7.4)
├─ v1.1 (Update: Apache 2.4, PHP 8.0)
├─ v2.0 (Major: Apache 2.4, PHP 8.1, MongoDB)
└─ v2.1 (Security patches applied)

For each version:
- Different AMI ID (ami-v1-abc, ami-v2-def)
- Keep old versions for rollback
- Delete after deprecation period
```

### AMI Lifecycle Management

```bash
# List all your custom AMIs
aws ec2 describe-images --owners self \
  --query 'Images[].[ImageId,Name,CreationDate]' \
  --output table

# Deregister (delete) old AMI
aws ec2 deregister-image --image-id ami-old123

# Delete associated snapshot
aws ec2 delete-snapshot --snapshot-id snap-old123

# Copy AMI to another region
aws ec2 copy-image \
  --source-image-id ami-abc123 \
  --source-region us-east-1 \
  --destination-region us-west-2 \
  --name "my-web-server-us-west"
```

### AMI Permissions & Sharing

**Launch permission control**:

```bash
# Make AMI public (anyone can launch)
aws ec2 modify-image-attribute \
  --image-id ami-custom123 \
  --launch-permission '{Add=[{Group=all}]}'

# Share with specific AWS account
aws ec2 modify-image-attribute \
  --image-id ami-custom123 \
  --launch-permission '{Add=[{UserId=123456789012}]}'

# Restrict to private (only you)
aws ec2 modify-image-attribute \
  --image-id ami-custom123 \
  --launch-permission '{Remove=[{Group=all}]}'

# View current permissions
aws ec2 describe-image-attribute \
  --image-id ami-custom123 \
  --attribute launchPermission
```

### AMI Backup & Disaster Recovery

**Use case: Automated daily backup AMI**

```bash
# Day 1: Create initial backup
aws ec2 create-image \
  --instance-id i-production \
  --name "production-backup-2024-01-15" \
  --no-reboot

# Day 2: Create new backup (keep previous)
aws ec2 create-image \
  --instance-id i-production \
  --name "production-backup-2024-01-16" \
  --no-reboot

# Day 30: If something breaks, restore from backup
aws ec2 run-instances \
  --image-id ami-backup-2024-01-10 \
  --instance-type t3.large
# New instance from 6 days ago backup!
```

### AMI Size & Cost

```
AMI Storage:
- Stored in S3 (behind scenes)
- Cost: ~$0.10/GB/month for unshared AMIs

Example: 20GB AMI
- Cost: ~$2/month storage
- Instance launch: < 1 minute (AMI cached)

Optimization:
- Delete old AMI versions
- Delete unused snapshots
- Monitor AMI storage: aws ec2 describe-images --owners self
```

---

## PART 4: STORAGE — EBS Deep Dive

### Storage Options Comparison

| Type | Speed | Persistence | Cost | Use Case |
|------|-------|-------------|------|----------|
| **Instance Store** | ⚡⚡⚡ Very fast | ❌ Temporary | $ | Cache, temp data |
| **EBS** | ⚡⚡ Fast | ✅ Persistent | $$ | Databases, volumes |
| **EFS** | ⚡ Moderate | ✅ Persistent | $$$ | Shared files |
| **S3** | ⚡ Network | ✅ Persistent | $ | Objects, archives |

### 1. EBS (Elastic Block Store) — Virtual Hard Drive

**What it is**: Block storage volume (like a hard drive) attached to EC2

#### EBS Volume Types — Quick Comparison

| Type | IOPS | Throughput | Price | Use Case |
|------|------|-----------|-------|----------|
| **gp3** | 3k-16k | 125-1k MB/s | $0.10/GB | ⭐ Default, web apps |
| **gp2** | 100-16k | 160 MB/s | $0.10/GB | ❌ Older, avoid |
| **io1** | 64-64k | 256-4k MB/s | $0.125/GB + IOPS | Databases (SQL) |
| **io2** | 64-100k | 256-4k MB/s | Expensive | Enterprise DB |
| **st1** | 250-500 | 40-500 MB/s | $0.045/GB | Big data (Hadoop) |
| **sc1** | 250 | 12-250 MB/s | $0.015/GB | Archives (cheapest) |

#### EBS Volume Type Selection Guide

**Use gp3** (default, recommended):
- Web servers, APIs, small databases
- Cost: ~$10/month for 100GB base
- Flexible IOPS: 3,000-16,000 (add $0.005 per extra IOPS)

**Use io1/io2** (databases only):
- SQL Server, PostgreSQL, Oracle on EC2
- **Much more expensive** ($0.065+ per IOPS)
- Only if io-intensive database

**Use st1** (big data):
- Hadoop, data warehouses, analytics
- Throughput-optimized (not IOPS)
- Good for sequential data access

**Use sc1** (archives):
- Backups, archives, infrequent access
- Cheapest option ($0.015/GB)
- Rarely accessed data

#### EBS Operations

**Attach/Detach**:
```bash
# Attach to instance
aws ec2 attach-volume --volume-id vol-123 --instance-id i-456 --device /dev/sdf

# Detach (can be done while running)
aws ec2 detach-volume --volume-id vol-123
```

**Modify Volume (No Downtime)** - gp3 only:
```bash
# Increase IOPS
aws ec2 modify-volume-attribute --volume-id vol-123 --iops 8000

# Increase throughput
aws ec2 modify-volume-attribute --volume-id vol-123 --throughput 500

# Monitor modification
aws ec2 describe-volumes-modifications --volume-ids vol-123
```

**Snapshot** (backup):
```bash
# Create snapshot
aws ec2 create-snapshot --volume-id vol-123 \
  --description "Database backup 2024-01-15"
# SnapshotId: snap-abc123

# Wait for completion
aws ec2 describe-snapshots --snapshot-ids snap-abc123 \
  --query 'Snapshots[0].State'
# Output: completed

# Restore from snapshot
aws ec2 create-volume --snapshot-id snap-abc123 \
  --availability-zone us-east-1a --volume-type gp3

# Delete old snapshot (save cost)
aws ec2 delete-snapshot --snapshot-id snap-old123
```

**Encryption**:
```bash
# Create encrypted volume
aws ec2 create-volume --size 100 --encrypted --volume-type gp3

# Enable default encryption (new region)
aws ec2 enable-ebs-encryption-by-default

# Copy unencrypted → encrypted
aws ec2 create-snapshot --volume-id vol-123
aws ec2 create-volume --snapshot-id snap-123 --encrypted

Note: Can't change encryption after creation (must copy)
```

#### Performance Tuning

**Monitor IOPS usage**:
```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/EBS \
  --metric-name VolumeReadOps \
  --dimensions Name=VolumeId,Value=vol-123 \
  --start-time 2024-01-01T00:00:00Z \
  --end-time 2024-01-02T00:00:00Z \
  --period 3600 \
  --statistics Average
```

**Inside instance, check disk performance**:
```bash
# Linux: Check I/O performance
iostat -x 1
# Look for %util (> 90% = bottleneck)

# Test write speed
dd if=/dev/zero of=/tmp/test bs=1M count=1000
```

#### EBS Multi-Attach (io1/io2 only)

**What it is**: Single volume attached to multiple instances simultaneously

```
Instance 1 ─┐
Instance 2 ─┼─ Shared io2 volume
Instance 3 ─┘

All 3 instances read/write same volume
```

**Use cases** (very limited):
- ❌ NOT recommended for typical workloads
- ✅ High-availability cluster databases (rare)
- Better alternatives: EFS, S3, separate volumes

#### EBS Cost Optimization

**Cost breakdown example** (gp3 100GB):
```
Base storage:      100GB × $0.10/GB        = $10/month
IOPS (5k-3k free): 2,000 × $0.005         = $10/month
Throughput (500):  500-125 × $0.04        = $15/month
Monthly total:                             ~$35/month
```

**Save money**:
```
1. Use gp3 instead of gp2 (20% cheaper)
2. Right-size volumes (don't over-provision)
3. Delete unused snapshots (~$0.10/GB/month)
4. Use st1 for throughput workloads (60% cheaper)
5. Use sc1 for archives (85% cheaper than gp3)
```

**Find unused volumes**:
```bash
# List unattached volumes
aws ec2 describe-volumes \
  --filters "Name=status,Values=available" \
  --query 'Volumes[].[VolumeId,Size,CreateTime]'

# Delete (saves ~$10/month per 100GB)
aws ec2 delete-volume --volume-id vol-unused123
```

### 2. EFS (Elastic File System) — Shared Network Storage

**What it is**: NFS (network file system) shared by multiple EC2 instances

**Key Features**:
- ✅ Multiple instances can mount same filesystem
- ✅ Automatic scaling (grows as you add files)
- ✅ Highly available across AZs
- ✅ Pay for what you use

**Use Cases**:
- Shared application files
- CI/CD artifact storage
- Content management systems

**Performance Modes**:
- **General Purpose** (default): Most workloads
- **Max IO**: High levels of aggregate throughput

### 3. S3 (Simple Storage Service) — Object Storage

**What it is**: Store unlimited objects (files) with web access

#### S3 Storage Classes

| Class | Availability | Access Speed | Cost | Use Case |
|-------|--------------|--------------|------|----------|
| **Standard** | 99.99% | Immediate | $$$ | Frequently accessed |
| **Standard-IA** | 99.9% | Immediate | $$ | Infrequent access |
| **Glacier** | 99.99% | Hours | $ | Long-term backup |
| **Deep Archive** | 99.99% | 12+ hours | $ | Compliance archives |

#### S3 Versioning & Lifecycle

**Versioning**:
```bash
# Enable versioning
aws s3api put-bucket-versioning --bucket my-bucket --versioning-configuration Status=Enabled

# Retrieve old version
aws s3api get-object --bucket my-bucket --key file.txt --version-id VERSION-ID file.txt
```

**Lifecycle Policy** (automatic transitions):
```
Day 0:   Upload to S3 Standard
Day 30:  Auto-move to Standard-IA
Day 90:  Auto-move to Glacier
Day 365: Auto-move to Deep Archive
```

#### S3 Encryption

```
SSE-S3:  AWS-managed keys (default, free)
SSE-KMS: Customer-managed KMS keys (paid, recommended for sensitive)
```

#### Public Access Control

```
Block Public Access = OFF  → Bucket can be public
Block Public Access = ON   → Bucket always private
```

**Recommendation**: Leave Block Public Access ON by default

---

## PART 4: PRACTICAL EXAMPLES

### Example 1: Launch a Web Server

```bash
# 1. Create security group
aws ec2 create-security-group --group-name web-sg --description "Web server"

# 2. Allow HTTP and HTTPS
aws ec2 authorize-security-group-ingress --group-id sg-123 \
  --protocol tcp --port 80 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id sg-123 \
  --protocol tcp --port 443 --cidr 0.0.0.0/0

# 3. Launch instance
aws ec2 run-instances --image-id ami-0c55b159cbfafe1f0 \
  --instance-type t3.micro \
  --security-group-ids sg-123 \
  --key-name my-key

# 4. Get public IP
aws ec2 describe-instances --instance-ids i-123 --query 'Reservations[0].Instances[0].PublicIpAddress'

# 5. SSH to instance
ssh -i my-key.pem ec2-user@<PUBLIC-IP>
```

### Example 2: Auto Scaling Web Fleet

```bash
# 1. Create launch template
aws ec2 create-launch-template --launch-template-name web-template \
  --launch-template-data '{
    "ImageId": "ami-0c55b159cbfafe1f0",
    "InstanceType": "t3.micro",
    "SecurityGroupIds": ["sg-123"]
  }'

# 2. Create ASG
aws autoscaling create-auto-scaling-group --auto-scaling-group-name web-asg \
  --launch-template LaunchTemplateName=web-template,Version=\$Latest \
  --min-size 2 --max-size 10 --desired-capacity 3 \
  --availability-zones us-east-1a us-east-1b

# 3. Add scaling policy (target CPU 70%)
aws autoscaling put-scaling-policy --auto-scaling-group-name web-asg \
  --policy-name cpu-policy \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{
    "PredefinedMetricSpecification": {"PredefinedMetricType": "ASGAverageCPUUtilization"},
    "TargetValue": 70.0
  }'
```

### Example 3: Attach EBS to Instance

```bash
# 1. Create EBS volume in same AZ as instance
aws ec2 create-volume --size 100 --volume-type gp3 --availability-zone us-east-1a

# 2. Attach to instance
aws ec2 attach-volume --volume-id vol-123 --instance-id i-456 --device /dev/sdf

# 3. Inside instance, format and mount
# (SSH to instance first)
sudo mkfs -t ext4 /dev/nvme1n1
sudo mount /dev/nvme1n1 /mnt/data
```

---

## EC2 PERFORMANCE TUNING THEORY (SAP)

### Instance Family Selection

```
Instance family naming: [Family][Generation].[Size]
Example: m5.xlarge → General purpose, 5th gen, Extra Large

Family selection guide:

General Purpose (M, T):
├─ M-series (m5, m6i, m7g): Balanced CPU/memory/network
│  ├─ Use for: Web servers, app servers, small databases
│  ├─ m7g (Graviton3): 25% better price/performance vs m6i
│  └─ Exam default: When nothing specific is needed
├─ T-series (t3, t4g): Burstable (CPU credits)
│  ├─ Baseline: 20-40% CPU (varies by size)
│  ├─ Burst: Up to 100% using CPU credits
│  ├─ Unlimited mode: Burst beyond credits (pay extra)
│  └─ Use for: Dev/test, low-traffic web, small workloads
│  EXAM TRAP: T-instances throttle if credits exhausted
│  ├─ Symptom: Application suddenly slow
│  ├─ Cause: CPU credits depleted (sustained high CPU)
│  └─ Fix: Switch to M-series (consistent performance)

Compute Optimized (C):
├─ c5, c6i, c7g: Highest CPU-to-memory ratio
├─ Use for: Batch processing, ML inference, gaming, HPC
├─ c7g (Graviton3): Best compute price/performance
└─ Exam signal: "Compute-intensive", "batch processing"

Memory Optimized (R, X, z):
├─ R-series (r5, r6i, r7g): 8GB per vCPU (high memory)
│  └─ Use for: In-memory caches, real-time analytics
├─ X-series (x1, x2gd): 16-32GB per vCPU (extra memory)
│  └─ Use for: SAP HANA, large in-memory databases
├─ z-series (z1d): High clock speed + memory
│  └─ Use for: Licensing tied to core count
└─ Exam signal: "In-memory", "large database", "SAP"

Storage Optimized (I, D, H):
├─ I-series (i3, i4i): NVMe SSD, highest IOPS
│  └─ Use for: NoSQL databases, data warehousing
├─ D-series (d3): Dense HDD storage
│  └─ Use for: Hadoop, distributed file systems
├─ H-series (h1): High throughput HDD
│  └─ Use for: MapReduce, HDFS
└─ Exam signal: "High IOPS", "local storage", "data warehouse"

Accelerated (P, G, Inf, Trn):
├─ P-series (p4d, p5): NVIDIA GPU for ML training
├─ G-series (g5): GPU for graphics/inference
├─ Inf (inf2): AWS Inferentia for ML inference
├─ Trn (trn1): AWS Trainium for ML training
└─ Exam signal: "Machine learning", "GPU", "training"

Graviton (ARM) advantage:
├─ 20-40% better price/performance vs x86
├─ Available: m7g, c7g, r7g, t4g
├─ Supported: Linux, most languages, containers
├─ NOT supported: Windows, some legacy x86 binaries
└─ Exam recommendation: Default to Graviton unless x86 required
```

### Right-Sizing Decisions

```
Right-sizing = Matching instance to actual workload needs

Step 1: Monitor current usage (2+ weeks)
├─ CloudWatch metrics: CPU, memory, network, disk
├─ Compute Optimizer: AWS ML-based recommendations
├─ Cost Explorer: Right-sizing recommendations
└─ Minimum data: 14 days of metrics

Step 2: Analyze patterns
├─ CPU always <20%: Over-provisioned → downsize
├─ CPU spikes to 100%: Under-provisioned OR burstable workload
├─ Memory always <30%: Over-provisioned → smaller or M-family
├─ Network consistently high: Need network-optimized instance
└─ Disk IOPS maxed: Need storage-optimized or better EBS

Step 3: Choose purchase option
├─ Steady baseline: Reserved Instances or Savings Plans (save 30-72%)
├─ Variable load: On-Demand + Auto Scaling
├─ Fault-tolerant batch: Spot Instances (save 60-90%)
├─ Short-term project: On-Demand (no commitment)

Compute Optimizer recommendations:
├─ Over-provisioned: Instance too big for workload
├─ Under-provisioned: Instance too small
├─ Optimized: Good fit
├─ Provides: Recommended instance type with projected savings
└─ Cost: Free for basic, $0.0003254 per resource/hour for enhanced

Exam scenario: "EC2 instances averaging 10% CPU utilization"
├─ Answer: Right-size down (smaller instance) + Reserved Instance
├─ NOT: Just buy Reserved (still over-provisioned)
├─ Savings: 50% from right-sizing + 30% from Reserved = 65% total

EBS performance tuning:
├─ gp3: 3000 IOPS baseline, up to 16,000 (configurable)
├─ io2: Up to 64,000 IOPS (for databases)
├─ Throughput: gp3 up to 1,000 MB/s
├─ Exam trap: gp2 IOPS tied to volume size (3 IOPS per GB)
│  gp3 IOPS independent of size (better value)
├─ Instance store: Highest IOPS (ephemeral, lost on stop)
└─ Optimization: Use gp3 and configure IOPS independently
```

---

## 🛡️ SECURITY BEST PRACTICES

### EC2 Security Checklist

- [ ] Enable IMDSv2 (not v1)
- [ ] Use IAM instance roles (not hardcoded credentials)
- [ ] Use Session Manager (not SSH with keys)
- [ ] Enable EBS encryption
- [ ] Use security groups (not overly permissive)
- [ ] Enable CloudTrail logging
- [ ] Use Systems Manager Patch Manager
- [ ] Keep instances updated

### Networking Security Checklist

- [ ] Use private subnets for databases
- [ ] Use public subnets only for load balancers/NAT
- [ ] Enable VPC Flow Logs
- [ ] Use NACLs for subnet-level restrictions
- [ ] Disable unnecessary security group rules
- [ ] Avoid internet routes in private subnets

### Storage Security Checklist

- [ ] Enable EBS encryption
- [ ] Enable S3 versioning
- [ ] Enable S3 Block Public Access
- [ ] Use S3 encryption (SSE-KMS recommended)
- [ ] Enable MFA delete on S3 (compliance)
- [ ] Set S3 bucket policies restrictively

---

## ⚠️ COMMON MISTAKES

### EC2 Mistakes

1. **Using root volume for data** → Add separate EBS volume
2. **Instance store for persistent data** → Use EBS instead
3. **Forgetting security group rules** → Allow needed ports
4. **SSH key lost** → Can't recover (use Systems Manager instead)
5. **ASG with EC2 health check on load-balanced fleet** → Use ELB health check

### Networking Mistakes

1. **Overlapping CIDR blocks** → Plan subnets carefully
2. **Private subnet with internet route** → Defeats purpose
3. **Security group rules too permissive** → 0.0.0.0/0 for everything
4. **No NAT for private instances** → Can't reach internet
5. **EIP unassociated** → Incurs charges unnecessarily

### Storage Mistakes

1. **No EBS snapshots** → Data loss if volume fails
2. **S3 Block Public Access OFF** → Accidental public exposure
3. **No versioning on important S3 buckets** → Can't recover deleted files
4. **Instance store assumed persistent** → Data lost on stop
5. **No encryption** → Compliance violations

---

## 📊 COST OPTIMIZATION TIPS

| Item | Savings |
|------|---------|
| Use t3/t4g instead of m5 | 30-50% |
| Use Spot instances (fault-tolerant) | 70% |
| Right-size instances | 20-30% |
| Use graviton (t4g, m7g, c7g) | 20% |
| Reserve 1-year capacity | 30% |
| Delete unused EBS snapshots | Variable |
| Move old S3 to Glacier | 80% |

---

## 📚 QUICK REFERENCE

```bash
# EC2 Commands
aws ec2 run-instances              # Launch instance
aws ec2 describe-instances         # List instances
aws ec2 reboot-instances          # Restart instance
aws ec2 stop-instances            # Stop instance
aws ec2 start-instances           # Start instance
aws ec2 terminate-instances       # Delete instance

# Security Groups
aws ec2 create-security-group     # Create SG
aws ec2 authorize-security-group-ingress  # Add rule
aws ec2 revoke-security-group-ingress     # Remove rule

# EBS
aws ec2 create-volume             # Create volume
aws ec2 attach-volume             # Attach to instance
aws ec2 create-snapshot           # Backup volume
aws ec2 create-volume --snapshot-id  # Restore

# S3
aws s3 cp file.txt s3://bucket/   # Upload
aws s3 cp s3://bucket/file.txt .  # Download
aws s3 rm s3://bucket/file.txt    # Delete
aws s3 sync s3://bucket/ ./data   # Sync
```

---

## 🎯 Learning Path

1. **Understand VPC basics** → Subnets, route tables, security groups
2. **Launch your first EC2** → Use t3.micro, public subnet
3. **Add security** → IAM role, security group rules
4. **Add storage** → Attach EBS volume, set up snapshots
5. **Scale it** → Auto Scaling Group, health checks
6. **Monitor it** → CloudWatch, CloudTrail
7. **Cost optimize** → Right-size, use Spot, Graviton

---

**Need help with specific scenarios? Ask about**:
- High availability setup
- Database deployment on EC2
- Multi-region architecture
- Disaster recovery planning
