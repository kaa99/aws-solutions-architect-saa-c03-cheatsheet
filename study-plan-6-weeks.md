# 6-Week AWS SAA-C03 Study Roadmap & Hands-On Lab Checklist

Target pace: **1.5–2 hours/day** (or ~10–12 hours/week). If you already hold AWS Cloud Practitioner (CLF-C02), you can compress Weeks 1–2 into a single week (see [AWS CLF vs. AWS SAA comparison](https://freepracticetest.org/compare/aws-clf-vs-aws-saa)).

---

## Week 1 — IAM, Organizations & Core VPC Networking
- **Topics:** IAM users/groups/roles/policies, STS AssumeRole, AWS Organizations & SCPs, VPC CIDR/subnets, route tables, IGW, NAT Gateway, Security Groups vs. NACLs, VPC Peering vs. Transit Gateway, Gateway vs. Interface VPC Endpoints.
- **Hands-On Free Tier Lab:** Create a custom VPC with 2 public + 2 private subnets, launch a Bastion/SSM-managed EC2 instance, add a free S3 Gateway Endpoint, and verify private S3 access without a NAT Gateway.

## Week 2 — Compute, Load Balancing & Storage
- **Topics:** EC2 purchasing options (On-Demand, Savings Plans, Reserved, Spot), Placement Groups, ALB vs. NLB vs. GWLB, Auto Scaling policies, S3 storage classes/lifecycle/replication/Object Lock, EBS volume types, EFS vs. FSx.
- **Hands-On Free Tier Lab:** Deploy a private S3 static bucket fronted by CloudFront using Origin Access Control (OAC); verify direct S3 URL returns `403 Access Denied` while CloudFront serves `200 OK`.

## Week 3 — Databases, Caching & Analytics
- **Topics:** RDS Multi-AZ vs. Read Replicas, Aurora Global DB & Serverless v2, DynamoDB partition keys/GSI/LSI/DAX/Global Tables, ElastiCache Redis vs. Memcached, Redshift, Athena, Glue, EMR, Kinesis Data Streams vs. Data Firehose.
- **Domain Practice:** Drill [Design High-Performing Architectures](https://freepracticetest.org/exams/aws-saa/practice/high-performing-architectures).

## Week 4 — Serverless, Decoupling & Migration
- **Topics:** Lambda concurrency & VPC networking, API Gateway (REST vs. HTTP vs. WebSocket), SQS Standard vs. FIFO + DLQ, SNS fan-out, EventBridge, Step Functions, ECS Fargate vs. EKS, AWS DMS + SCT, DataSync, Snow Family, Storage Gateway.
- **Domain Practice:** Drill [Design Resilient Architectures](https://freepracticetest.org/exams/aws-saa/practice/resilient-architectures).

## Week 5 — Security Services, Governance & Cost Optimization
- **Topics:** KMS (SSE-S3, SSE-KMS, SSE-C) vs. CloudHSM, Secrets Manager vs. Parameter Store, CloudTrail vs. CloudWatch vs. AWS Config, GuardDuty, Macie, Inspector, Security Hub, WAF & Shield, Cost Explorer, Budgets, Compute Optimizer, Graviton.
- **Domain Practice:** Drill [Design Secure Architectures (30%)](https://freepracticetest.org/exams/aws-saa/practice/secure-architectures) and [Design Cost-Optimized Architectures (20%)](https://freepracticetest.org/exams/aws-saa/practice/cost-optimized-architectures).

## Week 6 — Full Timed Mocks & Weak-Domain Closure
- **Days 36–37:** Complete a full 130-minute timed practice test on the [AWS SAA-C03 Mock Simulator](https://freepracticetest.org/exams/aws-saa/mock-test). Read every explanation — especially for choices you eliminated on a 50/50 guess.
- **Days 38–39:** Review the [Top 25 Exam Scenario Triggers](./architecture-scenarios.md) and AWS Well-Architected Framework pillars (Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability).
- **Days 40–41:** Second full timed mock + targeted drills on any domain below 78%.
- **Day 42:** Light review of S3 classes, DR tiers, and VPC endpoints only. Get a full night's sleep.
