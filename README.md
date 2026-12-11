# AWS Certified Solutions Architect — Associate (SAA-C03) Cheat Sheet & Architecture Guide (2026)

A concise, exam-focused decision guide covering all **4 official SAA-C03 domains**, side-by-side AWS service matrices, disaster recovery trade-offs, 25 exam scenario triggers, and a 6-week roadmap.

> **Disclaimer:** Independent open-source study resource. Not affiliated with or endorsed by Amazon Web Services (AWS). Always refer to the official [AWS Certified Solutions Architect — Associate (SAA-C03) Exam Guide](https://aws.amazon.com/certification/certified-solutions-architect-associate/).

---

## Table of Contents

- [1. SAA-C03 Exam Snapshot](#1-saa-c03-exam-snapshot)
- [2. Official Domain Weights & Practice Links](#2-official-domain-weights--practice-links)
- [3. Storage Decision Matrix (S3 · EBS · EFS · FSx)](#3-storage-decision-matrix-s3--ebs--efs--fsx)
- [4. Database & Caching Selection Matrix](#4-database--caching-selection-matrix)
- [5. Networking, Load Balancing & Hybrid Connectivity](#5-networking-load-balancing--hybrid-connectivity)
- [6. Decoupling, Messaging & Streaming](#6-decoupling-messaging--streaming)
- [7. Disaster Recovery (DR) Patterns](#7-disaster-recovery-dr-patterns)
- [8. Security, IAM & Encryption Essentials](#8-security-iam--encryption-essentials)
- [9. Included Study Modules](#9-included-study-modules)
- [10. Curated Free Study Resources](#10-curated-free-study-resources)

---

## 1. SAA-C03 Exam Snapshot

| Attribute | SAA-C03 Specification |
| :--- | :--- |
| **Exam Code** | SAA-C03 |
| **Questions** | **65 total** (50 scored + 15 unscored pretest items) — Multiple-Choice & Multiple-Response |
| **Time Limit** | **130 minutes** (~2 minutes per question) |
| **Passing Score** | **720 / 1000** (100–1000 scaled score) |
| **Highest-Weighted Domain** | **Domain 1: Design Secure Architectures (30%)** |
| **Question Style** | Almost 100% scenario-based — optimize for the exact constraint asked (*most cost-effective*, *least operational overhead*, *lowest latency*, or *most resilient*) |

---

## 2. Official Domain Weights & Practice Links

| Domain | Official Weight | Key Services & Concepts | Free Domain Drill |
| :--- | :---: | :--- | :--- |
| **Domain 1: Design Secure Architectures** | **30%** | IAM roles/policies, Organizations & SCPs, KMS vs. CloudHSM, VPC security (SG vs. NACL), Secrets Manager, WAF/Shield, GuardDuty | [Secure Architectures Drill](https://freepracticetest.org/exams/aws-saa/practice/secure-architectures) |
| **Domain 2: Design Resilient Architectures** | **26%** | Multi-AZ vs. Multi-Region, Route 53 routing policies, Auto Scaling, SQS/SNS/EventBridge decoupling, S3 CRR, DR tiers | [Resilient Architectures Drill](https://freepracticetest.org/exams/aws-saa/practice/resilient-architectures) |
| **Domain 3: Design High-Performing Architectures** | **24%** | S3/EBS/EFS/FSx tuning, CloudFront & Global Accelerator, ElastiCache/DAX, Aurora Global DB, Kinesis, Lambda vs. ECS/EKS | [High-Performing Architectures Drill](https://freepracticetest.org/exams/aws-saa/practice/high-performing-architectures) |
| **Domain 4: Design Cost-Optimized Architectures** | **20%** | S3 Intelligent-Tiering & Lifecycle, Savings Plans vs. Reserved vs. Spot Instances, NAT Gateway cost traps (Gateway Endpoints), Graviton, Compute Optimizer | [Cost-Optimized Architectures Drill](https://freepracticetest.org/exams/aws-saa/practice/cost-optimized-architectures) |

---

## 3. Storage Decision Matrix (S3 · EBS · EFS · FSx)

### Block vs. File vs. Object

| Service | Type | Scope | Best Exam Use Case |
| :--- | :--- | :--- | :--- |
| **Amazon S3** | Object | Regional (11 9s durability) | Static websites, data lakes, backups, media assets, serverless event triggers |
| **Amazon EBS** | Block | Single AZ (attached to EC2) | OS boot volumes, databases on EC2 (`gp3` general purpose; `io2 Block Express` for ultra-high IOPS; `st1` throughput HDD) |
| **EC2 Instance Store** | Ephemeral Block | Physical host only | Ultra-fast temporary scratch/cache — **data lost on stop/terminate** |
| **Amazon EFS** | Shared POSIX File (NFSv4) | Regional (Multi-AZ) | Shared Linux file system mounted by many EC2 instances or Lambda/ECS tasks simultaneously |
| **Amazon FSx for Windows** | Managed SMB / NTFS | Single or Multi-AZ | Native Windows file shares with Active Directory integration & DFS |
| **Amazon FSx for Lustre** | High-Performance Parallel FS | Single AZ / S3-linked | ML training, HPC, video rendering needing sub-ms latency & hundreds of GB/s |
| **AWS Storage Gateway** | Hybrid Bridge | On-Prem ↔ AWS | File Gateway (NFS/SMB → S3), Volume Gateway (iSCSI), Tape Gateway (VTL) |

### S3 Storage Classes Cheat Table

| Storage Class | Min Storage Duration | Retrieval Time | When to Pick It on SAA-C03 |
| :--- | :---: | :---: | :--- |
| **S3 Standard** | None | Milliseconds | Frequently accessed active data |
| **S3 Intelligent-Tiering** | None (auto-moves) | Milliseconds (optional archive tiers) | **Unpredictable or unknown access patterns** (zero retrieval fees) |
| **S3 Standard-IA** | 30 days | Milliseconds | Infrequent access across >= 3 AZs, needs instant retrieval |
| **S3 One Zone-IA** | 30 days | Milliseconds | Re-creatable infrequent data (thumbnails, secondary backups) — ~20% cheaper |
| **S3 Glacier Instant Retrieval** | 90 days | Milliseconds | Archived data accessed ~once/quarter that still needs millisecond reads |
| **S3 Glacier Flexible Retrieval** | 90 days | 1–5 min (Expedited) / 3–5 hr (Standard) / 5–12 hr (Bulk) | Compliance archives tolerating minutes-to-hours restore |
| **S3 Glacier Deep Archive** | 180 days | 12 hr (Standard) / 48 hr (Bulk) | **Lowest-cost** long-term 7–10 year regulatory retention |

---

## 4. Database & Caching Selection Matrix

| Service | Engine / Model | Exam Trigger Keywords |
| :--- | :--- | :--- |
| **Amazon RDS** | Managed SQL (Postgres, MySQL, Oracle, SQL Server, MariaDB) | Lift-and-shift relational DB; **Multi-AZ** = HA failover (NOT read scaling); **Read Replicas** = read scaling |
| **Amazon Aurora** | Cloud-native MySQL/Postgres | Up to 15 low-latency read replicas, 6 copies across 3 AZs, **Aurora Serverless v2** for spiky/unpredictable workloads, **Aurora Global DB** for `< 1s` cross-region replication |
| **Amazon DynamoDB** | Serverless NoSQL (Key-Value / Document) | Single-digit ms latency at any scale, **Global Tables** (active-active multi-region), **DAX** for microsecond read caching, **TTL** for auto-expiring sessions |
| **Amazon ElastiCache** | In-Memory (**Redis / Valkey** vs. **Memcached**) | Sub-ms caching, session store, leaderboards; pick **Redis/Valkey** for persistence, replication, Multi-AZ, and sorted sets |
| **Amazon Redshift** | Petabyte Columnar Data Warehouse (OLAP) | Complex SQL analytics / BI dashboards; **Redshift Spectrum** queries S3 directly without loading |
| **Amazon Athena** | Serverless SQL directly on S3 | Ad-hoc SQL queries on S3 Parquet/CSV/JSON logs — **pay per TB scanned**, zero servers to manage |
| **Amazon DocumentDB / Neptune / OpenSearch** | MongoDB-compat / Graph / Full-Text Search | DocumentDB = JSON/MongoDB; Neptune = social/fraud relationship graphs; OpenSearch = log/full-text search |

---

## 5. Networking, Load Balancing & Hybrid Connectivity

### Elastic Load Balancers (ALB vs. NLB vs. GWLB)

| Load Balancer | OSI Layer | Protocols | Key Exam Distinctions |
| :--- | :---: | :--- | :--- |
| **Application Load Balancer (ALB)** | Layer 7 | HTTP / HTTPS / WebSockets / gRPC | Path-based (`/api`, `/img`) & host-based routing, Lambda targets, integrates directly with **AWS WAF** & Cognito |
| **Network Load Balancer (NLB)** | Layer 4 | TCP / UDP / TLS | Millions of req/sec, ultra-low latency, **Static Elastic IP** per AZ, preserves client source IP |
| **Gateway Load Balancer (GWLB)** | Layer 3 | IP (GENEVE port `6081`) | Transparent inline third-party virtual network appliances (firewalls, IDS/IPS, packet inspection) |

### VPC & Hybrid Connectivity Essentials

- **Security Group (SG) vs. Network ACL (NACL):**
  - **Security Group:** Instance/ENI level, **stateful** (return traffic auto-allowed), **Allow rules only**.
  - **NACL:** Subnet level, **stateless** (must allow both inbound & ephemeral outbound ports `1024–65535`), supports **explicit Deny** (use NACL to block a specific malicious IP!).
- **VPC Endpoints (Kill NAT Gateway Data-Transfer Bills!):**
  - **Gateway Endpoint (FREE!):** Only for **Amazon S3** and **DynamoDB** (route-table entry).
  - **Interface Endpoint (AWS PrivateLink):** ENI with private IP for almost all other AWS services (SQS, SNS, Secrets Manager, ECR, Kinesis, etc.) and private SaaS.
- **AWS Direct Connect vs. Site-to-Site VPN:**
  - **Site-to-Site VPN:** Fast to set up (minutes), encrypted over public internet.
  - **Direct Connect (DX):** Dedicated private fiber (1–100 Gbps), consistent low latency, takes weeks/months; **not encrypted by default** → pair **DX + VPN** (or MACsec) when encryption in transit is required.
- **AWS Transit Gateway:** Hub-and-spoke router connecting dozens/hundreds of VPCs + on-prem VPN/DX (replaces messy full-mesh VPC Peering).
- **CloudFront vs. AWS Global Accelerator:**
  - **CloudFront:** Caches HTTP/HTTPS static & dynamic content at Edge Locations.
  - **Global Accelerator:** Routes non-HTTP (TCP/UDP) or real-time traffic over the AWS global backbone using **2 static Anycast IPs** for fast regional failover.

---

## 6. Decoupling, Messaging & Streaming

| Service | Pattern | Key Exam Rules |
| :--- | :--- | :--- |
| **Amazon SQS** | Pull-based Queue (Point-to-Point) | Decouples producers & consumers; **Standard** = unlimited throughput, at-least-once, best-effort order; **FIFO** = exactly-once & strict ordering (up to 300/3,000 msg/s). Use **Dead-Letter Queue (DLQ)** for poison messages. |
| **Amazon SNS** | Push-based Pub/Sub (Fan-out) | One message pushed to many subscribers (SQS queues, Lambda, HTTP, email, SMS). **SNS → multiple SQS** = classic fan-out pattern. |
| **Amazon EventBridge** | Serverless Event Bus | Content-based JSON filtering, SaaS partner events, cron schedules, cross-account event routing. |
| **Kinesis Data Streams** | Real-time Ordered Streaming | Multiple consumers, replayable up to 365 days, shards (1 MB/s in, 2 MB/s out). |
| **Amazon Data Firehose** | Managed Near-Real-Time Delivery | Zero-admin delivery directly into **S3, Redshift, OpenSearch, or Splunk** (no data storage/replay). |
| **AWS Step Functions** | Serverless Workflow Orchestration | Multi-step state machines with retries, human approvals, error branching, and long-running workflows (up to 1 year). |

---

## 7. Disaster Recovery (DR) Patterns

Ordered from **lowest cost / highest RTO-RPO** → **highest cost / near-zero RTO-RPO**:

| Strategy | RTO / RPO | Cost | Architecture Summary |
| :--- | :--- | :---: | :--- |
| **1. Backup & Restore** | Hours | \$ | Store backups/AMIs in S3/other region; provision infrastructure only after disaster strikes |
| **2. Pilot Light** | Tens of minutes | \$\$ | Core data replicated live (e.g., RDS read replica / Aurora Global DB), compute instances **stopped/scaled to 0** until failover |
| **3. Warm Standby** | Minutes | \$\$\$ | Scaled-down, always-running full copy of the stack in DR region; scale out on failover |
| **4. Multi-Site Active-Active** | Real-time / Near-zero | \$\$\$\$ | Full production traffic served concurrently in multiple regions via Route 53 + DynamoDB Global Tables / Aurora Global DB |

---

## 8. Security, IAM & Encryption Essentials

- **IAM Best Practice:** Never embed long-term Access Keys in EC2 or Lambda code → always attach an **IAM Role** (temporary STS credentials).
- **Policy Evaluation Order:** **Explicit Deny** ALWAYS wins (SCPs, Permissions Boundaries, IAM identity policies, Resource policies). SCPs apply to member accounts in AWS Organizations, **never** to the Management account.
- **KMS vs. CloudHSM:**
  - **AWS KMS:** Managed multi-tenant HSM, seamless integration with S3/EBS/RDS, auto key rotation, low cost.
  - **AWS CloudHSM:** Dedicated **single-tenant FIPS 140-2/3 Level 3** hardware where you control the HSM directly (choose when compliance explicitly mandates dedicated single-tenant HSM!).
- **Secrets Manager vs. SSM Parameter Store:**
  - **Secrets Manager:** Built-in **automatic rotation** for RDS/Redshift/DocumentDB credentials (paid per secret).
  - **SSM Parameter Store (Standard):** Free hierarchical config & KMS-encrypted `SecureString` parameters (no native auto-rotation).
- **Threat & Data Protection:** **GuardDuty** (ML threat detection from CloudTrail/VPC Flow/DNS logs), **Macie** (discovers PII in S3), **Inspector** (EC2/ECR/Lambda CVE scanning), **AWS Config** (tracks resource config compliance over time), **CloudTrail** (audits WHO called WHICH API).

---

## 9. Included Study Modules

- [`architecture-scenarios.md`](./architecture-scenarios.md) — **Top 25 SAA-C03 Exam Scenario Triggers** (*"When the question says X → Think Y"*)
- [`study-plan-6-weeks.md`](./study-plan-6-weeks.md) — Practical 6-week study roadmap + AWS Free Tier hands-on labs

---

## 10. Curated Free Study Resources

### Official AWS & Community Essentials
- **Official Exam Guide:** [AWS SAA-C03 Exam Guide](https://aws.amazon.com/certification/certified-solutions-architect-associate/)
- **Official Free Training:** [AWS Skill Builder](https://skillbuilder.aws/) — includes official SAA-C03 prep modules and sample questions.
- **Core Reference Whitepaper:** [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) — the 6 pillars directly shape SAA-C03 answer keys.

### Free Zero-Login Practice Tools (FreePracticeTest.org)
- **Full SAA-C03 Practice Hub:** [AWS Solutions Architect Associate Practice Tests](https://freepracticetest.org/exams/aws-saa)
- **Full Timed Mock Simulator:** [AWS SAA-C03 Timed Mock Test](https://freepracticetest.org/exams/aws-saa/mock-test)
- **Domain Drills:** [Secure (30%)](https://freepracticetest.org/exams/aws-saa/practice/secure-architectures) · [Resilient (26%)](https://freepracticetest.org/exams/aws-saa/practice/resilient-architectures) · [High-Performing (24%)](https://freepracticetest.org/exams/aws-saa/practice/high-performing-architectures) · [Cost-Optimized (20%)](https://freepracticetest.org/exams/aws-saa/practice/cost-optimized-architectures)
- **Exam & Course Guides:** [AWS Cloud Practitioner (CLF) vs. AWS SAA Guide](https://freepracticetest.org/compare/aws-clf-vs-aws-saa) · [Best AWS SAA Courses Comparison](https://freepracticetest.org/exams/aws-saa/best-courses)

---

## Contributing

Spotted a new AWS service update or a high-yield SAA-C03 trade-off to add? PRs and issues are always welcome! Licensed under [MIT](./LICENSE).
