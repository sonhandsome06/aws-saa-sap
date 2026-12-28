# Route 53 — DNS and Traffic Management Guide

> **Notion tip:** Type /table of contents at the top of this page to get a clickable outline of all sections.

---

## FUNDAMENTAL CONCEPTS — DNS & ROUTE 53

### What DNS Is and Why It Matters for AWS

```
DNS is the PHONE BOOK of the internet.

Without DNS:
├─ You'd type: http://54.123.45.67 to visit a website
├─ Every time the server changes IP → you'd need the new number
├─ Load balancers, failover, geographic routing = impossible
└─ The internet would be unusable

With DNS:
├─ You type: www.example.com
├─ DNS translates to the right IP address behind the scenes
├─ IP can change (new server, failover) → DNS updates, users unaffected
├─ Can point to different IPs based on user location, health, weight
└─ This is WHY DNS is critical for high availability and global apps

Route 53 is AWS's DNS service. Named after port 53 (DNS protocol port).
It does THREE things:
├─ Domain registration: Buy domain names (example.com)
├─ DNS hosting: Translate names → IP addresses (hosted zones + records)
├─ Health checking + routing: Route traffic based on health, latency, location
└─ 100% availability SLA (the ONLY AWS service with this guarantee)
```

### Why Route 53 Is More Than Just DNS

```
Traditional DNS: Static mapping (name → IP)
Route 53: INTELLIGENT routing engine

What makes Route 53 special:
├─ Alias records: Point directly to AWS resources (ALB, CloudFront, S3)
│  ├─ Free (no charge for Alias queries to AWS resources)
│  ├─ Automatically tracks IP changes (ALB IPs change frequently)
│  └─ Works at zone apex (example.com, not just www.example.com)
│  EXAM TRAP: CNAME cannot be used at zone apex, Alias CAN
│
├─ Health checks: Monitor endpoint health
│  ├─ If unhealthy → Route 53 stops sending traffic there
│  ├─ Enables automatic failover (no manual intervention)
│  └─ 15+ global health checkers (not just one point)
│
├─ Routing policies: Control HOW traffic is distributed
│  ├─ Simple: One record, one answer
│  ├─ Weighted: Split traffic by percentage (canary deploys)
│  ├─ Latency: Route to lowest-latency region
│  ├─ Failover: Primary/secondary with health checks
│  ├─ Geolocation: Route by user's country/continent
│  ├─ Geoproximity: Route by geographic distance (with bias)
│  └─ Multivalue: Return multiple healthy IPs
│
└─ These routing policies are HEAVILY tested on both SSA and SAP exams

Cost:
├─ Hosted zone: $0.50/month per zone
├─ Queries: $0.40 per million (standard), $0.60 (latency-based)
├─ Health checks: $0.50/month per check (standard)
├─ Alias queries to AWS resources: FREE
└─ Domain registration: $10-30/year (varies by TLD)
```

## DNS BASICS

### What is DNS?

**DNS** = Domain Name System (translates domain names to IP addresses)

```
User types:     www.example.com
                ↓
DNS lookup:     What's the IP for www.example.com?
                ↓
DNS response:   54.123.45.67
                ↓
Browser:        Connects to 54.123.45.67
```

### DNS Records

#### A Record (IPv4 address)
```
Domain:  example.com
Type:    A
Value:   54.123.45.67 (IPv4 address)

Result:  example.com → 54.123.45.67
```

#### AAAA Record (IPv6 address)
```
Domain:  example.com
Type:    AAAA
Value:   2001:0db8:85a3:0000:0000:8a2e:0370:7334 (IPv6)

Result:  example.com → IPv6 address
```

#### CNAME Record (Alias to another domain)
```
Domain:  www.example.com
Type:    CNAME
Value:   example.com (or load-balancer.amazonaws.com)

Result:  www.example.com → example.com → 54.123.45.67
```

#### MX Record (Mail server)
```
Domain:  example.com
Type:    MX
Value:   mail.example.com (priority 10)

Result:  Emails sent to user@example.com go to mail server
```

#### NS Record (Name server)
```
Domain:  example.com
Type:    NS
Value:   ns-123.awsdns-45.com (Route 53 name server)

Result:  DNS queries directed to Route 53
```

