# SAP-C03 Practice Scenarios

Original practice questions written in SAP style. Answer before reading the explanation. These are not real exam questions.

---

### Q1 (Domain 1) — Ordered processing
An order platform publishes order events. Each order's events (created, paid, shipped) must be processed in order and exactly once, while different orders should be processed in parallel. Throughput is ~2,000 events/s. Which design meets the requirements with the LEAST operational overhead?

A. Kinesis Data Streams with order ID as partition key and a Lambda consumer
B. SQS FIFO queue with high-throughput mode, message group ID = order ID, deduplication ID = event ID, Lambda consumer
C. SNS standard topic fanning out to SQS standard queues
D. EventBridge custom bus with a rule to Lambda

<details><summary>Answer</summary>

**B.** FIFO guarantees ordering per message group and deduplicates; many group IDs allow parallelism; high-throughput mode covers 2,000 msg/s. A gives ordering but at-least-once delivery (duplicates on retries) so you'd need idempotency code. C and D don't order.
</details>

---

### Q2 (Domain 1) — Many VPCs, overlapping CIDRs
A company acquired three businesses. Each has dozens of VPCs across many accounts with overlapping CIDRs. Microservices in different VPCs must call each other over HTTPS with IAM-based authorization. The networking team wants to avoid re-IPing. What should the architect recommend?

A. Transit Gateway with route tables per business
B. VPC peering mesh with NAT instances
C. Amazon VPC Lattice service network shared through AWS RAM with auth policies
D. Site-to-Site VPN between VPCs

<details><summary>Answer</summary>

**C.** VPC Lattice works across VPCs and accounts with overlapping CIDRs and supports IAM auth policies. VPC peering can't connect overlapping CIDRs. Transit Gateway doesn't route between overlapping CIDRs unless you add NAT (private NAT gateways, or TGW 1:1 NAT, added October 2026), which means NAT mappings for each overlapping VPC and still gives no IAM authorization.
</details>

---

### Q3 (Domain 1) — Hybrid DNS at scale
200 accounts use VPCs that must resolve `corp.example.com` (on-prem). On-prem servers must resolve private hosted zones in AWS. Which combination is MOST operationally efficient? (Choose two.)

A. Route 53 Resolver outbound endpoint in a shared services VPC with forwarding rules shared via AWS RAM (or Route 53 Profiles)
B. Run BIND servers on EC2 in each VPC
C. Route 53 Resolver inbound endpoint in the shared services VPC; on-prem DNS conditionally forwards AWS domains to it
D. Associate every private hosted zone with the on-prem network
E. Set DHCP options in each VPC to point to on-prem DNS

<details><summary>Answer</summary>

**A and C.** Centralized endpoints + RAM-shared rules is the AWS-recommended pattern. D isn't possible; E breaks AWS private DNS resolution.
</details>

---

### Q4 (Domain 1/2) — RAG with per-department access
An enterprise wants a chatbot over HR, finance and engineering documents in S3. Employees must only get answers from documents their department is allowed to see. Least effort?

A. Fine-tune a model per department
B. Bedrock Knowledge Base with metadata files tagging each document's department; apply metadata filters at query time based on the user's department claim
C. Store documents in DynamoDB and scan per request
D. One SageMaker AI endpoint per department

<details><summary>Answer</summary>

**B.** Knowledge Bases support metadata filtering; the app passes the department (from the identity token) as a filter. Fine-tuning doesn't enforce access control.
</details>

---

### Q5 (Domain 2) — Data perimeter
Security requires that S3 buckets and KMS keys in all accounts can never be accessed by principals outside the organization, even if a developer writes a permissive bucket policy. What should they implement?

A. SCP denying `s3:*` for principals outside the org
B. Resource control policy (RCP) that denies access to S3 and KMS when `aws:PrincipalOrgID` isn't the org ID (with exceptions for AWS service principals)
C. IAM Access Analyzer alerts only
D. S3 Block Public Access only

<details><summary>Answer</summary>

**B.** SCPs only restrict principals **inside** the org; RCPs restrict access to **resources** regardless of the caller. C is detective; D only blocks public access, not specific external accounts.
</details>

---

### Q6 (Domain 2) — Third-party access
A SaaS monitoring vendor needs read access to CloudWatch in 50 customer accounts. How should access be granted securely?

A. IAM users with access keys sent to the vendor
B. Cross-account IAM role trusting the vendor's AWS account, with an `sts:ExternalId` condition unique to the customer, and read-only permissions
C. Share root credentials
D. Resource policy on CloudWatch

<details><summary>Answer</summary>

**B.** External ID prevents the confused-deputy problem.
</details>

---

