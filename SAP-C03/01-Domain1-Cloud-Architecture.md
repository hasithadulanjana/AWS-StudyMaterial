# SAP-C03 Domain 1 — Architecture Design and Implementation Built for the Cloud (25%)

Exam guide tasks: 1.1 Design architectures built for the cloud. 1.2 Integrate AI and ML services into architectures. 1.3 Design hybrid cloud integration patterns. 1.4 Design network architectures. 1.5 Design data, storage, and database architectures.

---

## Task 1.1 — Design architectures built for the cloud

### 1.1.1 Event-driven messaging: idempotency, ordering, delivery guarantees

| Service | Model | Ordering | Delivery | Use when |
|---|---|---|---|---|
| SQS Standard | Queue (pull) | Best effort | At-least-once (duplicates possible) | Buffering, decoupling, near-unlimited throughput |
| SQS FIFO | Queue (pull) | Strict per **message group ID** | Exactly-once processing (5-min deduplication window via dedup ID or content-based dedup) | Ordered processing per entity (order ID, account ID) |
| SNS Standard | Pub/sub (push) | None | At-least-once | Fan-out to many subscribers (SQS, Lambda, HTTP, email, SMS) |
| SNS FIFO | Pub/sub | Ordered per group | Dedup | Ordered fan-out; subscribers must be SQS (FIFO or standard) |
| EventBridge | Event bus with rules | None | At-least-once, retries up to 24 h, DLQ | Routing by content, SaaS sources, cross-account/Region, schema registry, archive/replay |
| Kinesis Data Streams | Ordered log | Per **partition key** (shard) | At-least-once; consumers re-read | Real-time streaming, replay, multiple consumers reading same data |
| Amazon MSK | Kafka log | Per partition | At-least-once / exactly-once with Kafka transactions | Existing Kafka apps, Kafka ecosystem |
| Amazon MQ | ActiveMQ / RabbitMQ broker | Per queue | Depends on protocol | Lift-and-shift apps using JMS, AMQP, MQTT, STOMP, OpenWire |

Key facts:
- **SQS**: visibility timeout default 30 s (max 12 h); retention 1 min–14 days (default 4 days); long polling up to 20 s; max message size raised to 1 MiB in 2025 (larger payloads → S3 + pointer, "claim check" pattern); DLQ via redrive policy (`maxReceiveCount`); DLQ redrive back to source queue.
- **SQS FIFO throughput**: 300 msg/s per API action without batching, 3,000 with batching; **high-throughput mode** for much higher rates (partitions by message group; up to 70,000 TPS per API action in the largest Regions, lower elsewhere). Use many message group IDs to parallelise.
- **Idempotency** is your job with at-least-once services: store a processed-message key (DynamoDB conditional write, `attribute_not_exists`), or use Powertools for AWS Lambda idempotency utility.
- **Kinesis shard**: 1 MB/s or 1,000 records/s write; 2 MB/s read shared across consumers, or 2 MB/s **per consumer** with **enhanced fan-out**. Retention 24 h default up to 365 days. On-demand capacity mode removes shard management. Hot shards = bad partition key.
- **SNS → SQS fan-out** is the classic pattern: one event, independent queues per consumer, each with its own retries and DLQ. Use **SNS subscription filter policies** so each queue receives only relevant messages.
- **EventBridge vs SNS**: EventBridge for content-based routing across many targets/accounts and AWS service events; SNS for high-throughput simple fan-out and mobile/SMS/email.
- **EventBridge Pipes**: point-to-point source → filter → enrich → target (e.g., DynamoDB stream → Step Functions) without Lambda glue code.
- **EventBridge Scheduler**: one-time or recurring schedules at scale (replaces cron Lambdas).

### 1.1.2 Stateless applications with externalized state

