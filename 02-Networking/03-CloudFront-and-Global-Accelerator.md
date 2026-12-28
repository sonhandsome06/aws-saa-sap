# CloudFront & AWS Global Accelerator — Content Delivery & Performance Guide

> **Notion tip:** Type /table of contents at the top of this page to get a clickable outline of all sections.

---

## FUNDAMENTAL CONCEPTS — EDGE NETWORKING

### The Latency Problem and How Edge Solves It

```
Physics problem: Speed of light is finite.
├─ US East → Europe: ~80ms round trip
├─ US East → Asia: ~200ms round trip
├─ Every user request pays this penalty
└─ For a web page with 50 assets: 50 × 200ms = 10 seconds of latency

Solution: Put content CLOSER to users.

AWS has 600+ edge locations worldwide — data centers positioned
near major population centers, separate from AWS regions.

Two services use these edge locations:

CloudFront (Content Delivery Network):
├─ CACHES content at edge locations
├─ Static: Images, CSS, JS, videos (huge latency savings)
├─ Dynamic: API responses with short TTL (some savings)
├─ How: First request fetches from origin, caches at edge
│  Subsequent requests served from edge (sub-50ms)
└─ Think: "Put copies of your content everywhere"

Global Accelerator (Network Optimization):
├─ Does NOT cache (every request goes to origin)
├─ Routes traffic onto AWS backbone at nearest edge
├─ AWS backbone is faster/more reliable than public internet
├─ Provides static Anycast IPs (don't change on failover)
├─ How: User → nearest edge → AWS backbone → origin region
└─ Think: "Use a faster road to reach your servers"

When to use which:
├─ Cacheable content (images, pages, APIs): CloudFront
├─ Non-cacheable, TCP/UDP (gaming, IoT, VoIP): Global Accelerator
├─ Both (common): CloudFront for static + Global Accelerator for real-time
└─ Neither: If all users are in one region (no edge benefit)
```

---

## CLOUDFRONT OVERVIEW

### What is CloudFront?

**CloudFront** = Content Delivery Network (CDN)

```
Without CloudFront:
User in Tokyo → Internet → S3 in us-east-1
Latency: 200-300ms (slow!)

With CloudFront:
User in Tokyo → CloudFront edge (Tokyo)
Cache hit: < 50ms (10× faster!)
If cache miss: → S3 in us-east-1 → Back to edge
```

**Key points**:
```
✅ 600+ edge locations worldwide
✅ Caches content at edge (near users)
✅ Faster delivery (lower latency)
✅ Reduces origin load
✅ Built-in DDoS protection
✅ Works with S3, ELB, API Gateway, custom origin
```

### How CloudFront Works

```
1. User requests: GET /image.jpg from d1234.cloudfront.net

2. CloudFront checks edge location:
   ├─ Cache hit → Return from edge (< 50ms) ✅
   └─ Cache miss → Fetch from origin

3. Fetch from origin:
   - S3, ELB, API Gateway, or custom web server
   - Bring to edge location
   - Cache for TTL

4. Return to user + cache at edge
   └─ Next user in same region gets cache hit!
```

### Edge Locations vs Regions

```
AWS Regions:          (12 regions, ~4 locations each)
├─ us-east-1
├─ eu-west-1
├─ ap-southeast-1
└─ ... (12 total)

Edge Locations:       (600+ locations)
├─ Tokyo, London, Sydney, São Paulo, etc.
├─ Smallest AWS compute locations
├─ Caching/delivery only
└─ NOT full regions

CloudFront uses:
- 600+ edge locations for caching
- 12 regional edge caches for aggregation
- Improves performance globally
```

---

## CLOUDFRONT DEEP DIVE

### Creating Distribution

**Distribution** = CloudFront configuration

