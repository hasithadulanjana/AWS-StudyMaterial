# DOP-C02 Shorts — quick revision

One page per domain. Each line is "if you see X → think Y". Full detail is in the numbered notes.

**Exam:** 65 scored + 10 unscored · 180 min · pass 750/1000 · D1 22% · D2 17% · D3 15% · D4 15% · D5 14% · D6 17%
**Golden rule:** pick the most **automated, native, managed** option (EventBridge + SSM instead of cron scripts, Config remediation instead of polling Lambdas, CodeDeploy alarms instead of manual rollback).
**Retired or changed, still on the in-scope list:** OpsWorks (shut down for all customers → SSM State Manager) · CodeStar (→ CodePipeline) · Proton (support ended 7 Oct 2026) · CodeGuru Reviewer (→ Inspector code security; maintenance: no new repository associations since 7 Nov 2025, existing ones keep working). **CodeCommit** is GA again (24 Nov 2025) but isn't on the current in-scope list.

---

## D1 — SDLC automation (22%)

### CodePipeline
- Stages → actions; same `runOrder` = parallel
- **V2**: triggers with branch/tag/**file path** filters · variables · modes **SUPERSEDED** (default) / **QUEUED** / **PARALLEL** · stage conditions + automatic rollback
- Manual approval times out after **7 days** by default (configurable per action, 5 minutes to 60 days)
- Lambda invoke action must call `PutJobSuccessResult` / `PutJobFailureResult`, otherwise the action times out after 20 minutes with no reply (up to 24 hours while it reports in progress)
- Cross-Region action → needs an artifact bucket in that Region
- Notify on failure → EventBridge `CodePipeline Pipeline Execution State Change` FAILED → SNS
- **Cross-account:** CMK (not `aws/s3`) + key policy + bucket policy + target role + CFN service role
- GitHub source → **CodeConnections**

### CodeBuild
- Phases: **install → pre_build → build → post_build** (post_build still runs after a build failure)
- Non-zero exit code = failed build (this is how tests gate the pipeline)
- Secrets → buildspec `env: parameter-store / secrets-manager` (role needs Get + `kms:Decrypt`)
- Docker builds → **privileged mode**
- VPC builds → NAT or endpoints
- Faster → S3/local caching, reserved capacity
- Test results → **report groups** (JUnit, Cobertura)
- PR builds (GitHub) → **webhook filter groups** · CodeCommit PRs → EventBridge → CodeBuild → Lambda posts the approval

### Artifacts
- Packages (npm/PyPI/Maven) → **CodeArtifact**: domain → repos → upstream → external connection; token max 12 h; package origin controls stop dependency confusion
- Images → **ECR** (scanning, lifecycle, immutability, replication, pull-through cache)
- Golden AMIs → **EC2 Image Builder** (recipe + components + infra config + distribution + pipeline, Inspector scan) → SSM parameter → ASG **instance refresh**

### CodeDeploy
- Agent on EC2/on-prem only; instance profile needs S3 (+ KMS) access
- **EC2 hook order:** ApplicationStop → (DownloadBundle) → BeforeInstall → (Install) → AfterInstall → ApplicationStart → ValidateService
- With an LB: BeforeBlockTraffic/AfterBlockTraffic at the start, BeforeAllowTraffic/AfterAllowTraffic at the end
- EC2 configs: AllAtOnce · HalfAtATime · OneAtATime · custom minimum healthy hosts
- **Lambda:** Canary10Percent5/10/15/30Minutes · Linear10PercentEvery1/2/3/10Minute(s) · AllAtOnce · hooks BeforeAllowTraffic / AfterAllowTraffic
- **ECS blue/green:** 2 target groups + prod listener (+ test listener) · hooks BeforeInstall → AfterInstall → **AfterAllowTestTraffic** → BeforeAllowTraffic → AfterAllowTraffic
- Rollback = a new deployment of the last good revision; triggered by failure or **alarms**

**CodeDeploy troubleshooting**
- Fails at ApplicationStop every time → the **previous** revision's script is broken → `--ignore-application-stop-failures`
- Stuck Pending → agent not running, wrong tags, no instance profile, no network
- HEALTH_CONSTRAINTS → too many instances failed
- Script timeout → long-running or foreground process
- New ASG instances on the old version → scale-out during a deployment installs the **previous** revision, then CodeDeploy starts a **follow-on deployment** by default · keep the CodeDeploy ASG hook

### Elastic Beanstalk
- All at once (downtime) · Rolling (reduced capacity) · Rolling + additional batch (full capacity) · **Immutable** (new ASG, safest rollback) · **Traffic splitting** (canary) · **Blue/green** = separate environment + **CNAME swap**
- DB migration once per deploy → `container_commands` + `leader_only: true`
- Hooks → `.platform/hooks/` · config → `.ebextensions`
- Production RDS lives **outside** the Beanstalk environment

### Lambda / ECS / EKS
- Lambda: versions are immutable · aliases support weighted routing · SAM `AutoPublishAlias` + `DeploymentPreference`
- ECS rolling: min/max %, **circuit breaker** + alarm rollback; ECS also has native blue/green, linear and canary
- EKS: rolling Deployments · Argo Rollouts/Flagger canary · CodePipeline EKS action · map the CodeBuild role with access entries

### Testing
- PR: unit, lint, SAST, secrets · Build: SCA, image scan · Staging: integration, E2E, DAST · Pre-prod: load (Distributed Load Testing), chaos (FIS) · Prod: canary + Synthetics

---

## D2 — Config management and IaC (17%)

### CloudFormation attributes
- Wait for bootstrap → `CreationPolicy` + **cfn-signal**
- Apply metadata changes without replacement → **cfn-hup**
- Install/configure (packages → groups → users → sources → files → commands → services) → **cfn-init**
- ASG updates: `AutoScalingRollingUpdate` (batches) · `AutoScalingReplacingUpdate` (new ASG, safest rollback) · `AutoScalingScheduledAction` · `AutoScalingInstanceRefresh`
- Keep data → `DeletionPolicy` / `UpdateReplacePolicy`: Retain / **Snapshot**
- Protect resources from updates → **stack policy** · stack deletion → termination protection
- Deploy without user permissions → **CFN service role** (users need `iam:PassRole`)

**CloudFormation troubleshooting**
- "Failed to receive N resource signal(s) within the specified duration" (ASGs: "Received 0 SUCCESS signal(s) out of N") → no network to the CFN endpoint, cfn-init error, wrong logical ID, timeout too short
- `UPDATE_ROLLBACK_FAILED` → fix the cause → `ContinueUpdateRollback` (skip resources)
- `DELETE_FAILED` → non-empty bucket, resource in use, export still imported
- Custom resource hangs → Lambda never PUT to the ResponseURL (default timeout 1 h; handle **Delete**)
- "Already exists" → fixed names → use generated names or import

### More CloudFormation
- Unsupported resource → **custom resource** (Lambda/SNS) or a registry type
- Reuse: nested stacks (one lifecycle) · exports/`ImportValue` (separate lifecycles, export locked while used) · **modules** · macros
- Limits: 500 resources, 200 parameters/outputs
- Change made outside CFN → **drift detection** · bring existing resources in → **import** · templates from existing resources → **IaC generator**

### StackSets
- Self-managed (admin + execution roles) vs **service-managed** (OUs, **auto-deploy** to new accounts, delegated admin)
- Tuning: max concurrent, **failure tolerance** (0 = cancel the rest after one failure), Region order
- Global IAM resource in many Regions → name collision → deploy to one Region

### CDK and SAM
- CDK: `bootstrap --trust` for cross-account · **CDK Pipelines** (self-mutating) · **Aspects** / cdk-nag · assertions tests
- SAM: `sam build/deploy/local/sync`, policy templates, Connectors, canary DeploymentPreference

### Service Catalog
- Self-service approved stacks without IAM rights → product + **launch constraint**; share portfolios to OUs

### Which config service?
- Desired state on a schedule → **State Manager** · one-off at scale → **Run Command** · multi-step → **Automation** · patching → **Patch Manager** · packages → **Distributor** · feature flags/config with rollback → **AppConfig** · compliance recording → **Config** · Chef/Puppet → State Manager running Chef/Ansible

### Multi-account
- New accounts with a baseline → **Control Tower Account Factory** / **AFT** / CfCT
- Guardrails → **SCPs** (never grant; not on the management account or service-linked roles; max **10** per root/OU/account since 15 May 2026, RCPs still 5)
- Org-wide security services → delegated admin + auto-enable (GuardDuty, Inspector, Macie, Detective) · Security Hub CSPM → **declarative policies** (replace central configuration)
- WAF/SG rules across accounts → **Firewall Manager**
- Investigate the scope of a finding → **Detective**

### Systems Manager
- Managed node = SSM Agent + `AmazonSSMManagedInstanceCore` (or **DHMC**: account + Region setting, Quick Setup rolls it out org-wide) + endpoints `ssm`, `ssmmessages`, `ec2messages`
- On-prem → hybrid activation (`mi-` IDs)
- Patching: baselines (auto-approve after N days) + patch groups/**patch policies** + maintenance windows · `AWS-RunPatchBaseline` Scan/Install
- No SSH/bastion, audited sessions → **Session Manager** (logs to S3/CloudWatch)
- Software inventory across the org → Inventory + **resource data sync** → Athena
- Parameter Store: standard 4 KB free · advanced 8 KB + policies · **no rotation** (use Secrets Manager)
- Rate control: concurrency + error threshold · freeze windows → Change Calendar
- Licences → **License Manager**

---

## D3 — Resilience (15%)

### SPOFs → fixes
- Single EC2 → ASG across AZs (or ASG 1/1/1 for self-healing)
- One NAT GW → one zonal NAT GW per AZ, or one **regional** NAT GW (Nov 2025) · single-AZ RDS → Multi-AZ
- Cron box → EventBridge Scheduler · hard-coded IPs → DNS/ELB

### Cross-Region features
- DynamoDB **global tables** · RDS cross-Region read replicas · **Aurora Global DB** (RPO ~1 s / RTO ~1 min)
- S3 **CRR** (versioning on both sides; RTC = 15-min SLA) · S3 Multi-Region Access Points
- CloudFront **origin groups** · Route 53 failover/latency · ECR replication · multi-Region KMS keys · Secrets Manager replication

### Load balancers
- All targets unhealthy → ALB **fails open**
- Deregistration delay default 300 s · slow start · cross-zone (ALB on, NLB off by default)
- Test DB failover: RDS reboot with failover · Aurora `failover-db-cluster` · Global DB switchover (planned) / failover (`--allow-data-loss`)

### Auto Scaling (very high yield)
- App health → **ELB health check type** · boot kills instances → raise the **grace period**
- **Lifecycle hooks**: Pending:Wait / Terminating:Wait · heartbeat timeout default **3600 s** (30–7200 s; total wait max 48 h or 100× heartbeat, whichever is smaller) · `CompleteLifecycleAction` · result CONTINUE/ABANDON (default **ABANDON**)
- Slow boot → **warm pools** (Stopped is cheapest) · recurring peaks → **predictive scaling**
- New AMI rollout → **instance refresh** (checkpoints, skip matching, auto rollback)
- Debug without replacement → **Standby** or suspend `ReplaceUnhealthy`/`HealthCheck` (`InstanceRefresh` can be suspended too)
- Protect busy instances → scale-in protection
- Spot → mixed instances + **price-capacity-optimized** + Capacity Rebalancing

### Scaling metrics
- Web → `ALBRequestCountPerTarget` · queue → **backlog per instance** · Kinesis → `IteratorAge`
- Memory → CloudWatch agent `mem_used_percent`

### Other scaling
- ECS tasks pending → **capacity provider managed scaling** (+ managed termination protection)
- EKS pods pending → Cluster Autoscaler / **Karpenter** · pods → HPA
- RDS disk → **storage autoscaling** · DynamoDB → auto scaling or on-demand · Aurora → replica auto scaling / Serverless v2
- Lambda: reserved / provisioned concurrency · SQS **max concurrency** · Kinesis parallelization factor
- API Gateway account throttle: 10,000 rps / 5,000 burst per Region by default (2,500 / 1,250 in some newer Regions)

### DR
- Backup & restore · pilot light · warm standby · active/active
- **AWS Backup**: plans, cross-Region/account copy, **Vault Lock**, org backup policies, restore testing, Backup Audit Manager
- Server DR → **Elastic Disaster Recovery**
- Test with FIS, Resilience Hub, Route 53 health check failure, CloudFront origin failover

---

## D4 — Monitoring and logging (15%)

### Metrics
- Dimensions = separate metrics · standard 60 s · high-res 1 s · EC2 basic 5 min (status checks 1 min) / detailed 1 min
- Retention: 1 s → 3 h · 60 s → 15 d · 5 min → 63 d · 1 h → 15 months
- EC2 has **no memory/disk-space metric** → **CloudWatch agent** (config in Parameter Store, deployed via SSM, `CWAgent` namespace with the Classic config)
- Custom metrics from Lambda/short-lived compute without `PutMetricData` calls → **Embedded Metric Format**
- Billing metric and CloudFront metrics → **us-east-1**
- RDS queue length → `DiskQueueDepth` · ALB vs app 5xx → `HTTPCode_ELB_5XX_Count` vs `HTTPCode_Target_5XX_Count`

### Logs
- Default retention = **never expire** → set it
- KMS on a log group → key policy allows `logs.<region>.amazonaws.com`
- Count patterns → **metric filter** (new events only)
- Real-time stream → **subscription filter** (Kinesis, Firehose, Lambda, OpenSearch; **up to 5 per log group**, plus 1 account-level policy per Region)
- Cross-account → **destination** + destination policy in the central account
- Batch to S3 → `CreateExportTask` (up to 12 h delay)
- Ad hoc queries → **Logs Insights** (`fields | filter | parse | stats | sort | limit`) · history in S3 → **Athena**
- Mask PII → data protection policies
- Metrics to Datadog/Splunk/S3 → **Metric Streams** → Firehose
- Top-N talkers → **Contributor Insights**

### Alarms
- M of N datapoints · missing-data treatment · **anomaly detection** (seasonality) · metric math
- Reduce noise → **composite alarms** + actions suppression
- Actions: SNS, ASG, EC2 stop/terminate/reboot/**recover**, OpsItem, Lambda
- Root login / unauthorized calls → CloudTrail → CloudWatch Logs → metric filter → alarm (or EventBridge)

### X-Ray
- Annotations are **indexed** (searchable); metadata isn't
- Default sampling: 1 req/s + 5%
- Lambda → active tracing + `AWSXRayDaemonWriteAccess` · API Gateway → stage setting
- ECS → **daemon/ADOT sidecar on UDP 2000** + task role · EKS → ADOT add-on (DaemonSet) · Beanstalk → `XRayEnabled`
- X-Ray SDKs + daemon in maintenance mode since 25 Feb 2026 → new instrumentation → **ADOT / OpenTelemetry**

### CloudTrail / Config / Inspector
- Management events on by default (90-day history) · **data events** opt-in · Insights = unusual rates
- Tamper-evident logs → **log file validation**; S3 delivery averages ~5 min (not guaranteed)
- Config: change-triggered or periodic rules · aggregator · conformance packs · record IAM in one Region only
- Inspector v2: continuous EC2/ECR/Lambda + CIS scans (Inspector Classic and its assessment templates ended 20 May 2026)

### Event automation
- S3 events → SNS/SQS/Lambda, or **EventBridge** for richer filtering and many targets
- EventBridge pattern operators: prefix, suffix, anything-but, numeric, exists, CIDR, wildcard, `$or`
- Private-resource Route 53 health → **CloudWatch alarm health check** (classic answer) or Route 53 private endpoint health check (Nov 2026)
- Hardware failure, keep IP/EBS → **EC2 auto recovery** (`StatusCheckFailed_System`)
- Auto-fix → **Config rule + SSM Automation remediation**

---

## D5 — Incident and event response (14%)

### Event sources
- AWS outages/maintenance → **AWS Health** → EventBridge (`aws.health`) · org view via delegated admin
- Exposed key → Health `AWS_RISK_CREDENTIALS_EXPOSED` → Step Functions (delete or deactivate the key, review its CloudTrail activity, notify)
- API call reaction → EventBridge "AWS API Call via CloudTrail"
- GuardDuty finding → EventBridge → isolate SG + snapshot + notify

### Patterns
- Fan-out → SNS → SQS · buffering → SQS + DLQ · streaming → Kinesis · orchestration → Step Functions
- Point-to-point → **Pipes** · replay → **archive & replay** · webhook to Slack/PagerDuty → **API destinations**
- More than 5 targets → more rules or SNS
- SQS visibility timeout ≥ **6× Lambda timeout** · partial batch → `ReportBatchItemFailures`
- Poison stream record → **bisect** + max retries + on-failure destination
- Lambda async → retries ×2 → **destinations** (better than a DLQ)
- Encrypted SNS/SQS targets → CMK policy must allow the publishing service principal

### Respond to events
- New AMI → instance refresh · budget hit → Budgets action · secret rotated → ECS force new deployment · parameter changed → Run Command reload · AZ impaired → zonal shift
- Order of preference: preventive → detective + auto-remediate → manual OpsItem with runbook

### Troubleshooting quick map
| Error | Cause |
|---|---|
| CodeBuild `YAML_FILE_ERROR` | buildspec path/indentation |
| `Cannot connect to the Docker daemon` | privileged mode off |
| ECS `CannotPullContainerError` | no NAT/endpoints (ecr.api, ecr.dkr, S3 gateway) or **task execution role** (Fargate) / container instance role (EC2) |
| ECS `ResourceInitializationError` | execution role/network for secrets/logs |
| ECS tasks PENDING | no CPU/memory/ENI capacity |
| ECS OOM killed | raise task memory |
| EKS Pending | capacity, taints, IP exhaustion (prefix delegation) |
| EKS ImagePullBackOff / CrashLoopBackOff | registry access / app or probe failure |
| kubectl Unauthorized | missing access entry / aws-auth |
| ASG launch fails | capacity/quota/AMI KMS grant/bad launch template |
| ASG stuck Pending:Wait | lifecycle hook never completed (waits for the heartbeat timeout, default 1 h) |
| Lambda timeout in VPC | no NAT/endpoint |
| Lambda 429 | concurrency limits |
| API GW 502 / 504 / 429 / 403 | bad proxy response / 29 s default integration timeout / throttle / WAF, policy, key |
| ALB 502 / 503 / 504 | bad target response / no registered targets (all unhealthy → fails open) / target timeout |
| StackSet OUTDATED | failure in that account/Region (role, quota) |

---

## D6 — Security and compliance (17%)

### IAM
- Humans → **Identity Center** · machines → **roles** · IAM users only for legacy/break-glass
- Evaluation: explicit Deny → RCP → SCP → resource policy → identity ∩ boundary ∩ session
- Groups can't be principals · role chaining max 1 h
- Devs create roles safely → **boundary** + condition `iam:PermissionsBoundary` + deny removing it + scoped `iam:PassRole`
- Scale across projects → **ABAC** (`aws:ResourceTag/Project = ${aws:PrincipalTag/Project}`) + control the tags
- GitHub Actions → **OIDC** + `sub` condition · on-prem → **Roles Anywhere**
- MFA for IAM users → deny unless `aws:MultiFactorAuthPresent`
- Instance credential theft → **IMDSv2** (SCP `ec2:MetadataHttpTokens`)
- Unused access, policy generation → **Access Analyzer**

### Secrets
- Rotation → **Secrets Manager** (managed for RDS; Lambda rotation create → set → test → finish; labels AWSCURRENT/AWSPENDING)
- Highest-availability rotation → **alternating users**
- Rotation Lambda in a VPC → needs a Secrets Manager endpoint + DB network access
- Old access keys → Config `access-keys-rotated` → automate (better: replace with roles)

### SCP must-knows
- Deny leaving the org · protect CloudTrail/Config/GuardDuty (except the security role) · Region deny with `NotAction` for global services · require IMDSv2

### Network and data
- Org-wide WAF/SG/Network Firewall policies → **Firewall Manager**
- Egress domain filtering → **Network Firewall**
- ACM: DNS validation auto-renews · **imported certs don't** → expiry event (45 days) / Config rule · CloudFront certs in us-east-1
- EBS encryption by default (per Region) · RDS/Aurora: no in-place encryption → restore with a KMS key or use blue/green (RDS also: encrypted snapshot copy or read replica) · new Aurora clusters encrypted by default since Feb 2026
- S3: Block Public Access (org) · TLS-only policy · SSE-KMS + Bucket Keys
- PII discovery → **Macie** automated discovery
- Single-tenant HSM → **CloudHSM**

### Detect and audit
- Threats → **GuardDuty** (CloudTrail + Flow Logs + DNS; Runtime Monitoring, Malware Protection, S3/EKS/RDS/Lambda plans)
- CVEs → **Inspector** · misconfig → **Config** · aggregate/score → **Security Hub (CSPM)** · investigate → **Detective** · PII → **Macie** · IaC drift → CFN drift detection
- Audit stack: org CloudTrail (KMS, Object Lock, validation) + Config aggregator + Flow Logs everywhere + delegated-admin security services + central EventBridge bus
- Anomalies → CloudTrail Insights, GuardDuty, alarm anomaly detection, Cost Anomaly Detection (crypto-mining)

### Threat → fix
- Public bucket → Block Public Access + Config `s3-bucket-public-read-prohibited` + `AWS-DisableS3BucketPublicReadWrite`
- Open SSH → Session Manager + Config `restricted-ssh` + revoke via Lambda/SSM
- Exposed key → Health event → delete or deactivate the key + CloudTrail review
- Compromised EC2 → quarantine SG + snapshot + replace
- HTTP traffic → redirect to HTTPS + `aws:SecureTransport` + Config checks

Checked against public documentation on 29 December 2026. Sources are listed at the end of each domain's notes file.
