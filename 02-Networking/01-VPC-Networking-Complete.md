# AWS VPC (Virtual Private Cloud) Networking — Complete Guide

> **Notion tip:** Type /table of contents at the top of this page to get a clickable outline of all sections.

---

## FUNDAMENTAL CONCEPTS — WHAT IS VPC AND WHY IT EXISTS

### The Problem VPC Solves

```
Imagine AWS without VPC:
├─ You launch an EC2 instance → it gets a public IP
├─ Anyone on the internet can try to connect
├─ Your database is reachable from anywhere
├─ No isolation between your resources and everyone else's
├─ No way to create internal-only services
└─ One misconfigured service = everything exposed

This is how early AWS worked (EC2-Classic, retired 2022).
VPC was created to solve this fundamental security problem.

With VPC:
├─ You define YOUR OWN private network inside AWS
├─ You choose the IP address range (e.g., 10.0.0.0/16)
├─ Your resources get private IPs (not reachable from internet)
├─ YOU decide what can reach the internet and what can't
├─ YOU control traffic flow between resources
└─ Complete network isolation from other AWS customers
```

### What VPC Actually Is

```
VPC = Virtual Private Cloud = YOUR private network in AWS

Think of it like building a corporate office network, but virtual:
├─ VPC = The entire office building's network
├─ Subnets = Individual floors (each has its own IP range)
├─ Route Tables = The signs telling traffic where to go
├─ Internet Gateway = The front door to the internet
├─ NAT Gateway = A one-way mirror (inside can see out, outside can't see in)
├─ Security Groups = Personal firewalls on each computer
├─ NACLs = Security guards at each floor's entrance
├─ VPC Peering = A private hallway connecting two buildings
├─ VPN/Direct Connect = A private tunnel to your physical office
└─ VPC Endpoints = Private back doors to AWS services

VPC is REGIONAL — one VPC exists in one AWS region.
Subnets are AZ-specific — each subnet lives in one Availability Zone.

Every AWS account gets a DEFAULT VPC in each region:
├─ CIDR: 172.31.0.0/16
├─ One public subnet per AZ
├─ Internet Gateway attached
├─ All instances get public IP by default
└─ Fine for learning, NOT for production (too open)
```

### Key Networking Concepts for AWS

```
IP Addressing:
├─ Private IPs: Used INSIDE your VPC (10.x.x.x, 172.16.x.x, 192.168.x.x)
│  ├─ Free, unlimited within your CIDR
│  ├─ Not routable on the internet
│  └─ This is how resources talk to each other
├─ Public IPs: Used to reach the internet
│  ├─ Assigned by AWS (dynamic, changes on stop/start)
│  ├─ Or Elastic IP (static, persists, $0.005/hr if unused)
│  └─ Required for internet-facing resources
└─ Elastic Network Interface (ENI): Virtual network card
   ├─ Each instance has at least one ENI
   ├─ ENI has private IP, optional public IP
   ├─ Security groups attach to ENI (not to instance)
   └─ Can attach multiple ENIs to one instance

CIDR Notation (must understand for exam):
├─ 10.0.0.0/16 = 10.0.0.0 to 10.0.255.255 = 65,536 IPs
├─ 10.0.1.0/24 = 10.0.1.0 to 10.0.1.255 = 256 IPs
├─ The /number = how many bits are FIXED (network portion)
├─ /16 = first 16 bits fixed = last 16 bits for hosts = 65,536
├─ /24 = first 24 bits fixed = last 8 bits for hosts = 256
├─ /32 = all bits fixed = exactly 1 IP (used for specific host rules)
└─ Smaller number = more IPs (/8 = 16M, /16 = 65K, /24 = 256)

Stateful vs Stateless (critical exam concept):
├─ STATEFUL (Security Groups):
│  ├─ Remembers the connection
│  ├─ If inbound traffic is allowed, return traffic is AUTOMATIC
│  ├─ You only write one rule (inbound OR outbound)
│  └─ Example: Allow inbound port 80 → response automatically allowed
├─ STATELESS (NACLs):
│  ├─ Does NOT remember the connection
│  ├─ You must write BOTH inbound AND outbound rules
│  ├─ Forgetting outbound = response traffic blocked
│  └─ Must allow ephemeral ports (1024-65535) for responses
└─ Exam trap: "Traffic allowed in but response blocked" = NACL issue

Traffic flow through a VPC:
1. Request arrives at VPC (from internet, VPN, or peered VPC)
2. Route table determines: Which subnet should handle this?
3. NACL checks: Is this traffic allowed into this subnet? (stateless)
4. Security Group checks: Is this traffic allowed to this instance? (stateful)
5. Instance processes the request
6. Response follows reverse path (SG auto-allows, NACL must allow)
```

### How VPC Components Work Together

```
Complete picture — web request to a 3-tier app:

User types: www.example.com

1. DNS (Route53) resolves → Public IP of ALB
2. Request hits Internet Gateway (enters VPC)
3. Route table: Public subnet → IGW route exists ✓
4. NACL: Inbound port 443 allowed ✓
5. Security Group on ALB: Inbound 443 from 0.0.0.0/0 ✓
6. ALB routes to EC2 in private subnet (port 8080)
7. Security Group on EC2: Inbound 8080 from ALB security group ✓
8. EC2 app queries RDS in another private subnet (port 5432)
9. Security Group on RDS: Inbound 5432 from EC2 security group ✓
10. RDS responds → EC2 responds → ALB responds → User sees page

What makes "public" vs "private":
├─ PUBLIC subnet: Route table has 0.0.0.0/0 → Internet Gateway
│  └─ Instances CAN have public IPs that reach internet
├─ PRIVATE subnet: Route table has 0.0.0.0/0 → NAT Gateway (or nothing)
│  └─ Instances can reach internet outbound (via NAT) but NOT inbound
├─ ISOLATED subnet: No route to internet at all
│  └─ Only reachable from within VPC (databases, internal services)
└─ The subnet ITSELF is not public/private — the ROUTE TABLE makes it so
```

### VPC Architecture (Standard Pattern)

```
VPC (10.0.0.0/16):
├─ Public Subnet 1a (10.0.1.0/24) — AZ us-east-1a
│  ├─ Internet Gateway (internet access)
│  ├─ Route table (0.0.0.0/0 → IGW)
│  └─ Resources: ALB, NAT Gateway, bastion host
│
├─ Public Subnet 1b (10.0.2.0/24) — AZ us-east-1b
│  ├─ Same route table (0.0.0.0/0 → IGW)
│  └─ Resources: ALB (Multi-AZ), NAT Gateway (HA)
│
├─ Private Subnet 1a (10.0.3.0/24) — AZ us-east-1a
│  ├─ Route table (0.0.0.0/0 → NAT Gateway in 1a)
│  └─ Resources: EC2 app servers, Lambda
│
├─ Private Subnet 1b (10.0.4.0/24) — AZ us-east-1b
│  ├─ Route table (0.0.0.0/0 → NAT Gateway in 1b)
│  └─ Resources: EC2 app servers, Lambda
│
├─ Data Subnet 1a (10.0.5.0/24) — AZ us-east-1a
│  ├─ Route table (no internet route — isolated)
│  └─ Resources: RDS primary, ElastiCache
│
├─ Data Subnet 1b (10.0.6.0/24) — AZ us-east-1b
│  ├─ Route table (no internet route — isolated)
│  └─ Resources: RDS standby, ElastiCache replica
│
└─ All subnets share: VPC CIDR, DHCP, default NACL, flow logs
```

---

## VPC BASICS

### Creating VPC

```bash
# Create VPC
aws ec2 create-vpc \
  --cidr-block 10.0.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=production}]'

# Output: VpcId: vpc-12345678

# Enable DNS hostnames
aws ec2 modify-vpc-attribute \
  --vpc-id vpc-12345678 \
  --enable-dns-hostnames

# Enable DNS resolution
aws ec2 modify-vpc-attribute \
  --vpc-id vpc-12345678 \
  --enable-dns-support
```

### CIDR Blocks

```
CIDR notation: 10.0.0.0/16

Breakdown:
├─ 10.0.0.0: Network address
├─ /16: Netmask (16 bits for network, 16 bits for hosts)
├─ 10.0.0.0 - 10.0.255.255: Usable range
└─ 65,536 total IPs (65,534 usable after reserved)

Common ranges:
├─ 10.0.0.0/8: 16M IPs (default, RFC 1918)
├─ 10.0.0.0/16: 65k IPs (typical VPC)
├─ 10.0.0.0/24: 256 IPs (typical subnet)
└─ 172.16.0.0/12, 192.168.0.0/16: Alternative ranges

Reserved IPs (per subnet):
├─ .0: Network address
├─ .1: VPC router
├─ .2: Reserved (DNS)
├─ .3: Reserved
├─ .255: Broadcast
└─ 5 reserved per subnet
```

### CIDR Examples

