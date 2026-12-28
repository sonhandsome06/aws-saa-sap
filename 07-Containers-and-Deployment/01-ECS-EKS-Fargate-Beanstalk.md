# AWS Containers — ECS, Fargate, ECR, and EKS Complete Guide

> **Notion tip:** Type /table of contents at the top of this page to get a clickable outline of all sections.

---

## FUNDAMENTAL CONCEPTS — CONTAINERS ON AWS

### What Problem Containers Solve

```
The classic developer problem:
├─ Developer: "It works on my machine!"
├─ Ops engineer: "It doesn't work in production!"
├─ Cause: Different OS, different library versions, different config
└─ This is called the "environment inconsistency" problem

Containers solve this by PACKAGING EVERYTHING:
├─ Your application code
├─ All dependencies (libraries, frameworks, runtimes)
├─ Configuration files
├─ Even the specific Linux distribution
└─ Into a single, portable, reproducible unit

Runs identically everywhere:
├─ Developer's laptop
├─ CI/CD pipeline
├─ Staging server
├─ Production (AWS ECS, EKS, Fargate)
└─ Another cloud provider
```

### Containers vs VMs — The Key Difference

```
Virtual Machine (EC2):
┌───────────────────────┐
│ App A │ App B │ App C  │
│ Libs  │ Libs  │ Libs   │
│ Guest OS │ Guest OS │ Guest OS │
├───────────────────────┤
│      Hypervisor       │
├───────────────────────┤
│    Host OS + Hardware  │
└───────────────────────┘
Each VM = full OS copy (500MB-10GB)
Startup: Minutes
Isolation: Strong (separate kernels)

Container:
┌───────────────────────┐
│ App A │ App B │ App C  │
│ Libs  │ Libs  │ Libs   │
├───────────────────────┤
│    Container Runtime   │
├───────────────────────┤
│  Single Host OS Kernel │
└───────────────────────┘
Each container = just app + libs (10-500MB)
Startup: Seconds
Isolation: Good (shared kernel, namespace isolation)

Why this matters for AWS:
├─ One EC2 instance can run MANY containers (efficient)
├─ Containers start in seconds (fast scaling)
├─ Less memory/CPU overhead (cheaper)
├─ But: Shared kernel = slightly weaker isolation than VMs
└─ Fargate: AWS manages the underlying EC2 (you just run containers)
```

### AWS Container Services — When to Use Each

```
You need FOUR things to run containers:

1. REGISTRY (where images are stored):
   └─ ECR (Elastic Container Registry)
      ├─ Like Docker Hub but private and integrated with AWS
      ├─ Vulnerability scanning built in
      └─ Lifecycle policies (auto-delete old images)

2. ORCHESTRATOR (what manages containers):
   ├─ ECS (Elastic Container Service)
   │  ├─ AWS-native, simpler, lower learning curve
   │  ├─ Task definitions (like a docker-compose for AWS)
   │  └─ Best for: AWS-only teams, simpler applications
   └─ EKS (Elastic Kubernetes Service)
      ├─ Managed Kubernetes, industry standard
      ├─ Complex but extremely flexible
      ├─ Huge ecosystem (Helm, Istio, ArgoCD, etc.)
      └─ Best for: Multi-cloud, teams that know K8s, complex microservices

3. COMPUTE (where containers actually run):
   ├─ EC2 (you manage the servers)
   │  ├─ Cheaper for steady workloads
   │  ├─ You patch OS, manage capacity
   │  └─ Can use Spot instances (save 60-90%)
   └─ Fargate (AWS manages the servers)
      ├─ No EC2 to manage at all
      ├─ Pay per vCPU + memory per second
      ├─ More expensive per unit, but zero ops
      └─ Best for: Teams without infra expertise, variable workloads

4. NETWORKING (how containers communicate):
   ├─ ALB/NLB for inbound traffic
   ├─ Service discovery (Cloud Map) for inter-service
   ├─ awsvpc mode (ECS) or VPC CNI (EKS) for pod networking
   └─ App Mesh or Istio for service mesh (advanced)

Decision shortcut:
├─ "I just want to run containers simply" → ECS on Fargate
├─ "I need cheapest option" → ECS on EC2 (with Spot)
├─ "My team knows Kubernetes" → EKS
├─ "I need multi-cloud portability" → EKS
└─ "I have one container to run" → Consider Lambda (even simpler)
```

### Container Image vs Instance

```
Docker Image:
├─ Blueprint (like an AMI for containers)
├─ Contains app + dependencies
├─ Immutable (never changes)
├─ Stored in registry (ECR)
└─ Size: 50-500MB

Running Container:
├─ Instance of image
├─ Running application
├─ Can be stopped/started
├─ Multiple containers from same image
└─ Isolated from each other
```

### AWS Container Services

```
ECR (Registry):
├─ Store Docker images
├─ Private repositories
└─ Vulnerability scanning

ECS (Orchestration):
├─ Run containers on EC2
├─ AWS-native
├─ Lower learning curve
└─ Fully managed

Fargate (Serverless):
├─ Run containers without EC2
├─ Pay per container
├─ No server management
└─ Auto-scaling

EKS (Kubernetes):
├─ Managed Kubernetes
├─ Industry standard
├─ Complex but powerful
└─ Multi-cloud compatible
```