```bash
# Create distribution (S3 origin)
aws cloudfront create-distribution \
  --distribution-config '{
    "CallerReference": "'"$(date +%s)"'",
    "DefaultRootObject": "index.html",
    "Origins": {
      "Quantity": 1,
      "Items": [{
        "Id": "S3Origin",
        "DomainName": "my-bucket.s3.amazonaws.com",
        "S3OriginConfig": {}
      }]
    },
    "DefaultCacheBehavior": {
      "AllowedMethods": {
        "Quantity": 7,
        "Items": ["GET", "HEAD", "DELETE", "OPTIONS", "PATCH", "POST", "PUT"]
      },
      "CachePolicyId": "658327ea-f89d-4fab-a63d-7e88639e58f6",
      "ViewerProtocolPolicy": "redirect-to-https",
      "TargetOriginId": "S3Origin"
    },
    "Enabled": true
  }'

# Output: Distribution ID (e.g., d123xyz.cloudfront.net)

# Use custom domain: Add CNAME record
# www.example.com → d123xyz.cloudfront.net
```

### Cache Behaviors

**Cache behavior** = How to handle requests for specific paths

```
Example routing:
/images/*        → S3 origin, cache 1 hour
/api/*           → API Gateway, cache 0 sec (no caching)
/health-check    → Never cache (compress before/after)
/static/*        → S3 origin, cache 1 day
```

**Setup**:
```bash
# Add cache behavior for /api/* (no caching)
aws cloudfront create-distribution-config \
  --distribution-config '{
    ...
    "CacheBehaviors": [{
      "PathPattern": "/api/*",
      "AllowedMethods": {
        "Quantity": 7,
        "Items": ["GET", "HEAD", "DELETE", "OPTIONS", "PATCH", "POST", "PUT"]
      },
      "CachePolicyId": "4135ea3d-c35d-46eb-81d7-realedithere",
      "ViewerProtocolPolicy": "https-only",
      "TargetOriginId": "APIOrigin",
      "Compress": true
    }]
  }'

Result:
- /images/ → S3 cache
- /api/ → API Gateway, no cache
- Other → Default cache behavior
```

### Caching Headers (TTL Control)

```
CloudFront respects HTTP headers from origin:

1. Cache-Control: max-age=3600
   → Cache for 1 hour

2. Cache-Control: max-age=0, no-cache
   → Don't cache, validate on each request

3. Cache-Control: max-age=86400, public
   → Cache for 1 day, publicly cacheable

4. Cache-Control: private
   → Don't cache in shared caches

5. Expires: Wed, 30 Oct 2024 10:00:00 GMT
   → Cache until this date

Origin must set these headers!
CloudFront respects them automatically.
```

**Best practice**:
```
Static content (/images, /css, /js):
Cache-Control: max-age=31536000  (1 year)

API responses (/api/):
Cache-Control: max-age=0, no-cache  (no cache)

HTML:
Cache-Control: max-age=3600  (1 hour)
```

### Cache Invalidation

```
Problem: Updated image in S3, CloudFront still serves old version
Solution: Invalidate cache

Methods:
1. Set short TTL (but slow to invalidate)
2. Use versioned filenames (image-v2.jpg)
3. Invalidate path pattern
```

**Invalidate path**:
```bash
# Invalidate specific path
aws cloudfront create-invalidation \
  --distribution-id d123xyz \
  --paths "/images/photo.jpg"

# Invalidate all in directory
aws cloudfront create-invalidation \
  --distribution-id d123xyz \
  --paths "/images/*"

# Invalidate everything
aws cloudfront create-invalidation \
  --distribution-id d123xyz \
  --paths "/*"

Cost: First 3000/month free, then $0.005/path
```

### CloudFront Features

#### Compression (Reduce Data Transfer)

```
Enable:
aws cloudfront create-distribution \
  --distribution-config '{
    "DefaultCacheBehavior": {
      "Compress": true
    }
  }'

How it works:
1. Request text/html/json from origin
2. CloudFront compresses with gzip
3. Send compressed to client (smaller)

Savings: 60-80% for text content
```

#### Query String Forwarding

```
Normal:
GET /products?color=red
GET /products?color=blue
→ Two separate cache keys → Two misses

With query string forwarding:
→ Single cache key (ignore query string)
→ Same cache item returned

Use:
- Query parameters don't affect content
- Increase cache hit ratio
```

#### Geographic Restrictions

```
Whitelist countries: Allow access in specific countries
Blacklist countries: Deny access in specific countries

Use:
✅ License restrictions (content available in US only)
✅ Compliance (GDPR, data residency)
✅ DDoS mitigation
```

#### Lambda@Edge