### Q7 (Domain 2) — PQC
A bank stores documents that must remain confidential for 25 years and signs firmware that ships to devices with a 15-year lifespan. What should the architect recommend first? (Choose two.)

A. Use hybrid post-quantum TLS (ML-KEM) for connections to AWS endpoints and PQ-capable TLS policies on load balancers
B. Replace AES-256 KMS keys with RSA-4096 keys
C. Create ML-DSA keys in AWS KMS for firmware signing
D. Disable TLS 1.3
E. Move all data to CloudHSM

<details><summary>Answer</summary>

**A and C.** Protect data in transit against harvest-now-decrypt-later, and move long-lived signatures to ML-DSA. AES-256 symmetric encryption is already considered quantum-resistant.
</details>

---

### Q8 (Domain 3) — Network cost
A data processing app in private subnets reads 40 TB/month from S3 through a NAT gateway. Costs are high. Cheapest fix?

<details><summary>Answer</summary>

Add an **S3 gateway VPC endpoint** and route the private subnets' S3 traffic through it. Gateway endpoints are free and avoid NAT per-GB processing.
</details>

---

### Q9 (Domain 3) — Commitment choice
A company runs steady EC2 workloads today but plans to move 60% to Fargate and Lambda over the next two years. They also have a steady $20/hour mix of RDS and DynamoDB spend and might migrate RDS MySQL to Aurora PostgreSQL. Which commitments maximize savings with flexibility? (Choose two.)

A. 3-year Standard RIs for current EC2
B. Compute Savings Plans
C. Database Savings Plans
D. RDS reserved instances for current MySQL instances
E. EC2 Instance Savings Plans

<details><summary>Answer</summary>

**B and C.** Compute SPs cover EC2, Fargate and Lambda. Database SPs apply across engines and services. RIs/Instance SPs lock to families/engines.
</details>

---

### Q10 (Domain 3) — Chargeback
Five teams share one EKS cluster and one networking account. Finance wants monthly chargeback per team. What should be implemented? (Choose two.)

A. Split cost allocation data for EKS with team labels/tags
B. AWS Cost Categories with split charge rules to distribute networking account cost
C. Separate clusters per team
D. Manual spreadsheets from Cost Explorer
E. CloudWatch billing alarms

<details><summary>Answer</summary>

**A and B.**
</details>

---

### Q11 (Domain 4) — DR choice
A legacy Windows app on 40 on-prem servers needs RPO < 1 minute and RTO < 30 minutes in AWS, with minimal ongoing cost and no app changes. Recommend:

<details><summary>Answer</summary>

**AWS Elastic Disaster Recovery** — continuous block-level replication to a low-cost staging area, recovery instances launched on demand, drills without disruption.
</details>

---

### Q12 (Domain 4) — Multi-Region failover orchestration
A payments app in two Regions uses Aurora Global Database, ECS services and Route 53. Failover must be a repeatable, auditable, multi-step process (scale ECS in standby, promote Aurora, shift DNS, wait for manual approval at one step) that doesn't depend on the impaired Region. Which service fits best?

<details><summary>Answer</summary>

**Amazon Application Recovery Controller (ARC) Region switch** plans: execution blocks for ECS scaling, Aurora Global Database promotion, Route 53 changes and manual approval; plans are replicated to each Region.
</details>

---

### Q13 (Domain 4) — Ransomware
The CISO wants backups that no one, including an attacker with administrator access in the workload account, can delete before 35 days. Which is BEST?

A. AWS Backup with cross-account copy to a dedicated backup account and Backup Vault Lock in compliance mode
B. Manual EBS snapshots with tags
C. S3 versioning only
D. IAM deny policy in the workload account

<details><summary>Answer</summary>

**A.** Compliance-mode Vault Lock is immutable after the cooling-off period, and a separate account removes the workload admin's reach. (A logically air-gapped vault is another strong option.)
</details>

---

### Q14 (Domain 4) — Migration
A company must migrate a 6 TB Oracle database to Aurora PostgreSQL with less than 15 minutes of downtime.

<details><summary>Answer</summary>

Convert schema with **DMS Schema Conversion** (or SCT), then **DMS full load + CDC**; validate; cut over when CDC lag is near zero.
</details>

---

### Q15 (Domain 5) — Policy as code
Developers deploy with CloudFormation in 100 accounts. Security wants to **block** creation of unencrypted EBS volumes and security groups open to 0.0.0.0/0 on port 22 **before** resources are created, without changing developer pipelines. Which?

A. AWS Config rules with auto remediation
B. CloudFormation Hooks (Guard rules) deployed org-wide via StackSets / Control Tower proactive controls
C. CloudTrail alerts
D. Trusted Advisor

<details><summary>Answer</summary>