---

## ECR (ELASTIC CONTAINER REGISTRY)

### What is ECR?

**ECR** = AWS-managed Docker image registry

```
Store Docker images securely:
├─ Private repositories
├─ Encryption at rest & in transit
├─ Lifecycle policies
├─ Vulnerability scanning
├─ Integration with ECS/EKS/Lambda

Similar to:
❌ Docker Hub (public, free)
✅ ECR (private, secure, AWS-integrated)
```

### Creating Repository

```bash
# Create repository
aws ecr create-repository --repository-name my-app

# Output:
# repositoryUri: 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app

# Get login token
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com

# Tag local image
docker tag my-app:latest 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:latest

# Push to ECR
docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:latest
```

### Dockerfile Example

```dockerfile
# Base image (alpine = lightweight)
FROM python:3.9-alpine

# Set working directory
WORKDIR /app

# Copy requirements
COPY requirements.txt .

# Install dependencies
RUN pip install -r requirements.txt

# Copy application
COPY app.py .

# Expose port
EXPOSE 5000

# Health check
HEALTHCHECK --interval=30s --timeout=5s --start-period=5s --retries=3 \
  CMD python -c "import requests; requests.get('http://localhost:5000/health')"

# Run application
CMD ["python", "app.py"]
```

**Build & push**:
```bash
# Build image locally
docker build -t my-app:v1.0 .

# Tag
docker tag my-app:v1.0 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:v1.0

# Push
docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:v1.0
```

### Image Scanning & Lifecycle

```bash
# Enable image scanning on push
aws ecr put-image-scanning-configuration \
  --repository-name my-app \
  --image-scan-configuration scanOnPush=true

# Set lifecycle policy (delete old images)
aws ecr put-lifecycle-policy --repository-name my-app \
  --lifecycle-policy-text '{
    "rules": [{
      "rulePriority": 1,
      "description": "Keep last 10 images",
      "selection": {
        "tagStatus": "any",
        "countType": "imageCountMoreThan",
        "countNumber": 10
      },
      "action": {"type": "expire"}
    }]
  }'
```

### ECR Pricing

```
Storage:
- $0.10 per GB/month

Data transfer:
- Within AWS: Free
- Out to internet: $0.09/GB

Image scans:
- First 100 scans/month: Free
- $0.01 per scan after

Example: 10 images, 500MB each, 2 scans/day
- Storage: 5GB × $0.10 = $0.50/month
- Scans: 60 scans × $0.01 = $0.60/month
- Total: ~$1.10/month (very cheap!)
```

---

## ECS (ELASTIC CONTAINER SERVICE)

### What is ECS?

**ECS** = AWS-native container orchestration

```
Deploy Docker containers on EC2 instances

ECS manages:
├─ Container scheduling (which instance runs which container)
├─ Service scaling (add/remove instances)
├─ Load balancing (distribute traffic)
├─ Health checks (restart failed containers)
└─ Logging (CloudWatch integration)

Two launch types:
├─ EC2 (you manage instances)
└─ Fargate (serverless, AWS manages instances)
```

### ECS Concepts

```
Cluster:
├─ Collection of EC2 instances or Fargate
├─ Where containers run
└─ Example: "production-cluster"

Task Definition:
├─ Blueprint for containers
├─ Specifies Docker image, CPU, memory, ports
├─ Like a docker-compose file
└─ Version controlled

Service:
├─ Runs multiple copies of task
├─ Maintains desired count
├─ Auto-restart failed tasks
└─ Integrated with Load Balancer

Task:
├─ Running instance of task definition
├─ Can be multiple copies
└─ Temporary (created & destroyed)
```

### Creating ECS Cluster & Service (EC2)

```bash
# 1. Create cluster
aws ecs create-cluster --cluster-name production

# 2. Register task definition
aws ecs register-task-definition \
  --family my-app \
  --network-mode awsvpc \
  --requires-compatibilities EC2 \
  --cpu 256 \
  --memory 512 \
  --container-definitions '[{
    "name": "my-app",
    "image": "123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:latest",
    "portMappings": [{
      "containerPort": 5000,
      "hostPort": 5000,
      "protocol": "tcp"
    }],
    "logConfiguration": {
      "logDriver": "awslogs",
      "options": {
        "awslogs-group": "/ecs/my-app",
        "awslogs-region": "us-east-1",
        "awslogs-stream-prefix": "ecs"
      }
    }
  }]'

# 3. Create service (runs 3 copies)
aws ecs create-service \
  --cluster production \
  --service-name my-app \
  --task-definition my-app \
  --desired-count 3 \
  --launch-type EC2

# 4. View running tasks
aws ecs list-tasks --cluster production --service-name my-app

# 5. View service status
aws ecs describe-services --cluster production --services my-app
```

### Task Definition Deep Dive

