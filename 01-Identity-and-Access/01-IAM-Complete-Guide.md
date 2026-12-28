# AWS IAM (Identity and Access Management) — Complete Guide

> **Notion tip:** Type /table of contents at the top of this page to get a clickable outline of all sections.

---

## FUNDAMENTAL CONCEPTS — WHAT IS IAM AND WHY IT EXISTS

### The Problem IAM Solves

```
Before IAM (traditional IT):
├─ One admin account shared by team ("root" password on a sticky note)
├─ All-or-nothing access (admin or nothing)
├─ No audit trail (who deleted the production database?)
├─ Credentials never expire (same SSH key for 5 years)
├─ Impossible to scale (100 developers × 50 servers = chaos)
└─ Revoking access = change every password everywhere

With IAM:
├─ Every person has their own identity (accountability)
├─ Granular permissions (read this bucket, not that one)
├─ Complete audit trail (CloudTrail logs every API call)
├─ Temporary credentials that auto-expire (STS)
├─ Centralized management (one place for all access control)
└─ Revoking access = disable one user/role, instant effect
```

### What IAM Actually Is

```
IAM is AWS's AUTHORIZATION AND AUTHENTICATION SYSTEM.
It is a GLOBAL service (not regional) — your IAM configuration
applies to ALL AWS regions simultaneously.

IAM answers three questions for every AWS API call:

Question 1: AUTHENTICATION — "Who are you?"
├─ Prove identity through credentials
├─ Methods: Password (console), Access Keys (CLI/API), 
│  Temporary tokens (STS), Federated login (SSO/SAML)
├─ MFA adds second factor (something you have)
└─ Failed authentication = request rejected immediately

Question 2: AUTHORIZATION — "Are you allowed to do this?"
├─ IAM evaluates ALL applicable policies
├─ Checks: Identity policies, resource policies, SCPs, boundaries
├─ Decision: ALLOW or DENY
├─ Default: DENY everything unless explicitly allowed
└─ Explicit deny ALWAYS overrides any allow

Question 3: AUDIT — "What did you do?"
├─ CloudTrail records every API call
├─ Who, what, when, from where, success/failure
├─ Retained for compliance and security investigation
└─ Cannot be disabled by IAM users (only root)

IAM is FREE — no charge for users, groups, roles, policies.
You pay only for the AWS resources they access.
```

### How IAM Fits in the AWS Security Model

```
AWS uses a "defense in depth" approach:

Layer 1: AWS Account boundary
├─ Each account is an isolation boundary
├─ Resources in Account A cannot access Account B by default
├─ AWS Organizations groups accounts
└─ SCPs set guardrails across all accounts

Layer 2: IAM (this service)
├─ Controls WHO can access resources within an account
├─ Controls WHAT actions they can perform
├─ Controls UNDER WHAT CONDITIONS they can act
└─ The primary access control mechanism

Layer 3: Resource-level controls
├─ S3 bucket policies, KMS key policies, SQS queue policies
├─ Control access on the RESOURCE side (not just the caller side)
├─ Can grant access to external accounts
└─ Work together with IAM policies

Layer 4: Network-level controls
├─ VPC, security groups, NACLs
├─ Control NETWORK access (which IPs/ports)
├─ Separate from IAM (IAM = API access, VPC = network access)
└─ Both must allow for access to work

Layer 5: Data-level controls
├─ Encryption (KMS), data classification
├─ Even with IAM access, encrypted data needs key access
└─ Defense: Compromised IAM ≠ compromised data

Exam principle: Security is CUMULATIVE
├─ IAM says "allowed" + VPC says "blocked" = BLOCKED
├─ IAM says "allowed" + KMS says "no key access" = CAN'T READ DATA
└─ Every layer must allow for the action to fully succeed
```

### Core Security Principles

```
Principle 1: Least Privilege
├─ Give MINIMUM permissions needed to do the job
├─ Start with zero, add only what's requested
├─ Review and reduce permissions regularly
├─ Tools: IAM Access Analyzer, CloudTrail analysis
└─ Example: "s3:GetObject" on specific bucket, not "s3:*" on "*"

Principle 2: Default Deny
├─ New user/role has ZERO permissions
├─ Must explicitly grant every action
├─ This is a WHITELIST model (allow what you specify)
├─ NOT a blacklist model (deny what you specify)
└─ Much safer: Forgetting to add = no access (safe failure)

Principle 3: Separation of Duties
├─ No single person should have unrestricted access
├─ Even admins should have boundaries
├─ Example: Dev can deploy code but can't modify IAM policies
├─ Example: Security can audit but can't modify infrastructure
└─ Prevents: One compromised account = total breach

Principle 4: Temporary over Permanent
├─ Prefer roles (temporary credentials) over users (permanent keys)
├─ Temporary credentials auto-expire (minutes to hours)
├─ Permanent access keys: Must be manually rotated, can be stolen
├─ Pattern: EC2 uses instance role, Lambda uses execution role
│  Humans use SSO/federated login — nobody needs permanent keys
└─ Exception: CI/CD service accounts (use keys with rotation)

Principle 5: Accountability
├─ Every action must be traceable to a specific identity
├─ No shared accounts (each person gets their own)
├─ CloudTrail records WHO did WHAT
├─ Without accountability: Can't investigate security incidents
└─ This is why root account should never be used for daily work
```

---

## CORE CONCEPTS

### Identity Types

```
AWS Account Root User:
├─ Full access to account
├─ Created with email + password
├─ Can't be deleted (can be disabled)
├─ Emergency use only
└─ ⚠️ Protect with MFA + strong password

IAM User:
├─ Represents a person or application
├─ Username + password (console)
├─ Access keys (programmatic)
├─ Can have inline + managed policies
└─ No permissions by default

IAM Role:
├─ Identity with permission policy
├─ No credentials (uses temporary tokens)
├─ Assumed by users, services, or other accounts
├─ Created for cross-account access
└─ No password/access keys (uses STS)

Service Principal:
├─ AWS service assuming role
├─ Example: Lambda, EC2, RDS
├─ Defined in trust policy
└─ Service can perform actions on your behalf
```

### Principals & Policies

```
Principal:
├─ AWS account
├─ IAM user
├─ IAM role
├─ AWS service
└─ Federated user (Google, AD, etc.)

Policy:
├─ Document with permissions (JSON)
├─ Attached to principal or resource
├─ Array of statements
└─ Each statement: Effect, Action, Resource, Condition

Access Key:
├─ Access Key ID (like username)
├─ Secret Access Key (like password)
├─ For programmatic access (CLI, SDK, APIs)
└─ Can rotate, disable, delete

Temporary Credentials (from STS):
├─ Access Key ID
├─ Secret Access Key
├─ Session Token (proves temporary)
├─ Expiration (1 hour - 12 hours)
└─ Used for cross-account, federated, MFA
```

---

## USERS & CREDENTIALS

### Creating IAM User

```bash
# Create user
aws iam create-user --user-name alice

# Create access keys (programmatic access)
aws iam create-access-key --user-name alice
# Output:
# AccessKeyId: AKIAIOSFODNN7EXAMPLE
# SecretAccessKey: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY

# Enable console login (create password)
aws iam create-login-profile --user-name alice --password MyPassword123!

# Add MFA device
aws iam enable-mfa-device \
  --user-name alice \
  --serial-number arn:aws:iam::ACCOUNT:mfa/alice \
  --authentication-code1 123456 \
  --authentication-code2 654321
```

### Access Keys Management

```bash
# List access keys for user
aws iam list-access-keys --user-name alice

# Deactivate access key (don't delete yet)
aws iam update-access-key \
  --user-name alice \
  --access-key-id AKIAIOSFODNN7EXAMPLE \
  --status Inactive

# Create new key
aws iam create-access-key --user-name alice

# Wait 24 hours to ensure all apps updated

# Delete old key
aws iam delete-access-key \
  --user-name alice \
  --access-key-id AKIAIOSFODNN7EXAMPLE

# KEY ROTATION: Create new key → Update apps → Deactivate → Delete
```