```
Run custom code at CloudFront edges:

Use cases:
✅ Modify request (add headers, rewrite)
✅ Modify response (add headers)
✅ Personalization
✅ Security checks
✅ A/B testing

Example: Redirect mobile users
if User-Agent contains "mobile" → Redirect to /mobile/
```

### CloudFront Analytics & Monitoring

```bash
# Get cache statistics
aws cloudfront get-distribution-statistics \
  --id d123xyz

# CloudWatch metrics
- Requests: Number of requests
- BytesDownloaded: Data served
- BytesUploaded: Data uploaded
- 4xxErrorRate: Errors from edge
- 5xxErrorRate: Errors from origin

# Access logs
aws cloudfront create-distribution-config \
  --logging-enabled '{
    "Enabled": true,
    "IncludeCookies": false,
    "Bucket": "my-logs.s3.amazonaws.com",
    "Prefix": "cloudfront-logs/"
  }'
```

---

## GLOBAL ACCELERATOR OVERVIEW

### What is Global Accelerator?

**Global Accelerator** = Optimize routing to AWS endpoints

```
Different from CloudFront:
CloudFront caches content (CDN)
Global Accelerator routes traffic intelligently (NOT a cache)

Use case: Send user to best endpoint for performance/availability
```

### How Global Accelerator Works

```
1. User connects to anycast IP (global address)

2. Global Accelerator routes to nearest edge

3. Edge determines best endpoint:
   ├─ Check health of all endpoints
   ├─ Choose lowest latency endpoint
   ├─ If endpoint down, failover to next
   └─ Optimize for performance + availability

4. Private connection to endpoint
   └─ Users gets optimal routing

Result: < 30ms routing decision
```

### Global Accelerator vs Direct Connection

```
Direct connection:
User → Route 53 DNS → Resolve to endpoint IP
       └─ 50-100ms latency
       └─ May not be optimal endpoint

With Global Accelerator:
User → Anycast IP (edge) → Best endpoint
       └─ < 30ms routing
       └─ Always optimal endpoint
       └─ Automatic failover
```

### Global Accelerator Components

```
Accelerator:        Main resource
├─ Anycast IP:      Global IP address (advertised globally)
└─ Listener:        Port configuration (80, 443, 8080, etc)
   └─ Endpoint Group: Collection of endpoints
      ├─ Region: AWS region for endpoints
      ├─ Endpoints:
      │  ├─ ELB (Network/Application Load Balancer)
      │  ├─ EC2 instance
      │  └─ Elastic IP
      └─ Traffic Dial: % traffic to send (for testing)
```

---

## GLOBAL ACCELERATOR DEEP DIVE

### Creating Global Accelerator

```bash
# Create accelerator
aws globalaccelerator create-accelerator \
  --name my-accelerator \
  --ip-address-type IPV4 \
  --enabled

# Output:
# IpAddress: 1.2.3.4 (anycast IP)
# IpAddressType: IPV4

# Create listener (port 443 for HTTPS)
aws globalaccelerator create-listener \
  --accelerator-arn arn:aws:globalaccelerator:... \
  --port-ranges "FromPort=443,ToPort=443" \
  --protocol TCP

# Create endpoint group (us-east-1 region)
aws globalaccelerator create-endpoint-group \
  --listener-arn arn:aws:globalaccelerator:... \
  --endpoint-group-region us-east-1 \
  --endpoint-configurations "EndpointId=i-12345...,Weight=100" \
  --traffic-dial-percentage 100 \
  --health-check-protocol TCP \
  --health-check-port 443 \
  --health-check-interval-seconds 30

# Create endpoint group (eu-west-1 region) for failover
aws globalaccelerator create-endpoint-group \
  --listener-arn arn:aws:globalaccelerator:... \
  --endpoint-group-region eu-west-1 \
  --endpoint-configurations "EndpointId=i-67890...,Weight=100" \
  --traffic-dial-percentage 100

# Result: User connects to 1.2.3.4
# Global Accelerator routes to best endpoint across regions
```

### Health Checks & Failover

```
Health Check:
├─ Protocol: TCP, UDP
├─ Port: Application port
├─ Interval: 30 seconds
├─ Threshold: 3 consecutive failures = unhealthy
└─ Action: Route to healthy endpoint

Failover example:
US endpoint down:
1. Health check fails (3 times)
2. Global Accelerator detects
3. Traffic rerouted to EU endpoint
4. Users continue with minimal disruption
5. When US recovers, traffic returns
```