```json
{
  "family": "my-app",
  "networkMode": "awsvpc",          // Use VPC networking
  "requiresCompatibilities": ["EC2", "FARGATE"],
  "cpu": "256",                     // CPU units (256 = 0.25 vCPU)
  "memory": "512",                  // Memory in MB
  "containerDefinitions": [{
    "name": "my-app",
    "image": "123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:latest",
    "portMappings": [{
      "containerPort": 5000,        // Container port
      "hostPort": 5000,             // EC2 port (Fargate must equal containerPort)
      "protocol": "tcp"
    }],
    "cpu": 256,                     // CPU share
    "memory": 512,                  // Memory share
    "essential": true,              // If fails, stop container
    "environment": [{
      "name": "LOG_LEVEL",
      "value": "INFO"
    }],
    "mountPoints": [{
      "sourceVolume": "data",
      "containerPath": "/data",
      "readOnly": false
    }],
    "logConfiguration": {
      "logDriver": "awslogs",
      "options": {
        "awslogs-group": "/ecs/my-app",
        "awslogs-region": "us-east-1",
        "awslogs-stream-prefix": "ecs"
      }
    }
  }],
  "volumes": [{
    "name": "data",
    "efsVolumeConfiguration": {
      "fileSystemId": "fs-12345678",
      "transitEncryption": "ENABLED"
    }
  }]
}
```

### Service Auto-Scaling

```bash
# Register scalable target
aws application-autoscaling register-scalable-target \
  --service-namespace ecs \
  --resource-id service/production/my-app \
  --scalable-dimension ecs:service:DesiredCount \
  --min-capacity 2 \
  --max-capacity 10

# Create scaling policy (target tracking)
aws application-autoscaling put-scaling-policy \
  --policy-name my-app-scaling \
  --service-namespace ecs \
  --resource-id service/production/my-app \
  --scalable-dimension ecs:service:DesiredCount \
  --policy-type TargetTrackingScaling \
  --target-tracking-scaling-policy-configuration '{
    "TargetValue": 70,
    "PredefinedMetricSpecification": {
      "PredefinedMetricType": "ECSServiceAverageCPUUtilization"
    },
    "ScaleOutCooldown": 60,
    "ScaleInCooldown": 300
  }'

# Result: Auto-scales 2-10 tasks based on CPU
```

### Load Balancing

```bash
# Create Application Load Balancer
aws elbv2 create-load-balancer \
  --name my-alb \
  --subnets subnet-12345 subnet-67890 \
  --security-groups sg-12345

# Create target group
aws elbv2 create-target-group \
  --name my-targets \
  --protocol HTTP \
  --port 5000 \
  --vpc-id vpc-12345 \
  --health-check-path /health \
  --health-check-interval-seconds 30

# Create listener
aws elbv2 create-listener \
  --load-balancer-arn arn:aws:elasticloadbalancing:... \
  --protocol HTTP \
  --port 80 \
  --default-actions Type=forward,TargetGroupArn=arn:aws:elasticloadbalancing:...

# Update service to use load balancer
aws ecs update-service \
  --cluster production \
  --service my-app \
  --load-balancers targetGroupArn=arn:...,containerName=my-app,containerPort=5000
```

### ECS Pricing

```
EC2 Launch Type:
- Pay for EC2 instances (standard EC2 pricing)
- ECS orchestration: Free

Fargate Launch Type:
- $0.04838 per vCPU-hour
- $0.00533 per GB-hour
- See Fargate section for details

Example: 3 tasks, 256 CPU (0.25 vCPU) + 512 MB memory
- With EC2 (t3.micro): ~$10/month (for EC2)
- With Fargate: (0.25 × 3 × $0.04838 × 730h) + (0.5 × 3 × $0.00533 × 730h) = ~$60/month
```

---

## FARGATE (SERVERLESS CONTAINERS)

### What is Fargate?

**Fargate** = Run containers without managing EC2

```
Traditional ECS:
You → ECS → EC2 instances (you manage)
      ↑ Provisioning, patching, scaling

Fargate:
You → Fargate → EC2 instances (AWS manages)
      ↑ Just deploy containers!
```

### Benefits vs EC2

```
EC2 Launch Type:
✅ More control
✅ Cheaper for always-on workloads
❌ You manage instances
❌ Patch/update OS

Fargate:
✅ Serverless (no instance management)
✅ Pay exactly for what you use
✅ Auto-scaling is easy
❌ More expensive
❌ Less control
```

### Creating Fargate Service

```bash
# 1. Create cluster (no EC2 instances needed!)
aws ecs create-cluster --cluster-name production

# 2. Register task definition (Fargate-compatible)
aws ecs register-task-definition \
  --family my-app \
  --network-mode awsvpc \  # Required for Fargate
  --requires-compatibilities FARGATE \
  --cpu 256 \
  --memory 512 \
  --container-definitions '[{
    "name": "my-app",
    "image": "123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:latest",
    "portMappings": [{
      "containerPort": 5000,
      "protocol": "tcp"
    }],
    "logConfiguration": {
      "logDriver": "awslogs",
      "options": {
        "awslogs-group": "/ecs/my-app",
        "awslogs-region": "us-east-1",
        "awslogs-stream-prefix": "ecs"
      }
    }
  }]' \
  --execution-role-arn arn:aws:iam::ACCOUNT:role/ecsTaskExecutionRole

# 3. Create service
aws ecs create-service \
  --cluster production \
  --service-name my-app \
  --task-definition my-app \
  --desired-count 3 \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={
    subnets=[subnet-12345,subnet-67890],
    securityGroups=[sg-12345],
    assignPublicIp=DISABLED
  }" \
  --load-balancers "targetGroupArn=arn:aws:elasticloadbalancing:...,containerName=my-app,containerPort=5000"

# Done! AWS manages everything
```

