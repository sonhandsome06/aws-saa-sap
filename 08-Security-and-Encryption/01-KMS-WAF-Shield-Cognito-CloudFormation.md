# AWS Security & Encryption — KMS, SSM, Parameter Store, Shield, WAF Complete Guide

> **Notion tip:** Type /table of contents at the top of this page to get a clickable outline of all sections.

---

## FUNDAMENTAL CONCEPTS — AWS SECURITY & ENCRYPTION

### The Problem: Why Security in Cloud Is Different

```
On-premises security:
├─ You own the hardware → you control physical access
├─ You run the network → you control every packet
├─ You manage the OS → you apply every patch
├─ You handle encryption → you hold every key
└─ Total control, total responsibility

Cloud security (AWS):
├─ AWS owns the hardware → you TRUST their physical security
├─ AWS runs the hypervisor → you TRUST their isolation
├─ You share infrastructure → your data is next to other customers'
├─ API-based → every action is a network call that can be intercepted
├─ Misconfiguration is the #1 risk (not hacking)
└─ SHARED responsibility: AWS secures infrastructure, YOU secure your data

The shift: In cloud, security is about CONFIGURATION, not hardware.
A single misconfigured S3 bucket policy has caused more data breaches
than all the sophisticated hacking attacks combined.
```

### What Each Security Service Does (Map)

```
AWS has MANY security services. Here's what each one does:

ACCESS CONTROL (who can do what):
├─ IAM: Controls who can call AWS APIs
├─ Organizations + SCPs: Account-level guardrails
├─ Cognito: Controls who can use YOUR application (end users)
└─ IAM Identity Center (SSO): Single sign-on for employees

NETWORK SECURITY (what traffic is allowed):
├─ VPC: Private network isolation
├─ Security Groups: Instance-level firewall (stateful)
├─ NACLs: Subnet-level firewall (stateless)
├─ WAF: Web Application Firewall (HTTP layer protection)
└─ Shield: DDoS protection (network/transport layer)

DATA PROTECTION (keeping data safe):
├─ KMS: Encryption key management (create, rotate, control keys)
├─ ACM: TLS/SSL certificate management (encryption in transit)
├─ Secrets Manager: Store and auto-rotate secrets (passwords, API keys)
├─ Parameter Store: Store configuration and secrets (simpler, cheaper)
└─ Macie: Discover and classify sensitive data in S3

THREAT DETECTION (finding bad things):
├─ GuardDuty: ML-based threat detection (unusual API calls, etc.)
├─ Inspector: Vulnerability scanning (CVEs in EC2/containers)
├─ Detective: Investigate security findings (root cause analysis)
└─ Security Hub: Aggregate all findings in one dashboard

COMPLIANCE & AUDIT (proving you're secure):
├─ CloudTrail: Log every AWS API call (audit trail)
├─ Config: Track resource configuration changes
├─ Audit Manager: Collect evidence for compliance audits
└─ Artifact: Download AWS compliance reports (SOC, PCI, etc.)
```

### Encryption — The Fundamental Concept

```
WHY encrypt?
├─ Data at rest: If someone accesses the physical disk, they can't read it
├─ Data in transit: If someone intercepts the network, they can't read it
├─ Defense in depth: Even with IAM breach, encrypted data needs key access
└─ Compliance: Most regulations REQUIRE encryption (HIPAA, PCI, GDPR)

HOW encryption works (simplified):
├─ Symmetric encryption: Same key to encrypt and decrypt
│  ├─ Algorithm: AES-256 (Advanced Encryption Standard, 256-bit key)
│  ├─ Fast, used for data encryption
│  └─ Problem: How do you share the key securely?
├─ Asymmetric encryption: Public key encrypts, private key decrypts
│  ├─ Algorithm: RSA, ECC
│  ├─ Slower, used for key exchange and digital signatures
│  └─ TLS uses this to establish connection, then switches to symmetric
└─ Envelope encryption (what AWS uses):
   ├─ Generate a DATA KEY (symmetric, used to encrypt your data)
   ├─ Encrypt the DATA KEY with a MASTER KEY (stored in KMS)
   ├─ Store: encrypted data + encrypted data key TOGETHER
   ├─ To decrypt: Send encrypted data key to KMS → get plaintext key → decrypt data
   ├─ Why: Master key never leaves KMS (hardware-secured)
   └─ Performance: Data encrypted locally (fast), only key decryption hits KMS

Encryption at rest vs in transit:
├─ AT REST: Data stored on disk (S3 objects, EBS volumes, RDS databases)
│  ├─ Server-side (SSE): AWS encrypts when storing, decrypts when reading
│  │  ├─ SSE-S3: AWS manages key (simplest, default for S3)
│  │  ├─ SSE-KMS: You control key in KMS (audit trail, rotation, policies)
│  │  └─ SSE-C: You provide key with every request (you manage entirely)
│  └─ Client-side (CSE): You encrypt BEFORE sending to AWS
│     └─ AWS never sees plaintext (maximum security, most complexity)
├─ IN TRANSIT: Data moving over the network
│  ├─ TLS (HTTPS): Encrypts HTTP traffic (default for all AWS APIs)
│  ├─ VPN: Encrypts all traffic in tunnel (IPSec)
│  └─ Direct Connect + MACsec: Layer 2 encryption on private circuit
└─ BOTH are needed for full protection (exam will test both)
```

### Shared Responsibility Model

```
Shared Responsibility:
├─ AWS manages ("Security OF the cloud"):
│  ├─ Physical security (data centers, hardware, staff)
│  ├─ Network infrastructure (backbone, DDoS mitigation)
│  ├─ Hypervisor (isolation between customers)
│  ├─ Managed service infrastructure (RDS engine patching, etc.)
│  └─ Global infrastructure (regions, AZs, edge locations)
│
└─ You manage ("Security IN the cloud"):
   ├─ IAM: Who can access what
   ├─ Encryption: What keys to use, what to encrypt
   ├─ Network: Security groups, NACLs, VPC design
   ├─ Application: Code vulnerabilities, input validation
   ├─ Data: Classification, retention, deletion
   ├─ OS patching: EC2 instances (not RDS/Lambda)
   └─ Monitoring: CloudTrail, Config, GuardDuty enabled
```

---

## KMS (KEY MANAGEMENT SERVICE)

### What is KMS?

**KMS** = Hardware security module (HSM) for encryption keys

```
Manages:
├─ Customer Master Keys (CMK) - primary key
├─ Key rotation (automatic or manual)
├─ Key policies (who can use)
├─ Audit trail (CloudTrail logging)
└─ Hardware security (FIPS 140-2 Level 2)

Never stores plaintext keys:
├─ Keys never leave KMS
├─ Operations happen inside KMS
├─ Only encrypted data returned
└─ Maximum security
```

### Key Types

```
AWS Managed Key:
├─ Created by AWS automatically
├─ Used for service (S3, RDS, etc.)
├─ Automatic rotation (every 3 years)
├─ Free (no additional cost)
└─ Limited control (AWS manages)

Customer Managed Key (CMK):
├─ You create and manage
├─ Full control (rotation, policy, deletion)
├─ Automatic or manual rotation
├─ $1/month cost
└─ Recommended for sensitive data

Key Alias:
├─ User-friendly name
├─ Example: "alias/my-database-key"
├─ Easier to reference
└─ Can be rotated without app changes
```

### Creating KMS Key

```bash
# Create customer-managed key
aws kms create-key \
  --description "Database encryption key" \
  --key-usage ENCRYPT_DECRYPT \
  --key-material-origin AWS

# Output: KeyId (UUID)

# Create alias
aws kms create-alias \
  --alias-name alias/database-key \
  --target-key-id <KeyId>

# Get key details
aws kms describe-key --key-id alias/database-key

# Rotate key (manual)
aws kms rotate-key-in-place --key-id alias/database-key

# Enable automatic rotation (every 365 days)
aws kms enable-key-rotation --key-id alias/database-key
```

### Key Policy (Who Can Use)

```json
{
  "Sid": "Enable IAM User Permissions",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::123456789012:root"
  },
  "Action": "kms:*",
  "Resource": "*"
}
// Root account (all permissions)

{
  "Sid": "Allow Application to Use Key",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::123456789012:role/LambdaRole"
  },
  "Action": [
    "kms:Decrypt",
    "kms:GenerateDataKey"
  ],
  "Resource": "*"
}
// Lambda role can encrypt/decrypt

{
  "Sid": "Deny Key Deletion",
  "Effect": "Deny",
  "Principal": "*",
  "Action": [
    "kms:ScheduleKeyDeletion",
    "kms:DisableKey"
  ],
  "Resource": "*"
}
// Prevent accidental deletion
```