### Traffic Dials (Testing)

```
Traffic Dial: Send only % of traffic to endpoint group

Use case: Canary deployment

Setup:
- US: 90% traffic
- EU: 10% traffic (test new version)

Monitor metrics:
- 10% to EU for 1 hour
- Check error rate, latency
- If good: Increase to 50/50
- If problems: Keep at 90/10
```

---

## CLOUDFRONT VS GLOBAL ACCELERATOR

### Head-to-Head Comparison

| Feature | CloudFront | Global Accelerator |
|---------|-----------|-------------------|
| **Purpose** | Cache content (CDN) | Route traffic optimally |
| **Caching** | Yes (600+ edge locations) | No (routing only) |
| **Use case** | Static files, media | Real-time apps, APIs |
| **Latency** | 50-100ms (depends on cache) | < 30ms (always optimal) |
| **Cost** | $0.085/GB (data transfer) | $0.025/hour + $0.006/GB |
| **Protocol** | HTTP/HTTPS | TCP/UDP |
| **Origin** | S3, ELB, API Gateway, web | ALB, NLB, EC2, EIP |
| **Setup** | Easy (select origin) | Complex (multiple regions) |

### When to Use CloudFront

```
✅ Website static files (images, CSS, JS)
✅ Media streaming (video, audio)
✅ API responses (cacheable)
✅ Large files (distributions, patches)
✅ Cost optimization (cache = fewer origin requests)

Example: Website with 10TB images
- S3: $230/month + data transfer
- CloudFront: $200/month (cheaper cache hits!)
```

### When to Use Global Accelerator

```
✅ Real-time applications (gaming, trading)
✅ APIs that can't be cached
✅ Multi-region active-active setup
✅ Sub-millisecond latency required
✅ Automatic failover between regions

Example: Gaming backend
- Latency critical
- Can't cache (real-time data)
- Need instant failover
- Multi-region deployment
```

### Combining Both

```
Optimal setup for complex applications:

User → CloudFront (caching layer)
    → Global Accelerator (routing)
    → Multiple regions (failover)
    → Origin endpoints

Benefits:
✅ Cache what can be cached
✅ Route cached misses optimally
✅ Multi-region resilience
✅ Best performance
```

---

## PRACTICAL EXAMPLES

### Example 1: Website with CloudFront

```bash
# Setup: S3 bucket with website

# 1. Create S3 bucket with static files
aws s3 mb s3://my-website
aws s3 cp index.html s3://my-website/
aws s3 cp images/ s3://my-website/images/ --recursive

# 2. Create CloudFront distribution
aws cloudfront create-distribution \
  --distribution-config '{
    "CallerReference": "'"$(date +%s)"'",
    "Origins": {
      "Quantity": 1,
      "Items": [{
        "Id": "S3Origin",
        "DomainName": "my-website.s3.amazonaws.com",
        "S3OriginConfig": {}
      }]
    },
    "DefaultCacheBehavior": {
      "AllowedMethods": {"Quantity": 2, "Items": ["GET", "HEAD"]},
      "ViewerProtocolPolicy": "redirect-to-https",
      "Compress": true,
      "CachePolicyId": "658327ea-f89d-4fab-a63d-7e88639e58f6",
      "TargetOriginId": "S3Origin"
    },
    "DefaultRootObject": "index.html",
    "Enabled": true
  }'

# 3. Add custom domain
# In Route 53: www.example.com CNAME d123xyz.cloudfront.net

# 4. Add SSL certificate
# In ACM: Create/import certificate for www.example.com
# In CloudFront: Select certificate

# Result: www.example.com → CloudFront → S3
# Performance: < 50ms latency worldwide
# Cost: ~$10-20/month (cached content cheap)
```

### Example 2: API with Global Accelerator

