# SAP-C03 Shorts — quick revision

One page per domain. Each line is "if you see X → think Y". Full detail is in the numbered notes.

**Exam:** 65 scored + 10 unscored · pass 750/1000 · D1 25% · D2 25% · D3 15% · D4 15% · D5 20%
**Read the last sentence first:** *least operational overhead* → managed/serverless · *most cost-effective* → cheapest that meets **every** requirement · *fewest changes* → don't re-architect.

**Renamed:** Application Migration Service → **AWS Transform MGN** · Security Hub posture checks → **Security Hub CSPM** · SageMaker → **SageMaker AI** · Route 53 ARC → **Application Recovery Controller** · Fault Injection Simulator → **Fault Injection Service**
**Avoid in new designs:** OpsWorks (EOL) · App Mesh (support ended 30 Sep 2026; console and resources no longer accessible)
**Closed to new customers (2025):** 20 Jun: Timestream for LiveAnalytics · 7 Nov: Migration Hub + ADS (→ **AWS Transform**; retire 31 Mar 2027 per the docs, 31 Jan 2027 per a Dec 2026 blog), App2Container, Incident Manager, Change Manager

**Closed to new customers (2026):** 30 Apr: ARC readiness checks, Audit Manager (maintenance mode) · 31 May: CloudTrail Lake · 30 Jul: SageMaker Model Monitor + Clarify, Bedrock Agents (now Bedrock Agents Classic → **AgentCore**), Mainframe Modernization
**Winding down:** Transform MGN agentless vCenter replication ends 15 Dec 2027 · X-Ray SDKs and daemon in maintenance mode since 25 Feb 2026 (→ OpenTelemetry)
**Back again:** CodeCommit (GA again since Nov 2025)

---

## D1 — Cloud architecture (25%)

### Messaging
- Ordered + exactly-once per entity → **SQS FIFO**, message group ID = entity ID
- FIFO limit 300/s (3,000 batched); more → **high-throughput mode**
- Buffer/decouple, near-unlimited throughput → **SQS Standard** (at-least-once, so make consumers idempotent)
- One event to many consumers → **SNS → SQS fan-out** + filter policies
- Route by content, SaaS events, cross-account → **EventBridge**
- Replay, multiple readers, ordered per key → **Kinesis Data Streams** (1 MB/s in per shard; **enhanced fan-out** gives each consumer 2 MB/s)
- Kafka apps → **MSK** · JMS/AMQP/MQTT lift-and-shift → **Amazon MQ**
- Source → filter → enrich → target with no glue code → **EventBridge Pipes**
- Cron at scale → **EventBridge Scheduler**
- Payload too big for SQS (1 MiB max) → put it in S3 and pass a pointer (claim check)
- Duplicates → DynamoDB conditional write / Powertools idempotency

### Workflows
- Long-running, exactly-once, auditable, human approval → **Step Functions Standard** (up to 1 yr, `.waitForTaskToken`)
- High-volume and short (≤5 min) → **Step Functions Express** (much cheaper)
- Millions of S3 objects in parallel → **Distributed Map**
- Multi-step logic written as code, pauses up to 1 yr → **Lambda durable functions**
- Distributed transaction → **Saga** (Catch → compensating steps)

### Cross-account events
- Central event hub → event bus policy with `aws:PrincipalOrgID` + rule targets another account's bus
- Regional failover of event ingestion → EventBridge **global endpoints**

### Containers
- Least ops → **ECS on Fargate** · Kubernetes required → **EKS** · K8s with AWS-managed nodes → **EKS Auto Mode**
- On-prem with the AWS control plane → **ECS Anywhere / EKS Hybrid Nodes** · self-managed K8s on-prem, air-gapped → **EKS Anywhere**
- ECS **task role** = app permissions · **execution role** = pull image, write logs, read secrets
- Fargate + Fargate Spot mix → capacity provider strategy (base + weight)

