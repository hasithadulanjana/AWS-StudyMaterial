# DOP-C02 Domain 5 — Incident and Event Response (14%)

Tasks: 5.1 Manage event sources to process, notify, and take action in response to events. 5.2 Implement configuration changes in response to events. 5.3 Troubleshoot system and application failures.

---

## Task 5.1 — Event sources and event processing

### Event sources

| Source | What it emits | How to consume |
|---|---|---|
| **AWS Health** | Service events (outages), scheduled changes (EC2 retirement, RDS maintenance, certificate expiry), account notifications, security notifications (e.g., exposed keys `AWS_RISK_CREDENTIALS_EXPOSED`) | **Health Dashboard** (account + **organizational view** via delegated admin), **EventBridge** (`source: aws.health`, `detail-type: AWS Health Event`), Health API (Business Support+, Enterprise Support or Unified Operations plan; legacy Business and Enterprise On-Ramp plans also work) |
| **EventBridge** (AWS service events) | State changes from many AWS services (EC2, ASG, ECS task state, CodePipeline, CodeBuild, CodeDeploy, GuardDuty, Security Hub, Config, Inspector, Macie, S3 (when enabled), Health, etc.) | Rules on default bus |
| **CloudTrail via EventBridge** | "AWS API Call via CloudTrail" for management API calls (write calls; read-only calls not delivered by default unless enabled) | Rules matching `eventSource`/`eventName` |
| **CloudWatch alarms** | Alarm state changes | Alarm actions or EventBridge `CloudWatch Alarm State Change` |
| **S3 Event Notifications** | Object created/removed/restored/replication events | SNS, SQS, Lambda, EventBridge |
| Custom apps / SaaS | `PutEvents` to custom bus; partner event sources (Zendesk, Datadog, PagerDuty, Auth0, Shopify) | Partner event bus |
| **Config** | Compliance changes, configuration item changes | EventBridge, SNS |

### Event-driven architecture patterns

| Pattern | Services | Notes |
|---|---|---|
| **Fan-out** | SNS → multiple SQS/Lambda; EventBridge rule with up to 5 targets per rule (use multiple rules or SNS for more) | Independent consumers, isolated failures |
| **Queuing / buffering** | SQS (standard/FIFO) + Lambda/ECS consumers; DLQ | Smooth bursts, retries, back-pressure |
| **Event streaming** | Kinesis Data Streams / MSK; DynamoDB Streams | Ordered per shard, replay, multiple consumers |
| **Routing by content** | EventBridge rules with patterns; SNS filter policies | Decouple producers from consumers |
| **Orchestration** | Step Functions | Multi-step with retries, compensation, human approval |
| **Choreography** | Services react to each other's events via EventBridge | Loose coupling, harder end-to-end visibility |
| **Scheduled** | EventBridge Scheduler / scheduled rules | Replace cron servers |
| **Point-to-point integration** | EventBridge Pipes (SQS/Kinesis/DynamoDB Streams/MSK → filter → enrich (Lambda/Step Functions/API) → target) | Less glue code |

