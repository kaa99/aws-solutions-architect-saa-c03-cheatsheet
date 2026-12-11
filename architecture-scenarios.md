# Top 25 AWS SAA-C03 Exam Scenario Triggers ("When You Read X → Think Y")

SAA-C03 questions follow recognizable architectural patterns. Use this quick lookup to spot the exact AWS service that satisfies the question's hidden constraint (*cost*, *operational overhead*, *latency*, or *compliance*).

| # | When the Scenario Says... | Think Immediately... |
| :---: | :--- | :--- |
| **1** | *"Private EC2 instances download massive files from S3, and NAT Gateway costs are skyrocketing"* | **S3 Gateway VPC Endpoint** (100% free — bypasses NAT Gateway) |
| **2** | *"Access patterns on S3 objects are unknown or change unpredictably"* | **S3 Intelligent-Tiering** |
| **3** | *"Prevent any user — including the root user — from deleting compliance files in S3 for 7 years"* | **S3 Object Lock in Compliance Mode** (with S3 Versioning enabled) |
| **4** | *"Serve S3 static assets through CloudFront only; block direct public S3 URL access"* | **CloudFront Origin Access Control (OAC)** + S3 bucket policy (disable public access) |
| **5** | *"Multiple Linux EC2 instances across AZs need a shared POSIX file system"* | **Amazon EFS** (Multi-AZ mount targets) |
| **6** | *"Multiple Windows EC2 servers need shared SMB storage joined to Active Directory"* | **Amazon FSx for Windows File Server** |
| **7** | *"Need to automatically rotate RDS database credentials every 30 days with minimal code"* | **AWS Secrets Manager** |
| **8** | *"Need to block a specific abusive IP address range from hitting a VPC subnet"* | **Network ACL (NACL) Explicit Deny rule** (Security Groups cannot deny) |
| **9** | *"Need to stop SQL injection or XSS attacks on a web app behind an ALB or CloudFront"* | **AWS WAF** |
| **10** | *"Database handles heavy read traffic from reporting dashboards causing primary CPU spikes"* | **RDS Read Replica** (or **ElastiCache** if identical queries repeat frequently) — *not* Multi-AZ alone! |
| **11** | *"Need automatic database failover to another AZ with zero manual intervention"* | **RDS Multi-AZ** (synchronous standby replica, automatic DNS flip) |
| **12** | *"Global application needs active-active multi-region writes with single-digit ms latency"* | **DynamoDB Global Tables** |
| **13** | *"Order-processing pipeline must guarantee strict order and never process duplicate orders"* | **Amazon SQS FIFO Queue** |
| **14** | *"One uploaded photo must trigger 3 independent downstream tasks (resize, watermark, metadata)"* | **SNS Topic → Fan-out to 3 SQS Queues** (or EventBridge rules) |
| **15** | *"Run ad-hoc SQL queries on terabytes of JSON/Parquet logs in S3 with zero server management"* | **Amazon Athena** (+ **AWS Glue Data Catalog**; convert to Parquet + partition to cut cost) |
| **16** | *"Stream real-time clickstream logs directly into S3/Redshift with zero shard management"* | **Amazon Data Firehose** |
| **17** | *"Batch compute jobs are fault-tolerant, stateless, and can be interrupted to save up to 90%"* | **EC2 Spot Instances** (in an Auto Scaling Group with mixed instances / capacity-optimized allocation) |
| **18** | *"Legacy TCP/UDP gaming or VoIP app needs 2 static global IPs and instant regional failover"* | **AWS Global Accelerator** |
| **19** | *"Connect 40 VPCs across multiple accounts plus an on-premises data center without complex peering"* | **AWS Transit Gateway** |
| **20** | *"Dedicated 10 Gbps private link to on-prem that MUST be encrypted in transit"* | **AWS Direct Connect + Site-to-Site VPN** (or Direct Connect MACsec) |
| **21** | *"Compliance mandates single-tenant FIPS 140-2/3 Level 3 dedicated cryptographic hardware"* | **AWS CloudHSM** (not KMS) |
| **22** | *"Automatically discover unencrypted SSNs / credit card PII accidentally uploaded to S3"* | **Amazon Macie** |
| **23** | *"Restrict all member accounts in AWS Organizations from launching EC2 outside `us-east-1`"* | **Service Control Policy (SCP)** attached to an Organizational Unit (OU) |
| **24** | *"Need a serverless workflow with retries, conditional branches, and human approval steps"* | **AWS Step Functions** |
| **25** | *"Migrate an on-premises Oracle DB to Amazon Aurora PostgreSQL with minimal downtime"* | **AWS SCT** (schema conversion) + **AWS DMS** (full load + ongoing CDC replication) |

---

Ready to test these patterns under exam pressure? Try the [Free AWS SAA-C03 Mock Test](https://freepracticetest.org/exams/aws-saa/mock-test) or drill individual domains on [FreePracticeTest.org](https://freepracticetest.org/exams/aws-saa).
