# AWS Monitoring & Audit — CloudWatch, CloudTrail, and Config Complete Guide

> **Notion tip:** Type /table of contents at the top of this page to get a clickable outline of all sections.

---

## FUNDAMENTAL CONCEPTS — MONITORING, AUDIT & OBSERVABILITY

### The Problem: You Can't Fix What You Can't See

```
On-premises:
├─ Walk to server room, check blinking lights
├─ SSH into server, run top/htop
├─ Check application log files manually
├─ Notice problems when users complain
└─ Reactive: "Something is broken, let me investigate"

Cloud at scale:
├─ 50 EC2 instances across 3 AZs
├─ 20 Lambda functions processing events
├─ 5 databases (RDS, DynamoDB, ElastiCache)
├─ Millions of API calls per day
├─ You CANNOT manually check each one
└─ Need: Automated monitoring, centralized logging, proactive alerting

The shift: From "check when broken" to "know before it breaks"
```

### What Monitoring, Logging, and Auditing Mean

```
These three are DIFFERENT things (exam tests the distinction):

MONITORING = "What is happening RIGHT NOW?"
├─ CPU is at 85% on instance i-abc123
├─ Request latency is 250ms (p99)
├─ Error rate jumped from 0.1% to 2.3%
├─ 5 unhealthy instances in Auto Scaling Group
├─ Tool: CloudWatch Metrics
├─ Purpose: Detect problems, trigger alerts, auto-scale
└─ Analogy: Dashboard in your car (speed, fuel, temperature)

LOGGING = "What HAPPENED in detail?"
├─ [2026-12-26 10:15:03] ERROR: Connection to RDS timed out after 30s
├─ [2026-12-26 10:15:04] WARN: Retry attempt 2 of 3
├─ [2026-12-26 10:15:07] INFO: Connection restored, query executed in 150ms
├─ Tool: CloudWatch Logs, S3 access logs, VPC Flow Logs
├─ Purpose: Debug problems, understand behavior, forensics
└─ Analogy: Black box in an airplane (records everything for investigation)

AUDITING = "WHO did WHAT and WHEN?"
├─ User alice called DeleteBucket on my-bucket at 2026-12-26T10:15:00Z
├─ From IP 203.0.113.1, using access key AKIA...
├─ Request succeeded (bucket deleted)
├─ Tool: CloudTrail
├─ Purpose: Security investigation, compliance, accountability
└─ Analogy: Security camera footage (who entered the building)

CONFIGURATION TRACKING = "Is our infrastructure set up correctly?"
├─ Security group sg-abc123 changed: port 22 opened to 0.0.0.0/0
├─ S3 bucket my-data encryption was disabled
├─ RDS instance is not Multi-AZ (violates our policy)
├─ Tool: AWS Config
├─ Purpose: Compliance checking, drift detection, change history
└─ Analogy: Building inspector (is everything up to code?)
```

### The Three Core AWS Services (Know These Cold)

```
CloudWatch = MONITORING + LOGGING + ALERTING
├─ Metrics: Numeric time-series data
│  ├─ Built-in: CPU, NetworkIn/Out, DiskIO (from AWS services)
│  ├─ Custom: Your own metrics (active users, queue depth, etc.)
│  ├─ Resolution: 1-minute (standard) or 1-second (detailed)
│  └─ Retention: 15 months (auto-aggregated over time)
├─ Logs: Text log data from applications and services
│  ├─ Log Groups: Container for related logs (one per app/service)
│  ├─ Log Streams: Individual source within a group (one per instance)
│  ├─ Logs Insights: SQL-like query language for searching logs
│  └─ Retention: Configurable (1 day to forever), default = forever
├─ Alarms: Trigger actions based on metric thresholds
│  ├─ States: OK → ALARM → INSUFFICIENT_DATA
│  ├─ Actions: SNS notification, Auto Scaling, EC2 action
│  ├─ Types: Static threshold, anomaly detection, composite
│  └─ Evaluation: 1-minute minimum, configurable periods
├─ Dashboards: Visual overview of key metrics
└─ Cost: Varies (free tier generous, then per metric/log/alarm)

CloudTrail = AUDIT TRAIL (every API call)
├─ Records: Every AWS API call in your account
│  ├─ Management events: CreateBucket, RunInstances, DeleteUser (free)
│  ├─ Data events: GetObject, PutItem, Invoke (paid)
│  └─ Insight events: Unusual API activity (paid)
├─ Delivers to: S3 bucket (required), CloudWatch Logs (optional)
├─ Scope: Per-region or organization-wide trail
├─ Retention: 90 days in console (free), unlimited in S3
├─ Security: Log file integrity validation (tamper detection)
├─ Every entry includes: Who, what, when, where, source IP, success/fail
└─ MUST be enabled for ANY compliance requirement (SOC2, PCI, HIPAA)

Config = CONFIGURATION COMPLIANCE
├─ Tracks: Every resource's configuration over time
│  ├─ What changed, when, who changed it (via CloudTrail correlation)
│  ├─ Configuration snapshot: Point-in-time state of all resources
│  └─ Timeline: See any resource's configuration at any past moment
├─ Rules: Evaluate if resources are configured correctly
│  ├─ Managed rules: 300+ pre-built (s3-encryption, rds-multi-az, etc.)
│  ├─ Custom rules: Your own Lambda-based checks
│  ├─ Conformance packs: Groups of rules for a compliance framework
│  └─ Result: COMPLIANT or NON_COMPLIANT per resource
├─ Remediation: Auto-fix non-compliant resources (via SSM Automation)
└─ Cost: $0.003 per configuration item recorded + $0.001 per rule evaluation

How they work together:
├─ CloudWatch detects: "CPU spike on instance i-abc123"
├─ CloudTrail reveals: "User bob called RunInstances 5 minutes ago"
├─ Config shows: "Instance i-abc123 is t3.micro (should be t3.large per policy)"
└─ Combined insight: Bob launched an undersized instance → causing CPU spike
```

---

## CLOUDWATCH (MONITORING & OBSERVABILITY)

### What is CloudWatch?

**CloudWatch** = Central monitoring and logging service

```
Collects from:
├─ AWS services (EC2, RDS, Lambda, S3, etc.)
├─ Applications (custom metrics)
├─ On-premises (CloudWatch agent)
└─ APIs (PutMetricData)

Provides:
├─ Metrics (time-series data)
├─ Logs (text from applications)
├─ Events (schedule/trigger based)
├─ Alarms (threshold-based notifications)
└─ Dashboards (visualizations)
```

### Metrics & Dimensions

```
Metric:
├─ Named value measured over time
├─ Example: CPUUtilization = 75.5%
├─ Data point with timestamp
└─ Resolution: 1-minute (standard) or 60-second (high-resolution)

Dimensions:
├─ Name-value pairs that identify metric
├─ Example: InstanceId=i-1234567
├─ Multiple dimensions per metric
└─ Used for filtering/grouping

Namespace:
├─ Container for metrics
├─ Example: AWS/EC2, AWS/RDS, AWS/Lambda
├─ Custom namespace: MyApplication
└─ Organizes metrics by service
```

**Example metric**:
```
Namespace: AWS/EC2
Metric: CPUUtilization
Dimensions:
  ├─ InstanceId: i-1234567
  ├─ AutoScalingGroupName: my-asg
Data:
  ├─ 2024-11-02 10:00: 75.5%
  ├─ 2024-11-02 10:01: 78.2%
  └─ 2024-11-02 10:02: 72.1%
```

### Creating Custom Metrics

```python
import boto3
from datetime import datetime

cloudwatch = boto3.client('cloudwatch')

# Put custom metric
cloudwatch.put_metric_data(
    Namespace='MyApplication',
    MetricData=[
        {
            'MetricName': 'RequestLatency',
            'Value': 125.5,
            'Unit': 'Milliseconds',
            'Timestamp': datetime.utcnow(),
            'Dimensions': [
                {'Name': 'Environment', 'Value': 'production'},
                {'Name': 'Service', 'Value': 'api-gateway'}
            ]
        },
        {
            'MetricName': 'ErrorCount',
            'Value': 3,
            'Unit': 'Count',
            'Timestamp': datetime.utcnow()
        }
    ]
)

# Get metric statistics
response = cloudwatch.get_metric_statistics(
    Namespace='MyApplication',
    MetricName='RequestLatency',
    Dimensions=[
        {'Name': 'Environment', 'Value': 'production'}
    ],
    StartTime=datetime(2024, 11, 1, 0, 0, 0),
    EndTime=datetime(2024, 11, 2, 0, 0, 0),
    Period=300,  # 5 minutes
    Statistics=['Average', 'Maximum', 'Minimum', 'Sum', 'SampleCount']
)

for datapoint in response['Datapoints']:
    print(f"{datapoint['Timestamp']}: Avg={datapoint['Average']:.2f}ms")
```

### CloudWatch Logs

```
Log Group:
├─ Container for logs
├─ Example: /aws/lambda/my-function
├─ Retention policy (7 days - 10 years)
└─ Encryption

Log Stream:
├─ Sequence of events within group
├─ Example: 2024/11/02/[$LATEST]abcdef123
└─ Source: EC2 instance, Lambda invocation

Log Event:
├─ Single log message
├─ Example: ERROR: Database connection failed
├─ Timestamp + message
└─ Bytes used (charged)
```