### Encrypting Data with KMS

```python
import boto3
import json
import base64

kms = boto3.client('kms')

# Plaintext data
plaintext = "This is a secret message"

# Encrypt
response = kms.encrypt(
    KeyId='alias/database-key',
    Plaintext=plaintext
)

ciphertext_blob = response['CiphertextBlob']
print(f"Encrypted: {base64.b64encode(ciphertext_blob).decode()}")

# Decrypt
response = kms.decrypt(CiphertextBlob=ciphertext_blob)
decrypted = response['Plaintext'].decode('utf-8')
print(f"Decrypted: {decrypted}")

# Encrypt large data (data key approach)
# 1. Generate data key (encrypted with master key)
response = kms.generate_data_key(
    KeyId='alias/database-key',
    KeySpec='AES_256'
)

plaintext_key = response['Plaintext']  # Use for local encryption
encrypted_key = response['CiphertextBlob']  # Store with encrypted data

# 2. Encrypt data locally (faster, doesn't hit KMS)
from cryptography.fernet import Fernet
cipher = Fernet(base64.b64encode(plaintext_key[:32]))
encrypted_data = cipher.encrypt(plaintext.encode())

# 3. Store encrypted_data + encrypted_key together

# 4. To decrypt later: decrypt the key, then decrypt data
response = kms.decrypt(CiphertextBlob=encrypted_key)
plaintext_key = response['Plaintext']
cipher = Fernet(base64.b64encode(plaintext_key[:32]))
decrypted = cipher.decrypt(encrypted_data).decode()
```

### KMS Pricing

```
Key Storage:
- $1 per month per CMK (whether used or not)

API Requests:
- $0.03 per 10,000 requests
- Free tier: first 20,000 requests/month

Data Key Generation:
- Free (included in encrypt/decrypt)

Key Rotation:
- Free (manual or automatic)

Example: Database with 100 API calls/minute
- Keys: 1 × $1 = $1/month
- API calls: (100 × 60 × 24 × 30) = 43.2M calls/month
- Cost: 43.2M × $0.03/10k = ~$130/month

Total: ~$131/month
```

---

## SSM (SYSTEMS MANAGER)

### What is Systems Manager?

**Systems Manager** = Operational management for AWS resources

```
Core capabilities:
├─ Parameter Store (store config + secrets)
├─ Patch Manager (automated patching)
├─ Session Manager (SSH without SSH keys!)
├─ Automation (run commands at scale)
├─ Maintenance Windows (scheduled operations)
└─ Run Command (remote execution)

Benefits:
✅ No SSH keys needed (IAM-based access)
✅ Central configuration management
✅ Secrets management
✅ Compliance automation
✅ Audit trail (CloudTrail)
```

### Session Manager

```
Connect to EC2 instance WITHOUT SSH keys:
├─ IAM-based authentication
├─ One-click from console
├─ Session logging
├─ No exposed ports
└─ More secure than SSH

Requirements:
├─ IAM role on EC2 (AmazonSSMManagedInstanceCore)
├─ VPC endpoint for Systems Manager
└─ S3 bucket for session logs (optional)
```

**Setup**:
```bash
# 1. Create IAM role (if not already on EC2)
aws iam create-role \
  --role-name EC2SSMRole \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"Service": "ec2.amazonaws.com"},
      "Action": "sts:AssumeRole"
    }]
  }'

# 2. Attach managed policy
aws iam attach-role-policy \
  --role-name EC2SSMRole \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore

# 3. Create instance profile
aws iam create-instance-profile --instance-profile-name EC2SSMProfile
aws iam add-role-to-instance-profile \
  --instance-profile-name EC2SSMProfile \
  --role-name EC2SSMRole

# 4. Launch EC2 with profile
aws ec2 run-instances \
  --image-id ami-1234567 \
  --instance-type t3.micro \
  --iam-instance-profile Name=EC2SSMProfile

# 5. Connect via console or CLI
aws ssm start-session --target i-1234567890abcdef0

# 6. Now in instance shell (no SSH key needed!)
```

### Run Command (Remote Execution)

```
Execute commands on EC2 instances at scale:
├─ No SSH/RDP needed
├─ Support for SSM documents
├─ Error handling & retries
└─ Audit logging
```

**Example**:
```bash
# Run command on instance
aws ssm send-command \
  --document-name "AWS-RunShellScript" \
  --targets "Key=tag:Environment,Values=production" \
  --parameters commands="yum update -y" \
  --output text

# Run Patch Manager (automated patching)
aws ssm send-command \
  --document-name "AWS-RunPatchBaseline" \
  --targets "Key=tag:PatchGroup,Values=web-servers"
```

---

## PARAMETER STORE

### What is Parameter Store?

**Parameter Store** = Centralized configuration management (free!)

```
Stores:
├─ Configuration values
├─ Database connection strings
├─ API keys
├─ Passwords
└─ Feature flags

Tiers:
├─ Standard (free)
│  ├─ Up to 4KB size
│  ├─ 1,000 max parameters
│  └─ No throughput limit
│
└─ Advanced ($0.05/parameter/month)
   ├─ Up to 8KB size
   ├─ 100,000 max parameters
   └─ Higher throughput
```

### Creating Parameters

```bash
# Create string parameter
aws ssm put-parameter \
  --name /myapp/database/host \
  --value "db.example.com" \
  --type String \
  --description "Database hostname"

# Create secret parameter (KMS encrypted)
aws ssm put-parameter \
  --name /myapp/database/password \
  --value "MySecretPassword123!" \
  --type SecureString \
  --key-id alias/database-key \
  --description "Database password"

# Create parameter with version
aws ssm put-parameter \
  --name /myapp/api/timeout \
  --value "30" \
  --type String \
  --overwrite

# Get parameter
aws ssm get-parameter --name /myapp/database/host
# Output: {"Parameter": {"Value": "db.example.com"}}

# Get secret parameter (auto-decrypted)
aws ssm get-parameter \
  --name /myapp/database/password \
  --with-decryption
# Output: {"Parameter": {"Value": "MySecretPassword123!"}}

# List all parameters
aws ssm describe-parameters

# Get parameter history
aws ssm get-parameter-history --name /myapp/database/host

# Delete parameter
aws ssm delete-parameter --name /myapp/database/host
```

### Using in Application

```python
import boto3
import os

ssm = boto3.client('ssm')

def get_config(parameter_name):
    """Get parameter from Parameter Store (cached)"""
    response = ssm.get_parameter(
        Name=parameter_name,
        WithDecryption=True
    )
    return response['Parameter']['Value']

def get_config_cached(parameter_name, ttl=3600):
    """Get parameter with local caching (reduce API calls)"""
    # Cache in environment variable (good for Lambda)
    cache_key = f"CACHE_{parameter_name.replace('/', '_')}"
    
    if cache_key in os.environ:
        return os.environ[cache_key]
    
    # Not in cache, get from Parameter Store
    value = get_config(parameter_name)
    os.environ[cache_key] = value
    return value

# Usage
db_host = get_config('/myapp/database/host')
db_password = get_config('/myapp/database/password')
api_timeout = int(get_config('/myapp/api/timeout'))

# Application code
import psycopg2
conn = psycopg2.connect(
    host=db_host,
    user='postgres',
    password=db_password,
    database='myapp'
)
```

### Parameter Policies

```
Automatic cleanup for old parameters:
├─ TTL (time-to-live)
├─ Expiration date
└─ Auto-delete or notify
```

**Create policy**:
```bash
aws ssm put-parameter-policy \
  --name /myapp/temp/token \
  --policy '{
    "Type": "Expiration",
    "Version": "1.0",
    "Description": "Delete after 30 days",
    "Statement": [{
      "Effect": "Allow",
      "Action": "ssm:DeleteParameter",
      "Principal": "*",
      "Resource": "*",
      "Condition": {
        "DateGreaterThan": {
          "aws:CurrentTime": "2024-12-03T00:00:00Z"
        }
      }
    }]
  }'
```

---

## SECRETS MANAGER

### Parameter Store vs Secrets Manager

```
Parameter Store:
├─ Simple, free for standard
├─ Manual rotation
├─ Up to 4KB
├─ Good for: config values, non-critical secrets
└─ No built-in rotation

Secrets Manager:
├─ Automatic rotation (Lambda-based)
├─ Integration with RDS, Redshift, DocumentDB
├─ Automatic password generation
├─ Audit-ready (compliance)
├─ $0.40/secret/month + API calls
└─ Good for: Sensitive secrets, compliance
```

### Creating Secret

