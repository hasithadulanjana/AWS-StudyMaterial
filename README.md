# AWS Professional Certification Study Material

Two separate AWS study sets, written against the official AWS exam guides (docs.aws.amazon.com/aws-certification) and current AWS documentation and announcements.

| Folder | Exam | Status when written |
|---|---|---|
| [SAP-C03/](SAP-C03/00-Overview.md) | AWS Certified Solutions Architect - Professional (SAP-C03) | Live from **17 Nov 2026**. SAP-C02 was available until 16 Nov 2026 |
| [DOP-C02/](DOP-C02/00-Overview.md) | AWS Certified DevOps Engineer - Professional (DOP-C02) | Current version. No DOP-C03 is listed on the AWS Certification "coming soon" page (checked 29 Dec 2026) |

Both exams have 65 scored and 10 unscored questions (multiple choice and multiple response), a scaled score of 100–1,000, a pass mark of 750, and compensatory scoring: you pass on the overall score, not per domain.

## Claude (Anthropic) certifications

[Claude/](Claude/README.md) has an overview of all five Claude exams, a [shared platform reference](Claude/00-Platform-Reference.md), and detailed notes (`Notes.md`) plus shorts for each exam. Shorts:
[CCAO-F](Claude/CCAO-F/Shorts.md) (Associate) · [CCDV-F](Claude/CCDV-F/Shorts.md) (Developer Foundations) · [CCDV-P](Claude/CCDV-P/Shorts.md) (Developer Professional) · [CCAR-F](Claude/CCAR-F/Shorts.md) (Architect Foundations) · [CCAR-P](Claude/CCAR-P/Shorts.md) (Architect Professional)

## SAP-C03 files

| File | Content |
|---|---|
| [00-Overview.md](SAP-C03/00-Overview.md) | Exam facts, domain weights, C02 → C03 changes, renamed and retired services, study plan |
| [01-Domain1-Cloud-Architecture.md](SAP-C03/01-Domain1-Cloud-Architecture.md) | Event-driven design, workflows, containers, service mesh, ingress, edge, multi-tenant, AI/ML (Bedrock, AgentCore, RAG, SageMaker AI), hybrid, networking, IPv6, data/storage/DB (25%) |
| [02-Domain2-Security-Governance.md](SAP-C03/02-Domain2-Security-Governance.md) | Identity, federation, data perimeter, KMS, PQC, CloudHSM, Organizations, Control Tower, SCP/RCP, logging, compliance, Bedrock Guardrails (25%) |
| [03-Domain3-Cost.md](SAP-C03/03-Domain3-Cost.md) | Purchase options incl. Database Savings Plans, data transfer, cost allocation, storage and DB cost, AI cost, observability cost (15%) |
| [04-Domain4-Resilience-Migration-DR.md](SAP-C03/04-Domain4-Resilience-Migration-DR.md) | 7Rs, AWS Transform / Transform MGN, DMS, DR strategies, DRS, ARC Region switch, AWS Backup, ransomware protection, FIS (15%) |
| [05-Domain5-OpsExcellence-Automation.md](SAP-C03/05-Domain5-OpsExcellence-Automation.md) | IaC, policy as code, CI/CD and DevSecOps, Bedrock Evaluations, observability, SLOs, safe automation (20%) |
| [06-Practice-Scenarios.md](SAP-C03/06-Practice-Scenarios.md) | 18 practice scenarios with answers |

## DOP-C02 files

| File | Content |
|---|---|
| [00-Overview.md](DOP-C02/00-Overview.md) | Exam facts, domain weights, retired in-scope services, study plan |
| [01-Domain1-SDLC-Automation.md](DOP-C02/01-Domain1-SDLC-Automation.md) | CodePipeline, CodeBuild, CodeDeploy, CodeArtifact, ECR, Image Builder, Beanstalk, Lambda/ECS/EKS deployments (22%) |
| [02-Domain2-Config-Mgmt-IaC.md](DOP-C02/02-Domain2-Config-Mgmt-IaC.md) | CloudFormation deep dive, StackSets, CDK, SAM, Service Catalog, multi-account automation, Systems Manager (17%) |
| [03-Domain3-Resilience.md](DOP-C02/03-Domain3-Resilience.md) | HA, cross-Region features, Auto Scaling deep dive, DR and recovery testing (15%) |
| [04-Domain4-Monitoring-Logging.md](DOP-C02/04-Domain4-Monitoring-Logging.md) | CloudWatch metrics/logs/agent/alarms, X-Ray, CloudTrail, Config, event-driven monitoring (15%) |
| [05-Domain5-Incident-Event-Response.md](DOP-C02/05-Domain5-Incident-Event-Response.md) | Event sources and patterns, remediation, troubleshooting tables by error (14%) |
| [06-Domain6-Security-Compliance.md](DOP-C02/06-Domain6-Security-Compliance.md) | IAM at scale, boundaries, ABAC, rotation, network/data security, GuardDuty, Inspector, Macie, auditing (17%) |
| [07-Practice-Scenarios.md](DOP-C02/07-Practice-Scenarios.md) | 20 practice scenarios with answers |

## Official sources (re-check before your exam)

Checked against public documentation on 29 December 2026.

- SAP-C03 exam guide: https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.html
- SAP-C03 PDF: https://docs.aws.amazon.com/pdfs/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.pdf
- SAP-C02 vs SAP-C03 comparison: https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/sap-03-comparison.html
- SAP-C03 in-scope and out-of-scope services: https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/sap-03-in-scope-services.html
- DOP-C02 exam guide: https://docs.aws.amazon.com/aws-certification/latest/devops-engineer-professional-02/devops-engineer-professional-02.html
- Upcoming exam changes: https://aws.amazon.com/certification/coming-soon/

## Suggested order

Take **DOP-C02 first**. Its CI/CD, IaC, observability and automation content covers most of SAP-C03 Domain 5 (20%). SAP-C03 then adds breadth: networking, AI/ML, data, migration and cost.

## Quick revision (shorts)

- [SAP-C03/Shorts.md](SAP-C03/Shorts.md): every SAP-C03 domain as "if you see X → think Y" lines
- [DOP-C02/Shorts.md](DOP-C02/Shorts.md): every DOP-C02 domain plus hook orders and an error → cause table

Use the shorts for daily review and in the last week before the exam. Go back to the full notes for anything you can't explain.

## How to use each set

1. Read a domain file, including its decision table.
2. Open the AWS docs for any row you can't explain from memory.
3. Do the labs at the end of each domain in a sandbox account, and clean up afterwards.
4. Answer the practice scenarios before reading the answers.
5. Finish with the official AWS Skill Builder practice exam for that exam version.

## Caveats

- Quotas, prices and discount percentages change. Treat the numbers here as orientation and confirm them in the service docs.
- Services launched or renamed recently (for example Lambda durable functions, Database Savings Plans, ARC Region switch, AWS Transform MGN, Security Hub CSPM) are marked with sources in the notes.