- Keep compute nodes disposable: session state in **ElastiCache (Valkey/Redis OSS)**, **DynamoDB** (with TTL) or JWT tokens; files in **S3**/**EFS**.
- ALB **sticky sessions** are a smell for stateful apps; the exam prefers externalized sessions so Auto Scaling can terminate any instance.
- **DynamoDB TTL** to expire sessions for free. **DAX** for microsecond reads on DynamoDB.

### 1.1.3 Serverless data processing and analysis pipelines

Typical pattern: Producers → **Kinesis Data Streams** or **Amazon Data Firehose** → S3 (Parquet, partitioned) → **AWS Glue** Data Catalog (crawler or schema) → **Athena** / Redshift Spectrum → QuickSight.
- **Firehose**: fully managed delivery to S3, Redshift, OpenSearch, Splunk, HTTP, Apache Iceberg tables; buffering by size/time; Lambda transformation; format conversion to Parquet/ORC; dynamic partitioning.
- **Glue**: serverless Spark/Python ETL, Glue Data Catalog (Hive-compatible metastore), crawlers, Glue Data Quality, job bookmarks for incremental processing.
- **Athena**: serverless SQL on S3; cost per TB scanned → use **columnar formats + partitioning + compression**; partition projection; workgroups for cost controls; federated query via Lambda connectors.
- **Lambda** with Kinesis/DynamoDB Streams: batch size, batch window, parallelization factor (up to 10 per shard), `BisectBatchOnFunctionError`, `ReportBatchItemFailures`, on-failure destination.

### 1.1.4 Durable multi-step workflows

| Option | Use when |
|---|---|
| **Step Functions Standard** | Long-running (up to 1 year), exactly-once workflow execution, auditable history, human approval (`.waitForTaskToken`), priced per state transition |
| **Step Functions Express** | High-volume, short (≤5 min), at-least-once (async) or at-most-once (sync), priced by duration/requests — e.g., IoT ingestion, stream processing |
| **Lambda durable functions** (GA Dec 2025) | Multi-step logic written as code inside a Lambda function; checkpoints progress, recovers from failures, can suspend for up to one year (e.g., waiting on a human) — https://aws.amazon.com/about-aws/whats-new/2025/12/lambda-durable-multi-step-applications-ai-workflows/ |
| SQS + Lambda chains | Simple decoupled steps without orchestration visibility |

Step Functions essentials: `Retry` with `BackoffRate`/`MaxAttempts`/`JitterStrategy`, `Catch` for fallback, **Map** state (inline or **Distributed Map** for up to millions of S3 objects), **Parallel**, **Choice**, **Wait**, direct **SDK integrations** with 200+ services (no Lambda needed), `.sync` (wait for job completion), `.waitForTaskToken` (callback). **Saga pattern**: compensating steps in `Catch` blocks for distributed transactions.

### 1.1.5 Cross-account and cross-Region event routing

- EventBridge **event bus resource policy** allows other accounts / the whole org (`aws:PrincipalOrgID`) to `PutEvents`.
- A rule's **target can be an event bus in another account or Region** → central "event hub" account. Rules on the receiving bus route further.
- Common use: forward all `aws.guardduty`, `aws.securityhub`, `aws.health` events from every account to a central security/ops bus.
- **Global endpoints** for EventBridge: active/passive failover of custom buses across two Regions using a Route 53 health check, with optional event replication.

### 1.1.6 Container orchestration

| Choose | When |
|---|---|
| **ECS on Fargate** | Least ops, no servers, AWS-native, per-task pricing |
| **ECS on EC2** | GPU, specific instance types, daemon tasks, cost with Spot/RIs, higher density |
| **EKS** | Kubernetes required (portability, Helm, operators, CNCF tooling, existing K8s skills) |
| **EKS Auto Mode** | Kubernetes with AWS managing nodes, scaling (Karpenter-based), networking, storage add-ons |
| **ECS Anywhere / EKS Anywhere / EKS Hybrid Nodes** | Run on-premises with AWS control plane/tooling |

- ECS: **task role** (app permissions) vs **task execution role** (pull ECR image, write logs, read secrets). Secrets injected from Secrets Manager / Parameter Store in the task definition.
- ECS **capacity providers** (Fargate, Fargate Spot, ASG with managed scaling). Mix e.g. base 2 on Fargate + weight on Fargate Spot.
- Networking: `awsvpc` mode gives each task an ENI and its own security group.

### 1.1.7 Service mesh and service-to-service communication

| Option | What it is | Pick when |
|---|---|---|
| **Amazon VPC Lattice** | Managed application networking: service networks, services, target groups (EC2, IP, Lambda, ECS, EKS via Gateway API controller, ALB). IAM **auth policies** (SigV4), cross-VPC and cross-account (share via **RAM**) **without** VPC peering/TGW, works with overlapping CIDRs | Many microservices across many VPCs/accounts, mixed compute types, want IAM auth between services |
| **ECS Service Connect** | ECS-native service discovery + proxy (Envoy managed by ECS) using Cloud Map namespaces, with traffic metrics, retries, timeouts | ECS-only microservices needing discovery, resilience and telemetry with minimal effort |
| **AWS Cloud Map** | Service registry (DNS/API discovery) | Discovery only |
| AWS App Mesh | Envoy-based mesh | **Discontinued: support ended 30 Sep 2026** and the console and resources are no longer accessible. Migrate to Service Connect or VPC Lattice; never choose it for new designs |

### 1.1.8 Container image management (ECR)

- **Scanning**: *Basic* (OS package CVEs, on push or manual) or **Enhanced** (Amazon Inspector: continuous scanning, OS + programming-language packages, findings re-evaluated when new CVEs appear).
- **Lifecycle policies**: expire untagged images after N days, keep last N tagged images → storage cost control.
- **Tag immutability** to prevent overwriting `:prod`/`:v1.2`; prefer immutable digests in deployments.
- **Replication**: cross-Region and cross-account (registry-level replication rules).
- **Pull-through cache** for ECR Public, Kubernetes registry, Quay, Docker Hub, GitHub, GitLab, Azure Container Registry, Chainguard, and another private ECR registry (cross-account/Region) — avoids rate limits and keeps images private.
- **Image signing**: ECR **managed signing** (signs on push with AWS Signer, recommended) or manual signing with Notation + AWS Signer; verify in EKS with an admission controller (e.g., Kyverno/Ratify) and in ECS via policy checks in the pipeline.
- Repository policies for cross-account pull; KMS encryption.

### 1.1.9 Auto scaling for serverless and containers

- **Lambda**: account concurrency (default 1,000 per Region, new accounts start lower, raise via quota); **reserved concurrency** (guarantee and cap for a function, protects downstream DBs); **provisioned concurrency** (pre-initialized, removes cold starts; can be scaled with Application Auto Scaling, scheduled or target tracking); **SnapStart** (Java 11+, Python 3.12+, .NET 8+) to cut cold start.
- **Application Auto Scaling** scales: ECS services, DynamoDB tables/GSIs, Aurora replicas, Lambda provisioned concurrency, SageMaker AI endpoint variants, EMR, Spot Fleet, MSK storage, Comprehend, ElastiCache, Keyspaces, Neptune, WorkSpaces pools, WorkSpaces Applications (formerly AppStream 2.0) fleets, custom resources.
- **ECS service auto scaling**: target tracking on CPU/memory/`ALBRequestCountPerTarget`, step scaling, scheduled. Cluster capacity via capacity provider managed scaling.
- **EKS**: **HPA** (pods by CPU/memory/custom metrics), **VPA**, **Cluster Autoscaler** (scales node groups/ASGs) vs **Karpenter** (provisions right-sized nodes directly, faster, consolidation, Spot diversification). KEDA for event-driven pod scaling (e.g., SQS queue depth).
- Queue-based scaling: scale on **backlog per instance** = `ApproximateNumberOfMessagesVisible / running tasks` vs target.

### 1.1.10 Ingress patterns

| Ingress | Layer | Use |
|---|---|---|
| **ALB** | 7 (HTTP/HTTPS/gRPC) | Path/host/header routing, OIDC/Cognito auth, WAF, Lambda targets, weighted target groups (blue/green), mTLS |
| **NLB** | 4 (TCP/UDP/TLS) | Millions of req/s, ultra-low latency, **static IP / Elastic IP per AZ**, preserve source IP, PrivateLink endpoint services, security groups now supported |
| **GWLB** | 3 (GENEVE, port 6081) | Insert third-party firewalls/IDS transparently |
| **API Gateway REST** | API mgmt | API keys, usage plans, request validation, caching, WAF, private APIs, resource policies, mTLS, canary stage |
| **API Gateway HTTP** | API mgmt (lighter) | Lower cost/latency, JWT authorizers, fewer features |
| **API Gateway WebSocket** | Bidirectional | Chat, live dashboards; `$connect/$disconnect/$default`, `@connections` API to push to clients |
| **AWS Load Balancer Controller** (EKS) | — | Kubernetes Ingress → ALB, Service type LoadBalancer → NLB, IP target mode to pods |

API Gateway limits to remember: integration timeout default 29 s (can be raised for REST regional/private APIs via quota), payload 10 MB. Lambda function URLs for single-function HTTPS endpoints without API features.

### 1.1.11 Edge architectures

| Feature | CloudFront Functions | Lambda@Edge |
|---|---|---|
| Runtime | JavaScript (lightweight) | Node.js, Python |
| Triggers | Viewer request / viewer response only | Viewer + origin request/response |
| Execution time | Sub-millisecond | Up to 30 s for viewer and origin events (older material says 5 s for viewer events) |
| Network/body access | One network call per invocation, only to an origin on the same distribution (added Nov 2026); no body access | Network calls to any destination, request body access |
| Scale/cost | Millions req/s, cheapest | Higher cost |
| Use | Header rewrites, URL redirects, cache-key normalization, simple auth token checks, A/B cookies | Auth calls to external IdP, origin selection by content, image transforms, SSR |

- **CloudFront KeyValueStore**: low-latency key-value data for CloudFront Functions (redirect maps, feature flags).
- **Origin Access Control (OAC)** to lock S3 origins (replaces OAI; supports SSE-KMS). For custom origins: custom header secret + WAF, or **VPC origins** (CloudFront to private ALB/NLB/EC2 in private subnets).
- **Origin groups** for origin failover (on configured status codes; connection failures and timeouts count when 503/504 are selected; GET/HEAD/OPTIONS only).
- Signed URLs (single file) vs signed cookies (many files). Field-level encryption for sensitive form fields.
- **Global Accelerator** for non-HTTP (TCP/UDP), static anycast IPs, fast regional failover — it does **not** cache.

### 1.1.12 Real-time and pub/sub

- **API Gateway WebSocket APIs** + Lambda + DynamoDB connection table.
- **AWS AppSync** GraphQL subscriptions / **AppSync Events** for serverless WebSocket pub/sub.
- **IoT Core** MQTT is not on the C03 in-scope list (AppSync is not listed either; the list is non-exhaustive). The guide's own example is API Gateway WebSocket APIs.
- Push fan-out at scale: SNS → SQS; stream: Kinesis/MSK.

### 1.1.13 Multi-tenant SaaS isolation

| Model | Description | Trade-off |
|---|---|---|
| **Silo** | Per-tenant account/VPC/stack/DB | Strongest isolation, per-tenant cost visibility, highest cost and ops |
| **Pool** | Shared infrastructure, tenant ID in every row/request | Cheapest, noisy-neighbour risk, isolation enforced in code/policy |
| **Bridge / hybrid** | Pool for most tiers, silo for premium tenants or the data tier | Balance |

Isolation mechanisms:
- **Tenant context** from **Cognito** (custom attribute / groups in JWT, or one user pool per tenant), passed through API Gateway authorizer.
- **ABAC with dynamically scoped credentials**: assume a role with session tags (`tenant_id`) and policies using `${aws:PrincipalTag/tenant_id}` — e.g., DynamoDB `dynamodb:LeadingKeys` condition, S3 prefix per tenant.
- **Row-level security (RLS)** in Aurora/RDS PostgreSQL (`CREATE POLICY ... USING (tenant_id = current_setting('app.tenant'))`), Redshift RLS, Lake Formation row/cell filters.
- **Tenant-specific KMS keys** (per-tenant customer managed key, formerly called CMK) for cryptographic isolation and crypto-shredding on offboarding.
- Throttling per tenant: API Gateway usage plans per tenant API key. Cost per tenant: tags + split cost allocation, or metered usage events.
- Account-per-tenant with **Organizations** for regulated or large tenants.

---

## Task 1.2 — Integrate AI and ML services into architectures

### 1.2.1 Generative AI with Amazon Bedrock

- Fully managed access to foundation models (Anthropic Claude, Amazon Nova, Meta Llama, Mistral, Cohere, AI21, DeepSeek, OpenAI and others) through `InvokeModel` / **`Converse`** API (unified across models) and streaming variants.
- **Inference options**:
  - On-demand (pay per token).
  - **Cross-Region inference profiles** (geographic, e.g., US/EU/APAC, or global): Bedrock routes requests to other Regions in the profile for higher throughput/availability; no extra routing charge, and global profiles are priced about 10% lower. Check data residency: geographic profiles keep processing within that geography.
  - **Provisioned Throughput** (model units, commitment) for guaranteed capacity. Custom models use Provisioned Throughput or, for supported models, an on-demand custom model deployment.
  - **Batch inference**: asynchronous jobs from S3, discounted compared with on-demand (≈50% for supported models).
  - Service tiers (Reserved / Priority / Standard / Flex): Reserved reserves tokens-per-minute capacity for 1 or 3 months, Priority costs more for faster responses, Flex is discounted for latency-tolerant work. Support varies by model.
- **Prompt caching** reduces latency and cost for repeated long prefixes (system prompts, documents).
- **Intelligent prompt routing** routes each request between models in the same family based on predicted response quality and cost.
- **Security/networking**: IAM per model ARN (`bedrock:InvokeModel` on specific `foundation-model/...` or inference profile ARNs), **VPC interface endpoints (PrivateLink)**, KMS for customer data, data is not used to train base models.
- **Multi-account patterns**: central "AI platform" account exposing Bedrock through API Gateway/Lambda with per-team quotas, or each workload account calling Bedrock directly with SCPs restricting allowed models/Regions (`bedrock:InvokeModel` deny unless model ARN in allow list). **Application inference profiles** with tags for per-team cost allocation.
- **Model invocation logging** to CloudWatch Logs and/or S3 (prompts and responses) — required for audit (Domain 2).

### 1.2.2 AI agents and tool use

- **Amazon Bedrock Agents**: managed agent with action groups (Lambda or OpenAPI schemas), knowledge bases, return-of-control, multi-agent collaboration (supervisor agent).
- **Amazon Bedrock AgentCore** (framework- and model-agnostic platform to run agents in production):
  - **Runtime** — serverless, session-isolated hosting for agents built with any framework (Strands Agents, LangGraph, CrewAI, LlamaIndex), long-running sessions.
  - **Gateway** — turns APIs, Lambda functions and existing services into **MCP**-compatible tools for agents.
  - **Identity** — agent identity and credential management: inbound auth (Cognito/OIDC IdPs) and outbound OAuth/API-key access to third-party and AWS resources on behalf of users.
  - **Memory** — short-term and long-term memory.
  - **Code Interpreter** and **Browser** tools — sandboxed execution and web interaction.
  - **Observability** — traces/metrics via CloudWatch (OpenTelemetry).
  - **Policy** — deterministic controls over what tools agents may call.
  - Newer services: **Harness** (managed agent loop in one API call), **Evaluations** (agent quality scoring), **Optimization** (recommendations and A/B tests), **Registry** (catalog of agents, MCP servers and tools) and **Payments**.
- Pattern: user → API → AgentCore Runtime agent → Gateway tools (Lambda/APIs) + Knowledge Base retrieval; Identity for delegated OAuth; Guardrails on model I/O; Step Functions for human approval of high-risk actions.

### 1.2.3 ML inference with SageMaker AI

| Endpoint type | Use |
|---|---|
| **Real-time** | Low-latency, steady traffic; Auto Scaling; multi-model endpoints (many models on one endpoint) and inference components |
| **Serverless inference** | Intermittent traffic, tolerates cold starts, pay per use |
| **Asynchronous inference** | Large payloads (up to 1 GB), long processing (up to 1 h), queue-based, can scale to zero |
| **Batch transform** | Offline scoring of a dataset in S3, no persistent endpoint |

- Deployment guardrails: blue/green with canary or linear traffic shifting and auto-rollback on CloudWatch alarms; shadow tests.
- **SageMaker Model Monitor**: data quality, model quality, bias drift, feature attribution drift.
- **SageMaker Savings Plans** for steady inference.

### 1.2.4 RAG (Retrieval-Augmented Generation)

- **Bedrock Knowledge Bases** come in two types. A **Bedrock Managed Knowledge Base** (AWS's recommended option) runs the datastore, embeddings and reranking for you, adds agentic retrieval and has 7 native connectors (S3, SharePoint, Confluence, Web Crawler, Google Drive, OneDrive, custom). A **customer-managed knowledge base** uses a vector store you choose: since 30 Sep 2026 you can create only S3 and custom connectors on it (existing Confluence, SharePoint, Salesforce and Web Crawler connectors keep working). Customer-managed features: chunking (default, fixed, hierarchical, semantic, none, custom Lambda), embeddings (Titan / Cohere), retrieval APIs (`Retrieve`, `RetrieveAndGenerate`), metadata filtering, reranking, citations.
- **Vector store options** (customer-managed KBs): **OpenSearch Serverless**, **Amazon S3 Vectors** (cost-optimized; suits large corpora with less frequent queries), **Aurora PostgreSQL (pgvector)**, Neptune Analytics (GraphRAG), OpenSearch managed clusters, plus partners (Pinecone, Redis Enterprise Cloud, MongoDB Atlas). Quick-create is available for OpenSearch Serverless, Aurora PostgreSQL Serverless, Neptune Analytics and S3 Vectors.
- **Structured data**: Knowledge Bases can generate SQL against Redshift (natural-language-to-SQL).
- Ingestion strategy: sync jobs when sources change (event-driven via EventBridge/S3 events), metadata files for filtering per tenant/department, document-level access control via metadata filters.
- Retrieval tuning: chunk size/overlap, hybrid search (semantic + keyword), number of results, reranker models, query decomposition.
- RAG vs fine-tuning: RAG for **fresh/proprietary facts with citations**; fine-tuning/continued pre-training for style/domain language (training is out of scope; know when it's the wrong answer).

---

## Task 1.3 — Design hybrid cloud integration patterns

### 1.3.1 Hybrid connectivity with redundancy

**AWS Direct Connect (DX)**
- Dedicated connections 1, 10, 100 Gbps (400 Gbps in select locations); hosted connections from partners 50 Mbps–25 Gbps.
- **Virtual interfaces**: *Private VIF* (one VPC via VGW, or many via DX Gateway), *Transit VIF* (to TGW via DX Gateway), *Public VIF* (AWS public endpoints such as S3, plus VPN over public VIF).
- **Direct Connect Gateway**: global; connect DX to VGWs, TGWs or a Cloud WAN core network in any Region (not China). Does not route VPC-to-VPC (one exception: an on-premises supernet advertised over the same VIF).
- **SiteLink**: send traffic between your on-prem sites over the AWS backbone through DX locations.
- **Encryption**: DX is not encrypted by default. Options: **MACsec** (layer 2, on dedicated 10/100/400 Gbps at supported locations) or **Site-to-Site VPN over DX** (IPsec, public VIF or private IP VPN over transit VIF).
- **Resiliency models** (DX Resiliency Toolkit):
  - *Maximum resiliency*: 2 connections at each of 2 DX locations (4 total) — critical production.
  - *High resiliency*: 1 connection at each of 2 locations.
  - *Development and test*: 2 connections at 1 location.
- Backup with **Site-to-Site VPN**: DX preferred via BGP (more specific prefixes or AS_PATH prepend / local preference); VPN takes over on DX failure. Use **BFD** for fast failover detection.
- **LAG** bundles connections at one location (not cross-location redundancy).

**AWS Site-to-Site VPN**
- 2 IPsec tunnels per connection (each to a different AWS endpoint). Standard tunnel ~1.25 Gbps; **Large bandwidth tunnels** (up to 5 Gbps per tunnel) only on TGW/Cloud WAN attachments.
- Terminate on **VGW** (single VPC) or **TGW** (many VPCs; **ECMP** across multiple VPN connections aggregates bandwidth — not supported on VGW).
- **Accelerated VPN** routes through Global Accelerator edge locations (TGW only).
- Dynamic (BGP) vs static routing. **AWS Client VPN** for users (OpenVPN-based).

**Transit Gateway (TGW)**
- Regional hub for VPCs, VPN, DX (transit VIF), Connect (GRE + BGP SD-WAN), peering (intra- or inter-Region, static routes).
- Multiple **route tables** with associations and propagations → segmentation (prod / non-prod / shared / inspection).
- **Appliance mode** on the inspection VPC attachment keeps flows symmetric through stateful firewalls across AZs.
- Share with other accounts via **RAM**. Charges: per attachment-hour + per-GB processed.

**AWS Cloud WAN**
- Managed global WAN with a central **core network policy** (JSON): segments, edge locations (Regions), attachment policies (auto-assign attachments to segments by tags), segment sharing, network function groups for service insertion (inspection).
- Choose Cloud WAN over many peered TGWs when you have **many Regions + on-prem sites** and want policy-based, centrally managed global routing.

### 1.3.2 Hybrid data synchronization

| Need | Service |
|---|---|
| Online bulk/periodic copy NFS/SMB/HDFS/object → S3/EFS/FSx (or between AWS storage, or other clouds) | **AWS DataSync** (agent on-prem, scheduling, integrity checks, bandwidth throttling, encryption in transit, over DX/VPN/internet; enhanced mode for higher scale) |
| On-prem apps need local file/block access backed by AWS | **AWS Storage Gateway**: *S3 File Gateway* (NFS/SMB → S3 objects), *FSx File Gateway* (local cache for FSx for Windows; no longer available to new customers since 28 Oct 2024), *Volume Gateway* (iSCSI; cached or stored volumes, EBS snapshots), *Tape Gateway* (VTL to S3/Glacier for backup software) |
| Partners exchanging files via SFTP/FTPS/FTP/AS2 | **AWS Transfer Family** (managed endpoints to S3/EFS, custom IdP via Lambda, managed workflows, SFTP connectors to remote servers) |
| Offline physical transfer of very large datasets | **AWS Data Transfer Terminal** (physical locations where you bring storage devices to upload at high speed into AWS) |
| Database replication | **AWS DMS** with CDC |

### 1.3.3 Integration patterns for legacy modernization

- **API Gateway** as façade over legacy (HTTP integration, VPC link to NLB/ALB on-prem via DX), request/response **mapping templates (VTL)** to transform SOAP/XML ↔ JSON.
- **Lambda** for transformation and protocol adaptation.
- **Amazon MQ** to keep JMS/AMQP/MQTT clients unchanged while moving the broker to AWS; network of brokers; active/standby across AZs.
- **Amazon AppFlow** for SaaS ↔ AWS data flows (Salesforce, SAP, ServiceNow → S3/Redshift) with transformations, no code.
- **Strangler fig** pattern (see Domain 4).

### 1.3.4 Hybrid DNS

- **Route 53 Resolver** (`.2` resolver in every VPC) answers for private hosted zones and public DNS.
- **Inbound endpoint**: on-prem DNS servers forward AWS domains (e.g., `aws.corp.example.com`) to ENI IPs in the VPC.
- **Outbound endpoint + forwarding rules**: VPC resolver forwards `corp.example.com` to on-prem DNS. **Share rules with RAM** across accounts; associate rules with VPCs.
- Best practice: endpoints in a **central networking/shared-services VPC**, rules shared org-wide. **Route 53 Profiles** bundle PHZ associations, resolver rules and DNS Firewall rule groups and share them to many VPCs/accounts in one go.
- **Private hosted zones (PHZ)**: associate with VPCs (cross-account association via `CreateVPCAssociationAuthorization` + `AssociateVPCWithHostedZone`). Requires `enableDnsHostnames` and `enableDnsSupport`.
- **Split-horizon DNS**: same name in a public zone and a PHZ; VPC clients get private answers, internet gets public ones.
- **Conditional forwarding**: on-prem forwards only specific domains to the inbound endpoint.
- **Route 53 Resolver DNS Firewall**: block/allow domains for outbound DNS queries (data exfiltration control).
- Resolver query logging to CloudWatch Logs/S3/Firehose.

### 1.3.5 Hybrid compute

| Service | When |
|---|---|
| **AWS Outposts** (racks/servers) | AWS infrastructure in your data centre: low latency to on-prem systems, local data processing, data residency; EC2, EBS, S3 on Outposts, ECS, EKS, RDS, EMR, ElastiCache on racks. Needs a reliable service link to the parent Region |
| **AWS Local Zones** | AWS-operated infrastructure in metro areas for single-digit-ms latency to end users (media rendering, gaming, real-time apps) or local residency; extend a VPC with a Local Zone subnet |
| **ECS Anywhere** | Run ECS tasks on your own servers/VMs, managed by the ECS control plane (SSM agent registration) |
| **EKS Anywhere** | Run AWS's Kubernetes distribution on your own infrastructure, managed by you (optional support subscription) |
| **EKS Hybrid Nodes** | Use on-prem machines as worker nodes of an EKS cluster running in the Region |

---

## Task 1.4 — Design network architectures

### 1.4.1 Multi-VPC connectivity

| Option | Transitive | Scale | Overlapping CIDRs | Cost | Use |
|---|---|---|---|---|---|
| **VPC peering** | No | Mesh gets unmanageable (n(n-1)/2) | No | No hourly; data transfer only (same-AZ free) | Few VPCs, high throughput, lowest latency |
| **Transit Gateway** | Yes (route tables) | Thousands of attachments | No (without NAT) | Hourly + per-GB | Hub-and-spoke, hybrid, central inspection |
| **Cloud WAN** | Yes (segments) | Global | No | Per core edge + attachment + data | Global multi-Region WAN |
| **PrivateLink** (endpoint services) | N/A (service-level, unidirectional) | Many consumers | **Yes** | Per endpoint-hour + per-GB | Expose one service to many VPCs/accounts/customers |
| **VPC Lattice** | Service-level | Many | **Yes** | Per service-hour + per-GB + requests | Microservices across VPCs/accounts with IAM auth |
| **Shared VPC (RAM subnet sharing)** | N/A | — | — | No extra | Central network team owns VPC, app accounts launch into shared subnets |

- **PrivateLink**: provider puts an **NLB** (or GWLB) behind a VPC endpoint service; consumers create **interface endpoints**; acceptance and allow-listed principals; private DNS names with domain verification. Cross-Region connectivity is now supported for endpoint services.
- **Gateway endpoints**: S3 and DynamoDB only, free, route-table based, same Region only, not reachable from on-prem/peered VPCs. **Interface endpoints for S3** are needed for on-prem access via DX/VPN.
- **Endpoint policies** restrict what can be done through the endpoint (data perimeter).

### 1.4.2 VPC design, IPAM and segmentation

- Size VPCs and subnets for growth; max VPC CIDR /16, min /28; AWS reserves 5 IPs per subnet; you can add secondary CIDRs.
- Plan non-overlapping RFC 1918 space across Regions/accounts and on-prem → use **Amazon VPC IP Address Manager (IPAM)**: hierarchical pools (top-level → Regional → environment), allocation rules (size, tags), shared via RAM, compliance monitoring of overlaps, public IP insights, integration with Organizations.
- Subnet tiers per AZ: public (ALB, NAT GW), private app, private data, plus TGW attachment subnets (/28).
- NAT Gateway per AZ for resilience (a single NAT GW is an AZ-level SPOF and causes cross-AZ charges). **Regional NAT gateway** availability mode for simplified multi-AZ NAT.
- For overlapping IPs: **private NAT gateway** (NAT to a routable range), PrivateLink, or VPC Lattice.

### 1.4.3 Network security architecture

- **Security groups**: stateful, allow rules only, instance/ENI level, can reference other SGs (incl. across peered VPCs in same Region). **Network ACLs**: stateless, subnet level, allow + deny, ordered rules, need ephemeral port return rules (1024–65535). Use NACL deny for blocking specific IP ranges quickly.
- **AWS Network Firewall**: managed stateful/stateless firewall (Suricata-compatible rules, domain allow/deny lists, TLS inspection, IPS). Deployment models:
  - *Distributed*: firewall endpoints in each VPC.
  - *Centralized*: inspection VPC attached to TGW (enable **appliance mode**), or Cloud WAN service insertion. Also TGW-native firewall attachment option.
  - *Combined* with a centralized egress VPC (NAT GWs).
- **Gateway Load Balancer**: bump-in-the-wire for third-party appliances (Palo Alto, Fortinet, Check Point) with GWLB endpoints in route tables.
- **AWS WAF**: on CloudFront, ALB, API Gateway REST APIs, AppSync, Cognito, App Runner, Verified Access, Amplify, AgentCore Gateway. Managed rule groups (Core rule set, Known bad inputs, SQLi, IP reputation, Bot Control, Account Takeover Prevention, Account Creation Fraud Prevention), rate-based rules, geo match, CAPTCHA/Challenge. Manage centrally with **Firewall Manager**.
- **AWS Shield Standard** (free, L3/L4) vs **Shield Advanced** (cost protection, Shield Response Team (SRT, formerly DDoS Response Team), L7 auto mitigation with WAF, health-based detection, per-org subscription).
- **VPC Flow Logs**: VPC/subnet/ENI; to CloudWatch Logs, S3 or Firehose; custom formats (e.g., `pkt-srcaddr`, `flow-direction`, `traffic-path`); metadata only — not packet payloads. **Traffic Mirroring** for full packet capture. **Reachability Analyzer** (path analysis between two endpoints) and **Network Access Analyzer** (find unintended network paths) for troubleshooting.

### 1.4.4 IPv6 and dual-stack

- VPCs get an Amazon-provided /56 (or BYOIP / IPAM pools, /44–/60); subnets typically /64 (allowed /44–/64). Amazon-provided IPv6 addresses are **globally unique and public-routable**; control inbound with SGs/NACLs. IPAM can also allocate private IPv6 ranges (ULA or private GUA) that AWS never advertises to the internet.
- **Egress-only internet gateway**: outbound-only IPv6 (the NAT equivalent for IPv6).
- **IPv6-only subnets** + **DNS64 + NAT64** (on NAT gateway) so IPv6-only workloads reach IPv4-only services.
- Dual-stack ALB/NLB, CloudFront, Global Accelerator, API Gateway, and dual-stack S3/other endpoints.
- Migration path: enable dual-stack on VPC/subnets → dual-stack load balancers and DNS AAAA records → update SGs/NACLs/route tables for `::/0` → move workloads to IPv6-only where dependencies support it. Motivation: IPv4 exhaustion, and **public IPv4 addresses are charged hourly** (since Feb 2024).

### 1.4.5 Global traffic routing

**Route 53 routing policies**

| Policy | Behavior |
|---|---|
| Simple | One record, multiple values returned randomly, no health checks |
| Weighted | % split (canary, blue/green) |
| Latency | Lowest latency Region for the user |
| Failover | Active/passive with health checks |
| Geolocation | By continent/country/state — compliance, localization; add a default record, or unmatched locations get no answer |
| Geoproximity | By distance with **bias** to grow/shrink a Region's area (standard records since Jan 2024; previously Traffic Flow only) |
| IP-based | By client CIDR (e.g., route ISP ranges to specific endpoints) |
| Multivalue answer | Up to 8 healthy records, client-side load balancing |

- **Health checks**: endpoint (HTTP/HTTPS/TCP, string matching), **calculated** (combine child checks), **CloudWatch alarm**-based (for private resources). Health checkers are outside VPCs.
- **Alias records**: to ELB, CloudFront, API Gateway, S3 website, Global Accelerator, other records; free queries; works at zone apex.
- **Global Accelerator**: 2 static anycast IPs, traffic dials per endpoint group (Region), endpoint weights, health-check failover typically within seconds, client IP preservation for ALB, EC2 and NLBs with security groups, custom routing accelerators (map users to specific EC2 ports, e.g., gaming).
- Choose GA when you need static IPs, non-HTTP protocols or faster failover than DNS TTL; choose CloudFront for caching and HTTP features.

---

## Task 1.5 — Design data, storage, and database architectures

### 1.5.1 Data lake and lakehouse

- **S3** as the storage layer (raw/bronze → curated/silver → consumption/gold zones).
- **AWS Glue Data Catalog** for schemas; **AWS Lake Formation** for fine-grained permissions (database/table/column/row/cell), **LF-Tags** (tag-based access control at scale), cross-account sharing, governed access for Athena, Redshift Spectrum, EMR, Glue.
- **Apache Iceberg** open table format: ACID transactions, schema evolution, time travel, hidden partitioning, row-level updates/deletes (GDPR deletes). Supported by Athena, Glue, EMR, Redshift, Firehose. **Amazon S3 Tables** (table buckets) provide managed Iceberg tables with automatic compaction and snapshot management.
- **Redshift Spectrum** queries S3 data from Redshift; Redshift **data sharing** across clusters/accounts without copying; Redshift Serverless; zero-ETL integrations from Aurora/RDS/DynamoDB into Redshift.
- **Amazon SageMaker Unified Studio / SageMaker lakehouse** unify data and AI tooling over S3 and Redshift with Iceberg-compatible access (awareness level).

### 1.5.2 Real-time and batch analytics

| Need | Service |
|---|---|
| Kafka-compatible streaming | **Amazon MSK** (provisioned, Serverless, Express brokers; MSK Connect for connectors) |
| AWS-native streaming | Kinesis Data Streams |
| Stream processing (stateful, windows, SQL/Java/Python) | **Amazon Managed Service for Apache Flink** |
| Big data batch (Spark, Hive, Presto, HBase) | **Amazon EMR** (EC2, EKS, Serverless); use Spot for task nodes, instance fleets |
| Data warehouse | **Amazon Redshift** (RA3 with managed storage, Serverless, concurrency scaling, materialized views, streaming ingestion from Kinesis/MSK) |
| SaaS ingestion | **Amazon AppFlow** |
| Search/log analytics | **Amazon OpenSearch Service** (managed or Serverless); UltraWarm/cold storage tiers |

### 1.5.3 Choosing databases (purpose-built)

| Requirement | Service |
|---|---|
| Relational, standard engines, lift-and-shift | **RDS** (MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, Db2) |
| Relational, high performance/availability, fast failover, global | **Aurora** (MySQL/PostgreSQL): 6 copies across 3 AZs, up to 15 read replicas, storage auto-grows to 128 TiB (256 TiB on newer versions), Aurora Serverless v2, Global Database, I/O-Optimized |
| Distributed SQL, active-active multi-Region, strong consistency | **Aurora DSQL** (serverless, PostgreSQL-compatible) |
| Key-value/document at any scale, single-digit ms | **DynamoDB** |
| Microsecond read cache for DynamoDB | **DAX** |
| In-memory cache | **ElastiCache** (Valkey, Redis OSS, Memcached) |
| Durable in-memory primary database (Redis/Valkey API) | **MemoryDB** (multi-AZ transaction log, strongly consistent) |
| MongoDB-compatible documents | **DocumentDB** (elastic clusters for sharding, global clusters) |
| Graph (relationships, fraud, knowledge graphs) | **Neptune** (Gremlin, openCypher, SPARQL); Neptune Analytics |
| Wide-column Cassandra (CQL) | **Keyspaces** |
| Time series | **Timestream** (for InfluxDB; for LiveAnalytics closed to new customers since 20 Jun 2025) |
| OLAP / warehouse | **Redshift** |
| Full-text search, vectors | **OpenSearch** |

### 1.5.4 Database HA and scaling

- **RDS Multi-AZ instance**: synchronous standby in another AZ, not readable, automatic failover (DNS flip, typically 1–2 min).
- **RDS Multi-AZ DB cluster** (MySQL/PostgreSQL): 1 writer + 2 **readable** standbys in 3 AZs, faster failover (typically under 35 s), semi-synchronous.
- **Read replicas**: asynchronous, same or cross-Region, can be promoted (manual) → DR. RDS Proxy for connection pooling and faster failover handling (great for Lambda).
- **Aurora**: replicas share storage (lag typically <100 ms), failover to a replica typically restores service in under 60 s (often under 30 s), failover priority tiers, custom endpoints, Auto Scaling replicas.
- **Aurora Global Database**: storage-level replication to secondary Regions, typical lag under 1 s, RPO ≈ 1 s, RTO ≈ 1 min. **Switchover** (planned, no data loss) vs **failover** (unplanned, managed cross-Region). **Write forwarding** lets secondaries accept writes forwarded to the primary.
- **DynamoDB global tables**: multi-active replication across Regions; default *multi-Region eventual consistency* (last-writer-wins, sub-second typical); **multi-Region strong consistency (MRSC)** option for RPO zero across 3 Regions.
- **DynamoDB** capacity: on-demand vs provisioned with auto scaling; partition key design to avoid hot partitions; GSIs (eventually consistent, separate capacity) and LSIs (created at table creation, strongly consistent reads possible); Streams; PITR (recovery period configurable 1–35 days, default 35); export to S3.
- **ElastiCache**: cluster mode enabled (sharding), Multi-AZ with auto failover, Global Datastore (cross-Region replication, Valkey/Redis OSS), ElastiCache Serverless.

### 1.5.5 Storage by access pattern

| Need | Service |
|---|---|
| Object storage, unlimited, 11 9s durability | **S3** (Standard, Intelligent-Tiering, Standard-IA, One Zone-IA, Glacier Instant Retrieval, Glacier Flexible Retrieval, Glacier Deep Archive, **S3 Express One Zone** for single-digit-ms, high-request workloads in one AZ) |
| Block storage for one instance (Multi-Attach for io1/io2) | **EBS**: gp3 (baseline 3,000 IOPS / 125 MiB/s independent of size, provision more), io2 Block Express (highest IOPS, sub-ms, 99.999% durability), st1 (throughput HDD), sc1 (cold HDD) |
| Shared POSIX file system for Linux, multi-AZ, elastic | **EFS** (Standard / One Zone; IA and Archive classes with lifecycle; Elastic throughput) |
| Windows SMB, AD integration, DFS | **FSx for Windows File Server** |
| HPC, ML training, S3-linked high throughput | **FSx for Lustre** (scratch vs persistent) |
| NetApp features (NFS/SMB/iSCSI, snapshots, SnapMirror, multi-protocol) | **FSx for NetApp ONTAP** |
| ZFS / NFS low latency | **FSx for OpenZFS** |
| Temporary, highest IOPS, lost on stop | **Instance store** |

S3 performance (general purpose buckets): ≥3,500 PUT/COPY/POST/DELETE and 11,000 GET/HEAD requests per second **per partitioned prefix** (reads were 5,500 before Nov 2026, so older questions may use that number); scale by spreading prefixes; multipart upload (recommended >100 MB, required >5 GB); byte-range fetches; **Transfer Acceleration** for long-distance uploads.

### 1.5.6 Caching strategies

- Layers: CloudFront (edge) → API Gateway cache → ElastiCache/DAX (app/data) → DB read replicas.
- Patterns: **lazy loading / cache-aside** (stale possible, only requested data cached), **write-through** (always fresh, writes slower, unused data cached), TTLs to bound staleness; **Russian-doll**/session caching.
- DAX: write-through for DynamoDB, item cache + query cache, no code rewrite beyond the client.