#### TXT Record (Text record, verification)
```
Domain:  example.com
Type:    TXT
Value:   "v=spf1 include:amazon.com ~all"

Use:     SPF, DKIM, DMARC verification
```

### DNS Resolution Process

```
1. User enters: www.example.com

2. Browser → Root Nameserver
   "Where's example.com?"
   Response: "Ask these nameservers: ns-123.awsdns-45.com"

3. Browser → Nameserver (Route 53)
   "What's IP for www.example.com?"
   Response: "It's 54.123.45.67"

4. Browser → 54.123.45.67
   Connects to web server

Total time: 50-200ms (cached after first lookup)
```

---

## ROUTE 53 OVERVIEW

### What is Route 53?

**Route 53** = AWS's DNS service + traffic management

**Features**:
```
✅ Domain registration
✅ DNS hosting
✅ Traffic routing (intelligent)
✅ Health checks
✅ Failover (automatic)
✅ Load balancing
✅ Geolocation routing
```

### Pricing

```
Hosted Zone:     $0.50/month per domain
Queries:         $0.40 per million queries
Health checks:   $0.50/month each
Domain:          $9-15/year (depends on TLD)

Example: example.com with 100M queries/month
- Hosted zone: $0.50
- Queries: (100M × $0.40)/1M = $40
- Health check: $0.50
- Total: ~$41/month
```

### Creating Hosted Zone

```bash
# Create hosted zone for domain
aws route53 create-hosted-zone \
  --name example.com \
  --caller-reference $(date +%s)

# Output: HostedZoneId: /hostedzone/Z1234567890ABC

# Get nameservers
aws route53 get-hosted-zone \
  --id Z1234567890ABC \
  --query 'DelegationSet.NameServers'

# Output:
# [
#   "ns-123.awsdns-45.com",
#   "ns-456.awsdns-78.com",
#   "ns-789.awsdns-90.com",
#   "ns-012.awsdns-34.com"
# ]

# Point domain registrar to these nameservers
# (Update DNS settings at GoDaddy, Namecheap, etc.)
```

### Creating DNS Records

```bash
# Create A record (simple)
aws route53 change-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "example.com",
        "Type": "A",
        "TTL": 300,
        "ResourceRecords": [{"Value": "54.123.45.67"}]
      }
    }]
  }'

# Create CNAME (www → ALB)
aws route53 change-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "www.example.com",
        "Type": "CNAME",
        "TTL": 300,
        "ResourceRecords": [{"Value": "my-alb-123.us-east-1.elb.amazonaws.com"}]
      }
    }]
  }'

# Create alias (Route 53 alias, better for AWS resources)
aws route53 change-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "api.example.com",
        "Type": "A",
        "AliasTarget": {
          "HostedZoneId": "Z35SXDOTRQ7X7K",
          "DNSName": "my-alb.us-east-1.elb.amazonaws.com",
          "EvaluateTargetHealth": true
        }
      }
    }]
  }'

# TTL = Time To Live (300 sec = 5 min)
# After 5 min, DNS cache expires, next lookup queries Route 53
```

---

## ROUTING POLICIES

### 1. Simple Routing (Default)

```
One resource = One DNS record

example.com → 54.123.45.67

Use:
✅ Single web server
✅ No routing logic needed
```

### 2. Weighted Routing (Load Distribution)

```
Route traffic by percentage:

example.com → 70% → Server A (54.123.45.67)
           → 20% → Server B (54.200.100.50)
           → 10% → Server C (54.300.200.100)

Use:
✅ Canary deployments (10% new version, 90% old)
✅ A/B testing
✅ Gradual migrations
```

**Setup**:
```bash
# Create weighted record A (70%)
aws route53 change-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "example.com",
        "Type": "A",
        "SetIdentifier": "Server-A-70",
        "Weight": 70,
        "TTL": 300,
        "ResourceRecords": [{"Value": "54.123.45.67"}]
      }
    }]
  }'

# Create weighted record B (20%)
# (SetIdentifier: "Server-B-20", Weight: 20)

# Create weighted record C (10%)
# (SetIdentifier: "Server-C-10", Weight: 10)

# Result:
# User 1 → Random weighted choice → Server A (70% chance)
# User 2 → Random weighted choice → Server B (20% chance)
# User 3 → Random weighted choice → Server C (10% chance)
```

### 3. Latency-Based Routing

