# AWS SAA + SAP Certification Study Guide

## How to Import to Notion

### Method 1: Import All at Once (Recommended)
1. Open Notion
2. Click **Import** (in sidebar, bottom-left)
3. Choose **Markdown & CSV**
4. Select the entire `notion-import` folder
5. Notion creates a page for each `.md` file, preserving folder structure
6. Drag pages to reorder if needed

### Method 2: Import Folder by Folder
1. Create a new Notion page called "AWS Certification"
2. For each numbered folder (01 through 11):
   - Create a sub-page with the folder name
   - Import the `.md` files into that sub-page
3. This gives you a clean nested structure

### Method 3: Zip and Import
```
cd ~/Desktop/docs-aws/notion-import
zip -r ~/Desktop/aws-study-guide.zip .
```
Then import the zip file into Notion.

---

## Study Path (Recommended Order)

Study in this order. Each topic builds on the previous one.

### Week 1-2: Foundations
| # | Topic | File | Why First |
|---|-------|------|-----------|
| 1 | **IAM** | `01-Identity-and-Access/` | Everything starts with access control |
| 2 | **VPC & Networking** | `02-Networking/01-VPC` | Need network before deploying anything |
| 3 | **EC2** | `03-Compute/` | Core compute — most concepts build on this |

### Week 3-4: Storage & Data
| # | Topic | File | Why Now |
|---|-------|------|---------|
| 4 | **S3** | `04-Storage/01-S3` | Most used storage, appears everywhere |
| 5 | **S3 Security** | `04-Storage/02-S3-Security` | Bucket policies, encryption patterns |
| 6 | **EFS, FSx, Storage Gateway** | `04-Storage/03-EFS-FSx` | Complete the storage picture |
| 7 | **Databases** | `05-Databases/01-Databases` | DynamoDB, Redshift, Neptune, Analytics |
| 8 | **RDS, Aurora, ElastiCache** | `05-Databases/02-RDS-Aurora` | Relational + caching deep dive |

### Week 5-6: Application Services
| # | Topic | File | Why Now |
|---|-------|------|---------|
| 9 | **Serverless & Messaging** | `06-Serverless/` | Lambda, SQS, SNS, API Gateway, Step Functions |
| 10 | **Containers** | `07-Containers/` | ECS, EKS, Fargate, Beanstalk, CI/CD patterns |
| 11 | **DNS & CDN** | `02-Networking/02-Route53` + `03-CloudFront` | Global routing, caching, edge |

### Week 7-8: Security, HA & Operations
| # | Topic | File | Why Now |
|---|-------|------|---------|
| 12 | **Security & Encryption** | `08-Security/` | KMS, WAF, Shield, Cognito, CloudFormation, compliance |
| 13 | **High Availability** | `09-HA-DR/01-ELB-ASG` | ELB, ASG, Multi-AZ, RTO/RPO framework |
| 14 | **Disaster Recovery** | `09-HA-DR/02-DR-Migration` | DR strategies, migration services, 7Rs |
| 15 | **Monitoring** | `10-Monitoring/` | CloudWatch, CloudTrail, Config, cost management |

### Week 9-10: Architecture & Practice
| # | Topic | File | Why Last |
|---|-------|------|----------|
| 16 | **Architecture Patterns** | `11-Architecture/` | Well-Architected, trade-offs, system design |
| 17 | **System Design Practice** | `11-Architecture/` (bottom) | 5 hands-on design exercises |
| 18 | **Review IAM + VPC** | `01-Identity/` + `02-Networking/` | Revisit with deeper understanding |

---

## Study Tips

### For Each Topic
```
1. Read the FUNDAMENTAL CONCEPTS section first (understand WHY)
2. Read the service-specific sections (understand HOW)
3. Focus on "Exam scenario" and "Exam trap" callouts
4. Try to draw the architecture from memory
5. Review the decision trees and comparison tables
```

### Exam Strategy
```
SAA (Solutions Architect Associate):
├─ Focus: Weeks 1-8 content
├─ Key areas: VPC, S3, EC2, RDS/Aurora, Lambda, IAM, HA
├─ Style: "Which service for this use case?"
├─ Time: 130 minutes, 65 questions
└─ Pass: 720/1000

SAP (Solutions Architect Professional):
├─ Focus: ALL content including Week 9-10
├─ Key areas: Multi-account, DR, migration, cost optimization, security
├─ Style: "Which architecture meets ALL these requirements?"
├─ Time: 180 minutes, 75 questions
├─ Pass: 750/1000
└─ Harder: Longer questions, more trade-off analysis
```

### Quick Review Method
```
Before the exam, review ONLY:
1. System Design Cheat Sheet (bottom of Architecture guide)
2. All "Exam trap" callouts across guides
3. All comparison tables and decision trees
4. RTO/RPO table in HA guide
5. Service-specific RTO/RPO achievable values
```

---

## Content Stats
- **18 guides** covering all SAA + SAP exam domains
- **30,000+ lines** of theory, concepts, and practice
- **~95% SAA coverage**, **~93% SAP coverage**
- **5 system design practice exercises** with full architectures
- **50+ exam scenario walkthroughs** with correct answers
- **Service decision cheat sheet** (50+ requirement → service mappings)