```bash
# Create secret
aws secretsmanager create-secret \
  --name prod/database/master \
  --description "RDS master password" \
  --secret-string '{
    "username": "admin",
    "password": "MyPassword123!",
    "host": "mydb.us-east-1.rds.amazonaws.com",
    "port": 5432,
    "dbname": "mydb"
  }'

# Get secret
aws secretsmanager get-secret-value --secret-id prod/database/master
# Output: {"SecretString": "..."}

# Rotate secret (automatic)
aws secretsmanager rotate-secret \
  --secret-id prod/database/master \
  --rotation-lambda-arn arn:aws:lambda:us-east-1:ACCOUNT:function:SecretsManagerRotation \
  --rotation-rules AutomaticallyAfterDays=30
```

### Automatic Rotation

```
Rotation process:
1. Secrets Manager calls Lambda (rotation function)
2. Lambda generates new password
3. Lambda updates RDS (or app)
4. Lambda tests connection
5. Lambda marks secret as rotated
6. Old secret kept for 7 days (fallback)

Benefit: No manual password changes!
```

---

## SHIELD (DDOS PROTECTION)

### What is Shield?

**Shield** = DDoS (Distributed Denial of Service) protection

```
Shield Standard (Free):
├─ Automatic protection
├─ Layer 3 & 4 attacks
├─ Covers all AWS customers
├─ No setup required
└─ Basic protection

Shield Advanced ($3,000/month):
├─ Layer 3, 4, 7 protection
├─ Real-time attack notifications
├─ DDoS cost protection (reimbursement)
├─ Advanced attack reporting
└─ 24/7 DRT (DDoS Response Team)
```

### DDoS Attack Types

```
Layer 3/4 (Network/Transport):
├─ UDP floods (massive traffic)
├─ SYN floods (connection exhaustion)
├─ DNS amplification
└─ Shield Standard blocks these

Layer 7 (Application):
├─ HTTP floods (legitimate-looking requests)
├─ Slowloris (slow requests)
├─ Cache-busting attacks
└─ Shield Advanced + WAF required
```

### Enabling Shield Advanced

```bash
# Enable Shield Advanced
aws shield subscribe --subscription

# Specify DRT (DDoS Response Team) access
aws shield associate-drt-role --role-arn arn:aws:iam::ACCOUNT:role/DRTRole

# Enable proactive engagement (DRT contacts during attack)
aws shield create-protection-group \
  --name critical-apps \
  --aggregation ACCOUNT \
  --pattern ARBITRARY

# Create protection for specific resource
aws shield create-protection \
  --name protect-api \
  --resource-arn arn:aws:elasticloadbalancing:us-east-1:ACCOUNT:loadbalancer/app/api/...
```

### Shield Metrics

```bash
# Get attack metrics
aws shield describe-attacks \
  --start-time 2024-11-01 \
  --end-time 2024-11-03

# Monitor ongoing attacks
aws cloudwatch get-metric-statistics \
  --namespace AWS/DDoSProtection \
  --metric-name DDoSDetected \
  --start-time 2024-11-01T00:00:00Z \
  --end-time 2024-11-03T00:00:00Z \
  --period 3600 \
  --statistics Sum
```

---

## WAF (WEB APPLICATION FIREWALL)

### What is WAF?

**WAF** = Layer 7 (application) protection

```
Protects against:
├─ SQL injection
├─ Cross-site scripting (XSS)
├─ Bot traffic
├─ Rate limiting
├─ Geographic restrictions
└─ Custom patterns

Integrates with:
├─ CloudFront
├─ Application Load Balancer
├─ API Gateway
└─ AppSync (GraphQL)
```

### WAF Rules

```
Rule:
├─ Conditions (what to match)
├─ Action (allow, block, count)
└─ Priority (order of evaluation)

Conditions:
├─ IP address (allow/block list)
├─ Geo-location (country-based)
├─ Request headers (User-Agent, etc.)
├─ Request body (SQL, XSS patterns)
├─ Rate limiting (X requests/5 minutes)
└─ Bot Control (identify bots)
```

### Creating WAF Rules

```bash
# Create Web ACL
aws wafv2 create-web-acl \
  --region us-east-1 \
  --name my-api-waf \
  --scope CLOUDFRONT \
  --default-action Allow={} \
  --rules file://rules.json \
  --visibility-config SampledRequestsEnabled=true,CloudWatchMetricsEnabled=true,MetricName=my-api-waf

# rules.json:
[
  {
    "Name": "RateLimitRule",
    "Priority": 1,
    "Action": {"Block": {}},
    "Statement": {
      "RateBasedStatement": {
        "Limit": 2000,
        "AggregateKeyType": "IP"
      }
    },
    "VisibilityConfig": {
      "SampledRequestsEnabled": true,
      "CloudWatchMetricsEnabled": true,
      "MetricName": "RateLimitRule"
    }
  },
  {
    "Name": "SQLInjectionRule",
    "Priority": 2,
    "Action": {"Block": {}},
    "Statement": {
      "SqliMatchStatement": {
        "FieldToMatch": {
          "Body": {}
        },
        "TextTransformations": [
          {
            "Priority": 0,
            "Type": "NONE"
          }
        ]
      }
    },
    "VisibilityConfig": {
      "SampledRequestsEnabled": true,
      "CloudWatchMetricsEnabled": true,
      "MetricName": "SQLInjectionRule"
    }
  },
  {
    "Name": "XSSRule",
    "Priority": 3,
    "Action": {"Block": {}},
    "Statement": {
      "XssMatchStatement": {
        "FieldToMatch": {
          "Body": {}
        },
        "TextTransformations": [
          {
            "Priority": 0,
            "Type": "HTML_ENTITY_DECODE"
          }
        ]
      }
    },
    "VisibilityConfig": {
      "SampledRequestsEnabled": true,
      "CloudWatchMetricsEnabled": true,
      "MetricName": "XSSRule"
    }
  },
  {
    "Name": "GeoBlockingRule",
    "Priority": 4,
    "Action": {"Block": {}},
    "Statement": {
      "GeoMatchStatement": {
        "CountryCodes": ["CN", "RU", "KP"]
      }
    },
    "VisibilityConfig": {
      "SampledRequestsEnabled": true,
      "CloudWatchMetricsEnabled": true,
      "MetricName": "GeoBlockingRule"
    }
  }
]

# Associate WAF with ALB
aws wafv2 associate-web-acl \
  --web-acl-arn arn:aws:wafv2:us-east-1:ACCOUNT:regional/webacl/my-api-waf/... \
  --resource-arn arn:aws:elasticloadbalancing:us-east-1:ACCOUNT:loadbalancer/app/my-alb/...
```

### AWS Managed Rules

```
Pre-built rule sets:
├─ Core Rule Set (OWASP top 10)
├─ Known Bad Inputs
├─ Common Rule Set
├─ Anonymous IP List
└─ Amazon Bot Control

Usage (easier than custom):
```bash
aws wafv2 create-web-acl \
  --name my-waf \
  --scope REGIONAL \
  --default-action Allow={} \
  --rules file://managed-rules.json

# managed-rules.json:
[
  {
    "Name": "AWSManagedRulesCommonRuleSet",
    "Priority": 0,
    "OverrideAction": {"None": {}},
    "Statement": {
      "ManagedRuleGroupStatement": {
        "Vendor": "AWS",
        "Name": "AWSManagedRulesCommonRuleSet"
      }
    },
    "VisibilityConfig": {
      "SampledRequestsEnabled": true,
      "CloudWatchMetricsEnabled": true,
      "MetricName": "CommonRuleSet"
    }
  },
  {
    "Name": "AWSManagedRulesKnownBadInputsRuleSet",
    "Priority": 1,
    "OverrideAction": {"None": {}},
    "Statement": {
      "ManagedRuleGroupStatement": {
        "Vendor": "AWS",
        "Name": "AWSManagedRulesKnownBadInputsRuleSet"
      }
    },
    "VisibilityConfig": {
      "SampledRequestsEnabled": true,
      "CloudWatchMetricsEnabled": true,
      "MetricName": "KnownBadInputs"
    }
  }
]
```

### WAF Monitoring

```bash
# Get sampled requests
aws wafv2 get-sampled-requests \
  --web-acl-arn arn:aws:wafv2:us-east-1:ACCOUNT:regional/webacl/my-waf/... \
  --rule-metric-name RateLimitRule \
  --scope REGIONAL \
  --time-window StartTime=2024-11-02T00:00:00Z,EndTime=2024-11-03T00:00:00Z \
  --max-items 100