```
VPC: 10.0.0.0/16 (65,536 IPs)
├─ Subnet 1: 10.0.1.0/24 (256 IPs)
├─ Subnet 2: 10.0.2.0/24 (256 IPs)
├─ Subnet 3: 10.0.3.0/24 (256 IPs)
└─ Many more possible

Multi-VPC:
├─ VPC-A: 10.0.0.0/16
├─ VPC-B: 172.16.0.0/16
├─ No overlap (can peer)

❌ Overlapping (can't peer):
├─ VPC-A: 10.0.0.0/16
├─ VPC-B: 10.1.0.0/16 (OK, different range)
```

---

## SUBNETS (PUBLIC & PRIVATE)

### Creating Subnets

```bash
# Create public subnet (us-east-1a)
aws ec2 create-subnet \
  --vpc-id vpc-12345678 \
  --cidr-block 10.0.1.0/24 \
  --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=public-1a}]'

# Create private subnet (us-east-1a)
aws ec2 create-subnet \
  --vpc-id vpc-12345678 \
  --cidr-block 10.0.2.0/24 \
  --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=private-1a}]'

# Create public subnet (us-east-1b, for HA)
aws ec2 create-subnet \
  --vpc-id vpc-12345678 \
  --cidr-block 10.0.3.0/24 \
  --availability-zone us-east-1b \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=public-1b}]'

# Create private subnet (us-east-1b, for HA)
aws ec2 create-subnet \
  --vpc-id vpc-12345678 \
  --cidr-block 10.0.4.0/24 \
  --availability-zone us-east-1b \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=private-1b}]'
```

### Public vs Private Subnets

```
Public Subnet:
├─ Has route to Internet Gateway
├─ Can send traffic to internet (0.0.0.0/0 → IGW)
├─ Instances get public IP
├─ Use for: Web servers, ALB, NAT Gateway
└─ Default route: 0.0.0.0/0 → Internet Gateway

Private Subnet:
├─ No direct route to internet
├─ Can send traffic to NAT (0.0.0.0/0 → NAT)
├─ Instances have private IP only
├─ Use for: Databases, application servers, caches
└─ Default route: 0.0.0.0/0 → NAT Gateway

Auto-assign Public IP:
├─ Enabled on public subnets
├─ EC2 gets public IP automatically
└─ Can override per-instance

Elastc IP:
├─ Static public IP
├─ Assigned to EC2 in public subnet
└─ Persists across start/stop
```

---

## ROUTE TABLES

### Understanding Route Tables

```
Route table:
├─ Set of rules (routes)
├─ Determines traffic destination
├─ Associated with subnet
└─ IP destination → Next hop

Route entry:
├─ Destination: IP range (CIDR)
├─ Target: Where traffic goes
└─ Metric: Priority (most specific wins)

Routing decision:
1. Check destination IP
2. Find most specific matching route
3. Send to target (next hop)
```

**Example routes**:
```
Destination       | Target               | Use
─────────────────────────────────────────────────
10.0.0.0/16      | Local                | Internal VPC traffic
0.0.0.0/0        | Internet Gateway     | Outbound to internet
10.1.0.0/16      | VPC Peering          | Peered VPC
192.168.0.0/16   | VPN Gateway          | On-premises network
10.0.2.0/24      | NAT Gateway          | Private → internet
```

### Creating Route Tables

```bash
# Create route table
aws ec2 create-route-table \
  --vpc-id vpc-12345678 \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=public}]'

# Output: RouteTableId: rtb-12345678

# Add route to Internet Gateway (public)
aws ec2 create-route \
  --route-table-id rtb-12345678 \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id igw-12345678

# Associate route table with subnet
aws ec2 associate-route-table \
  --route-table-id rtb-12345678 \
  --subnet-id subnet-public-1a

# View routes
aws ec2 describe-route-tables --route-table-ids rtb-12345678
```

### Route Precedence

```
More specific routes win (longest prefix match)

Routes:
├─ 0.0.0.0/0 → Internet Gateway
├─ 10.0.0.0/16 → Local
├─ 10.1.0.0/16 → NAT Gateway
└─ 10.1.2.0/24 → VPC Peering

Traffic to 10.1.2.5:
├─ Matches 0.0.0.0/0 (32 bits)
├─ Matches 10.0.0.0/16 (16 bits)
├─ Matches 10.1.0.0/16 (16 bits)
├─ Matches 10.1.2.0/24 (24 bits) ✓ MOST SPECIFIC
└─ Route: VPC Peering
```

---

## INTERNET GATEWAY

### What is Internet Gateway?

```
Internet Gateway (IGW):
├─ Enables communication with internet
├─ Attached to VPC (one per VPC)
├─ Provides route target (0.0.0.0/0)
├─ Performs NAT for public IPs
├─ Free
└─ Stateless (uses security groups for filtering)

Without IGW:
├─ VPC has no internet access
├─ No outbound to internet
└─ No inbound from internet

With IGW:
├─ Instances with public IPs can access internet
├─ Internet can reach instances
└─ Route tables must point to IGW
```

### Creating Internet Gateway

```bash
# Create IGW
aws ec2 create-internet-gateway \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=main}]'

# Output: InternetGatewayId: igw-12345678

# Attach to VPC
aws ec2 attach-internet-gateway \
  --internet-gateway-id igw-12345678 \
  --vpc-id vpc-12345678

# Verify
aws ec2 describe-internet-gateways --internet-gateway-ids igw-12345678
```

### Public IP Assignment

```
EC2 Instance: Public IP assignment

Option 1: Auto-assign Public IP
├─ Enabled on subnet
├─ All instances get public IP automatically
├─ Lost on stop (unless Elastic IP)

Option 2: Elastic IP (static public IP)
├─ Manually assigned
├─ Persists across stop/start
├─ Costs $0.005/hour if unused
└─ Can reassign to different instance

Option 3: No public IP
├─ Private IP only
├─ Access via NAT or VPN
```

**Create Elastic IP**:
```bash
# Allocate Elastic IP
aws ec2 allocate-address --domain vpc
# Output: PublicIp: 203.0.113.1, AllocationId: eipalloc-12345678

# Associate with instance
aws ec2 associate-address \
  --instance-id i-1234567890abcdef0 \
  --allocation-id eipalloc-12345678
```

---

## NAT GATEWAY & NAT INSTANCE

### NAT Gateway (Managed)

```
NAT Gateway:
├─ AWS-managed Network Address Translation
├─ Placed in public subnet
├─ Provides outbound internet to private subnets
├─ Scalable (handles 1M connections/sec)
├─ Highly available within AZ
├─ Pricing: $32/month + $0.045/GB processed
└─ Recommended over NAT Instance

Placement:
├─ One NAT per AZ (for HA)
├─ Each public subnet has NAT
└─ Private subnets route to their AZ's NAT
```

**Creating NAT Gateway**:
```bash
# 1. Allocate Elastic IP
aws ec2 allocate-address --domain vpc
# Output: AllocationId: eipalloc-12345678

# 2. Create NAT Gateway in public subnet
aws ec2 create-nat-gateway \
  --subnet-id subnet-public-1a \
  --allocation-id eipalloc-12345678 \
  --tag-specifications 'ResourceType=nat-gateway,Tags=[{Key=Name,Value=nat-1a}]'

# Output: NatGatewayId: nat-12345678

# 3. Wait for NAT to be available
aws ec2 describe-nat-gateways --nat-gateway-ids nat-12345678

# 4. Create route in private route table
aws ec2 create-route \
  --route-table-id rtb-private-1a \
  --destination-cidr-block 0.0.0.0/0 \
  --nat-gateway-id nat-12345678

# 5. Repeat for other AZ (HA)
```

**Multi-AZ HA Setup**:
```
Public Subnet 1a:     Private Subnet 1a:
├─ NAT Gateway 1a  ←─ Route: 0.0.0.0/0 → NAT 1a
└─ Elastic IP 1    └─ EC2 instances

Public Subnet 1b:     Private Subnet 1b:
├─ NAT Gateway 1b  ←─ Route: 0.0.0.0/0 → NAT 1b
└─ Elastic IP 2    └─ EC2 instances

Benefit: If 1a fails, 1b NAT still works
```

### NAT Instance (EC2-based)

```
NAT Instance:
├─ EC2 instance running NAT software
├─ Manual setup & management
├─ Cheaper but less scalable
├─ Single point of failure
├─ Not recommended (use NAT Gateway)

Disadvantages vs NAT Gateway:
├─ Manual management
├─ EC2 costs
├─ Must monitor health
├─ Slower (t3.micro bottleneck)
└─ No HA built-in

Use NAT Instance only if:
├─ Budget-constrained (small traffic)
├─ Custom NAT requirements
```

---

## NETWORK ACLS (NACLS)

### What is NACL?

**NACL** = Subnet-level firewall (stateless)