```bash
# Setup: API in multiple regions, need low latency

# 1. Create Global Accelerator
aws globalaccelerator create-accelerator \
  --name my-api-accelerator \
  --enabled

# Output: 1.2.3.4 (global IP)

# 2. Create listener (port 443)
aws globalaccelerator create-listener \
  --accelerator-arn arn:... \
  --port-ranges "FromPort=443,ToPort=443" \
  --protocol TCP

# 3. Create endpoint group (US)
aws globalaccelerator create-endpoint-group \
  --listener-arn arn:... \
  --endpoint-group-region us-east-1 \
  --endpoint-configurations "EndpointId=arn:aws:elasticloadbalancing:us-east-1:...:loadbalancer/net/my-nlb/..." \
  --traffic-dial-percentage 100 \
  --health-check-protocol TCP \
  --health-check-port 443

# 4. Create endpoint group (EU) for failover
aws globalaccelerator create-endpoint-group \
  --listener-arn arn:... \
  --endpoint-group-region eu-west-1 \
  --endpoint-configurations "EndpointId=arn:aws:elasticloadbalancing:eu-west-1:...:loadbalancer/net/my-nlb/..." \
  --traffic-dial-percentage 100

# Result:
# API clients connect to 1.2.3.4
# Global Accelerator routes to best region
# < 30ms routing decision
# Automatic failover if region down
```

### Example 3: Hybrid - CloudFront + Global Accelerator

```
Use case: E-commerce site
- Static content (images, CSS): CloudFront
- Dynamic API (cart, checkout): Global Accelerator

Setup:
1. Static content
   └─ S3 → CloudFront (cache 1 day)
   └─ d123xyz.cloudfront.net

2. Dynamic API
   └─ ALB/NLB in multiple regions → Global Accelerator
   └─ api.1.2.3.4 (global IP)

3. DNS
   └─ www.example.com → CloudFront
   └─ api.example.com → Global Accelerator

Result:
- Static: Fast (cached), cheap
- Dynamic: Low latency (optimal routing), reliable
- Combined: Best of both
```

---

## COST OPTIMIZATION

### CloudFront Pricing

```
Data transfer: $0.085/GB (varies by region)
Requests: $0.0075 per 10k requests (GET), $0.0100 (PUT/DELETE)
Invalidation: First 3000/month free, then $0.005/path
Lambda@Edge: $0.60 per million invocations

Example: Website with 1TB/month traffic
- Data: 1000GB × $0.085 = $85/month
- Requests: 1M requests × $0.0075/10k = $0.75/month
- Total: ~$86/month

WITHOUT CloudFront (origin only):
- Data: 1000GB × $0.09 = $90/month (S3 + egress)
- Plus slower (users far from origin)

CloudFront saves: $4/month + performance improvement
```

### Global Accelerator Pricing

```
Accelerator: $0.025/hour = $18/month
Data: $0.006/GB (cheaper than CloudFront!)

Example: API with 100GB/month
- Accelerator: $18/month
- Data: 100GB × $0.006 = $0.60/month
- Total: ~$19/month

Use when:
✅ API can't be cached
✅ Need low latency
✅ Multi-region deployment
✅ Cost < $500/month
```

### Cost Comparison

| Scenario | CloudFront | Global Accelerator |
|----------|-----------|-------------------|
| **1TB website/month** | $85 | N/A (not suitable) |
| **100GB API/month** | $8.50 (if cached) | $19 (guaranteed) |
| **1TB API/month** | $85 (if cached) | $186 (expensive) |

**Recommendation**:
- Cacheable content: CloudFront
- Non-cacheable low-volume: Global Accelerator
- Hybrid: Both (cache what you can, accelerate the rest)

---

## EDGE CACHING THEORY (SAP Depth)

### Cache Hit Ratio Optimization

```
Cache hit ratio = Requests served from cache / Total requests
Target: >90% for static content, >50% for dynamic

Factors affecting cache hit ratio:

1. TTL (Time To Live)
   ├─ Longer TTL = Higher hit ratio, staler content
   ├─ Shorter TTL = Lower hit ratio, fresher content
   ├─ Static assets (JS, CSS, images): TTL = 1 year (immutable)
   ├─ API responses: TTL = 5-60 seconds
   ├─ HTML pages: TTL = 60-300 seconds
   └─ Personalized: TTL = 0 (don't cache)

2. Cache key design
   ├─ Default: URL path only
   ├─ With query strings: Each unique query = separate cache entry
   ├─ With headers: Each Accept-Language = separate entry
   ├─ With cookies: Each session = separate entry (bad for caching!)
   ├─ Best practice: Minimize cache key components
   └─ Exam trap: Forwarding all cookies → 0% cache hit ratio

3. Cache invalidation
   ├─ Invalidate specific paths: /* or /images/*
   ├─ Cost: First 1,000 free/month, then $0.005 each
   ├─ Time: 1-2 minutes to propagate globally
   ├─ Better: Use versioned URLs (/v2/style.css) → no invalidation needed
   └─ Exam: Versioned filenames > invalidation

4. Origin Shield (additional cache layer)
   ├─ Central cache between edge and origin
   ├─ Reduces origin load (one request per object, not per edge)
   ├─ Cost: $0.0090 per 10,000 requests
   └─ Use for: High-traffic sites with many edge locations
```

