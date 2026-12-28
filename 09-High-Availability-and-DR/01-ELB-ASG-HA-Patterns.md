# High Availability & Scalability — ELB and ASG Guide

> **Notion tip:** Type /table of contents at the top of this page to get a clickable outline of all sections.

---

## FUNDAMENTAL CONCEPTS — HIGH AVAILABILITY & SCALABILITY

### The Problem: Why Systems Fail

```
Everything fails, eventually. AWS is built on this assumption.

Types of failure:
├─ Hardware failure: Disk dies, server crashes, network card fails
│  ├─ Frequency: Common (thousands of servers → daily hardware failures)
│  └─ AWS handles: Automatically replaces failed hardware
├─ Software failure: Bug, memory leak, deadlock, crash
│  ├─ Frequency: Common (every application has bugs)
│  └─ YOU handle: Health checks, auto-restart, rolling deployments
├─ Network failure: Packet loss, DNS outage, BGP misconfiguration
│  ├─ Frequency: Occasional (minutes per year)
│  └─ AWS + YOU handle: Multi-AZ, redundant paths
├─ AZ failure: Entire data center loses power, cooling, connectivity
│  ├─ Frequency: Rare (hours per decade)
│  └─ YOU handle: Multi-AZ architecture
├─ Region failure: Entire region unavailable
│  ├─ Frequency: Very rare (but has happened)
│  └─ YOU handle: Multi-region architecture
└─ Human error: Misconfiguration, accidental deletion
   ├─ Frequency: Most common cause of outages (70%+)
   └─ YOU handle: IaC, guardrails, approval processes

The only way to be highly available = PLAN FOR FAILURE AT EVERY LAYER
```

### What High Availability (HA) Actually Means

```
HA = System continues operating when COMPONENTS fail
├─ NOT about preventing failure (impossible)
├─ ABOUT surviving failure (automatic recovery)
├─ Measured in "nines" of uptime:

99% uptime    = 3.65 days downtime/year    = "two nines"
99.9% uptime  = 8.77 hours downtime/year   = "three nines"
99.95% uptime = 4.38 hours downtime/year
99.99% uptime = 52.6 minutes downtime/year = "four nines"
99.999% uptime = 5.26 minutes downtime/year = "five nines"

Each additional "9" = ~10x more expensive

What "available" means in practice:
├─ Users can reach the service
├─ Service responds correctly (not just 200 OK with errors)
├─ Response time is acceptable (not 30-second timeouts)
└─ All critical features work (partial may be acceptable)

HA building blocks in AWS:
├─ Multiple AZs: Survive data center failure
├─ Load balancers: Distribute traffic, detect failures
├─ Auto Scaling: Replace failed instances automatically
├─ Managed services: RDS Multi-AZ, DynamoDB, S3 (built-in HA)
├─ Health checks: Detect failures within seconds
└─ DNS failover: Route traffic away from failed regions
```

### What Scalability Actually Means

```
Scalability = System handles MORE LOAD by adding resources

Two types:

Vertical Scaling (Scale UP):
├─ Make the existing machine bigger
├─ t3.micro → m5.4xlarge → m5.24xlarge
├─ Pro: Simple (no code changes)
├─ Con: There IS a maximum instance size
├─ Con: Usually requires downtime (stop → resize → start)
├─ Con: Single point of failure (one big machine)
├─ Use when: Database (hard to distribute), legacy app
└─ Exam signal: "Single instance", "can't modify application"

Horizontal Scaling (Scale OUT):
├─ Add more machines of same size
├─ 1 instance → 5 instances → 50 instances → 500 instances
├─ Pro: Virtually unlimited (add as many as needed)
├─ Pro: No downtime (add new while existing run)
├─ Pro: Fault tolerant (lose one, others handle traffic)
├─ Con: Application must be STATELESS (no local sessions)
├─ Con: Need load balancer to distribute traffic
├─ Use when: Web servers, API servers, workers
└─ Exam default: Horizontal is ALWAYS preferred unless stated otherwise

Elasticity = AUTOMATIC scaling based on demand:
├─ Morning: 2 instances (low traffic)
├─ Noon: 10 instances (peak traffic)
├─ Night: 2 instances (low traffic)
├─ You pay only for what you use
├─ Tools: Auto Scaling Groups, Lambda (inherently elastic)
└─ This is the cloud's key advantage over on-premises

Stateless vs Stateful (critical for scaling):
├─ STATELESS: Instance stores nothing locally
│  ├─ Session in ElastiCache, data in RDS/DynamoDB
│  ├─ Any instance can handle any request
│  ├─ Can add/remove instances freely
│  └─ REQUIRED for horizontal scaling
├─ STATEFUL: Instance stores data locally
│  ├─ User session in memory, files on local disk
│  ├─ Losing this instance = losing that data
│  ├─ Can't easily add/remove instances
│  └─ Must be refactored for horizontal scaling
└─ Exam: "Application stores session on instance" = problem for scaling
```

### How ELB, ASG, and Multi-AZ Work Together

```
The HA triad:

ELB (Elastic Load Balancer):
├─ WHAT: Distributes incoming traffic across instances
├─ WHY: No single point of failure, even traffic distribution
├─ HOW: Health checks → only sends traffic to healthy instances
├─ Types:
│  ├─ ALB: HTTP/HTTPS (Layer 7) — most common for web apps
│  ├─ NLB: TCP/UDP (Layer 4) — lowest latency, millions of req/sec
│  └─ GWLB: Gateway (Layer 3) — for firewalls/appliances
└─ Always Multi-AZ (runs in multiple AZs automatically)

ASG (Auto Scaling Group):
├─ WHAT: Automatically adjusts number of EC2 instances
├─ WHY: Match capacity to demand (save money + handle spikes)
├─ HOW: Rules based on metrics (CPU, request count, schedule)
├─ Config: Min=2, Desired=4, Max=10
│  ├─ Min: Never fewer than 2 (always running)
│  ├─ Desired: Normal state = 4 instances
│  └─ Max: Never more than 10 (cost control)
├─ Health checks: Replace unhealthy instances automatically
└─ Multi-AZ: Spreads instances across AZs evenly

Multi-AZ:
├─ WHAT: Run resources in 2+ Availability Zones
├─ WHY: Survive entire data center failure
├─ HOW: ALB routes to instances in both AZs
│  ├─ AZ-a healthy: Receives traffic ✓
│  ├─ AZ-b fails: ALB stops sending to AZ-b, AZ-a handles all
│  ├─ ASG launches replacements in AZ-a (or other healthy AZ)
│  └─ When AZ-b recovers: Traffic resumes, ASG rebalances
└─ Cost: Slightly more (run in 2 AZs instead of 1)

Together:
├─ ALB: Sends traffic to healthy instances
├─ ASG: Maintains the right number of instances
├─ Multi-AZ: Ensures failure of one AZ doesn't take down the app
└─ Result: Self-healing, auto-scaling, highly available system
```

---

## ELASTIC LOAD BALANCING (ELB)

### What is Load Balancing?

**Purpose**: Distribute incoming traffic across multiple instances

```
Without Load Balancer:
User → Single Instance
        └─ If instance fails → No service
        └─ Limited by single instance capacity

With Load Balancer:
Users → Load Balancer → Instance 1
                     ├─ Instance 2
                     ├─ Instance 3
                     └─ Instance 4

Benefits:
✅ No single point of failure (instance fails → others handle traffic)
✅ Better performance (traffic distributed)
✅ Enables horizontal scaling
```

### Four Types of Load Balancers

#### 1. Application Load Balancer (ALB) — Layer 7

**What it is**: Understands HTTP/HTTPS (application layer)

**Best for**: Web applications, microservices, REST APIs