**Publishing logs**:
```python
import boto3
import json

logs = boto3.client('logs')

# Create log group
logs.create_log_group(logGroupName='/myapp/api')

# Create log stream
logs.create_log_stream(
    logGroupName='/myapp/api',
    logStreamName='2024-11-02'
)

# Put log events
logs.put_log_events(
    logGroupName='/myapp/api',
    logStreamName='2024-11-02',
    logEvents=[
        {
            'timestamp': int(datetime.now().timestamp() * 1000),
            'message': json.dumps({
                'level': 'INFO',
                'event': 'user_login',
                'user_id': 'user123',
                'ip': '192.168.1.1'
            })
        }
    ]
)
```

**Querying logs (CloudWatch Insights)**:
```
# Find errors
fields @timestamp, @message
| filter @message like /ERROR/
| stats count() by @message

# Latency distribution
fields @duration
| stats avg(@duration), max(@duration), pct(@duration, 95)

# Top 10 slowest requests
fields @timestamp, @duration, @requestId
| stats avg(@duration) as avg_duration by @requestId
| sort avg_duration desc
| limit 10

# Request rate per minute
fields @timestamp
| stats count() by bin(5m)

# Error rate by service
fields @timestamp, service, level
| filter level = "ERROR"
| stats count() as error_count by service
```

### CloudWatch Alarms

```
Alarm states:
├─ OK: Metric below threshold
├─ ALARM: Metric exceeded threshold
└─ INSUFFICIENT_DATA: Not enough data points

Alarm actions:
├─ SNS notification (email, SMS, webhook)
├─ Auto Scaling (scale up/down)
├─ EC2 action (reboot, terminate)
└─ Lambda function (custom action)

Alarm types:
├─ Metric alarm (threshold-based)
├─ Composite alarm (multiple conditions)
└─ Anomaly alarm (ML-based detection)
```

**Creating alarm**:
```bash
# High CPU alarm
aws cloudwatch put-metric-alarm \
  --alarm-name high-cpu-production \
  --alarm-description "Alert when CPU > 80%" \
  --metric-name CPUUtilization \
  --namespace AWS/EC2 \
  --statistic Average \
  --period 300 \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 2 \
  --alarm-actions arn:aws:sns:us-east-1:ACCOUNT:alerts

# Anomaly alarm (ML-based)
aws cloudwatch put-metric-alarm \
  --alarm-name api-latency-anomaly \
  --alarm-description "Detect unusual API latency" \
  --metric-name Latency \
  --namespace MyApplication \
  --statistic Average \
  --period 300 \
  --threshold-metric-id e1 \
  --metrics '[{
    "id": "e1",
    "expression": "ANOMALY_DETECTION_BAND(m1, 2)",
    "label": "Latency with anomaly detection"
  }, {
    "id": "m1",
    "metric": {
      "namespace": "MyApplication",
      "metric_name": "Latency"
    }
  }]'
```

### CloudWatch Dashboards

```
Dashboard:
├─ Custom visualizations
├─ Multiple widgets (graphs, numbers, logs)
├─ Real-time or historical data
└─ Share with team

Example dashboard for production:
├─ Top-left: CPU/Memory graphs
├─ Top-right: Request count, error rate
├─ Bottom-left: Database connections
├─ Bottom-right: Recent alarms, logs
```

**Creating dashboard**:
```python
import boto3
import json

cloudwatch = boto3.client('cloudwatch')

dashboard_body = {
    'widgets': [
        {
            'type': 'metric',
            'properties': {
                'metrics': [
                    ['AWS/EC2', 'CPUUtilization', {'stat': 'Average'}],
                    ['AWS/EC2', 'NetworkIn', {'stat': 'Sum'}]
                ],
                'period': 300,
                'stat': 'Average',
                'region': 'us-east-1',
                'title': 'EC2 Performance'
            }
        },
        {
            'type': 'log',
            'properties': {
                'query': 'fields @timestamp, @message | filter @message like /ERROR/',
                'region': 'us-east-1',
                'title': 'Recent Errors'
            }
        }
    ]
}

cloudwatch.put_dashboard(
    DashboardName='production-overview',
    DashboardBody=json.dumps(dashboard_body)
)
```

### CloudWatch Pricing

```
Metrics:
- $0.10 per metric per month (first 10,000)
- $0.01 per 1,000 API requests

Logs (ingestion):
- $0.50 per GB ingested

Logs (storage):
- $0.03 per GB stored

Alarms:
- $0.10 per standard alarm per month
- $0.30 per composite alarm per month

Example: Application with 100 metrics, 5 GB logs/month
- Metrics: 100 × $0.10 = $10/month
- Log ingestion: 5GB × $0.50 = $2.50/month
- Log storage: 5GB × 30 days × $0.03 = $4.50/month (estimate)
- Alarms: 5 × $0.10 = $0.50/month
- Total: ~$18/month
```

---

## CLOUDTRAIL (API AUDITING)

### What is CloudTrail?

**CloudTrail** = Complete audit trail of AWS API calls

```
Records:
├─ Who (user/role/principal)
├─ What (API action)
├─ When (timestamp)
├─ Where (source IP)
├─ Which resources
└─ Success/failure

Stored in:
├─ CloudTrail logs (S3 bucket)
├─ CloudWatch Logs
├─ EventBridge
└─ Searchable dashboard
```

### Event Types

```
Management events (Control plane):
├─ CreateInstance, TerminateInstance
├─ CreateDBInstance, DeleteBucket
├─ ModifySecurityGroup, CreateUser
└─ High-level AWS API calls

Data events (Actual data operations):
├─ S3 GetObject, PutObject (per object)
├─ DynamoDB GetItem, PutItem (per item)
└─ Lambda Invoke (per invocation)
├─ More expensive (~$0.10 per 100k events)
└─ Optional (disabled by default)

Insight events (Unusual activity):
├─ API error rate spike
├─ Unusual API activity (>30min baseline)
├─ Resource provisioning spike
└─ Optional (paid feature)
```

### Creating Trail

```bash
# Create S3 bucket for logs
aws s3 mb s3://cloudtrail-logs-123456789

# Create trail
aws cloudtrail create-trail \
  --name my-trail \
  --s3-bucket-name cloudtrail-logs-123456789 \
  --is-multi-region-trail \
  --include-global-events \
  --enable-log-file-validation

# Start logging
aws cloudtrail start-logging --trail-name my-trail

# Enable data events (optional, costs more)
aws cloudtrail put-event-selectors \
  --trail-name my-trail \
  --event-selectors '[{
    "ReadWriteType": "All",
    "IncludeManagementEvents": true,
    "DataResources": [{
      "Type": "AWS::S3::Object",
      "Values": ["arn:aws:s3:::*/"]
    }]
  }]'

# Send logs to CloudWatch
aws cloudtrail put-event-selectors \
  --trail-name my-trail \
  --cloud-watch-logs-group-arn "arn:aws:logs:us-east-1:ACCOUNT:log-group:/aws/cloudtrail:*" \
  --cloud-watch-logs-role-arn "arn:aws:iam::ACCOUNT:role/CloudTrailRole"
```

### Querying CloudTrail Logs

```bash
# Get recent events
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=CreateInstance \
  --max-results 10

# Events by principal
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=Username,AttributeValue=alice@example.com \
  --start-time 2024-11-01

# Events for resource
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=ResourceName,AttributeValue=my-bucket \
  --start-time 2024-11-01

# Parse logs from S3
aws s3 cp s3://cloudtrail-logs-123456789/AWSLogs/ACCOUNT/CloudTrail/us-east-1/2024/11/02/ . --recursive
```

### CloudTrail Log Analysis

```python
import boto3
import json
from datetime import datetime, timedelta

cloudtrail = boto3.client('cloudtrail')

# Find who deleted objects
events = cloudtrail.lookup_events(
    LookupAttributes=[
        {'AttributeKey': 'EventName', 'AttributeValue': 'DeleteObject'}
    ],
    StartTime=datetime.now() - timedelta(days=7)
)

for event in events['Events']:
    event_data = json.loads(event['CloudTrailEvent'])
    print(f"User: {event['Username']}")
    print(f"Time: {event['EventTime']}")
    print(f"Resource: {event_data['requestParameters']['bucketName']}/{event_data['requestParameters']['key']}")
    print(f"Source IP: {event_data['sourceIPAddress']}")
    print()

# Find failed login attempts
failed_logins = cloudtrail.lookup_events(
    LookupAttributes=[
        {'AttributeKey': 'EventName', 'AttributeValue': 'ConsoleLogin'}
    ]
)

for event in failed_logins['Events']:
    event_data = json.loads(event['CloudTrailEvent'])
    if event_data['errorCode'] == 'UnauthorizedOperation':
        print(f"Failed login: {event['Username']} from {event_data['sourceIPAddress']}")
```

### EventBridge Integration (Real-time Alerts)

```
CloudTrail → EventBridge → SNS/Lambda/etc.

Example: Alert on sensitive actions
├─ DeleteSecurityGroup
├─ ModifyRolePolicy
├─ RevokeSecurityGroupIngress
└─ Send to Slack immediately
```

**Setup**:
```bash
# Create EventBridge rule
aws events put-rule \
  --name cloudtrail-sensitive-actions \
  --event-pattern '{
    "source": ["aws.ec2"],
    "detail-type": ["AWS API Call via CloudTrail"],
    "detail": {
      "eventName": ["DeleteSecurityGroup", "RevokeSecurityGroupIngress"]
    }
  }' \
  --state ENABLED

# Add SNS target
aws events put-targets \
  --rule cloudtrail-sensitive-actions \
  --targets "Id"="1","Arn"="arn:aws:sns:us-east-1:ACCOUNT:security-alerts"
```