### Fargate CPU/Memory Combinations

```
Valid combinations:
256 CPU:
  ├─ 512, 1024, 2048 MB

512 CPU:
  ├─ 1024-4096 MB (increments of 1024)

1024 CPU:
  ├─ 2048-8192 MB (increments of 1024)

2048 CPU:
  ├─ 4096-16384 MB (increments of 1024)

4096 CPU:
  ├─ 8192-30720 MB (increments of 1024)
```

### Fargate Pricing

```
Compute (vCPU-hours):
- $0.04838 per vCPU-hour

Memory (GB-hours):
- $0.00533 per GB-hour

Example: 256 CPU (0.25 vCPU) + 512 MB (0.5 GB)
- Per month (730 hours):
  - CPU: 0.25 × 730 × $0.04838 = $8.85
  - Memory: 0.5 × 730 × $0.00533 = $1.94
  - Total: ~$10.80/month per task
  
- 3 tasks: ~$32/month
- Plus ALB + data transfer
```

### Fargate vs EC2 Cost Comparison

```
Scenario: 3 web servers, always running

EC2 Launch Type:
- t3.small (2 vCPU, 2GB): ~$20/month
- 3 instances: ~$60/month
- ECS: Free
- Total: ~$60/month

Fargate:
- 256 CPU (0.25 vCPU) + 512 MB: ~$10.80/month per task
- 3 tasks: ~$32/month
- Total: ~$32/month (cheaper!)

When EC2 wins:
- Always-on large workloads (> 8 vCPU)
- Mixed workloads (some reserved)
```

---

## EKS (ELASTIC KUBERNETES SERVICE)

### What is Kubernetes?

**Kubernetes** = Industry-standard container orchestration

```
Like ECS but:
✅ Industry standard (run anywhere)
✅ More powerful (complex deployments)
✅ Multi-cloud compatible
✅ Larger community

Downside:
❌ More complex
❌ Steeper learning curve
❌ More operational overhead
```

### EKS = Managed Kubernetes

```
Self-managed Kubernetes:
You → Install K8s → Manage control plane + nodes
      ↑ Complex, lots of work

AWS EKS:
You → EKS → Kubernetes cluster (AWS manages control plane)
      ↑ Just deploy applications!
```

### Kubernetes Concepts

```
Cluster:
├─ Control plane (manages K8s, AWS hosted)
└─ Worker nodes (run containers)

Pod:
├─ Smallest deployable unit
├─ Usually 1 container (sometimes multiple)
└─ Similar to ECS task

Deployment:
├─ Declarative way to manage pods
├─ Specifies desired replicas
├─ Auto-scales, auto-restarts
└─ Similar to ECS service

Service:
├─ Exposes pods to network
├─ Load balances across pods
├─ DNS name for discovery
└─ Internal or external access

Namespace:
├─ Logical grouping (isolation)
├─ Multiple environments (dev, prod)
├─ RBAC (access control) per namespace
```

### Creating EKS Cluster

```bash
# 1. Create cluster (control plane)
aws eks create-cluster \
  --name my-cluster \
  --version 1.27 \
  --role-arn arn:aws:iam::ACCOUNT:role/eks-service-role \
  --resources-vpc-config subnetIds=subnet-12345,subnet-67890 \
  --logging '{"clusterLogging":[{"enabled":true,"types":["api","audit","authenticator","controllerManager","scheduler"]}]}'

# Takes 10-15 minutes...

# 2. Configure kubectl
aws eks update-kubeconfig --name my-cluster

# 3. Create node group (worker nodes)
aws eks create-nodegroup \
  --cluster-name my-cluster \
  --nodegroup-name my-nodegroup \
  --subnets subnet-12345 subnet-67890 \
  --node-role arn:aws:iam::ACCOUNT:role/NodeInstanceRole \
  --scaling-config minSize=2,maxSize=10,desiredSize=3 \
  --instance-types t3.medium

# 4. Verify
kubectl get nodes
# Output: 3 nodes ready
```

### Deploying Application (Kubernetes YAML)

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  namespace: default
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app
        image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:v1.0
        ports:
        - containerPort: 5000
        resources:
          requests:
            cpu: 256m
            memory: 512Mi
          limits:
            cpu: 512m
            memory: 1024Mi
        livenessProbe:
          httpGet:
            path: /health
            port: 5000
          initialDelaySeconds: 10
          periodSeconds: 30
---
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-service
spec:
  selector:
    app: my-app
  ports:
  - protocol: TCP
    port: 80
    targetPort: 5000
  type: LoadBalancer  # Creates ALB
---
# hpa.yaml (Horizontal Pod Autoscaler)
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 2
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

**Deploy**:
```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f hpa.yaml

# Monitor
kubectl get deployments
kubectl get pods
kubectl logs my-app-xxxxx
kubectl describe service my-app-service
```

### Service Mesh (Optional Advanced)

```
Problem: Managing network policies, retries, tracing between pods

Solution: Service Mesh (e.g., Istio)

Features:
✅ Automatic retries & timeouts
✅ Circuit breaking
✅ Distributed tracing
✅ Traffic management
✅ Security policies

Example: Istio on EKS (complex but powerful)
```

### EKS Pricing

