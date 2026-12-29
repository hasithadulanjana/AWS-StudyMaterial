# SAP-C03 Domain 5 — Operational Excellence and Automation (20%)

Exam guide tasks: 5.1 Design infrastructure as code; 5.2 Design CI/CD and DevSecOps pipelines; 5.3 Design observability and monitoring solutions; 5.4 Design operational automation and resilient systems.

Tip: the DOP-C02 notes in `../DOP-C02/` go deeper on every topic here. Read them for CodePipeline/CodeDeploy/CloudFormation detail.

---

## Task 5.1 — Infrastructure as code

### 5.1.1 Declarative vs imperative IaC

| Tool | Style | Notes |
|---|---|---|
| **CloudFormation** | Declarative JSON/YAML | Stacks, change sets, drift detection, rollback, nested stacks, StackSets, modules, macros, custom resources, **Hooks**, IaC generator (create templates from existing resources), resource import, `DeletionPolicy`/`UpdateReplacePolicy` (Retain/Snapshot/Delete) |
| **AWS CDK** | Imperative code (TypeScript, Python, Java, C#, Go) that **synthesizes** CloudFormation | Constructs L1 (Cfn*), **L2** (sensible defaults), **L3 patterns**; `cdk bootstrap` (assets bucket, ECR repo, deployment roles), `cdk synth/diff/deploy`; **CDK Pipelines** for self-mutating pipelines; unit tests with assertions |
| **AWS SAM** | Declarative CFN transform for serverless | `sam build/deploy/local`, `AutoPublishAlias` + `DeploymentPreference` (CodeDeploy canary/linear for Lambda) |
| Terraform | Declarative HCL (third party) | Valid in exam scenarios (e.g., AFT for Control Tower) |

CloudFormation essentials:
- **Change sets** to preview (including replacement) before executing; `--disable-rollback` / retain resources on failure for debugging; `continue-update-rollback` with `--resources-to-skip` for `UPDATE_ROLLBACK_FAILED`.
- **Stack policies** prevent updates to critical resources; **termination protection**.
- Cross-stack references with **Outputs/Exports** + `Fn::ImportValue` (can't delete exporting stack while imported) vs nested stacks vs SSM parameters.
- **Dynamic references**: `{{resolve:ssm:...}}`, `{{resolve:secretsmanager:...}}` to keep secrets out of templates.

### 5.1.2 Policy as code

| Layer | When it acts | Tool |
|---|---|---|
| Developer / synth time | Before deployment | **CDK Aspects** (visit all constructs, add tags or fail on violations), **cdk-nag** rule packs, **cfn-lint**, **cfn-guard** rules in CI, IAM Access Analyzer custom policy checks |
| Provisioning time (proactive) | During CREATE/UPDATE | **CloudFormation Hooks** (Guard rules, Lambda, or registry hooks; target resources, stacks, change sets, and Cloud Control API; fail or warn mode); Control Tower **proactive controls** are CFN Hooks |
| API time (preventive) | Every API call | **SCPs/RCPs**, declarative policies, IAM permissions boundaries |
| Runtime (detective) | After creation | **AWS Config rules** (+ auto remediation), Security Hub CSPM controls |
| Drift | Changes outside IaC | **CloudFormation drift detection** (stack/StackSet, scheduled via Config rule `cloudformation-stack-drift-detection-check`), re-deploy to revert; CFN **drift-aware change sets** to reconcile |

### 5.1.3 Secrets in IaC

- Never put secrets in templates/parameters defaults/plain environment variables.
- **Secrets Manager**: generate secrets in CloudFormation (`AWS::SecretsManager::Secret` with `GenerateSecretString`), **automatic rotation** (managed rotation for RDS/Aurora/Redshift/DocumentDB, or Lambda rotation functions), RDS `ManageMasterUserPassword` (RDS stores and rotates master password in Secrets Manager), cross-account access via resource policy + KMS CMK, multi-Region secret replication.
- **Parameter Store**: `SecureString` (KMS), standard (free, 4 KB) vs advanced tier (8 KB, parameter policies like expiration), hierarchies; no built-in rotation.
- Reference via dynamic references, `NoEcho` parameters (still visible in some places — prefer dynamic refs), ECS/EKS/Lambda native integration (ECS `secrets`, Secrets Store CSI driver, Lambda Parameters and Secrets extension).

### 5.1.4 Multi-account, multi-Region deployments

- **CloudFormation StackSets**:
  - **Self-managed permissions**: you create `AWSCloudFormationStackSetAdministrationRole` (admin account) and `AWSCloudFormationStackSetExecutionRole` (targets).
  - **Service-managed permissions** (with Organizations): target **OUs**, **automatic deployment** to new accounts joining the OU (and optional removal on leave), delegated administrator.
  - Operation preferences: **max concurrent accounts**, **failure tolerance**, Region concurrency (sequential/parallel), Region order. With failure tolerance 0, one failure cancels the remaining instances.
  - Stack instance overrides per account/Region parameters; drift detection on StackSets.
- Alternatives: CDK Pipelines with stages per account/Region; Control Tower CfCT/AFT for account baselines; Service Catalog portfolios shared to OUs for self-service (still a valid concept though not on C03 in-scope list).

---

## Task 5.2 — CI/CD and DevSecOps pipelines

### 5.2.1 CI/CD orchestration

- **CodeCommit** (Git, GA again since Nov 2025) or **CodeConnections** (GitHub, GitLab, Bitbucket) as source.
- **CodePipeline V2**: stages/actions, **triggers** with Git tag/branch/file-path filters, pipeline-level **variables**, **execution modes** (SUPERSEDED, QUEUED, PARALLEL), stage **conditions** (entry/on-success/on-failure rules, e.g., check CloudWatch alarm, automatic **rollback** of a stage), manual approval actions, invoke Lambda/Step Functions actions, **commands** action (run shell commands without creating a CodeBuild project).
- **CodeBuild**: `buildspec.yml` phases (install, pre_build, build, post_build), artifacts, reports (JUnit, coverage), caching (S3/local), VPC access, privileged mode for Docker builds, batch builds, reserved capacity fleets, **Lambda compute** for fast builds, runners for GitHub Actions/GitLab.
- **CodeDeploy**: EC2/on-prem (in-place or blue/green with ASG), **Lambda** (canary/linear/all-at-once alias shifting), **ECS** (blue/green with test listener, canary/linear); `appspec.yml` lifecycle hooks; automatic rollback on failure or CloudWatch alarms.

### 5.2.2 Security scanning and artifact signing

Typical DevSecOps pipeline:
1. **Pre-commit / PR**: secrets scanning (git-secrets), SAST, IaC scanning (cfn-guard, cfn-nag, Checkov), **Amazon Inspector code security** integrations with GitHub/GitLab (SAST, SCA of dependencies, IaC).
2. **Build**: unit tests, dependency/SCA scan, build image, generate **SBOM**.
3. **Image scan**: push to ECR with **enhanced scanning (Inspector)**; pipeline step queries findings (`inspector2`/ECR `DescribeImageScanFindings`) and **fails on CRITICAL/HIGH**; Inspector **CI/CD scanning** (`inspector-sbomgen` + `ScanSbom` API) to scan before pushing.
4. **Sign**: **AWS Signer** for container images (Notation) and Lambda .zip packages (a code signing config set to `Enforce` blocks untrusted code; the default is `Warn`); **KMS asymmetric keys** (including ML-DSA) for custom artifact signing.
5. **Verify at deploy**: Lambda code signing policy (`Enforce`), EKS admission controller verifying signatures, ECR immutability.
6. **Runtime**: GuardDuty Runtime Monitoring for EKS/ECS/EC2, Inspector continuous scanning.

### 5.2.3 Multi-account / multi-Region pipelines

- **Tooling (deployment) account** hosts the pipeline; target accounts (dev/test/prod) have **cross-account deployment roles** trusted by the tooling account (CloudFormation deploy role + action role).
- Artifact bucket encrypted with a **customer managed KMS key** whose key policy allows the target accounts' roles (AWS managed `aws/s3` key cannot be shared cross-account) + bucket policy granting access.
- Multi-Region: CodePipeline **cross-Region actions** need an artifact store in each Region; CDK Pipelines handle this automatically.
- **Artifact promotion**: build once, promote the same immutable artifact (image digest, versioned S3 object) through environments; manual approvals before prod; ECR cross-account replication or pull permissions.

### 5.2.4 Evaluating AI/ML applications

- **Amazon Bedrock Evaluations**:
  - **Model evaluation**: automatic (built-in metrics: accuracy, robustness, toxicity on datasets), **LLM-as-a-judge** (quality metrics like correctness, completeness, helpfulness; responsible AI metrics like harmfulness, stereotyping, refusal), and **human evaluation** (your team or AWS-managed workforce).
  - **RAG evaluation** of Knowledge Bases or any RAG system: retrieval (context relevance, coverage) and retrieve-and-generate (correctness, faithfulness/hallucination, citation precision).
  - Bring your own inference responses to evaluate models outside Bedrock.
- Put evaluations in the pipeline as a **quality gate** (fail deploy if score drops vs baseline); also evaluate guardrail effectiveness. **AgentCore Evaluations** for agent quality (awareness).
- SageMaker AI: Clarify (bias/explainability), Model Monitor, shadow testing before promoting models. Clarify and Model Monitor have been closed to new customers since 30 July 2026 (see 5.3.5).

### 5.2.5 Deployment strategies with rollback

| Strategy | How | Rollback | Cost/risk |
|---|---|---|---|
| All-at-once / in-place | Replace everywhere | Redeploy previous | Downtime risk |
| Rolling (with additional batch) | Batches | Redeploy, slow | Reduced capacity unless extra batch |
| **Immutable** | New instances/ASG, swap when healthy | Terminate new | Safe, temporary double capacity |
| **Blue/green** | Full new env, switch traffic (ALB weighted target groups, Route 53 weighted, CodeDeploy, Elastic Beanstalk CNAME swap, ECS native blue/green) | Switch back instantly | Double capacity during switch |
| **Canary** | Small % first, then all (Lambda alias weights, CodeDeploy canary, API Gateway canary stage, CloudFront continuous deployment staging distribution) | Auto on alarms | Lowest blast radius |
| **Linear** | Equal increments every N minutes | Auto on alarms | Gradual |
| **Feature flags** | Deploy dark, enable via AppConfig | Toggle off | Decouples deploy from release |

- Automatic rollback triggers: CodeDeploy alarms, ECS **deployment circuit breaker** + CloudWatch alarm-based rollback, CloudFormation rollback triggers (monitor alarms during stack create or update and for up to 180 minutes after), AppConfig rollback on alarm.
- Database changes: expand-and-contract (backward-compatible schema migrations) so rollback of code doesn't break data.

---

## Task 5.3 — Observability and monitoring

### 5.3.1 Metrics, logs and traces with standard instrumentation

- **CloudWatch Metrics**: namespaces, dimensions (each unique combination = a metric), standard (1 min) vs high-resolution (1 s) custom metrics, metric math, **anomaly detection** bands, **Metrics Insights** SQL queries.
- **CloudWatch Logs**: log groups/streams, retention, KMS encryption, **metric filters**, **subscription filters** (Lambda, Kinesis, Firehose, OTLP HTTPS endpoints, OpenSearch via a Lambda function — up to 5 per log group; or one account-level subscription filter policy per Region), **Logs Insights** queries, **Live Tail**, **Embedded Metric Format** (EMF: logs that become metrics), data protection policies (PII masking), anomaly detection and pattern analysis.
- **AWS X-Ray**: traces, segments/subsegments, service map, sampling rules, annotations (indexed) vs metadata, Transaction Search (spans as logs).
- **AWS Distro for OpenTelemetry (ADOT)**: AWS-supported OpenTelemetry SDKs, auto-instrumentation agents and **Collector** sending metrics/traces to CloudWatch, X-Ray, Amazon Managed Service for Prometheus, and partners. Vendor-neutral instrumentation is the preferred approach. The X-Ray SDKs and daemon have been in maintenance mode (security fixes only) since 25 Feb 2026, and AWS recommends migrating to OpenTelemetry.
- **Amazon Managed Service for Prometheus** + **Amazon Managed Grafana** for Prometheus-native Kubernetes monitoring.
- **CloudWatch agent** (EC2/on-prem): memory, disk, processes, custom logs; config stored in SSM Parameter Store; deploy via SSM Distributor/State Manager.

### 5.3.2 Container monitoring

- **CloudWatch Container Insights** for ECS (cluster/service/task metrics) and EKS (**enhanced observability**: control plane, nodes, pods, containers, curated dashboards, via the **CloudWatch Observability EKS add-on**; the docs now call this EMF-based variant Classic and recommend OTel Container Insights, queried with PromQL), including GPU/Neuron metrics; Fluent Bit for logs.
- ECS: `awslogs` or **FireLens** (Fluent Bit sidecar) log drivers; ECS Service Connect metrics.
- EKS: control plane logs (api, audit, authenticator, controllerManager, scheduler) to CloudWatch Logs; Prometheus scraping with AMP/ADOT.

### 5.3.3 Multi-account log aggregation

| Approach | When |
|---|---|
| **CloudWatch cross-account observability** (OAM: monitoring account **sink**, source account **links** — metrics, logs, traces, Application Signals) | Central dashboards/queries without copying data |
| **CloudWatch Logs cross-account subscription** → **destination** (Kinesis Data Streams/Firehose) in central account → S3 / OpenSearch | Copy logs to a central store; **account-level subscription filter policies** (one per account and Region) instead of a filter on each log group |
| **CloudWatch Logs centralization** (org-level rules copying log data into a central account/Region) | Native centralized copy without building streams |
| Org **CloudTrail** → Log Archive S3 | API audit |
| **Security Lake** | Security logs in OCSF |
| S3 archival | Firehose → S3 with lifecycle to **Glacier Instant/Flexible/Deep Archive**, Object Lock for compliance |

### 5.3.4 Alerting

- **CloudWatch alarms**: static threshold, anomaly detection, metric math; M-out-of-N datapoints; missing data treatment; **composite alarms** (AND/OR/NOT to reduce noise, action suppression); actions: **SNS**, Auto Scaling, EC2 actions (stop/terminate/reboot/recover), **SSM OpsItems/Incident Manager incidents** (Incident Manager: existing customers only), Lambda (direct alarm action).
- Notifications: SNS → email/SMS/Lambda/HTTPS; **Amazon Q Developer in chat applications** (formerly AWS Chatbot) → Slack/Teams; **AWS User Notifications** for centralized notification configuration.
- **AWS Health** events (account and **organizational view**) → EventBridge → automation/notification.

### 5.3.5 AI/ML workload monitoring

- **Bedrock CloudWatch metrics**: `Invocations`, `InvocationLatency`, `InvocationClientErrors`/`InvocationServerErrors`, `InvocationThrottles`, `InputTokenCount`, `OutputTokenCount`, `TimeToFirstToken` for streaming; Guardrails intervention metrics; **model invocation logs** for content-level analysis.
- **CloudWatch generative AI observability** / **AgentCore Observability**: end-to-end agent traces (OpenTelemetry), tool-call latency/errors, session metrics, token usage dashboards.
- **SageMaker AI**: endpoint metrics (`ModelLatency`, `OverheadLatency`, `Invocations`, `Invocation4XXErrors/5XXErrors`, CPU/GPU utilization), **Model Monitor** for **data drift, model quality drift, bias drift, feature attribution drift** with baselines and scheduled monitoring jobs → CloudWatch alarms → retraining pipeline. Model Monitor (and Clarify) closed to new customers on 30 July 2026; for new users AWS points to its open-source SageMaker AI monitoring solutions plus CloudWatch and QuickSight. Exam questions may still name Model Monitor.
- Quality monitoring: periodic Bedrock Evaluations on sampled production traffic; user feedback metrics.

### 5.3.6 User experience monitoring

| Tool | What |
|---|---|
| **CloudWatch Synthetics** | **Canaries** (Node.js, Python or Java scripts using Puppeteer, Playwright or Selenium) run on schedule from Lambda: heartbeat, API, broken link checker, visual monitoring, GUI workflows; can run inside a VPC for private endpoints; alarms on success %, duration |
| **CloudWatch RUM** | Real user monitoring via JavaScript snippet: page load, Core Web Vitals, JS errors, HTTP errors, sessions, by browser/device/geo; X-Ray correlation |
| **CloudWatch Internet Monitor** | Internet-level availability/performance between your users' ISPs/locations and your AWS resources |
| **Network Flow Monitor** | Network performance (loss, latency) for traffic between your EC2/EKS compute, to S3 and DynamoDB, and to other Regions |

### 5.3.7 Service-level objectives

- **SLI** (indicator, e.g., % requests < 300 ms), **SLO** (target, e.g., 99.9% over 30 days), **error budget** (allowed failures = 0.1%), **SLA** (contract).
- **CloudWatch Application Signals**: auto-instrumentation (ADOT) for EKS, ECS, EC2, Lambda; standard application metrics (latency, faults, errors, volume) per service and operation; service map; **SLOs** on Application Signals metrics or any CloudWatch metric (period-based or request-based), **burn-rate alarms**, SLO attainment and error budget tracking; correlates with Synthetics and RUM.
- Multi-window burn-rate alerting (fast burn and slow burn) to page only on real budget risk.

---

## Task 5.4 — Operational automation and resilient systems

### 5.4.1 Health monitoring, capacity planning, operational responses

- CloudWatch alarms → **EventBridge** rules → targets (SSM Automation, Lambda, Step Functions, SNS).
- **Service Quotas**: view/request increases, **quota request templates** for new accounts in an org, **CloudWatch alarms on quota utilization** (e.g., `ResourceCount` vs quota), **Automatic Management** (notifies at 80% and 95% utilization; Notify and Auto-Adjust mode can also request increases), Trusted Advisor service limit checks.
- Capacity planning: CloudWatch metric trends, predictive scaling forecasts, Compute Optimizer, ODCRs for critical events, load testing (Distributed Load Testing on AWS).
- **Systems Manager**: Explorer (its console dashboard is retired from 31 Dec 2026) and **OpsCenter** (OpsItems aggregate operational issues), Incident Manager (response plans, escalation, runbooks; closed to new customers since 7 Nov 2025, AWS points to OpsCenter), **Automation** runbooks, **Change Manager** (closed to new customers since 7 Nov 2025)/Change Calendar (block automation during freeze windows).

### 5.4.2 Controlled remediation with safety constraints

| Pattern | Implementation |
|---|---|
| **Retry with exponential backoff + jitter** | AWS SDKs default (standard/adaptive retry modes), Step Functions `Retry` (BackoffRate, MaxDelaySeconds, JitterStrategy FULL), SQS visibility timeout + maxReceiveCount + DLQ |
| **Circuit breaker** | Stop calling a failing dependency for a cooldown: Step Functions + DynamoDB circuit state, app libraries; **ECS deployment circuit breaker** stops failing deployments and rolls back |
| **Rate limiting / throttling** | API Gateway stage/method throttles and usage plans, WAF rate-based rules, Lambda reserved concurrency to protect downstream, SQS as buffer with controlled consumer concurrency (**maximum concurrency** on SQS event source mapping), SSM Automation **concurrency and error threshold** settings (`MaxConcurrency`, `MaxErrors`) |
| **Bulkhead** | Isolate resources per tenant/function: separate queues, Lambda reserved concurrency per function, separate connection pools, cells, separate ASGs/clusters |
| **Safety gates for auto remediation** | Rate-limit Config auto-remediation (retry attempts/seconds), require approvals (SSM Automation `aws:approve`; Change Manager for existing customers), FIS stop conditions, scope by tags, dry-run first, idempotent runbooks |
| **Timeouts** | Client and server timeouts shorter than caller's; Lambda timeout < SQS visibility timeout (set visibility ≥ 6× function timeout) |
| **Load shedding** | Return 429/503 early, prioritize critical traffic |

### 5.4.3 Auto scaling policies

- **Target tracking** (e.g., ASG average CPU 50%, `ALBRequestCountPerTarget` 1000) — preferred default; creates/manages alarms automatically.
- **Step scaling**: different adjustments per alarm breach size; **simple scaling** (legacy, cooldown).
- **Scheduled scaling** for known patterns (business hours, month-end).
- **Predictive scaling** for ASGs: forecasts load from ≥24 h (better 14 days) history of cyclical patterns; schedules capacity ahead; combine with target tracking for unexpected spikes; forecast-only mode to evaluate.
- **Warm pools** (Stopped/Running/Hibernated pre-initialized instances) to reduce scale-out time; **instance warmup** / default instance warmup to avoid premature scaling decisions.
- Application Auto Scaling for ECS, DynamoDB, Aurora replicas, Lambda provisioned concurrency, SageMaker AI endpoints (target tracking and scheduled; step scaling only for some targets such as ECS, Aurora and SageMaker AI, not DynamoDB or Lambda).

### 5.4.4 Automated failure recovery

- **Auto Scaling health checks**: EC2 status checks (default) + **ELB health checks** (enable to replace instances failing app checks) + VPC Lattice and EBS health checks; **health check grace period**; custom health via `SetInstanceHealth`; **lifecycle hooks** (Pending:Wait / Terminating:Wait) for bootstrap/drain; **instance maintenance policy** (launch before terminate); **instance refresh** with checkpoints, skip matching, **auto rollback** on alarms.
- **ECS**: service scheduler maintains desired count, replaces unhealthy tasks (container health checks + ELB health checks), `minimumHealthyPercent`/`maximumPercent`, deployment circuit breaker with rollback; capacity provider replaces lost EC2 capacity.
- **EKS**: Kubernetes liveness/readiness/startup probes, ReplicaSets, PodDisruptionBudgets, node auto repair (managed node groups / Auto Mode), Karpenter replaces nodes.
- **Lambda**: async invocations retried twice by default (configurable 0–2, max event age up to 6 h), then **on-failure destination** or DLQ; event source mappings retry until record expiry (configure `MaximumRetryAttempts`, `BisectBatchOnFunctionError`, on-failure destination); SQS sources rely on visibility timeout + redrive to DLQ.
- **EC2 auto recovery** (system status check failure → recover on new hardware, keeps IP/EBS).
- RDS Multi-AZ automatic failover; Aurora replica promotion; ElastiCache Multi-AZ failover.

### 5.4.5 Automated runbooks and incident response

- **SSM Automation runbooks** (AWS-owned like `AWS-RestartEC2Instance`, `AWSSupport-*`, `AWS-PatchInstanceWithRollback`, or custom YAML with `aws:executeAwsApi`, `aws:executeScript` (Python/PowerShell), `aws:branch`, `aws:approve`, `aws:runCommand`, `aws:waitForAwsResourceProperty`), run with rate control across targets (tags, resource groups), **multi-account and multi-Region** execution from a central account.
- Triggers: EventBridge rules, CloudWatch alarms (through EventBridge, or a Lambda or OpsItem alarm action; an alarm can't start a runbook directly), Config remediation, OpsCenter, Incident Manager response plans, scheduled via State Manager / Maintenance Windows.
- **Patching**: Patch Manager + maintenance windows or **patch policies** (Quick Setup, org-wide), patch baselines per OS, pre/post hooks, compliance reporting.
- **Scaling** runbooks: scale ASG/ECS ahead of events; quota checks.
- Security incident automation: GuardDuty finding → EventBridge → Step Functions/SSM Automation (isolate instance by swapping SG, snapshot EBS, revoke IAM keys, notify).
- Post-incident: correction of error (COE)/post-mortem, update runbooks, add alarms/FIS tests.

---

## Domain 5 decision cheat sheet

| Scenario | Answer |
|---|---|
| Block non-compliant resources before they're created by CloudFormation | CloudFormation Hooks (Guard) / Control Tower proactive controls |
| Enforce tags/encryption in CDK code automatically | CDK Aspects (+ cdk-nag) |
| Detect manual console changes to stacks | CloudFormation drift detection (scheduled via Config) |
| Deploy baseline stack to every new account in an OU | StackSets service-managed with automatic deployment |
| DB password in template without exposure + rotation | Secrets Manager generated secret, dynamic reference, rotation |
| Pipeline in tooling account deploys to prod account | Cross-account roles + CMK-encrypted artifact bucket |
| Fail build if container has critical CVEs | ECR enhanced scanning (Inspector) gate / Inspector SBOM scan in CodeBuild |
| Only signed Lambda code can be deployed | Lambda code signing config with AWS Signer (Enforce) |
| Gate LLM app release on quality | Bedrock Evaluations (LLM-as-a-judge / RAG evaluation) in pipeline |
| Shift 10% Lambda traffic, auto-rollback on errors | CodeDeploy canary with CloudWatch alarms (SAM DeploymentPreference) |
| Vendor-neutral tracing across EKS and Lambda | ADOT → X-Ray / CloudWatch Application Signals |
| Central dashboards over 50 accounts without copying logs | CloudWatch cross-account observability (OAM) |
| Detect broken checkout flow before users do | CloudWatch Synthetics canary |
| Measure real users' page load by country | CloudWatch RUM |
| Define 99.9% availability SLO with burn-rate alarms | CloudWatch Application Signals SLOs |
| Detect model drift on SageMaker endpoint | SageMaker Model Monitor (existing customers only since 30 Jul 2026, see 5.3.5) |
| Reduce alarm noise | Composite alarms |
| Daily traffic peaks, slow app boot | Predictive scaling + warm pools |
| Protect DB from Lambda burst | Reserved concurrency / SQS buffer with max concurrency / RDS Proxy |
| Remediate across 500 instances safely | SSM Automation with MaxConcurrency/MaxErrors rate control |
| Quota exhaustion risk | Service Quotas CloudWatch alarms + quota request templates |

## Labs for Domain 5

1. CDK app with an Aspect that fails synthesis if an S3 bucket isn't encrypted.
2. CloudFormation Hook (Guard) that blocks security groups with 0.0.0.0/0 on port 22.
3. Cross-account CodePipeline: tooling account → target account CloudFormation deploy.
4. Lambda + SAM canary deployment with an alarm-based rollback.
5. Application Signals on an ECS/EKS sample app; create an SLO and burn-rate alarm.
6. CloudWatch Synthetics canary for an API; alarm on failures.

## Sources

Checked against public documentation on 29 December 2026.

- SAP-C03 Domain 5: https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain5.html
- CloudFormation Hooks: https://docs.aws.amazon.com/cloudformation-cli/latest/hooks-userguide/what-is-cloudformation-hooks.html
- CloudFormation drift-aware change sets: https://aws.amazon.com/about-aws/whats-new/2025/11/configuration-drift-enhanced-cloudformation-sets/
- CloudFormation rollback triggers: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-rollback-triggers.html
- CodePipeline stage conditions: https://docs.aws.amazon.com/codepipeline/latest/userguide/stage-conditions.html
- CodePipeline Commands action: https://docs.aws.amazon.com/codepipeline/latest/userguide/action-reference-Commands.html
- Amazon Inspector Code Security: https://docs.aws.amazon.com/inspector/latest/user/code-security-assessments.html
- Amazon Inspector CI/CD scanning: https://docs.aws.amazon.com/inspector/latest/user/scanning-cicd.html
- Lambda code signing: https://docs.aws.amazon.com/lambda/latest/dg/configuration-codesigning.html
- CloudWatch Logs subscriptions: https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Subscriptions.html
- CloudWatch Logs centralization: https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CloudWatchLogs_Centralization.html
- X-Ray SDK and daemon support timeline: https://docs.aws.amazon.com/xray/latest/devguide/xray-sdk-daemon-timeline.html
- Container Insights for Amazon EKS: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/ContainerInsights.html
- CloudWatch alarm actions: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarm-actions.html
- Bedrock runtime CloudWatch metrics: https://docs.aws.amazon.com/bedrock/latest/userguide/monitoring-runtime-metrics.html
- AWS service availability updates (June 2026): https://aws.amazon.com/about-aws/whats-new/2026/06/aws-service-availability/
- SageMaker Model Monitor availability change: https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor-availability-change.html
- CloudWatch Synthetics runtime versions: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Synthetics_Canaries_Library.html
- Network Flow Monitor: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-NetworkFlowMonitor.html
- Application Signals SLOs: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-ServiceLevelObjectives.html
- Service Quotas Automatic Management: https://docs.aws.amazon.com/servicequotas/latest/userguide/automatic-management.html
- Incident Manager availability change: https://docs.aws.amazon.com/incident-manager/latest/userguide/incident-manager-availability-change.html
- Incident Manager notice (OpsCenter as alternative): https://aws.amazon.com/systems-manager/features/incident-manager/
- Change Manager availability change: https://docs.aws.amazon.com/systems-manager/latest/userguide/change-manager-availability-change.html
- Changes to Systems Manager Explorer: https://docs.aws.amazon.com/systems-manager/latest/userguide/changes-to-explorer.html
- Application Auto Scaling step scaling targets: https://docs.aws.amazon.com/autoscaling/application/userguide/application-auto-scaling-step-scaling-policies.html
