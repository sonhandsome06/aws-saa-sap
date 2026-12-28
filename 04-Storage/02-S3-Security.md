# Amazon S3 Security — Complete Security Guide

> **Notion tip:** Type /table of contents at the top of this page to get a clickable outline of all sections.

---

## FUNDAMENTAL CONCEPTS — S3 SECURITY

### Why S3 Security Is a Top Exam and Real-World Topic

```
S3 is the most commonly misconfigured AWS service.
├─ 2017: US military data exposed via misconfigured S3 bucket
├─ 2019: Capital One breach — 100M records from misconfigured WAF + S3
├─ Every year: Companies accidentally make buckets public
└─ Reason: S3 has MANY access control layers that can conflict

S3 security is about answering:
├─ WHO can access this bucket/object? (IAM policies, bucket policies)
├─ HOW can they access it? (Console, CLI, SDK, presigned URL)
├─ IS the data encrypted? (At rest: SSE-S3/KMS/C, In transit: HTTPS)
├─ CAN anyone access it from the internet? (Block Public Access)
├─ IS access logged? (S3 access logs, CloudTrail data events)
└─ CAN deleted data be recovered? (Versioning, MFA Delete, Object Lock)

The access control model has THREE independent systems:
├─ IAM policies: "What can this USER/ROLE do?" (attached to identity)
├─ Bucket policies: "Who can access THIS BUCKET?" (attached to resource)
├─ ACLs: Legacy, avoid using (attached to bucket or object)
└─ All three are evaluated — ANY denial wins

Default since April 2023: ALL new buckets have Block Public Access ON
└─ You must explicitly disable it to make anything public
└─ This was AWS's response to years of accidental public exposure
```

---

## ACCESS CONTROL OVERVIEW

### Three Layers of S3 Access Control

```
Layer 1: Bucket Level
         ├─ Bucket policies (JSON documents)
         ├─ Access Control Lists (ACLs) - legacy
         └─ Block Public Access settings

Layer 2: Object Level
         ├─ Object ACLs - legacy
         ├─ Object-level policies
         └─ Presigned URLs

Layer 3: Identity Level (IAM)
         ├─ IAM user/role policies
         ├─ Resource-based policies
         └─ Condition restrictions (IP, time, etc.)
```

### Access Control Methods

| Method | Use | Scope |
|--------|-----|-------|
| **IAM Policies** | Applications, EC2 roles | Identity-based |
| **Bucket Policies** | Public access, cross-account | Bucket |
| **ACLs (Legacy)** | Rarely needed | Object/Bucket |
| **Presigned URLs** | Temporary access | Object |
| **VPC Endpoints** | Private access | Network |

---

## ENCRYPTION

### Server-Side Encryption (SSE) — Data Encrypted at Rest

#### SSE-S3 (Default)

```
How it works:
1. You upload file to S3
2. AWS encrypts with AWS-managed key
3. AWS stores encrypted file
4. You download → AWS decrypts transparently

Characteristics:
✅ Automatic (always on)
✅ No key management needed
✅ Free
✅ AES-256 encryption
❌ AWS controls keys (limited control)

Use:
✅ Default for most use cases
✅ Good for general data
✅ No compliance overhead
```

**Enable**:
```bash
# Default - already enabled
# Or explicitly:
aws s3api put-bucket-encryption --bucket my-bucket \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "AES256"
      }
    }]
  }'
```

#### SSE-KMS (Key Management Service)

```
How it works:
1. You upload file with KMS key
2. KMS encrypts the key
3. S3 stores encrypted file + encrypted key
4. Only users with KMS permission can decrypt

Characteristics:
✅ Customer-managed keys
✅ Audit trail (CloudTrail logs all access)
✅ Key rotation enabled
✅ Better control & compliance
❌ Costs: $1/month + $0.03 per 10k requests
❌ Slightly slower (KMS latency)

Use:
✅ Sensitive data (PII, credentials)
✅ Compliance required (HIPAA, PCI-DSS)
✅ Need audit trail & key control
✅ Regulated industries
```

**Setup**:
```bash
# Create KMS key
aws kms create-key --description "S3 encryption key"
# KeyId: arn:aws:kms:us-east-1:ACCOUNT:key/KEY-ID

# Enable S3 encryption with KMS
aws s3api put-bucket-encryption --bucket my-bucket \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "aws:kms",
        "KMSMasterKeyID": "arn:aws:kms:us-east-1:ACCOUNT:key/KEY-ID"
      },
      "BucketKeyEnabled": true
    }]
  }'

# Now all objects encrypted with KMS key
# Only users with kms:Decrypt permission can read
```