```
Control plane:
- $0.10 per hour = $73/month

Nodes (EC2):
- t3.medium: ~$35/month per node
- 3 nodes: ~$105/month

Total: ~$178/month

vs ECS with EC2:
- 3 t3.medium instances: ~$105/month
- ECS: Free
- Total: ~$105/month

EKS premium: $73/month for managed control plane
Worth it if: Multi-cloud, standardization, complex orchestration
```

---

## COMPARISON — WHEN TO USE

### Feature Comparison

| Feature | ECS EC2 | Fargate | EKS |
|---------|---------|---------|-----|
| **Server Management** | You manage | AWS manages | AWS manages |
| **Cost** | $ | $$ | $$$ |
| **Learning Curve** | Low | Low | High |
| **Flexibility** | High | Medium | Very High |
| **Scaling** | Manual/Auto | Auto | Auto (Horizontal + Vertical) |
| **Multi-cloud** | AWS only | AWS only | Multi-cloud |
| **Community** | Small | Small | Very Large |
| **Complexity** | Simple | Simple | Complex |
| **Development** | Fast | Fast | Slower (more config) |

### Decision Tree

```
What are you deploying?

Simple stateless web app?
├─ YES → Fargate (easiest)
└─ NO

Need lowest cost?
├─ YES → ECS EC2
└─ NO

Need multi-cloud / standardization?
├─ YES → EKS
└─ NO

Complex orchestration / microservices?
├─ YES → EKS
└─ NO → Fargate or ECS EC2
```

### Quick Choice Guide

| Use Case | Service | Why |
|----------|---------|-----|
| Simple web app | Fargate | Serverless, auto-scaling |
| Always-on monolith | ECS EC2 | Cheaper for fixed workload |
| Microservices (AWS) | ECS | AWS-native, simpler |
| Microservices (multi-cloud) | EKS | Kubernetes standard |
| Complex workflows | EKS | Service mesh, traffic control |
| Batch jobs | Fargate | Pay per use |
| Real-time analytics | EKS or ECS | Depends on complexity |
| Legacy Java apps | ECS | Good Docker support |

---

## PRACTICAL EXAMPLES

### Example 1: Web App on Fargate

```python
# app.py
from flask import Flask, jsonify

app = Flask(__name__)

@app.route('/health', methods=['GET'])
def health():
    return jsonify({'status': 'healthy'}), 200

@app.route('/api/data', methods=['GET'])
def get_data():
    return jsonify({'data': 'Hello World'}), 200

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000, debug=False)
```

```dockerfile
# Dockerfile
FROM python:3.9-alpine
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY app.py .
HEALTHCHECK --interval=30s CMD python -c "import requests; requests.get('http://localhost:5000/health')"
CMD ["python", "app.py"]
```

```bash
# Build & push to ECR
docker build -t my-app:v1.0 .
docker tag my-app:v1.0 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:v1.0
docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:v1.0

# Deploy to Fargate (with CloudFormation or AWS Console)
# Service will auto-scale based on CPU/Memory
```

### Example 2: Microservices on EKS

```yaml
# namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production

---
# configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: production
data:
  LOG_LEVEL: "INFO"
  DATABASE_HOST: "postgres.default.svc.cluster.local"

---
# api-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
      - name: api
        image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/api:v1.0
        ports:
        - containerPort: 3000
        env:
        - name: LOG_LEVEL
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: LOG_LEVEL

---
# api-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: api
  namespace: production
spec:
  selector:
    app: api
  ports:
  - port: 3000
    targetPort: 3000
  type: ClusterIP

---
# ingress.yaml (Load Balancer)
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-ingress
  namespace: production
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
spec:
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api
            port:
              number: 3000
```

```bash
# Deploy entire microservices stack
kubectl apply -f namespace.yaml
kubectl apply -f configmap.yaml
kubectl apply -f api-deployment.yaml
kubectl apply -f api-service.yaml
kubectl apply -f ingress.yaml

# Check status
kubectl get pods -n production
kubectl get services -n production
kubectl get ingress -n production
```

### Example 3: Batch Jobs (ECS + Fargate Spot)

```python
# batch_job.py
import sys
import time

def process_data():
    print("Processing batch job...")
    for i in range(100):
        print(f"Processing {i}...")
        time.sleep(1)
    print("Batch job complete!")

if __name__ == '__main__':
    process_data()
```

```bash
# Run one-off task
aws ecs run-task \
  --cluster production \
  --task-definition batch-job \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={
    subnets=[subnet-12345],
    securityGroups=[sg-12345],
    assignPublicIp=DISABLED
  }"

# Cost: Pay only while running (~$0.014 per hour for 256 CPU + 512 MB)
```

---

## COST OPTIMIZATION

### ECS vs Fargate vs EKS

```
Scenario: 3 web servers, 256 CPU + 512 MB each

Option 1: ECS on t3.small (2 vCPU, 2GB)
- 3 instances × $20/month = $60/month
- Total: ~$60/month

Option 2: ECS + Fargate
- 3 tasks × (0.25 × $0.04838 × 730 + 0.5 × $0.00533 × 730) = ~$32/month
- Total: ~$32/month

Option 3: EKS
- Control plane: $73/month
- 3 nodes (t3.small): $60/month
- Total: ~$133/month

Choice:
- Simple app → Fargate (cheapest)
- Always-on → ECS EC2 (good value)
- Complex → EKS (worth the cost)
```