### CloudTrail Pricing

```
Management events:
- Included in free tier (first trail, first 10k events/month)
- $2.00 per 100,000 events after

Data events:
- $0.10 per 100,000 events

S3 storage:
- Standard S3 pricing (~$0.023/GB)

CloudWatch Logs:
- $0.50/GB ingested

Example: 10M management events, 100M data events/month
- Management: (10M - 100k) × $2/100k = ~$198
- Data: 100M × $0.10/100k = ~$100
- Storage: varies
- Total: ~$300-500/month
```

---

## CONFIG (CONFIGURATION MANAGEMENT)

### What is AWS Config?

**Config** = Continuous monitoring of AWS resource configuration

```
Tracks:
├─ Resource configuration (security groups, IAM, S3, etc.)
├─ Configuration changes (who changed what)
├─ Compliance status (rules evaluation)
├─ Relationships (which resources connect)
└─ Configuration history (compliance timeline)

Compliance:
├─ Built-in rules (100+ rules)
├─ Custom rules (Lambda-based)
├─ Automatic remediation
└─ Multi-account aggregation
```

### Recorders & Channels

```
Recorder:
├─ Captures configuration changes
├─ Records to S3 (configuration history)
├─ Scope: all resources or specific types
└─ Running vs stopped

Delivery Channel:
├─ Where to send notifications
├─ SNS topic (email/Slack alerts)
├─ S3 bucket (configuration snapshots)
└─ CloudWatch Logs
```

**Setup**:
```bash
# Create S3 bucket
aws s3 mb s3://aws-config-bucket-123456789

# Set up recorder
aws configservice put-config-recorder \
  --config-recorder-name default \
  --recording-group '{
    "allSupported": true,
    "includeGlobalResources": true
  }' \
  --role-arn arn:aws:iam::ACCOUNT:role/ConfigRole

# Start recorder
aws configservice start-config-recorder --config-recorder-names default

# Set up delivery channel
aws configservice put-delivery-channel \
  --delivery-channel-name default \
  --s3-bucket-name aws-config-bucket-123456789 \
  --sns-topic-arn arn:aws:sns:us-east-1:ACCOUNT:config-alerts \
  --config-delivery-frequency Six_Hours
```

### Config Rules (Compliance)

```
Built-in rules:
├─ ec2-instance-imdsv2-check (force IMDSv2)
├─ root-account-mfa-enabled (MFA on root)
├─ s3-bucket-public-read-prohibited (S3 public access)
├─ s3-server-side-encryption-enabled (S3 encryption)
├─ iam-policy-no-statements-with-admin-access (IAM)
├─ cloudtrail-enabled (audit logging)
└─ 100+ more rules

Custom rules:
├─ Lambda-based compliance checks
├─ Custom business logic
├─ Triggered by Config changes
└─ Automatic remediation
```

**Creating rule**:
```bash
# Enable built-in rule
aws configservice put-config-rule \
  --config-rule '{
    "ConfigRuleName": "required-tags",
    "Description": "All resources must have Environment tag",
    "Source": {
      "Owner": "AWS",
      "SourceIdentifier": "REQUIRED_TAGS"
    },
    "Scope": {
      "ComplianceResourceTypes": ["AWS::EC2::Instance", "AWS::RDS::DBInstance"]
    },
    "InputParameters": "{\"tag1Key\": \"Environment\"}"
  }'

# Evaluate compliance
aws configservice describe-compliance-by-config-rule \
  --config-rule-names required-tags

# Get non-compliant resources
aws configservice get-compliance-details-by-config-rule \
  --config-rule-name required-tags \
  --compliance-types NON_COMPLIANT
```

### Remediation Actions

```
Automatic remediation:
├─ When resource becomes non-compliant
├─ Lambda function triggered
├─ Auto-fix or notify
└─ Reduce manual work

Example: S3 bucket becomes public
1. Config detects violation
2. Triggers Lambda remediation
3. Lambda removes public access policy
4. Bucket marked as compliant
```

**Setup**:
```bash
# Create remediation config
aws configservice put-remediation-configurations \
  --remediation-configurations '[{
    "ConfigRuleName": "s3-public-read-prohibited",
    "TargetType": "SSM_DOCUMENT",
    "TargetIdentifier": "AWS-PublicS3BucketAccessBlocker",
    "TargetVersion": "1",
    "Parameters": {
      "AutomationAssumeRole": {
        "StaticValue": {
          "Values": ["arn:aws:iam::ACCOUNT:role/RemediationRole"]
        }
      }
    },
    "Automatic": true,
    "MaximumAutomaticAttempts": 5,
    "RetryAttemptSeconds": 300
  }]'
```

### Aggregator (Multi-Account)

```
View compliance across accounts:
├─ Central account (aggregator)
├─ Member accounts (sources)
├─ Single dashboard for all accounts
└─ Consolidated reports
```

**Setup**:
```bash
# In central account, create aggregator
aws configservice put-configuration-aggregator \
  --configuration-aggregator-name central-aggregator \
  --account-aggregation-sources '{
    "AllAwsRegions": true,
    "AccountIds": ["111111111111", "222222222222", "333333333333"]
  }'

# In member accounts, authorize
aws configservice put-authorization \
  --authorized-account-id 999999999999 \
  --authorized-aws-region us-east-1
```

### Config Pricing

```
Rules evaluated:
- First 1 rule: Free
- $2.00 per rule per month after
- Example: 10 rules = $18/month

Configuration recording:
- $0.003 per configuration item
- Average: 100 items tracked
- 100 items × 10 changes/month = 1,000 changes
- 1,000 × $0.003 = $3/month

Remediation:
- Free (uses service pricing)

Example: 10 rules + 1000 config items/month
- Rules: $18/month
- Config items: $3/month
- Total: ~$21/month
```

---

## INTEGRATION & CORRELATION

### Three-Pillar Defense

```
CloudTrail (WHO did WHAT):
┌─────────────────────────────────┐
│ User: alice@example.com         │
│ Action: DeleteSecurityGroup     │
│ Time: 2024-11-02 10:15:00       │
│ IP: 192.168.1.1                 │
└─────────────────────────────────┘

CloudWatch (ALERTS & MONITORING):
┌─────────────────────────────────┐
│ Metric: IngressRuleCount = 0    │
│ Status: ALARM (sudden drop)     │
│ Affected: 50 instances          │
│ Duration: 15 seconds            │
└─────────────────────────────────┘

Config (WAS IT COMPLIANT?):
┌─────────────────────────────────┐
│ Resource: sg-12345              │
│ Status: NON_COMPLIANT           │
│ Rule: required-ingress-rules    │
│ Changed by: DeleteSecurityGroup │
└─────────────────────────────────┘
```

### Correlation Example: Security Incident

```
Step 1: CloudWatch Alert
- NetworkIn spike on suspicious instance
- Alarms: Possible DDoS or exfiltration

Step 2: CloudTrail Investigation
- Check who launched the instance
- Check security group modifications
- Find source of spike (commands)

Step 3: Config Assessment
- Was instance properly configured?
- Did it violate compliance rules?
- When did compliance break?

Step 4: Action
- Terminate instance
- Review IAM permissions
- Implement auto-remediation rule
```

---

## PRACTICAL EXAMPLES

### Example 1: Compliance Monitoring (Healthcare)

```
Requirements:
├─ All databases encrypted (KMS)
├─ All S3 buckets private
├─ CloudTrail enabled in all regions
├─ MFA required for root account
└─ Automatic remediation on violation

Config Rules:
```bash
# Database encryption
aws configservice put-config-rule \
  --config-rule '{
    "ConfigRuleName": "rds-encryption-enabled",
    "Source": {"Owner": "AWS", "SourceIdentifier": "RDS_STORAGE_ENCRYPTED"},
    "Scope": {"ComplianceResourceTypes": ["AWS::RDS::DBInstance"]}
  }'

# S3 public access
aws configservice put-config-rule \
  --config-rule '{
    "ConfigRuleName": "s3-public-read-prohibited",
    "Source": {"Owner": "AWS", "SourceIdentifier": "S3_BUCKET_PUBLIC_READ_PROHIBITED"},
    "Scope": {"ComplianceResourceTypes": ["AWS::S3::Bucket"]}
  }'

# CloudTrail
aws configservice put-config-rule \
  --config-rule '{
    "ConfigRuleName": "cloudtrail-enabled",
    "Source": {"Owner": "AWS", "SourceIdentifier": "CLOUD_TRAIL_ENABLED"}
  }'

# Root MFA
aws configservice put-config-rule \
  --config-rule '{
    "ConfigRuleName": "root-account-mfa-enabled",
    "Source": {"Owner": "AWS", "SourceIdentifier": "ROOT_ACCOUNT_MFA_ENABLED"}
  }'
```

CloudWatch Monitoring:
```python
import boto3

cloudwatch = boto3.client('cloudwatch')