**KMS Key Policy** (who can use):
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "AWS": "arn:aws:iam::ACCOUNT:user/alice"
    },
    "Action": [
      "kms:Decrypt",
      "kms:GenerateDataKey"
    ],
    "Resource": "*"
  }]
}
```

#### Client-Side Encryption

```
How it works:
1. You encrypt file locally (before uploading)
2. Upload encrypted file to S3
3. S3 can't decrypt (only you have key)
4. You decrypt locally after downloading

Characteristics:
✅ Maximum security (S3 never sees plaintext)
✅ Full key control
✅ S3 can't read data
❌ You manage key rotation
❌ You manage decryption

Use:
✅ Maximum privacy (S3 can't access)
✅ Sensitive data (passwords, keys)
✅ Regulatory requirement (data must be encrypted before upload)
```

**Implementation**:
```python
import boto3
from cryptography.fernet import Fernet

# Generate encryption key (SAVE THIS SECURELY!)
key = Fernet.generate_key()
cipher = Fernet(key)

# Encrypt file locally
with open('secret.txt', 'rb') as f:
    plaintext = f.read()

encrypted_data = cipher.encrypt(plaintext)

# Upload encrypted
s3 = boto3.client('s3')
s3.put_object(Bucket='my-bucket', Key='secret.txt', Body=encrypted_data)

# Download and decrypt
response = s3.get_object(Bucket='my-bucket', Key='secret.txt')
encrypted_data = response['Body'].read()
decrypted_data = cipher.decrypt(encrypted_data)
```

---

## AUTHENTICATION & AUTHORIZATION

### IAM Policies (Identity-Based)

**Allows specific user/role to access bucket**:

```json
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

Attach to: IAM user/role
Result: Only this user/role can access bucket
```

**Granular permissions**:
```json
{
  "Statement": [{
    "Effect": "Allow",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::my-bucket/public/*"
  }, {
    "Effect": "Allow",
    "Action": "s3:PutObject",
    "Resource": "arn:aws:s3:::my-bucket/uploads/${aws:username}/*"
  }, {
    "Effect": "Deny",
    "Action": "*",
    "Resource": "arn:aws:s3:::my-bucket/admin/*"
  }]
}

Allow: User can read /public/ and write to /uploads/
Deny: User cannot access /admin/
```

### Bucket Policies (Resource-Based)

**Allows external principals or specific conditions**:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "AWS": "arn:aws:iam::OTHER-ACCOUNT:root"
    },
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::my-bucket/*"
  }]
}

Result: Another AWS account can read objects
```

**Restrict to specific IP**:
```json
{
  "Statement": [{
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::my-bucket/*",
    "Condition": {
      "IpAddress": {
        "aws:SourceIp": "203.0.113.0/24"
      }
    }
  }]
}

Result: Only requests from 203.0.113.0/24 allowed
```

**Require HTTPS only**:
```json
{
  "Statement": [{
    "Effect": "Deny",
    "Principal": "*",
    "Action": "s3:*",
    "Resource": ["arn:aws:s3:::my-bucket", "arn:aws:s3:::my-bucket/*"],
    "Condition": {
      "Bool": {
        "aws:SecureTransport": "false"
      }
    }
  }]
}

Result: HTTP requests denied, HTTPS required
```

### ACLs (Legacy - Not Recommended)

```
Old access control method (replaced by IAM/bucket policies)

ACL Types:
- Private (only owner)
- Public-read (anyone can read)
- Public-read-write (anyone can read/write) ⚠️ AVOID

Recommendation: ❌ Don't use ACLs
Use: ✅ IAM policies or bucket policies instead

Legacy, but still needs to be disabled:
aws s3api put-bucket-acl --bucket my-bucket --acl private
```

---

## PUBLIC ACCESS PREVENTION

### Block Public Access (Most Important!)

**Four settings to enable**:

```bash
aws s3api put-public-access-block --bucket my-bucket \
  --public-access-block-configuration \
    "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"

Settings:
1. BlockPublicAcls=true
   → Blocks new public ACLs
   
2. IgnorePublicAcls=true
   → Ignores existing public ACLs
   
3. BlockPublicPolicy=true
   → Blocks bucket policies granting public access
   
4. RestrictPublicBuckets=true
   → Restricts bucket/object access to AWS principals only

Result: Bucket is COMPLETELY PRIVATE
No public access possible (even if ACL/policy attempts)
```

**Recommended for all buckets**:
```bash
# Enable on all buckets
for bucket in $(aws s3 ls | awk '{print $3}'); do
  aws s3api put-public-access-block --bucket $bucket \
    --public-access-block-configuration \
      "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
done

# Verify all buckets are blocked
aws s3api list-public-access-blocks-summary
```

---

## LOGGING & MONITORING

### S3 Access Logging

**What is logged**:
```
Every S3 API call logs:
├─ Who made request (user/role)
├─ When (timestamp)
├─ What action (GET, PUT, DELETE, etc.)
├─ Which object
├─ Request result (success/fail)
└─ Source IP
```

**Enable logging**:
```bash
# Create logging bucket (separate from data bucket!)
aws s3 mb s3://my-logs-bucket

# Enable logging on data bucket
aws s3api put-bucket-logging --bucket my-bucket \
  --logging-enabled '{
    "TargetBucket": "my-logs-bucket",
    "TargetPrefix": "s3-access-logs/"
  }'

# Logs written to: s3://my-logs-bucket/s3-access-logs/
# Log format: [bucket-owner, bucket, time, remote-ip, principal, request-id, operation, key, request-uri, http-status, error-code, bytes-sent, bytes-received, total-time, turnaround-time, referrer, user-agent, version-id]
```

**Parse logs**:
```bash
# Download logs
aws s3 sync s3://my-logs-bucket/s3-access-logs/ ./logs/

# Parse with Athena (SQL queries)
CREATE EXTERNAL TABLE s3_access_logs (
  bucket_owner STRING,
  bucket_name STRING,
  time_date STRING,
  ...
)
PARTITIONED BY (region STRING, year STRING, month STRING, day STRING)
...

SELECT * FROM s3_access_logs WHERE http_status = '403'
# Find all access denied requests
```

### CloudTrail Logging (API Audit)

**What CloudTrail logs**:
```
Every AWS API call:
├─ CreateBucket
├─ PutBucketPolicy
├─ PutObject
├─ DeleteObject
├─ GetObject
├─ GetBucketAcl
└─ All S3 API operations

Captured:
- User/role who called
- Timestamp
- IP address
- Success/failure
- Parameters used
```

**Enable CloudTrail**:
```bash
# Create bucket for trail logs
aws s3 mb s3://cloudtrail-logs

# Create trail
aws cloudtrail create-trail \
  --name s3-audit \
  --s3-bucket-name cloudtrail-logs

# Start logging
aws cloudtrail start-logging --trail-name s3-audit

# View recent events (last 90 days)
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=ResourceName,AttributeValue=my-bucket
```

### CloudWatch Monitoring

```bash
# Monitor S3 metrics
aws cloudwatch get-metric-statistics \
  --namespace AWS/S3 \
  --metric-name NumberOfObjects \
  --dimensions Name=BucketName,Value=my-bucket \
  --start-time 2024-10-20T00:00:00Z \
  --end-time 2024-10-28T00:00:00Z \
  --period 86400 \
  --statistics Average

# Alert on suspicious activity
aws cloudwatch put-metric-alarm \
  --alarm-name s3-deleted-objects \
  --metric-name NumberOfObjects \
  --comparison-operator LessThanThreshold \
  --threshold 100 \
  --alarm-actions arn:aws:sns:us-east-1:ACCOUNT:alert
```

---

## VERSIONING & MFA DELETE

### Versioning (Keep All Versions)

```
Without versioning:
PUT object.txt version 1 → Overwrites
PUT object.txt version 2 → Lost version 1!

With versioning:
PUT object.txt version 1
PUT object.txt version 2 → Keeps version 1!
PUT object.txt version 3 → Keeps versions 1 & 2!

DELETE object.txt → Marks deleted, can restore

Use:
✅ Recover from accidental delete
✅ Recover from accidental overwrite
✅ Audit object history
```

**Enable**:
```bash
aws s3api put-bucket-versioning --bucket my-bucket \
  --versioning-configuration Status=Enabled

# List all versions
aws s3api list-object-versions --bucket my-bucket

# Restore previous version
aws s3api copy-object \
  --bucket my-bucket \
  --key object.txt \
  --copy-source my-bucket/object.txt?versionId=VERSION-ID

# Permanently delete version
aws s3api delete-object \
  --bucket my-bucket \
  --key object.txt \
  --version-id VERSION-ID
```

**Cost impact**:
```
Versioning stores all versions
Cost increases with number of versions

Example:
- 1000 objects, keep 10 versions each
- Storage: 1000 × 10 × 1MB = 10GB
- Cost: 10GB × $0.023 = $0.23/month

Worth it for critical data (recovery > cost)
```

### MFA Delete (Require MFA to Permanently Delete)

```
Normal delete: User can delete object permanently

MFA Delete: User must:
1. Provide MFA device
2. Authenticate with MFA code
3. Then delete object

Use:
✅ Legal/compliance (prevent accidental/malicious delete)
✅ Archive retention (can't delete until MFA authenticated)
✅ Highly sensitive data
```

**Enable MFA Delete** (complex):
```bash
# Requires root account with MFA

# Get MFA device ARN
aws iam list-mfa-devices --user-name root

# Enable versioning first
aws s3api put-bucket-versioning --bucket my-bucket \
  --versioning-configuration Status=Enabled

# Enable MFA delete (requires root + MFA code)
aws s3api put-bucket-versioning \
  --bucket my-bucket \
  --versioning-configuration Status=Enabled,MFADelete=Enabled \
  --mfa "arn:aws:iam::ACCOUNT:mfa/root-device 123456"

# Now permanent delete requires MFA authentication
```

---

## VPC ENDPOINTS

### S3 Gateway Endpoint (Private Access)

**Without VPC endpoint**:
```
EC2 in private subnet
    ↓ (needs internet gateway or NAT)
Internet
    ↓
S3 API endpoint
    ↓
S3 bucket
```

**With VPC endpoint**:
```
EC2 in private subnet
    ↓ (direct, no internet)
VPC endpoint
    ↓
S3 bucket

Benefits:
✅ No internet access needed
✅ Private (never leaves AWS network)
✅ Lower latency
✅ No data transfer charges ($0.09/GB)
✅ More secure
```

**Create VPC endpoint**:
```bash
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-12345 \
  --service-name com.amazonaws.us-east-1.s3 \
  --route-table-ids rtb-12345

# Add bucket policy allowing VPC endpoint
{
  "Statement": [{
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::my-bucket/*",
    "Condition": {
      "StringEquals": {
        "aws:SourceVpce": "vpce-1234567"
      }
    }
  }]
}
```

---

## PRESIGNED URLS

### Temporary Access Without Credentials

```
Use case: Share file with someone without AWS account

Normal: "Here's my AWS credentials" ❌ DANGEROUS
Presigned URL: "Use this link for 1 hour" ✅ SAFE

How it works:
1. You (authenticated) generate presigned URL
2. Anyone with URL can access object
3. URL expires after specified time
```

**Generate presigned URL**:
```python
import boto3
from datetime import timedelta

s3 = boto3.client('s3')

# Generate URL valid for 1 hour
url = s3.generate_presigned_url(
    'get_object',
    Params={
        'Bucket': 'my-bucket',
        'Key': 'private-file.pdf'
    },
    ExpiresIn=3600  # 1 hour
)

# URL looks like:
# https://my-bucket.s3.amazonaws.com/private-file.pdf?X-Amz-Algorithm=...&X-Amz-Signature=...&X-Amz-Expires=3600

# Share URL with user (expires in 1 hour)
```

**Use cases**:
```
✅ Share file with someone (no AWS account)
✅ Download link in email
✅ Upload form (user uploads to your S3)
✅ Temporary access (specific time limit)
✅ Mobile app direct uploads (bypass server)
```

**Upload presigned URL** (user uploads directly to S3):
```python
# Server generates presigned URL for upload
url = s3.generate_presigned_url(
    'put_object',
    Params={
        'Bucket': 'my-bucket',
        'Key': 'uploads/photo.jpg'
    },
    ExpiresIn=3600
)

# Client uploads directly to S3
# curl -X PUT --data-binary @photo.jpg "$url"

# Benefits:
# ✅ Faster (direct to S3, not through server)
# ✅ Cheaper (save bandwidth on server)
# ✅ Scalable (millions can upload simultaneously)
```

---

## COMMON VULNERABILITIES

### Vulnerability 1: Public Bucket Exposure

**Risk**: Data accidentally exposed to internet

```
Scenario:
1. Create bucket
2. Forget to disable public access
3. Developer uploads sensitive data
4. Anyone on internet can download

Prevention:
✅ Enable "Block Public Access" on all buckets
✅ Review bucket policies regularly
✅ Use bucket policy validation tools
✅ CloudTrail audit changes
```

### Vulnerability 2: Overly Permissive IAM Policy

**Risk**: Users can delete all data

```
Bad policy:
{
  "Effect": "Allow",
  "Action": "s3:*",
  "Resource": "*"
}

Problems:
❌ User can delete all buckets/objects
❌ User can change policies
❌ User can disable logging

Better:
{
  "Effect": "Allow",
  "Action": ["s3:GetObject", "s3:ListBucket"],
  "Resource": ["arn:aws:s3:::my-bucket/*"]
}

User can only read, not delete/modify
```

### Vulnerability 3: Unencrypted Sensitive Data

**Risk**: Data readable by anyone

```
Scenario:
1. Store database backups in S3
2. No encryption enabled
3. Anyone with S3 access reads backups
4. PII exposed

Prevention:
✅ Enable SSE-KMS on bucket
✅ Restrict KMS key permissions
✅ Use client-side encryption for max security
✅ Document encryption requirements
```

### Vulnerability 4: Missing Versioning

**Risk**: Can't recover from deletion

```
Scenario:
1. Malicious insider deletes 1000 objects
2. No versioning = Permanent loss
3. No backup = Data gone forever

Prevention:
✅ Enable versioning on critical buckets
✅ Use MFA delete for archives
✅ Regular backups (cross-region replication)
✅ Monitor deletions (CloudTrail)
```

### Vulnerability 5: Credential Exposure

**Risk**: AWS credentials hardcoded in code

```
Bad:
aws_access_key_id = "AKIAIOSFODNN7EXAMPLE"
aws_secret_access_key = "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"

Problems:
❌ If code leaked, credentials compromised
❌ Attacker can access all S3 buckets
❌ No way to rotate quickly

Better:
✅ Use IAM role (EC2, Lambda)
✅ Use temporary credentials (STS)
✅ Scan code repos for secrets (GitGuardian, etc)
✅ Use AWS Secrets Manager for secrets
```

---

## SECURITY CHECKLIST

### Pre-Deployment

```
- [ ] Bucket created in correct region
- [ ] Block Public Access enabled (all 4 settings)
- [ ] Bucket policy reviewed (no wildcards for external access)
- [ ] Versioning enabled (critical data)
- [ ] Encryption enabled (SSE-KMS for sensitive data)
- [ ] Logging configured (S3 access logs)
- [ ] CloudTrail enabled (API audit)
- [ ] MFA delete enabled (archives/compliance)
- [ ] VPC endpoint configured (if private access)
- [ ] Cross-region replication configured (DR)
```

### Ongoing Operations

```
- [ ] Access logs reviewed weekly (for unauthorized access)
- [ ] CloudTrail events reviewed (for API misuse)
- [ ] Unused objects cleaned up (prevent accidental exposure)
- [ ] IAM policies audited quarterly
- [ ] Bucket policies reviewed quarterly
- [ ] Credentials rotated quarterly
- [ ] Public access blocking verified (monthly)
- [ ] Encryption status verified (monthly)
- [ ] Backup tested (restore verification)
```

### Compliance

```
- [ ] Data classification (PII, confidential, public)
- [ ] Encryption requirements met
- [ ] Data retention policy implemented
- [ ] Audit logging enabled
- [ ] Access logging enabled
- [ ] Backup frequency documented
- [ ] Disaster recovery tested
- [ ] Data residency requirements met
- [ ] Compliance certificates obtained
```

---

## SECURITY BEST PRACTICES

```
1. ✅ Enable Block Public Access on all buckets (DEFAULT)
2. ✅ Use SSE-KMS for sensitive data (not SSE-S3)
3. ✅ Enable versioning and MFA delete
4. ✅ Use IAM roles (not access keys in code)
5. ✅ Enable S3 access logging
6. ✅ Enable CloudTrail for API audit
7. ✅ Use presigned URLs for temporary access
8. ✅ Restrict bucket policies (principle of least privilege)
9. ✅ Enable cross-region replication (disaster recovery)
10. ✅ Regularly audit access patterns
```

---

## Risk Matrix: Security Controls by Data Type

| Data Type | Encryption | Access Control | Versioning | Logging |
|-----------|-----------|-----------------|-----------|---------|
| **Public website** | SSE-S3 | Public read | Optional | Optional |
| **Application data** | SSE-KMS | IAM roles | Enabled | CloudTrail |
| **PII/credentials** | Client-side | Restricted | Enabled | Full audit |
| **Compliance archive** | SSE-KMS | Restricted | MFA delete | CloudTrail |
| **Backups** | SSE-KMS | Private | Enabled | CloudTrail |