### Cost Optimization Tips

```
1. ✅ Use Fargate Spot for batch jobs (70% discount)
2. ✅ Right-size CPU/memory (don't over-provision)
3. ✅ Use Reserved Instances for ECS EC2
4. ✅ Multi-stage Docker builds (smaller images)
5. ✅ Use Alpine base images (smaller)
6. ✅ Delete unused images (ECR lifecycle)
7. ✅ Close health check port (CloudWatch Logs cheaper)
8. ✅ Use Compute Savings Plans for EKS nodes
```

### Fargate Spot Pricing

```
Fargate:
- On-Demand: $0.04838 per vCPU-hour

Fargate Spot:
- 70% discount: $0.0145 per vCPU-hour

Example: 256 CPU (0.25 vCPU) per month
- On-Demand: 0.25 × 730 × $0.04838 = $8.85
- Spot: 0.25 × 730 × $0.0145 = $2.65 (Save $6.20!)

Use for:
✅ Batch jobs
✅ Non-critical workloads
✅ CI/CD pipelines
❌ Not for production web apps (can be interrupted)
```

---

## ECS vs EKS DETAILED COMPARISON (SAP Decision)

### Technical Depth Comparison

```
Control Plane:

ECS:
├─ AWS-managed control plane (free)
├─ No cluster management needed
├─ API: AWS-native (task definitions, services)
├─ Updates: Automatic, transparent
└─ Complexity: Low

EKS:
├─ AWS-managed Kubernetes control plane ($0.10/hour = $73/month)
├─ You manage: Worker nodes (or use Fargate)
├─ API: Kubernetes-native (pods, deployments, services)
├─ Updates: You trigger cluster version upgrades
├─ Add-ons: CoreDNS, kube-proxy, VPC CNI (must manage)
└─ Complexity: High

Networking:

ECS:
├─ awsvpc mode: Each task gets its own ENI + IP
├─ Security groups at task level
├─ Service discovery via Cloud Map
├─ Load balancing: ALB/NLB (AWS-native)
├─ Service mesh: App Mesh (optional)
└─ Simpler but less flexible

EKS:
├─ VPC CNI: Pods get VPC IP addresses
├─ Kubernetes NetworkPolicy (fine-grained pod-to-pod)
├─ Service discovery: CoreDNS (Kubernetes-native)
├─ Load balancing: ALB Ingress Controller or NLB
├─ Service mesh: Istio, Linkerd, App Mesh
├─ Ingress: Multiple controllers available
└─ More powerful but more complex

Scaling:

ECS:
├─ Service Auto Scaling (target tracking, step, scheduled)
├─ Scales tasks up/down
├─ Fargate: Scales compute automatically
├─ EC2 launch type: Capacity providers manage instance scaling
└─ Simple to configure

EKS:
├─ Horizontal Pod Autoscaler (HPA): Scale pods
├─ Vertical Pod Autoscaler (VPA): Right-size pods
├─ Cluster Autoscaler: Scale nodes
├─ Karpenter: Advanced node provisioning (faster, smarter)
├─ KEDA: Event-driven scaling
└─ More options but more moving parts

Storage:

ECS:
├─ EFS: Shared file system across tasks
├─ EBS: Block storage (EC2 launch type only)
├─ Bind mounts: Shared between containers in same task
└─ Simpler but fewer options

EKS:
├─ EBS CSI driver: Persistent volumes (block storage)
├─ EFS CSI driver: Shared file system
├─ FSx CSI driver: High-performance file system
├─ Persistent Volume Claims (PVC): Kubernetes-native
└─ StatefulSets: Ordered, persistent storage per pod

Decision framework:
├─ "AWS-only, simple, fast" → ECS
├─ "Multi-cloud, Kubernetes ecosystem, team knows K8s" → EKS
├─ "Serverless containers, no servers" → ECS on Fargate or EKS on Fargate
├─ "Complex microservices with service mesh" → EKS
├─ "Batch/scheduled jobs" → ECS (simpler) or EKS (if already using)
└─ "Startup, small team" → ECS on Fargate (least ops)
```

### Total Cost of Ownership

```
Scenario: 10 microservices, 2 vCPU + 4GB each, production HA

ECS on Fargate:
├─ 10 tasks × 2 AZs = 20 tasks running
├─ Fargate: 20 × (2 vCPU × $0.04048 + 4GB × $0.004445) × 730h
├─ Monthly: ~$1,340
├─ Ops cost: Low (no servers, no cluster)
├─ Total: ~$1,340 + minimal ops
└─ Best for: Teams without container expertise

ECS on EC2:
├─ 4× m5.xlarge (4 vCPU, 16GB) across 2 AZs
├─ On-demand: 4 × $0.192 × 730h = ~$560
├─ Reserved (1yr): ~$370
├─ Ops cost: Moderate (patch EC2, monitor capacity)
├─ Total: ~$370-560 + moderate ops
└─ Best for: Steady workload, cost-sensitive

EKS on Fargate:
├─ Control plane: $73/month
├─ Fargate: Same as ECS Fargate (~$1,340)
├─ Total: ~$1,413
├─ Ops cost: Moderate (manage K8s config, add-ons)
└─ Best for: K8s ecosystem needed, no server ops

EKS on EC2:
├─ Control plane: $73/month
├─ EC2 nodes: Same as ECS on EC2 (~$370-560)
├─ Total: ~$443-633
├─ Ops cost: High (nodes + K8s management + add-ons)
└─ Best for: Team with K8s expertise, complex requirements
```