```
Route to nearest server (lowest latency):

User in US          → 54.123.45.67 (US server, 10ms)
User in EU          → 52.200.100.50 (EU server, 15ms)
User in Asia-Pacific → 54.300.200.100 (AP server, 20ms)

Use:
✅ Global applications (multiple regions)
✅ Best performance (nearest server)
✅ Automatic failover if region slow
```

**Setup**:
```bash
# Create latency record (us-east-1)
aws route53 change-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "example.com",
        "Type": "A",
        "SetIdentifier": "us-east-1",
        "Region": "us-east-1",
        "TTL": 300,
        "ResourceRecords": [{"Value": "54.123.45.67"}]
      }
    }]
  }'

# Create latency record (eu-west-1)
# (Region: "eu-west-1", IP: "52.200.100.50")

# Create latency record (ap-southeast-1)
# (Region: "ap-southeast-1", IP: "54.300.200.100")

# Result:
# Route 53 measures latency to each region
# User automatically routed to lowest-latency server
```

### 4. Failover Routing (Active-Passive)

```
Primary server: example.com → 54.123.45.67 (active)

If primary fails:
example.com → 54.200.100.50 (secondary/backup)

Use:
✅ High availability (failover)
✅ One active, one standby
✅ Automatic failover on health check fail
```

**Setup**:
```bash
# Create primary record (with health check)
aws route53 change-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "example.com",
        "Type": "A",
        "SetIdentifier": "Primary",
        "Failover": "PRIMARY",
        "TTL": 60,
        "ResourceRecords": [{"Value": "54.123.45.67"}],
        "HealthCheckId": "health-check-id-123"
      }
    }]
  }'

# Create secondary record (backup)
# (SetIdentifier: "Secondary", Failover: "SECONDARY")

# Result:
# Primary returns records normally
# If primary fails health check → Automatically use Secondary
```

### 5. Geolocation Routing

```
Route by user location:

Users in USA        → 54.123.45.67 (US server)
Users in Europe     → 52.200.100.50 (EU server)
Users in Asia       → 54.300.200.100 (AP server)
Other locations     → 54.400.300.200 (default)

Use:
✅ Compliance (data residency requirements)
✅ Content localization
✅ Regional data centers
```

**Setup**:
```bash
# Create geolocation record (North America)
aws route53 change-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "example.com",
        "Type": "A",
        "SetIdentifier": "North-America",
        "GeoLocation": {
          "ContinentCode": "NA"
        },
        "TTL": 300,
        "ResourceRecords": [{"Value": "54.123.45.67"}]
      }
    }]
  }'

# Create geolocation record (Europe)
# (ContinentCode: "EU")

# Create default (for other locations)
# (GeoLocation: {})
```

### 6. Geoproximity Routing

```
Route by user location + bias:

Normal behavior:
└─ Route to nearest server

With bias +100 (expand region):
└─ Route to this region even if not closest

Use:
✅ Expand/shrink region coverage
✅ Traffic management
```

### 7. Multi-Value Routing

```
Return multiple values (load balancing):

example.com → Returns 3-8 random IP addresses

DNS client picks one randomly
Provides simple load balancing

Use:
✅ Simple load distribution
✅ Up to 8 values
```

---

## HEALTH CHECKS

### What Health Checks Do

```
Route 53 monitors:
├─ EC2 instances
├─ ALB/NLB endpoints
├─ Other HTTP endpoints
└─ CloudWatch alarms

If unhealthy:
├─ Stop routing traffic
├─ Trigger failover
├─ Send SNS notification
```

### Creating Health Checks

```bash
# Create health check (HTTP endpoint)
aws route53 create-health-check \
  --health-check-config '{
    "Type": "HTTP",
    "ResourcePath": "/health",
    "FullyQualifiedDomainName": "example.com",
    "Port": 80,
    "RequestInterval": 30,
    "FailureThreshold": 3
  }'

# Output: HealthCheckId: health-check-id-123

# How it works:
# Every 30 seconds:
#   Route 53 sends HTTP GET /health to example.com
#   If response: 200-299 → Healthy
#   If no response or error → Unhealthy
#   If 3 checks fail → Marked unhealthy
#   Failover triggered
```

### Health Check Types