```
Features:
✅ Routes based on hostname/path (application-aware)
✅ HTTP/HTTPS termination
✅ Good for: Web apps, APIs, microservices
✅ Port: 80 (HTTP), 443 (HTTPS)
✅ Latency: ~10-100ms

Routing capabilities:
├─ By hostname:    api.example.com → API servers
│                  www.example.com → Web servers
├─ By path:        /api/*          → API servers
│                  /images/*       → Image servers
└─ By HTTP header: User-Agent=mobile → Mobile optimized
```

**Example ALB setup**:
```
Users
  ↓
ALB (54.123.45.67)
  ↓
Routing Rules:
├─ example.com → Target Group: Web Servers (port 80)
├─ api.example.com → Target Group: API Servers (port 8080)
└─ admin.example.com → Target Group: Admin Servers (port 9000)
  ↓
Instances
├─ i-web1, i-web2, i-web3 (web servers)
├─ i-api1, i-api2 (API servers)
└─ i-admin1 (admin server)
```

#### 2. Network Load Balancer (NLB) — Layer 4

**What it is**: Ultra-high performance, handles any protocol (TCP/UDP)

**Best for**: Extreme performance, gaming, IoT, non-HTTP protocols

```
Features:
✅ Ultra-low latency (microseconds)
✅ Handles millions of requests/second
✅ Supports TCP, UDP, TLS
✅ Good for: Gaming, IoT, financial trading, streaming
✅ Port: Any (80, 443, 27017, 3306, etc.)
✅ Latency: < 100 microseconds

Performance:
- ALB: 400k requests/sec
- NLB: 1M+ requests/sec (100x faster!)
```

**Example NLB setup**:
```
NLB (Gaming Server Load Balancer)
├─ Gaming clients (millions)
├─ Ultra-low latency required
└─ Routes to Gaming Servers
   ├─ i-game1 (50k connections)
   ├─ i-game2 (50k connections)
   └─ i-game3 (50k connections)

Traffic distribution:
Player 1 → i-game1
Player 2 → i-game2
Player 3 → i-game3
(Connections maintained, not HTTP requests)
```

#### 3. Classic Load Balancer (CLB) — Layer 4 + Layer 7

**What it is**: Older, simpler load balancer (legacy)

```
Features:
✅ Supports HTTP/HTTPS and TCP
❌ Basic routing (no hostname/path based)
❌ Older technology
❌ Limited features

Status: ⚠️ DEPRECATED
Use ALB instead for web apps
Use NLB instead for extreme performance
```

#### 4. Gateway Load Balancer (GLB) — Layer 3

**What it is**: Routes traffic through network appliances (firewalls, IDS)

```
Use case: ⚡ Very specialized
├─ Centralized security appliances
├─ Network packet inspection
├─ Compliance requirements
└─ Not common for typical apps
```

---

### ALB vs NLB — Detailed Comparison

| Feature | ALB | NLB |
|---------|-----|-----|
| **Layer** | 7 (Application) | 4 (Transport) |
| **Protocol** | HTTP/HTTPS | TCP/UDP/TLS |
| **Requests/sec** | 400k | 1M+ |
| **Latency** | 10-100ms | < 100μs |
| **Routing** | Hostname/path/header | IP/port/protocol |
| **Use Case** | Web apps, APIs | Gaming, IoT, extreme perf |
| **Cost** | $$ | $$$$ |
| **Complexity** | Simple | Complex |

**Decision tree**:
```
What's your workload?
│
├─ Web application, REST API, microservices
│  └─ Use ALB ⭐ (most common)
│
├─ Real-time, extreme performance, millions req/sec
│  └─ Use NLB
│
├─ Gaming, IoT, financial trading
│  └─ Use NLB
│
└─ Legacy application (before 2015)
   └─ Use CLB (then migrate to ALB)
```

---

### ALB Deep Dive — Most Common

#### Creating ALB

```bash
# Step 1: Create security group for ALB
aws ec2 create-security-group --group-name alb-sg \
  --description "ALB security group"
# sg-alb

# Step 2: Allow HTTP/HTTPS inbound
aws ec2 authorize-security-group-ingress --group-id sg-alb \
  --protocol tcp --port 80 --cidr 0.0.0.0/0

aws ec2 authorize-security-group-ingress --group-id sg-alb \
  --protocol tcp --port 443 --cidr 0.0.0.0/0

# Step 3: Create ALB
aws elbv2 create-load-balancer \
  --name my-alb \
  --subnets subnet-public-1a subnet-public-1b \
  --security-groups sg-alb \
  --scheme internet-facing \
  --tags 'Key=Name,Value=my-alb'

# Output: LoadBalancerArn, DNSName (my-alb-123456.us-east-1.elb.amazonaws.com)
```

#### Creating Target Groups

**What it is**: Group of instances to receive traffic

```bash
# Create target group for web servers
aws elbv2 create-target-group \
  --name web-servers \
  --protocol HTTP \
  --port 80 \
  --vpc-id vpc-12345 \
  --health-check-protocol HTTP \
  --health-check-path / \
  --health-check-interval-seconds 30 \
  --health-check-timeout-seconds 5 \
  --healthy-threshold-count 2 \
  --unhealthy-threshold-count 3

# Output: TargetGroupArn: arn:aws:elasticloadbalancing:...

# Register instances
aws elbv2 register-targets \
  --target-group-arn arn:aws:elasticloadbalancing:... \
  --targets Id=i-web1 Id=i-web2 Id=i-web3 Port=80
```

#### Creating Listeners & Rules

**Listener**: Checks for incoming traffic on specific port

```bash
# Step 1: Create HTTP listener (port 80)
aws elbv2 create-listener \
  --load-balancer-arn arn:aws:elasticloadbalancing:... \
  --protocol HTTP \
  --port 80 \
  --default-actions Type=forward,TargetGroupArn=arn:aws:elasticloadbalancing:...

# Output: ListenerArn
```

**Rules**: Route traffic based on hostname, path, header

```bash
# Route rule: Hostname-based routing
aws elbv2 create-rule \
  --listener-arn arn:aws:elasticloadbalancing:... \
  --conditions Field=host-header,Values=api.example.com \
  --priority 1 \
  --actions Type=forward,TargetGroupArn=arn:for-api-servers

# Route rule: Path-based routing
aws elbv2 create-rule \
  --listener-arn arn:aws:elasticloadbalancing:... \
  --conditions Field=path-pattern,Values=/api/* \
  --priority 2 \
  --actions Type=forward,TargetGroupArn=arn:for-api-servers

# Route rule: HTTP header
aws elbv2 create-rule \
  --listener-arn arn:aws:elasticloadbalancing:... \
  --conditions Field=http-header,HttpHeaderConfig=Name:User-Agent,Values=mobile \
  --priority 3 \
  --actions Type=forward,TargetGroupArn=arn:for-mobile-servers
```

#### Health Checks

**Purpose**: Monitor instance health, remove unhealthy ones

```bash
# Health check configuration
aws elbv2 modify-target-group \
  --target-group-arn arn:aws:elasticloadbalancing:... \
  --health-check-protocol HTTP \
  --health-check-path /health \
  --health-check-interval-seconds 30 \
  --health-check-timeout-seconds 5 \
  --healthy-threshold-count 2 \
  --unhealthy-threshold-count 3

# How it works:
# Every 30 seconds:
#   ALB sends HTTP GET /health to instance
#   If response: 200-299 → Healthy
#   If no response or error → Unhealthy
#
# If 3 checks fail → Remove from load balancer
# If instance recovers, 2 checks pass → Add back

# Inside application (example)
# GET /health endpoint should respond:
# {
#   "status": "healthy",
#   "db": "connected",
#   "memory": "50%"
# }
```

#### HTTPS/TLS Termination

**What it is**: ALB terminates HTTPS, talks to instances over HTTP

```
Internet (HTTPS, encrypted)
    ↓
ALB (terminates HTTPS, decrypts)
    ↓
Instances (HTTP, plain text, private network)

Benefits:
✅ Encryption handled by ALB (not instances)
✅ Instances don't need SSL certificates
✅ ALB can do SSL termination for multiple instances
```