---

## MULTI-ACCOUNT CONTAINER STRATEGY

### Cross-Account ECR

```
Pattern: Central ECR registry, deploy to multiple accounts

Central account (shared-services):
├─ ECR repositories for all container images
├─ CI/CD builds images, pushes to central ECR
├─ Repository policy allows cross-account pull

Workload accounts (dev, staging, prod):
├─ ECS/EKS pulls images from central ECR
├─ No local image storage (single source of truth)
├─ Image scanning in central ECR (one place)

ECR repository policy (allow other accounts):
{
  "Effect": "Allow",
  "Principal": {"AWS": [
    "arn:aws:iam::DEV-ACCOUNT:root",
    "arn:aws:iam::PROD-ACCOUNT:root"
  ]},
  "Action": [
    "ecr:GetDownloadUrlForLayer",
    "ecr:BatchGetImage"
  ]
}

Benefits:
├─ Single image registry (no duplication)
├─ Centralized vulnerability scanning
├─ Image promotion: dev → staging → prod (same image, different tags)
├─ Cost: One ECR bill (storage only in central)
```

### Container Security Best Practices

```
Image security:
├─ Base image: Use minimal images (Alpine, Distroless)
├─ No secrets in images (use Secrets Manager, Parameter Store)
├─ Scan images: ECR image scanning (automated)
├─ Sign images: Sigstore/Notation for image verification
├─ Immutable tags: Prevent image tag overwrite
└─ Update regularly: Rebuild images with patched base

Runtime security:
├─ Non-root: Run containers as non-root user
├─ Read-only filesystem: Where possible
├─ Resource limits: CPU + memory limits prevent noisy neighbor
├─ Network policies: Restrict pod-to-pod communication (EKS)
├─ Secrets: Inject from Secrets Manager (not environment variables)
└─ Logging: Send to CloudWatch (not local disk)

IAM for containers:
├─ ECS: Task role (each task gets its own IAM role)
├─ EKS: IAM Roles for Service Accounts (IRSA)
│  ├─ Maps Kubernetes service account → IAM role
│  ├─ Pod gets temporary credentials automatically
│  └─ Least privilege: Each service gets only what it needs
├─ NEVER: Use node instance role for all pods (over-privileged)
└─ NEVER: Embed AWS credentials in container

Exam scenario: "EKS pods need S3 access"
├─ Answer: IRSA (IAM Roles for Service Accounts)
├─ NOT: Node instance profile (all pods get same permissions)
├─ NOT: Access keys in secrets (not rotated, over-privileged)
```

---

## ELASTIC BEANSTALK (PaaS — SAA Important)

### What It Is

```
Elastic Beanstalk = Deploy web apps WITHOUT managing infrastructure

Think of it as:
├─ You upload your code (zip file or Docker image)
├─ Beanstalk automatically creates: EC2, ALB, ASG, Security Groups, RDS
├─ You don't configure any of that — Beanstalk does it
├─ You still have FULL CONTROL (can customize everything if needed)
└─ It's a WRAPPER around standard AWS services, not a separate platform
```

### Why It Exists

```
Problem: "I just want to deploy my app, not become an infrastructure expert"
├─ Setting up EC2 + ALB + ASG + RDS + Security Groups: Hours of work
├─ Beanstalk: Upload code → Running in minutes
├─ Still uses standard AWS resources underneath
└─ You can SSH into EC2, modify ALB settings, etc.

Beanstalk is FREE — you pay only for the resources it creates (EC2, RDS, etc.)
```

### How It Works

```
Components:
├─ Application: Logical container (your app name)
├─ Environment: Running version (prod, staging, dev)
│  ├─ Web Server environment: Handles HTTP requests (ALB + EC2)
│  └─ Worker environment: Processes background jobs (SQS + EC2)
├─ Application Version: Specific code deployment (zip/Docker)
├─ Configuration: Instance type, scaling rules, environment variables
└─ Platform: Runtime (Node.js, Python, Java, .NET, Go, Docker, etc.)

Deployment strategies (exam-tested):
├─ All at Once: Deploy to all instances simultaneously
│  ├─ Fast, but brief downtime
│  └─ Use for: Dev/test environments
├─ Rolling: Deploy to batches of instances
│  ├─ Reduced capacity during deployment
│  └─ Use for: Cost-sensitive, can tolerate reduced capacity
├─ Rolling with Additional Batch: Launch new instances first
│  ├─ Maintains full capacity during deployment
│  └─ Use for: Production (no capacity reduction)
├─ Immutable: Launch entirely new instances, swap when healthy
│  ├─ Safest rollback (just terminate new instances)
│  └─ Use for: Critical production (safest)
├─ Blue/Green: Separate environment, swap URL
│  ├─ Zero downtime, instant rollback
│  ├─ Uses Route53 CNAME swap
│  └─ Use for: Major releases, database changes
└─ Traffic Splitting: Canary deployment (% of traffic to new)
   └─ Use for: Gradual rollout with monitoring

Configuration files:
├─ .ebextensions/*.config: YAML files in source bundle
│  ├─ Customize: Packages, files, services, commands
│  ├─ Example: Install monitoring agent, set environment vars
│  └─ Runs during deployment
├─ Buildfile / Procfile: Custom build and run commands
└─ platform.hooks/: Pre/post deployment scripts
```