# Create compliance dashboard
cloudwatch.put_dashboard(
    DashboardName='compliance-overview',
    DashboardBody=json.dumps({
        'widgets': [
            {
                'type': 'metric',
                'properties': {
                    'metrics': [
                        ['AWS/Config', 'ComplianceScore', {'stat': 'Average'}],
                        ['AWS/Config', 'NonCompliantResourceCount', {'stat': 'Sum'}]
                    ],
                    'title': 'Compliance Status'
                }
            }
        ]
    })
)

# Alert on compliance violations
cloudwatch.put_metric_alarm(
    AlarmName='config-non-compliant',
    MetricName='NonCompliantResourceCount',
    Namespace='AWS/Config',
    Statistic='Sum',
    Period=3600,
    Threshold=1,
    ComparisonOperator='GreaterThanOrEqualToThreshold',
    AlarmActions=['arn:aws:sns:us-east-1:ACCOUNT:compliance-alerts']
)
```

### Example 2: Security Investigation

```
Scenario: Unauthorized IAM policy change

Step 1: Check CloudTrail
```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=PutUserPolicy \
  --start-time 2024-11-01
```

Step 2: Query details
```python
import json
from datetime import datetime, timedelta

cloudtrail = boto3.client('cloudtrail')

# Get PutUserPolicy events
events = cloudtrail.lookup_events(
    LookupAttributes=[
        {'AttributeKey': 'EventName', 'AttributeValue': 'PutUserPolicy'}
    ],
    StartTime=datetime.now() - timedelta(days=1)
)

for event in events['Events']:
    data = json.loads(event['CloudTrailEvent'])
    print(f"User: {event['Username']}")
    print(f"Target User: {data['requestParameters']['userName']}")
    print(f"Policy: {data['requestParameters']['policyDocument']}")
    print(f"Source IP: {data['sourceIPAddress']}")
    print(f"Time: {event['EventTime']}")
    print("---")
```

Step 3: Check CloudWatch logs for suspicious activity
```
fields @timestamp, @message, userId
| filter userId = "AIDAI1234567890"
| stats count() as event_count by bin(5m)
```

Step 4: Check Config compliance
```bash
# See if user had correct permissions before change
aws configservice get-compliance-details-by-config-rule \
  --config-rule-name iam-policy-no-statements-with-admin-access
```

Step 5: Investigate IAM role that made change
- Check role trust policy
- Check attached policies
- Review recently added permissions
- Check for compromised credentials
```

### Example 3: Troubleshooting Application Performance

```
Symptom: API responses slow (> 1 second)

Step 1: CloudWatch Logs
- Query: fields @duration | stats avg(@duration), max(@duration)
- Find: Average = 500ms, Max = 5000ms

Step 2: Identify pattern
- Query: fields @duration, @requestPath | stats avg(@duration) by @requestPath
- Find: /api/expensive-report takes 4000ms

Step 3: Check Config for infrastructure
- Is database properly configured?
- Is connection pool adequate?
- Are indices present?

Step 4: CloudTrail for recent changes
- Query: Who modified database or security group recently?
- Find: DBA added new security group rule 2 hours ago

Step 5: Correlate
- Performance degraded after security group change
- Network latency increased
- Solution: Adjust security group or add cache layer
```

---

## COST OPTIMIZATION

### CloudWatch Cost Optimization

```
Challenge: Custom metrics are expensive ($0.10/metric/month)

Solutions:
1. ✅ Aggregate metrics (combine into one)
2. ✅ Increase resolution from 1m to 5m (less data)
3. ✅ Delete unused metrics
4. ✅ Use metric filters instead of custom metrics
5. ✅ Compress logs (reduce storage)
6. ✅ Set retention policies (delete old logs)

Example:
Instead of: 100 metrics × $0.10 = $10/month
Use: 10 aggregate metrics × $0.10 = $1/month (90% savings!)
```

### CloudTrail Cost Optimization

```
Challenge: Data events are expensive