**Setup HTTPS on ALB**:

```bash
# Create HTTPS listener
aws elbv2 create-listener \
  --load-balancer-arn arn:aws:elasticloadbalancing:... \
  --protocol HTTPS \
  --port 443 \
  --certificates CertificateArn=arn:aws:acm:... \
  --default-actions Type=forward,TargetGroupArn=arn:...

# Redirect HTTP → HTTPS
aws elbv2 create-rule \
  --listener-arn arn-http-listener \
  --conditions Field=path-pattern,Values='/*' \
  --priority 1 \
  --actions Type=redirect,RedirectConfig='Protocol=HTTPS,Port=443,StatusCode=HTTP_301'
```

---

## AUTO SCALING GROUPS (ASG)

### What is Auto Scaling?

**Purpose**: Automatically add/remove instances based on demand

```
No Auto Scaling:
- Web server capacity fixed (5 instances)
- Peak hours: Overloaded, slow
- Off-peak: Wasted money

With Auto Scaling:
- Minimum: 2 instances (always running)
- Maximum: 20 instances (limit)
- Desired: Adjusts based on load

Peak load (9am):   Automatically add instances (5 → 10)
Off-peak (2am):    Automatically remove instances (5 → 2)
```

### ASG Components

#### 1. Launch Template

**What it is**: Configuration template for instances (like AMI but more flexible)

```bash
# Create launch template
aws ec2 create-launch-template \
  --launch-template-name web-app \
  --launch-template-data '{
    "ImageId": "ami-0c55b159cbfafe1f0",
    "InstanceType": "t3.micro",
    "SecurityGroupIds": ["sg-web"],
    "IamInstanceProfile": {"Name": "web-app-role"},
    "UserData": "IyEvYmluL2Jhc2gKc3VkbyB5dW0gdXBkYXRlIC15CnN1ZG8geXVtIGluc3RhbGwgaHR0cGQgLXkK..."
  }'

# Output: LaunchTemplateId: lt-12345

# Use launch template in ASG (see below)
```

#### 2. Scaling Policy

**What it is**: Rules for when to add/remove instances

**Three types of policies**:

##### Target Tracking Scaling (Recommended)

```
Goal: Keep CPU at 70%

Algorithm:
- If CPU > 70% → Add instances
- If CPU < 70% → Remove instances (gradually)

Setup:
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name web-app-asg \
  --policy-name cpu-tracking \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{
    "PredefinedMetricSpecification": {
      "PredefinedMetricType": "ASGAverageCPUUtilization"
    },
    "TargetValue": 70.0,
    "ScaleOutCooldown": 300,
    "ScaleInCooldown": 300
  }'

Benefits:
✅ Simple (just set target)
✅ AWS handles scaling logic
✅ Works well for most workloads
```

##### Step Scaling

```
Manual threshold rules:

CPU 50-70%   → Do nothing
CPU 70-80%   → Add 1 instance
CPU 80-90%   → Add 2 instances
CPU > 90%    → Add 4 instances (scale up fast)

CPU < 50%    → Remove 1 instance (scale down slowly)

Setup:
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name web-app-asg \
  --policy-name cpu-step \
  --policy-type StepScaling \
  --adjustment-type ChangeInCapacity \
  --metric-aggregation-type Average \
  --step-adjustments \
    MetricIntervalLowerBound=0,MetricIntervalUpperBound=20,AdjustmentValue=0 \
    MetricIntervalLowerBound=20,MetricIntervalUpperBound=30,AdjustmentValue=1 \
    MetricIntervalLowerBound=30,AdjustmentValue=2
```

##### Scheduled Scaling

```
Fixed schedule:

9am   → Scale up (5 → 20 instances)
5pm   → Scale down (20 → 5 instances)
10pm  → Scale down (5 → 2 instances)

Setup:
aws autoscaling put-scheduled-update-group-action \
  --auto-scaling-group-name web-app-asg \
  --scheduled-action-name morning-scale-up \
  --recurrence "0 9 * * MON-FRI" \
  --min-size 5 \
  --max-size 20 \
  --desired-capacity 15
```

#### 3. Health Check Type

**Critical setting**: Determines when to replace instances

```
EC2 Health Check (Default):
✅ Checks: Instance runs
❌ Problem: Instance might be running but not healthy
❌ Result: Load balancer fails but ASG keeps it

ELB Health Check (Recommended):
✅ Checks: Application responds
✅ Result: Unhealthy app → ASG replaces instance
```

**Setting health check type**:

```bash
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name web-app-asg \
  --launch-template LaunchTemplateName=web-app,Version='$Latest' \
  --min-size 2 \
  --max-size 20 \
  --desired-capacity 5 \
  --health-check-type ELB \
  --health-check-grace-period 300 \
  --vpc-zone-identifier subnet-public-1a,subnet-public-1b,subnet-public-1c \
  --target-group-arns arn:aws:elasticloadbalancing:...
```

#### 4. Lifecycle Hooks

**What it is**: Custom actions when scaling up/down

```
Scenario: Web servers download large config file on startup

Without lifecycle hook:
- Launch instance
- Instance boots, becomes available
- Traffic routed to instance immediately
- Instance still downloading config → Errors!

With lifecycle hook:
- Launch instance
- Trigger lifecycle hook
- Run custom script: "Wait for config download"
- Instance fully ready
- Mark lifecycle action complete
- Instance receives traffic
```

**Using lifecycle hooks**:

```bash
# Create lifecycle hook
aws autoscaling put-lifecycle-hook \
  --auto-scaling-group-name web-app-asg \
  --lifecycle-hook-name startup-hook \
  --lifecycle-transition autoscaling:EC2_INSTANCE_LAUNCHING \
  --heartbeat-timeout 300 \
  --default-result CONTINUE

# Inside instance, when ready
aws autoscaling complete-lifecycle-action \
  --lifecycle-action-result CONTINUE \
  --lifecycle-hook-name startup-hook \
  --auto-scaling-group-name web-app-asg \
  --instance-id i-123
```

---

### Creating ASG Step-by-Step

```bash
# Step 1: Create launch template
aws ec2 create-launch-template \
  --launch-template-name web-servers \
  --launch-template-data '{
    "ImageId": "ami-0c55b159cbfafe1f0",
    "InstanceType": "t3.micro",
    "SecurityGroupIds": ["sg-web"],
    "MetadataOptions": {"HttpTokens": "required"},
    "IamInstanceProfile": {"Name": "web-role"}
  }'

# Step 2: Create target group for ALB
aws elbv2 create-target-group \
  --name web-servers \
  --protocol HTTP \
  --port 80 \
  --vpc-id vpc-12345 \
  --health-check-path / \
  --health-check-interval-seconds 30 \
  --healthy-threshold-count 2 \
  --unhealthy-threshold-count 3

# Step 3: Create ALB
aws elbv2 create-load-balancer \
  --name my-alb \
  --subnets subnet-public-1a subnet-public-1b subnet-public-1c \
  --security-groups sg-alb \
  --scheme internet-facing

# Step 4: Create ALB listener
aws elbv2 create-listener \
  --load-balancer-arn arn:aws:elasticloadbalancing:... \
  --protocol HTTP \
  --port 80 \
  --default-actions Type=forward,TargetGroupArn=arn:target-group

# Step 5: Create Auto Scaling Group
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name web-app-asg \
  --launch-template LaunchTemplateName=web-servers,Version='$Latest' \
  --min-size 2 \
  --max-size 20 \
  --desired-capacity 5 \
  --health-check-type ELB \
  --health-check-grace-period 300 \
  --vpc-zone-identifier subnet-public-1a,subnet-public-1b,subnet-public-1c \
  --target-group-arns arn:aws:elasticloadbalancing:...

# Step 6: Create scaling policy (target CPU 70%)
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name web-app-asg \
  --policy-name target-tracking \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{
    "PredefinedMetricSpecification": {"PredefinedMetricType": "ASGAverageCPUUtilization"},
    "TargetValue": 70.0
  }'

# Result: Fully scalable, load-balanced web application!
```

