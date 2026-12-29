# SAP-C03 — AWS Certified Solutions Architect - Professional: Overview

Source: official exam guide, https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.html

## Exam facts

| Item | Value |
|---|---|
| Questions | 65 scored + 10 unscored (unscored not identified) |
| Types | Multiple choice (1 of 4), multiple response (2+ of 5+; all must be right) |
| Score | Scaled 100–1,000, pass at 750, compensatory |
| First day | 17 November 2026 (SAP-C02 ran until 16 November 2026) |
| Experience target | 2+ years designing and implementing on AWS, multi-account, serverless and AI-integrated designs |

## Domains and weights

| # | Domain | Weight | Notes file |
|---|---|---|---|
| 1 | Architecture Design and Implementation Built for the Cloud | 25% | [01-Domain1-Cloud-Architecture.md](01-Domain1-Cloud-Architecture.md) |
| 2 | Security, Compliance, and Governance | 25% | [02-Domain2-Security-Governance.md](02-Domain2-Security-Governance.md) |
| 3 | Cost-Optimized Architecture Design | 15% | [03-Domain3-Cost.md](03-Domain3-Cost.md) |
| 4 | Resilience, Migration, and Business Continuity | 15% | [04-Domain4-Resilience-Migration-DR.md](04-Domain4-Resilience-Migration-DR.md) |
| 5 | Operational Excellence and Automation | 20% | [05-Domain5-OpsExcellence-Automation.md](05-Domain5-OpsExcellence-Automation.md) |

Practice scenarios: [06-Practice-Scenarios.md](06-Practice-Scenarios.md)

## Out of scope for the candidate (per guide)

- In-depth knowledge of operating systems
- AI/ML model training, fine-tuning, and data science workflows
- Security incident forensics and detailed threat investigation
- Application code development and debugging

So for AI: know **how to architect around** Bedrock / SageMaker AI (access, cost, RAG, guardrails, logging, monitoring), not how to train models.

## What changed from SAP-C02 (high-yield)

From the official comparison page:

**New in-scope services:** Amazon Bedrock, Amazon Data Lifecycle Manager, Amazon MemoryDB, Amazon Security Lake, Amazon Verified Permissions, Amazon VPC Lattice, AWS Application Auto Scaling, AWS CDK, AWS Clean Rooms, AWS Cloud WAN, AWS CodeCommit, AWS Cost Categories, AWS Data Transfer Terminal, AWS Distro for OpenTelemetry (ADOT), AWS Fault Injection Service (FIS), AWS Local Zones, AWS Resilience Hub, AWS Transform, AWS Verified Access, Reserved Instances.

**Removed from the in-scope list:** all IoT services, AppStream 2.0, WorkSpaces, Elastic Transcoder, Kinesis Video Streams, the individual AI services (Comprehend, Rekognition, Textract, Lex, etc. — replaced by Bedrock and SageMaker AI as parents), CodeGuru, Lightsail, Managed Blockchain, Pinpoint, SES, Amplify, App Runner, Batch, CodeArtifact, Data Exchange, Device Farm, Health Dashboard, License Manager, Proton, Service Catalog, Wavelength.

**Explicitly out of scope** (full C03 out-of-scope list; the comparison page marks all of these as newly added except Managed Blockchain, Device Farm and GameLift): Managed Blockchain, Lightsail, RDS Custom for Oracle, Device Farm, GameLift, Comprehend Medical, Transcribe Medical, DeepComposer, DeepRacer, IVS, Elemental MediaConvert/MediaLive, Braket, Ground Station.

**New topics to study hard (mostly added in C03; the comparison page lists RCPs, SLOs, chaos engineering and ransomware protection as C02 content regrouped into C03 tasks):** generative AI integration, agents (Bedrock AgentCore), RAG, Bedrock Guardrails, post-quantum crypto (ML-DSA, ML-KEM), IPv6/dual-stack, VPC Lattice / ECS Service Connect, durable Lambda functions, multi-tenant isolation, lakehouse (Iceberg), Clean Rooms, IAM Roles Anywhere, EKS Pod Identity, RCPs, CloudWatch Application Signals SLOs, RUM / Synthetics, FIS chaos engineering, ransomware protection (Object Lock, EBS snapshot lock, Backup Vault Lock), multi-cluster container DR, Bedrock Evaluations.

## Name changes you will see in questions

| Old name | Current name |
|---|---|
| AWS Application Migration Service | **AWS Transform MGN** (renamed June 2026) |
| AWS Security Hub (posture checks) | **AWS Security Hub CSPM**; the name "AWS Security Hub" now refers to the unified risk-correlation service (GA Dec 2025) |
| Amazon SageMaker | **Amazon SageMaker AI** |
| Amazon Route 53 Application Recovery Controller | **Amazon Application Recovery Controller (ARC)** |
| AWS Fault Injection Simulator | **AWS Fault Injection Service** |
| Kinesis Data Firehose | Amazon Data Firehose |