### Password Policy

```bash
# Enforce strong passwords
aws iam update-account-password-policy \
  --minimum-password-length 14 \
  --require-symbols \
  --require-numbers \
  --require-uppercase-characters \
  --require-lowercase-characters \
  --allow-users-to-change-password \
  --expire-passwords \
  --max-password-age 90 \
  --password-reuse-prevention 24 \
  --hard-expiry false
```

---

## GROUPS & POLICIES

### IAM Groups

```
Group:
├─ Collection of IAM users
├─ Permissions inherited by all members
├─ No credentials (not a principal)
├─ Used for permission management
└─ Example: Developers, QA, Finance

Benefits:
✅ Easier management (add/remove users)
✅ Consistent permissions
✅ Audit trail (who's in group)
```

**Setup**:
```bash
# Create group
aws iam create-group --group-name developers

# Add user to group
aws iam add-user-to-group --group-name developers --user-name alice

# Attach policy to group (all users inherit)
aws iam attach-group-policy \
  --group-name developers \
  --policy-arn arn:aws:iam::aws:policy/PowerUserAccess

# List group members
aws iam get-group --group-name developers
```

### Policy Types

```
Managed Policy (AWS-managed or customer-managed):
├─ Standalone policy with ARN
├─ Can be attached to users/groups/roles
├─ Versioning (rollback)
├─ Reusable across multiple users
└─ Recommended approach

Inline Policy (deprecated):
├─ Directly embedded in user/group/role
├─ No ARN, no versioning
├─ One-to-one relationship
├─ Hard to manage
└─ ❌ Avoid (use managed instead)

Resource-based Policy:
├─ Attached to resource (S3 bucket, SQS queue, etc.)
├─ Defines who can access resource
├─ Example: S3 bucket policy, Lambda trust policy
└─ "Principal" field specifies who
```

### Policy Structure

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadS3Bucket",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::my-bucket",
        "arn:aws:s3:::my-bucket/*"
      ],
      "Condition": {
        "IpAddress": {
          "aws:SourceIp": "203.0.113.0/24"
        }
      }
    },
    {
      "Sid": "DenyDeleteBucket",
      "Effect": "Deny",
      "Action": [
        "s3:DeleteBucket",
        "s3:DeleteBucketPolicy"
      ],
      "Resource": "arn:aws:s3:::my-bucket"
    }
  ]
}
```

**Components**:
```
Version: "2012-10-17"
└─ Policy language version (only valid version)

Statement: [
  Effect: "Allow" or "Deny"
  └─ Allow or deny (explicit deny overrides allow)
  
  Action: "service:action"
  ├─ What operation (s3:GetObject, ec2:RunInstances)
  ├─ Can use wildcards (s3:*)
  └─ Multiple actions in array
  
  Resource: "arn:..."
  ├─ What resource (S3 bucket, EC2 instance)
  ├─ Can use wildcards (arn:aws:s3:::*)
  └─ Multiple resources in array
  
  Principal: "AWS arn:..."
  ├─ Who (only in resource-based or STS policies)
  ├─ Example: arn:aws:iam::123456789012:user/alice
  └─ Can use wildcards ("*")
  
  Condition: {...}
  ├─ When (IP, time, MFA, etc.)
  ├─ Optional
  └─ Complex boolean logic
]
```

### Creating Custom Policy

```bash
# Create policy
aws iam create-policy \
  --policy-name S3ReadOnly \
  --policy-document file://s3-read-only.json

# Attach to user
aws iam attach-user-policy \
  --user-name alice \
  --policy-arn arn:aws:iam::ACCOUNT:policy/S3ReadOnly

# Attach to group
aws iam attach-group-policy \
  --group-name developers \
  --policy-arn arn:aws:iam::ACCOUNT:policy/S3ReadOnly

# Create new version (keep up to 5)
aws iam create-policy-version \
  --policy-arn arn:aws:iam::ACCOUNT:policy/S3ReadOnly \
  --policy-document file://s3-read-write.json \
  --set-as-default

# List versions
aws iam list-policy-versions --policy-arn arn:aws:iam::ACCOUNT:policy/S3ReadOnly
```

---

## ROLES & TRUST POLICIES

### What is a Role?

```
Role:
├─ Identity for temporary access (no credentials)
├─ Has permission policy (what it can do)
├─ Has trust policy (who can assume it)
├─ Returns temporary credentials via STS
├─ Session duration: 1 hour - 12 hours
└─ Perfect for: EC2, Lambda, cross-account, federated

Example: EC2 needs to read S3
1. Create role with S3 read permissions
2. EC2 instance assumes role
3. EC2 gets temporary credentials automatically
4. EC2 can read S3 without storing secrets
```

### Creating Role

```bash
# Create role (trust policy - who can assume)
aws iam create-role \
  --role-name EC2S3Access \
  --assume-role-policy-document file://trust-policy.json

# trust-policy.json:
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}

# Attach permission policy (what it can do)
aws iam attach-role-policy \
  --role-name EC2S3Access \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

# Create instance profile (attach role to EC2)
aws iam create-instance-profile --instance-profile-name EC2S3Profile

# Add role to instance profile
aws iam add-role-to-instance-profile \
  --instance-profile-name EC2S3Profile \
  --role-name EC2S3Access

# Launch EC2 with instance profile
aws ec2 run-instances \
  --image-id ami-1234567 \
  --instance-type t3.micro \
  --iam-instance-profile Name=EC2S3Profile
```

### Trust Policy Deep Dive

```
Trust policy (assume role policy):
├─ Resource-based policy
├─ Attached to role
├─ Specifies who can assume role
├─ Principal field says "who"
└─ Action is sts:AssumeRole

Example 1: EC2 instance
"Principal": {"Service": "ec2.amazonaws.com"}
└─ Any EC2 instance can assume

Example 2: Specific IAM user
"Principal": {"AWS": "arn:aws:iam::123456789012:user/alice"}
└─ Only alice can assume

Example 3: Cross-account
"Principal": {"AWS": "arn:aws:iam::OTHER-ACCOUNT:root"}
└─ Any user in OTHER-ACCOUNT can assume

Example 4: External identity provider (federated)
"Principal": {"Federated": "arn:aws:iam::123456789012:saml-provider/ExampleProvider"}
└─ External users authenticated via SAML/OIDC can assume

Example 5: Service with conditions
{
  "Effect": "Allow",
  "Principal": {"Service": "lambda.amazonaws.com"},
  "Action": "sts:AssumeRole",
  "Condition": {
    "StringEquals": {"aws:SourceAccount": "123456789012"}
  }
}
└─ Only Lambda in this account can assume
```

### Assume Role

```bash
# User assumes role (get temporary credentials)
aws sts assume-role \
  --role-arn arn:aws:iam::123456789012:role/CrossAccountAccess \
  --role-session-name alice-session

# Output:
{
  "Credentials": {
    "AccessKeyId": "ASIAIEXAMPLE",
    "SecretAccessKey": "...",
    "SessionToken": "FwoGZXI...",
    "Expiration": "2024-11-02T11:15:00Z"
  }
}

# Use temporary credentials
export AWS_ACCESS_KEY_ID=ASIAIEXAMPLE
export AWS_SECRET_ACCESS_KEY=...
export AWS_SESSION_TOKEN=FwoGZXI...

# Now can access resources allowed by role
aws s3 ls
```

---

## STS (SECURITY TOKEN SERVICE)

### STS Operations

```
AssumeRole:
├─ Long-term principal assumes role
├─ Get temporary credentials
├─ Used for cross-account access
└─ Session duration: 1-12 hours

AssumeRoleWithWebIdentity:
├─ Web application user (Google, Facebook, Cognito)
├─ No AWS credentials needed
├─ Get temporary AWS credentials
└─ User federation

AssumeRoleWithSAML:
├─ Corporate SAML user (Active Directory, Okta)
├─ SAML assertion exchanged for AWS credentials
├─ Enterprise SSO
└─ User federation