---

## HA ARCHITECTURE PATTERNS

### Pattern 1: Simple HA (Single AZ)

```
┌─────────────────────────────────────┐
│         Public Subnet (1a)          │
├─────────────────────────────────────┤
│                                     │
│    ALB (54.123.45.67)              │
│    ↓                               │
│    ┌─────────────────────────────┐ │
│    │  Target Group: Port 80      │ │
│    │  ├─ i-web1 (running)        │ │
│    │  ├─ i-web2 (running)        │ │
│    │  └─ i-web3 (running)        │ │
│    └─────────────────────────────┘ │
│                                     │
│    ASG: min=2, max=20, desired=3   │
│    Scaling: CPU target 70%         │
│                                     │
└─────────────────────────────────────┘

Availability: 99% (not 99.99%)
Risk: Entire AZ goes down → No service
```

### Pattern 2: Multi-AZ HA (Recommended)

```
┌────────────────────────────────────────────────────────┐
│                        VPC                              │
├──────────────────────┬──────────────────────────────────┤
│  Public Subnet (1a)  │   Public Subnet (1b)             │
├──────────────────────┼──────────────────────────────────┤
│                      │                                   │
│  ALB (Primary)       │    ALB Backup                     │
│  54.123.45.67        │    (Auto-failover)               │
│  ↓                   │    ↓                             │
│  ┌──────────────┐    │    ┌──────────────┐              │
│  │ TG: Port 80  │    │    │ TG: Port 80  │              │
│  │ ├─ i-web1    │    │    │ ├─ i-web4    │              │
│  │ ├─ i-web2    │    │    │ ├─ i-web5    │              │
│  │ └─ i-web3    │    │    │ └─ i-web6    │              │
│  └──────────────┘    │    └──────────────┘              │
│                      │                                   │
│  ASG: min=2, max=20  │    ASG: min=2, max=20           │
│  Subnets: 1a, 1b     │    Subnets: 1a, 1b             │
│                      │                                   │
└──────────────────────┴──────────────────────────────────┘

Availability: 99.99% (four nines)
Risk: Survives entire AZ failure
```

### Pattern 3: Global HA (Multi-Region)

```
┌────────────────────────────────┐       ┌────────────────────────────────┐
│    US-East-1 Region            │       │    EU-West-1 Region            │
├────────────────────────────────┤       ├────────────────────────────────┤
│                                │       │                                 │
│  ALB (54.123.45.67)            │       │  ALB (52.200.100.50)           │
│  Auto Scaling Group            │       │  Auto Scaling Group            │
│  - i-web1, i-web2, i-web3      │       │  - i-web4, i-web5, i-web6     │
│  - Database (RDS Multi-AZ)     │       │  - Database Replica (read)     │
│                                │       │                                 │
├────────────────────────────────┤       ├────────────────────────────────┤

      ↑                                         ↑
      └─────────────────────┬───────────────────┘
                            │
                    Route 53 (DNS)
                    Geolocation routing:
                    - US users → US-East-1
                    - EU users → EU-West-1
                    - Automatic failover

Availability: 99.999% (five nines!)
Risk: Survives entire region failure
```

---

## RTO & RPO FRAMEWORK (Advanced Theory)

### Core Concepts

```
RTO (Recovery Time Objective):
├─ "How fast must we recover?"
├─ Measured in: Minutes, hours, days
├─ Example: RTO = 1 hour (must be back up within 1 hour)
├─ Affects: Cost (faster = more expensive)
└─ Exam critical: Heavily tested

RPO (Recovery Point Objective):
├─ "How much data can we afford to lose?"
├─ Measured in: Minutes, hours, data volume
├─ Example: RPO = 15 minutes (can lose up to 15 min of data)
├─ Affects: Replication strategy & backup frequency
└─ Exam critical: Often combined with RTO

RTO/RPO Matrix:
              RPO (data loss tolerance)
              Low (5min)  Medium (1h)  High (1 day)
              ─────────────────────────────────────
RTO Low       ⭐⭐⭐      ⭐⭐        ⭐
RTO Medium    ⭐⭐        ⭐          ○
RTO High      ⭐          ○           ○

Legend:
⭐⭐⭐ = Expensive (continuous replication, active-active)
⭐⭐ = Moderate (read replicas, hourly snapshots)
⭐ = Cheap (daily backups, manual recovery)
○ = Not recommended

Exam scenario: "Need RTO=1h, RPO=15min"
├─ Cost: Medium-High
├─ Solution: Multi-AZ + read replicas + hourly snapshots
└─ Failover: Automated within 1 hour
```

### Disaster Recovery Strategies

```
Strategy 1: Backup & Restore (Cheapest)
├─ RTO: 4-24 hours (manual restore from backup)
├─ RPO: 1-24 hours (depends on backup frequency)
├─ Cost: Minimal ($100-500/month)
├─ Setup time: Hours
├─ Automation: Minimal (manual recovery)
└─ Use case: Non-critical apps, startups

Implementation:
├─ Daily backup to S3 (lifecycle to Glacier)
├─ Document recovery process
├─ Test recovery quarterly
├─ CloudFormation template for rapid redeploy
└─ Cost: S3 storage only (~$1-5/month)

Strategy 2: Pilot Light
├─ RTO: 15-60 minutes (core running, compute must start)
├─ RPO: Minutes (continuous async replication for core data)
├─ Cost: Moderate ($500-2000/month)
├─ Setup time: Days
├─ Key idea: Only CORE components run (database, DNS)
│  NO application/compute servers running until failover
└─ Use case: Business-critical apps that can tolerate minutes of downtime

Implementation:
├─ Primary region: Fully operational
├─ Secondary region: ONLY database replica + AMIs ready
├─ RDS cross-region read replica (asynchronous replication)
├─ AMIs pre-built for app/web tiers (but not running)
├─ On failover: Launch instances from AMIs, promote DB replica
├─ Route53 failover: Switches DNS on health check failure
└─ Failover process: 15-60 min (launch instances + promote DB + DNS)

Pilot Light vs Warm Standby (exam trap — know the difference):
├─ Pilot Light: Compute is OFF in standby (only DB replicating)
├─ Warm Standby: Compute is ON but scaled DOWN in standby
├─ Pilot Light RTO: Longer (must launch compute)
├─ Warm Standby RTO: Shorter (just scale up)

Strategy 3: Warm Standby
├─ RTO: 5-15 minutes (standby already running, scale up)
├─ RPO: Seconds to minutes (asynchronous replication)
├─ Cost: High ($2000-5000/month)
├─ Setup time: Weeks (maintain both regions)
├─ Key idea: Fully functional copy at REDUCED scale
│  Can handle some traffic immediately on failover
└─ Use case: Critical financial, healthcare apps

Implementation:
├─ Primary: 100% capacity
├─ Secondary: 10-25% capacity (minimum viable, running)
├─ RDS cross-region read replica (asynchronous — NOT synchronous)
├─ Or Aurora Global Database (sub-second async replication)
├─ Route53 weighted routing: 100/0 normally, shift on failover
├─ On failover: Scale up secondary ASG, promote DB replica
└─ Failover: 5-15 min (scale + promote + DNS)

EXAM TRAP: RDS cross-region is ALWAYS asynchronous
├─ Multi-AZ within one region: Synchronous (zero RPO)
├─ Cross-region read replica: Asynchronous (RPO = replication lag)
├─ Aurora Global: Asynchronous but typically <1 second lag
└─ For synchronous cross-region: Not natively available in RDS

Strategy 4: Active-Active (Multi-Site)
├─ RTO: Seconds (automatic, no failover needed)
├─ RPO: Seconds (continuous bi-directional async replication)
├─ Cost: Very High ($5000-20000+/month)
├─ Setup time: Months (complex architecture)
├─ Automation: Very High (fully automatic)
└─ Use case: SaaS with global users, trading platforms

Implementation:
├─ Both regions: 100% capacity
├─ Both active: Handle traffic simultaneously
├─ DynamoDB Global Tables: Bi-directional async replication
│  (replication lag typically <1 second, can be seconds under load)
├─ Route53 latency or geolocation routing
├─ App logic: MUST handle eventual consistency + conflict resolution
├─ DynamoDB conflict resolution: Last-writer-wins (by timestamp)
├─ Failover: Automatic (Route53 detects and reroutes in seconds)

CRITICAL for Active-Active:
├─ Database must support multi-master writes
│  ├─ DynamoDB Global Tables: Yes (built-in)
│  ├─ Aurora Global: No (single writer, can forward)
│  ├─ RDS: No (single writer only)
│  └─ Custom: Possible with conflict resolution logic
├─ Application must handle stale reads (eventual consistency)
├─ Idempotency required (same request might execute in both regions)
└─ Testing is extremely complex (partition scenarios)

Comparison: Cost vs Availability
├─ Backup & Restore: $100/mo → 99% availability
├─ Pilot Light: $500-2000/mo → 99.9% availability
├─ Warm Standby: $2000-5000/mo → 99.95% availability
├─ Active-Active: $5000+/mo → 99.99% availability
```