```
NACL vs Security Group:
├─ NACL: Subnet-level, stateless, explicit deny
├─ Security Group: Instance-level, stateful, implicit deny

NACLs:
├─ Applied to subnets (all traffic through)
├─ Rules evaluated in order (priority)
├─ Allow and Deny rules
├─ Stateless (inbound ≠ outbound)
├─ Default: Allow all
└─ Rarely modified (security groups usually enough)

Default NACL:
├─ Allow all inbound
├─ Allow all outbound
└─ All subnets have NACL
```

### Creating NACL Rules

```bash
# Create NACL
aws ec2 create-network-acl \
  --vpc-id vpc-12345678 \
  --tag-specifications 'ResourceType=network-acl,Tags=[{Key=Name,Value=restricted}]'

# Output: NetworkAclId: acl-12345678

# Allow SSH (inbound)
aws ec2 create-network-acl-entry \
  --network-acl-id acl-12345678 \
  --rule-number 100 \
  --protocol tcp \
  --port-range From=22,To=22 \
  --cidr-block 0.0.0.0/0 \
  --ingress

# Allow HTTP (inbound)
aws ec2 create-network-acl-entry \
  --network-acl-id acl-12345678 \
  --rule-number 110 \
  --protocol tcp \
  --port-range From=80,To=80 \
  --cidr-block 0.0.0.0/0 \
  --ingress

# Allow HTTPS (inbound)
aws ec2 create-network-acl-entry \
  --network-acl-id acl-12345678 \
  --rule-number 120 \
  --protocol tcp \
  --port-range From=443,To=443 \
  --cidr-block 0.0.0.0/0 \
  --ingress

# Allow ephemeral ports (inbound, for responses)
aws ec2 create-network-acl-entry \
  --network-acl-id acl-12345678 \
  --rule-number 130 \
  --protocol tcp \
  --port-range From=1024,To=65535 \
  --cidr-block 0.0.0.0/0 \
  --ingress

# Deny all (catch-all, optional)
aws ec2 create-network-acl-entry \
  --network-acl-id acl-12345678 \
  --rule-number 200 \
  --protocol -1 \
  --cidr-block 0.0.0.0/0 \
  --ingress \
  --egress

# Associate with subnet
aws ec2 associate-network-acl --network-acl-id acl-12345678 --subnet-id subnet-12345678
```

### NACL vs Security Group

```
                    | NACL              | Security Group
────────────────────────────────────────────────────────
Scope              | Subnet            | Instance (ENI)
Stateless/ful      | Stateless         | Stateful
Allow/Deny         | Both              | Allow only
Rules order        | Priority order    | All evaluated
Typical use        | Rare              | Standard
Examples:
├─ Block subnet    | NACL Deny         | Can't do
├─ Block instance  | Security Group    | Recommended
└─ Allow inbound   | Both              | Security Group better

Recommended:
1. NACL: Allow all (default)
2. Security Groups: Explicit allow for each port
```

---

## SECURITY GROUPS

### What is Security Group?

```
Security Group:
├─ Virtual firewall for EC2 instances
├─ Operates at instance (ENI) level
├─ Stateful (return traffic allowed)
├─ Allow rules only (implicit deny)
├─ Multiple SGs per instance
└─ Can reference other SGs
```

### Creating Security Groups

```bash
# Create security group
aws ec2 create-security-group \
  --group-name web-server \
  --description "Allow HTTP/HTTPS for web" \
  --vpc-id vpc-12345678

# Output: GroupId: sg-12345678

# Allow HTTP (inbound)
aws ec2 authorize-security-group-ingress \
  --group-id sg-12345678 \
  --protocol tcp \
  --port 80 \
  --cidr 0.0.0.0/0

# Allow HTTPS (inbound)
aws ec2 authorize-security-group-ingress \
  --group-id sg-12345678 \
  --protocol tcp \
  --port 443 \
  --cidr 0.0.0.0/0

# Allow SSH from specific IP (inbound)
aws ec2 authorize-security-group-ingress \
  --group-id sg-12345678 \
  --protocol tcp \
  --port 22 \
  --cidr 203.0.113.1/32

# Allow all outbound (default)
# Already allowed by default
```

### Security Group Rules

```
Inbound rules (ingress):
├─ Source: Where traffic comes from (CIDR or SG)
├─ Protocol: TCP, UDP, ICMP, etc.
├─ Port: Destination port
└─ Example: TCP 80 from 0.0.0.0/0

Outbound rules (egress):
├─ Destination: Where traffic goes
├─ Protocol & port
├─ Default: Allow all outbound
└─ Can be restricted

Security Group references:
├─ sg-12345678 (allow traffic from that SG)
├─ Example: RDS allows inbound from app-sg
└─ Dynamic (if app instance added to sg, RDS allows)

Example:
```bash
# Allow traffic from app security group
aws ec2 authorize-security-group-ingress \
  --group-id sg-rds-database \
  --protocol tcp \
  --port 5432 \
  --source-group sg-app-servers

# Result: Any instance in app-servers SG can access RDS
```

---

## VPC PEERING

### What is VPC Peering?

```
VPC Peering:
├─ Direct network connection between two VPCs
├─ Private connection (not through internet)
├─ Both VPCs can be in same or different accounts
├─ Same or different regions
├─ Non-transitive (A↔B, B↔C, but not A↔C)
├─ No additional charge (free)
└─ Requires route table updates
```

### Setting Up VPC Peering

```bash
# VPC-A initiates peering request to VPC-B
aws ec2 create-vpc-peering-connection \
  --vpc-id vpc-a-12345678 \
  --peer-vpc-id vpc-b-87654321

# Output: VpcPeeringConnectionId: pcx-12345678

# VPC-B accepts peering (if different account)
aws ec2 accept-vpc-peering-connection \
  --vpc-peering-connection-id pcx-12345678 \
  --profile vpc-b-account

# Add routes in VPC-A (access VPC-B)
aws ec2 create-route \
  --route-table-id rtb-vpc-a \
  --destination-cidr-block 10.1.0.0/16 \
  --vpc-peering-connection-id pcx-12345678

# Add routes in VPC-B (access VPC-A)
aws ec2 create-route \
  --route-table-id rtb-vpc-b \
  --destination-cidr-block 10.0.0.0/16 \
  --vpc-peering-connection-id pcx-12345678

# Update security groups (allow traffic from peer VPC)
aws ec2 authorize-security-group-ingress \
  --group-id sg-vpc-a \
  --protocol tcp \
  --port 3306 \
  --cidr 10.1.0.0/16

# Verify connection
aws ec2 describe-vpc-peering-connections \
  --vpc-peering-connection-ids pcx-12345678
```

### Multi-VPC Architecture (Transit Gateway)

```
Problem: VPC-A ↔ VPC-B ↔ VPC-C
├─ Peering not transitive
├─ Need A↔B, B↔C, A↔C (3 peerings)
└─ Complex for 10+ VPCs

Solution: Transit Gateway
├─ Central hub for all VPCs
├─ Any VPC connects to gateway
├─ Any VPC can reach any VPC
├─ Simpler than mesh peering
└─ ~$32/month + data transfer
```

---

## VPC ENDPOINTS

### What are VPC Endpoints?

```
VPC Endpoint:
├─ Private connection to AWS services
├─ No internet gateway needed
├─ No data transfer charges (vs NAT Gateway)
├─ Secure (stays within AWS network)
└─ Two types: Gateway & Interface

Use case:
├─ Private EC2 → S3 (no NAT needed)
├─ Lambda → DynamoDB (secure, fast)
└─ App → SQS (private, secure)
```

### Gateway Endpoints (Free)

```
Supported services:
├─ S3 (most common)
└─ DynamoDB

Setup:
1. Create endpoint
2. Select route tables
3. Update security groups
4. Traffic automatically routed

Cost: Free
```

**Creating S3 Gateway Endpoint**:
```bash
# Create endpoint
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-12345678 \
  --service-name com.amazonaws.us-east-1.s3 \
  --route-table-ids rtb-private-1a rtb-private-1b

# Output: VpcEndpointId: vpce-12345678

# Verify
aws ec2 describe-vpc-endpoints --vpc-endpoint-ids vpce-12345678

# Now private subnets can access S3 directly (no NAT needed!)
```

### Interface Endpoints (Paid)

```
Supported services:
├─ EC2, RDS, SQS, SNS
├─ Secrets Manager, Parameter Store
├─ Kinesis, Lambda
└─ 100+ other services

Cost: $7/month + $0.01/GB processed

Setup:
1. Create interface endpoint
2. Specify subnets
3. Attach security groups
4. DNS available
```

**Creating Interface Endpoint**:
```bash
# Create SQS endpoint
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-12345678 \
  --service-name com.amazonaws.us-east-1.sqs \
  --vpc-endpoint-type Interface \
  --subnet-ids subnet-private-1a subnet-private-1b \
  --security-group-ids sg-private-app

# Output: VpcEndpointId: vpce-12345678

