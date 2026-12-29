# SAP-C03 Domain 4 — Resilience, Migration, and Business Continuity (15%)

Exam guide tasks: 4.1 migration strategies with AWS frameworks, 4.2 disaster recovery architectures, 4.3 business continuity and resiliency.

---

## Task 4.1 — Design migration strategies by using AWS frameworks

### Migration phases (AWS Migration Acceleration Program / prescriptive guidance)

1. **Assess** — business case, TCO, Migration Readiness Assessment (MRA), portfolio discovery.
2. **Mobilize** — landing zone, migration plan, wave planning, skills, pilot migrations.
3. **Migrate and modernize** — execute waves, cut over, optimize.

### 4.1.1 Discovery and portfolio assessment

- **AWS Transform** (agentic AI service) now covers **discovery, assessment, business case, dependency mapping, wave planning** and execution for VMware, Windows/.NET, mainframe and server migrations. AWS positions it as the replacement for **Migration Hub** and **Application Discovery Service (ADS)**, which closed to new customers on 7 Nov 2025 and retire on 31 March 2027 (https://docs.aws.amazon.com/migrationhub/latest/ug/migrationhub-availability-change.html).
- Inputs: RVTools / vCenter exports, CMDB exports, agent-based or agentless collectors, network connection data for **dependency mapping**.
- **Migration Evaluator**: TCO/business case from on-prem utilization data (right-sized EC2 + licensing recommendations).
- **Wave planning**: group applications with their dependencies (shared DBs, chatty services) into the same wave; start with low-risk, low-dependency apps; schedule by business blackout windows.

### The 7 Rs

| Strategy | What | Typical AWS tools | Pick when |
|---|---|---|---|
| **Retire** | Decommission | — | App unused/duplicated |
| **Retain** | Keep on-prem (for now) | — | Recent upgrade, compliance, too complex, mainframe not ready |
| **Rehost** (lift and shift) | Move as-is to EC2 | **AWS Transform MGN**, AWS Transform | Fast, large-scale, deadline (DC exit) |
| **Relocate** | Move hypervisor-level to AWS | **VMware Cloud on AWS**, **Amazon Elastic VMware Service (EVS)** | Keep VMware tooling, fastest for VMware estates |
| **Repurchase** (drop and shop) | Move to SaaS | Marketplace | CRM/HR/email moving to SaaS |
| **Replatform** (lift, tinker and shift) | Small optimizations, no core change | RDS/Aurora, Elastic Beanstalk, ECS/Fargate, AWS Transform containerization (App2Container is closed to new customers) | Reduce ops (managed DB) without rewrite |
| **Refactor / re-architect** | Rebuild cloud-native | Lambda, ECS/EKS, DynamoDB, Step Functions, AWS Transform for .NET/mainframe | Agility, scale, features that the current design can't support |

### 4.1.2 Rehosting

- **AWS Transform MGN** (formerly AWS Application Migration Service; renamed 8 June 2026 — https://docs.aws.amazon.com/mgn/latest/ug/General-Questions-FAQ.html):
  - Install the **replication agent** on source servers (physical, VMware, Hyper-V, other clouds); the MGN connector installs it at scale. Agentless vCenter replication is closed to new deployments and ends on 15 Dec 2027.
  - **Continuous block-level replication** to a lightweight **staging area** subnet (replication servers, low-cost EBS) in your account.
  - **Launch templates** (instance type rightsizing, subnets, SGs, licensing BYOL), **post-launch actions** (SSM documents: install agents, convert, CloudWatch), **test launches** before cutover (non-disruptive), then **cutover** with minutes of downtime.
  - Replication over internet or DX/VPN; encrypted in transit; data replicated into your account.
  - Supports Windows and Linux; also used for cross-Region/AZ moves of EC2.
- **AWS Transform** uses MGN replication technology to rehost servers at scale with agentic orchestration across accounts.

### 4.1.3 Database and data migration

**AWS DMS**
- Replication instance (or **DMS Serverless**) with source/target **endpoints**; migration types: **full load**, **full load + CDC**, **CDC only**. Minimal downtime by running CDC until cutover.
- Homogeneous (Oracle → RDS Oracle; MySQL → Aurora MySQL): DMS or native tools (**DMS homogeneous data migrations** use native tools managed by DMS, e.g., `pg_dump`/`pg_restore` for PostgreSQL and `mydumper`/`myloader` for MySQL).
- Heterogeneous (Oracle → Aurora PostgreSQL; SQL Server → Aurora MySQL): convert schema first with **DMS Schema Conversion** (managed, in console, recommended by AWS, with generative AI assistance for complex objects) or the legacy **AWS SCT** desktop tool, then DMS for data. SCT also assesses migration complexity and can extract from data warehouses (Teradata, Netezza, Oracle DW → Redshift) with **data extraction agents**.
- DMS validation (row comparison), table mappings/transformations, LOB settings, **Multi-AZ replication instance** for HA, targets including S3 (data lake), Kinesis, DynamoDB, OpenSearch, Redshift, DocumentDB, Neptune.
- Big datasets over slow links: initial load offline (backup restore / Data Transfer Terminal / native backup to S3 e.g. SQL Server `.bak` or MySQL Percona XtraBackup to Aurora), then DMS CDC.

**Data migration**

| Need | Tool |
|---|---|
| Online transfer NFS/SMB/HDFS/S3-compatible/other clouds → S3/EFS/FSx | **AWS DataSync** (agent, scheduling, filters, verification; a single task can fully use a 10 Gbps link; Enhanced mode) |
| Ongoing hybrid access during migration | **Storage Gateway** |
| SFTP/FTPS/AS2 partner ingestion | **Transfer Family** |
| Long-distance uploads to S3 from clients | **S3 Transfer Acceleration** |
| Hundreds of TB–PB, poor connectivity | **AWS Data Transfer Terminal** (bring devices to an AWS physical location for high-speed upload) |
| Very large, fast network | DX + DataSync; S3 multipart + parallel uploads |

Rule of thumb: time = data size / usable bandwidth. 100 TB over 1 Gbps at 80% ≈ 11–12 days. If that misses the deadline, go physical/offline or add bandwidth.

### 4.1.4 Replatforming with managed services

- Self-managed DB on VMs → **RDS/Aurora** (automated backups, patching, Multi-AZ).
- Java/.NET app servers → **Elastic Beanstalk** (managed platform, same code) or containers on **ECS/Fargate**. **App2Container** generated Dockerfiles and ECS/EKS artifacts from running Java/.NET apps but closed to new customers on 7 Nov 2025; AWS Transform now containerizes applications from source code.
- Cron/batch → **Lambda** + EventBridge Scheduler, or ECS scheduled tasks/AWS Batch.
- Self-managed queue (RabbitMQ/ActiveMQ) → **Amazon MQ**; Kafka → **MSK**; Elasticsearch → **OpenSearch Service**; Redis → **ElastiCache/MemoryDB**; file servers → **FSx**; NFS → **EFS**.
- Windows: **AWS Transform for Windows / .NET** to port .NET Framework → cross-platform .NET (Linux containers, lower licensing cost); SQL Server → Aurora PostgreSQL with Babelfish (T-SQL compatibility).

### 4.1.5 Refactoring patterns

- **Strangler fig**: put a routing façade (API Gateway, ALB path rules, CloudFront behaviors) in front of the monolith; build new microservices one capability at a time; route that path to the new service; retire monolith pieces incrementally.
- **Anti-corruption layer**: translation layer between new services and legacy models.
- **Decompose by business capability / subdomain** (DDD bounded contexts); **database per service**; share data through events (EventBridge/SNS/Kinesis) or APIs, not shared tables.
- **Event sourcing / CQRS**: write events to Kinesis/DynamoDB Streams, build read models (OpenSearch, DynamoDB).
- **Saga** with Step Functions for cross-service transactions.
- **Branch by abstraction**, **parallel run** to compare outputs, **feature flags** (AppConfig) for gradual exposure.

### 4.1.6 Legacy, mainframe and database modernization

- **AWS Transform for mainframe**: agentic analysis of COBOL/JCL/PL/I codebases, documentation generation, decomposition, and refactoring to Java. **AWS Mainframe Modernization** (managed runtime and self-managed experiences: replatform with Rocket/Micro Focus, refactor with Blu Age) is no longer open to new customers; new projects use AWS Transform for mainframe or vendor-direct offerings.
- **AWS Transform for VMware** (now covered by AWS Transform for migrations, which also handles Hyper-V and other sources): discovery, network conversion (VMware networks → VPC constructs), wave planning, rehost via MGN.
- Database modernization: commercial engines → Aurora (licensing savings); relational → purpose-built (DynamoDB for key-value access, OpenSearch for search, Neptune for graph).
- Data warehouse → Redshift (SCT + extraction agents).

---

## Task 4.2 — Design disaster recovery architectures

### 4.2.1 DR strategies vs RTO/RPO/cost

Definitions: **RPO** = max acceptable data loss (time since last good copy). **RTO** = max acceptable downtime until service is restored.

| Strategy | RPO | RTO | Running in DR Region | Cost |
|---|---|---|---|---|
| **Backup & restore** | Hours (backup frequency) | Hours | Nothing but backups (and IaC) | $ |
| **Pilot light** | Tens of minutes (continuous data replication) | Tens of minutes | **Data layer live** (replicas), compute off/at zero; IaC/AMIs ready | $$ |
| **Warm standby** | Minutes | Minutes | **Scaled-down but fully functional** copy serving or able to serve | $$$ |
| **Multi-site active/active** | Near zero | Near zero (real time) | Full production capacity in 2+ Regions | $$$$ |

AWS DR whitepaper reference: https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html

AWS sources differ slightly. The bands above follow the DR whitepaper. The older Well-Architected page REL13-BP02 (now marked historical) gives backup and restore an RTO of 24 hours or less, pilot light an RPO in minutes and warm standby an RPO in seconds. Exam questions may use either set.

Patterns per tier:
- **Backup & restore**: AWS Backup cross-Region copies, S3 CRR, AMIs copied, IaC (CloudFormation/CDK) to rebuild. Test restores regularly.
- **Pilot light**: Aurora Global Database secondary (can be headless), DynamoDB global tables, S3 CRR; ASG with desired = 0 in DR, scale on failover; Route 53 failover.
- **Warm standby**: small ASG + small DB replica in DR serving health checks; on failover scale up (pre-raise Service Quotas, consider Capacity Reservations).
- **Active/active**: Route 53 latency/weighted routing or Global Accelerator, DynamoDB global tables / Aurora DSQL / Aurora Global Database with write forwarding, stateless compute in both Regions; design for conflict resolution.

### 4.2.2 Continuous replication — AWS Elastic Disaster Recovery (DRS)

- Agent-based **continuous block-level replication** of on-prem or cloud servers (including EC2 cross-Region/AZ) to a low-cost staging area in the recovery Region.
- **RPO in seconds**, **RTO typically in minutes** (launch recovery instances from point-in-time snapshots).
- Non-disruptive **drills**, point-in-time recovery (useful for ransomware: recover to before encryption), **failback** to on-prem or the original Region after recovery.
- Pay per replicating server + staging resources; no full standby compute → cheaper than warm standby for server-based workloads.
- Choose DRS for **server-level DR of lift-and-shift/legacy apps**; choose native replication (Aurora Global, DynamoDB global tables) for cloud-native data tiers.

### 4.2.3 DR assessment and recovery procedures

- **AWS Resilience Hub**: define the application (from CloudFormation stacks, Terraform state, EKS, AppRegistry, resource groups), set a **resiliency policy** (RTO/RPO targets for application, infrastructure, AZ and Region disruptions), run **assessments** that estimate whether targets are met, get recommendations (alarms, SOPs, FIS experiments), track **resilience score** over time and in CI/CD.
- **Systems Manager Automation runbooks** as SOPs for recovery (promote replica, update DNS, scale ASG) — run manually, from alarms, or from Resilience Hub recommendations; OpsCenter integration (Incident Manager closed to new customers on 7 Nov 2025).
- Document runbooks, practise them, and automate as much of the failover as is safe.

### 4.2.4 Multi-Region failover

| Mechanism | How it fails over | Notes |
|---|---|---|
| **Route 53 failover/latency records + health checks** | DNS answers change when health check fails | Bound by TTL and client caching; health checks on endpoints or CloudWatch alarms |
| **AWS Global Accelerator** | Traffic dial / endpoint health shifts traffic within seconds, same anycast IPs | No DNS caching issue |
| **Amazon Application Recovery Controller (ARC)** | **Routing controls**: highly available on/off switches (cluster of 5 Regional endpoints) controlling Route 53 health checks — use the data plane (not the control plane) during an event; **safety rules** (assertion/gating) prevent both cells off; **readiness checks** (quotas, capacity, config parity; closed to new customers since 30 Apr 2026, use Region switch plan evaluation instead) | Avoid depending on control planes in the failing Region |
| **ARC Region switch** (GA 2025) | **Plans** with workflows of execution blocks (scale EC2/ECS/EKS, promote Aurora Global Database, RDS switchover, update Route 53, run Lambda/SSM, manual approval) executed in parallel/sequence; plans replicated to all participating Regions; triggerable by CloudWatch alarms; per-plan monthly pricing — https://docs.aws.amazon.com/r53recovery/latest/dg/region-switch.html |
| **ARC zonal shift / zonal autoshift** | Shift ALB/NLB/ASG/EKS traffic away from an impaired **AZ** (manual, or automatic by AWS) | Free; for multi-AZ, not multi-Region; practice runs |
| **Aurora Global Database switchover/failover** | Managed cross-Region promotion; keeps endpoints via **global writer endpoint** | Switchover = planned zero data loss |
| **DynamoDB global tables** | Already multi-active; just route traffic | MRSC for zero RPO |
| **S3 Multi-Region Access Points** | Single global endpoint routing to nearest bucket, **failover controls** (active/passive) | With CRR between buckets |

**Static stability** principle: the DR side should not need to call control-plane APIs (create resources, change DNS records via control plane) during failover. Pre-provision, use data-plane operations (ARC routing control state changes, health checks).

### 4.2.5 DR testing and validation

- Regular **game days**; **Resilience Hub** assessments after every change; **FIS** experiments (AZ power interruption scenario, Region connectivity disruption, API throttling, instance termination); DRS drills; Aurora switchover tests; regular **test executions** of ARC Region switch plans; restore testing in AWS Backup (automated **restore testing** plans that validate backups can be restored, with validation Lambda).

### 4.2.6 Multi-cluster container HA/DR

- **EKS**: one cluster per Region (or per AZ for blast-radius reduction / cell-based architecture); deploy the same manifests via GitOps (Argo CD / Flux) to all clusters; global routing with Route 53 / Global Accelerator; stateful data in managed multi-Region services; **AWS Backup for EKS** (cluster state + persistent volumes) or Velero; EKS **zonal shift** support; Karpenter capacity per cluster.
- **ECS**: one cluster/service per Region with the same task definitions via CI/CD; ECR cross-Region replication so images exist locally; Service Connect namespaces per Region; ALB per Region + Route 53/GA.
- Avoid single-cluster blast radius: separate clusters for critical apps; upgrade clusters one at a time (blue/green clusters for EKS version upgrades).

---

## Task 4.3 — Design solutions to meet business continuity and resiliency requirements

### 4.3.1 Centralized backup governance (AWS Backup)

- **Backup plans** (schedule, window, lifecycle to cold, retention, copy actions to other Regions/accounts), **resource assignments** by tag or ARN.
- **Organizations backup policies**: define plans centrally and enforce in member accounts; **delegated administrator** for Backup; **cross-account monitoring**.
- **Cross-account copy** to a dedicated, isolated **backup account** (different credentials) — protects against compromise of the workload account.
- **Logically air-gapped vault**: compliance-locked vault, encrypted with an AWS owned key by default (a customer managed KMS key is optional), that can be shared via RAM to a recovery account for restores even if the source account is compromised; **multi-party approval** (via Organizations approval teams) to regain access.
- **AWS Backup Audit Manager**: frameworks/controls (e.g., backups have minimum retention, copied cross-Region, resources protected) with reports.
- Supported: EC2, EBS, EFS, FSx, RDS, Aurora, DynamoDB, DocumentDB, Neptune, Redshift, S3, Storage Gateway volumes, VMware, SAP HANA on EC2, Timestream, EKS, CloudFormation stacks.

### 4.3.2 Failover tests and measuring recovery

- Measure **actual RTO** (time from failure detection to healthy traffic) and **RPO** (replication lag at failure, e.g., Aurora `AuroraGlobalDBReplicationLag`, DynamoDB `ReplicationLatency`, S3 RTC metrics).
- Route 53 health check metrics + CloudWatch dashboards; FIS experiment timelines; ARC Region switch execution history gives step timings.

### 4.3.3 Resilient architecture principles

- **Multi-AZ by default** (ELB across ≥2 AZs, ASG across AZs, Multi-AZ databases); **static stability** (provision enough capacity to lose one AZ without scaling, e.g., 3 AZs at 50% each); **cell-based architecture** and **shuffle sharding** to limit blast radius; **loose coupling** with queues; **graceful degradation** (serve cached/static content); health checks (shallow vs deep — avoid deep checks that fail the whole fleet on a dependency outage); **timeouts, retries with exponential backoff and jitter, circuit breakers**; idempotent operations; **constant work** patterns; avoid bimodal behavior.
- Self-healing: ASG replaces unhealthy instances (ELB health checks), ECS replaces failed tasks, EC2 **auto recovery** (CloudWatch `StatusCheckFailed_System` → recover action, or default simplified auto recovery), Lambda automatic retries + DLQ/destinations, Route 53 failover.

### 4.3.4 Ransomware and accidental deletion protection

| Control | What it does |
|---|---|
| **S3 Versioning** | Keeps prior versions; delete markers instead of deletion |
| **S3 Object Lock** | WORM per object version. **Governance mode** (users with `s3:BypassGovernanceRetention` can override), **Compliance mode** (nobody, including root, can delete/shorten until retention ends), **legal hold** (no expiry until removed). Requires versioning; can enable on existing buckets |
| **MFA Delete** | MFA required to permanently delete versions / change versioning (root only, CLI) |
| **EBS snapshot lock** | Lock snapshots for a duration in **governance** mode (users with IAM permissions can unlock) or **compliance** mode (optional 1–72 h cooling-off; after that nobody can unlock or shorten the lock) |
| **AWS Backup Vault Lock** | WORM for backup vaults: **governance** or **compliance** mode (compliance becomes immutable after the grace period/"cooling-off" of at least 3 days — min/max retention enforced, cannot delete vault or recovery points early) |
| **Logically air-gapped vault** | Isolated, locked vault shareable for recovery |
| **Recycle Bin** | Retention rules to recover deleted EBS volumes, EBS snapshots and EBS-backed AMIs; rule lock |
| **RDS/Aurora** | Deletion protection, automated backups + snapshots copied cross-account, AWS Backup |
| **DynamoDB** | Deletion protection, PITR, AWS Backup |
| **Account-level** | Separate backup account, SCPs denying deletion of backups/vault policy changes, GuardDuty Malware Protection (EC2/EBS, S3 uploads, AWS Backup scanning), DRS point-in-time recovery |

### 4.3.5 Chaos engineering with AWS FIS

- **Experiment templates**: **actions** (e.g., `aws:ec2:terminate-instances`, `aws:ec2:stop-instances`, `aws:ecs:stop-task`, `aws:eks:pod-delete`, `aws:rds:failover-db-cluster`, `aws:network:disrupt-connectivity`, `aws:ssm:send-command` for CPU/memory stress, `aws:fis:inject-api-throttle-error`, `aws:lambda:invocation-add-delay/error`, `aws:arc:start-zonal-autoshift`), **targets** (by tags, ARNs, filters, percentage), **stop conditions** (CloudWatch alarms that halt the experiment — safety guardrail), IAM role, logging.
- **Scenario library**: e.g., *AZ Availability: Power Interruption*, *Cross-Region: Connectivity*.
- Multi-account experiments from an orchestrator account.
- Method: define **steady-state hypothesis** (e.g., p99 latency < 300 ms, error rate < 0.1%), inject fault in a controlled scope, observe, stop on alarms, learn and fix, then automate in pipelines.

---

## Domain 4 decision cheat sheet

| Scenario | Answer |
|---|---|
| Data center exit in 6 months, 800 VMs, minimal change | Rehost with AWS Transform / Transform MGN |
| Keep VMware tools, fastest move | Relocate: VMware Cloud on AWS or Amazon EVS |
| Oracle → Aurora PostgreSQL, minimal downtime | DMS Schema Conversion/SCT + DMS full load + CDC |
| Discover dependencies and plan waves (new customer) | AWS Transform (Migration Hub/ADS closed to new customers) |
| Ongoing NFS sync to S3 with scheduling and validation | DataSync |
| Partners upload via SFTP to S3 | Transfer Family |
| Hundreds of TB, slow link, deadline | AWS Data Transfer Terminal (offline), then incremental sync |
| Decompose monolith incrementally | Strangler fig with API Gateway/ALB routing |
| RPO seconds, RTO minutes for on-prem servers, cheapest | AWS Elastic Disaster Recovery |
| RPO hours, RTO 24 h, lowest cost | Backup & restore with AWS Backup cross-Region copies + IaC |
| DB always live in DR, compute off | Pilot light |
| Orchestrated multi-step Region failover with approvals | ARC Region switch plan |
| Failover must not depend on Route 53 control plane | ARC routing controls (data plane) |
| Move traffic away from an impaired AZ | ARC zonal shift / zonal autoshift |
| Check if app meets RTO/RPO, get recommendations | AWS Resilience Hub |
| Immutable backups nobody can delete | AWS Backup Vault Lock (compliance mode) + cross-account copy / logically air-gapped vault |
| Immutable S3 audit logs | S3 Object Lock compliance mode |
| Inject AZ outage safely with auto-stop | FIS experiment with CloudWatch alarm stop condition |

## Labs for Domain 4

1. DMS: MySQL on EC2 → Aurora MySQL with full load + CDC.
2. DRS: replicate one EC2 instance cross-Region, run a drill.
3. AWS Backup plan with cross-Region copy and Vault Lock (governance mode first!).
4. FIS: terminate 50% of ASG instances with stop condition on ALB 5xx alarm.
5. Route 53 failover records with health checks between two Regions.

## Sources

Checked against public documentation on 29 December 2026.

- Exam guide Domain 4: https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain4.html
- Migration Hub availability change: https://docs.aws.amazon.com/migrationhub/latest/ug/migrationhub-availability-change.html
- Application Discovery Service availability change: https://docs.aws.amazon.com/application-discovery/latest/userguide/application-discovery-service-availability-change.html
- AWS Transform MGN rename: https://aws.amazon.com/about-aws/whats-new/2026/06/aws-transform-mgn-rebrand/
- MGN agentless replication end of support: https://docs.aws.amazon.com/mgn/latest/ug/mgn-agentless-replication-end-of-support.html
- What is AWS Transform: https://docs.aws.amazon.com/transform/latest/userguide/what-is-service.html
- AWS Mainframe Modernization availability change: https://docs.aws.amazon.com/m2/latest/userguide/mainframe-modernization-availability-change.html
- App2Container availability notice: https://docs.aws.amazon.com/app2container/latest/UserGuide/what-is-a2c.html
- DMS homogeneous migrations for MySQL: https://docs.aws.amazon.com/dms/latest/userguide/dm-migrating-data-mysql.html
- DMS Schema Conversion vs legacy SCT: https://docs.aws.amazon.com/dms/latest/userguide/CHAP_GettingStarted.SCT.html
- DataSync FAQ (task throughput, Enhanced mode): https://aws.amazon.com/datasync/faqs/
- DR options whitepaper: https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html
- Elastic Disaster Recovery FAQ: https://aws.amazon.com/disaster-recovery/faqs/
- Incident Manager availability change: https://docs.aws.amazon.com/incident-manager/latest/userguide/incident-manager-availability-change.html
- ARC routing control components: https://docs.aws.amazon.com/r53recovery/latest/dg/introduction-components-routing.html
- ARC readiness check availability change: https://docs.aws.amazon.com/r53recovery/latest/dg/arc-readiness-availability-change.html
- ARC pricing: https://aws.amazon.com/application-recovery-controller/pricing/
- Region switch execution blocks: https://docs.aws.amazon.com/r53recovery/latest/dg/working-with-rs-execution-blocks.html
- Region switch best practices: https://docs.aws.amazon.com/r53recovery/latest/dg/best-practices.region-switch.html
- AWS Backup feature availability by resource: https://docs.aws.amazon.com/aws-backup/latest/devguide/backup-feature-availability.html
- Logically air-gapped vaults: https://docs.aws.amazon.com/aws-backup/latest/devguide/logicallyairgappedvault.html
- AWS Backup Vault Lock: https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html
- EBS snapshot lock concepts: https://docs.aws.amazon.com/ebs/latest/userguide/snapshot-lock-concepts.html
- Recycle Bin: https://docs.aws.amazon.com/ebs/latest/userguide/recycle-bin.html
- FIS actions reference: https://docs.aws.amazon.com/fis/latest/userguide/fis-actions-reference.html