GetSessionToken:
├─ Add MFA to existing credentials
├─ User provides MFA code
├─ Get temporary credentials with MFA proof
└─ Used for sensitive operations (delete, etc.)

GetCallerIdentity:
├─ Identify current principal
├─ Returns: Account, UserId, Arn
└─ Used for debugging/testing

DecodeAuthorizationMessage:
├─ Decode encoded error message
├─ Full details of authorization failure
└─ Debugging access denied errors
```

### GetSessionToken (MFA Access)

```python
import boto3
from datetime import datetime, timedelta

sts = boto3.client('sts')

# Get session token with MFA
response = sts.get_session_token(
    DurationSeconds=3600,  # 1 hour
    SerialNumber='arn:aws:iam::ACCOUNT:mfa/alice',
    TokenCode='123456'  # 6-digit MFA code
)

# Use temporary credentials for sensitive operations
temp_credentials = response['Credentials']

# Create session with temp credentials
session = boto3.Session(
    aws_access_key_id=temp_credentials['AccessKeyId'],
    aws_secret_access_key=temp_credentials['SecretAccessKey'],
    aws_session_token=temp_credentials['SessionToken']
)

# Now can perform MFA-protected operations
iam = session.client('iam')
iam.delete_user(UserName='bob')  # Requires MFA
```

---

## POLICY EVALUATION LOGIC

### Access Decision Flow (Comprehensive Theory)

```
CRITICAL: Policy evaluation is NOT sequential. ALL applicable policies 
are evaluated simultaneously BEFORE the final decision.

Decision priority (highest to lowest):

1. EXPLICIT DENY (Ultimate Veto)
   ├─ Even one explicit deny anywhere = DENY
   ├─ Cannot be overridden by other ALLOW statements
   ├─ Used for security boundaries
   └─ Example: Root account creates deny policy to prevent accidental deletion

2. SCPs (Service Control Policies) - Account Level
   ├─ Applied at organization level
   ├─ Acts as permission boundary for entire account
   ├─ Can only restrict, not grant permissions
   ├─ If SCP denies → DENY (even if IAM allows)
   └─ Organizational guardrails (compliance, cost control)

3. PERMISSIONS BOUNDARY - Identity Level
   ├─ Maximum permissions an identity can have
   ├─ Even if granted higher permissions, boundary is ceiling
   ├─ Commonly used for delegating access
   └─ Example: Admin sets boundary allowing only s3:* and ec2:Describe*

4. IDENTITY-BASED POLICIES
   ├─ Attached to user/group/role (what CAN they do)
   ├─ Allow statements grant permissions
   ├─ Multiple allows = union of permissions
   └─ This is where most permissions live

5. RESOURCE-BASED POLICIES
   ├─ Attached to resource (S3 bucket, SQS queue)
   ├─ Who CAN access this resource?
   ├─ Principal must be specified (AWS account, user, role)
   └─ Resource-based is requirement for cross-account access

6. STS SESSION POLICIES (Temporary Narrowing)
   ├─ Applied during AssumeRole
   ├─ Narrows permissions further (session policy ∩ role policy)
   ├─ Used when delegating with time-limited access
   └─ Example: AssumeRole for 1 hour with read-only access

Final Decision Logic:
IF ANY policy = Explicit Deny → DENY (STOP HERE)
ELSE IF Identity-based = Allow AND Resource-based = Allow → ALLOW
ELSE → DENY (default deny, most restrictive)
```

### Policy Evaluation Examples (Deep Dive)

```
Example 1: Cross-account S3 access (resource-based required)