# Access via DNS
# sqs.us-east-1.vpce.amazonaws.com (private IP)
# or VPC endpoint ID
```

---

## VPN & DIRECT CONNECT

### Site-to-Site VPN

```
VPN Connection:
├─ Encrypted tunnel to on-premises
├─ Public internet (encrypted)
├─ Cost: $36/month per connection
├─ Speed: 1.25 Gbps per tunnel
├─ Latency: Depends on internet (typically 50-100ms)

Setup:
1. Create Virtual Private Gateway (VPG)
2. Create Customer Gateway (on-prem side)
3. Create VPN Connection
4. Download VPN config
5. Configure on-prem VPN device

Traffic: On-prem ↔ VPC via encrypted tunnel
```

**Setup**:
```bash
# Create Virtual Private Gateway
aws ec2 create-vpn-gateway \
  --type ipsec.1 \
  --amazon-side-asn 64512

# Output: VpnGatewayId: vgw-12345678

# Create Customer Gateway (on-prem)
aws ec2 create-customer-gateway \
  --type ipsec.1 \
  --public-ip 203.0.113.1 \
  --bgp-asn 65000

# Output: CustomerGatewayId: cgw-12345678

# Create VPN Connection
aws ec2 create-vpn-connection \
  --type ipsec.1 \
  --customer-gateway-id cgw-12345678 \
  --vpn-gateway-id vgw-12345678

# Attach VGW to VPC
aws ec2 attach-vpn-gateway \
  --vpn-gateway-id vgw-12345678 \
  --vpc-id vpc-12345678

# Enable route propagation
aws ec2 enable-vgw-route-propagation \
  --route-table-id rtb-private \
  --gateway-id vgw-12345678
```

### AWS Direct Connect

```
Direct Connect:
├─ Dedicated physical connection
├─ Private circuit (not encrypted, but isolated)
├─ Cost: $0.30/hour + data transfer
├─ Speed: 1, 10, 100 Gbps
├─ Low latency (typically 30-50ms)
├─ High bandwidth
└─ Best for: High-volume, latency-sensitive

vs VPN:
├─ VPN: Cheaper, easier, over internet
├─ Direct Connect: Expensive, dedicated, private
```

---

## FLOW LOGS & MONITORING

### VPC Flow Logs

```
Flow Logs:
├─ Captures network traffic (metadata)
├─ Logs IP, port, bytes, accept/reject
├─ Sent to CloudWatch Logs or S3
├─ No actual payload (privacy)
├─ Helps debugging network issues

Data:
├─ Source/destination IP
├─ Protocol, port
├─ Bytes sent/received
├─ Accept or reject
├─ Interface, VPC ID
```

**Enabling Flow Logs**:
```bash
# Create IAM role for CloudWatch Logs
aws iam create-role --role-name FlowLogsRole \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"Service": "vpc-flow-logs.amazonaws.com"},
      "Action": "sts:AssumeRole"
    }]
  }'

# Create log group
aws logs create-log-group --log-group-name /aws/vpc/flowlogs

# Enable Flow Logs for VPC
aws ec2 create-flow-logs \
  --resource-type VPC \
  --resource-ids vpc-12345678 \
  --traffic-type ALL \
  --log-destination-type cloud-watch-logs \
  --log-group-name /aws/vpc/flowlogs \
  --deliver-logs-permission-role-arn arn:aws:iam::ACCOUNT:role/FlowLogsRole

# Query logs
aws logs filter-log-events \
  --log-group-name /aws/vpc/flowlogs \
  --filter-pattern "REJECT"
```

### Monitoring Tools

```
VPC Flow Logs:
├─ Network-level metrics
├─ Debugging connectivity issues
└─ Compliance auditing

CloudWatch:
├─ EC2 metrics (CPU, network)
├─ ALB metrics
├─ NAT Gateway metrics

VPC Reachability Analyzer:
├─ Test if traffic can reach destination
├─ Diagnose connectivity issues
└─ Free

Connectivity Troubleshooting:
├─ Test source → destination
├─ Identifies blocking rules
└─ Good for debugging NACL/SG issues
```

---

## PRACTICAL EXAMPLES

### Example 1: Standard 3-Tier Architecture

```
Architecture:
┌─────────────────────────────────┐
│  VPC: 10.0.0.0/16               │
├─────────────────────────────────┤
│ Public Subnets (Web Tier)       │
│ 10.0.1.0/24, 10.0.2.0/24        │
├─ Internet Gateway               │
├─ ALB                            │
└─ EC2 web servers (auto-scaling) │
├─────────────────────────────────┤
│ Private Subnets (App Tier)      │
│ 10.0.3.0/24, 10.0.4.0/24        │
├─ NAT Gateway (HA)               │
└─ EC2 app servers                │
├─────────────────────────────────┤
│ Private Subnets (DB Tier)       │
│ 10.0.5.0/24, 10.0.6.0/24        │
└─ RDS (Multi-AZ)                 │
└─────────────────────────────────┘
```

**Setup**:
```bash
# 1. VPC
aws ec2 create-vpc --cidr-block 10.0.0.0/16

# 2. Public subnets + Internet Gateway
aws ec2 create-subnet --vpc-id vpc-12345678 --cidr-block 10.0.1.0/24 --availability-zone us-east-1a
aws ec2 create-subnet --vpc-id vpc-12345678 --cidr-block 10.0.2.0/24 --availability-zone us-east-1b
aws ec2 create-internet-gateway
aws ec2 attach-internet-gateway --vpc-id vpc-12345678 --internet-gateway-id igw-12345678

# 3. Route for public subnets
aws ec2 create-route-table --vpc-id vpc-12345678
aws ec2 create-route --route-table-id rtb-public --destination-cidr-block 0.0.0.0/0 --gateway-id igw-12345678

# 4. Private subnets + NAT
aws ec2 create-subnet --vpc-id vpc-12345678 --cidr-block 10.0.3.0/24 --availability-zone us-east-1a
aws ec2 create-subnet --vpc-id vpc-12345678 --cidr-block 10.0.4.0/24 --availability-zone us-east-1b
aws ec2 allocate-address --domain vpc
aws ec2 create-nat-gateway --subnet-id subnet-public-1a --allocation-id eipalloc-12345678
aws ec2 create-nat-gateway --subnet-id subnet-public-1b --allocation-id eipalloc-87654321

# 5. Routes for private subnets
aws ec2 create-route-table --vpc-id vpc-12345678
aws ec2 create-route --route-table-id rtb-private-1a --destination-cidr-block 0.0.0.0/0 --nat-gateway-id nat-1a
aws ec2 create-route-table --vpc-id vpc-12345678
aws ec2 create-route --route-table-id rtb-private-1b --destination-cidr-block 0.0.0.0/0 --nat-gateway-id nat-1b

# 6. Security groups
aws ec2 create-security-group --group-name web-sg --vpc-id vpc-12345678
aws ec2 authorize-security-group-ingress --group-id sg-web --protocol tcp --port 80 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id sg-web --protocol tcp --port 443 --cidr 0.0.0.0/0

aws ec2 create-security-group --group-name app-sg --vpc-id vpc-12345678
aws ec2 authorize-security-group-ingress --group-id sg-app --protocol tcp --port 8080 --source-group sg-web

aws ec2 create-security-group --group-name db-sg --vpc-id vpc-12345678
aws ec2 authorize-security-group-ingress --group-id sg-db --protocol tcp --port 5432 --source-group sg-app

# Done! VPC is ready
```

### Example 2: Multi-VPC Setup (Transit Gateway)

```
Scenario: Company wants 3 VPCs (dev, test, prod)
├─ Dev: 10.0.0.0/16
├─ Test: 10.1.0.0/16
├─ Prod: 10.2.0.0/16
└─ All can communicate

Setup:
1. Create Transit Gateway (hub)
2. Attach all VPCs
3. Update route tables
```

**Setup**:
```bash
# Create Transit Gateway
aws ec2 create-transit-gateway \
  --description "Multi-VPC hub" \
  --options AmazonSideAsn=64512,DefaultRouteTableAssociation=enable

# Output: TransitGatewayId: tgw-12345678

# Attach VPCs
aws ec2 create-transit-gateway-attachment \
  --transit-gateway-id tgw-12345678 \
  --vpc-id vpc-dev \
  --subnet-ids subnet-dev-1a subnet-dev-1b

aws ec2 create-transit-gateway-attachment \
  --transit-gateway-id tgw-12345678 \
  --vpc-id vpc-test \
  --subnet-ids subnet-test-1a subnet-test-1b

aws ec2 create-transit-gateway-attachment \
  --transit-gateway-id tgw-12345678 \
  --vpc-id vpc-prod \
  --subnet-ids subnet-prod-1a subnet-prod-1b

# Routes automatically created (default route table)
# Dev VPC can now reach Test & Prod via TGW
```

---

## COST OPTIMIZATION

### VPC Costs

```
Free:
├─ VPC itself
├─ Subnets
├─ Route tables
├─ Security groups
├─ NACLs
├─ Internet Gateway
├─ VPC Peering (data transfer charged)
└─ Intra-region data transfer