### Service-to-service
- Many VPCs/accounts, **overlapping CIDRs**, IAM auth → **VPC Lattice** (share via RAM)
- ECS-only discovery + retries + metrics → **ECS Service Connect**
- App Mesh (support ended 30 Sep 2026) → **Service Connect** or **VPC Lattice**

### ECR
- Continuous CVE scanning, OS + language packages → **enhanced scanning (Inspector)**
- Storage cost → lifecycle policies · prevent overwriting tags → tag immutability
- Avoid Docker Hub rate limits → **pull-through cache** · signing → **ECR managed signing** (AWS Signer, on push; recommended) · manual → Notation + Signer

### Scaling
- Lambda: **reserved** concurrency = guarantee + cap (protects DB) · **provisioned** = no cold start · **SnapStart** for Java/Python/.NET
- EKS: HPA (pods) · Cluster Autoscaler (node groups) · **Karpenter** (fast, right-sized nodes) · KEDA (scale on SQS)
- Queue workers → scale on **backlog per task**

### Ingress
- HTTP routing, OIDC auth, WAF, Lambda targets → **ALB**
- Static IP, TCP/UDP, extreme scale, PrivateLink → **NLB**
- Insert third-party firewalls → **GWLB** (GENEVE 6081)
- API keys, usage plans, caching → **API Gateway REST** · cheaper, JWT → **HTTP API** · chat/live push → **WebSocket API**
- API Gateway: 29 s default timeout, 10 MB payload

### Edge
- Header/URL rewrite, redirects, cheapest, sub-ms → **CloudFront Functions** (viewer events only; since Nov 2026 one network call per invocation, to an origin on the same distribution)
- Calls to any destination, body access, origin events, up to 30 s → **Lambda@Edge**
- Lock S3 to CloudFront → **OAC** · private ALB origin → **VPC origins**
- Static anycast IP, non-HTTP, fast Regional failover, no caching → **Global Accelerator**

### Multi-tenant
- Silo = most isolation + cost · Pool = cheapest + noisy neighbours · Bridge = mix
- Tenant context → Cognito claims · data isolation → ABAC (`${aws:PrincipalTag/tenant}`), `dynamodb:LeadingKeys`, Postgres **RLS**, **per-tenant KMS key**

### AI / ML
- Call foundation models → **Bedrock** (`Converse` API) · private access → PrivateLink
- More throughput, no provisioning → **cross-Region inference profiles** (no extra routing cost, priced by the Region you call from; geographic ones keep data in-geo; global ~10% cheaper)
- Guaranteed capacity → **Provisioned Throughput** · custom model → Provisioned Throughput or on-demand custom model deployment (supported models)
- Service tiers: **Reserved** (reserved tokens-per-minute, 1 or 3 months) · **Priority** (fastest, premium) · **Standard** (default) · **Flex** (discount, slower)
- Non-real-time bulk jobs → **batch inference** (~50% cheaper) · repeated long prompts → **prompt caching**
- RAG on company docs, least ops → **Bedrock Managed Knowledge Base** · own vector store → OpenSearch Serverless, **S3 Vectors** (cost-optimized), Aurora pgvector, Neptune (GraphRAG)
- Per-user/department access in RAG → **metadata filters**
- Agent with tools → **AgentCore** (Runtime, Gateway = APIs as MCP tools, Identity, Memory, Code Interpreter, Browser, Observability, Policy, plus Harness, Evaluations, Optimization, Registry, Payments) · Bedrock Agents Classic = existing customers only
- SageMaker AI endpoints: real-time · **serverless** (intermittent) · **async** (1 GB, 1 h, scales to 0) · **batch transform** (offline)
- Drift → **SageMaker Model Monitor** (existing customers only since 30 Jul 2026)
- Fresh facts with citations → RAG (not fine-tuning; training is out of scope)