Account A (Alice):
├─ Alice is IAM user
├─ Has policy: s3:GetObject on arn:aws:s3:::bucket-b/*
└─ But bucket is in Account B!

Result: DENY (resource-based policy in Account B prevents access)

For this to work:
├─ Account A: Alice needs s3:GetObject permission ✓
├─ Account B: Bucket policy must allow Account A ✓
└─ Both must ALLOW for access to work

Bucket policy in Account B:
{
  "Principal": {"AWS": "arn:aws:iam::ACCOUNT-A:user/alice"},
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::bucket-b/*"
}
```

```
Example 2: Deny overrides Allow (explicit deny wins)

User has:
├─ Identity policy: s3:* (all S3 permissions)
├─ But department policy: Explicit Deny on s3:DeleteBucket
└─ User tries: DeleteBucket

Result: DENY (explicit deny always wins)

Security model: Can say "absolutely not" at any level
```

```
Example 3: Session policy narrowing (assume-role)

Role policy allows:
├─ s3:GetObject, s3:PutObject, s3:DeleteObject

AssumeRole with session policy:
├─ {"Action": "s3:GetObject", "Resource": "*"}
└─ User gets: s3:GetObject ONLY (intersection)

Result: Session has LEAST of (role policy, session policy)
```

```
Example 4: Permissions boundary (delegation pattern)

Manager creates junior developer account:
├─ Identity policy: s3:*, ec2:*, lambda:*
├─ Permissions boundary: s3:GetObject, s3:PutObject, ec2:Describe*
├─ Effective permissions: s3:GetObject, s3:PutObject, ec2:Describe* (intersection)
└─ Boundary acts as ceiling — identity policy CANNOT exceed boundary

Manager creates senior developer account:
├─ Identity policy: s3:*, ec2:*, lambda:*, rds:*
├─ Permissions boundary: s3:*, ec2:*, lambda:*, rds:Read*
├─ Effective permissions: s3:*, ec2:*, lambda:*, rds:Read* (intersection)
└─ Note: Boundary limits RDS to read-only even though policy grants full

KEY RULE: Effective = Identity-policy ∩ Boundary
├─ Boundary NEVER grants permissions — it only restricts
├─ If action not in boundary → denied even if identity allows
└─ Boundaries don't affect resource-based policies on the resource itself
```

**Decision matrix (exhaustive)**:
```
Explicit   | SCP    | Boundary | Identity | Resource | Result
Deny       | Allow  | Allow    | Allow    | Allow    |
─────────────────────────────────────────────────────────
   Yes     |   X    |    X     |    X     |    X     | DENY ← Explicit deny always wins
   No      | Deny   |    X     |    X     |    X     | DENY ← SCP denies
   No      | Allow  |   Deny   |    X     |    X     | DENY ← Boundary limits exceeded
   No      | Allow  |  Allow   |   Deny   |    X     | DENY ← Identity-based denies
   No      | Allow  |  Allow   |  Allow   |   Deny   | DENY ← Resource-based denies
   No      | Allow  |  Allow   |  Allow   |  Allow   | ALLOW ← All allow
   No      | Allow  |  Allow   |  Allow   |    -     | ALLOW ← Same-account: identity allow is sufficient
   No      |   -    |    -     |    -     |  Allow   | ALLOW ← Resource-based alone can grant (same-account)

SAME-ACCOUNT: Identity-based OR Resource-based allow is sufficient
CROSS-ACCOUNT: Identity-based AND Resource-based = BOTH required

This distinction is a top exam trap:
├─ Same-account S3 access: IAM policy alone works (no bucket policy needed)
├─ Cross-account S3 access: BOTH IAM policy in source + bucket policy on target
└─ Exception: resource-based policy with explicit Principal can grant same-account
```

### Condition Keys

```
aws:username
└─ IAM user name

aws:userid
└─ AWS account ID

aws:SourceIp
└─ Request source IP

aws:CurrentTime
└─ Request timestamp (time-based access)

aws:SecureTransport
└─ Is connection HTTPS? (enforce encryption)

aws:MFAPresent
└─ Did user provide MFA?

ec2:InstanceType
└─ EC2 instance type (t3.micro allowed, c5.large denied)

s3:object-tags
└─ S3 object tags

aws:PrincipalOrgID
└─ Organization ID (cross-account)

Custom tags
└─ Any custom condition
```

**Example conditions**:
```json
{
  "Condition": {
    "Bool": {
      "aws:SecureTransport": "true"
    }
  }
}
// Only HTTPS allowed

{
  "Condition": {
    "IpAddress": {
      "aws:SourceIp": ["203.0.113.0/24", "198.51.100.0/24"]
    }
  }
}
// Only specific IP ranges

{
  "Condition": {
    "StringEquals": {
      "aws:username": ["alice", "bob"]
    }
  }
}
// Only specific users

{
  "Condition": {
    "DateGreaterThan": {
      "aws:CurrentTime": "2024-11-01T00:00:00Z"
    },
    "DateLessThan": {
      "aws:CurrentTime": "2024-11-30T23:59:59Z"
    }
  }
}
// Only during November 2024

{
  "Condition": {
    "Bool": {
      "aws:MFAPresent": "true"
    }
  }
}
// Require MFA
```

---

## MFA & CONDITIONAL ACCESS

### MFA Types

```
Virtual MFA device:
├─ App on phone (Google Authenticator, Authy)
├─ Time-based OTP (6-digit code)
├─ No hardware needed
└─ Free

U2F Security Key:
├─ Hardware device (YubiKey)
├─ Physical key required
├─ Stronger than virtual
└─ ~$20-50 per key

SMS (discouraged):
├─ Text message with code
├─ Less secure (SIM swap attacks)
└─ Deprecated for new users

Hardware MFA:
├─ USB device or smart card
├─ Enterprise use
```

### Enforcing MFA

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowAllUnlessMFAIsRequired",
      "Effect": "Allow",
      "Action": "iam:*",
      "Resource": "*"
    },
    {
      "Sid": "DenyIamChangesWithoutMFA",
      "Effect": "Deny",
      "Action": [
        "iam:CreateAccessKey",
        "iam:DeleteAccessKey",
        "iam:UpdateAccessKey",
        "iam:AttachUserPolicy",
        "iam:PutUserPolicy",
        "iam:DeleteUserPolicy"
      ],
      "Resource": "*",
      "Condition": {
        "BoolIfExists": {
          "aws:MultiFactorAuthPresent": "false"
        }
      }
    }
  ]
}
```

---

## CROSS-ACCOUNT ACCESS

### Scenario: Account A Accessing Account B

```
Account A (Source):
├─ Alice (IAM user)
└─ Wants to access S3 in Account B

Account B (Target):
├─ S3 bucket (data)
└─ Role that allows S3 access

Setup:
1. Create role in Account B
2. Set trust policy (Account A can assume)
3. Attach S3 permissions to role
4. Alice in Account A assumes role
5. Alice gets temporary credentials
6. Alice can access S3
```

**Implementation**:
```bash
# In Account B: Create role
aws iam create-role \
  --role-name CrossAccountS3Access \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::ACCOUNT-A:user/alice"
      },
      "Action": "sts:AssumeRole"
    }]
  }'

# Attach S3 policy
aws iam attach-role-policy \
  --role-name CrossAccountS3Access \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess

# In Account A: Alice assumes role
aws sts assume-role \
  --role-arn arn:aws:iam::ACCOUNT-B:role/CrossAccountS3Access \
  --role-session-name alice-b-session

# Use temporary credentials
export AWS_ACCESS_KEY_ID=...
export AWS_SECRET_ACCESS_KEY=...
export AWS_SESSION_TOKEN=...

# Now Alice can access Account B resources
aws s3 ls --region us-east-1
```

---

## AWS CONTROL TOWER & LANDING ZONE (SAP Critical)

### What Is Control Tower

```
Control Tower = Automated setup and governance for multi-account AWS

Problem it solves:
├─ Company needs 50+ AWS accounts (dev, staging, prod per team)
├─ Each needs: Logging, security baseline, guardrails, networking
├─ Doing this manually: Weeks per account, inconsistent
├─ Control Tower: Automated, consistent, governed

What it does:
├─ Landing Zone: Pre-configured multi-account environment
│  ├─ Management account (billing, Organizations)
│  ├─ Log Archive account (centralized CloudTrail, Config logs)
│  ├─ Audit account (security team access to all accounts)
│  └─ Sandbox/Workload accounts (team-specific)
├─ Guardrails (now called Controls):
│  ├─ Preventive: SCPs that block disallowed actions
│  │  └─ Example: "Deny creation of resources outside allowed regions"
│  ├─ Detective: Config rules that detect violations
│  │  └─ Example: "Alert if S3 bucket is public"
│  └─ Proactive: CloudFormation hooks that check before deployment
├─ Account Factory: Self-service account creation
│  ├─ Pre-configured VPC, IAM roles, logging
│  ├─ Consistent baseline across all new accounts
│  └─ Uses Service Catalog under the hood
└─ Dashboard: See compliance status across all accounts

Exam scenario: "Company setting up multi-account AWS environment"
├─ Answer: AWS Control Tower
├─ NOT: Manually create accounts and configure each one
├─ NOT: Just Organizations (Control Tower adds the automation layer)

Exam scenario: "Need to ensure no account can disable CloudTrail"
├─ Answer: Control Tower preventive guardrail (SCP)
├─ Applied at OU level → affects all accounts in that OU
```

### AWS Service Catalog

```
Service Catalog = Curated portfolio of approved AWS resources

Problem it solves:
├─ Developer wants to launch an EC2 instance
├─ What AMI? What instance type? What security group? What IAM role?
├─ Without governance: Everyone does it differently, security gaps
├─ With Service Catalog: "Here's the approved EC2 configuration, launch this"

How it works:
├─ Admin creates Products (CloudFormation templates)
│  ├─ "Approved Web Server" = t3.medium, specific AMI, security group
│  ├─ "Approved RDS Database" = encrypted, Multi-AZ, specific VPC
│  └─ "Approved S3 Bucket" = encrypted, versioned, Block Public Access
├─ Admin groups products into Portfolios
│  ├─ "Developer Tools" portfolio
│  ├─ "Database" portfolio
│  └─ Assign portfolios to IAM groups (who can launch what)
├─ Users launch products via Service Catalog
│  ├─ No CloudFormation knowledge needed
│  ├─ Parameters pre-defined or constrained
│  ├─ Governance: Only approved configurations available
│  └─ Cost tracking: Tag-based per product
└─ Versioning: Update products, users get new version

Exam scenario: "Allow developers to provision resources without full AWS access"
├─ Answer: Service Catalog
├─ Developers get Service Catalog access, NOT direct CloudFormation
├─ They can only launch pre-approved products
└─ Governance maintained, self-service enabled
```

---

## AWS DIRECTORY SERVICE (SAP — Corporate Identity)

```
What: Managed Microsoft Active Directory in AWS

Problem: Company uses Active Directory on-premises for user management.
Moving to AWS — how do employees log into AWS resources?

Three options:

1. AWS Managed Microsoft AD
   ├─ Full Microsoft AD running in AWS (managed by AWS)
   ├─ Trust relationship with on-prem AD (users can log in with corp credentials)
   ├─ Supports: Group Policy, MFA, LDAP, Kerberos
   ├─ Use for: Enterprise with existing AD, need AD-aware apps in AWS
   ├─ HA: Multi-AZ (minimum 2 domain controllers)
   ├─ Cost: $72-432/month depending on size
   └─ Exam signal: "Microsoft AD", "Group Policy", "trust with on-prem AD"

2. AD Connector
   ├─ PROXY to your on-premises AD (not a directory itself)
   ├─ Redirects auth requests to on-prem AD over VPN/Direct Connect
   ├─ No data stored in AWS (just a relay)
   ├─ Use for: Use existing on-prem AD, don't want to replicate
   ├─ Requires: VPN or Direct Connect to on-prem
   ├─ Cost: $36-108/month
   └─ Exam signal: "Use existing on-prem AD without replication"

3. Simple AD
   ├─ Samba-based directory (NOT Microsoft AD)
   ├─ Basic AD features (users, groups, policies)
   ├─ No trust relationships with other ADs
   ├─ Use for: Small organizations, simple needs, cheapest option
   ├─ Cost: $36-108/month
   └─ Exam signal: "Small company, basic directory, lowest cost"

Decision:
├─ "Existing on-prem AD, need trust" → AWS Managed Microsoft AD
├─ "Existing on-prem AD, just proxy auth" → AD Connector
├─ "No existing AD, need basic directory" → Simple AD
├─ "SSO to AWS Console for employees" → IAM Identity Center + directory
└─ "End-user app authentication" → Cognito (NOT Directory Service)
```

---

## AWS RESOURCE ACCESS MANAGER (RAM — SAP)

```
What: Share AWS resources across accounts WITHOUT cross-account roles

Problem: Account A has a Transit Gateway. Accounts B, C, D need to use it.
├─ Without RAM: Complex cross-account IAM roles for each resource
├─ With RAM: Share the resource directly, other accounts use it natively

Resources you can share:
├─ Transit Gateways (most common exam scenario)
├─ VPC Subnets (share subnet, other account launches EC2 in it)
├─ Route53 Resolver Rules
├─ License Manager configurations
├─ Aurora DB clusters (cross-account clones)
├─ CodeBuild projects
├─ Outposts
└─ Many more (100+ resource types)

How it works:
├─ Account A creates resource share in RAM
├─ Specifies: Resource + Target (account ID or Organization OU)
├─ Target account accepts the share (or auto-accept within Organization)
├─ Target account sees resource as if it were their own
└─ No data copying (single resource, shared access)

Exam scenario: "Share VPC subnet across accounts in Organization"
├─ Answer: RAM (share subnet)
├─ Other accounts can launch EC2 in shared subnet
├─ Centralized networking, decentralized compute
├─ NOT: VPC Peering (doesn't share subnets, just connectivity)

Exam scenario: "One Transit Gateway for entire Organization"
├─ Answer: Create TGW in networking account, share via RAM
├─ All accounts attach their VPCs to shared TGW
├─ Centralized network management
└─ Cost: TGW owner pays, attachment costs can be shared
```

---

## BEST PRACTICES & SECURITY

### Authentication Security

```
1. ✅ Protect root account
   - Use strong password
   - Enable MFA (hardware key recommended)
   - No access keys
   - Emergency use only

2. ✅ Create IAM users
   - One user per person
   - No shared credentials

3. ✅ Enable MFA
   - Console access: MFA required
   - Programmatic: MFA for sensitive operations

4. ✅ Rotate access keys
   - Every 90 days
   - Create new before deleting old
   - Automated rotation recommended

5. ✅ Strong passwords
   - 14+ characters
   - Symbols, numbers, upper + lowercase
   - No dictionary words
```

### Authorization Best Practices

```
1. ✅ Least privilege
   - Start with no permissions
   - Add only what's needed
   - No wildcard (*) actions/resources

2. ✅ Use roles, not users for services
   - EC2, Lambda, RDS → role (temporary credentials)
   - Humans → user (long-term credentials)

3. ✅ Managed policies over inline
   - Reusable
   - Versioning
   - Easier audit

4. ✅ Use groups for organization
   - All developers in "developers" group
   - All finance in "finance" group
   - Easier to manage

5. ✅ Regular audits
   - Who has what permissions?
   - Are they still needed?
   - Remove unused users/policies

6. ✅ Use conditions
   - Restrict by IP, time, MFA
   - Source encryption (HTTPS only)
   - Account-level isolation
```

### Password & Key Security

```
1. ✅ Store credentials securely
   - AWS Secrets Manager (rotate automatically)
   - Systems Manager Parameter Store
   - NOT in code, NOT in git

2. ✅ Rotate credentials
   - Access keys: 90 days
   - Database passwords: 30 days
   - API keys: 180 days

3. ✅ Scan code for exposed secrets
   - GitGuardian
   - Snyk
   - TruffleHog

4. ✅ Use environment variables
   - NOT hardcoded in code
   - CI/CD secrets management

5. ✅ Temporary credentials preferred
   - STS AssumeRole
   - Shorter expiration (1 hour ideal)
   - Can't be reused after expiration
```

---

## PRACTICAL EXAMPLES

### Example 1: Developer Access

```bash
# Create developer group
aws iam create-group --group-name developers

# Attach policy (can read EC2, RDS, S3)
aws iam attach-group-policy \
  --group-name developers \
  --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess

# Create custom policy (deny prod delete)
aws iam create-policy \
  --policy-name DenyProdDelete \
  --policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Deny",
      "Action": [
        "ec2:TerminateInstances",
        "rds:DeleteDBInstance",
        "s3:DeleteBucket"
      ],
      "Resource": "arn:aws:*:*:*:*:*prod*"
    }]
  }'

# Attach deny policy (most restrictive)
aws iam attach-group-policy \
  --group-name developers \
  --policy-arn arn:aws:iam::ACCOUNT:policy/DenyProdDelete

# Add user to group
aws iam add-user-to-group --group-name developers --user-name alice

# Result: Alice can read everything, but can't delete prod resources
```

### Example 2: Lambda Service Role

```bash
# Lambda needs to write logs to CloudWatch + read from S3

# 1. Create trust policy
trust-policy.json:
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"Service": "lambda.amazonaws.com"},
    "Action": "sts:AssumeRole"
  }]
}

# 2. Create role
aws iam create-role \
  --role-name LambdaS3CloudWatchRole \
  --assume-role-policy-document file://trust-policy.json

# 3. Attach policies
aws iam attach-role-policy \
  --role-name LambdaS3CloudWatchRole \
  --policy-arn arn:aws:iam::aws:policy/CloudWatchLogsFullAccess

aws iam attach-role-policy \
  --role-name LambdaS3CloudWatchRole \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

# 4. Create Lambda function with role
aws lambda create-function \
  --function-name my-processor \
  --role arn:aws:iam::ACCOUNT:role/LambdaS3CloudWatchRole \
  --runtime python3.9 \
  --handler index.handler \
  --zip-file fileb://function.zip

# Result: Lambda can write logs and read S3, no hardcoded credentials
```

### Example 3: Contractor Cross-Account Access

```
Scenario: Contractor needs to access QA environment in separate account

Account A (Contractor):
├─ Bob (contractor user)

Account B (Company, QA):
├─ QA resources (RDS, S3, EC2)
└─ CrossAccountQAAccess role

Setup:
```bash
# In Account B: Create role for contractor
aws iam create-role \
  --role-name CrossAccountQAAccess \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::ACCOUNT-A:user/bob"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "sts:ExternalId": "secret-external-id"
        }
      }
    }]
  }'

# Attach QA-only permissions
aws iam attach-role-policy \
  --role-name CrossAccountQAAccess \
  --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess

# In Account A: Bob assumes role
aws sts assume-role \
  --role-arn arn:aws:iam::ACCOUNT-B:role/CrossAccountQAAccess \
  --role-session-name bob-qa-session \
  --external-id secret-external-id

# Benefits:
# ✅ Bob can't access Account A prod
# ✅ Bob can't access Account B prod (only QA)
# ✅ ExternalId prevents confused deputy problem
# ✅ Can revoke access by deleting role
```

### Example 4: Enforce HTTPS & MFA

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowIfHTTPSAndMFA",
      "Effect": "Allow",
      "Action": "s3:*",
      "Resource": "*",
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "true",
          "aws:MultiFactorAuthPresent": "true"
        }
      }
    },
    {
      "Sid": "DenyIfInsecure",
      "Effect": "Deny",
      "Action": "s3:*",
      "Resource": "*",
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false"
        }
      }
    }
  ]
}
```

---

## TROUBLESHOOTING

### Access Denied Errors

```
Error: User is not authorized to perform: iam:GetUser
on resource: arn:aws:iam::123456789012:user/alice

Debugging:
1. Get caller identity
   aws sts get-caller-identity
   → Verify you're the right user/role

2. Decode authorization message
   aws sts decode-authorization-message \
     --encoded-message <error-message>
   → See why access was denied

3. Check policies attached
   aws iam list-user-policies --user-name alice
   → User policy
   
   aws iam list-groups-for-user --user-name alice
   → Group policies

4. Check inline policies
   aws iam get-user-policy --user-name alice --policy-name <name>

5. Use IAM Policy Simulator
   aws iam simulate-custom-policy \
     --policy-input-list file://policy.json \
     --action-names iam:GetUser \
     --resource-arns arn:aws:iam::123456789012:user/alice
   → Simulates policy evaluation
```

### Cannot Assume Role

```
Error: User: alice is not authorized to perform: sts:AssumeRole

Debugging:
1. Check user has permission to assume role
   aws iam get-user-policy --user-name alice --policy-name S3RoleAccess
   → Should include "sts:AssumeRole" action

2. Check role trust policy
   aws iam get-role --role-name MyRole
   → Principal should include user ARN or wildcard

3. Check role ExternalId if required
   aws sts assume-role \
     --role-arn arn:aws:iam::ACCOUNT:role/MyRole \
     --role-session-name test \
     --external-id correct-external-id

4. Check if principal can assume (cross-account)
   User ARN must be in role's trust policy
   OR role allows "*" principal (risky)
```

### MFA Issues

```
Error: User must provide valid MFA

Solutions:
1. Register MFA device
   aws iam enable-mfa-device \
     --user-name alice \
     --serial-number arn:aws:iam::ACCOUNT:mfa/alice \
     --authentication-code1 123456 \
     --authentication-code2 654321

2. Get new session token with MFA
   aws sts get-session-token \
     --serial-number arn:aws:iam::ACCOUNT:mfa/alice \
     --token-code 123456

3. Use temporary credentials
   export AWS_ACCESS_KEY_ID=...
   export AWS_SECRET_ACCESS_KEY=...
   export AWS_SESSION_TOKEN=...
```

### Credential Rotation Issues

```
After rotating access keys, app fails:

Debugging:
1. Check old key not deleted (wait 24 hours)
   aws iam list-access-keys --user-name alice

2. Verify new key configured
   aws configure --profile alice
   → Enter new access key ID & secret

3. Test new credentials
   aws sts get-caller-identity --profile alice

4. Update all apps
   ❌ Don't delete old key until all apps updated

5. Deactivate old key
   aws iam update-access-key \
     --user-name alice \
     --access-key-id OLD-KEY \
     --status Inactive

6. Delete after 24 hours
   aws iam delete-access-key \
     --user-name alice \
     --access-key-id OLD-KEY
```

---

## IAM Tools & Utilities

### Access Analyzer

```
Analyzes resource-based policies:
├─ Find publicly accessible resources
├─ Find cross-account access
├─ Unused permissions
└─ Compliance monitoring
```

**Usage**:
```bash
# Create analyzer
aws accessanalyzer create-analyzer \
  --analyzer-name my-analyzer \
  --type ACCOUNT

# Validate policy
aws accessanalyzer validate-policy \
  --policy-document file://policy.json \
  --policy-type IDENTITY_POLICY

# Check what's public
aws accessanalyzer list-findings \
  --analyzer-arn arn:aws:access-analyzer:us-east-1:ACCOUNT:analyzer/my-analyzer
```

### IAM Policy Simulator

```
Test policies before applying:
├─ Simulate permission evaluation
├─ Check multiple actions
├─ Test conditions
└─ No risk (dry-run)
```

**Usage**:
```bash
aws iam simulate-custom-policy \
  --policy-input-list file://policy.json \
  --action-names s3:GetObject s3:PutObject \
  --resource-arns arn:aws:s3:::my-bucket/*

# Output:
# EvaluationResults: [
#   {EvalActionName: s3:GetObject, EvalDecision: allowed},
#   {EvalActionName: s3:PutObject, EvalDecision: denied}
# ]
```

### AWS IAM Identity Center (SSO)

```
Centralized access management:
├─ Single sign-on
├─ Federation (AD, Okta, Entra)
├─ Multi-account access
├─ Permission sets (policies)
└─ Easier than managing users per account
```

---

## TRUST RELATIONSHIPS & DELEGATION PATTERNS (Advanced Theory)

### Trust Relationship Mechanics

```
Trust Policy = "Who can assume this role?"

CRITICAL CONCEPT: Trust policy is completely separate from permissions
├─ Trust policy answers: "WHO can use this role?"
├─ Permissions policy answers: "WHAT can they do with it?"
├─ BOTH must ALLOW for role assumption to work

Trust policy structure:
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"Service": "ec2.amazonaws.com"},  ← WHO
    "Action": "sts:AssumeRole"                      ← WHAT (always AssumeRole)
  }]
}

Pattern: Role for EC2 service
├─ EC2 instance calls: AssumeRole → Returns temporary credentials
├─ Instance now has role permissions
├─ No persistent credentials needed (secure!)
└─ Credentials auto-refresh before expiry
```

### Trust Relationship Patterns (Deep Dive)

```
Pattern 1: Service Trust (Most Common)
Trust policy: "Lambda service can assume"
{
  "Principal": {"Service": "lambda.amazonaws.com"}
}
Use: Lambda needs to call S3, DynamoDB, etc.
How: Lambda assumes role automatically

Pattern 2: Cross-Account Trust
Trust policy: "Account B root can assume"
{
  "Principal": {"AWS": "arn:aws:iam::ACCOUNT-B:root"}
}
Use: Account A grants Account B access
How: User in Account B assumes role in Account A

Pattern 3: Cross-Account with Conditions
Trust policy:
{
  "Principal": {"AWS": "arn:aws:iam::ACCOUNT-B:root"},
  "Condition": {
    "StringEquals": {"sts:ExternalId": "secret-token-123"}
  }
}
Use: Prevents "confused deputy" attack
How: Account B must provide ExternalId (like password)

Pattern 4: Federated Trust (SSO)
Trust policy: "SAML identity provider can assume"
{
  "Principal": {"Federated": "arn:aws:iam::ACCOUNT:saml-provider/Corp"}
}
Use: Corporate AD users → AWS roles
How: User authenticates to Corp SAML → Gets AWS credentials

Pattern 5: Web Identity Trust (Consumer Apps)
Trust policy: "Google login users can assume"
{
  "Principal": {"Federated": "accounts.google.com"}
}
Use: Mobile app users → Temporary AWS access
How: User logs in with Google → Gets S3 upload permission

DANGEROUS Pattern: Overly Permissive
Trust policy:
{
  "Principal": "*"  ← ANYONE can assume!
}
Use: NEVER (except for public access, which is rare)
How: Opens role to entire internet

Pattern 6: Delegation Chain (Dangerous)
Account A: User assumes role-b in Account B
Account B: Role-b can assume role-c in Account C
Account C: Role-c has permissions
Problem: Hard to audit (permissions flow through multiple accounts)
Solution: Use external ID at each hop, monitor carefully
```

### Confusion Between Trust & Permissions

```
CONFUSION POINT (exam trap!):

User in Account B wants to read S3 bucket in Account A

INCOMPLETE: Only add trust policy in Account A role
├─ Role allows: s3:GetObject
├─ Role trusts: Account B root
├─ Result: ACCESS DENIED!
└─ Why: User in Account B has no permission to CALL AssumeRole!

COMPLETE SOLUTION:
Step 1: User in Account B needs IAM policy
{
  "Action": "sts:AssumeRole",
  "Resource": "arn:aws:iam::ACCOUNT-A:role/CrossAccount"
}

Step 2: Role in Account A needs trust policy
{
  "Principal": {"AWS": "arn:aws:iam::ACCOUNT-B:root"},
  "Action": "sts:AssumeRole"
}

Step 3: Role in Account A needs permissions
{
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::bucket/*"
}

BOTH directions required:
├─ Account B: User can ASSUME role in A
└─ Account A: Role TRUSTS Account B + Role has S3 permission
```

### Delegation Patterns

```
Pattern 1: Manager Creates & Manages Users
└─ Manager IAM policy allows: iam:CreateUser, iam:AttachUserPolicy
└─ Permissions boundary prevents: Creating admin users
└─ Self-service, controlled delegation

Pattern 2: Team Lead Manages Resource Access
└─ Team lead can: iam:AttachGroupPolicy
└─ But not: Modify policies, create roles
└─ Self-service within boundaries

Pattern 3: Automated Provisioning (CI/CD)
└─ Pipeline assumes role with limited permissions
└─ Can: Create EC2, modify ASG
└─ Cannot: Modify IAM, delete infrastructure
└─ Blast radius limited

Pattern 4: Temporary Elevated Access (Break Glass)
└─ User normally has read-only permissions
└─ In emergency: Assume break-glass role (1 hour)
└─ Fully audited (who, when, what actions)
└─ Automatically expires

Policy for delegating:
{
  "Effect": "Allow",
  "Action": "iam:AttachUserPolicy",
  "Resource": [
    "arn:aws:iam::ACCOUNT:user/team-*",  ← Can only manage team- users
    "arn:aws:iam::ACCOUNT:policy/team-*" ← Can only use team- policies
  ]
}

Permissions boundary (ceiling):
{
  "Effect": "Allow",
  "Action": "s3:*",
  "Resource": "arn:aws:s3:::my-bucket/*"
}
└─ Even if granted more, can only do S3 on this bucket
```

### Session Duration Theory

```
STS assume-role returns temporary credentials:
{
  "AccessKeyId": "ASIA...",      ← Session key (always ASIA prefix!)
  "SecretAccessKey": "...",
  "SessionToken": "...",         ← Proves temporary (most critical)
  "Expiration": "2026-11-02T..."
}

Duration limits (configurable via MaxSessionDuration on role):
├─ GetSessionToken: 15 min - 36 hours (default 12h)
├─ AssumeRole: 15 min - 12 hours (default 1h)
├─ AssumeRoleWithWebIdentity: 15 min - 12 hours (default 1h)
├─ AssumeRoleWithSAML: 15 min - 12 hours (default 1h)
├─ GetFederationToken: 15 min - 36 hours (default 12h)
└─ Note: Role's MaxSessionDuration caps the caller's request

Why short durations matter:
├─ Stolen credentials only work briefly
├─ Blast radius limited (time-bound)
├─ Audit trail shows unusual access patterns
└─ ExamplePattern: RevokeSession invalidates remaining time

Pro pattern: Refresh strategy
├─ App gets 1-hour credentials
├─ App checks if < 5 minutes remaining
├─ If yes: Refresh silently (assume role again)
├─ User never sees "credentials expired" error
└─ Security: Credentials never stored long-term
```

### Privilege Escalation Prevention

```
Common escalation paths (exam topics):

Attack 1: Pass-the-Role
└─ User with iam:PassRole + iam:CreateLambda
└─ Creates Lambda with admin role
└─ Lambda inherits admin permissions
└─ User now controls admin role!

Prevention:
{
  "Effect": "Allow",
  "Action": "iam:PassRole",
  "Resource": "arn:aws:iam::ACCOUNT:role/lambda-role"  ← Specific role only!
}

Attack 2: Modify Trust Policy
└─ User with iam:UpdateAssumeRolePolicy
└─ Modifies role trust to allow themselves
└─ Now owns admin role
└─ Permanent access

Prevention:
{
  "Effect": "Allow",
  "Action": "iam:UpdateAssumeRolePolicy",
  "Resource": "arn:aws:iam::ACCOUNT:role/app-*"  ← Only app- roles
}

Attack 3: Attach Policies
└─ User creates role, attaches admin policy
└─ Now user controls admin role

Prevention:
{
  "Effect": "Allow",
  "Action": "iam:AttachRolePolicy",
  "Resource": "*",
  "Condition": {
    "StringEquals": {"iam:PolicyName": "read-only*"}  ← Only read-only!
  }
}

Attack 4: Create Access Keys
└─ User creates access key for other user
└─ Other user becomes compromised
└─ Access persists even if other user suspicious

Prevention:
{
  "Effect": "Allow",
  "Action": "iam:CreateAccessKey",
  "Resource": "arn:aws:iam::ACCOUNT:user/${aws:username}"  ← Only own!
}

Hardening Strategy:
├─ Explicit boundaries on what can be granted
├─ No ability to modify own permissions
├─ No ability to create/modify trust policies
├─ No access key creation (use temporary credentials instead)
├─ Regular review of permission changes (Config + CloudTrail)
```

---

## SERVICE-TO-SERVICE AUTHENTICATION (SAP Critical)

### Resource-Based Policies for Service Invocation

```
When one AWS service invokes another, WHO is the principal?

Pattern 1: Lambda → S3
├─ Lambda's execution role is the principal
├─ S3 checks: Does role have s3:GetObject?
├─ No resource-based policy needed (same account)
└─ This is the simplest pattern

Pattern 2: S3 event → Lambda
├─ S3 needs to INVOKE Lambda
├─ Lambda resource-based policy must allow S3 service
├─ Uses aws:SourceArn to restrict which bucket
├─ Uses aws:SourceAccount to prevent confused deputy

Lambda resource policy (attached to function, not role):
{
  "Effect": "Allow",
  "Principal": {"Service": "s3.amazonaws.com"},
  "Action": "lambda:InvokeFunction",
  "Resource": "arn:aws:lambda:region:account:function:my-fn",
  "Condition": {
    "ArnLike": {"aws:SourceArn": "arn:aws:s3:::my-bucket"},
    "StringEquals": {"aws:SourceAccount": "123456789012"}
  }
}

Pattern 3: SNS → SQS (cross-service)
├─ SNS publishes message to SQS
├─ SQS resource policy must allow SNS
├─ Condition: aws:SourceArn = SNS topic ARN

SQS resource policy:
{
  "Effect": "Allow",
  "Principal": {"Service": "sns.amazonaws.com"},
  "Action": "sqs:SendMessage",
  "Resource": "arn:aws:sqs:region:account:my-queue",
  "Condition": {
    "ArnEquals": {"aws:SourceArn": "arn:aws:sns:region:account:my-topic"}
  }
}

Pattern 4: EventBridge → Lambda/SQS/StepFunctions
├─ EventBridge rule needs target permissions
├─ For Lambda: Resource-based policy on function
├─ For SQS: Resource-based policy on queue
├─ For Step Functions: EventBridge uses an IAM role

EXAM KEY: Know which services use resource-based policies
vs which use IAM roles for cross-service invocation:

Resource-based policy (on the target):
├─ Lambda, SQS, SNS, S3, KMS, Secrets Manager, API Gateway
└─ The calling service is the Principal

IAM role (on the caller):
├─ EC2, ECS, Lambda (for outbound calls), Step Functions,
│  CodePipeline, Glue, EventBridge (for some targets)
└─ The role is attached to the caller
```

### Confused Deputy Prevention

```
The confused deputy problem:

Scenario:
├─ You hire Vendor Inc. to analyze your S3 data
├─ Vendor assumes role in your account (cross-account trust)
├─ Attacker also uses Vendor Inc.
├─ Attacker tells Vendor: "Analyze account 123456789012" (YOUR account)
├─ Vendor's service assumes your role (legitimate trust exists)
├─ Attacker now reads YOUR data through the vendor

Attack: Vendor is the "confused deputy" — it acts on behalf of
the wrong customer because it doesn't verify the request origin.

Prevention: ExternalId condition

Trust policy:
{
  "Effect": "Allow",
  "Principal": {"AWS": "arn:aws:iam::VENDOR-ACCOUNT:root"},
  "Action": "sts:AssumeRole",
  "Condition": {
    "StringEquals": {
      "sts:ExternalId": "your-unique-id-12345"
    }
  }
}

How it works:
├─ You generate a unique ExternalId and give it to Vendor
├─ Vendor must pass this ExternalId when assuming role
├─ Attacker doesn't know your ExternalId → can't assume your role
├─ ExternalId acts like a shared secret between you and vendor

For service-to-service (not just cross-account):
├─ aws:SourceArn: Restrict to specific source resource
├─ aws:SourceAccount: Restrict to specific source account
├─ Both prevent services from being used as confused deputies
```

---

## ORGANIZATIONS & SCPs (Advanced Theory)

### SCP Architecture

```
AWS Organizations structure:

Root (management account)
├─ OU: Production
│  ├─ Account: prod-web
│  ├─ Account: prod-api
│  └─ Account: prod-data
├─ OU: Development
│  ├─ Account: dev-team-a
│  └─ Account: dev-team-b
├─ OU: Security
│  └─ Account: security-audit
└─ OU: Sandbox
   └─ Account: sandbox-experiments

SCPs flow DOWN the tree:
├─ SCP on Root → affects ALL accounts (except management account)
├─ SCP on OU → affects all accounts in that OU
├─ SCP on Account → affects only that account
└─ Inheritance: Account gets intersection of ALL SCPs above it

CRITICAL: Management account is NEVER affected by SCPs
└─ This is a top exam trap
```

### SCP Strategies

```
Strategy 1: Deny List (recommended by AWS)
├─ Default: FullAWSAccess SCP attached (allow everything)
├─ Then add explicit Deny SCPs for what you want to block
├─ Easier to manage, less risk of lockout
├─ Example: Deny all in regions you don't use

{
  "Effect": "Deny",
  "Action": "*",
  "Resource": "*",
  "Condition": {
    "StringNotEquals": {
      "aws:RequestedRegion": ["us-east-1", "eu-west-1"]
    }
  }
}

Strategy 2: Allow List (more restrictive)
├─ Remove FullAWSAccess SCP
├─ Only explicitly allowed services/actions work
├─ Very secure, but high maintenance
├─ Risk: Accidentally block services you need
├─ Example: Only allow S3, EC2, RDS

{
  "Effect": "Allow",
  "Action": ["s3:*", "ec2:*", "rds:*"],
  "Resource": "*"
}

Common SCP patterns for exams:

1. Prevent leaving organization:
{
  "Effect": "Deny",
  "Action": "organizations:LeaveOrganization",
  "Resource": "*"
}

2. Require encryption on S3:
{
  "Effect": "Deny",
  "Action": "s3:PutObject",
  "Resource": "*",
  "Condition": {
    "StringNotEquals": {
      "s3:x-amz-server-side-encryption": "aws:kms"
    }
  }
}

3. Prevent disabling CloudTrail:
{
  "Effect": "Deny",
  "Action": ["cloudtrail:StopLogging", "cloudtrail:DeleteTrail"],
  "Resource": "*"
}

4. Prevent root user actions (except break-glass):
{
  "Effect": "Deny",
  "Action": "*",
  "Resource": "*",
  "Condition": {
    "StringLike": {"aws:PrincipalArn": "arn:aws:iam::*:root"}
  }
}

SCP vs IAM Policy:
├─ SCP: Account-level ceiling (what CAN be done in account)
├─ IAM: Identity-level grant (what this user/role CAN do)
├─ Both must allow for action to succeed
├─ SCP can deny what IAM allows, but cannot grant
└─ Think: SCP = guardrail, IAM = permission
```

---

## ATTRIBUTE-BASED ACCESS CONTROL (ABAC)

```
Traditional RBAC (Role-Based):
├─ Create role: "S3ReadOnly"
├─ Assign role to user
├─ User gets permissions from role
├─ Problem: Need new role for each team/project → role explosion

ABAC (Attribute-Based):
├─ Tag resources: project=alpha, env=prod
├─ Tag principals: department=engineering, project=alpha
├─ Policy uses tags as conditions
├─ One policy serves many teams → scales better

ABAC policy example:
{
  "Effect": "Allow",
  "Action": ["s3:GetObject", "s3:PutObject"],
  "Resource": "*",
  "Condition": {
    "StringEquals": {
      "s3:ExistingObjectTag/project": "${aws:PrincipalTag/project}"
    }
  }
}

Translation: "Allow S3 access only when the object's project tag
matches the user's project tag"

User tagged project=alpha → can only access objects tagged project=alpha
User tagged project=beta  → can only access objects tagged project=beta
Same policy, different access, zero role changes

ABAC benefits:
├─ Scales: One policy for unlimited teams
├─ Self-service: Tag new resources, access automatically works
├─ Audit: Tags show WHO should have access
├─ Flexibility: Add new projects without policy changes
└─ AWS recommendation for large organizations

ABAC + RBAC combined (best practice):
├─ RBAC for coarse access (developer, admin, viewer)
├─ ABAC for fine-grained (which project, which environment)
├─ Example: developer role + project=alpha tag → access alpha resources only

Condition keys for ABAC:
├─ aws:PrincipalTag/key: Tag on the caller (IAM user/role)
├─ aws:ResourceTag/key: Tag on the resource
├─ aws:RequestTag/key: Tag in the API request (for tagging resources)
├─ s3:ExistingObjectTag/key: Tag on existing S3 object
├─ ec2:ResourceTag/key: Tag on EC2 resource
```

---

## IAM ACCESS ANALYZER (Exam Topic)

```
What it does:
├─ Finds resources shared with external entities
├─ Analyzes resource-based policies on S3, IAM roles, KMS, Lambda, SQS
├─ Identifies unintended public or cross-account access
├─ Generates least-privilege policies from CloudTrail activity
└─ Validates policies before deployment

Zone of trust:
├─ Define: "My AWS account" or "My organization"
├─ Analyzer flags anything accessible from OUTSIDE the zone
├─ Example: S3 bucket accessible from another account → finding

Finding types:
├─ Public: Resource accessible by anonymous (internet)
├─ Cross-account: Accessible by another AWS account
├─ Cross-organization: Accessible by account outside your org
└─ Each finding has resource ARN, principal, actions, conditions

Policy generation from CloudTrail:
├─ Analyzer watches CloudTrail logs for 90 days
├─ Generates an IAM policy with only the actions actually used
├─ Replaces broad permissions (s3:*) with specific ones (s3:GetObject)
├─ Best way to implement least privilege retroactively

Policy validation:
├─ Check policy for errors before attaching
├─ Finds: Syntax errors, overly permissive actions, security warnings
├─ Integrates with CI/CD (validate policies in pipeline)
├─ Findings: ERROR, SECURITY_WARNING, WARNING, SUGGESTION

Exam scenario: "How to verify least privilege?"
├─ Step 1: Enable IAM Access Analyzer
├─ Step 2: Review findings for unintended external access
├─ Step 3: Use policy generation to tighten existing policies
├─ Step 4: Use policy validation in CI/CD pipeline
└─ Step 5: Regular review cycle (monthly)
```

---

## Security Checklist

```
Foundation:
- [ ] Root account protected (MFA, strong password)
- [ ] No root access keys
- [ ] All users have MFA
- [ ] Password policy enforced

Users & Groups:
- [ ] One user per person (no shared)
- [ ] Users in groups (not individual policies)
- [ ] Unused users deleted
- [ ] Access keys rotated quarterly

Roles & Services:
- [ ] Roles for EC2, Lambda, RDS (not access keys)
- [ ] Trust policies minimal (specific principals)
- [ ] Service-specific roles (not generic)
- [ ] No overly permissive trust policies (*:AssumeRole)

Permissions:
- [ ] Least privilege enforced
- [ ] No wildcard (*) actions/resources unless necessary
- [ ] Regular audit of permissions
- [ ] Deny policies for guardrails
- [ ] Permissions boundaries for delegated users

Cross-Account:
- [ ] External ID used (prevents confused deputy)
- [ ] Trust policy specific to principal (not root)
- [ ] Conditions restrict access (IP, time, source account)
- [ ] Separate policy for AssumeRole permission

Audit & Compliance:
- [ ] CloudTrail logging all API calls
- [ ] Config tracking IAM changes
- [ ] IAM Access Analyzer enabled
- [ ] Regular access reviews
- [ ] Privilege escalation paths reviewed
- [ ] Session duration limits enforced

Delegation:
- [ ] Permissions boundary set for delegated users
- [ ] No ability to modify own permissions
- [ ] PassRole permissions scoped to specific roles
- [ ] Trust policy modifications audited
```