Strategies:
1. ✅ Disable data events (only management events)
2. ✅ Filter resources (S3/* only, not individual objects)
3. ✅ Compress logs in S3 (reduce storage)
4. ✅ Archive old logs to Glacier ($0.004/GB)
5. ✅ Share trail across accounts

Example:
Full data events: 100M events × $0.10/100k = $100/month
Management only: 1M events = free (first 10M)
Savings: $100/month!
```

### Config Cost Optimization

```
Challenge: Rules and evaluations cost money

Solutions:
1. ✅ Reduce rule count (consolidate checks)
2. ✅ Use AWS-managed rules (cheaper than custom)
3. ✅ Disable unused rules
4. ✅ Scope rules to relevant resource types
5. ✅ Shared across accounts

Example:
50 rules × $2 = $100/month
Consolidate to 10 rules × $2 = $20/month (80% savings!)
```

---

## OPERATIONAL EXCELLENCE (Well-Architected Pillar Deep Dive)

### Core Principles

```
Operational Excellence:
├─ Run & monitor systems to deliver business value
├─ Continuously improve processes & procedures
├─ Anticipate failures (preventive monitoring)
└─ Learn from incidents (post-mortems)

Six pillars of Well-Architected Framework:
├─ Operational Excellence (OPS) ← This one
├─ Security (SEC)
├─ Reliability (REL)
├─ Performance Efficiency (PERF)
├─ Cost Optimization (COST)
└─ Sustainability (SUS) ← Added 2021, exam-relevant

Operational Excellence specifically focuses on:
├─ Code management & deployment automation
├─ Documentation & runbooks
├─ Observability (logs, metrics, traces)
├─ Incident response & learning
└─ Change management
```

### Operational Excellence Design Principles (AWS Official)

```
These are the actual AWS-defined principles (know for exam):

1. Perform operations as code
   ├─ Infrastructure as Code (CloudFormation, CDK, Terraform)
   ├─ Runbooks as code (SSM Automation documents)
   ├─ Deployments as code (CodePipeline, CodeDeploy)
   └─ AWS: Treat operations the same as application code

2. Make frequent, small, reversible changes
   ├─ Small deployments reduce blast radius
   ├─ Canary/blue-green deployments enable rollback
   ├─ Feature flags: Enable/disable without redeploy
   └─ AWS: CodeDeploy canary, Lambda aliases with traffic shifting

3. Refine operations procedures frequently
   ├─ Update runbooks after every incident
   ├─ Automate manual steps over time
   ├─ Game days: Practice failure scenarios
   └─ AWS: SSM documents versioning, Fault Injection Simulator

4. Anticipate failure
   ├─ Design for failure at every layer
   ├─ Pre-mortem: "What could go wrong?"
   ├─ Chaos engineering: Inject failures to find weaknesses
   └─ AWS: Fault Injection Simulator (FIS), Multi-AZ, Auto Scaling

5. Learn from all operational failures
   ├─ Blameless post-mortems after incidents
   ├─ Track recurring issues
   ├─ Share findings across teams
   └─ AWS: CloudWatch dashboards for incident review

6. Use managed services to reduce operational burden
   ├─ Replace self-managed with AWS managed (RDS vs EC2+MySQL)
   ├─ Serverless: Lambda, Fargate, Aurora Serverless
   ├─ Reduces patching, scaling, monitoring effort
   └─ AWS: Managed services have built-in HA and monitoring

7. Implement observability for actionable insights
   ├─ Not just monitoring — understand WHY
   ├─ Correlate logs, metrics, traces
   ├─ Business-level metrics alongside technical
   └─ AWS: CloudWatch, X-Ray, CloudWatch ServiceLens

Exam scenario: "Team wants to improve operations"
├─ First: Implement observability (understand current state)
├─ Then: Automate repetitive tasks (operations as code)
├─ Then: Practice failure (game days with FIS)
├─ Then: Review and improve (post-mortems → updated runbooks)
└─ NOT: Buy more tools (managed services reduce burden)
```

### Observability vs Monitoring

```
Monitoring:
├─ Tracks known metrics (CPU, memory, disk)
├─ Alerts on thresholds (CPU > 80%)
├─ Reactive (responds to alerts)
├─ Cost: Low-moderate
└─ Useful for: Infrastructure health

Observability:
├─ Understands system behavior (what & why)
├─ Traces through transactions (request flow)
├─ Correlates logs, metrics, traces
├─ Proactive (detects anomalies)
├─ Cost: Moderate-high
└─ Useful for: Application performance

Three pillars of observability:
├─ Logs: Detailed events (what happened)
├─ Metrics: Numerical summaries (how much, how often)
├─ Traces: Request flow (which services involved)
└─ Together: Answer "what, where, when, why, how"

AWS observability stack (know for exam):

CloudWatch (central hub):
├─ Metrics: EC2, RDS, Lambda, ALB — numeric time-series
├─ Logs: Application + system logs (query with Logs Insights)
├─ Alarms: Threshold or anomaly-based alerts → SNS → action
├─ Dashboards: Visual overview of key metrics
├─ Contributor Insights: Top-N patterns in logs
└─ Cost: Free tier generous; paid = $0.30/metric, $0.50/GB logs

X-Ray (distributed tracing):
├─ Traces requests across services (API GW → Lambda → DynamoDB)
├─ Service map: Visual dependency graph
├─ Latency analysis: Which service is slow?
├─ Error analysis: Which service is failing?
├─ Sampling: Configurable to control cost
└─ Cost: $5 per million traces recorded

CloudWatch ServiceLens:
├─ Combines: CloudWatch metrics + X-Ray traces + logs
├─ Single view: See a service's health, latency, errors, dependencies
├─ Correlated: Click from metric spike → trace → log line
└─ This is the "observability" answer for AWS exams

EventBridge:
├─ Event-driven: React to changes (state change, schedule, pattern)
├─ Route events: To Lambda, SQS, Step Functions, SNS
├─ Schema registry: Track event structure
├─ Cross-account: Send events between accounts
└─ Cost: $1 per million events

AWS Fault Injection Simulator (FIS):
├─ Chaos engineering: Inject failures to test resilience
├─ Actions: Stop instances, throttle API, inject latency
├─ Controlled: Set stop conditions (auto-rollback if too much damage)
├─ Exam relevance: "Anticipate failure" principle
└─ Cost: $0.10 per action-minute
```

---

## LOGGING STRATEGY (Advanced Theory)

### Log Levels & Retention

```
Log severity levels (standard):

DEBUG (least critical):
├─ Verbose application state
├─ Function entry/exit
├─ Variable values
├─ Retention: 7-30 days (space-intensive)
└─ Use case: Development, troubleshooting

INFO (normal):
├─ Application events
├─ User actions
├─ Configuration changes
├─ Retention: 30-90 days
└─ Use case: Business auditing

WARN (concerning):
├─ Degraded performance
├─ Unusual patterns
├─ Non-critical errors
├─ Retention: 90-180 days
└─ Use case: Performance trending

ERROR (critical):
├─ Application failures
├─ Unhandled exceptions
├─ Data corruption
├─ Retention: 180 days - 1 year
└─ Use case: Incident investigation

FATAL (most critical):
├─ System crash
├─ Data loss
├─ Security breach
├─ Retention: 1 year - indefinite
└─ Use case: Compliance, legal

Cost optimization:
├─ DEBUG logs: 7-day retention
├─ INFO logs: 30-day retention
├─ ERROR logs: 90-day retention
├─ Saves: 60-70% of log storage costs

Exam trap: "Need to keep all logs"
├─ Reality: 90% of logs never reviewed
├─ Solution: Archive old logs to Glacier
├─ Cost: $0.004/GB/month in Glacier (vs $0.50/GB in CloudWatch)
└─ Savings: 100x for logs >90 days old
```

### Logging Patterns

```
Pattern 1: Centralized Logging
├─ All services → CloudWatch Logs
├─ Searchable from one place
├─ Correlation across services
└─ Cost: $0.50/GB ingested

Setup:
├─ CloudWatch agent on EC2
├─ Application logs to CloudWatch Logs
├─ Lambda: Use console.log (auto-sent)
├─ RDS: Enable enhanced monitoring
└─ All logs in one log group per application

Pattern 2: Log Aggregation (High Volume)
├─ Local buffering (don't send every line)
├─ Batch every 5-60 seconds
├─ Compression before sending
├─ Reduces API calls & cost by 90%

Implementation:
├─ CloudWatch agent batching (built-in)
├─ Fluentd/Logstash: Aggregation layer
├─ Kinesis: Stream high-volume logs
└─ Cost savings: Significant for >1000 logs/sec

Pattern 3: Structured Logging
├─ JSON format (parseable)
├─ Standard fields: timestamp, level, service, request_id
├─ Enables powerful querying

Example:
{
  "timestamp": "2026-12-24T10:30:00Z",
  "level": "ERROR",
  "service": "payment-api",
  "request_id": "abc123",
  "user_id": "user456",
  "message": "Payment failed",
  "error": "insufficient_funds",
  "latency_ms": 1250
}

Query: Get all errors for user456
├─ fields @timestamp, message, latency_ms
├─ filter user_id = "user456" and level = "ERROR"
├─ stats avg(latency_ms) by error
└─ Insight: Understand failure pattern

Pattern 4: Correlation Logging
├─ Track request across services
├─ Use request_id or trace_id
├─ Enables end-to-end troubleshooting

Example flow:
├─ ALB → logs request_id=xyz
├─ App receives: Logs request_id=xyz
├─ App calls RDS: Sends request_id=xyz
├─ RDS logs query: Logs request_id=xyz
├─ User receives error: Can search xyz, see entire flow

Cost:
├─ CloudWatch Logs: $0.50/GB ingested
├─ Retention: $0.03/GB/month
├─ Example: 100GB/month ingested
  ├─ Ingestion: 100 × $0.50 = $50/month
  ├─ 90-day retention: 300GB × $0.03 = $9/month
  ├─ Total: ~$59/month
  └─ Compression reduces by 50-70%
```

---

## METRICS CORRELATION & ANOMALY DETECTION

### Correlation Analysis

```
Problem: Thousands of metrics, don't know what's related

Solution: Correlation analysis
├─ Find metrics that move together
├─ Predict failures before they happen
├─ Automate alert tuning
└─ Requires: Baseline + pattern recognition

Example correlations:

CPU ↑ → Latency ↑ (expected)
├─ Healthy correlation
├─ Application is overloaded
├─ Solution: Scale up

Memory ↑ → Errors ↑ (potential leak)
├─ Warning correlation
├─ Likely memory leak
├─ Solution: Restart or debug

Network ↑ → CPU ↑ (expected)
├─ Healthy correlation
├─ Network processing is expensive
├─ Solution: Network optimization OR scale

Network ↑ → CPU ↓ (suspicious!)
├─ Inverse correlation (unexpected)
├─ Possibly DDoS attack (network traffic, not app traffic)
├─ Solution: Check WAF, rate limiting

Error rate ↑ → Database latency ↑ (expected)
├─ Correlated failure
├─ Database slow → app times out
├─ Solution: Optimize DB queries or scale RDS

Error rate ↑ → Database latency ↓ (suspicious!)
├─ Database fast but errors increasing
├─ Possibly code issue or service dependency
├─ Solution: Check application logs, dependencies

Building correlations:

Manual approach:
├─ Create dashboard with related metrics
├─ Watch for simultaneous changes
├─ Build mental model over time
├─ Cost: Time & expertise

Automated approach:
├─ CloudWatch anomaly detection
├─ Machine learning identifies patterns
├─ Alerts on unusual combinations
├─ Cost: $0.10 per anomaly detector/day

Example: Normal correlation during business hours
├─ 9-5 PM: Request rate ↑, CPU ↑, Latency ↑, Error rate < 0.1%
├─ This is normal (working as expected)

Alert triggers when:
├─ Request rate ↑ but CPU stays low (caching working too well?)
├─ Request rate ↑ but Latency ↓ (unusual optimization)
├─ Error rate > 0.5% (even with normal traffic)
└─ These indicate real problems
```

### Anomaly Detection

```
Anomaly detection types:

1. Threshold-based (simplest)
   ├─ Alert if CPU > 80%
   ├─ Works for: Static baselines
   ├─ Problem: False positives, doesn't adapt
   └─ Cost: Free (standard CloudWatch)

2. Statistics-based
   ├─ Alert if metric > (mean + 2 × stddev)
   ├─ Adapts to daily/weekly patterns
   ├─ Works for: Predictable workloads
   └─ Cost: Free (custom alarms)

3. Machine Learning (Anomaly Detector)
   ├─ CloudWatch learns normal behavior
   ├─ Alerts when unusual (even if still < threshold)
   ├─ Adapts to seasonality, trends
   └─ Cost: $0.10 per detector/day

ML Anomaly detection example:

Normal pattern:
├─ Weekdays: 8am-6pm: 1000 requests/min
├─ Weekdays: 6pm-8am: 100 requests/min
├─ Weekends: 200 requests/min
└─ Learned by CloudWatch over 2 weeks

Anomaly scenarios:
├─ 2am Tuesday: 1000 requests/min (anomaly!)
├─ Normally 100 at this time
├─ Alert: "Unusual traffic spike"
└─ Likely: DDoS, data scraping, or code loop

└─ Even if requests < threshold, still alerted

Setup:
├─ Create metric
├─ Enable anomaly detection
├─ Set anomaly alarm (> upper band OR < lower band)
├─ Tune sensitivity (1-99 band %)
└─ Cost: $0.10/day × number of metrics

Cost optimization:
├─ Use on 3-5 critical metrics only
├─ NOT: Every metric
├─ Cost: 5 metrics × $0.10 = $0.50/day = $15/month
```

### Building Baselines

```
Baseline = Normal behavior against which to measure

Establishing baseline (2-4 weeks):

Week 1-2: Collect data
├─ Record all metrics during normal operations
├─ Include: Peak hours, off-hours, different days
├─ CloudWatch automatically collects
└─ Cost: Included in monitoring

Week 2-4: Calculate statistics
├─ Mean: Average value
├─ Stddev: Variability
├─ Percentiles: p50, p95, p99 (latency)
├─ Patterns: Hourly, daily, weekly

Example for latency:
├─ Collected data: 1000 requests over 2 weeks
├─ p50: 50ms (median)
├─ p95: 200ms (95% faster than this)
├─ p99: 500ms (99% faster than this)
├─ Baseline: p99 = 500ms (normal slow request)

Alert thresholds:
├─ p99 latency > 1000ms (2x baseline): Warn
├─ p99 latency > 2000ms (4x baseline): Critical
└─ Not: Alert if > 1 latency (creates noise)

Exam scenario: "New application, want to alert on latency"
├─ Step 1: Collect 2 weeks of data (baseline)
├─ Step 2: Calculate p50, p95, p99
├─ Step 3: Set alerts on p99 (not average)
├─ Step 4: Tune thresholds (too many false positives? Increase threshold)
└─ NOT: Blindly set alert at "latency > 100ms"
```

---

## ALERT FATIGUE PREVENTION (Exam Topic)

### Why Alert Fatigue Matters

```
Alert fatigue = Too many alerts → team ignores them → real issues missed

Statistics:
├─ Teams receiving >100 alerts/day start ignoring them
├─ 90% of alerts are often non-actionable
├─ Critical alerts buried in noise
└─ Result: Real incidents go unnoticed for hours

Causes:
├─ Thresholds too low (CPU > 50% ← too sensitive)
├─ No severity levels (all alerts look the same)
├─ Duplicate alerts (same issue triggers 10 alarms)
├─ Stale alarms (for components that no longer exist)
└─ No suppression during maintenance
```

### Prevention Strategies

```
Strategy 1: Severity Tiers
├─ P1 (Critical): Pages on-call immediately
│  Examples: Service down, data loss, security breach
├─ P2 (High): Pages within 15 minutes
│  Examples: Error rate >5%, latency >5s
├─ P3 (Medium): Ticket created, addressed in business hours
│  Examples: Disk usage >80%, certificate expiring in 7 days
├─ P4 (Low): Dashboard only, weekly review
│  Examples: Minor performance degradation, cosmetic errors
└─ Rule: Only P1 and P2 should page (wake someone up)

Strategy 2: Composite Alarms (AWS CloudWatch)
├─ Combine multiple alarms into one
├─ AND: Alert only when BOTH CPU high AND latency high
├─ OR: Alert when ANY region is unhealthy
├─ Prevents: 10 separate alerts for one root cause

Example:
├─ Alarm A: CPU > 80%
├─ Alarm B: Latency p99 > 2s
├─ Alarm C: Error rate > 2%
├─ Composite: Alert if (A AND B) OR C
├─ Result: Single alert with meaningful context

Strategy 3: Anomaly Detection (instead of static thresholds)
├─ CloudWatch learns normal patterns
├─ Alerts on deviation, not absolute value
├─ Adapts to daily/weekly patterns
├─ Reduces false positives from predictable spikes
└─ Cost: $0.30/anomaly detector/month

Strategy 4: Maintenance Windows / Alarm Suppression
├─ Suppress alerts during planned deployments
├─ CloudWatch: Alarm actions can be enabled/disabled
├─ EventBridge: Suppress specific event patterns
└─ Prevents: Deployment alerts flooding on-call

Strategy 5: Regular Alarm Hygiene
├─ Review all alarms quarterly
├─ Delete stale alarms (removed services)
├─ Tune thresholds based on actual incident data
├─ Ask: "Did this alarm lead to action in the last 90 days?"
└─ If no: Raise threshold or delete
```

---

## COMPLIANCE AUTOMATION (Config & Detective)

### AWS Config Deep Dive

```
AWS Config = Continuous configuration compliance monitoring

What it tracks:
├─ Every AWS resource configuration change
├─ Configuration history (who changed what, when)
├─ Configuration snapshots (point-in-time state)
├─ Compliance rules (is this resource configured correctly?)

Config Rules (compliance as code):

Managed rules (AWS pre-built, 300+):
├─ s3-bucket-server-side-encryption-enabled
├─ rds-instance-public-access-check
├─ iam-root-access-key-check
├─ vpc-flow-logs-enabled
├─ cloudtrail-enabled
├─ ec2-instance-no-public-ip
└─ Cost: $0.001 per rule evaluation

Custom rules (you write):
├─ Lambda function evaluates configuration
├─ Returns COMPLIANT or NON_COMPLIANT
├─ Example: "EC2 instances must have specific tags"
├─ Example: "Security groups must not allow 0.0.0.0/0 on port 22"
└─ Cost: $0.001 per evaluation + Lambda cost

Config Conformance Packs:
├─ Group of Config Rules for a compliance framework
├─ Pre-built: SOC2, PCI-DSS, HIPAA, CIS Benchmarks
├─ Deploy all rules for a framework in one action
├─ Cross-account: Deploy across Organization
└─ Cost: Same per-rule pricing

Auto-remediation:
├─ Config detects non-compliant resource
├─ SSM Automation document runs to fix
├─ Example: Unencrypted S3 bucket → Auto-enable SSE
├─ Example: Public RDS instance → Auto-disable public access
├─ Approval: Can require manual approval before fix

Multi-account with Organizations:
├─ Aggregator: See compliance across ALL accounts
├─ Organization rules: Deploy rules to all accounts
├─ Delegated admin: Security account manages Config
└─ Dashboard: Single view of organizational compliance
```

### Amazon Detective

```
What it does:
├─ Automatically collects: CloudTrail, VPC Flow Logs, GuardDuty findings
├─ Builds behavior graph (who did what, when, from where)
├─ ML-based analysis: Identifies unusual patterns
├─ Investigation: Drill from finding → root cause

How it differs from GuardDuty:
├─ GuardDuty: "SOMETHING BAD HAPPENED" (detection)
├─ Detective: "HERE'S WHAT HAPPENED AND WHY" (investigation)
├─ GuardDuty finds the alert; Detective helps you investigate it

Investigation flow:
├─ GuardDuty finding: "Unusual API calls from IP 1.2.3.4"
├─ Detective investigation:
│  ├─ What IP is 1.2.3.4? (geolocation, reputation)
│  ├─ What other API calls did it make? (scope)
│  ├─ What resources were affected? (blast radius)
│  ├─ Is this a known IAM user? (attribution)
│  └─ Timeline: When did it start/stop? (duration)
├─ Result: "Compromised access key used from unusual location"
└─ Action: Rotate key, assess damage, block IP

Cost:
├─ Based on data volume ingested
├─ ~$2 per GB of CloudTrail/VPC logs analyzed
├─ 30-day free trial
└─ No agents to install (fully managed)

Exam scenario: "Need to investigate a security incident"
├─ Detection: GuardDuty (finds the threat)
├─ Investigation: Detective (understands the scope)
├─ Response: Lambda + SSM (automated remediation)
├─ Logging: CloudTrail + Security Hub (audit trail)
```

### Config Aggregator (SAP — Multi-Account Compliance)

```
What: Collect Config data from multiple accounts and regions into one view

Problem: 50 accounts × 10 regions = 500 Config instances to check
├─ Without Aggregator: Log into each account/region separately
├─ With Aggregator: Single dashboard shows ALL accounts + regions

Setup:
├─ Create Aggregator in central account (e.g., security account)
├─ Source: Individual accounts or entire Organization
├─ Organization-wide: Enable trusted access → automatic collection
├─ Aggregator dashboard: See all non-compliant resources across org

What you can see:
├─ All non-compliant resources (by rule, account, region)
├─ Configuration timeline for any resource in any account
├─ Conformance pack compliance per account
└─ Advanced queries: SQL-like queries across all accounts

Exam scenario: "Security team needs compliance view across 100 accounts"
├─ Answer: Config Aggregator in security account
├─ NOT: Individual Config dashboards per account
└─ Requires: AWS Organizations + Config enabled in all accounts
```

### SSM Automation & Run Command (SAP — Operational Remediation)

```
Systems Manager Automation:
├─ What: Pre-built or custom runbooks to automate operational tasks
├─ Examples:
│  ├─ Restart EC2 instance
│  ├─ Create AMI backup
│  ├─ Patch OS across fleet
│  ├─ Approve IAM action
│  └─ Remediate Config non-compliance (auto-fix)
├─ Runbook = JSON/YAML document with steps
├─ Can include: Approval step (human in the loop)
├─ Triggers: Manual, EventBridge, Config remediation, maintenance window
└─ Cost: Free (pay for underlying resources)

Pre-built automation documents:
├─ AWS-RestartEC2Instance
├─ AWS-CreateImage (create AMI)
├─ AWS-StopEC2Instance
├─ AWS-EnableCloudTrail
├─ AWS-ConfigureS3BucketEncryption
└─ 100+ AWS-managed documents

Run Command:
├─ Execute commands on EC2 instances WITHOUT SSH
├─ No SSH keys, no open ports (uses SSM Agent)
├─ Scale: Run on thousands of instances simultaneously
├─ Target: By tag, instance ID, or resource group
├─ Logging: Output to S3 or CloudWatch Logs
└─ Exam: "Run commands across fleet without SSH" = Run Command

Patch Manager:
├─ Automated OS and application patching
├─ Patch baselines: Define approved/rejected patches
├─ Maintenance windows: Schedule when patching occurs
├─ Compliance: Report which instances are patched/unpatched
└─ Exam: "Automate patching across all EC2 instances" = Patch Manager

Well-Architected Tool:
├─ What: Evaluate your architecture against Well-Architected Framework
├─ Answer questions per pillar → Get risk assessment + recommendations
├─ Workload reviews: Track improvements over time
├─ Lenses: Custom frameworks (Serverless, SaaS, etc.)
├─ Integrates: Trusted Advisor, Service Catalog
└─ Exam: "Review architecture against best practices" = WA Tool
   (Not just knowing the pillars — the TOOL automates the review)
```

---

## COST MONITORING & OPTIMIZATION

### AWS Cost Monitoring Tools

```
AWS Cost Explorer:
├─ Visualize: Spending over time (daily, monthly)
├─ Filter: By service, account, tag, region
├─ Forecast: Predict future spending (ML-based)
├─ Rightsizing: Recommendations for EC2 instances
├─ Cost: Free (after enabling)

AWS Budgets:
├─ Set spending thresholds
├─ Alert when: Actual or forecasted exceeds budget
├─ Actions: Notify (SNS), apply IAM policy (stop spending)
├─ Types: Cost, usage, reservation, Savings Plans
├─ Cost: First 2 budgets free, then $0.02/day each

Cost Anomaly Detection:
├─ ML-based: Learns normal spending patterns
├─ Alerts on unusual spikes (before you get the bill)
├─ Example: EC2 cost jumped 300% → alert within hours
├─ Monitors: Individual services or linked accounts
├─ Cost: Free

Cost Allocation Tags:
├─ Tag resources with: team, project, environment
├─ View costs broken down by tag
├─ Requires: Activate tags in Billing (not automatic)
├─ Best practice: Tag EVERY resource (enforce via SCP)

Example tagging strategy:
├─ aws:createdBy (auto-tag, tracks who created)
├─ project: alpha, beta, gamma
├─ environment: prod, staging, dev
├─ team: engineering, marketing, data
├─ cost-center: CC-1234
└─ View: "How much does project alpha cost per month?"
```

### Savings Plans & Reserved Instances (SAP Cost Optimization)

```
Three purchase models for cost savings:

Reserved Instances (RI):
├─ Commit to specific instance type in specific region for 1-3 years
├─ Savings: 30-72% vs On-Demand
├─ Types:
│  ├─ Standard RI: Most savings (72%), least flexible (can't change family)
│  ├─ Convertible RI: Less savings (54%), can change family/OS/tenancy
│  └─ Scheduled RI: Reserved for specific time windows (deprecated)
├─ Payment:
│  ├─ All Upfront: Highest savings
│  ├─ Partial Upfront: Middle ground
│  └─ No Upfront: Lowest savings, no cash outlay
├─ Scope: Regional (applies to any AZ in region) or Zonal (specific AZ)
├─ Applies to: EC2, RDS, ElastiCache, Redshift, OpenSearch
└─ Exam: "Steady-state workload running 24/7" → Reserved Instance

Savings Plans:
├─ Commit to $/hour of compute usage for 1-3 years
├─ More flexible than RIs (not tied to specific instance type)
├─ Types:
│  ├─ Compute Savings Plan: Most flexible
│  │  ├─ Applies to: EC2, Fargate, Lambda (ANY compute)
│  │  ├─ ANY instance family, size, OS, region, tenancy
│  │  ├─ Savings: Up to 66%
│  │  └─ Exam default: When flexibility needed
│  ├─ EC2 Instance Savings Plan: EC2-specific
│  │  ├─ Commit to instance family in specific region
│  │  ├─ Flexible on: Size, OS, tenancy
│  │  ├─ Savings: Up to 72%
│  │  └─ Exam: When workload is definitely EC2
│  └─ SageMaker Savings Plan: ML workloads
├─ Payment: Same options as RI (All/Partial/No Upfront)
└─ Exam: "Save money across Lambda + EC2 + Fargate" → Compute Savings Plan

Spot Instances:
├─ Use spare EC2 capacity at 60-90% discount
├─ Can be interrupted with 2-minute warning
├─ Best for: Batch processing, CI/CD, stateless workers
├─ NOT for: Databases, stateful services, production web servers
├─ Spot Fleet: Mix of Spot + On-Demand for reliability
└─ Exam: "Fault-tolerant batch job, cheapest option" → Spot

Decision:
├─ Steady 24/7: Reserved Instance or Savings Plan
├─ Variable but predictable: Savings Plan (flexible)
├─ Fault-tolerant batch: Spot
├─ Short-term project: On-Demand
├─ Unknown future: Convertible RI or Compute Savings Plan
└─ Exam trap: Don't use Spot for anything that can't handle interruption
```

### AWS Cost and Usage Report (CUR) + Athena

```
CUR = Most detailed cost data AWS provides

What CUR contains:
├─ Every line item of your AWS bill
├─ Resource-level: Which specific resource incurred cost
├─ Hourly or daily granularity
├─ Tags: Cost allocated by your custom tags
├─ Savings Plan/RI coverage and utilization
├─ Delivered to: S3 bucket (CSV/Parquet)
└─ Cost: Free (storage and query costs only)

Analyzing CUR with Athena:
├─ CUR → S3 (Parquet) → Glue Crawler → Athena SQL queries
├─ Query: "What's the most expensive service by team this month?"
├─ Query: "Which EC2 instances have <10% CPU but high cost?"
├─ Query: "What's our RI utilization percentage?"
└─ Cost: $5 per TB scanned (use Parquet = 10x cheaper than CSV)

Compute Optimizer:
├─ ML-based right-sizing recommendations
├─ Analyzes: 14 days of CloudWatch metrics
├─ Recommends: Instance type changes (up or down)
├─ Covers: EC2, Auto Scaling Groups, EBS, Lambda
├─ Projected savings shown with confidence level
├─ Cost: Free (basic), $0.0003254/resource/hour (enhanced)
└─ Exam: "EC2 instances over-provisioned" → Compute Optimizer

Exam scenario: "Need to analyze costs across 50 accounts"
├─ Answer: CUR + Athena (most flexible, SQL-queryable)
├─ NOT: Cost Explorer alone (limited for deep analysis)

Exam scenario: "Identify over-provisioned resources"
├─ Answer: Compute Optimizer + Cost Explorer right-sizing
├─ NOT: Manual CloudWatch review (doesn't scale)
```

### X-Ray Distributed Tracing (SAP Critical)

```
What X-Ray solves:
├─ Request passes through: API GW → Lambda → DynamoDB → SNS
├─ Request is slow — but which service is the bottleneck?
├─ X-Ray traces the ENTIRE request path
├─ Shows latency at each hop
└─ Finds: "DynamoDB scan took 3.2s — that's the bottleneck"

Concepts:
├─ Trace: One complete request (all services it touches)
├─ Segment: One service's part of the trace
├─ Subsegment: Finer detail within a segment (DB query, HTTP call)
├─ Trace ID: Unique ID propagated across all services
├─ Service Map: Visual graph of all services and their connections

Instrumentation:
├─ Lambda: Automatic (enable active tracing)
├─ EC2/ECS: X-Ray daemon + SDK in application
├─ API Gateway: Enable tracing in stage settings
├─ ALB: Automatic trace header propagation
├─ SQS/SNS: Automatic trace header propagation

Sampling:
├─ Default: 1 request/sec + 5% of additional
├─ Custom: Rules to sample specific URLs or error codes
├─ Purpose: Reduce cost (don't trace every single request)
├─ Important: 100% sampling = expensive + performance impact

X-Ray Groups:
├─ Filter traces by expression (e.g., error = true)
├─ Create CloudWatch alarms on group metrics
├─ Example: Alert when >5% of traces have errors
└─ Cost: Included in X-Ray pricing

Exam scenario: "Microservices application is slow, can't find which service"
├─ Answer: Enable X-Ray tracing
├─ Service map shows all dependencies
├─ Latency breakdown per service
├─ NOT: Add logging to every service (doesn't show cross-service flow)
├─ NOT: CloudWatch metrics alone (shows per-service, not per-request)
```

### CloudWatch Logs Insights Query Patterns (Exam)

```
Query language for searching CloudWatch Logs at scale:

Basic syntax:
fields @timestamp, @message
| filter @message like /ERROR/
| sort @timestamp desc
| limit 50

Common exam query patterns:

1. Find errors in last hour:
   fields @timestamp, @message
   | filter @message like /ERROR/
   | sort @timestamp desc

2. Count errors by type:
   fields @message
   | filter @message like /ERROR/
   | parse @message "ERROR: *" as errorType
   | stats count(*) as errorCount by errorType
   | sort errorCount desc

3. Latency percentiles:
   filter @type = "REPORT"
   | stats avg(@duration) as avgDuration,
           pct(@duration, 95) as p95,
           pct(@duration, 99) as p99
           by bin(1h)

4. Top 10 slowest Lambda invocations:
   filter @type = "REPORT"
   | sort @duration desc
   | limit 10

5. VPC Flow Logs — rejected traffic:
   filter action = "REJECT"
   | stats count(*) as rejectCount by srcAddr, dstPort
   | sort rejectCount desc
   | limit 20

6. CloudTrail — who deleted resources:
   filter eventName like /Delete/
   | fields eventTime, userIdentity.arn, eventName, requestParameters
   | sort eventTime desc

Cost:
├─ $0.0076 per GB scanned (query cost)
├─ Much cheaper than exporting to Athena for simple queries
├─ Limit: Scans up to 10,000 log groups per query
└─ Tip: Use time range filter to reduce scanned data
```

---

## CLOUDWATCH AGENT (SAA — Must Know)

### What It Is

```
CloudWatch Agent = Software installed on EC2 to send OS-level metrics and logs

Why needed: EC2 default metrics DON'T include memory or disk usage
├─ Default EC2 metrics (free, automatic): CPU, Network, Disk I/O, Status checks
├─ MISSING without agent: Memory utilization, disk space, swap usage
├─ MISSING without agent: Application logs (not sent to CloudWatch automatically)
└─ CloudWatch Agent fills this gap

Exam trap (appears on nearly every SAA exam):
"EC2 instance running out of memory but no CloudWatch alarm triggered"
├─ Cause: Memory is NOT a default CloudWatch metric
├─ Fix: Install CloudWatch Agent → publishes memory metric
└─ Then create alarm on custom metric
```

### How It Works

```
Setup:
├─ Install agent: SSM Run Command or manual (amazon-cloudwatch-agent package)
├─ Configure: JSON config file (which metrics, which logs)
├─ IAM role: EC2 needs CloudWatchAgentServerPolicy
├─ Store config: SSM Parameter Store (centralized, versioned)
└─ Deploy across fleet: SSM Run Command (all instances at once)

Metrics collected:
├─ Memory: Used %, available, swap
├─ Disk: Used %, free space, inodes
├─ CPU: Per-core utilization (more detailed than default)
├─ Network: TCP connections, packets
├─ Process: Per-process CPU and memory
└─ Custom: StatsD and collectd integration

Logs collected:
├─ System logs: /var/log/syslog, /var/log/messages
├─ Application logs: /var/log/myapp/app.log (any file path)
├─ Sent to: CloudWatch Logs (log group per source)
├─ Real-time: Tails log files, streams to CloudWatch
└─ Rotation: Handles log rotation automatically

Production tip:
├─ Store agent config in SSM Parameter Store
├─ Deploy via SSM Run Command (fleet-wide)
├─ Use Detailed Monitoring (1-minute intervals, $3.50/instance/month)
└─ Standard monitoring (5-minute) is free but too slow for alerts
```

---

## TRUSTED ADVISOR & AWS HEALTH (SAA + SAP)

### Trusted Advisor

```
What: Automated best-practice checker across your entire AWS account

Five categories:
├─ Cost Optimization: "You have idle EC2 instances, unattached EBS volumes"
├─ Performance: "Your EBS volume is under-provisioned for IOPS"
├─ Security: "Your S3 bucket is public, MFA not enabled on root"
├─ Fault Tolerance: "Your RDS is not Multi-AZ, no cross-region backups"
└─ Service Limits: "You're at 80% of your VPC limit in us-east-1"

Free tier (Basic/Developer support):
├─ 7 core checks only:
│  ├─ S3 bucket permissions
│  ├─ Security groups (unrestricted ports)
│  ├─ IAM use (is IAM being used at all?)
│  ├─ MFA on root
│  ├─ EBS public snapshots
│  ├─ RDS public snapshots
│  └─ Service limits
└─ No API access, no CloudWatch integration

Business/Enterprise support (paid):
├─ ALL checks (50+ checks)
├─ CloudWatch alarms on Trusted Advisor metrics
├─ Programmatic access (API)
├─ Weekly notification emails
└─ Cost: Included with Business ($100/month+) or Enterprise support

Exam scenario: "Need automated security checks across account"
├─ Quick/free: Trusted Advisor (security category)
├─ Comprehensive: Security Hub (aggregates GuardDuty + Inspector + Config)
├─ Trusted Advisor for broad checks, Security Hub for deep security

Exam scenario: "Approaching service limits"
├─ Detection: Trusted Advisor Service Limits check
├─ OR: Service Quotas service (view and request increases)
├─ Automate: EventBridge rule on Trusted Advisor → Lambda → Request increase
```

### AWS Health Dashboard

```
Two dashboards:

1. AWS Health Dashboard (global — formerly Service Health Dashboard)
   ├─ Shows: AWS service status across all regions
   ├─ Public: Anyone can view (health.aws.amazon.com)
   ├─ Shows: Current status + historical events
   └─ Use for: "Is AWS having an outage?"

2. AWS Health Dashboard (account-specific — formerly Personal Health Dashboard)
   ├─ Shows: Events affecting YOUR resources specifically
   ├─ Examples: "EC2 maintenance scheduled for your instance i-abc123"
   ├─ Examples: "RDS hardware issue in AZ us-east-1a affects your database"
   ├─ Proactive: Warns BEFORE impact (scheduled maintenance)
   ├─ Integrates: EventBridge → SNS/Lambda (automate response)
   └─ Cost: Free

Exam scenario: "Need to automatically respond to EC2 scheduled maintenance"
├─ Answer: AWS Health → EventBridge rule → Lambda → Migrate instance
├─ NOT: Manual monitoring of Health Dashboard
└─ Automation: Health events appear in EventBridge for programmatic response

Service Quotas:
├─ View current quotas (limits) for all AWS services
├─ Request quota increases directly
├─ CloudWatch alarms when approaching quota
├─ Integrates with Trusted Advisor service limits
└─ Exam: "Service limit reached" → Service Quotas to request increase
```

---

## BEST PRACTICES

```
CloudWatch:
1. ✅ Create dashboards for each team
2. ✅ Set alarms on key metrics
3. ✅ Log retention policies (save money)
4. ✅ Use CloudWatch Insights for ad-hoc queries
5. ✅ Monitor monitoring (alarm on missing data)
6. ✅ Aggregate custom metrics
7. ✅ Use metric filters instead of custom metrics
8. ✅ Tag logs for easy filtering
9. ✅ Enable Enhanced Monitoring (databases)
10. ✅ Use anomaly detection (ML-based alerts)

CloudTrail:
1. ✅ Enable on all accounts/regions
2. ✅ Enable log file validation (tampering detection)
3. ✅ CloudTrail → CloudWatch Logs (real-time alerts)
4. ✅ Archive to S3 with Glacier transition
5. ✅ Use EventBridge for real-time alerting
6. ✅ Monitor trail configuration changes
7. ✅ Aggregate multi-account trails
8. ✅ Document sensitive API calls
9. ✅ Regular access reviews
10. ✅ Protect trail bucket with MFA delete

Config:
1. ✅ Enable in all accounts/regions
2. ✅ Set up aggregator for multi-account
3. ✅ Use auto-remediation for self-healing
4. ✅ Align rules with compliance requirements
5. ✅ Regular compliance reports
6. ✅ Integrate with Slack/email for alerts
7. ✅ Custom rules for business logic
8. ✅ Test rules in non-prod first
9. ✅ Version control remediation scripts
10. ✅ Regular compliance audits
```

---

## TROUBLESHOOTING

### CloudWatch Issues

```
High costs:
- Check metric count (may have runaway custom metrics)
- Review log retention
- Use Logs Insights instead of LogsAgent
- Solution: Delete unused metrics, set retention

Missing data:
- Check IAM permissions (PutMetricData)
- Verify cloudwatch agent is running
- Check agent logs
- Solution: Restart agent, fix IAM policy

Alarm not triggering:
- Check alarm threshold
- Verify metric is being published
- Check alarm state history
- Solution: Adjust threshold, publish sample data

Slow Logs Insights:
- Query too broad (scans all logs)
- Large time range
- Solution: Use time filters, limit to relevant logs
```

### CloudTrail Issues

```
No events showing:
- Trail might be stopped (start-logging)
- Permissions issue (S3 bucket policy)
- Events older than lookup window (90 days)
- Solution: Check trail status, verify S3 access

Logs not in S3:
- Check delivery channel configuration
- Verify S3 bucket permissions
- Check CloudTrail role
- Solution: Review delivery channel, fix permissions

High costs:
- Data events enabled (disable if not needed)
- Solution: Disable data events or filter

Slow queries:
- Lookup API limited to 90 days
- Solution: Query S3 directly with Athena
```

### Config Issues

```
Rules not evaluating:
- Recorder not running
- Rule configuration incorrect
- Resource type not covered
- Solution: Start recorder, verify rule setup

Non-compliant resources not detected:
- Rule may need custom Lambda
- Resource type not in scope
- Evaluation frequency too low
- Solution: Create custom rule, adjust scope

Remediation not working:
- Lambda function error
- Insufficient permissions
- Resource in wrong state
- Solution: Check Lambda logs, verify IAM role

Multi-account not working:
- Authorization not set up
- Account IDs incorrect
- Region mismatch
- Solution: Review aggregator setup, verify auth
```

---

## Complete Monitoring Solution

### Architecture

```
Applications
    ↓
Logs → CloudWatch Logs
         ├─ Store (retention)
         ├─ Query (Insights)
         └─ Alert (alarms)

Metrics → CloudWatch Metrics
         ├─ Dashboard
         ├─ Alarms
         └─ AutoScaling

API Calls → CloudTrail
           ├─ S3 storage
           ├─ CloudWatch Logs
           └─ EventBridge → Real-time alerts

Resource Config → Config
                 ├─ Compliance rules
                 ├─ Change history
                 └─ Auto-remediation
```

### Implementation Checklist

```
Week 1 - Foundation:
- [ ] Enable CloudTrail (all regions, multi-account)
- [ ] Enable Config (all regions, multi-account)
- [ ] Set up CloudWatch Logs (application + system)
- [ ] Create basic dashboard

Week 2 - Compliance:
- [ ] Enable Config rules (10 key rules)
- [ ] Set up auto-remediation for fixable violations
- [ ] Create compliance report
- [ ] Train team on resources

Week 3 - Alerting:
- [ ] Create alarms for key metrics
- [ ] Set up SNS topics
- [ ] Create runbooks for each alarm
- [ ] Test alerts

Week 4 - Optimization:
- [ ] Aggregate custom metrics
- [ ] Set log retention policies
- [ ] Archive CloudTrail to Glacier
- [ ] Optimize rule count

Ongoing:
- [ ] Weekly compliance report
- [ ] Monthly cost review
- [ ] Security audit (CloudTrail)
- [ ] Performance tuning (CloudWatch)
```