```
HTTP:       GET /health endpoint (application-level)
HTTPS:      Same as HTTP but encrypted
TCP:        Connect to TCP port (works, but basic)
CALCULATED: Aggregate other health checks (AND logic)
CLOUDWATCH: Based on CloudWatch alarm
```

### Health Check Example

```
EC2 instance with web app:

Route 53 Health Check:
├─ Endpoint: 54.123.45.67:80/health
├─ Interval: 30 seconds
├─ Failure threshold: 3 checks

Scenario 1 (Healthy):
Check 1: 200 OK ✅
Check 2: 200 OK ✅
Check 3: 200 OK ✅
→ Healthy, traffic flows

Scenario 2 (App crashes):
Check 1: 200 OK ✅
Check 2: Connection refused ❌
Check 3: Connection refused ❌
Check 4: Connection refused ❌ (3 failures)
→ Unhealthy, failover triggered

Scenario 3 (Recovery):
Check 5: 200 OK ✅
Check 6: 200 OK ✅
Check 7: 200 OK ✅
→ Healthy again, traffic resumes
```

---

## TRAFFIC MANAGEMENT

### Alias Records (Route 53 Feature)

```
Regular CNAME:
- Points to domain name
- Can't use at zone apex (example.com)
- Counts as query

Alias Record (Route 53 only):
- Points to AWS resource (ALB, S3, CloudFront)
- Can use at zone apex
- Free queries (don't count toward quota!)
- Integrates with Route 53 health checks

Use Alias for:
✅ ALB/NLB
✅ CloudFront
✅ S3 website
✅ API Gateway
```

**Setup**:
```bash
# Alias to ALB
aws route53 change-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "example.com",
        "Type": "A",
        "AliasTarget": {
          "HostedZoneId": "Z35SXDOTRQ7X7K",
          "DNSName": "my-alb.us-east-1.elb.amazonaws.com",
          "EvaluateTargetHealth": true
        }
      }
    }]
  }'

# EvaluateTargetHealth: true
# → Alias unhealthy if ALB unhealthy
# → Automatic failover integration
```

### Traffic Flow (Visual Routing Policy Builder)

```
Create complex routing policies graphically:

User → Route 53 → Check health
           ↓
         If healthy:   → Weighted (70% A, 30% B)
         If unhealthy: → Failover to backup
           ↓
         Result → Route to appropriate server

Visual editor makes this easy (vs CLI commands)
```

---

## PRACTICAL EXAMPLES

### Example 1: Simple Website

```bash
# Domain: example.com
# ALB: my-alb.us-east-1.elb.amazonaws.com

# Create hosted zone
aws route53 create-hosted-zone --name example.com \
  --caller-reference $(date +%s)
# HostedZoneId: Z1234567890ABC

# Create A record (alias to ALB)
aws route53 change-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "example.com",
        "Type": "A",
        "AliasTarget": {
          "HostedZoneId": "Z35SXDOTRQ7X7K",
          "DNSName": "my-alb.us-east-1.elb.amazonaws.com",
          "EvaluateTargetHealth": true
        }
      }
    }]
  }'

# Create www subdomain (CNAME)
aws route53 change-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "www.example.com",
        "Type": "CNAME",
        "TTL": 300,
        "ResourceRecords": [{"Value": "example.com"}]
      }
    }]
  }'

# Update domain registrar nameservers to Route 53's
# Result: example.com → ALB → Instances
```

### Example 2: Global Application (Multi-Region)

```bash
# Servers in 3 regions
# US: 54.123.45.67
# EU: 52.200.100.50
# AP: 54.300.200.100

# Create latency-based routing
for region in us-east-1 eu-west-1 ap-southeast-1; do
  if [ "$region" = "us-east-1" ]; then IP="54.123.45.67"; fi
  if [ "$region" = "eu-west-1" ]; then IP="52.200.100.50"; fi
  if [ "$region" = "ap-southeast-1" ]; then IP="54.300.200.100"; fi
  
  aws route53 change-resource-record-sets \
    --hosted-zone-id Z1234567890ABC \
    --change-batch "{
      \"Changes\": [{
        \"Action\": \"CREATE\",
        \"ResourceRecordSet\": {
          \"Name\": \"example.com\",
          \"Type\": \"A\",
          \"SetIdentifier\": \"$region\",
          \"Region\": \"$region\",
          \"TTL\": 300,
          \"ResourceRecords\": [{\"Value\": \"$IP\"}]
        }
      }]
    }"
done

# Result:
# User in US → 54.123.45.67 (US server, ~10ms)
# User in EU → 52.200.100.50 (EU server, ~15ms)
# User in AP → 54.300.200.100 (AP server, ~20ms)
# Automatic failover if region down
```