Paid:
├─ NAT Gateway: $32/month + $0.045/GB
├─ NAT Instance: EC2 costs (t3.micro ~$10/month)
├─ VPN Connection: $36/month per tunnel
├─ Direct Connect: $0.30/hour + data transfer
├─ Interface Endpoints: $7/month + $0.01/GB
├─ Transit Gateway: $32/month + $0.02/GB processed
└─ Data transfer (cross-region/out to internet): $0.02-0.09/GB

Optimization:
1. ✅ Use NAT Gateway (vs EC2 instance)
2. ✅ Consolidate NAT (HA with fewer gateways)
3. ✅ Use Gateway Endpoints (free S3/DynamoDB)
4. ✅ Same-region VPC Peering (free data)
5. ✅ VPC Endpoints for private AWS services
6. ✅ Avoid cross-region if possible
```

### Cost Example

```
Monthly costs for 3-tier architecture:

Option 1: Single NAT (no HA)
- NAT Gateway (1): $32/month
- Estimate 100GB outbound: 100 × $0.045 = $4.50
- Internet Gateway: Free
- Total: ~$37/month

Option 2: Multi-NAT (HA)
- NAT Gateway (2, one per AZ): 2 × $32 = $64/month
- Estimate 100GB outbound: 100 × $0.045 = $4.50
- Internet Gateway: Free
- Total: ~$69/month

Option 3: NAT Instance (cost-conscious)
- t3.micro instance (2, HA): 2 × $10 = $20/month
- Data transfer: minimal
- Total: ~$20/month
- Trade-off: Manual management, less reliable
```

---

## DNS ROUTING & RESOLUTION (Advanced Theory)

### DNS in VPC Context

```
AWS DNS architecture:

CRITICAL CONCEPT: DNS in VPC is complicated because:
├─ Internal DNS (Route53 Resolver)
├─ External DNS (public Route53 or external)
├─ Hybrid DNS (on-prem + AWS)
└─ All interacting with routing decisions

DNS Flow (private EC2 → internal service):
1. EC2 queries: "What IP is app.internal?"
2. Route53 Resolver (169.254.169.253:53) intercepts
3. Resolver checks:
   ├─ Private hosted zone (if set up)
   ├─ On-prem resolver (if VPN/Direct Connect)
   └─ Public Route53 (if allowed)
4. Returns private IP (never leaves VPC)
```

### Route53 Private Hosted Zones (Critical Exam Topic)

```
Problem: How do private resources discover each other?
├─ Can't use public DNS (no internet)
├─ Need internal naming (app.internal → 10.0.3.5)
└─ Solution: Route53 Private Hosted Zone

Private Hosted Zone:
├─ Internal DNS only (not publicly resolvable)
├─ Associated with VPC(s)
├─ Records: A, AAAA, CNAME, etc.
├─ Cost: $0.50/month per zone
└─ Wildcard support (*.app.internal)

Pattern: RDS discovery
├─ VPC: 10.0.0.0/16
├─ Private Hosted Zone: "db.internal"
├─ RDS endpoint: db-prod.db.internal → 10.0.5.100 (private IP)
├─ Route53 Resolver intercepts queries
├─ App never needs to know RDS IP
└─ Security: Can't be guessed from outside VPC

Pattern: Load balancer discovery
├─ ALB in public subnets
├─ Internal endpoint: "api.internal"
├─ Points to ALB private IP
├─ Clients use api.internal internally
├─ External clients use api.example.com (different record)
```

### DNS Resolution Order (Exam Critical)

```
EC2 instance queries: "Where is service.internal?"

Resolution order:
1. Check /etc/hosts (local overrides)
2. Check Route53 Resolver (169.254.169.253:53)
   ├─ Check private hosted zones (this VPC)
   ├─ Check private hosted zones (other VPCs if associated)
   ├─ Check on-prem DNS (if VPN/Direct Connect configured)
   └─ Check public Route53 (if set up)
3. Check DHCP options set (can override resolver)
4. External DNS (if allowed)

DHCP Options Set:
├─ Controls DNS servers
├─ Default: AmazonProvidedDNS (Route53 Resolver)
├─ Can override for corporate DNS
├─ Can add domain-name (search domains)

Example: Corporate domain
├─ DHCP option: domain-name = corp.example.com
├─ Query "file-server" → Resolves to file-server.corp.example.com
├─ Transparent to applications
```

### Hybrid DNS (VPC + On-Premises)

```
Problem: On-prem server needs to reach RDS in AWS
├─ App on on-prem tries: rds-prod.db.internal
├─ Local corporate DNS can't resolve (not in their zone)
└─ Solution: DNS forwarding

Solution 1: Route53 Resolver Endpoints
├─ Outbound endpoint: AWS → on-prem DNS
├─ Inbound endpoint: on-prem → AWS DNS
├─ Cost: $0.125/hour per endpoint

Setup:
1. On-prem: Configure DNS to forward "db.internal" → Inbound endpoint IP
2. AWS: Create Inbound endpoint (in private subnet)
3. Create Route53 Resolver rules (db.internal → Inbound endpoint)
4. VPN/Direct Connect connects on-prem to inbound endpoint
5. Result: On-prem DNS queries resolve in AWS private zones

Pattern: Mutual DNS resolution
├─ AWS app queries corp.example.com
├─ Outbound endpoint forwards to on-prem DNS
├─ On-prem app queries db.internal
├─ Inbound endpoint forwards to Route53 Resolver
├─ Bidirectional DNS works seamlessly

Cost example:
├─ Inbound endpoint: $0.125/hour × 24 × 30 = $90/month
├─ Outbound endpoint: $0.125/hour × 24 × 30 = $90/month
├─ Rules: $0.40/zone/month
└─ Total: ~$180/month for full hybrid DNS
```

### DNS Performance & Caching

```
DNS caching strategy:

Layers of caching:
1. EC2 instance: Default 600s TTL (Time To Live)
2. Route53 Resolver: Aggressive caching
3. Network: UDP/53 caching at kernel level
└─ Result: Queries rarely reach authoritative DNS

TTL implications:
├─ Short TTL (60s): Updates visible quickly, more queries
├─ Long TTL (3600s): Cache hit rate high, slow updates
├─ ALB/NLB health checks: Take 60-90s to register
├─ DNS change propagation: Can take hours if TTL is high

Exam trap: "DNS changes not visible"
├─ Likely cause: High TTL + local caching
├─ Solution: Restart app (clear local cache) or wait for TTL
└─ Or: Manually flush DNS cache (systemctl restart systemd-resolved)
```

---

## MULTI-REGION ARCHITECTURE (Advanced Theory)

### Multi-Region Design Patterns

```
Problem: Single-region has failure risk
├─ Region outage (rare but possible)
├─ Disaster recovery needs
├─ Compliance (data residency in multiple regions)
└─ Performance (reduce latency globally)

Solution: Multi-region architecture

Pattern 1: Active-Passive (Disaster Recovery)
├─ Primary region: All traffic
├─ Secondary region: Idle (ready for failover)
├─ RTO: Depends on failover process (minutes to hours)
├─ RPO: Can be minutes (if DB replication enabled)
├─ Cost: ~2x (maintain standby)
└─ Use case: High-availability compliance requirement

Pattern 2: Active-Active (Global Load Balancing)
├─ Both regions active, handle traffic
├─ Route53 geolocation routing
├─ Users routed to nearest region
├─ RTO: Seconds (automatic failover)
├─ RPO: Milliseconds (asynchronous replication)
├─ Cost: ~2x (run everything in both)
└─ Use case: Global SaaS with low latency requirement

Pattern 3: Primary-Secondary (Warm Standby)
├─ Primary: Handles most traffic
├─ Secondary: Scales to handle 10-20% if needed
├─ Route53 weighted routing
├─ Failover in seconds
├─ Cost: 1.2-1.5x
└─ Use case: Balanced cost + HA
```

### Data Replication Strategy

```
Database replication across regions:

Synchronous replication (RPO = 0):
├─ Write waits for confirmation in both locations
├─ Guarantees data never lost
├─ Latency: High (write takes longer)
├─ Available: RDS Multi-AZ (same region), Aurora Global (write forwarding)
├─ NOT available: RDS cross-region read replicas
└─ Use: Financial data, mission-critical

Asynchronous replication (RPO = seconds to minutes):
├─ Write succeeds in primary, copied to secondary after
├─ Potential data loss in failure (up to replication lag)
├─ Latency: Normal (write returns immediately)
├─ Available: RDS cross-region read replicas, Aurora Global DB
├─ Cost: Data transfer + replica instance
└─ Use: Most applications, disaster recovery

RDS Cross-Region Setup:
├─ Create cross-region read replica (asynchronous replication)
├─ Replication lag: Typically seconds, can be minutes under load
├─ Cost: Primary DB + replica DB + cross-region data transfer
├─ Failover: Promote read replica (minutes, manual or automated)
├─ EXAM TRAP: Cross-region = ALWAYS asynchronous
└─ Only Multi-AZ within same region = synchronous