### 1.5.7 Data cataloging and cross-account sharing

- **Glue Data Catalog** resource policies and **Lake Formation** cross-account grants (via RAM) → consumer accounts create resource links and query with Athena/Redshift Spectrum.
- **Data mesh**: producer accounts own data; central governance account holds the catalog and LF permissions; consumers subscribe. **Amazon DataZone** / SageMaker catalog for business data catalog and subscription workflows (awareness).
- **AWS Clean Rooms**: multiple parties analyze combined datasets **without sharing raw data**; analysis rules (aggregation, list, custom), differential privacy, cryptographic computing (C3R), Clean Rooms ML lookalike modeling. Typical: advertiser + publisher audience overlap.
- Redshift data sharing (live, no copy) across accounts/Regions.

---

## Domain 1 decision cheat sheet

| If the question says... | Think... |
|---|---|
| "Exactly-once, ordered per customer" | SQS FIFO with message group ID = customer ID |
| "Replay events from last 7 days, multiple consumers" | Kinesis Data Streams (retention) or EventBridge archive/replay |
| "Route events to other accounts" | EventBridge cross-account bus target + bus policy with `aws:PrincipalOrgID` |
| "Wait for human approval up to days" | Step Functions `.waitForTaskToken` or Lambda durable functions |
| "Process millions of S3 objects in parallel" | Step Functions Distributed Map |
| "Microservices across many accounts with overlapping CIDRs, IAM auth" | VPC Lattice |
| "Expose a service privately to hundreds of customer VPCs" | PrivateLink endpoint service (NLB) |
| "Static IPs, TCP/UDP, fast Regional failover" | Global Accelerator |
| "Modify headers/redirects at edge, cheapest" | CloudFront Functions |
| "Call external auth service at edge" | Lambda@Edge (any destination; CloudFront Functions can call only an origin on the same distribution) |
| "On-prem must resolve AWS private zones" | Route 53 Resolver inbound endpoint + conditional forwarders |
| "AWS must resolve on-prem names, many accounts" | Outbound endpoint + forwarding rules shared via RAM (or Route 53 Profiles) |
| "Encrypt DX at layer 2" | MACsec; otherwise IPsec VPN over DX |
| "Aggregate VPN bandwidth" | TGW + ECMP |
| "Single-digit ms to users in a metro / data in-country without a Region" | Local Zones / Outposts |
| "Inspect all east-west and egress traffic centrally" | TGW + inspection VPC (Network Firewall or GWLB), appliance mode |
| "IPv6-only workloads must reach IPv4 services" | DNS64 + NAT64 on NAT gateway |
| "Global relational DB, RPO ~1 s, RTO ~1 min" | Aurora Global Database |
| "Active-active multi-Region key-value" | DynamoDB global tables (MRSC if zero RPO needed) |
| "RAG over company documents, least ops" | Bedrock Managed Knowledge Base (or a knowledge base with a quick-create vector store) |
| "Agent must call internal APIs as tools" | AgentCore Gateway (MCP) / Bedrock Agents action groups |
| "Analyze combined data with a partner without exposing raw data" | AWS Clean Rooms |
| "Fine-grained column/row access on data lake" | Lake Formation (LF-Tags, data filters) |

