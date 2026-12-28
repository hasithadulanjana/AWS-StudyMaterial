# DOP-C02 — AWS Certified DevOps Engineer - Professional: Overview

Source: official exam guide, https://docs.aws.amazon.com/aws-certification/latest/devops-engineer-professional-02/devops-engineer-professional-02.html

## Exam facts

| Item | Value |
|---|---|
| Questions | 65 scored + 10 unscored |
| Types | Multiple choice, multiple response |
| Duration | 180 minutes |
| Score | Scaled 100–1,000, pass at 750, compensatory |
| Target | 2+ years provisioning, operating and managing AWS environments; SDLC and scripting experience |

## Domains and weights

| # | Domain | Weight | Notes file |
|---|---|---|---|
| 1 | SDLC Automation | 22% | [01-Domain1-SDLC-Automation.md](01-Domain1-SDLC-Automation.md) |
| 2 | Configuration Management and IaC | 17% | [02-Domain2-Config-Mgmt-IaC.md](02-Domain2-Config-Mgmt-IaC.md) |
| 3 | Resilient Cloud Solutions | 15% | [03-Domain3-Resilience.md](03-Domain3-Resilience.md) |
| 4 | Monitoring and Logging | 15% | [04-Domain4-Monitoring-Logging.md](04-Domain4-Monitoring-Logging.md) |
| 5 | Incident and Event Response | 14% | [05-Domain5-Incident-Event-Response.md](05-Domain5-Incident-Event-Response.md) |
| 6 | Security and Compliance | 17% | [06-Domain6-Security-Compliance.md](06-Domain6-Security-Compliance.md) |

Practice scenarios: [07-Practice-Scenarios.md](07-Practice-Scenarios.md)

## Out of scope (per guide)

- Advanced networking (routing algorithms, failover techniques)
- Deep security recommendations for developers
- Designing, querying and optimizing databases
- Full-stack application code

## In-scope services that are retired or changed — how to treat them

The DOP-C02 in-scope list still names some services whose status changed after the guide was written:

| Service | Status | Exam approach |
|---|---|---|
| **AWS OpsWorks** (Stacks, Chef Automate, Puppet Enterprise) | End of life May 2024 | Know what it was (Chef/Puppet configuration management, lifecycle events). For new designs pick **Systems Manager State Manager / Automation** |
| **AWS CodeStar** | Discontinued July 2024 | Don't choose it; use CodePipeline + CodeBuild + CodeConnections |
| **AWS CodeCommit** | Closed to new customers July 2024, **returned to GA 24 Nov 2025** | Valid answer again; questions may also use GitHub via **CodeConnections** (formerly CodeStar Connections) |
| **Amazon CodeGuru Reviewer** | AWS announced an availability change (no longer open to new customers); check the service docs for exact dates | Prefer **Amazon Inspector code security** / Amazon Q Developer for code scanning in new designs |
| **AWS Proton** | AWS announced its discontinuation; check the Proton docs for the end-of-support date | Know concept (platform templates); prefer CDK/Service Catalog patterns |
| **AWS Fault Injection Simulator** | Renamed **AWS Fault Injection Service** | Same service |
| **Amazon Kinesis Data Firehose** | Renamed **Amazon Data Firehose** | Same service |
| **Security Hub** | Posture checks are now **Security Hub CSPM**; "AWS Security Hub" is the unified risk service (Dec 2025) | Findings aggregation/standards questions → Security Hub (CSPM) |
| **AWS Application Migration Service** | Renamed **AWS Transform MGN** | Rarely on DOP |

Exam questions are usually written against the guide's era, so expect OpsWorks/CodeCommit/CodeGuru names to appear. When a retired service and a current service both satisfy the scenario, prefer the current one.

## How DOP questions are written

- Scenario + "MOST operationally efficient", "LEAST amount of effort", "with minimal downtime", "automatically". The answer is nearly always the **most automated, native** option: EventBridge + SSM Automation instead of a cron script; CodeDeploy alarms instead of manual rollback; Config remediation instead of Lambda polling.
- Troubleshooting questions give an error string (e.g., CodeDeploy `ApplicationStop` failure, CFN `UPDATE_ROLLBACK_FAILED`, ECS tasks stuck PENDING). Know the root cause per error.
- Watch for **ordering** and **naming** details: CodeDeploy hooks order, buildspec phases, appspec file location, `cfn-signal` count/timeout, lifecycle hook default timeout.

## Study plan (6 weeks, ~10 h/week)

| Week | Focus |
|---|---|
| 1 | Domain 1: CodePipeline, CodeBuild, CodeDeploy (EC2/ECS/Lambda), artifacts (CodeArtifact/ECR/S3), Image Builder |
| 2 | Domain 1 cont.: Elastic Beanstalk deployments, ECS/EKS deployments, Lambda aliases, testing strategies |
| 3 | Domain 2: CloudFormation deep dive, StackSets, CDK, SAM, Service Catalog, Organizations/Control Tower, Systems Manager |
| 4 | Domains 3 & 5: ASG (lifecycle hooks, instance refresh, warm pools), multi-AZ/Region data, DR, EventBridge, troubleshooting |
| 5 | Domains 4 & 6: CloudWatch (agent, metric filters, subscriptions, Logs Insights, anomaly detection), X-Ray, IAM at scale, GuardDuty, Inspector, Macie, Config |
| 6 | Practice exams, review error-string troubleshooting table, labs |

## Most-tested topics (by experience of the blueprint)

1. CodeDeploy deployment configs, hooks, rollbacks, agent issues
2. CloudFormation: helper scripts, CreationPolicy/UpdatePolicy, custom resources, StackSets, drift, change sets, rollback failure recovery
3. Cross-account CodePipeline with KMS
4. ASG lifecycle hooks + EventBridge + SSM
5. Config rules + SSM Automation remediation
6. CloudWatch Logs subscription filters to central account / OpenSearch
7. EventBridge patterns to automate responses (GuardDuty, Health, CodePipeline state changes)
8. Systems Manager Patch Manager, State Manager, Parameter Store, Session Manager
9. Elastic Beanstalk deployment policies
10. Lambda aliases + CodeDeploy canary; ECS blue/green