Aurora Global Database (superior option):
├─ Replication lag: Typically <1 second
├─ Up to 5 secondary regions
├─ Managed failover: Can promote secondary in <1 minute
├─ Write forwarding: Secondaries can forward writes to primary
└─ Cost: Higher than RDS replica, but much lower RTO

DynamoDB Global Tables:
├─ Full replication across regions
├─ Asynchronous
├─ Conflict resolution (last-write-wins)
├─ Cost: Double (payment in both regions)
├─ Latency: Sub-100ms reads from local region

S3 Cross-Region Replication:
├─ Asynchronous (seconds to minutes delay)
├─ Per-bucket setting
├─ Versioning required
├─ Cost: Data transfer + replication storage
├─ Exam trap: Old objects not replicated (retroactively)
```

### Route53 Multi-Region Routing

```
Route53 routing policies for multi-region:

1. Geolocation Routing
   └─ Route based on user location
   ├─ User in EU: Send to eu-west-1
   ├─ User in US: Send to us-east-1
   ├─ Requires Route53 health checks
   └─ Latency: Good, predictable

2. Latency-based Routing
   └─ AWS measures latency, picks fastest region
   ├─ No geographic preference
   ├─ Automatic optimization
   ├─ Requires health checks for failover
   └─ Latency: Best, dynamic

3. Failover Routing
   └─ Primary region active, secondary standby
   ├─ Health check on primary
   ├─ Automatic failover on health check failure
   ├─ Binary (not weighted)
   └─ Latency: Good (failover ~15 seconds)

4. Weighted Routing
   └─ Split traffic by percentage
   ├─ 70% region A, 30% region B
   ├─ For gradual migration or warm standby
   ├─ Requires manual failover decision
   └─ Latency: Varies

Health checks:
├─ HTTP/HTTPS endpoint
├─ CloudWatch alarm
├─ Calculated (combine other checks)
├─ Interval: 30s or 10s (fast)
├─ Failover trigger: 3 consecutive failures
└─ Cost: $0.50/month per health check
```

### Regional VPC Design

```
Multi-region VPC setup:

Each region has own VPC:
├─ Primary VPC: 10.0.0.0/16 (us-east-1)
├─ Secondary VPC: 172.16.0.0/16 (eu-west-1)
└─ No overlap (can peer/replicate)

Replication across regions:
├─ VPC peering: NOT available (peering is regional)
├─ Solution: VPN or Direct Connect
├─ Or: Route53 routing + independent resources

Cross-region connectivity options:

1. Inter-Region VPC Peering
   ├─ VPC peering DOES support cross-region (since 2017)
   ├─ Traffic encrypted, stays on AWS backbone
   ├─ Simple point-to-point connection
   ├─ Cost: Standard inter-region data transfer ($0.01-0.02/GB)
   ├─ Limitation: Still non-transitive
   └─ Best for: Small number of VPCs across regions

2. Transit Gateway Peering (inter-region)
   ├─ Connect two Transit Gateways across regions
   ├─ Enables any-to-any connectivity via TGW route tables
   ├─ Simplest for many VPCs across regions
   ├─ Cost: $0.02/GB transferred + TGW attachment fees
   └─ Best for: Hub-and-spoke multi-region with many VPCs

3. VPN between regions
   ├─ Encrypted tunnel over public internet
   ├─ Manual setup, more latency variability
   ├─ Cost: $36/month per connection
   └─ Best for: When encryption on the wire is required

4. Direct Connect + Direct Connect Gateway
   ├─ Private circuit to multiple regions via one DX connection
   ├─ DX Gateway routes to VGWs in different regions
   ├─ High bandwidth, consistent latency
   └─ Best for: High-volume cross-region with on-prem
```

---

## HYBRID ARCHITECTURE (On-Premises + AWS)

### Hybrid Connectivity Options (Exam Critical)

```
Problem: Need to connect on-prem data center to AWS

Option 1: VPN (Easiest)
├─ Cost: $36/month per connection
├─ Speed: 1.25 Gbps per connection
├─ Latency: 50-100ms (depends on internet)
├─ Setup time: Hours
├─ Encryption: Yes (IPSec)
├─ Use case: Small-medium deployments, temporary

Option 2: AWS Direct Connect (Most Reliable)
├─ Cost: $0.30/hour ($219/month) + data transfer
├─ Speed: 1, 10, 100 Gbps (dedicated)
├─ Latency: 20-30ms (consistent)
├─ Setup time: Weeks (need LOA-CFA from AWS)
├─ Encryption: No (but private circuit)
├─ Use case: Large deployments, mission-critical

Option 3: VPN over Direct Connect
├─ Direct Connect + VPN encryption
├─ Best of both worlds
├─ Higher cost but maximum security
└─ Latency: 20-30ms + encryption overhead

Comparison table:
                    | VPN        | Direct Connect | Hybrid
─────────────────────────────────────────────────────────
Cost (monthly)      | $36        | $219 + data    | $255+
Bandwidth           | 1.25 Gbps  | 1-100 Gbps     | 100 Gbps
Latency             | 50-100ms   | 20-30ms        | 20-30ms
Setup time          | Hours      | Weeks          | Weeks
Encryption          | Yes        | No             | Yes
Reliability         | Medium     | High           | Very High
Exam recommendation | Simple,    | High-volume,   | Critical,
                    | easy       | mission-crit   | secure

Exam scenario: Company needs <30ms latency + HA
└─ Answer: Direct Connect + backup VPN

Exam scenario: Temporary extension to AWS
└─ Answer: VPN (easiest)
```

### Site-to-Site VPN Deep Dive

```
VPN connection components:

1. Customer Gateway (on-prem side)
   ├─ Physical device (Cisco, Juniper, Fortinet, etc.)
   ├─ OR software (OpenVPN, OpenSwan, etc.)
   ├─ Public IP: Endpoint on internet
   ├─ BGP ASN: For routing (optional)
   └─ Initiates connection to AWS

2. Virtual Private Gateway (AWS side)
   ├─ AWS-managed VPN endpoint
   ├─ One per VPC
   ├─ Attached to VPC
   ├─ Receives on-prem traffic
   └─ Cost: Included with VPN connection

3. VPN Connection
   ├─ Tunnel 1: Primary (between CGW and VGW)
   ├─ Tunnel 2: Backup (automatic failover)
   ├─ Each tunnel: Separate IP/port
   ├─ Both active (redundant)
   └─ Cost: $36/month

Routing setup:
├─ Static route: Specify on-prem CIDR → VGW
├─ Dynamic route: Use BGP to exchange routes
└─ Route propagation: Enable in route table

VPN tunnel state:
├─ UP: Tunnel active
├─ DOWN: Tunnel failed (auto-failover to other tunnel)
├─ REKEYING: Keys refreshing (normal, every hour)
└─ Failover time: <10 seconds

Security:
├─ IPSec encryption (AES-128, AES-192, AES-256)
├─ DPD (Dead Peer Detection): Detect tunnel failure
├─ Perfect Forward Secrecy (PFS): Old sessions can't be compromised
└─ Cost: Included (no extra charge for encryption)
```

### Direct Connect Deep Dive

```
AWS Direct Connect architecture:

1. Customer facility (on-prem)
   ├─ DX port (1G, 10G, 100G)
   ├─ Cross-connect to AWS equipment
   ├─ Requires CAT5e+ cabling
   └─ Delay: 1-7 days for cross-connect

2. AWS Direct Connect location
   ├─ Co-location facility
   ├─ Direct Connect equipment
   ├─ Multiple regions available (varies by location)
   └─ Check availability in each region

3. LOA-CFA (Letter of Authorization)
   ├─ AWS provides document to data center
   ├─ Authorizes cross-connect
   ├─ Required for setup
   └─ Obtained via AWS console

Virtual Interfaces (VIFs):
├─ Public VIF: Connect to AWS public services (S3, DynamoDB, etc.)
├─ Private VIF: Connect to VPC (via Virtual Gateway)
├─ Each VIF: Separate routing
├─ VLAN tagging: Multiple VIFs on same physical connection
└─ Cost: Per VIF

Bandwidth options:
├─ 1 Gbps: 50 ports available (rarely full)
├─ 10 Gbps: Good for medium enterprises
├─ 100 Gbps: Large enterprises only
└─ Pricing: Hourly + data transfer (expensive at scale)

HA with Direct Connect:
├─ Setup 2 connections (different DX locations if possible)
├─ Each VPC gets 2 Private VIFs
├─ Automatic failover between connections
├─ Cost: 2x Direct Connect cost (~$438/month minimum)
```

### Hybrid DNS Architecture

```
(Covered in depth in DNS ROUTING section above)

