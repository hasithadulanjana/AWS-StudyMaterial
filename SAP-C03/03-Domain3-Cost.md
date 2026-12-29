# SAP-C03 Domain 3 — Cost-Optimized Architecture Design (15%)

Exam guide tasks: 3.1 pricing models, 3.2 data transfer and network cost, 3.3 cost allocation and visibility, 3.4 storage and database cost.

---

## Task 3.1 — Design architectures based on AWS pricing models

### 3.1.1 Purchase options

| Option | Discount vs On-Demand (max, indicative) | Commitment | Flexibility | Best for |
|---|---|---|---|---|
| **On-Demand** | 0% | None | Full | Spiky, short-term, unknown |
| **Compute Savings Plans** | up to ~66% | $/hour, 1 or 3 yr | Any EC2 family/size/Region/OS/tenancy, **Fargate, Lambda** | Steady compute that may change shape or move to containers/serverless |
| **EC2 Instance Savings Plans** | up to ~72% | $/hour, 1 or 3 yr, one family in one Region | Size, OS, tenancy within family | Stable family in one Region |
| **Standard Reserved Instances** | up to ~72% | 1 or 3 yr | Can modify AZ/size (Linux, regional RIs); sell on RI Marketplace | Stable, predictable instance usage |
| **Convertible RIs** | up to ~66% | 1 or 3 yr | Exchange for other families/OS | Long-term but evolving |
| **RDS / ElastiCache / OpenSearch / Redshift reserved nodes** | varies | 1 or 3 yr | Size flexibility within family for some engines | Steady databases (where Database Savings Plans don't fit) |
| **Database Savings Plans** (Dec 2025) | up to 35% | $/hour, **1-year**, no upfront | Applies across Aurora, RDS, DynamoDB, ElastiCache, DocumentDB, Neptune, Keyspaces, Timestream, DMS and OpenSearch Service regardless of engine/family/size/Region, for Generation 7+ instances and serverless (ElastiCache: Valkey only) — https://aws.amazon.com/about-aws/whats-new/2025/12/database-savings-plans-savings/ | Steady DB spend that may change engine or move to serverless |
| **SageMaker Savings Plans** | up to ~64% | 1 or 3 yr | SageMaker AI instance usage | Steady ML |
| **Spot Instances** | up to 90% | None; 2-minute interruption notice (plus rebalance recommendations) | — | Fault-tolerant, stateless, batch, CI, big data task nodes, containers |
| **On-Demand Capacity Reservations (ODCR)** | 0% (unless paired with RI/SP) | None (future-dated reservations need a minimum commitment duration) | Specific AZ | **Guaranteed capacity** for DR/events; combine with Savings Plans for discount |
| **Capacity Blocks for ML** | — | Reserve GPU instances for a future window | — | Short-term GPU training/inference capacity |
| **DynamoDB reserved capacity / provisioned capacity** | large on steady RCU/WCU | 1 yr (3 yr in select Regions) | — | Predictable DynamoDB |

Rules of thumb:
- Cover the **steady baseline** with Savings Plans/RIs, **burst** with On-Demand, and **interruptible** work with Spot.
- Savings Plans apply automatically across the organization (consolidated billing) unless sharing is turned off.
- **Spot best practices**: diversify across many instance types and AZs, use **price-capacity-optimized** allocation, handle interruption (EventBridge `EC2 Spot Instance Interruption Warning`, ASG **Capacity Rebalancing**), checkpoint work; EC2 Fleet / ASG mixed instances policy (On-Demand base + Spot %).
- **Fargate Spot** (up to 70% off) for interruption-tolerant ECS tasks via capacity provider strategy.

### 3.1.2 Cost-optimized architecture choices

- **Graviton (Arm)** instances: typically up to ~40% better price-performance vs comparable x86 for many workloads; also for RDS, Aurora, ElastiCache, OpenSearch, Lambda (arm64, ~20% lower price per GB-second), Fargate, EMR, MemoryDB. Requires Arm-compatible builds (multi-arch container images).
- **Step Functions Standard vs Express**: Standard is priced **per state transition** (good for long, low-volume workflows); Express is priced **per request + duration/memory** (much cheaper for high-volume, short workflows). Moving a high-volume ingestion workflow from Standard to Express is a classic cost answer.
- **Lambda**: pay per request + GB-second; right-size memory (Lambda Power Tuning), use arm64, avoid idle waiting (use Step Functions waits or durable function suspension instead of sleeping in code), batch records from SQS/Kinesis. For constant high-utilization workloads, containers on Fargate/EC2 may be cheaper.
- Serverless vs provisioned decision: unpredictable/spiky → serverless; steady, high utilization → provisioned + commitments.
- **Turn off non-prod** outside hours (Instance Scheduler on AWS, EventBridge Scheduler + SSM, ASG scheduled scaling to 0), Aurora Serverless v2 auto-pause (scale to 0 ACU).

### 3.1.3 Rightsizing and scaling

- **AWS Compute Optimizer**: recommendations for EC2, ASGs, EBS volumes, Lambda memory, ECS on Fargate task sizes, RDS/Aurora instances, commercial software licenses, and now also NAT gateways, DynamoDB, ElastiCache, MemoryDB, DocumentDB, WorkSpaces and SageMaker AI. EC2, ASGs and RDS need at least 30 hours of metrics within the default 14-day lookback (paid enhanced infrastructure metrics extends the lookback to 93 days); enable memory metrics via CloudWatch agent for better EC2 results. Org-wide via delegated admin.
- **Cost Optimization Hub**: consolidates rightsizing, idle resources, Graviton migration, Savings Plans/RI purchase recommendations across the org, with estimated savings deduplicated.
- **Scaling**: target tracking (simplest, keeps a metric at target), step scaling, scheduled (known patterns), **predictive scaling** (ML forecast from history, launches ahead of daily/weekly cycles; can run in forecast-only mode first). Use **warm pools** to cut scale-out latency without paying for running instances.
- Trusted Advisor cost checks (idle load balancers, underutilized EC2, unassociated EIPs, idle RDS; newer checks draw on Cost Optimization Hub). Full checks need Business Support+, Enterprise Support or Unified Operations (Developer, Business and Enterprise On-Ramp plans end on 1 Jan 2027).

### 3.1.4 AI/ML workload cost optimization

| Lever | Detail |
|---|---|
| Model choice | Smaller/cheaper models for simple tasks (e.g., Nova Micro/Lite, Claude Haiku class) vs large models for complex reasoning; **Bedrock Intelligent Prompt Routing** to route automatically within a model family; **model distillation** to make a smaller model mimic a larger one |
| Service tier | On-demand for variable; **Provisioned Throughput** for sustained high volume or custom models; **Priority / Standard / Flex** (and Reserved) tiers trade latency for price on supported models (for many listed models, Priority is a 75% premium and Flex a 50% discount to Standard) |
| **Batch inference** | Asynchronous S3-to-S3 jobs at ~50% of on-demand price for supported models — use for non-real-time summarization, classification, embeddings backfills |
| **Prompt caching** | Cache repeated long context (system prompts, documents); cached tokens billed at a large discount and faster |
| Application caching | Semantic cache of previous answers (ElastiCache/MemoryDB vector search, OpenSearch) to skip model calls |
| Token efficiency | Shorter prompts, limit `maxTokens`, RAG retrieval of only top-k relevant chunks, summarise conversation history |
| SageMaker AI | Serverless or asynchronous endpoints (scale to zero) for intermittent traffic; multi-model endpoints/inference components to share instances; Inferentia/Graviton instances; SageMaker Savings Plans; Spot for training |

---

## Task 3.2 — Optimize data transfer and network costs

### Data transfer pricing model (memorize the shape, not exact cents)

| Flow | Charge |
|---|---|
| Inbound from internet | Free |
| Outbound to internet | Charged per GB (tiered); first 100 GB/month free across services |
| Within same AZ using private IP | Free |
| **Across AZs** in same Region (EC2-to-EC2, also through some services) | Charged **each direction** (commonly $0.01/GB each way) |
| Across Regions | Charged per GB (source side) |
| Through **NAT Gateway** | Hourly + **per-GB processing** (plus normal transfer) |
| Through **Transit Gateway** | Per attachment-hour + **per-GB processed** |
| **VPC peering** | No hourly or processing charge; same-AZ free, cross-AZ standard rate |
| **Gateway VPC endpoints** (S3/DynamoDB) | **Free** |
| **Interface endpoints** (PrivateLink) | Per endpoint-hour per AZ + per-GB processed (lower than NAT processing) |
| AWS origins → **CloudFront** | Free origin fetch; CloudFront → internet usually cheaper than EC2/S3 direct egress at scale |
| **Direct Connect** out | DX data-transfer-out rate (lower than internet) + port hours |
| Public IPv4 addresses | Hourly charge per address (in use or idle) |

### 3.2.1 Content delivery and caching

- **CloudFront**: cache static and dynamic content; long TTLs with versioned file names; cache policies (cache key on only needed headers/cookies/query strings — higher hit ratio); compression (Gzip/Brotli); **Origin Shield** (extra caching layer in one Region in front of the origin → higher hit ratio, fewer origin fetches, less origin load — useful when viewers are spread across many geographic regions, for on-prem origins, live video packaging and multi-CDN setups); origin groups for failover; **price classes** to exclude expensive edge locations; CloudFront **flat-rate pricing plans** bundle CDN, WAF, DDoS protection, DNS for predictable monthly cost (awareness).
- Static site files in a regular S3 bucket behind CloudFront with OAC (OAC can't be used with the S3 website endpoint) instead of EC2 web servers.

### 3.2.2 Private connectivity and AZ-aware design

- Replace NAT Gateway traffic to S3/DynamoDB with **gateway endpoints** (free) — a top exam answer for "NAT costs are high".
- Use **interface endpoints** for other heavily used AWS APIs (ECR, CloudWatch Logs, STS, Secrets Manager) when NAT processing cost exceeds endpoint cost; centralize interface endpoints in a shared services VPC + Route 53 PHZs to reduce endpoint count (trade-off: TGW processing).
- **AZ-aware architectures**: keep chatty tiers in the same AZ (zonal affinity), use ALB/NLB **cross-zone load balancing** settings consciously (NLB cross-zone is off by default and its cross-AZ traffic is charged; ALB-to-target traffic inside one VPC has no data transfer charge), EKS **topology-aware routing**, Kafka/MSK rack-awareness with **follower fetching** (consumers read from replicas in their AZ), read replicas in the same AZ as readers.
- One **NAT Gateway per AZ** to avoid cross-AZ data to a NAT in another AZ (or one regional NAT gateway, which expands into each AZ that has workloads and keeps zonal affinity).

### 3.2.3 Cost-aware multi-Region replication

- **S3 Replication**: replicate only needed prefixes/tags, replicate into cheaper storage class at the destination (e.g., Standard-IA/Glacier for DR copies), **S3 Replication Time Control** only when you need the 15-minute SLA (extra cost), batch replication for existing objects.
- **DynamoDB global tables**: replicated write capacity charged in every Region; replicate only tables that need multi-Region; consider periodic export to S3 + cross-Region copy for cheaper DR if RTO allows.
- **Aurora Global Database**: pay for secondary cluster instances + replicated I/O; **headless secondary** (no instances, storage only) for cheaper pilot-light-style DR.
- Backups: AWS Backup cross-Region copy with shorter retention in the DR Region; cold storage tier for long retention.

### 3.2.4 Cost-effective network architectures

- **TGW** costs per attachment and per GB → for two high-volume VPCs, **VPC peering** is cheaper (no processing fee). Use TGW for scale/transitivity, peering for heavy point-to-point flows.
- **PrivateLink** priced per endpoint-hour per AZ + per GB; good for exposing one service to many consumers; for consuming many services from many VPCs, compare with centralized endpoints or VPC Lattice.
- **Shared VPC** (RAM subnet sharing) avoids TGW attachments/processing between accounts in the same VPC.
- Centralized egress (one NAT fleet in an egress VPC behind TGW) trades NAT hourly savings for TGW processing — compute both.
- DX instead of internet for large steady hybrid flows (lower per-GB egress); VPN for low volume.

### 3.2.5 AI/ML data transfer optimization

- **Cross-Region inference** profiles: Bedrock routes requests to other Regions within the profile to use available capacity; **no additional routing cost**, and the price is based on the Region you call the profile from (global profiles are about 10% cheaper than geographic ones). Increases throughput without provisioning; check data residency (use geographic profiles).
- Keep RAG data sources, vector stores and inference in the **same Region**; use VPC endpoints for Bedrock/SageMaker AI to avoid NAT processing; process large datasets with batch inference from S3 in-Region.

---

## Task 3.3 — Design cost allocation and visibility solutions

### 3.3.1 Tagging strategy

- Define mandatory keys: `CostCenter`, `BusinessUnit`, `Project`, `Environment`, `Owner`, `Application`, `DataClassification`.
- **Activate cost allocation tags** (user-defined and AWS-generated like `aws:createdBy`) in the Billing console of the management account — tags appear in Cost Explorer/CUR only after activation (allow up to 24 hours). By default they apply only from activation onward, but the management account can request a self-service **backfill** that applies current activation status from the start of the current month or any of the previous 12 months.
- Account-per-workload is the strongest cost boundary; tags refine within accounts.

### 3.3.2 Reporting and analytics

- **AWS Cost Explorer**: 13 months history (up to 38 months monthly granularity when enabled), forecasts, filtering by tag/account/service, RI/SP utilization and coverage reports, rightsizing recommendations, hourly and resource-level granularity (opt-in).
- **AWS Cost and Usage Report (CUR) / CUR 2.0 via AWS Data Exports**: most granular line items (hourly, resource IDs, tags, cost categories, discounts, amortized costs), delivered to S3 (Parquet or CSV) → query with **Athena**, visualize in **QuickSight** (Cloud Intelligence Dashboards: CUDOS, KPI, Cost Intelligence). FOCUS-format exports (FOCUS 1.0 and 1.2) available.
- **AWS Billing Conductor** for custom pricing/pro forma billing groups (resellers, internal chargeback rates).

### 3.3.3 Policy-based tag enforcement

| Mechanism | Effect |
|---|---|
| **Tag policies** (Organizations) | Standardize tag keys/values and capitalization; report non-compliance; can **enforce** on specified resource types (prevents non-compliant tagging operations, but doesn't block untagged creation); **required tag keys** reporting checks CloudFormation, Terraform and Pulumi deployments |
| **SCP** with `aws:RequestTag/CostCenter` + `Null` condition | **Deny resource creation** without the tag (e.g., `ec2:RunInstances`, `rds:CreateDBInstance`) |
| **AWS Config rule `required-tags`** | Detect untagged resources, remediate with SSM Automation |
| CloudFormation / Service Catalog / CDK Aspects | Apply tags automatically at deploy; stack-level tags propagate |
| Control Tower proactive controls / CFN Hooks | Block templates missing tags |

### 3.3.4 Chargeback and showback

- **AWS Cost Categories**: rules to group costs (by account, tag, service, charge type, other categories) into business dimensions (e.g., "Team A"); **split charges** to allocate shared costs (proportional, even, fixed) — e.g., split a shared networking account's cost across BUs.
- **Split cost allocation data** for **ECS and EKS**: allocates EC2 instance cost to individual tasks/pods based on CPU/memory reservations/usage in CUR → per-team container chargeback on shared clusters (also for accelerated EKS workloads).
- **Amazon Bedrock token usage monitoring**: CloudWatch metrics (`InputTokenCount`, `OutputTokenCount`, `Invocations` per model), model invocation logs for per-request detail, **application inference profiles with cost allocation tags** to attribute Bedrock spend per team/app in CUR.
- Showback (report only) vs chargeback (actual internal billing).

### 3.3.5 Monitoring and alerting

- **AWS Budgets**: cost, usage, RI/SP utilization and coverage budgets; forecast-based alerts; notifications to email/SNS/Amazon Q Developer in chat applications (formerly AWS Chatbot); **Budget actions** — automatically apply an IAM policy or SCP, or stop EC2/RDS instances when thresholds are hit (with or without approval).
- **AWS Cost Anomaly Detection**: ML-based monitors (by service, account, cost category, tag), daily/weekly summaries or individual alerts via SNS, root-cause hints.
- Billing alarms in CloudWatch (`EstimatedCharges`, us-east-1) — simpler legacy method.
- **Free tier usage alerts**; Service Quotas CloudWatch alarms to flag unexpected usage growth.

---

## Task 3.4 — Optimize storage and database costs

### 3.4.1 S3 and EFS tiering

| S3 class | Min duration | Retrieval | Use |
|---|---|---|---|
| Standard | — | ms | Hot data |
| **Intelligent-Tiering** | — (small monitoring fee per object ≥128 KB) | ms (frequent, infrequent, archive instant) + optional Archive/Deep Archive access tiers | **Unknown or changing access patterns** — no retrieval fees |
| Standard-IA | 30 days | ms, per-GB retrieval fee | Infrequent but immediate |
| One Zone-IA | 30 days | ms | Re-creatable infrequent data |
| Glacier Instant Retrieval | 90 days | ms | Quarterly-accessed archives (medical images) |
| Glacier Flexible Retrieval | 90 days | minutes–hours (expedited 1–5 min, standard 3–5 h, bulk 5–12 h) | Backups |
| Glacier Deep Archive | 180 days | 12–48 h | Compliance archives, cheapest |
| Express One Zone | 1 hour | single-digit ms | Performance-critical, not cost tier |

- **Lifecycle policies**: transition by age, expire objects, **expire noncurrent versions**, abort incomplete multipart uploads (hidden cost), filter by prefix/tag/object size. Objects <128 KB are not transitioned by default (min size filter).
- **S3 Storage Lens** (org-wide metrics, advanced metrics and recommendations) and **Storage Class Analysis** to decide transitions.
- **EFS lifecycle**: move files to **Infrequent Access** and **Archive** after N days of no access, back to Standard on access; One Zone for non-critical; Elastic throughput vs Provisioned.
- **FSx**: data deduplication/compression (Windows, ONTAP), ONTAP capacity pool tiering to cheaper storage.

### 3.4.2 Block storage

- **gp3** over gp2: ~20% lower price per GB, baseline **3,000 IOPS and 125 MiB/s regardless of size**; pay separately for extra IOPS/throughput. gp2 IOPS scale with size (3 IOPS/GB, burst credits) → people over-provision gp2 size to get IOPS → migrate to gp3 with **Elastic Volumes** (no downtime).
- **io2 Block Express** only when you need very high IOPS, sub-ms latency, or 99.999% durability; don't over-provision IOPS (Compute Optimizer EBS recommendations).
- st1/sc1 HDD for large sequential throughput / cold data (min 125 GiB).
- Delete unattached volumes and old snapshots; **EBS Snapshots Archive** (up to 75% cheaper, 90-day min, restore can take up to 72 h); **Recycle Bin** for accidental deletion protection.

### 3.4.3 Database cost

- **DynamoDB**: **on-demand** (pay per request, now generally cheaper than before; good for unpredictable/new) vs **provisioned + auto scaling + reserved capacity** (steady); **Standard-IA table class** for tables where storage dominates cost (lower storage price, higher request price); TTL to delete expired data free.
- **RDS**: reserved DB instances or Database Savings Plans; Graviton; stop dev instances (auto-restarts after 7 days); storage autoscaling; gp3 storage; consolidate small DBs.
- **Aurora**:
  - **Aurora Standard** (pay per I/O) vs **Aurora I/O-Optimized** (no I/O charges, higher instance and storage price) — choose I/O-Optimized when **I/O spend is > ~25% of total Aurora spend**.
  - **Aurora Serverless v2**: ACU-based, scales in fine increments, can **auto-pause to 0 ACU**; good for variable/dev workloads; for steady high load, provisioned + reservations is cheaper.
  - Cloning (copy-on-write) for test environments instead of full copies.
- **ElastiCache Serverless** vs node-based + reserved nodes; Valkey engine priced lower than Redis OSS.
- Redshift: RA3 + reserved nodes or Serverless with max RPU limits; pause/resume provisioned clusters.

### 3.4.4 Backup and DR retention cost

- **AWS Backup** lifecycle: move to **cold storage** after N days (min 90 days in cold) for resources that support it (for example EFS, EBS, and DynamoDB with advanced backup features; check the AWS Backup feature-availability table), expire after retention; copy to DR Region with shorter retention.
- **Amazon Data Lifecycle Manager (DLM)**: free policy-based automation for **EBS snapshots and EBS-backed AMIs** (create, retain, copy cross-Region/account, archive to snapshot archive tier, delete), fast snapshot restore toggles; pre/post scripts for application-consistent snapshots. Use DLM when only EBS/AMI lifecycle is needed; AWS Backup when you need cross-service, central governance, Vault Lock.
- Avoid keeping daily backups forever: GFS (grandfather-father-son) schedules — daily for 7–35 days, weekly for months, monthly/yearly to cold.

### 3.4.5 Cost-effective observability

| Lever | How |
|---|---|
| Log ingestion | Filter noisy logs at source (log levels, CloudWatch agent filters, Lambda advanced logging controls with log level filtering, Fluent Bit filters); sample debug logs |
| Log class | **CloudWatch Logs Essentials** class (formerly Infrequent Access; ~50% lower ingestion price; no subscription filters, metric filters or Live Tail) for logs you rarely query |
| Retention | Set **log group retention** (default is never expire!); export or subscribe to S3 and lifecycle to Glacier for long-term |
| Metrics | Use **Embedded Metric Format** or metric filters instead of `PutMetricData` per event; avoid high-cardinality custom dimensions; aggregate before publishing; standard (60 s) vs high resolution only when needed |
| Querying | Logs Insights field indexes and narrow time ranges; Athena on S3 for historical |
| Traces | X-Ray / ADOT **sampling rules** (e.g., 1 req/s + 5%), tail sampling in the collector |
| Dashboards/alarms | Consolidate with metric math and composite alarms; delete unused alarms/dashboards |
| Vended logs | VPC Flow Logs to S3 (cheaper than CloudWatch Logs) in Parquet with hourly partitions |

---

## Domain 3 decision cheat sheet

| Scenario | Answer |
|---|---|
| Steady EC2 that will move to Fargate/Lambda within 3 years | Compute Savings Plans |
| Steady single instance family in one Region, max discount | EC2 Instance Savings Plans or Standard RIs (3-yr all upfront) |
| Steady mixed RDS/Aurora/DynamoDB spend, may change engines | Database Savings Plans |
| Must guarantee capacity for DR in a specific AZ | On-Demand Capacity Reservation (+ SP for discount) |
| Batch jobs tolerate interruption | Spot (diversified, price-capacity-optimized) |
| High NAT Gateway bill from S3 traffic | S3 gateway endpoint |
| Two VPCs exchange TBs daily over TGW | VPC peering |
| Global users downloading large static files from EC2 | CloudFront + S3 (OAC) |
| Many origin fetches from multiple CloudFront regional caches | Origin Shield |
| Unknown access pattern for S3 data | S3 Intelligent-Tiering |
| gp2 volumes over-sized for IOPS | Migrate to gp3 via Elastic Volumes |
| Aurora I/O cost dominates bill | Aurora I/O-Optimized |
| High-volume short workflows on Step Functions Standard | Step Functions Express |
| Allocate shared EKS cluster cost to teams | Split cost allocation data for EKS + cost categories |
| Allocate a shared network account's cost | Cost Categories split charges |
| Block untagged resource creation | SCP with `aws:RequestTag` + `Null` condition (tag policy required tag keys for IaC deployments) |
| Stop dev EC2 when budget exceeded | AWS Budgets action |
| Alert on unusual spend spikes | Cost Anomaly Detection |
| Bedrock non-real-time summarization of millions of docs | Bedrock batch inference |
| Repeated long system prompt in chatbot | Bedrock prompt caching |
| Per-team Bedrock chargeback | Application inference profiles with tags |
| CloudWatch Logs cost high, logs rarely queried | Essentials (formerly Infrequent Access) log class + retention + S3 export |
| Only EBS snapshot lifecycle needed, free | Amazon Data Lifecycle Manager |

## Labs for Domain 3

1. Enable CUR 2.0 via Data Exports; query with Athena by tag.
2. Create a Cost Category with split charges.
3. Budget with an action that applies a deny SCP.
4. Convert a gp2 volume to gp3; compare cost.
5. S3 lifecycle: transition to IA at 30 d, Glacier at 90 d, expire noncurrent versions, abort multipart.

## Sources

Checked against public documentation on 29 December 2026.

- Exam guide overview and weights: https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.html
- Exam guide Domain 3: https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain3.html
- Savings Plans FAQ (Compute, EC2 Instance, Database, SageMaker): https://aws.amazon.com/savingsplans/faq/
- Database Savings Plans launch: https://aws.amazon.com/about-aws/whats-new/2025/12/database-savings-plans-savings/
- Capacity Reservation concepts (future-dated commitment): https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/cr-concepts.html
- Graviton price-performance: https://aws.amazon.com/ec2/graviton/getting-started/
- Lambda on Graviton2 pricing: https://aws.amazon.com/blogs/aws/aws-lambda-functions-powered-by-aws-graviton2-processor-run-your-functions-on-arm-and-get-up-to-34-better-price-performance/
- Compute Optimizer resource requirements: https://docs.aws.amazon.com/compute-optimizer/latest/ug/requirements.html
- Compute Optimizer supported resources: https://docs.aws.amazon.com/compute-optimizer/latest/ug/what-is-compute-optimizer.html
- Trusted Advisor and support plans: https://docs.aws.amazon.com/awssupport/latest/user/trusted-advisor.html
- Amazon Bedrock pricing (batch, service tiers): https://aws.amazon.com/bedrock/pricing/
- Bedrock cross-Region inference: https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html
- EC2 data transfer pricing: https://aws.amazon.com/ec2/pricing/on-demand/
- VPC pricing (NAT, peering, public IPv4): https://aws.amazon.com/vpc/pricing/
- CloudFront Origin Shield: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/origin-shield.html
- CloudFront OAC and S3 website endpoints: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html
- ALB data transfer costs: https://aws.amazon.com/blogs/networking-and-content-delivery/exploring-data-transfer-costs-for-classic-and-application-load-balancers/
- Regional NAT gateways: https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateways-regional.html
- Cost allocation tag backfill: https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-allocation-backfill.html
- Tag policy enforcement: https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_tag-policies-enforcement.html
- Data Exports (CUR 2.0, FOCUS): https://docs.aws.amazon.com/cur/latest/userguide/what-is-data-exports.html
- Budget alerts in chat applications: https://docs.aws.amazon.com/cost-management/latest/userguide/sns-alert-chime.html
- S3 storage classes: https://aws.amazon.com/s3/storage-classes/
- EBS Snapshots Archive limits: https://docs.aws.amazon.com/ebs/latest/userguide/snapshot-archive-considerations.html
- CloudWatch Logs log classes: https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CloudWatch_Logs_Log_Classes.html