## Service lifecycle facts that affect answers

- **AWS CodeCommit** closed to new customers July 2024, then **returned to full GA on 24 Nov 2025**. It is in scope for C03. (https://aws.amazon.com/blogs/devops/aws-codecommit-returns-to-general-availability/)
- **AWS Migration Hub and Application Discovery Service** closed to new customers 7 Nov 2025 and retire on 31 March 2027 (date from the Migration Hub docs; a December 2026 AWS blog post gives 31 January 2027); AWS points customers to **AWS Transform** for discovery, assessment and planning. (https://docs.aws.amazon.com/migrationhub/latest/ug/migrationhub-availability-change.html)
- **AWS OpsWorks** (all variants) reached end of life in 2024 (OpsWorks Stacks on 26 May 2024) and is disabled for new and existing customers. Not a valid answer for new designs.
- **AWS Snow Family** is not on the C03 in-scope list; **AWS Data Transfer Terminal** is.

## How SAP questions are written

- Long scenarios (often 150–250 words), 4–5 plausible answers. Most answers "work"; you pick the one that matches the **qualifier**: *most cost-effective*, *least operational overhead*, *fewest changes*, *highest availability*, *meets compliance*.
- Read the **last sentence first** to find the qualifier, then read the scenario for constraints (RTO/RPO, budget, Regions, existing tools, "without code changes").
- Eliminate answers that: use a retired service; need custom code when a managed feature exists; break a stated constraint; or solve a different problem.
- "Least operational overhead" → managed / serverless / native feature. "Most cost-effective" → cheapest option that still meets **every** requirement.

## Study plan (8 weeks, ~10 h/week)

| Week | Focus |
|---|---|
| 1 | Domain 2 part 1: IAM, Organizations, SCP/RCP, Control Tower, Identity Center |
| 2 | Domain 1 networking: VPC, TGW, Cloud WAN, DX, VPN, PrivateLink, Lattice, Route 53, IPv6 |
| 3 | Domain 1 compute, containers, serverless, events, edge, multi-tenant |
| 4 | Domain 1 data/storage/DB + AI/ML (Bedrock, RAG, AgentCore, SageMaker AI) |
| 5 | Domain 2 part 2: KMS, PQC, CloudHSM, logging, Security Lake, compliance, Guardrails |
| 6 | Domain 4: migration (7Rs, Transform, MGN, DMS, DataSync), DR, ARC, Backup, FIS |
| 7 | Domain 3 cost + Domain 5 IaC, CI/CD, observability, automation |
| 8 | Practice exams, review weak areas, re-read decision tables |

## Sources

Checked against public documentation on 29 December 2026.

- SAP-C03 exam guide: https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.html
- SAP-C02 vs SAP-C03 comparison: https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/sap-03-comparison.html
- SAP-C03 in-scope and out-of-scope services: https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/sap-03-in-scope-services.html
- AWS Transform MGN rename: https://aws.amazon.com/about-aws/whats-new/2026/06/aws-transform-mgn-rebrand/
- AWS Security Hub GA: https://aws.amazon.com/about-aws/whats-new/2025/12/security-hub-near-real-time-risk-analytics/
- SageMaker renamed SageMaker AI: https://aws.amazon.com/blogs/aws/introducing-the-next-generation-of-amazon-sagemaker-the-center-for-all-your-data-analytics-and-ai/
- Amazon Application Recovery Controller: https://docs.aws.amazon.com/r53recovery/latest/dg/what-is-route53-recovery.html
- AWS Fault Injection Service: https://docs.aws.amazon.com/fis/latest/userguide/what-is.html
- Amazon Data Firehose rename: https://aws.amazon.com/about-aws/whats-new/2024/02/amazon-data-firehose-formerly-kinesis-data-firehose/
- CodeCommit returns to GA: https://aws.amazon.com/blogs/devops/aws-codecommit-returns-to-general-availability/
- Migration Hub availability change: https://docs.aws.amazon.com/migrationhub/latest/ug/migrationhub-availability-change.html
- Application Discovery Service availability change: https://docs.aws.amazon.com/application-discovery/latest/userguide/application-discovery-service-availability-change.html
- Moving from Migration Hub and ADS to AWS Transform: https://aws.amazon.com/blogs/migration-and-modernization/moving-from-aws-migration-hub-and-aws-application-discovery-service-to-aws-transform/
- OpsWorks Stacks end of life: https://aws.amazon.com/blogs/mt/category/management-tools/aws-ops-works/
- OpsWorks services disabled: https://docs.aws.amazon.com/sdk-for-sap-abap/v1/api/latest/owc/index.html