### Calculating RTO & RPO

```
RTO Components:

Time to detect failure:
├─ Health checks: Route53 (30-60 seconds)
├─ Application logs: Manual (5-30 minutes)
└─ Monitoring alert: CloudWatch (1-5 minutes)

Time to provision resources:
├─ Cold start (from backup): 30-60 minutes
├─ Warm start (standby exists): 5-10 minutes
├─ Hot standby (already running): 1-2 minutes
└─ Auto-scaling (gradual): 5-15 minutes

Time to recover data:
├─ From S3 snapshot: 10-30 minutes (restore)
├─ From RDS replica: <1 minute (promote)
├─ From DynamoDB backup: 10-15 minutes (restore)
└─ From regular backups: 60-120 minutes

Total RTO = Detection + Provisioning + Recovery
Example calculation:
├─ Detection: 2 minutes (health check)
├─ Provisioning: 10 minutes (auto-scaling)
├─ Recovery: 5 minutes (promote read replica)
└─ Total RTO: 17 minutes

RPO Components:

Backup frequency:
├─ Hourly: RPO = 1 hour
├─ 15-minute interval: RPO = 15 minutes
├─ Continuous replication: RPO = Seconds
└─ Cost: Doubles for each 2x frequency

Replication lag:
├─ Synchronous: RPO ≈ 0 (but higher latency)
├─ Asynchronous: RPO ≈ Replication lag (usually <1 min)
├─ Batch: RPO ≈ Batch interval (5-60 min)
└─ Streaming: RPO < 1 minute

Total RPO = Backup interval + Replication lag + In-flight data
Example calculation:
├─ Replication: RDS read replica (asynchronous, <1 min lag)
├─ Snapshots: Every 15 minutes
├─ Failure during write: Last snapshot + 15 min of data
└─ Total RPO: 15 minutes (at snapshot + replication lag)
```

### Choosing Strategy

```
Decision framework:

Step 1: Business requirement
├─ What's acceptable downtime? (RTO)
├─ What's acceptable data loss? (RPO)
└─ Document in SLA

Step 2: Calculate cost per hour downtime
├─ Revenue lost per hour: $10,000/hour
├─ One day downtime cost: $240,000
├─ Annual downtime risk: $240k × probability
└─ Compare against HA cost

Step 3: Select strategy
├─ If RTO > 24 hours & RPO > 24 hours: Backup & Restore
├─ If RTO = 1-4 hours & RPO = 1 hour: Pilot Light
├─ If RTO = 15-60 min & RPO = 5-15 min: Warm Standby
├─ If RTO < 10 min & RPO < 5 min: Active-Active
└─ If unsure: Default to Warm Standby (balanced cost/benefit)

Exam trap: "Highest availability"
├─ NOT: Use active-active everywhere
├─ INSTEAD: RTO/RPO should match business need
├─ Cost matters: Over-engineering is wasteful

Exam scenario: "Website needs 99.9% uptime"
├─ 99.9% = 43 minutes/month downtime
├─ 99.99% = 4.3 minutes/month downtime
├─ 99.999% = 26 seconds/month downtime
└─ Each level = ~10x more expensive
```

---

## HIGH AVAILABILITY COST CALCULATION

### Cost Models

```
Cost factors:

1. Infrastructure (redundancy cost)
   ├─ Single AZ: $100/month (baseline)
   ├─ Multi-AZ (standby): +$50/month (10% overhead)
   ├─ Multi-Region (standby): +$500/month (100% overhead)
   ├─ Multi-Region (active-active): +$600/month (120% overhead)
   └─ Each level = ~10x failure risk reduction

2. Data replication
   ├─ RDS read replica (same region): +$150/month
   ├─ RDS read replica (cross-region): +$150 + $20/GB/month transfer
   ├─ DynamoDB Global Tables: +100% (run in both regions)
   ├─ S3 Cross-Region Replication: +$0.02/GB transferred
   └─ Continuous replication = expensive

3. Monitoring & automation
   ├─ CloudWatch alarms: $0.10 each (~$10/month)
   ├─ Route53 health checks: $0.50/month each
   ├─ Lambda for failover automation: $0 (most cases)
   └─ Operational overhead: Hours/month

4. Testing & maintenance
   ├─ Failover tests: Requires skilled ops (10 hours/quarter)
   ├─ Documentation: 20 hours initial
   ├─ Runbooks: Ongoing updates
   └─ Hidden cost: Most expensive
```

### Cost Comparison Example

```
Baseline: Single-AZ e-commerce site
├─ ALB: $20/month
├─ 2× EC2 (t3.medium): $60/month
├─ RDS Multi-AZ: $200/month
├─ NAT Gateway: $32/month
├─ Monitoring: $10/month
└─ Total: $322/month

Scenario A: Multi-AZ (Recommended baseline)
├─ ALB (Multi-AZ): +$5/month
├─ EC2 (2 more in 2nd AZ): +$60/month
├─ RDS (already Multi-AZ): +$0
├─ NAT Gateways (2 instead of 1): +$32/month
├─ Route53 failover: +$5/month
└─ Cost increase: +$102/month → 32% overhead
└─ Benefit: 99.95% → 99.99% availability

Scenario B: Warm Standby (Multi-Region)
├─ Secondary VPC setup: +$100/month
├─ EC2 in secondary (2×): +$60/month
├─ RDS read replica: +$150/month
├─ Data transfer (DR): +$50/month
├─ Route53 geolocation: +$5/month
├─ Automation/testing: +$100/month (ops)
└─ Cost increase: +$465/month → 144% overhead
└─ Benefit: 99.99% → 99.999% availability

Scenario C: Active-Active (Multi-Region)
├─ Secondary fully operational: +$300/month
├─ DynamoDB Global Tables: +100% (double)
├─ Bi-directional replication: +$100/month
├─ Route53 weighted: +$5/month
├─ Ops/testing: +$150/month
└─ Cost increase: +$555/month → 172% overhead
└─ Benefit: Handle region failure instantly

Decision:
├─ $322 baseline: Most startups, internal apps
├─ $424 Multi-AZ: Most production apps (highly recommended)
├─ $787 Warm Standby: Business-critical apps
├─ $877 Active-Active: Global SaaS, trading platforms

Rule of thumb:
├─ Each 9 of availability = 10x cost
├─ 99% availability: Baseline cost
├─ 99.9%: 1.3x cost (Multi-AZ)
├─ 99.95%: 1.5x cost (Multi-AZ + better monitoring)
├─ 99.99%: 2.5x cost (Warm Standby)
└─ 99.999%: 5x+ cost (Active-Active + replication)
```

### Cost Optimization for HA