# CloudWatch metrics
aws cloudwatch get-metric-statistics \
  --namespace AWS/WAFV2 \
  --metric-name BlockedRequests \
  --dimensions Name=WebACL,Value=my-waf Name=Rule,Value=ALL \
  --start-time 2024-11-01T00:00:00Z \
  --end-time 2024-11-03T00:00:00Z \
  --period 3600 \
  --statistics Sum
```

---

## ENCRYPTION STRATEGIES

### End-to-End Encryption

```
User → HTTPS → CloudFront → HTTPS → ALB → HTTPS → EC2 (TLS/SSL)

Implementation:
1. Certificate from ACM
2. Enable HTTPS on CloudFront
3. Enable HTTPS on ALB
4. Internal TLS between services
5. KMS encryption for data at rest
```

### Server-Side Encryption (S3 Example)

```
Without encryption:
1. Upload file to S3
2. File stored on disk (plaintext)
3. Risk if AWS infrastructure compromised

With SSE-S3 (default, free):
1. Upload file to S3
2. S3 encrypts with AWS-managed key
3. File stored encrypted
4. Automatic decryption on download

With SSE-KMS (better control, paid):
1. Create KMS key
2. Upload file to S3
3. S3 encrypts with KMS key
4. Only those with KMS permissions can decrypt
```

**Implementation**:
```python
import boto3

s3 = boto3.client('s3')

# SSE-S3 (default)
s3.put_object(
    Bucket='my-bucket',
    Key='file.txt',
    Body=b'sensitive data',
    ServerSideEncryption='AES256'
)

# SSE-KMS (better security)
s3.put_object(
    Bucket='my-bucket',
    Key='file.txt',
    Body=b'sensitive data',
    ServerSideEncryption='aws:kms',
    SSEKMSKeyId='arn:aws:kms:us-east-1:ACCOUNT:key/12345678'
)

# Force KMS on bucket
bucket_policy = {
    "Version": "2012-10-17",
    "Statement": [{
        "Sid": "DenyUnencryptedUploads",
        "Effect": "Deny",
        "Principal": "*",
        "Action": "s3:PutObject",
        "Resource": "arn:aws:s3:::my-bucket/*",
        "Condition": {
            "StringNotEquals": {
                "s3:x-amz-server-side-encryption": "aws:kms"
            }
        }
    }]
}