### Exam Traps & Production Tips

```
Exam trap: "Beanstalk vs CloudFormation?"
├─ Beanstalk: Deploy applications (web apps, APIs)
├─ CloudFormation: Deploy any infrastructure (broader, lower level)
├─ Beanstalk USES CloudFormation underneath
└─ Exam: "Easiest way to deploy web app" = Beanstalk

Exam trap: "Beanstalk vs ECS?"
├─ Beanstalk: Full platform management (don't think about infra)
├─ ECS: Container orchestration (more control, more complex)
├─ Beanstalk supports Docker too (simpler than ECS)
└─ Exam: "Developer wants to deploy without infrastructure knowledge" = Beanstalk

Production tip: Use Immutable or Blue/Green for production deploys
├─ All-at-Once: Risk of broken deployment with no rollback
├─ Immutable: Safe rollback = just terminate new ASG
└─ Blue/Green: Instant CNAME swap back to old environment
```

---

## BEST PRACTICES

```
1. ✅ Always use health checks (restart failed containers)
2. ✅ Set resource requests/limits (avoid OOM kills)
3. ✅ Use CloudWatch for logging
4. ✅ Enable container insights (monitoring)
5. ✅ Use secrets management (Secrets Manager or Parameter Store)
6. ✅ Multi-stage Docker builds (optimize images)
7. ✅ Push images to ECR (not Docker Hub)
8. ✅ Version images (use tags, not latest)
9. ✅ Enable auto-scaling
10. ✅ Use Rolling deployments (zero downtime)
```

### Security Best Practices

```
1. ✅ Scan ECR images for vulnerabilities
2. ✅ Use private ECR repos (not public)
3. ✅ Restrict IAM roles (least privilege)
4. ✅ Encrypt data in transit (TLS)
5. ✅ Use secrets (not environment variables)
6. ✅ Network policies (restrict traffic)
7. ✅ Pod Security Policy (EKS only)
8. ✅ Enable CloudTrail logging
9. ✅ Update base images regularly
10. ✅ Run containers as non-root
```

### Docker Build Optimization

```dockerfile
# Bad (large image)
FROM ubuntu:20.04
RUN apt-get update
RUN apt-get install -y python3 python3-pip
RUN pip install flask
COPY app.py .
CMD ["python3", "app.py"]
# Size: 500MB

# Good (multi-stage, smaller image)
FROM python:3.9-alpine as builder
COPY requirements.txt .
RUN pip install -r requirements.txt

FROM python:3.9-alpine
COPY --from=builder /usr/local/lib/python3.9/site-packages /usr/local/lib/python3.9/site-packages
COPY app.py .
RUN adduser -D appuser
USER appuser
CMD ["python", "app.py"]
# Size: 50MB (10× smaller!)
```

---

## MONITORING & LOGGING

### Container Insights (ECS)

```bash
# Enable Container Insights
aws ecs put-cluster-settings \
  --cluster production \
  --settings name=containerInsights,value=enabled

# View metrics (CloudWatch)
aws cloudwatch get-metric-statistics \
  --namespace ECS/ContainerInsights \
  --metric-name TaskCount \
  --dimensions Name=ClusterName,Value=production \
  --start-time 2024-11-01T00:00:00Z \
  --end-time 2024-11-01T01:00:00Z \
  --period 300 \
  --statistics Average
```

### CloudWatch Logs (Centralized Logging)

```bash
# Create log group
aws logs create-log-group --log-group-name /ecs/my-app

# View logs
aws logs tail /ecs/my-app --follow

# Search logs
aws logs filter-log-events \
  --log-group-name /ecs/my-app \
  --filter-pattern "ERROR"
```

### EKS Monitoring (Prometheus + Grafana)

```yaml
# Install Prometheus
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install prometheus prometheus-community/kube-prometheus-stack

# Monitor pods
kubectl get pods -n prometheus

# Access Grafana
kubectl port-forward svc/prometheus-grafana 3000:80 -n prometheus
# Open http://localhost:3000
```

---

## TROUBLESHOOTING

### ECS Task Failures

```bash
# View task logs
aws ecs describe-tasks \
  --cluster production \
  --tasks arn:aws:ecs:us-east-1:ACCOUNT:task/production/12345

# Check CloudWatch logs
aws logs tail /ecs/my-app --follow

# Common issues:
# ❌ Image not found → Check ECR permissions
# ❌ Port already in use → Change port mapping
# ❌ Out of memory → Increase memory
# ❌ Health check failing → Fix application endpoint
```

### EKS Pod Failures

```bash
# View pod status
kubectl describe pod my-app-xxxxx

# View logs
kubectl logs my-app-xxxxx

# Check events
kubectl get events -n production

# Common issues:
# ❌ Image pull failed → ECR permissions, image doesn't exist
# ❌ CrashLoopBackOff → Application error, check logs
# ❌ Pending → Not enough resources, scale nodes
# ❌ Insufficient memory → Increase resource requests
```