## Labs for Domain 1

1. Build SNS → 2 SQS queues with filter policies + DLQ; observe redrive.
2. Step Functions with Retry/Catch, a Map state, and a `.waitForTaskToken` approval via email link.
3. Two VPCs in different accounts connected via VPC Lattice service network shared with RAM.
4. Route 53 Resolver inbound + outbound endpoints between two VPCs (simulate on-prem with one VPC).
5. Bedrock Knowledge Base on an S3 bucket; query with `RetrieveAndGenerate`; add metadata filter.
6. Dual-stack VPC with egress-only IGW and NAT64/DNS64.

## Sources

Checked against public documentation on 29 December 2026.

- Exam guide, Domain 1: https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html
- Exam guide, domains and weights: https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.html
- Exam guide, in-scope services: https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/sap-03-in-scope-services.html
- SQS message quotas: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html
- App Mesh end of support notice: https://docs.aws.amazon.com/app-mesh/latest/userguide/vpc-endpoints.html
- ECR pull through cache: https://docs.aws.amazon.com/AmazonECR/latest/userguide/pull-through-cache.html
- ECR image signing: https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-signing.html
- Application Auto Scaling services: https://docs.aws.amazon.com/autoscaling/application/userguide/integrated-services-list.html
- CloudFront Functions vs Lambda@Edge: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/edge-functions-choosing.html
- CloudFront Functions network calls: https://aws.amazon.com/about-aws/whats-new/2026/11/cloudfront-functions-network-calls/
- CloudFront origin failover: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/high_availability_origin_failover.html
- Bedrock cross-Region inference: https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html
- Bedrock service tiers: https://docs.aws.amazon.com/bedrock/latest/userguide/service-tiers-inference.html
- Bedrock custom model inference: https://docs.aws.amazon.com/bedrock/latest/userguide/model-customization-use.html
- AgentCore services: https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html
- Bedrock KB data source connectors: https://docs.aws.amazon.com/bedrock/latest/userguide/data-source-connectors.html
- Bedrock Managed Knowledge Base: https://docs.aws.amazon.com/bedrock/latest/userguide/kb-build-managed.html
- Site-to-Site VPN quotas: https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-limits.html
- FSx File Gateway availability: https://docs.aws.amazon.com/storagegateway/latest/APIReference/Welcome.html
- Route 53 geoproximity expansion: https://aws.amazon.com/about-aws/whats-new/2024/01/amazon-route-53-expands-geoproximity-routing/
- S3 read request rate increase: https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-increases-read-request-rate/
- DynamoDB PITR: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Point-in-time-recovery.html
- Aurora high availability: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html
- Timestream for LiveAnalytics availability: https://docs.aws.amazon.com/timestream/latest/developerguide/AmazonTimestreamForLiveAnalytics-availability-change.html
- Private IPv6 addressing: https://aws.amazon.com/about-aws/whats-new/2024/08/aws-private-ipv6-addressing-vpcs-subnets