```
Reduce HA costs:

1. Right-size resources
   ├─ Standby doesn't need full capacity
   ├─ Scale up only when failover happens
   ├─ Save 30-50% on standby infrastructure
   └─ Trade-off: Failover takes 10-15 min instead of <1 min

2. Use Lambda for failover automation
   ├─ Replaces EC2 failover coordinator
   ├─ Saves $20-50/month
   ├─ Faster recovery (Lambda cold start < 3 sec)
   └─ Cost: $0 (included in free tier usually)

3. Consolidate monitoring
   ├─ One health check per critical resource
   ├─ NOT: Multiple redundant checks
   ├─ Saves $5-10/month
   └─ Trade-off: Slightly longer failure detection

4. Use managed services
   ├─ RDS Multi-AZ: AWS handles failover (reliable)
   ├─ NOT: Build custom failover with EC2
   ├─ Saves: Ops costs + complexity
   └─ Cost: Often cheaper than DIY

5. Optimize data transfer
   ├─ Compression before transfer (saves 50-70%)
   ├─ Cache data locally (reduce replication)
   ├─ Batch smaller updates
   └─ Save: $10-50/month in data transfer

Combined savings:
├─ 30-50% from right-sizing
├─ 10-20% from optimization
├─ 5-10% from consolidation
└─ Realistic savings: 40-60% from "best practices"
└─ Example: $787 → $315 (60% reduction)
```

---

## SERVICE-SPECIFIC RTO/RPO TABLE (Exam Reference)

```
Service              | Achievable RTO        | Achievable RPO         | Mechanism
─────────────────────────────────────────────────────────────────────────────────
RDS Multi-AZ         | 1-2 min (auto)        | 0 (synchronous)        | Automatic failover
RDS Cross-Region     | 5-10 min (manual)     | Minutes (async lag)    | Promote read replica
Aurora Multi-AZ      | <30 sec (auto)        | 0 (synchronous)        | Automatic failover
Aurora Global DB     | <1 min (managed)      | <1 sec typically       | Managed failover
DynamoDB             | 0 (always available)  | 0 (single-region)      | Multi-AZ by default
DynamoDB Global      | Seconds (auto)        | Seconds (async)        | Multi-region replication
S3                   | 0 (always available)  | 0 (11 nines durability)| Multi-AZ by default
S3 Cross-Region      | Seconds (auto)        | Minutes (async CRR)   | Cross-region replication
ElastiCache Redis    | Seconds (auto)        | Seconds (async)        | Multi-AZ with replicas
EFS                  | 0 (always available)  | 0 (synchronous)        | Multi-AZ by default
EC2 (single)         | Minutes (manual)      | Last backup            | Manual/ASG replacement
EC2 (ASG Multi-AZ)   | 1-5 min (auto)        | Stateless (0)          | Auto-replace unhealthy
Lambda               | 0 (always available)  | Stateless (0)          | Multi-AZ by default
ECS/Fargate          | 1-5 min (auto)        | Stateless (0)          | Service auto-recovery
Redshift             | Hours (restore)       | Hours (snapshot)       | Snapshot restore
OpenSearch           | Minutes (auto)        | 0 (Multi-AZ sync)     | Automated failover

Key exam patterns:
├─ "Need RPO = 0": Must use synchronous replication (Multi-AZ, same region)
├─ "Need RPO < 1 sec": Aurora Global Database
├─ "Need RPO < 1 min": DynamoDB Global Tables, RDS read replica
├─ "Need RTO < 1 min": Aurora Multi-AZ, DynamoDB, Lambda, S3
├─ "Need RTO < 5 min": RDS Multi-AZ, ASG, Aurora Global
└─ "Need both near-zero": DynamoDB Global + stateless compute (Lambda/Fargate)
```

---

## HEALTH CHECK DESIGN & FALSE POSITIVE PREVENTION

### Health Check Layers

```
Layer 1: Infrastructure health checks (AWS-managed)
├─ EC2 status checks: System + Instance (every 1 min)
├─ System: Hypervisor, network, power (AWS problem)
├─ Instance: OS, memory, disk (your problem)
├─ Auto-recovery: Reboot or replace (Auto Scaling)

Layer 2: Load balancer health checks
├─ ALB: HTTP GET to /health endpoint
├─ NLB: TCP connect or HTTP
├─ Interval: 5-300 seconds (default 30s)
├─ Unhealthy threshold: N consecutive failures (default 2)
├─ Healthy threshold: N consecutive passes (default 5)
├─ Grace period: Time after launch before checking (allow warmup)
├─ Deregistration delay: Time to drain connections (default 300s)

Layer 3: Route53 health checks
├─ Endpoint checks: HTTP/HTTPS/TCP to your endpoint
├─ Interval: 10 or 30 seconds
├─ Failure threshold: 3 consecutive failures = unhealthy
├─ String matching: Check response body for specific string
├─ Calculated: Combine multiple checks (e.g., 2 of 3 must pass)
├─ CloudWatch alarm: Trigger on metric threshold

Layer 4: Application-level checks (custom)
├─ Deep health: Check database connectivity, cache, dependencies
├─ Shallow health: Just return 200 OK (proves app is running)
├─ Liveness: "Am I alive?" (should restart if failing)
├─ Readiness: "Can I serve traffic?" (should not receive if failing)
```

### Preventing False Positives

```
Problem: Health check says "unhealthy" but service is fine
├─ Causes: Network blip, GC pause, slow dependency, cold start
├─ Impact: Unnecessary failover, downtime from the fix itself

Prevention strategies:

1. Set appropriate thresholds
   ├─ Don't mark unhealthy after 1 failure
   ├─ Use 2-3 consecutive failures before marking unhealthy
   ├─ ALB default: 2 unhealthy checks → 60s before action
   └─ Route53: 3 failures × 30s = 90s before failover

2. Set appropriate timeout
   ├─ Health check timeout must be < interval
   ├─ If app normally responds in 5s, set timeout to 10s
   ├─ NOT: Timeout 2s when app sometimes takes 5s under load
   └─ Account for P99 response time, not P50

3. Use shallow + deep checks separately
   ├─ ALB health check: Shallow (/health returns 200)
   ├─ Monitoring check: Deep (verify DB connection, cache, etc.)
   ├─ Why: ALB check removes instance from LB (fast, reversible)
   │  Deep failures should alert humans, not auto-remove
   └─ Prevents: One slow DB query killing all instances

4. Grace period after launch
   ├─ New instance needs time to warm up
   ├─ Set ASG health check grace period: 300-600s
   ├─ Don't check health during deployment
   └─ Prevents: ASG launching, checking, failing, replacing in a loop

5. Use composite health checks
   ├─ Route53 calculated: "2 of 3 regions must be healthy"
   ├─ Prevents: Single check failure triggering global failover
   └─ Cost: $1.50/month for calculated check

Exam scenario: "ASG keeps terminating and replacing instances"
├─ Likely: Health check failing during startup
├─ Fix: Increase health check grace period
├─ NOT: Disable health checks (defeats HA purpose)
```

---

## CASCADING FAILURE PREVENTION (SAP Critical)

### Understanding Cascading Failures

```
Cascading failure pattern:

1. One component degrades (e.g., database slow)
2. Callers retry → more load on degraded component
3. More components fail under retry storm
4. Entire system collapses

Example:
├─ RDS becomes slow (disk IOPS exhausted)
├─ App servers: Requests queue up, threads exhausted
├─ ALB: Health checks fail (app not responding)
├─ ALB: Removes all instances → 503 for all users
├─ Auto Scaling: Launches new instances → same problem
├─ Cascading: One slow DB → total outage
```

### Prevention Patterns