s3.put_bucket_policy(Bucket='my-bucket', Policy=json.dumps(bucket_policy))
```

### Database Encryption

```
RDS at rest:
├─ Enable encryption at launch (can't add after)
├─ Choose KMS key
└─ Automatic backup encryption

RDS in transit:
├─ SSL/TLS connection required
├─ Verify certificate (enforce in app)

Example:
```bash
# Create encrypted RDS instance
aws rds create-db-instance \
  --db-instance-identifier mydb \
  --db-instance-class db.t3.micro \
  --engine postgres \
  --master-username admin \
  --master-user-password password \
  --allocated-storage 100 \
  --storage-encrypted \
  --kms-key-id arn:aws:kms:us-east-1:ACCOUNT:key/12345678

# Require SSL
aws rds modify-db-instance \
  --db-instance-identifier mydb \
  --db-parameter-group-name require-ssl \
  --apply-immediately
```

---

## PRACTICAL EXAMPLES

### Example 1: Secure Application Configuration

```
Setup:
├─ API keys in Parameter Store (SecureString)
├─ Database credentials in Secrets Manager
├─ EC2 role has permissions to retrieve
└─ Lambda function reads on startup

Application code:
```python
import boto3
import os

ssm = boto3.client('ssm')
secrets = boto3.client('secretsmanager')

class Config:
    def __init__(self):
        # Get API key (SecureString, encrypted with KMS)
        response = ssm.get_parameter(
            Name='/prod/api/key',
            WithDecryption=True
        )
        self.api_key = response['Parameter']['Value']
        
        # Get database credentials (Secrets Manager, auto-rotated)
        response = secrets.get_secret_value(SecretId='prod/database')
        db_secret = json.loads(response['SecretString'])
        self.db_host = db_secret['host']
        self.db_password = db_secret['password']

config = Config()
# Application uses config.api_key, config.db_password
```

### Example 2: WAF + Shield Protection

```
Setup:
├─ Shield Advanced enabled ($3,000/month)
├─ WAF on ALB with managed rules
├─ CloudFront with WAF
└─ Rate limiting + bot detection

Architecture:
User → CloudFront (WAF + Shield) → ALB (WAF + Shield) → EC2

Protection layers:
1. CloudFront WAF: Blocks Layer 7 attacks
2. Shield: Blocks DDoS (Layers 3, 4, 7)
3. ALB WAF: Second layer (defense in depth)
```

### Example 3: Data Encryption Pipeline

```
S3 → Lambda → RDS

Data encryption:
1. User uploads file to S3 (SSE-KMS encryption)
2. S3 triggers Lambda
3. Lambda reads encrypted file from S3
4. Lambda decrypts (uses KMS key)
5. Lambda processes data
6. Lambda writes to RDS (encrypted in transit with TLS)
7. RDS stores encrypted (at rest with KMS)

Result: Data encrypted at every stage
```

### Example 4: Multi-Account Key Access

```
Account A: Has KMS key
Account B: Needs to encrypt/decrypt with Account A's key

Setup:
1. In Account A: Modify key policy to allow Account B root
2. In Account B: Create role with permission to use key

Key policy:
```json
{
  "Sid": "CrossAccountAccess",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::ACCOUNT-B:root"
  },
  "Action": [
    "kms:Decrypt",
    "kms:GenerateDataKey",
    "kms:DescribeKey"
  ],
  "Resource": "*"
}
```

Account B role:
```json
{
  "Effect": "Allow",
  "Action": [
    "kms:Decrypt",
    "kms:GenerateDataKey"
  ],
  "Resource": "arn:aws:kms:us-east-1:ACCOUNT-A:key/12345678"
}
```
```

---

## COST OPTIMIZATION

### KMS Cost

```
$1/month per customer-managed key
- 1 key: $1/month
- 10 keys: $10/month
- 100 keys: $100/month

Optimization:
1. ✅ Share keys (don't create per-resource)
2. ✅ Use AWS-managed keys for low-sensitivity
3. ✅ Consolidate keys by purpose (one key for S3, one for RDS)
4. ✅ Delete unused keys (30-day notice required)

API costs: $0.03 per 10,000 requests
- 1M requests: $3/month
- 10M requests: $30/month

Optimize: Use data keys (decrypt once, encrypt locally)
```

### Parameter Store vs Secrets Manager

```
Parameter Store:
- Standard: Free
- Advanced: $0.05/parameter/month
- API: $0.04 per 10,000 requests

Secrets Manager:
- $0.40/secret/month
- API: $0.04 per 10,000 requests
- Automatic rotation: Included

Choice:
- Config/non-critical: Parameter Store (free)
- Sensitive secrets: Secrets Manager (auto-rotation)
```

### Shield & WAF Costs

```
Shield Advanced:
- $3,000/month (flat)
- DRT access: Included
- DDoS cost protection: Included

WAF:
- $5 per Web ACL/month
- $1 per rule/month
- $0.60 per million requests

Example: 10 rules, 1B requests/month
- WAF: ($5 + 10×$1) + (1B × $0.60/1M) = $615/month
- Shield Advanced: $3,000/month
- Total: $3,615/month (for critical apps only!)
```

---

## COMPLIANCE FRAMEWORKS & AUDIT (Advanced Theory)

### Compliance Framework Overview

```
Problem: Different industries require different security controls
├─ Healthcare: HIPAA (PHI protection)
├─ Payment: PCI-DSS (card data security)
├─ Public sector: FedRAMP (federal compliance)
├─ All companies: GDPR (privacy regulation)
└─ All companies: SOC2 (audit standard)

Key principle: Data classification → Compliance requirement → Control implementation

Audit responsibility:
├─ AWS responsibility: Infrastructure controls
├─ Your responsibility: Application, access, encryption
└─ SHARED: Encryption at rest, access logging
```

### SOC2 (System Organization Control 2)

```
What is SOC2?
├─ Audit standard (not a law)
├─ Evaluates: Security, Availability, Confidentiality, Integrity
├─ Required for: B2B SaaS (customers demand it)
├─ NOT required for: Startups, internal apps
├─ Cost to pass: $20k-50k audit

Five Trust Services Criteria:
├─ Security (required)
├─ Availability
├─ Processing Integrity
├─ Confidentiality
├─ Privacy
└─ Most audits: Security + 1-2 others

SOC2 Type I:
├─ Point-in-time audit (one day snapshot)
├─ Verifies controls exist and are designed properly
├─ Faster, less expensive
└─ Useful as first step, but most customers want Type II

SOC2 Type II:
├─ Observation period: 3-12 months (typically 6)
├─ Verifies controls work effectively over time
├─ More expensive ($30k-100k depending on scope)
├─ Industry standard for SaaS vendors

SOC2 requirements mapped to AWS services:
├─ Encryption: KMS (at rest), ACM + TLS (in transit)
├─ Access control: IAM policies, MFA, password policies
├─ Logging: CloudTrail (API calls), CloudWatch Logs (app logs)
├─ Change management: AWS Config (track config changes)
├─ Availability: Multi-AZ, backups, DR plan
├─ Incident response: GuardDuty (threat detection), SNS (alerts)
├─ Vulnerability management: Inspector (CVE scanning)
└─ All documented + tested + auditor evidence collected

AWS Services that help:
├─ CloudTrail: Logging (required for SOC2)
├─ KMS: Encryption (required for SOC2)
├─ Systems Manager: Compliance automation
├─ Config: Configuration change tracking
├─ SecurityHub: Centralized findings
└─ Audit Manager: Automated compliance checking

Exam trap: "Company needs SOC2"
└─ Not primarily an AWS question (more business/audit)
└─ But AWS needs: Encryption + Logging = $0
```

### PCI-DSS (Payment Card Industry Data Security Standard)

```
What is PCI-DSS?
├─ REQUIRED by payment networks (Visa, Mastercard, etc.)
├─ Applies if you handle credit cards
├─ Violations: Fines $5k-$100k per month
├─ Required level: Depends on card volume

PCI Levels:
├─ Level 1: 6M+ transactions/year (most secure audit)
├─ Level 2: 1M-6M transactions/year
├─ Level 3: 20k-1M transactions/year
└─ Level 4: <20k transactions/year (self-assessment OK)

12 PCI Requirements:
├─ 1-6: Network security (firewalls, encryption, etc.)
├─ 7-8: Access control (IAM, strong passwords)
├─ 9-10: Physical & audit controls (logging, monitoring)
├─ 11-12: Maintenance, incident response

AWS & PCI:
├─ AWS is PCI compliant (infrastructure level)
├─ You still responsible for: Encryption, IAM, logging
├─ Never store raw card data (use tokenization)
├─ Tokenization: Convert card → token (card network manages)
├─ Example: Payment processor stores token, not actual card
└─ Cost: Tokenization $0.05-0.10 per transaction

Exam scenario: "Website needs to process credit cards"
├─ Answer: Use payment gateway (Stripe, Square, AWS Payment Cryptography)
├─ NOT: Build custom card storage
└─ Tokenization handles PCI compliance
```

### HIPAA (Health Insurance Portability and Accountability Act)

```
What is HIPAA?
├─ US law for healthcare data (PHI = Protected Health Information)
├─ Applies if you handle: Patient medical records, health data
├─ NOT required for: Wellness apps, fitness trackers
├─ Violation: Up to $100k per violation, up to $1.5M per year
├─ Requires: Business Associate Agreement (BAA)

Protected Health Information (PHI):
├─ Medical records, diagnosis, treatment
├─ Insurance information
├─ Billing data with identifiers
├─ De-identified data (safe from HIPAA)

HIPAA Technical Requirements:
├─ Encryption: At rest (AES-256) & in transit (TLS 1.2+)
├─ Access control: MFA, strong passwords, role-based
├─ Audit logging: Who accessed what, when
├─ Integrity: Detect unauthorized modifications
├─ Disaster recovery: RTO/RPO defined
└─ Encryption key management: KMS with key rotation

AWS HIPAA:
├─ Sign BAA with AWS (required to use AWS for HIPAA)
├─ AWS handles: Infrastructure encryption, physical security
├─ You handle: Application encryption, IAM, logging
├─ Enable CloudTrail: Track all access to PHI
├─ Enable Config: Monitor compliance settings
└─ Enable KMS: Customer-managed keys for data

Exam trap: "Healthcare company needs PHI storage"
├─ Solution: S3 + KMS (encrypted) + CloudTrail (audited)
├─ NOT: EC2 (might not be auditable enough)
├─ BAA required before you can use service
```

### GDPR (General Data Protection Regulation)

```
What is GDPR?
├─ EU law (applies to ANY company with EU users)
├─ Affects: Apple, Google, all SaaS (worldwide exposure)
├─ Right to be forgotten: User can demand data deletion
├─ Data minimization: Only collect what you need
├─ Violation: €20M or 4% of revenue (whichever higher)
├─ Required: Data Processing Agreement (DPA) with AWS

Personal Data:
├─ Name, email, IP address
├─ Cookies, tracking ID
├─ Location data
├─ Encrypted email (still requires protection)

GDPR Rights:
├─ Right to access: User can request their data
├─ Right to be forgotten: User can demand deletion
├─ Right to data portability: Export in machine-readable format
├─ Right to restrict: Pause processing
├─ Right to object: Opt-out of profiling

AWS & GDPR:
├─ Sign DPA (Data Processing Agreement)
├─ Encryption: At rest & in transit (TLS 1.2+)
├─ Audit logging: Track all processing
├─ Data residency: Can restrict to EU regions
├─ Deletion: Ensure secure deletion capability
├─ Data transfers outside EU require safeguards (Standard Contractual Clauses)

Practical implementation:
├─ Data classification: Tag PII vs non-PII
├─ Retention policy: Auto-delete old data
├─ Anonymization: Remove identifiers where possible
├─ Consent: Track opt-in for marketing
├─ Impact assessment: Document data handling
└─ Breach notification: Notify users within 72 hours

Exam scenario: "EU users complaining about data usage"
├─ Answer: Implement GDPR controls (deletion, anonymization, logging)
├─ Cost: Minimal (mostly architectural, not technical)
```

---

## ENCRYPTION KEY LIFECYCLE (Advanced Theory)

### Key Generation & Rotation

```
Key lifecycle:

1. Generation
   ├─ Customer creates CMK in KMS
   ├─ Key material: Randomly generated
   ├─ KMS generates unique key ID
   └─ No key material stored externally

2. Active Use (Encrypt/Decrypt)
   ├─ Applications use key for encryption
   ├─ KMS never shares plaintext key
   ├─ Only encrypted results returned
   ├─ Automatic audit logging
   └─ Cost: $0.03 per 10,000 API calls

3. Rotation
   ├─ Why: Reduce risk if key compromised
   ├─ How: AWS generates NEW backing key, keeps old for decryption
   ├─ Automatic: NOT enabled by default — must explicitly enable
   ├─ Configurable: 90 to 2560 days rotation period (default 365 when enabled)
   ├─ Manual: Can trigger anytime via rotate-key-on-demand
   ├─ Transparent: Old data still decrypts using previous backing key
   └─ Cost: Free (included with key)

4. Deactivation (Optional)
   ├─ Stop using key for new encryption
   ├─ Old data still decrypts
   ├─ Used when migrating to new key
   └─ Cost: $1/month (key still stored)

5. Scheduled Deletion
   ├─ Delete after 7-30 day waiting period
   ├─ Waiting prevents accidental deletion
   ├─ During wait: Can cancel deletion
   ├─ After wait: Permanently deleted
   └─ Cost: Deleted key no longer charges

Important: Once deleted, data encrypted with that key is PERMANENTLY unrecoverable
├─ No exception — AWS cannot recover deleted key material
├─ Multi-Region keys: Deleting replica doesn't affect primary (independent)
├─ But deleting PRIMARY of a multi-region key → all replicas unusable
└─ Best practice: 30-day waiting period (maximum) for deletion
```

### Key Rotation Mechanics

```
Automatic rotation (AWS-managed):

Before rotation:
└─ Key = KMS-2024-01

After rotation:
├─ New key = KMS-2024-02 (internally managed)
├─ Old data encrypted with KMS-2024-01 still readable
├─ New encryptions use KMS-2024-02
└─ Automatic: Completely transparent

Benefit: If KMS-2024-01 compromised, only 1 year of data at risk

Exam trap: "Need to rotate RDS encryption key"
├─ NOT: Create new CMK and re-encrypt (causes downtime)
├─ INSTEAD: Enable automatic key rotation (transparent)
└─ OR: RDS creates read replica with new key (online copy)

Data key management:

For large data (>4KB):
├─ Call GenerateDataKey → Returns plaintext + encrypted copy
├─ Encrypt data locally (not through KMS)
├─ Store encrypted data + encrypted key together
├─ To decrypt: Decrypt key (KMS), then decrypt data (local)
├─ Why: Faster (doesn't hit KMS for every byte)
└─ Cost: Same ($0.03 per 10k calls)
```

### Key Access Control

```
KMS Key Policy (who can use this key):

Scenario: EC2 instance needs to decrypt data

Step 1: IAM policy on EC2 role
{
  "Effect": "Allow",
  "Action": ["kms:Decrypt", "kms:GenerateDataKey"],
  "Resource": "arn:aws:kms:region:account:key/key-id"
}

Step 2: KMS key policy must also allow EC2 role
{
  "Sid": "Allow EC2 to use key",
  "Effect": "Allow",
  "Principal": {"AWS": "arn:aws:iam::account:role/EC2Role"},
  "Action": ["kms:Decrypt", "kms:GenerateDataKey"],
  "Resource": "*"
}

BOTH required:
├─ IAM policy: Gives permission to call API
├─ KMS key policy: Gives permission to use that specific key
└─ If either denies: Access denied

Exam trap: "EC2 can't decrypt S3 data"
├─ Check 1: EC2 role has kms:Decrypt permission? (IAM policy)
├─ Check 2: KMS key policy allows EC2 role? (KMS key policy)
├─ Check 3: S3 bucket policy allows access? (S3 bucket policy)
└─ All three required!
```

### Cross-Account Key Access

```
Problem: Account A needs to use key in Account B

Solution: Share key via key policy + IAM trust

Account B (key owner):
1. KMS key policy authorizes Account A
{
  "Sid": "Allow Account A to use key",
  "Effect": "Allow",
  "Principal": {"AWS": "arn:aws:iam::ACCOUNT-A:root"},
  "Action": ["kms:Decrypt", "kms:GenerateDataKey"],
  "Resource": "*"
}

Account A (key user):
2. IAM policy allows using that key
{
  "Effect": "Allow",
  "Action": ["kms:Decrypt", "kms:GenerateDataKey"],
  "Resource": "arn:aws:kms:region:ACCOUNT-B:key/key-id"
}

Result: Account A can decrypt Account B's data
└─ Used for: Cross-account backups, data sharing

Failure modes:
├─ Account B key policy denies Account A: Access denied
├─ Account A IAM policy denies: Access denied
├─ Both must ALLOW
```

### Encryption in RDS

```
RDS encryption (database level):

At rest:
├─ Encryption: AES-256 (automatically encrypted)
├─ Encryption scope: Data files + backups + replicas
├─ Key management: KMS (AWS or customer-managed)
├─ Performance: Minimal impact (<5% overhead)
└─ Cost: Included (no extra charge for encryption)

Enabling RDS encryption:
├─ At launch: Select "Enable Encryption" + KMS key
├─ Already launched: Cannot enable directly (must migrate)
├─ Migration path:
│  1. Create snapshot of unencrypted DB
│  2. Copy snapshot WITH encryption enabled (specify KMS key)
│  3. Restore new DB instance from encrypted snapshot
│  4. Update application connection string
│  5. Delete old unencrypted instance
├─ EXAM TRAP: Cannot create encrypted read replica from unencrypted source
└─ Downtime: Yes (application switchover required)

RDS backups:
├─ Automated backups: Encrypted with same key
├─ Snapshots: Encrypted with same key
├─ Snapshot copy to other region: Can use different key
└─ Restore: Returns encrypted database

Multi-AZ (High Availability):
├─ Standby database: Encrypted with same key
├─ Failover: Standby becomes primary (encryption unchanged)
├─ No key change needed during failover

Exam scenario: "RDS encrypted, but query is slow"
├─ NOT: Encryption causing slowness (minimal overhead)
├─ Likely cause: Queries, indexes, or memory
└─ Check: CloudWatch RDS metrics (CPU, I/O)

Exam scenario: "Need to change RDS encryption key"
├─ NOT possible to change key on existing instance
├─ Preferred: Enable KMS automatic rotation (transparent, no downtime)
├─ Alternative: Snapshot → Copy with new key → Restore (downtime)
└─ Aurora: Snapshot → Restore with different KMS key
```

---

## AUDIT LOGGING ARCHITECTURE (Exam Critical)

### Centralized Logging Strategy

```
AWS logging sources (know all for exam):

API Activity:
├─ CloudTrail: Every AWS API call (who did what, when)
├─ Scope: Management events (free) + Data events (paid)
├─ Delivery: S3 bucket + optional CloudWatch Logs
├─ Retention: S3 (indefinite), CloudWatch (configurable)
├─ MUST be enabled for compliance (SOC2, PCI, HIPAA)

Network:
├─ VPC Flow Logs: IP traffic metadata (source, dest, port, action)
├─ Scope: VPC, subnet, or ENI level
├─ Delivery: CloudWatch Logs or S3
├─ Does NOT capture: Packet payload, DNS queries to Route53 Resolver

Application:
├─ CloudWatch Logs: Application and system logs
├─ Sources: EC2 (via agent), Lambda (automatic), ECS, containers
├─ Delivery: CloudWatch Logs (query with Insights)

Access:
├─ S3 Access Logs: Bucket-level access records
├─ ALB Access Logs: HTTP request details
├─ CloudFront Access Logs: CDN request details
├─ RDS Audit Logs: Database query logging

Security:
├─ GuardDuty findings: Threat detection (ML-based)
├─ Security Hub findings: Aggregated security posture
├─ Inspector findings: Vulnerability scan results
├─ Macie findings: Sensitive data discovery (PII in S3)

Centralized architecture:
All accounts → CloudTrail → Central S3 bucket (security account)
                          → CloudWatch Logs → Log Insights queries
                          → EventBridge → Alert on specific events
                          → Athena → SQL queries on S3 logs

Multi-account logging (Organizations):
├─ Organization Trail: One trail for ALL accounts
├─ Delivers to: Central S3 bucket in security account
├─ CloudTrail Lake: SQL queries across all accounts
├─ Cost: $2.50 per 100,000 management events (beyond free tier)
```

### CloudTrail Log Integrity

```
Problem: How to prove logs haven't been tampered with?

CloudTrail Log File Validation:
├─ Each log file gets a digital signature (SHA-256 hash)
├─ Digest files delivered every hour
├─ Digest contains hashes of all log files in that hour
├─ Chain of digests (each references previous)
├─ Tamper evident: If log modified, hash won't match

Verification:
├─ aws cloudtrail validate-logs (CLI command)
├─ Checks: File exists, hash matches, chain unbroken
├─ Result: "Log file valid" or "Log file INVALID"

For compliance:
├─ Enable log file validation on trail (default: off)
├─ Store logs in separate account (security account)
├─ Apply S3 Object Lock (WORM — Write Once Read Many)
├─ S3 bucket policy: Deny delete for everyone except root
└─ This meets PCI-DSS, HIPAA, SOC2 audit log requirements

Exam scenario: "Prove logs weren't modified"
├─ Answer: CloudTrail log file validation + S3 Object Lock
├─ NOT: Just "enable CloudTrail" (doesn't prove integrity)
```

### Real-time Security Monitoring

```
Event-driven security architecture:

CloudTrail → EventBridge → Lambda → Response

Example rules:

1. Root account login:
   EventBridge rule: {"detail-type": "AWS Console Sign In",
                      "detail": {"userIdentity": {"type": "Root"}}}
   → SNS notification to security team
   → Lambda: Disable root access keys if present

2. Security group opens 0.0.0.0/0:
   EventBridge rule: {"source": "aws.ec2",
                      "detail-type": "AWS API Call via CloudTrail",
                      "detail": {"eventName": "AuthorizeSecurityGroupIngress"}}
   → Lambda: Check if CIDR is 0.0.0.0/0, auto-remediate

3. IAM policy with * resource:
   AWS Config rule: Detect overly permissive policies
   → Config remediation: SNS alert + optional auto-fix

4. Unencrypted S3 bucket created:
   AWS Config rule: s3-bucket-server-side-encryption-enabled
   → Auto-remediation: Enable default encryption (SSE-S3)

GuardDuty integration:
├─ ML-based threat detection (no rules to write)
├─ Detects: Unusual API calls, cryptocurrency mining, data exfil
├─ Findings → EventBridge → Lambda → Auto-remediate
├─ Findings → Security Hub → Centralized dashboard
└─ Cost: $4/million CloudTrail events analyzed
```

---

## SHARED RESPONSIBILITY MODEL (Deep Dive)

```
Responsibility varies by service type:

IaaS (EC2, VPC):
├─ AWS manages: Physical, network, hypervisor
├─ YOU manage: OS patching, application, data encryption,
│  firewall rules (SG/NACL), IAM
└─ Most customer responsibility

PaaS (RDS, Elastic Beanstalk):
├─ AWS manages: OS patching, engine patching, backups
├─ YOU manage: Data encryption, IAM, network config,
│  database users, query optimization
└─ Moderate customer responsibility

SaaS (S3, DynamoDB, Lambda):
├─ AWS manages: Everything infrastructure
├─ YOU manage: Data classification, IAM, bucket policies,
│  encryption key selection, access logging
└─ Least customer responsibility (but still critical)

Exam mapping:

"Who patches the OS?"
├─ EC2: YOU (or use Systems Manager Patch Manager)
├─ RDS: AWS (automated maintenance window)
├─ Lambda: AWS (you don't even see the OS)
├─ ECS on EC2: YOU (the EC2 host OS)
├─ ECS on Fargate: AWS

"Who encrypts data at rest?"
├─ S3: AWS can (SSE-S3), or you choose (SSE-KMS, CSE)
├─ RDS: AWS encrypts (you must enable at launch)
├─ EBS: AWS encrypts (you must enable per volume or account default)
├─ DynamoDB: AWS encrypts (always on, you choose key)

"Who manages network security?"
├─ VPC: YOU (security groups, NACLs, route tables)
├─ Lambda: AWS (VPC optional, you configure if needed)
├─ S3: YOU (bucket policy, VPC endpoints, encryption in transit)
├─ RDS: YOU (security groups, subnet groups, SSL enforcement)
```

---

## SECRETS ROTATION PATTERNS

### Secrets Manager Rotation Architecture

```
How Secrets Manager automatic rotation works:

1. Rotation Lambda function triggered (on schedule)
2. Lambda calls Secrets Manager: Create new secret version (AWSPENDING)
3. Lambda updates the target service (e.g., RDS password)
4. Lambda tests: Can the new credentials connect?
5. If yes: Secrets Manager promotes AWSPENDING → AWSCURRENT
6. If no: Rotation fails, old secret remains AWSCURRENT

Four-step Lambda rotation:
├─ createSecret: Generate new secret value
├─ setSecret: Update the target (RDS, Redshift, etc.)
├─ testSecret: Verify new credentials work
├─ finishSecret: Promote AWSPENDING to AWSCURRENT

Built-in rotation templates:
├─ RDS (MySQL, PostgreSQL, Oracle, SQL Server, MariaDB)
├─ Redshift
├─ DocumentDB
├─ Generic (custom Lambda for any secret)

Rotation strategies:

Single-user rotation:
├─ Change password of existing user
├─ Brief connection disruption during rotation
├─ Simpler setup
├─ Risk: Existing connections using old password fail
└─ Use for: Non-critical, low-connection apps

Alternating-user rotation:
├─ Two database users (user_1, user_2)
├─ Rotate: Update the INACTIVE user's password
├─ Promote: Make updated user the CURRENT
├─ Zero downtime (old connections still work with other user)
├─ Requires: Permission to create two DB users
└─ Use for: Production, zero-downtime requirement

Multi-Region secrets:
├─ Secrets Manager replica secrets in multiple regions
├─ Rotation happens in primary region
├─ Replicated to secondary regions automatically
├─ DR: If primary region fails, secondary has current secret
└─ Cost: $0.40/secret/month per region

Exam scenario: "Database password must rotate every 30 days"
├─ Answer: Secrets Manager with automatic rotation
├─ NOT: Lambda cron job (Secrets Manager handles this natively)
├─ NOT: Parameter Store (no built-in rotation)
├─ Rotation interval: Configurable (1 day to 365 days)
```

---

## AMAZON COGNITO (User Authentication — SAA Critical)

### What Is Cognito

```
Cognito = Managed authentication for YOUR APPLICATION'S end users

IAM vs Cognito (must understand the difference):
├─ IAM: Controls access for DEVELOPERS/ADMINS/SERVICES to AWS APIs
│  └─ "Can this developer create EC2 instances?"
├─ Cognito: Controls access for END USERS to YOUR application
│  └─ "Can this customer log in and see their orders?"
└─ They serve completely different purposes

You NEVER create IAM users for your app's customers.
You use Cognito for customer authentication.
```

### Two Components

```
1. Cognito User Pools (Authentication — "Who are you?")
├─ User directory: Sign up, sign in, password reset
├─ Built-in hosted UI (login page you don't have to build)
├─ MFA support (SMS, TOTP)
├─ Social login: Google, Facebook, Apple, Amazon
├─ Enterprise login: SAML, OIDC (corporate SSO)
├─ Returns: JWT tokens (ID token, Access token, Refresh token)
├─ Custom Lambda triggers: Pre-signup validation, post-confirmation
├─ User groups: Assign roles within your app
└─ Cost: Free for first 50,000 MAU, then $0.0055 per MAU

Use for:
├─ Web/mobile app login page
├─ User registration with email verification
├─ Social login (Sign in with Google)
├─ Corporate SSO (Sign in with company credentials)
└─ API authentication (JWT token → API Gateway)

2. Cognito Identity Pools (Authorization — "What AWS resources can you access?")
├─ Exchange tokens for TEMPORARY AWS credentials
├─ User logs in (User Pool) → Gets JWT → Exchange for AWS credentials
├─ Credentials have IAM role attached (limited permissions)
├─ Authenticated users: IAM role with specific permissions
├─ Unauthenticated (guest) users: IAM role with minimal permissions
└─ Cost: Pay only for AWS resources accessed

Use for:
├─ Mobile app needs to upload photo directly to S3
├─ Web app needs to call AWS service directly (DynamoDB)
├─ IoT device needs temporary AWS credentials
└─ Per-user data isolation (user can only access their own S3 folder)

Combined flow (most common):
1. User signs in via User Pool (gets JWT token)
2. App sends JWT to Identity Pool
3. Identity Pool returns temporary AWS credentials
4. App uses credentials to access S3, DynamoDB, etc.
5. IAM role limits what user can access
└─ User can only read/write their own data
```

### Cognito Exam Scenarios

```
Scenario: "Mobile app needs user login with social providers"
├─ Answer: Cognito User Pool with Google/Facebook federation
├─ NOT: IAM users (don't create IAM users for app customers)
├─ NOT: Custom auth system (Cognito is managed, more secure)

Scenario: "Web app users need to upload files directly to S3"
├─ Answer: Cognito User Pool + Identity Pool → Temporary S3 credentials
├─ Identity Pool gives credentials with IAM role scoped to user's folder
├─ S3 policy: "s3:PutObject" on "arn:aws:s3:::bucket/${cognito-identity.amazonaws.com:sub}/*"
└─ Each user can only access their own prefix

Scenario: "Need corporate SSO for internal dashboard"
├─ Answer: Cognito User Pool with SAML federation (corporate AD)
├─ OR: IAM Identity Center (better for AWS Console access)
├─ Cognito = for YOUR app login
├─ IAM Identity Center = for AWS Console/CLI login
└─ Know the difference for the exam

Scenario: "API Gateway needs to authenticate end users"
├─ Answer: Cognito User Pool Authorizer on API Gateway
├─ Flow: User signs in → Gets JWT → Sends JWT with API request
├─ API Gateway validates JWT automatically (no Lambda needed)
├─ If valid → Request passes to Lambda backend
└─ If invalid → 401 Unauthorized
```

---

## CLOUDFORMATION & INFRASTRUCTURE AS CODE (SAA + SAP)

### What Is CloudFormation

```
CloudFormation = Define AWS infrastructure as code (JSON or YAML templates)

Problem it solves:
├─ Manual console clicks: Slow, error-prone, not repeatable
├─ 50 resources to create: Hours manually, seconds with template
├─ Need same environment in dev, staging, prod: Copy template
├─ Need to tear down: Delete stack, everything removed automatically
└─ Audit: Template IS the documentation (what's deployed = what's in code)

Core concepts:
├─ Template: YAML/JSON file describing resources
├─ Stack: Running instance of a template (actual AWS resources)
├─ StackSet: Deploy same template across multiple accounts/regions
├─ Change Set: Preview changes before applying
├─ Drift detection: Check if resources were modified outside CloudFormation
└─ Rollback: If creation fails, automatically deletes partially-created resources

Template structure:
├─ Parameters: Input values (instance type, environment name)
├─ Resources: AWS resources to create (REQUIRED section)
├─ Outputs: Values to export (ALB URL, database endpoint)
├─ Mappings: Static lookup tables (region → AMI ID)
├─ Conditions: Create resources conditionally (if prod → Multi-AZ)
└─ Transform: Include macros (AWS::Serverless for SAM)

CloudFormation vs Terraform vs CDK:
├─ CloudFormation: AWS-native, YAML/JSON, free, AWS only
├─ Terraform: Multi-cloud, HCL language, state management
├─ CDK: Write infrastructure in real programming languages → generates CloudFormation
├─ SAM: Simplified CloudFormation for serverless (Lambda, API GW, DynamoDB)
└─ Exam: CloudFormation is the default AWS answer

Key exam concepts:
├─ DependsOn: Resource B waits for Resource A
├─ DeletionPolicy: Retain/Snapshot/Delete when stack deleted
│  ├─ Retain: Don't delete resource (keep RDS database)
│  ├─ Snapshot: Take snapshot before deleting (EBS, RDS)
│  └─ Delete: Remove everything (default)
├─ UpdatePolicy: How ASG handles updates (rolling, replace)
├─ CreationPolicy: Wait for signal before marking complete
│  └─ Example: Wait for cfn-signal from EC2 before SUCCESS
├─ Fn::ImportValue: Reference outputs from other stacks
├─ Custom Resources: Lambda-backed for things CloudFormation doesn't support
└─ Nested Stacks: Reuse templates within templates (modularity)

Exam scenario: "Deploy same infrastructure across 20 accounts"
├─ Answer: CloudFormation StackSets with AWS Organizations
├─ NOT: Copy template to each account manually

Exam scenario: "Need to preview infrastructure changes before applying"
├─ Answer: CloudFormation Change Sets
├─ Shows: What will be added, modified, or deleted
└─ No resources changed until you execute the change set
```

---

## CLOUDHSM (vs KMS — Exam Comparison)

```
What: Dedicated hardware security module (HSM) in AWS

KMS vs CloudHSM:
                        | KMS                    | CloudHSM
─────────────────────────────────────────────────────────────
Managed by              | AWS                    | You
Hardware                | Shared (multi-tenant)  | Dedicated (single-tenant)
Key control             | AWS can access keys*   | ONLY you can access keys
Compliance              | FIPS 140-2 Level 2     | FIPS 140-2 Level 3
Integration             | 100+ AWS services      | Custom + some AWS services
Pricing                 | $1/key/month + API     | $1.50/hour (~$1,095/month)
Availability            | Multi-AZ automatic     | You manage HA (cluster)
Key types               | Symmetric + Asymmetric | Symmetric + Asymmetric + Custom
Use for                 | 99% of use cases       | Regulatory requirement

*KMS: AWS manages hardware but CANNOT see your key material
(keys are generated and used inside HSM, never exported in plaintext)

When to use CloudHSM (exam signals):
├─ "FIPS 140-2 Level 3 compliance required" → CloudHSM
├─ "Customer must have exclusive control of encryption keys" → CloudHSM
├─ "SSL/TLS offloading" → CloudHSM (custom certificate storage)
├─ "Oracle TDE (Transparent Data Encryption)" → CloudHSM
└─ "Anything else" → KMS (simpler, cheaper, fully integrated)

CloudHSM cluster:
├─ Minimum 2 HSMs across 2 AZs (HA)
├─ You manage: Users, keys, partitions
├─ AWS manages: Hardware, firmware, physical security
├─ Client SDK: Connect from EC2 to HSM cluster
└─ Cost: $1.50/hour × 2 HSMs = $2,190/month minimum

Production tip: Unless compliance DEMANDS CloudHSM, use KMS
├─ KMS integrates with every AWS service natively
├─ CloudHSM requires custom integration
├─ KMS is 20x cheaper for most workloads
└─ Both provide excellent security
```

---

## AWS FIREWALL MANAGER (SAP — Centralized Security)

```
What: Centrally manage WAF rules, Security Groups, and Shield
across ALL accounts in AWS Organizations

Problem it solves:
├─ 50 accounts, each needs WAF rules → manage 50 WAF configs?
├─ New account joins organization → manually configure security?
├─ Firewall Manager: Define ONCE, apply EVERYWHERE automatically

What it manages:
├─ WAF rules: Apply Web ACLs across all ALBs/CloudFronts
├─ Shield Advanced: Enable DDoS protection across accounts
├─ Security Groups: Audit and enforce SG rules across all VPCs
├─ Network Firewall: Deploy firewall policies across VPCs
├─ Route 53 Resolver DNS Firewall: DNS filtering rules
└─ Third-party firewalls: Palo Alto, Fortinet via Firewall Manager

How it works:
├─ Create security policy in Firewall Manager
├─ Scope: Which accounts, which resources (by tag, resource type)
├─ Auto-remediate: Automatically apply policy to new resources
├─ New account joins org → Policies automatically applied
└─ Dashboard: Compliance status across all accounts

Prerequisite: AWS Organizations + Config enabled in all accounts

Exam scenario: "Apply WAF rules to all ALBs across 20 accounts"
├─ Answer: Firewall Manager with WAF policy
├─ NOT: Manually configure WAF in each account
├─ NOT: CloudFormation StackSets (doesn't auto-apply to new resources)
```

---

## BEST PRACTICES

### Encryption

```
1. ✅ Encrypt by default
   - S3: SSE-KMS on all buckets
   - RDS: Encrypted at launch
   - EBS: Encrypted volumes
   - DynamoDB: Encryption at rest

2. ✅ Use customer-managed keys
   - More control than AWS-managed
   - Separate keys by purpose
   - Rotation policy: 365 days

3. ✅ Encrypt in transit
   - HTTPS everywhere
   - TLS for databases
   - VPC endpoints for AWS services

4. ✅ Key management
   - Rotate keys regularly
   - Monitor key usage (CloudTrail)
   - Delete unused keys
   - Never hardcode key IDs
```

### Secrets Management

```
1. ✅ Never hardcode secrets
   - Use Parameter Store/Secrets Manager
   - Scan code for exposed secrets

2. ✅ Rotate secrets
   - Database passwords: 30 days
   - API keys: 90 days
   - Use Secrets Manager (auto-rotate)

3. ✅ Least privilege
   - IAM role can only access needed secrets
   - Different roles for dev/test/prod

4. ✅ Audit access
   - CloudTrail logs all reads
   - Monitor for suspicious access
```

### DDoS & Application Security

```
1. ✅ Enable Shield Advanced (if critical)
   - DDoS protection
   - DRT (24/7 support)
   - Cost protection

2. ✅ Enable WAF
   - Managed rules (OWASP top 10)
   - Rate limiting
   - IP allowlist/blocklist

3. ✅ Use CloudFront
   - DDoS protection included
   - Global edge caches
   - WAF integration

4. ✅ Regular patching
   - OS patches
   - Application patches
   - Dependency updates
```

### Access Control

```
1. ✅ IAM roles for services
   - EC2, Lambda, RDS
   - No hardcoded credentials
   - Automatic credential rotation

2. ✅ MFA for sensitive operations
   - KMS key deletion
   - Secrets rotation
   - IAM changes

3. ✅ Session Manager for server access
   - No SSH keys
   - IAM-based authentication
   - Audit trail (CloudTrail, logs)

4. ✅ Regular audits
   - Who has access to what?
   - Remove unused access
   - Compliance checks
```

---

## TROUBLESHOOTING

### KMS Issues

```
"User is not authorized to perform: kms:Decrypt"

Debugging:
1. Check IAM permissions
   - User needs kms:Decrypt action
   - Resource: KMS key ARN

2. Check KMS key policy
   - Key policy must allow principal
   - Use Principal: {"AWS": "arn:aws:iam::..."}

3. Check key state
   - aws kms describe-key --key-id alias/my-key
   - Key must be Enabled

4. Check key region
   - KMS key must be in same region as resource
```

### Parameter Store Access

```
"User: alice is not authorized to perform: ssm:GetParameter"

Debugging:
1. Check IAM permissions
   - Need ssm:GetParameter action
   - Resource: parameter ARN

2. Check parameter encryption
   - If SecureString: also need kms:Decrypt

3. Check parameter name
   - Verify exact name (case-sensitive)

4. Test access
   - aws ssm get-parameter --name /myapp/param
```

### WAF Not Blocking

```
Rule not blocking traffic:

Debugging:
1. Check rule priority
   - First matching rule wins
   - Reorder rules if needed

2. Check rule conditions
   - Does pattern match request?
   - Test with CloudWatch logs

3. Check action
   - "Count" = test (doesn't block)
   - "Block" = actually blocks

4. View sampled requests
   - aws wafv2 get-sampled-requests
   - See what requests are hitting WAF
```

### DDoS Mitigation

```
Under DDoS attack:

Response:
1. Contact AWS Support (Shield Advanced)
2. DRT will respond 24/7
3. Review attack metrics
4. Increase WAF capacity
5. Consider auto-scaling

CloudWatch metrics:
- AWS/DDoS: DDoSDetected (yes/no)
- AWS/WAFV2: BlockedRequests (count)
```