### Hybrid connectivity
- DX VIFs: **private** (VPC/VGW) · **transit** (TGW) · **public** (AWS public services)
- DX to many Regions/VPCs → **DX Gateway** · site-to-site over the AWS backbone → **SiteLink**
- Encrypt DX → **MACsec** (L2) or **IPsec VPN over DX**
- DX resiliency: **Maximum** = 2 locations × 2 connections · **High** = 2 locations × 1
- Cheap DX backup → **Site-to-Site VPN** (BGP prefers DX) + BFD
- More VPN bandwidth → **large bandwidth tunnels** (up to 5 Gbps per tunnel, TGW or Cloud WAN only) · more still → **TGW + ECMP** (not possible on VGW) · Accelerated VPN = via Global Accelerator
- Global WAN with many Regions/sites, policy-based → **Cloud WAN** (segments)
- Stateful firewall behind TGW → enable **appliance mode**

### Hybrid data
- Online bulk/scheduled copy → **DataSync** · on-prem needs local file/block access → **Storage Gateway** (S3 File, Volume, Tape; FSx File closed to new customers)
- Partner SFTP/AS2 → **Transfer Family** · offline bulk transfer → **Data Transfer Terminal**
- SaaS → S3/Redshift → **AppFlow** · SOAP ↔ JSON façade → API Gateway mapping templates

### Hybrid DNS
- On-prem resolves AWS names → **Resolver inbound endpoint** + conditional forwarding
- AWS resolves on-prem names → **outbound endpoint** + forwarding rules **shared via RAM** (or **Route 53 Profiles**)
- Block DNS exfiltration → **DNS Firewall** · same name, different internal/external answers → **split-horizon**

### Hybrid compute
- AWS racks in your data centre / residency → **Outposts** · single-digit ms to a metro → **Local Zones**

### Multi-VPC
- Few VPCs, cheapest, heavy traffic → **peering** (not transitive)
- Hub-and-spoke, transitive, hybrid → **TGW** · global → **Cloud WAN**
- Expose one service to many VPCs/customers, overlapping CIDRs → **PrivateLink** (NLB)
- Central network team owns the VPC → **shared VPC** (RAM subnet sharing)
- S3/DynamoDB privately and free → **gateway endpoint** · S3 from on-prem → **interface endpoint**
- Plan IPs across the org → **VPC IPAM**
- Overlapping IPs → private NAT gateway or **TGW/Cloud WAN 1:1 NAT** (Oct 2026) · one service → PrivateLink · service-to-service HTTPS + IAM auth → **VPC Lattice**

### Network security
- SG = stateful, allow only · NACL = stateless, can deny (needs ephemeral ports)
- Central inspection → TGW + inspection VPC (**Network Firewall** or GWLB)
- L7 protection → **WAF** · DDoS → **Shield Advanced** · org-wide rules → **Firewall Manager**
- Packet payloads → Traffic Mirroring (Flow Logs = metadata only)
- Path debugging → **Reachability Analyzer** · unintended paths → **Network Access Analyzer**

### IPv6
- Outbound-only IPv6 → **egress-only IGW** · IPv6-only to IPv4 → **DNS64 + NAT64**
- Why move: IPv4 exhaustion + public IPv4 is charged hourly

### Route 53
- Simple · Weighted (canary) · Latency · Failover · Geolocation (compliance) · Geoproximity (bias) · IP-based · Multivalue (≤8)
- Private resource health → **CloudWatch alarm health check** · combine checks → calculated
- Zone apex → **alias** record