```
Pattern 1: Circuit Breaker
├─ Monitor failure rate to downstream service
├─ If failures > threshold: OPEN circuit (stop calling)
├─ Return cached/default response instead
├─ Periodically test: Can downstream respond? (HALF-OPEN)
├─ If yes: CLOSE circuit (resume normal calls)

States: CLOSED → OPEN → HALF-OPEN → CLOSED
├─ CLOSED: Normal operation (all requests pass through)
├─ OPEN: Fail fast (no requests to downstream)
├─ HALF-OPEN: Test with limited requests

AWS implementation:
├─ Step Functions: Built-in retry + catch + timeout
├─ App Mesh: Circuit breaker configuration
├─ Custom: Track failures in ElastiCache, trip at threshold

Pattern 2: Bulkhead (Isolation)
├─ Isolate components so failure doesn't spread
├─ Separate thread pools per downstream service
├─ If one pool exhausted → only that dependency affected
├─ Other dependencies continue working

AWS implementation:
├─ Separate Lambda functions per downstream
├─ Separate ECS services per downstream
├─ Separate connection pools per database
├─ Microservices: Each service independently deployable

Pattern 3: Retry with Exponential Backoff + Jitter
├─ Retry 1: Wait 1s
├─ Retry 2: Wait 2s + random jitter
├─ Retry 3: Wait 4s + random jitter
├─ Max retries: 3-5 (then fail)
├─ Jitter: Random ± 50% of delay (prevents thundering herd)

WITHOUT jitter: All retries hit at exactly 1s, 2s, 4s
├─ Synchronized retries → spike → cascade
WITH jitter: Retries spread across 0.5-1.5s, 1-3s, 2-6s
├─ Load distributed → no spike → recovery

AWS SDK: Built-in exponential backoff (default for all services)

Pattern 4: Timeout
├─ Every call to external service must have a timeout
├─ If no response within timeout → fail and free resources
├─ Without timeout: Thread waits forever → thread exhaustion
├─ Set timeout to: P99 response time × 2

Pattern 5: Load Shedding
├─ When overloaded: Reject some requests proactively
├─ Return 429 (Too Many Requests) or 503 (Service Unavailable)
├─ Serve remaining requests well rather than serve all badly
├─ AWS: API Gateway throttling, Lambda concurrency limits

Pattern 6: Queue-Based Load Leveling
├─ Put SQS between producer and consumer
├─ Spikes buffered in queue instead of hitting service
├─ Consumer processes at its own pace
├─ Queue grows during spike, drains after
└─ AWS: SQS → Lambda, SQS → ECS (auto-scaled)
```

---

## CAPACITY PLANNING FOR HA

```
Headroom calculation:

Rule: If you need N instances at peak, run N+1 normally
├─ N+1 means: One instance can fail without impacting capacity
├─ For Multi-AZ: Run at least 2 per AZ (N+2 total minimum)
├─ For multi-region: Enough in secondary to handle full load

Example:
├─ Peak load: 1000 req/sec
├─ Each instance: 200 req/sec
├─ Minimum instances: 1000/200 = 5
├─ With headroom (N+1): 6 instances
├─ Multi-AZ (2 AZs): 3 per AZ = 6 instances (can lose 1 AZ)
├─ Multi-AZ (3 AZs): 2 per AZ = 6 instances (can lose 1 AZ)

Scaling lag:
├─ Time from trigger to new instance ready
├─ EC2 launch: 2-5 minutes
├─ ECS task: 30-60 seconds
├─ Lambda: Milliseconds (but cold start 100ms-10s)
├─ Fargate: 30-90 seconds

Pre-warming strategies:
├─ Scheduled scaling: Scale up BEFORE expected peak (morning)
├─ Predictive scaling: ML-based (Auto Scaling feature)
├─ Warm pools: Pre-initialized instances ready to go
├─ Over-provisioning: Run at peak capacity always (expensive)

Exam scenario: "Application slow during morning traffic spike"
├─ Cause: Auto Scaling lag (scaling too late)
├─ Fix 1: Scheduled scaling (scale up at 7:30 AM)
├─ Fix 2: Predictive scaling (AWS learns pattern)
├─ Fix 3: Lower scaling threshold (trigger earlier)
├─ Fix 4: Warm pool (instances ready, just start)
├─ NOT: Increase max capacity alone (doesn't help speed)

Cost of headroom:
├─ N+1 overhead: ~20% extra cost
├─ Multi-AZ: 50-100% extra cost
├─ Multi-region: 100-200% extra cost
├─ Trade-off: Higher cost ↔ faster recovery
```

---

## BEST PRACTICES

### 1. Always Use Multi-AZ

```
✅ Deploy across multiple AZs
✅ Even if slightly more expensive
✅ Protects against data center failure

Cost difference:
- Single AZ: $100/month
- Multi-AZ: $110/month (+10%)
- Worth it for any production app
```

### 2. Connection Draining

**What it is**: Gracefully terminate instances

```
Without connection draining:
- Instance marked for termination
- ALB stops sending NEW requests
- BUT: Existing connections immediately close
- In-flight requests fail!

With connection draining (300 sec):
- Instance marked for termination
- ALB stops sending NEW requests
- WAITS: For existing connections to finish
- After 300 sec OR connections close: Kill instance
- Graceful shutdown!
```

**Enable connection draining**:

```bash
aws elbv2 modify-target-group-attributes \
  --target-group-arn arn:aws:elasticloadbalancing:... \
  --attributes \
    Key=deregistration_delay.timeout_seconds,Value=300 \
    Key=deregistration_delay.connection_termination.enabled,Value=true
```

### 3. Sticky Sessions (Use Carefully)

**What it is**: Route same user to same instance

```
Without sticky sessions:
Request 1: User → ALB → Instance A (session created)
Request 2: User → ALB → Instance B (session lost!)

With sticky sessions:
Request 1: User → ALB → Instance A (session created)
Request 2: User → ALB → Instance A (same instance)
Request 3: User → ALB → Instance A (consistent)

Problem:
❌ Load not balanced (users stick to hot instances)
❌ Scale down = User sessions lost
❌ Defeats purpose of auto scaling

Better solution:
✅ Store sessions in Redis/ElastiCache (external)
✅ Instances stateless
✅ Any instance can serve any user
```

### 4. Cost Optimization

```
Scaling metrics:
- Use CloudWatch metrics smartly
- Don't scale on random CPU spikes

Example:
❌ Scale on 1 CPU spike (adds cost, not needed)
✅ Scale on average CPU over 5 minutes (sustained load)

Target tracking:
✅ Usually cheaper than step scaling
✅ Less over-provisioning

Scheduled scaling:
✅ Save 30-50% if traffic predictable (dev/test)
✅ Scale down at night, weekends

Reserved instances:
✅ Mix On-Demand + Reserved for min capacity
✅ Save 30-40%
```

### 5. Monitoring & Alerts

```bash
# Monitor key metrics
aws cloudwatch put-metric-alarm \
  --alarm-name asg-cpu-high \
  --metric-name CPUUtilization \
  --namespace AWS/EC2 \
  --statistic Average \
  --period 300 \
  --evaluation-periods 2 \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold \
  --alarm-actions arn:aws:sns:us-east-1:123456789012:alerts

# Monitor scaling activities
aws autoscaling describe-scaling-activities \
  --auto-scaling-group-name web-app-asg \
  --max-records 10
```

---

## PRACTICAL EXAMPLES

### Example 1: WordPress on HA Setup