Key pattern: 
├─ On-prem servers → need to resolve AWS resources (RDS, etc.)
├─ AWS apps → need to resolve on-prem servers (AD, file servers, etc.)
└─ Solution: Route53 Resolver Endpoints (bidirectional)
```

### Hybrid Network Diagram

```
                    ┌─────────────────────────────┐
                    │      AWS Region             │
                    │   VPC: 10.0.0.0/16          │
                    │                             │
   ┌─────────────────┤  Route53 Private Zones    ├────────────────┐
   │                 │  - db.internal → RDS     │                │
   │                 │  - app.internal → ALB    │                │
   │                 └──────────┬────────────────┘                │
   │                            │                                 │
   │  ┌────────────────────────┐│┌───────────────────────────┐    │
   │  │ Virtual Private Gateway││ Resolver Endpoints (HybridDNS)  │
   │  │ (IPSec tunnel target)  │└───────────────────────────┘    │
   │  └────────────────────────┘│                                 │
   │                            │                                 │
   │                 ┌──────────┴──────────┐                      │
   │                 │   Direct Connect    │                      │
   │                 │   or VPN Tunnel     │                      │
   │                 └──────────┬──────────┘                      │
   │                            │                                 │
   │                        INTERNET                              │
   │                            │                                 │
   │         ┌──────────────────┴──────────────────┐              │
   │         │       On-Premises Data Center       │              │
   │         │   10.100.0.0/16                     │              │
   │         ├─────────────────────────────────────┤              │
   │         │  Corp DNS Server                    │              │
   │         │  - file.corp → 10.100.5.1          │              │
   │         │  - db.corp → 10.100.5.2            │              │
   │         ├─────────────────────────────────────┤              │
   │         │  Customer Gateway (VPN/DX endpoint) │              │
   │         └─────────────────────────────────────┘              │
   │                                                               │
   └────────────────────────────────────────────────────────────┘

Traffic flow:
├─ On-prem app wants RDS: Queries corp DNS
├─ Corp DNS forwards to Resolver Inbound Endpoint (AWS)
├─ AWS Resolver checks private hosted zones
├─ Returns 10.0.5.100 (RDS private IP)
├─ On-prem app connects via VPN/DX to that IP
└─ Connection established

Reverse flow:
├─ AWS app wants file server: Queries Route53 Resolver
├─ Resolver sees corp.local → Forwards to on-prem DNS
├─ On-prem DNS returns 10.100.5.1
├─ AWS app connects via VPN/DX to on-prem file server
└─ Connection established
```

---

## AWS PRIVATELINK & VPC ENDPOINT SERVICES (SAP Critical)

### PrivateLink Architecture

```
Problem: How to expose a service privately across accounts/VPCs
without VPC peering, without internet, without NAT?

Answer: AWS PrivateLink

How it works:
├─ Service provider creates Network Load Balancer (NLB)
├─ Provider creates VPC Endpoint Service (points to NLB)
├─ Consumer creates Interface VPC Endpoint in their VPC
├─ Endpoint creates ENIs in consumer's subnets
├─ Traffic flows: Consumer ENI → AWS backbone → Provider NLB
└─ Never traverses public internet

Provider side:
├─ Application behind NLB
├─ VPC Endpoint Service wraps the NLB
├─ Allowlist: Which AWS accounts can connect
├─ Acceptance: Manual or automatic

Consumer side:
├─ Interface VPC Endpoint in private subnets
├─ Gets private IP address (ENI in consumer VPC)
├─ DNS resolves to private IP
├─ Security group controls access to endpoint
└─ Feels like a local resource

vs VPC Peering:
├─ Peering: Exposes ENTIRE VPC network (all subnets, all ports)
├─ PrivateLink: Exposes SINGLE service (one NLB, specific ports)
├─ Peering: Requires non-overlapping CIDRs
├─ PrivateLink: CIDR overlap is fine (no route table changes)
├─ Peering: Non-transitive
├─ PrivateLink: One-directional (consumer → provider only)