### Data and databases
- Data lake: S3 + Glue Catalog + **Lake Formation** (row/column/cell, **LF-Tags**) + Athena
- ACID, time travel, GDPR deletes on S3 → **Apache Iceberg** / **S3 Tables**
- Partners analyze joint data without sharing raw data → **Clean Rooms**
- Streaming SQL/state → **Managed Service for Apache Flink** · Spark/Hadoop → **EMR** · warehouse → **Redshift**
- Relational lift → **RDS** · high perf / global → **Aurora** · active-active distributed SQL → **Aurora DSQL**
- Key-value at scale → **DynamoDB** (+ **DAX** for µs) · durable Redis/Valkey → **MemoryDB** · cache → **ElastiCache**
- Graph → **Neptune** · Cassandra → **Keyspaces** · MongoDB → **DocumentDB** · time series → **Timestream for InfluxDB**
- RDS Multi-AZ instance (standby not readable) vs **Multi-AZ DB cluster** (2 readable standbys, <35 s failover)
- **Aurora Global DB**: RPO ~1 s, RTO ~1 min, switchover (planned) / failover (unplanned)
- **DynamoDB global tables**: multi-active; **MRSC** for zero RPO
- Storage: EBS gp3 (3,000 IOPS / 125 MiB/s baseline) · io2 Block Express (max IOPS) · EFS (shared Linux) · FSx Windows/Lustre/ONTAP/OpenZFS · S3 Express One Zone (ms)
- S3 per partitioned prefix: 3,500 writes/s, 11,000 reads/s (reads were 5,500 before Nov 2026)
- Caching: cache-aside (lazy, can be stale) vs write-through (fresh, writes slower)

---

## D2 — Security, compliance, governance (25%)

### Identity
- Workforce SSO to many accounts → **IAM Identity Center** + SAML + **SCIM**, permission sets
- CI/CD without stored keys → **OIDC federation** (GitHub) with a `sub` condition
- App users → **Cognito user pools** (JWT) · app users need AWS creds → **identity pools**
- Complex in-app authorization in policies → **Verified Permissions** (Cedar)
- Pod IAM roles, simplest → **EKS Pod Identity** (IRSA still valid)
- On-prem/other-cloud servers, no access keys → **IAM Roles Anywhere** (X.509)
- VPN-less app access + device posture → **Verified Access**

### Least privilege
- Evaluation: explicit Deny → RCPs → SCPs → resource-based → identity-based → **permissions boundary** → **session policy**
- Cross-account = permission in the caller's account **and** a trust/resource policy in the target
- Third party assumes your role → **External ID** · service principals → `aws:SourceArn/SourceAccount`
- Devs create roles without escalating → **permissions boundary** with a condition
- Scales without editing policies → **ABAC** (`aws:PrincipalTag` = `aws:ResourceTag`)
- Unused roles/keys, policy generation, checks in CI → **IAM Access Analyzer**

### Data perimeter
- Our identities → only our resources → **SCP** with `aws:ResourceOrgID`
- Our resources → only our identities → **RCP** with `aws:PrincipalOrgID`
- Only from our network → `aws:SourceVpce` / `aws:SourceVpc` + **endpoint policies**