```bash
# Architecture:
# ALB + ASG + Multi-AZ + RDS Database

# Step 1: Create RDS database (persistent)
aws rds create-db-instance \
  --db-instance-identifier wordpress-db \
  --db-instance-class db.t3.micro \
  --engine mysql \
  --master-username admin \
  --master-user-password MyPassword123! \
  --allocated-storage 100 \
  --multi-az \
  --storage-type gp2

# Step 2: Create launch template with WordPress
cat > user-data.sh << 'EOF'
#!/bin/bash
yum update -y
yum install -y httpd mysql php php-mysql
systemctl start httpd
systemctl enable httpd

# Download and install WordPress
cd /var/www/html
wget https://wordpress.org/wordpress-6.0.tar.gz
tar -xzf wordpress-6.0.tar.gz
mv wordpress/* .
rm -rf wordpress

# Configure WordPress
cp wp-config-sample.php wp-config.php
sed -i "s/database_name_here/wordpress/g" wp-config.php
sed -i "s/username_here/admin/g" wp-config.php
sed -i "s/password_here/MyPassword123!/g" wp-config.php
sed -i "s/localhost/wordpress-db.us-east-1.rds.amazonaws.com/g" wp-config.php

chown -R apache:apache /var/www/html
EOF

# Encode user data
USER_DATA=$(base64 -w 0 user-data.sh)

aws ec2 create-launch-template \
  --launch-template-name wordpress \
  --launch-template-data "{
    \"ImageId\": \"ami-0c55b159cbfafe1f0\",
    \"InstanceType\": \"t3.micro\",
    \"SecurityGroupIds\": [\"sg-web\"],
    \"UserData\": \"$USER_DATA\"
  }"

# Step 3: Create ALB and target group
aws elbv2 create-load-balancer --name wordpress-alb \
  --subnets subnet-public-1a subnet-public-1b subnet-public-1c \
  --security-groups sg-alb \
  --scheme internet-facing

aws elbv2 create-target-group \
  --name wordpress-servers \
  --protocol HTTP --port 80 --vpc-id vpc-12345

# Step 4: Create ASG with Multi-AZ
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name wordpress-asg \
  --launch-template LaunchTemplateName=wordpress,Version='$Latest' \
  --min-size 2 \
  --max-size 10 \
  --desired-capacity 3 \
  --health-check-type ELB \
  --health-check-grace-period 300 \
  --vpc-zone-identifier subnet-public-1a,subnet-public-1b,subnet-public-1c \
  --target-group-arns arn:aws:elasticloadbalancing:...

# Step 5: Create scaling policy
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name wordpress-asg \
  --policy-name cpu-target \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{
    "PredefinedMetricSpecification": {"PredefinedMetricType": "ASGAverageCPUUtilization"},
    "TargetValue": 70.0
  }'

# Result:
# ✅ Multi-AZ deployment (survives AZ failure)
# ✅ Auto Scaling (scales 2-10 instances)
# ✅ RDS Multi-AZ database
# ✅ 99.99% availability
```

### Example 2: Microservices with ALB Routing

```bash
# Architecture:
# ALB with path-based routing to multiple microservices

# Services:
# /          → Web UI
# /api/v1/*  → API Service
# /admin/*   → Admin Service

# Step 1: Create target groups
for svc in ui api admin; do
  aws elbv2 create-target-group \
    --name $svc-servers \
    --protocol HTTP --port 80 --vpc-id vpc-12345
done

# Step 2: Create launch templates for each service
aws ec2 create-launch-template --launch-template-name ui-template \
  --launch-template-data '{
    "ImageId": "ami-ui-optimized",
    "InstanceType": "t3.micro"
  }'

aws ec2 create-launch-template --launch-template-name api-template \
  --launch-template-data '{
    "ImageId": "ami-api-optimized",
    "InstanceType": "t3.small",
    "UserData": "IyEvYmluL2Jhc2g..."
  }'

# Step 3: Create ASGs for each service
for svc in ui api admin; do
  aws autoscaling create-auto-scaling-group \
    --auto-scaling-group-name $svc-asg \
    --launch-template LaunchTemplateName=$svc-template,Version='$Latest' \
    --min-size 2 --max-size 20 --desired-capacity 3 \
    --vpc-zone-identifier subnet-public-1a,subnet-public-1b,subnet-public-1c \
    --target-group-arns arn:aws:elasticloadbalancing:...${svc}...
done

# Step 4: Create ALB with path-based routing
aws elbv2 create-listener \
  --load-balancer-arn arn:alb \
  --protocol HTTP --port 80 \
  --default-actions Type=forward,TargetGroupArn=arn:ui-tg

# UI: Root path
aws elbv2 create-rule \
  --listener-arn arn:listener \
  --conditions Field=path-pattern,Values=/ \
  --priority 1 \
  --actions Type=forward,TargetGroupArn=arn:ui-tg

# API: /api/v1/*
aws elbv2 create-rule \
  --listener-arn arn:listener \
  --conditions Field=path-pattern,Values='/api/v1/*' \
  --priority 2 \
  --actions Type=forward,TargetGroupArn=arn:api-tg

# Admin: /admin/*
aws elbv2 create-rule \
  --listener-arn arn:listener \
  --conditions Field=path-pattern,Values='/admin/*' \
  --priority 3 \
  --actions Type=forward,TargetGroupArn=arn:admin-tg

# Result:
# ✅ Single ALB for all services
# ✅ Path-based routing to different target groups
# ✅ Each service has own ASG
# ✅ Independent scaling per service
```

---

## TROUBLESHOOTING

### Problem: Instances keep getting terminated

**Cause**: Health check failing

```bash
# Check target group health
aws elbv2 describe-target-health \
  --target-group-arn arn:aws:elasticloadbalancing:...

# Check health check settings
aws elbv2 describe-target-group \
  --target-group-arn arn:aws:elasticloadbalancing:... \
  --query 'TargetGroups[0].{HealthCheckPath:HealthCheckPath,HealthCheckIntervalSeconds:HealthCheckIntervalSeconds}'

# Common issues:
# 1. App not responding on health check path
# 2. Security group blocking health checks
# 3. Wrong port configured
# 4. Unhealthy threshold too low (3 failures = terminate)
```

### Problem: ASG not scaling

**Cause**: Metric target not being met or policy not working

```bash
# Check scaling policy
aws autoscaling describe-policies \
  --auto-scaling-group-name web-app-asg

# Check scaling activities
aws autoscaling describe-scaling-activities \
  --auto-scaling-group-name web-app-asg \
  --max-records 20

# Check current metrics
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --statistics Average \
  --start-time 2024-01-01T00:00:00Z \
  --end-time 2024-01-01T01:00:00Z \
  --period 300

# Common issues:
# 1. CloudWatch metrics not available (wait 5 min)
# 2. Instances don't have CloudWatch permissions
# 3. Cooldown period preventing scaling
```

### Problem: New instances not receiving traffic

**Cause**: Connection draining delay or health check grace period

```bash
# Check deregistration delay
aws elbv2 describe-target-group-attributes \
  --target-group-arn arn:aws:elasticloadbalancing:...

# Check health check grace period
aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names web-app-asg \
  --query 'AutoScalingGroups[0].HealthCheckGracePeriod'

# Solutions:
# 1. Reduce deregistration delay if too long (300 sec default)
# 2. Increase health check grace period if app slow to start
# 3. Improve app startup time
```

---

## COST OPTIMIZATION

### Estimate Monthly Cost (3-server setup)

```
ALB:
- Fixed hourly: $16/month
- LCU (request) charge: ~$10/month
- Total: ~$26/month

EC2 (ASG, 3 × t3.micro):
- t3.micro on-demand: $0.0104/hour
- 3 × 24 × 30 = $22.46/month
- (Free tier if eligible)
- Total: ~$22/month

RDS (if using):
- db.t3.micro: $30/month
- Storage (100GB): $10/month
- Backups: $10/month
- Total: ~$50/month

Monthly total: ~$100/month

Cost optimization:
✅ Use free tier (t3.micro)
✅ Reserve instances (-30%)
✅ RDS: Use cheaper db.t3.micro
✅ Delete unused snapshots
✅ Scale down at night (-40%)
```

---

## Summary Decision Tree

```
Need scalability & HA?
│
├─ Simple web app
│  └─ ALB + ASG (target tracking CPU)
│
├─ Extreme performance (gaming, IoT)
│  └─ NLB + ASG
│
├─ Microservices
│  └─ ALB + Path-based routing + Multiple ASGs
│
└─ Mission critical (99.999%)
   └─ Multi-region + Multi-AZ + RDS + Caching
```