EventBridge details:
- Event buses: default, custom (renamed "Custom Event Bus - Classic" in September 2026, when a new subscriber-based Custom Event Bus with built-in retention launched; the rule, target, retry and DLQ notes here describe the default and Classic buses), partner; **cross-account** (bus policy + rule target = other account's bus ARN, IAM role for target) and **cross-Region** targets.
- **Archive and replay** events (recover from consumer bugs).
- **Schema registry** + discovery, code bindings.
- **Input transformer** (`InputPathsMap` + `InputTemplate`) to craft notification text.
- **API destinations** (HTTP endpoints with connections/auth, rate limits) — e.g., post to Slack/PagerDuty/Jira.
- Retry policy (max age up to 24 h, max attempts up to 185) and **DLQ** (SQS) per target.

SNS details: standard vs FIFO, subscription **filter policies** (attributes or message body), message delivery retries per protocol, DLQ per subscription, encryption with KMS (key policy must allow publishing services, e.g., `events.amazonaws.com`, `cloudwatch.amazonaws.com`), raw message delivery to SQS/HTTP.

SQS details: visibility timeout (≥ 6× Lambda timeout when Lambda is consumer), DLQ with `maxReceiveCount`, long polling, delay queues, message timers, **partial batch response** with Lambda (`ReportBatchItemFailures`), Lambda event source **maximum concurrency**, FIFO message groups.

Kinesis + Lambda: batch size, batching window, starting position (TRIM_HORIZON / LATEST / AT_TIMESTAMP), **bisect on error**, **maximum retry attempts**, **maximum record age**, on-failure destination (SQS/SNS/S3), **tumbling windows** for aggregation, enhanced fan-out consumers.

Lambda async: built-in retries (2 by default), **destinations** (on success / on failure → SQS, SNS, Lambda, EventBridge; S3 for on failure only) preferred over DLQ (more context).

### Typical event workflows on the exam

1. **AWS Health scheduled EC2 retirement** → EventBridge rule (`aws.health`, `eventTypeCode: AWS_EC2_PERSISTENT_INSTANCE_RETIREMENT_SCHEDULED` for EBS-backed instances; `AWS_EC2_INSTANCE_RETIREMENT_SCHEDULED` is the instance store-backed variant) → SSM Automation (`AWS-RestartEC2Instance`) stops/starts an EBS-backed instance (moves to new host) or Lambda notifies owner.
2. **Exposed access key** (`AWS_RISK_CREDENTIALS_EXPOSED` Health event) → Step Functions: delete (or deactivate) the key, summarize its recent CloudTrail activity, notify security (the AWS "aws-health-tools" sample pattern; the sample deletes the key).
3. **GuardDuty finding** (EC2 crypto-mining) → EventBridge → Lambda/SSM: isolate instance (replace SGs with quarantine SG), snapshot EBS, tag, notify.
4. **CodePipeline failure** → EventBridge → SNS / Amazon Q Developer in chat applications (formerly AWS Chatbot).
5. **Security group opened to 0.0.0.0/0** → CloudTrail `AuthorizeSecurityGroupIngress` event → EventBridge → Lambda revokes rule; or Config rule `restricted-ssh` + auto remediation.
6. **ECS task stopped unexpectedly** → `ECS Task State Change` (`lastStatus: STOPPED`, `stoppedReason`) → Lambda logs/alerts.
7. **ASG launch failure** → `EC2 Instance Launch Unsuccessful` event → SNS.
8. **S3 object upload** → EventBridge → Step Functions processing pipeline.

---

## Task 5.2 — Configuration changes in response to events

### Fleet management services

- **Systems Manager**: Run Command (immediate changes), State Manager (enforce desired state), Automation (multi-step changes, e.g., update AMI and replace instances, rotate instance profile), Patch Manager, Parameter Store (central config read by apps), AppConfig (dynamic config/flags), Distributor.
- **AWS Auto Scaling / EC2 Auto Scaling**: change desired capacity/launch template in response to alarms or schedules; instance refresh after AMI updates; lifecycle hooks for config steps.
- **Change control**: SSM Change Calendar (block changes during events), Change Manager approvals (Change Manager is closed to new customers since 7 November 2025).

### Configuration management services

- **AWS Config**: detects non-desired state → remediation (SSM Automation) or EventBridge rule on `Config Rules Compliance Change`.
- **Config + Systems Manager** examples:
  - Unencrypted EBS created → notify/terminate (can't encrypt in place).
  - S3 bucket public → `AWS-DisableS3BucketPublicReadWrite`.
  - IAM access key older than 90 days (`access-keys-rotated`) → deactivate via custom runbook.
  - CloudTrail disabled (`cloudtrail-enabled`) → re-enable with a custom Automation runbook (`aws:executeAwsApi` → `StartLogging`), and prevent it with an SCP.
  - Required tags missing → add tags/notify.
  - SSH open to world (`restricted-ssh`) → `AWS-DisablePublicAccessForSecurityGroup`.
  - Instance not managed by SSM → attach instance profile via Automation (`AWSSupport-*` / DHMC).

### Modifying infrastructure in response to events

| Event | Automated change |
|---|---|
| CPU high | Target tracking scale out |
| Queue backlog | Scale consumers |
| AZ impairment | ARC zonal shift (manual/autoshift) |
| Region impairment | Route 53 failover / ARC routing control / Region switch plan |
| New AMI published (Image Builder) | Update launch template + ASG instance refresh |
| Cost budget exceeded | Budgets action: apply SCP/IAM policy, stop instances |
| Certificate nearing expiry (ACM imported certs: Health/EventBridge `ACM Certificate Approaching Expiration`) | Notify / re-import automation |
| DB storage low | RDS storage autoscaling, or alarm → Automation to modify allocated storage |
| Secret rotation event | Restart tasks/refresh config (EventBridge `RotationSucceeded` → ECS force new deployment) |
| Parameter changed | EventBridge Parameter Store change event → Run Command to reload app config |

### Remediating non-desired state — principles

- Prefer **preventive** (SCPs, IAM, Hooks) → **detective + automatic remediation** (Config + SSM) → **manual** (OpsCenter OpsItem with runbook).
- Make remediations **idempotent**, scoped (tags), rate-limited (concurrency, error thresholds), logged, and reversible; add approvals for disruptive actions (`aws:approve`).

---

## Task 5.3 — Troubleshooting system and application failures

### Tools

| Tool | Use |
|---|---|
| **CloudWatch** metrics/logs/alarms, Logs Insights, Contributor Insights (top-N contributors: IPs, URLs, error sources), X-Ray trace map (formerly ServiceLens map)/Application Signals | Symptoms and correlation |
| **X-Ray** | Latency/errors per service hop, faults vs errors vs throttles |
| **AWS Health** | Is it AWS? Account-specific events and open issues |
| **Systems Manager OpsCenter** | Central OpsItems with related resources, CloudTrail/Config context, runbooks |
| **SSM Incident Manager** | Response plans, engagements/escalations, timeline (closed to new customers since 7 November 2025; existing customers can keep using it) |
| **CloudTrail** | Who changed what, when (root cause of config changes) |
| **AWS Config** timeline | Configuration history of the resource |
| **CloudWatch Synthetics** | Reproduce user-facing failures, screenshots, HAR files |
| **CloudWatch investigations** (AI-assisted operational investigations) | Hypotheses and correlated signals during incidents (awareness) |
| **VPC Reachability Analyzer / Flow Logs** | Network path issues |

**Root cause analysis**: timeline (deploy/config change events from CloudTrail/Config/CodePipeline) + metrics (when did errors start) + logs/traces (what failed) + 5 whys → corrective actions (automation, alarms, tests) → post-incident review.

### Failed deployments — error to cause

**CodePipeline**
| Symptom | Cause / fix |
|---|---|
| Source action fails for GitHub | CodeConnections connection pending/unauthorized; app uninstalled from repo |
| `Insufficient permissions` / AccessDenied on artifacts | Pipeline role lacks S3/KMS; cross-account CMK/bucket policy missing |
| Lambda invoke action stays "In progress", then fails | Function never called `PutJobSuccessResult`/`PutJobFailureResult`; with no reply the action times out after 20 minutes |
| Manual approval expired | 7-day default timeout (configurable per action from 5 minutes to 60 days) |
| Pipeline not triggering | EventBridge rule/trigger filter mismatch (branch/file path), polling disabled |

**CodeBuild**
| Symptom | Cause / fix |
|---|---|
| `YAML_FILE_ERROR` / buildspec not found | Wrong path/name, indentation, version key |
| `COMMAND_EXECUTION_ERROR` | Command non-zero exit — check logs |
| `Cannot connect to the Docker daemon` | Privileged mode not enabled |
| Timeout reaching internet in VPC build | Private subnet without NAT/VPC endpoints |
| ECR push denied | Role lacks ECR permissions / repo policy |
| `AccessDenied` getting parameters/secrets | Role lacks `ssm:GetParameters`/`secretsmanager:GetSecretValue`/`kms:Decrypt` |
| Slow builds | Enable caching, larger compute, reserved capacity |

**CodeDeploy** — see Domain 1 table (agent, ApplicationStop, health constraints, timeouts, IAM).

**CloudFormation**
| Status / error | Cause / fix |
|---|---|
| `CREATE_FAILED` "resource already exists" | Fixed names colliding (S3 bucket, IAM role, log group) — use generated names or import |
| Wait condition / `CreationPolicy` timeout | cfn-signal not sent (networking, cfn-init failure, wrong resource name) |
| `UPDATE_ROLLBACK_FAILED` | Resource changed/deleted outside CFN or permissions missing → fix and `ContinueUpdateRollback` (skip resources, or `--force-rollback`) |
| `DELETE_FAILED` | Non-empty S3 bucket, resources in use (ENIs from Lambda in VPC, SG referenced), exports still imported by other stacks → empty/clean up, retry with `--retain-resources` |
| Custom resource stuck | Lambda didn't respond to ResponseURL; times out |
| `Export ... cannot be updated as it is in use` | Cross-stack import dependency |
| API rate exceeded / limits | Service quotas, too many concurrent StackSet operations |
| StackSet instance `OUTDATED` | Failed operation in that account/Region (e.g., missing execution role, quota); check instance status reason |
| Drift | Manual changes; reconcile |

**CloudWatch Synthetics** canary failures: script errors vs endpoint failures — check screenshots, HAR, logs in S3; canary in VPC needs NAT/endpoints.

### Failed processes

**Auto Scaling**
| Symptom | Cause |
|---|---|
| Instances launch then terminate repeatedly | Failing ELB health checks (wrong path/port/SG), grace period too short, user data failing |
| `Launch failed` / capacity errors | Insufficient capacity in AZ (diversify instance types/AZs), quota (vCPU limits), invalid AMI/KMS key permissions (encrypted AMI shared without KMS grant for the ASG service-linked role), invalid launch template |
| Not scaling out | Alarm not breaching (wrong metric/statistic), max capacity reached, cooldown, suspended processes |
| Scale-in removes instances doing work | Use scale-in protection / lifecycle hooks |
| Instances stuck `Pending:Wait` | Lifecycle hook not completed → timeout default 1 h |

**ECS**
| Symptom | Cause |
|---|---|
| Tasks stuck `PENDING` | No capacity (EC2 launch type: insufficient CPU/memory/ports; ENI limits for awsvpc), Fargate capacity, image pull slow |
| `CannotPullContainerError` | No route to ECR (private subnet without NAT/VPC endpoints `ecr.api`, `ecr.dkr`, S3 gateway), task execution role (Fargate) or container instance role (EC2) lacks ECR permissions, wrong image tag, Docker Hub rate limit |
| `ResourceInitializationError` (secrets/logs) | Execution role lacks Secrets Manager/SSM/KMS/Logs permissions or no network path |
| Tasks keep restarting | Container health check failing, essential container exiting, app crash (`stoppedReason`, exit code), OOM (`OutOfMemoryError: Container killed due to memory usage` → raise memory) |
| Deployment never completes | Health checks failing; circuit breaker rolls back; `minimumHealthyPercent` too high with no spare capacity |
| Agent disconnected (EC2) | Instance role missing `AmazonEC2ContainerServiceforEC2Role`, ECS agent stopped |

**EKS**
| Symptom | Cause |
|---|---|
| Pods `Pending` | Insufficient node capacity (autoscaler), taints/tolerations, PVC binding, IP exhaustion in subnets (VPC CNI — use prefix delegation / larger subnets / custom networking) |
| `ImagePullBackOff` | Registry access/permissions (node role needs ECR read), wrong image |
| `CrashLoopBackOff` | App crash, failing liveness probe, missing config/secrets |
| Nodes `NotReady` / not joining | Node IAM role not mapped (access entries / aws-auth), SGs, bootstrap failure, kubelet errors |
| `Unauthorized` with kubectl | IAM principal not in EKS access entries / aws-auth ConfigMap |
| Pod can't call AWS APIs | IRSA/Pod Identity misconfigured (trust policy, service account annotation/association) |

**Lambda**
| Symptom | Cause |
|---|---|
| `Task timed out` | Timeout too low; VPC function without NAT/endpoints calling AWS APIs/internet |
| Throttles (429) | Concurrency limit / reserved concurrency too low |
| `AccessDenied` | Execution role missing permissions; KMS key for env vars |
| High latency first call | Cold starts → provisioned concurrency / SnapStart |
| SQS messages reprocessed | Visibility timeout < function timeout, no partial batch response |
| Stream processing stuck (iterator age rising) | Poison record → bisect, max retry, on-failure destination |

**API Gateway**: 502 (bad Lambda proxy response format), 504 (integration timeout 29 s default; can be raised for Regional and private REST APIs), 429 (throttling), 403 (WAF, resource policy, missing API key, wrong stage/path, IAM auth).

**ALB**: 502 (target closed connection / bad response), 503 (no registered targets, or all targets `unused`; if every target is unhealthy the ALB fails open instead), 504 (target timeout), 460 (client closed), 4xx/5xx split by `HTTPCode_ELB_*` vs `HTTPCode_Target_*` (tells you whether ALB or app generated it). Enable access logs to S3 for detail.

---

## Domain 5 quick decision table

| Scenario | Answer |
|---|---|
| Notify team about AWS scheduled maintenance affecting their instances | AWS Health → EventBridge rule → SNS/Amazon Q Developer in chat applications (Chatbot) (org view for all accounts) |
| Auto-respond to exposed access key | Health `AWS_RISK_CREDENTIALS_EXPOSED` → EventBridge → Step Functions/Lambda (deactivate key, notify) |
| Isolate compromised EC2 on GuardDuty finding | EventBridge → Lambda/SSM Automation → quarantine SG, snapshot |
| Replay events after consumer bug fix | EventBridge archive and replay |
| Send events to Slack/PagerDuty without Lambda | EventBridge API destination |
| Need >5 targets for one event | Multiple rules or SNS fan-out |
| Reload app config when parameter changes | Parameter Store change event → Run Command / AppConfig |
| Auto-fix public S3 bucket | Config rule + SSM Automation remediation |
| Tasks fail `CannotPullContainerError` in private subnet | Add VPC endpoints (ecr.api, ecr.dkr, S3 gateway, logs) or NAT; check execution role (Fargate) or instance role (EC2) |
| CFN `UPDATE_ROLLBACK_FAILED` | Fix out-of-band change, ContinueUpdateRollback with skip |
| Lambda in VPC times out calling S3 | S3 gateway endpoint / NAT |
| Distinguish ALB vs app 5xx | `HTTPCode_ELB_5XX_Count` vs `HTTPCode_Target_5XX_Count` |
| Find who deleted a resource | CloudTrail event history / Lake query (Lake is for existing customers only; closed to new customers since 31 May 2026) |
| Top IPs causing 4xx | CloudWatch Contributor Insights on access logs |

## Labs

1. EventBridge rule on EC2 state change → SNS email with input transformer.
2. GuardDuty sample findings → EventBridge → Lambda that tags the instance.
3. Break an ECS service (remove execution role ECR permission), read `stoppedReason`, fix.
4. Create a CFN `UPDATE_ROLLBACK_FAILED` by deleting a resource manually mid-update, recover it.
5. Archive events on a custom bus (Custom Event Bus - Classic) and replay them.

## Sources

Checked against public documentation on 29 December 2026.

- Exam guide, Domain 5: https://docs.aws.amazon.com/aws-certification/latest/devops-engineer-professional-02/devops-engineer-professional-02-domain5.html
- AWS Health API (support plans): https://docs.aws.amazon.com/health/latest/ug/health-api.html
- AWS Health with EventBridge: https://docs.aws.amazon.com/health/latest/ug/cloudwatch-events-health.html
- AWS Health organizational view on EventBridge: https://docs.aws.amazon.com/health/latest/ug/aggregating-health-events.html
- AWS Health EC2 retirement automation: https://docs.aws.amazon.com/health/latest/ug/automating-instance-actions.html
- AWS Health Tools, exposed credentials sample (linked from the AWS Health guide): https://github.com/aws/aws-health-tools/blob/master/automated-actions/AWS_RISK_CREDENTIALS_EXPOSED/README.md
- EventBridge quotas: https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-quota.html
- EventBridge retry policy: https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rule-retry-policy.html
- EventBridge events delivered via CloudTrail: https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-service-event-cloudtrail.html
- EventBridge relaunches custom event buses: https://aws.amazon.com/about-aws/whats-new/2026/09/eventbridge-relaunches-custom-event-buses/; migrating from Custom Event Bus - Classic: https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-custom-bus-migrate.html
- Amazon Q Developer in chat applications (formerly AWS Chatbot): https://docs.aws.amazon.com/chatbot/latest/adminguide/what-is.html
- Lambda with SQS (visibility timeout): https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html
- Lambda async invocation destinations: https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-retain-records.html
- CloudFormation continue update rollback: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-continueupdaterollback.html
- CloudFormation exports (a stack whose exports are imported can't be deleted): https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-stack-exports.html
- Lambda Kinesis on-failure destinations: https://docs.aws.amazon.com/lambda/latest/dg/kinesis-on-failure-destination.html
- Incident Manager availability change: https://docs.aws.amazon.com/incident-manager/latest/userguide/incident-manager-availability-change.html
- Change Manager availability change: https://docs.aws.amazon.com/systems-manager/latest/userguide/change-manager-availability-change.html
- CodePipeline quotas (manual approval timeout): https://docs.aws.amazon.com/codepipeline/latest/userguide/limits.html
- CodeBuild troubleshooting: https://docs.aws.amazon.com/codebuild/latest/userguide/troubleshooting.html; generic `COMMAND_EXECUTION_ERROR` example: https://docs.aws.amazon.com/solutions/latest/landing-zone-accelerator-on-aws/problem-core-pipeline-failure.html
- CloudTrail Lake availability change: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake-service-availability-change.html
- ECS CannotPullContainer errors (execution role on Fargate, instance role on EC2): https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_cannot_pull_image.html; ECR interface VPC endpoints: https://docs.aws.amazon.com/AmazonECR/latest/userguide/vpc-endpoints.html
- API Gateway quotas (integration timeout): https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-execution-service-limits-table.html
- ALB troubleshooting (HTTP errors): https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html
- X-Ray trace map (X-Ray service map and ServiceLens map combined): https://docs.aws.amazon.com/xray/latest/devguide/xray-console-servicemap.html; CloudWatch application map: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/ServiceMap.html