### KMS and crypto
- Rotation: 90–2,560 days (default 365) + on-demand; ARN unchanged
- Encrypted snapshot cross-account → **customer managed key** (AWS managed keys can't be shared)
- Decrypt in the DR Region locally → **multi-Region keys**
- Cut SSE-KMS request cost → **S3 Bucket Keys**
- Encrypt an existing RDS/EBS → snapshot → encrypted copy → restore
- Keys outside AWS → **XKS** · single-tenant FIPS 140-3 L3, you own the keys → **CloudHSM**
- CloudFront certificate → ACM in **us-east-1** · internal PKI/mTLS → **Private CA**
- Enforce TLS on S3 → deny when `aws:SecureTransport` = false
- **PQC:** harvest-now-decrypt-later → **hybrid PQ TLS (ML-KEM)** first · long-lived signatures → **KMS ML-DSA** keys · AES-256 is already fine

### Multi-account
- Management account = billing + policies only; use delegated admins for services
- OUs: Security (Log Archive, Audit) · Infrastructure · Workloads (Prod/Non-Prod) · Sandbox · Suspended · Policy Staging
- Landing zone → **Control Tower**: preventive (SCP/RCP) · detective (Config) · **proactive (CFN Hooks)** controls
- Vend accounts → Account Factory · with Terraform → **AFT** · regulated industries → **LZA**
- SCP: never grants, doesn't apply to the management account or service-linked roles, max 10 per root/OU/account since 15 May 2026 (RCPs still 5)
- Enforce EC2/VPC/EBS config in the service control plane (block public AMIs, IMDSv2 defaults) → **EC2 policies** (a declarative policy type)
- Share TGW, subnets, resolver rules, IPAM pools → **RAM**

### Central logging
- API audit → **org CloudTrail** → Log Archive S3 (KMS, Object Lock) · SQL over years → **CloudTrail Lake** (existing customers only; AWS points new users to CloudWatch)
- Config → **aggregator** + conformance packs · threats → **GuardDuty** org-wide
- Posture → **Security Hub CSPM** · correlation/risk → **Security Hub**
- Security data lake in **OCSF** → **Security Lake**
- AI audit → **Bedrock model invocation logging** + CloudTrail

### Compliance
- Auto-fix misconfig → **Config rule + SSM Automation**
- Your audit evidence → **Audit Manager** (maintenance mode: existing setups only; else Config conformance packs) · AWS's SOC/ISO reports, BAA → **Artifact**
- PII in S3 → **Macie** · CVEs on EC2/ECR/Lambda/code → **Inspector** · patching → **Patch Manager** patch policies
- Residency → Region choice + SCP `aws:RequestedRegion` deny; watch CRR, global tables, backup copies, **cross-Region inference**
- Threat modeling → STRIDE

### Responsible AI
- Block toxic content, jailbreaks, PII, off-topic, hallucination → **Bedrock Guardrails** (content filters, prompt attack, denied topics, PII mask, contextual grounding, Automated Reasoning)
- Guardrails for non-Bedrock models → `ApplyGuardrail` API
- Force a guardrail org-wide → AWS Organizations **Amazon Bedrock policies** · per-request IAM option → `bedrock:GuardrailIdentifier` condition
- Agent acts as the user on SaaS → **AgentCore Identity** (outbound OAuth)
- Restrict models/Regions → SCP on `bedrock:InvokeModel*`
- Human approval → **Step Functions `.waitForTaskToken`**

---

## D3 — Cost (15%)

### Buying
- Steady compute that may change shape or go serverless → **Compute SP** (EC2 + Fargate + Lambda)
- One instance family in one Region, max discount → **EC2 Instance SP** / Standard RI
- Steady DB spend across engines (incl. OpenSearch) → **Database Savings Plans** (1 yr, up to 35%)
- Interruptible work → **Spot** (diversify, price-capacity-optimized, Capacity Rebalancing) · ECS → **Fargate Spot**
- Guaranteed capacity → **ODCR** (no discount unless paired with an SP or regional RI) · GPUs for a window → **Capacity Blocks**
- Rule: baseline = commitments · burst = On-Demand · interruptible = Spot

### Architecture
- **Graviton** for better price-performance · Lambda arm64 is ~20% cheaper
- Non-prod off at night → scheduler / ASG scheduled scaling · Aurora Serverless v2 auto-pause
- Rightsizing → **Compute Optimizer** (needs ≥30 h of metrics in the 14-day lookback; 93 days with enhanced infrastructure metrics) · org-wide savings view → **Cost Optimization Hub**
- AI cost: smaller models, Intelligent Prompt Routing, batch, **Flex** tier, prompt caching, semantic cache, fewer tokens

### Data transfer
- Inbound free · same AZ free · cross-AZ charged **both ways** · cross-Region charged
- High NAT cost from S3/DynamoDB → **gateway endpoint (free)**
- Heavy VPC-to-VPC traffic over TGW → **peering** (no processing fee)
- One NAT GW **per AZ** (or one **regional NAT gateway**) · keep chatty tiers in the same AZ · MSK follower fetching
- Global downloads → **CloudFront** (origin fetch from AWS is free) · fewer origin hits → **Origin Shield**
- Cheaper DR replicas → replicate only what's needed, cheaper destination storage class, headless Aurora secondary

### Allocation
- Tags only appear in billing after you **activate** them · management account can **backfill** up to the previous 12 months
- Block untagged creates → **SCP** `aws:RequestTag` + `Null` (tag policy enforcement doesn't block untagged creates; its required tag keys check CloudFormation/Terraform/Pulumi deploys) · standardize tags → **tag policies** · detect → Config `required-tags`
- Business grouping and shared-cost splits → **Cost Categories** (split charges)
- Shared ECS/EKS cluster chargeback → **split cost allocation data**
- Bedrock chargeback → **application inference profiles** with tags
- Most granular data → **CUR 2.0 (Data Exports)** + Athena/QuickSight
- Act on thresholds → **Budgets actions** (apply SCP, stop instances) · spikes → **Cost Anomaly Detection**

### Storage and database
- Unknown access pattern → **Intelligent-Tiering**
- Minimum storage durations: IA 30 days · Glacier IR/Flexible 90 days · Deep Archive 180 days
- Hidden costs → abort incomplete multipart uploads, expire noncurrent versions
- gp2 → **gp3** with Elastic Volumes (~20% cheaper, IOPS independent of size)
- I/O > ~25% of the Aurora bill → **Aurora I/O-Optimized**
- DynamoDB: on-demand (spiky/new) vs provisioned + reserved (steady) · storage-heavy → **Standard-IA table class**
- EBS/AMI snapshot lifecycle only, free → **Data Lifecycle Manager** · cross-service + locks → **AWS Backup**
- Logs: set retention (the default never expires), **Essentials** log class (formerly Infrequent Access), EMF instead of `PutMetricData`, trace sampling

---

## D4 — Migration, DR, resilience (15%)

### 7Rs
Retire · Retain · **Rehost** (Transform MGN) · **Relocate** (VMware Cloud on AWS / Amazon EVS) · Repurchase (SaaS) · **Replatform** (RDS, Beanstalk, ECS) · **Refactor** (serverless, microservices)

### Tools
- Discovery, assessment, wave planning (new customers) → **AWS Transform**
- Lift-and-shift servers → **Transform MGN** (agent → staging area → test launch → cutover)
- Heterogeneous DB → **DMS Schema Conversion** (recommended; SCT is legacy) + **DMS full load + CDC**
- Homogeneous DB → DMS homogeneous migrations (native tools) or native backup/restore
- .NET Framework → Linux .NET → Transform for .NET · mainframe COBOL → **Transform for mainframe**
- Java/.NET to containers → **AWS Transform** (from source code; App2Container closed to new customers)
- Transfer time = size ÷ bandwidth (100 TB at 1 Gbps, 80% used ≈ 11–12 days) → too slow means offline transfer

### Refactor patterns
- Incremental monolith replacement → **strangler fig** (façade routes paths to new services)
- Protect new models from legacy → anti-corruption layer · cross-service transaction → saga · gradual exposure → feature flags

### DR
| Strategy | RPO | RTO | DR side |
|---|---|---|---|
| Backup & restore | hours | hours | backups + IaC |
| Pilot light | tens of min | tens of min | data live, compute off |
| Warm standby | minutes | minutes | small but working copy |
| Active/active | ~0 | ~0 | full capacity |
- Bands follow the DR whitepaper; older Well-Architected text (REL13-BP02) gives pilot light RPO in minutes and warm standby RPO in seconds

- Servers, RPO seconds, RTO minutes, cheap → **Elastic Disaster Recovery** (drills, point-in-time, failback)
- Does the app meet its RTO/RPO? → **Resilience Hub**
- Orchestrated multi-step Region failover → **ARC Region switch** plans
- Failover without a control-plane dependency → **ARC routing controls** (static stability)
- Impaired AZ → **ARC zonal shift / autoshift**
- Global S3 endpoint with failover → **S3 Multi-Region Access Points**
- Containers: one cluster per Region + GitOps + ECR replication + global routing

### Backup and ransomware
- Org-wide backups → **AWS Backup** + Organizations backup policies + delegated admin
- Copy to an isolated backup account; **logically air-gapped vault**
- Immutable: **Backup Vault Lock** (compliance mode = nobody can delete once the ≥3-day grace time ends) · **S3 Object Lock** (governance can be bypassed, compliance can't; legal hold)
- **EBS snapshot lock** (governance = IAM-permitted users can unlock · compliance = no unlock after the optional 1–72 h cooling-off) · **Recycle Bin** (EBS volumes, snapshots, AMIs)
- Prove restores work → AWS Backup **restore testing**

### Chaos
- **FIS**: actions + targets + **stop conditions (alarms)** · scenario library (AZ power interruption)
- Define a steady-state hypothesis → inject → observe → fix → automate
- Resilience principles: static stability, cells, shuffle sharding, backoff + jitter, circuit breakers, shallow health checks

---

## D5 — Ops excellence and automation (20%)

### IaC
- Declarative → **CloudFormation** · code → **CDK** (synthesizes CFN) · serverless → **SAM**
- Preview before changing → **change sets** · stuck `UPDATE_ROLLBACK_FAILED` → `ContinueUpdateRollback` with skip
- Secrets → **dynamic references** to Secrets Manager/SSM
- Many accounts/Regions + new accounts → **StackSets service-managed** + auto-deployment

### Policy as code
| When | Tool |
|---|---|
| Synth / CI | **CDK Aspects**, cdk-nag, cfn-guard, Access Analyzer checks |
| Provisioning (block) | **CloudFormation Hooks** / CT proactive controls |
| API time | SCP / RCP / declarative policies |
| Runtime | **Config rules** + remediation |
| Drift | CFN drift detection |

### CI/CD
- **CodePipeline V2**: triggers with branch/path filters · variables · modes **SUPERSEDED/QUEUED/PARALLEL** · stage conditions + rollback
- Cross-account → tooling account + target roles + **CMK-encrypted artifact bucket**
- Build once, promote the same artifact (image digest)
- DevSecOps: secrets/SAST/IaC scan → SBOM → **Inspector/ECR scan gate** → **Signer** → verify at deploy (Lambda code signing on .zip packages: **Enforce** blocks untrusted code, default is Warn)
- LLM quality gate → **Bedrock Evaluations** (LLM-as-a-judge, RAG evaluation)
- Deployment types: blue/green (instant rollback) · canary (smallest blast radius) · linear · rolling · immutable · feature flags (AppConfig)
- Auto-rollback: CodeDeploy alarms · ECS circuit breaker · CFN rollback triggers · AppConfig alarms

### Observability
- Vendor-neutral instrumentation → **ADOT** (OpenTelemetry)
- Containers → **Container Insights** (EKS: **OTel Container Insights** with PromQL is recommended; enhanced observability is now Classic)
- Central view without copying → **cross-account observability (OAM)** · copy logs → subscription (≤5 filters per log group + 1 account-level filter policy per Region) → Firehose → S3
- Synthetic users → **Synthetics canaries** · real users → **RUM**
- SLO + burn-rate alarms → **Application Signals**
- AI metrics: Bedrock invocations, latency, tokens, throttles, guardrail interventions; drift → Model Monitor (existing customers only)
- Less alarm noise → **composite alarms**

### Safe automation
- Retries → exponential backoff + **jitter** · failing dependency → **circuit breaker** · isolate → **bulkheads** · limit → throttles/reserved concurrency
- Large-fleet runbooks → SSM Automation with **MaxConcurrency / MaxErrors** + `aws:approve`
- Daily peaks + slow boot → **predictive scaling + warm pools**
- Self-heal: ASG **ELB health checks** · ECS task replacement · Lambda retries + destinations · EC2 auto recovery
- Quota risk → **Service Quotas** alarms + request templates · **Automatic Management** (notifies at 80%/95%, can request increases)
- GuardDuty finding → EventBridge → Step Functions/SSM → isolate + snapshot + notify

Checked against public documentation on 29 December 2026. Sources are listed at the end of each domain's notes file.