### Example 3: Canary Deployment

```bash
# Deploy new version to 10% of traffic first

# Old version (90%)
aws route53 change-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "example.com",
        "Type": "A",
        "SetIdentifier": "v1-90-percent",
        "Weight": 90,
        "TTL": 60,
        "ResourceRecords": [{"Value": "54.123.45.67"}]
      }
    }]
  }'

# New version (10%) - on different server
aws route53 change-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "example.com",
        "Type": "A",
        "SetIdentifier": "v2-10-percent",
        "Weight": 10,
        "TTL": 60,
        "ResourceRecords": [{"Value": "54.200.100.50"}]
      }
    }]
  }'

# Monitor: Check errors on new version
# If all good: Gradually increase weight (10% → 50% → 100%)
# If errors: Keep at 10% or rollback
# Once stable: Delete old version record
```

### Example 4: HA with Failover

```bash
# Primary server: 54.123.45.67 (Active)
# Secondary server: 54.200.100.50 (Standby)

# Create health check for primary
aws route53 create-health-check \
  --health-check-config '{
    "Type": "HTTP",
    "ResourcePath": "/health",
    "FullyQualifiedDomainName": "54.123.45.67",
    "Port": 80,
    "RequestInterval": 30,
    "FailureThreshold": 3
  }'
# HealthCheckId: health-check-id-123

# Create primary failover record (with health check)
aws route53 change-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "example.com",
        "Type": "A",
        "SetIdentifier": "Primary",
        "Failover": "PRIMARY",
        "TTL": 60,
        "ResourceRecords": [{"Value": "54.123.45.67"}],
        "HealthCheckId": "health-check-id-123"
      }
    }]
  }'

# Create secondary failover record (standby)
aws route53 change-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "example.com",
        "Type": "A",
        "SetIdentifier": "Secondary",
        "Failover": "SECONDARY",
        "TTL": 60,
        "ResourceRecords": [{"Value": "54.200.100.50"}]
      }
    }]
  }'

# Result:
# Normal: example.com → 54.123.45.67 (Primary)
# Primary fails: example.com → 54.200.100.50 (Secondary)
# Automatic failover, DNS updated in ~60 seconds
```

---

## GLOBAL ROUTING PATTERNS (SAP Theory)

### Multi-Region Active-Active with Route53

```
Pattern: Serve users from nearest healthy region

Architecture:
├─ US region: ALB + ECS (us-east-1)
├─ EU region: ALB + ECS (eu-west-1)
├─ AP region: ALB + ECS (ap-southeast-1)
├─ Database: DynamoDB Global Tables (all regions)
├─ DNS: Route53 latency-based routing

Route53 configuration:
├─ Record: api.example.com
├─ Type: Latency-based
├─ US record → us-east-1 ALB (health check attached)
├─ EU record → eu-west-1 ALB (health check attached)
├─ AP record → ap-southeast-1 ALB (health check attached)
└─ Automatic: Route53 picks lowest-latency healthy region

Failover behavior:
├─ US region fails → health check detects in ~30 seconds
├─ Route53 stops returning US → routes to next-fastest region
├─ Users experience: DNS TTL delay (60s default) + rerouting
├─ Total failover: 30-90 seconds
└─ No manual intervention needed
```

### Routing Policy Combinations

```
You can COMBINE routing policies using alias chains:

Example: Latency + Failover (most common for HA)

Level 1: Latency-based (pick nearest region)
├─ us-east-1 latency record → Level 2 failover record
└─ eu-west-1 latency record → Level 2 failover record

Level 2: Failover (primary/secondary within region)
├─ us-east-1-primary → ALB (health check)
├─ us-east-1-secondary → Static S3 error page
├─ eu-west-1-primary → ALB (health check)
└─ eu-west-1-secondary → Static S3 error page

Result:
├─ Normal: User gets nearest healthy ALB
├─ Regional ALB fails: Fails over to S3 error page (graceful)
├─ Entire region fails: Route53 latency routes to other region
└─ All regions fail: S3 static page (always available)

Example: Geolocation + Weighted (compliance + canary)

Level 1: Geolocation (data residency)
├─ EU users → eu-west-1 (GDPR compliance)
├─ US users → us-east-1
└─ Default → us-east-1

Level 2: Weighted (canary deployment)
├─ eu-west-1-v1 (weight 90) → ALB with current version
├─ eu-west-1-v2 (weight 10) → ALB with new version
└─ Gradual rollout: Increase v2 weight over time
```