### Geographic Routing with CloudFront & Global Accelerator

```
CloudFront geographic features:
├─ Geo-restriction: Block countries (whitelist or blacklist)
├─ CloudFront Functions: Route based on viewer country header
├─ Lambda@Edge: Complex logic (A/B testing, auth, redirects)
├─ Custom error pages: Per-status code

Global Accelerator geographic features:
├─ Endpoint groups: One per region
├─ Traffic dials: 0-100% per region (gradual migration)
├─ Health-based routing: Skip unhealthy endpoints
├─ Client affinity: Same client → same endpoint (stateful apps)

Combined pattern for global app:
├─ CloudFront: Static assets + cacheable API responses
├─ Global Accelerator: Real-time API (WebSocket, gaming, IoT)
├─ Route53 latency: Database and service discovery
└─ Result: Each layer optimized for its traffic type

Exam scenario: "Global app needs low latency for static + dynamic"
├─ Static: CloudFront (edge caching)
├─ Dynamic HTTP API: CloudFront with short TTL + Origin Shield
├─ Real-time TCP/UDP: Global Accelerator
└─ NOT: Global Accelerator for everything (expensive for cacheable)
```

---

## BEST PRACTICES

### CloudFront

```
1. ✅ Set appropriate TTL (static: long, dynamic: short)
2. ✅ Enable compression (60-80% reduction)
3. ✅ Use custom domain with SSL (trust, branding)
4. ✅ Enable logging (debug cache issues)
5. ✅ Use versioned filenames for updates (image-v1.jpg)
6. ✅ Origin should set Cache-Control headers
7. ✅ Monitor cache hit ratio (should be > 80%)
8. ✅ Use Cloudwatch metrics
9. ✅ Test invalidation carefully
10. ✅ Security: Require HTTPS, WAF for DDoS
```

### Global Accelerator

```
1. ✅ Multiple regions for failover
2. ✅ Health checks enabled (TCP/UDP)
3. ✅ Traffic dials for canary deployment
4. ✅ CloudWatch metrics monitored
5. ✅ DNS alias points to accelerator IP
6. ✅ Test failover regularly
7. ✅ Use NLB (better performance than ALB)
8. ✅ Connection multiplexing enabled
9. ✅ Firewall rules updated for anycast IP
10. ✅ Cost justified by latency requirements
```

---

## Decision Tree

```
Which service do I need?

Is content mostly static?
├─ YES → CloudFront
│        (images, CSS, JS, videos)
└─ NO
   └─ Is it real-time/latency-critical?
      ├─ YES → Global Accelerator
      │        (gaming, trading, APIs)
      └─ NO
         └─ Standard route (Route 53)
```

---

## Monitoring & Alerts

### CloudFront Metrics

```bash
# Cache hit ratio (should be > 80%)
aws cloudwatch get-metric-statistics \
  --namespace AWS/CloudFront \
  --metric-name CacheHitRate \
  --statistics Average \
  --period 3600

# 4xx/5xx errors
aws cloudwatch get-metric-statistics \
  --namespace AWS/CloudFront \
  --metric-name 4xxErrorRate
```

### Global Accelerator Metrics

```bash
# New flow count (traffic indicator)
aws cloudwatch get-metric-statistics \
  --namespace AWS/GlobalAccelerator \
  --metric-name NewFlowCount \
  --statistics Sum

# Endpoint health (up/down)
aws cloudwatch get-metric-statistics \
  --namespace AWS/GlobalAccelerator \
  --metric-name ProcessedBytesIn
```