Exam scenario: "Multi-tenant SaaS needs to give each customer
private access to their API"
├─ Answer: PrivateLink
├─ Each customer creates endpoint in their VPC
├─ Traffic never leaves AWS network
├─ No CIDR planning required
├─ NOT: VPC peering (doesn't scale, exposes too much)
```

### Built-in AWS PrivateLink (Interface Endpoints)

```
Most AWS services support Interface VPC Endpoints via PrivateLink:
├─ EC2 API, S3 (interface type), SQS, SNS, Secrets Manager
├─ Systems Manager, CloudWatch Logs, KMS, STS
├─ Over 100 services

Why use them:
├─ Private subnets can reach AWS APIs without NAT Gateway
├─ Saves NAT Gateway data processing costs ($0.045/GB)
├─ Interface endpoint cost: $0.01/GB (cheaper for high volume)
├─ Security: Traffic stays on AWS network
└─ Compliance: No internet exposure

Cost comparison:
├─ NAT Gateway: $32/month + $0.045/GB
├─ Interface Endpoint: $7.30/month per AZ + $0.01/GB
├─ Break even: ~175 GB/month per endpoint
├─ Above 175 GB: Interface endpoint is cheaper
├─ Below 175 GB: NAT Gateway might be simpler

Exam trap: Gateway vs Interface endpoints
├─ Gateway endpoints: S3, DynamoDB only. FREE. Route table entry.
├─ Interface endpoints: 100+ services. PAID. ENI in subnet.
├─ S3 supports BOTH types (gateway is free, interface is paid)
└─ When question says "free private access to S3" → Gateway endpoint
```

---

## TRANSIT GATEWAY ADVANCED (SAP Depth)

### Route Table Segmentation

```
Transit Gateway (TGW) is not just "connect everything":
├─ Route tables control which VPCs can talk to which
├─ Segmentation = isolation between groups of VPCs
├─ Critical for security and compliance

Default behavior:
├─ All attachments share one route table
├─ All VPCs can reach all VPCs
├─ All VPCs can reach on-prem
└─ This is usually TOO open

Segmented design:

TGW Route Table: "shared-services"
├─ Routes to: VPC-shared (DNS, AD, monitoring)
├─ All VPCs associated
└─ Everyone can reach shared services

TGW Route Table: "production"
├─ Routes to: VPC-prod-web, VPC-prod-api, VPC-prod-db
├─ Only prod VPCs associated
└─ Dev cannot reach prod

TGW Route Table: "development"
├─ Routes to: VPC-dev, VPC-staging
├─ Only dev VPCs associated
└─ Prod cannot reach dev

TGW Route Table: "on-premises"
├─ Routes to: VPN/DX attachment
├─ Selectively associated (not all VPCs need on-prem)
└─ Sandbox VPCs explicitly excluded

Result: Network segmentation without firewalls
├─ Prod ↔ Shared: Yes
├─ Dev ↔ Shared: Yes
├─ Prod ↔ Dev: No (different route tables)
├─ Sandbox ↔ On-prem: No (not associated)
```

### Centralized Egress

```
Problem: Every VPC has its own NAT Gateway = expensive

Centralized egress pattern:
├─ One "egress VPC" with NAT Gateways
├─ All other VPCs route 0.0.0.0/0 through TGW to egress VPC
├─ Egress VPC routes to internet via NAT + IGW
├─ Other VPCs: No NAT needed

Before (per-VPC NAT):
├─ 10 VPCs × 2 NAT Gateways (HA) × $32 = $640/month
├─ Plus data processing per NAT

After (centralized):
├─ 1 Egress VPC × 2 NAT Gateways × $32 = $64/month
├─ Plus TGW attachment: 10 × $36 = $360/month
├─ Total: $424/month vs $640/month
├─ Savings increase with more VPCs

Trade-off:
├─ Pro: Cost savings, centralized logging, single firewall point
├─ Con: Single point of failure (mitigate with Multi-AZ NAT)
├─ Con: Extra hop adds ~1ms latency
└─ Con: TGW bandwidth limits (50 Gbps per AZ)
```

### Centralized Inspection (Firewall)

```
Pattern: Route all inter-VPC traffic through inspection VPC

TGW → Inspection VPC (AWS Network Firewall) → TGW → Destination

Use cases:
├─ IDS/IPS (Intrusion Detection/Prevention)
├─ Deep packet inspection
├─ Compliance logging
├─ Blocking known-bad traffic

AWS Network Firewall:
├─ Managed service in inspection VPC
├─ Stateful and stateless rules
├─ Domain name filtering
├─ Cost: $0.395/hour + $0.065/GB
└─ Alternative: 3rd party (Palo Alto, Fortinet) on EC2

Exam scenario: "Need to inspect all traffic between VPCs"
├─ Answer: TGW + centralized inspection VPC + Network Firewall
├─ NOT: Security groups (they don't see inter-VPC traffic)
├─ NOT: NACLs (subnet-level only, within one VPC)
```

---

## NETWORK PERFORMANCE OPTIMIZATION

### Latency Reduction

```
Sources of network latency and how to reduce:

1. Geographic distance
   ├─ Speed of light: ~1ms per 200km
   ├─ US East ↔ EU West: ~80ms
   ├─ Solution: Deploy in region closest to users
   ├─ Solution: Use CloudFront for edge caching
   └─ Solution: Global Accelerator for TCP/UDP optimization

2. Network hops
   ├─ Each hop: 0.5-2ms additional
   ├─ Public internet: 10-20 hops typical
   ├─ AWS backbone: 2-5 hops typical
   ├─ Solution: PrivateLink (fewer hops)
   ├─ Solution: VPC endpoints (stay on AWS network)
   └─ Solution: Same-AZ placement (minimize hops)

3. Processing overhead
   ├─ NAT Gateway: ~0.5ms per hop
   ├─ NLB: <1ms
   ├─ ALB: 1-5ms (HTTP parsing overhead)
   ├─ Security group evaluation: negligible
   └─ Solution: Use NLB for latency-sensitive (TCP passthrough)

4. Instance networking
   ├─ Enhanced Networking (ENA): Required for modern instances
   ├─ SR-IOV: Hardware-level networking, bypasses hypervisor
   ├─ Placement Groups:
   │  ├─ Cluster: Same rack, lowest latency (<0.25ms)
   │  ├─ Spread: Different racks, higher availability
   │  └─ Partition: Separate failure domains (big data)
   ├─ Jumbo Frames: 9001 MTU within VPC (reduces overhead)
   └─ Solution: Cluster placement group for HPC/low-latency

5. DNS resolution
   ├─ Cold DNS lookup: 50-100ms
   ├─ Cached DNS: <1ms
   ├─ Solution: Keep TTL reasonable (60-300s)
   ├─ Solution: Use Route53 (fastest AWS DNS)
   └─ Solution: Enable DNS caching in application

Measuring latency:
├─ VPC Reachability Analyzer: Connectivity test (not latency)
├─ CloudWatch NetworkIn/NetworkOut: Throughput, not latency
├─ Custom: ping, traceroute, iperf from EC2
├─ Network Manager: Path latency for TGW/DX
└─ Exam tip: AWS doesn't have a native "latency monitor"
   between VPC resources — you must measure it yourself
```

### Bandwidth Optimization

```
Bandwidth limits (know for exam):

EC2 instances:
├─ t3.micro: Up to 5 Gbps (burstable)
├─ m5.large: Up to 10 Gbps
├─ m5.4xlarge: Up to 10 Gbps
├─ m5.24xlarge: 25 Gbps
├─ c5n.18xlarge: 100 Gbps (network optimized)
├─ p4d.24xlarge: 400 Gbps (GPU instances)
└─ Rule: Bigger instance = more network bandwidth

NAT Gateway: 45 Gbps per gateway (scales automatically)
Transit Gateway: 50 Gbps per AZ attachment
VPN: 1.25 Gbps per tunnel (2 tunnels = 2.5 Gbps with ECMP)
Direct Connect: 1, 10, or 100 Gbps (physical circuit)
VPC Peering: No bandwidth limit (limited by instances)

Optimization strategies:
├─ Compress data before transfer (reduce bytes)
├─ Use S3 Transfer Acceleration for uploads
├─ Use placement groups for high-throughput within AZ
├─ Enable enhanced networking (ENA)
├─ Use larger instance types for network-heavy workloads
└─ ECMP (Equal-Cost Multi-Path) for VPN aggregation
```

---

## AWS EDGE & HYBRID COMPUTE (SAA + SAP)

### Outposts, Wavelength, Local Zones

```
These extend AWS infrastructure BEYOND standard regions.
Exam tests: "Which one for THIS use case?"

AWS Outposts:
├─ What: AWS hardware rack installed in YOUR data center
├─ Why: Run AWS services on-premises (same APIs, same tools)
├─ Use cases:
│  ├─ Data residency: Data must stay in your building
│  ├─ Low latency: App needs <5ms to on-prem systems
│  ├─ Local processing: Process data locally, sync to cloud
│  └─ Hybrid: Gradually migrate while keeping some on-prem
├─ Services available: EC2, EBS, S3, RDS, ECS, EKS, etc.
├─ Cost: Significant (AWS ships, installs, maintains the rack)
└─ Exam signal: "Must keep data on-premises" or "hybrid with same AWS API"

AWS Local Zones:
├─ What: AWS infrastructure in a city NEAR users (not a full region)
├─ Why: Lower latency for users in specific metro areas
├─ Locations: Los Angeles, Boston, Houston, Miami, etc.
├─ Use cases:
│  ├─ Real-time gaming (need <10ms to nearest AWS)
│  ├─ Media rendering (content creators in specific city)
│  ├─ Live video streaming
│  └─ When region is too far but you don't need a full data center
├─ Services: EC2, EBS, VPC subnets, ALB, ECS
├─ Networking: Extends your VPC (create subnets in Local Zone)
└─ Exam signal: "Single-digit millisecond latency to end users in [city]"

AWS Wavelength:
├─ What: AWS compute embedded in 5G telecom carrier networks
├─ Why: Ultra-low latency for mobile/5G applications
├─ Partners: Verizon, Vodafone, KDDI, SK Telecom
├─ Use cases:
│  ├─ Autonomous vehicles (real-time processing)
│  ├─ AR/VR (augmented/virtual reality)
│  ├─ Interactive gaming on mobile
│  └─ IoT at the edge
├─ Services: EC2, EBS (very limited compared to full region)
├─ Traffic stays on carrier network (never traverses internet)
└─ Exam signal: "5G", "ultra-low latency mobile", "carrier network"

Decision tree:
├─ "Data must stay in my building" → Outposts
├─ "Low latency to users in a specific city" → Local Zones
├─ "Ultra-low latency for mobile/5G apps" → Wavelength
├─ "Low latency globally for web content" → CloudFront (CDN)
├─ "Low latency globally for TCP/UDP" → Global Accelerator
└─ "Standard workload, no special latency need" → Regular AWS Region
```

---

## BEST PRACTICES

```
Design:
1. ✅ Plan IP ranges upfront (no overlap for future peering)
2. ✅ Separate public/private subnets
3. ✅ Multi-AZ (high availability)
4. ✅ Use /16 for VPC (65k IPs)
5. ✅ Use /24 for subnets (256 IPs)

Security:
1. ✅ Least privilege security groups
2. ✅ NACLs for subnet-level rules (rarely needed)
3. ✅ Flow Logs for debugging
4. ✅ No open 0.0.0.0/0 unless necessary
5. ✅ Restrict SSH (specific IPs)

Networking:
1. ✅ One NAT Gateway per AZ (HA)
2. ✅ Internet Gateway for public subnets
3. ✅ Use VPC Endpoints (private, secure)
4. ✅ VPC Peering for multi-VPC (transitive = Transit Gateway)
5. ✅ DNS enabled on VPC

Monitoring:
1. ✅ Enable Flow Logs
2. ✅ CloudWatch VPC metrics
3. ✅ Reachability Analyzer for debugging
4. ✅ Security group rule audits
5. ✅ Regular connectivity tests
```

---

## TROUBLESHOOTING

### Can't reach EC2 instance

```
Debugging checklist:
1. Security Group
   - Inbound rule allows traffic?
   - aws ec2 describe-security-groups --group-ids sg-12345678

2. NACL
   - Subnet NACL allows inbound?
   - Ephemeral ports (1024-65535) open?
   - aws ec2 describe-network-acls --network-acl-ids acl-12345678

3. Route Table
   - Route to destination exists?
   - aws ec2 describe-route-tables --route-table-ids rtb-12345678

4. Internet Gateway (for public access)
   - IGW attached to VPC?
   - Route table points to IGW?

5. Public IP
   - Instance has public IP (if reaching from internet)?
   - aws ec2 describe-instances --instance-ids i-12345678

6. Flow Logs
   - Enable Flow Logs
   - Query for REJECT traffic
```

### VPC Peering not working

```
Debugging:
1. Route tables
   - Both VPCs have routes to peer CIDR?
   - aws ec2 describe-route-tables

2. Security groups
   - Destination SG allows source IP/SG?
   - aws ec2 describe-security-groups

3. Peering connection status
   - Is it in "active" state?
   - aws ec2 describe-vpc-peering-connections

4. CIDR overlap
   - VPCs can't have overlapping CIDR blocks
   - Verify ranges don't conflict

5. Transitive peering
   - VPC Peering is NOT transitive
   - Use Transit Gateway if needed
```

### NAT Gateway not working

```
Instance can't reach internet (outbound):

Debugging:
1. Route table
   - Default route (0.0.0.0/0) points to NAT?
   - aws ec2 describe-route-tables --route-table-ids rtb-12345678

2. NAT state
   - NAT Gateway available?
   - aws ec2 describe-nat-gateways

3. Elastic IP
   - EIP allocated and associated?
   - aws ec2 describe-addresses

4. Security group
   - Outbound rule allows traffic?
   - Default allows all outbound

5. NACL
   - Inbound ephemeral ports (1024-65535) allowed?
```