### Failover Timing Analysis

```
How fast does Route53 failover actually happen?

Component timings:

1. Health check detection:
   ├─ Standard interval: 30 seconds between checks
   ├─ Fast interval: 10 seconds (costs more: $1/month vs $0.50)
   ├─ Failure threshold: 3 consecutive failures (default)
   ├─ Time to detect: 3 × 30s = 90 seconds (standard)
   ├─ Time to detect: 3 × 10s = 30 seconds (fast)
   └─ Multiple checkers: 15+ global health checkers
      └─ 18% threshold: If 18% say unhealthy → marked unhealthy

2. DNS propagation:
   ├─ Route53 updates within seconds of health change
   ├─ But: Clients cache DNS for TTL duration
   ├─ TTL 60s: Most clients switch within 60 seconds
   ├─ TTL 300s: Clients may use old IP for 5 minutes
   └─ Exam trap: Lower TTL = faster failover but more DNS queries

3. Connection drain:
   ├─ Existing connections to old IP continue until timeout
   ├─ New connections go to new IP
   ├─ Application-level timeout: 30-60 seconds typical
   └─ Total: Existing users may experience 30-60s additional delay

Total failover timeline:
├─ Best case (fast checks, low TTL):
│  Detection: 30s + DNS propagation: 60s = ~90 seconds
├─ Typical case (standard checks, 60s TTL):
│  Detection: 90s + DNS propagation: 60s = ~150 seconds
├─ Worst case (standard checks, high TTL):
│  Detection: 90s + DNS propagation: 300s = ~390 seconds
└─ Connection drain adds: 30-60 seconds on top

Optimization:
├─ Use fast health checks ($1/month): Save 60 seconds
├─ Set TTL to 60 seconds: Faster propagation
├─ Use Alias records: No TTL override (uses target's TTL)
├─ Pre-warm: Ensure secondary is already running
└─ Clients: Implement retry with DNS refresh
```

### Private Hosted Zones for Hybrid

```
Multi-VPC DNS resolution:

Private hosted zone associated with multiple VPCs:
├─ Zone: internal.company.com
├─ Associated: VPC-prod, VPC-dev, VPC-shared
├─ All VPCs can resolve: api.internal.company.com → private IP
├─ NOT resolvable from internet

Split-horizon DNS:
├─ Public zone: api.example.com → Public ALB IP
├─ Private zone: api.example.com → Private ALB IP
├─ Internal users (in VPC): Get private IP (faster, no internet)
├─ External users: Get public IP (through internet)
├─ Same domain name, different resolution based on where you are
└─ Exam: This is "split-view DNS" or "split-horizon"

Cross-account private zone sharing:
├─ Account A owns the hosted zone
├─ Account A authorizes VPC in Account B
├─ Account B creates association
├─ Now Account B's VPC can resolve Account A's private zone
├─ Use for: Shared services (AD, monitoring, logging)
```

### Compliance Routing Considerations

```
GDPR data flow routing:
├─ EU user data must be processed in EU
├─ Route53 geolocation: EU users → eu-west-1
├─ Ensures API calls hit EU servers
├─ Database: EU region only (no cross-region replication for PII)
├─ Fallback: If EU region fails → static maintenance page
│  NOT: Route to US region (violates data residency)
└─ Exam: Geolocation routing for compliance, NOT latency

Data sovereignty:
├─ Some countries require data to stay in-country
├─ AWS regions: Check if region exists in that country
├─ Route53: Geolocation to specific country → specific region
├─ No default record (block traffic from unauthorized locations)
└─ Or: Default → landing page explaining service availability

Multi-region with compliance:
├─ Regulated data: Never leaves designated region
├─ Non-regulated data: Can be replicated globally
├─ Application logic: Classify data before routing
└─ DNS: Geolocation ensures requests hit correct region
```