**B.** Hooks evaluate before provisioning; Config is detective (after creation).
</details>

---

### Q16 (Domain 5) — Cross-account pipeline
A CodePipeline in a tooling account fails to deploy to the prod account with an S3 AccessDenied on the artifact bucket. The bucket uses default `aws/s3` encryption. Fix?

<details><summary>Answer</summary>

Use a **customer managed KMS key** for the artifact bucket and allow the prod account's deployment roles in the key policy and bucket policy. AWS managed keys can't be used cross-account.
</details>

---

### Q17 (Domain 5) — SLOs
Leadership wants a 99.9% monthly availability objective for the checkout API on EKS, with alerts when the error budget is burning too fast. Least effort?

<details><summary>Answer</summary>

Enable **CloudWatch Application Signals** (ADOT auto-instrumentation via the CloudWatch Observability add-on), create an **SLO** on the checkout operation, and configure **burn-rate alarms**.
</details>

---

### Q18 (Domain 2/5) — AI governance
A company wants every Bedrock call in all accounts to use an approved guardrail, be logged centrally, and only use approved models in EU Regions. (Choose three.)

A. SCP denying `bedrock:InvokeModel*` unless the model ARN is in the approved list and Region is EU
B. IAM condition `bedrock:GuardrailIdentifier` requiring the approved guardrail (or org-level guardrail enforcement)
C. Enable Bedrock model invocation logging to CloudWatch Logs/S3 and centralize
D. Turn off CloudTrail for Bedrock to reduce cost
E. Use global cross-Region inference profiles

<details><summary>Answer</summary>

**A, B, C.** E would route outside the EU; use EU geographic inference profiles instead.
</details>

## Sources

Checked against public documentation on 29 December 2026.

- SQS high throughput FIFO: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/high-throughput-fifo.html
- VPC Lattice with overlapping CIDRs: https://aws.amazon.com/blogs/containers/application-networking-with-amazon-vpc-lattice-and-amazon-eks/
- VPC peering limitations: https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html
- Transit Gateway VPC attachments: https://docs.aws.amazon.com/vpc/latest/tgw/tgw-vpc-attachments.html
- Transit Gateway and Cloud WAN 1:1 NAT launch: https://aws.amazon.com/about-aws/whats-new/2026/10/aws-transit-gateway-cloud-wan-1-1-nat/
- Transit Gateway 1:1 NAT: https://docs.aws.amazon.com/vpc/latest/tgw/tgw-nat.html
- Private NAT gateway for overlapping CIDRs: https://docs.aws.amazon.com/whitepapers/latest/building-scalable-secure-multi-vpc-network-infrastructure/private-nat-gateway.html
- Knowledge Bases metadata filtering for access control: https://aws.amazon.com/blogs/machine-learning/access-control-for-vector-stores-using-metadata-filtering-with-knowledge-bases-for-amazon-bedrock/
- Resource control policies: https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html
- KMS ML-DSA: https://aws.amazon.com/about-aws/whats-new/2025/06/aws-kms-post-quantum-ml-dsa-digital-signatures/
- ALB/NLB post-quantum TLS: https://aws.amazon.com/about-aws/whats-new/2025/11/network-load-balancers-post-quantum-key-exchange-tls/
- Gateway endpoints pricing: https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html
- Database Savings Plans launch: https://aws.amazon.com/about-aws/whats-new/2025/12/database-savings-plans-savings/
- Savings Plans FAQs: https://aws.amazon.com/savingsplans/faqs/
- Split cost allocation data for EKS: https://docs.aws.amazon.com/cur/latest/userguide/split-cost-allocation-data-kubernetes-labels.html
- ARC Region switch execution blocks: https://docs.aws.amazon.com/r53recovery/latest/dg/working-with-rs-execution-blocks.html
- ARC Region switch launch: https://aws.amazon.com/about-aws/whats-new/2025/08/amazon-application-recovery/
- AWS Backup Vault Lock: https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html
- DMS Schema Conversion: https://aws.amazon.com/about-aws/whats-new/2026/03/aws-dms-schema-conversion-with-genai/
- CloudFormation Hooks: https://docs.aws.amazon.com/cloudformation-cli/latest/hooks-userguide/what-is-cloudformation-hooks.html
- CodePipeline cross-account pipelines: https://docs.aws.amazon.com/codepipeline/latest/userguide/pipelines-create-cross-account.html
- Application Signals SLOs: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-ServiceLevelObjectives.html
- Application Signals in the CloudWatch Observability add-on: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/eks-observability-addon-application-signals.html
- Bedrock guardrail IAM condition key: https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-permissions-id.html
- Bedrock Guardrails organization enforcement: https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-enforcements.html
- Bedrock cross-Region inference: https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html