---

## BEST PRACTICES

```
1. ✅ Use Alias records for AWS resources (free, better integration)
2. ✅ Enable health checks on failover records
3. ✅ Set appropriate TTL (60 sec for HA, 300+ for static)
4. ✅ Use geolocation for compliance requirements
5. ✅ Monitor Route 53 metrics (CloudWatch)
6. ✅ Use traffic flow for complex policies
7. ✅ Enable logging (query logs for debugging)
8. ✅ Set up CloudTrail (audit DNS changes)
```

### TTL (Time To Live) Guide

```
TTL = How long DNS response is cached

Short TTL (60-300 sec):
✅ Good for: HA/failover (updates quickly)
❌ Bad for: More Route 53 queries (cost)

Long TTL (3600+ sec):
✅ Good for: Static sites (fewer queries)
✅ Good for: Cost savings
❌ Bad for: HA (slower failover)

Recommendation:
- Production HA setup: TTL 60-300 sec
- Static content: TTL 3600+ sec (1+ hour)
- Change frequently: TTL 300 sec
```

### Query Optimization

```
TTL 60 sec:   User cache expires every minute
              → More queries to Route 53
              → Higher cost

TTL 3600 sec: User cache expires every hour
              → Fewer queries
              → Lower cost

Example: 1 million users, 10 DNS lookups/day per user

TTL 60 sec:   10M queries/day × $0.40/1M = $4/day = $120/month
TTL 3600 sec: 168k queries/day × $0.40/1M = $0.07/day = $2/month

Savings: $118/month by using longer TTL!
(But failover slower: 5 min vs 1 min)
```

---

## TROUBLESHOOTING

### Problem: DNS not resolving

```bash
# Check nameserver configuration
dig example.com NS

# Should show Route 53's nameservers:
# ns-123.awsdns-45.com
# ns-456.awsdns-78.com
# etc.

# Check if domain registrar has correct nameservers
# (GoDaddy, Namecheap, etc. should point to Route 53)

# Test DNS resolution
dig example.com
# Output should show: ANSWER SECTION with IP

# If not working: Wait 24-48 hours for DNS propagation
```

### Problem: Traffic not routing correctly

```bash
# Check record configuration
aws route53 list-resource-record-sets \
  --hosted-zone-id Z1234567890ABC

# Verify:
- Record name correct
- Record type correct (A, AAAA, CNAME)
- TTL value reasonable
- Routing policy configured (if using weighted/latency/etc.)

# Test with nslookup
nslookup example.com
# Should return correct IP

# Test with specific nameserver
nslookup example.com ns-123.awsdns-45.com
```

### Problem: Failover not working

```bash
# Check health check status
aws route53 get-health-check-status \
  --health-check-id health-check-id-123

# Verify:
- Health check endpoint responding correctly
- Security group allows Route 53 CIDR ranges
- HTTP endpoint returns 200-299 status code

# Check failover records configured
aws route53 list-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --query 'ResourceRecordSets[?Failover]'

# Both PRIMARY and SECONDARY should exist
```

---

## COST OPTIMIZATION

```
Hosted Zone:         $0.50/month
Queries:             $0.40 per million
Health Check:        $0.50/month each

Cost reduction:
1. Use longer TTL (reduce queries 80%)
2. Consolidate health checks (only on failover records)
3. Use Alias records (don't count as queries!)
4. Minimize number of routing policies

Example savings:
- 1000 hosted zones: $500/month (fixed)
- 1 billion queries: $400/month
- 10 health checks: $5/month
- Total: $905/month

Optimization:
- TTL 300 → 3600: Save $300/month (80% less queries)
- Remove unnecessary health checks: Save $2.50/month
- Total saved: ~$300/month
```

---

## Summary Table

| Feature | Use Case |
|---------|----------|
| **Simple** | Single server |
| **Weighted** | Canary deployment (10% new, 90% old) |
| **Latency** | Global app (route to nearest) |
| **Failover** | HA (primary + backup) |
| **Geolocation** | Compliance (data residency) |
| **Geoproximity** | Expand/shrink regions |
| **Multi-Value** | Simple load balancing (up to 8 records) |
| **Alias** | AWS resources (ALB, CloudFront, S3) |

