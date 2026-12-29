# DOP-C02 Domain 4 — Monitoring and Logging (15%)

Tasks: 4.1 Configure the collection, aggregation, and storage of logs and metrics. 4.2 Audit, monitor, and analyze logs and metrics to detect issues. 4.3 Automate monitoring and event management of complex environments.

---

## Task 4.1 — Collection, aggregation, storage

### CloudWatch metrics fundamentals

- **Namespace** (e.g., `AWS/EC2`, `MyApp`), **metric name**, **dimensions** (up to 30 name/value pairs; each unique combination is a separate metric), **timestamp**, **unit**, **statistics** (Average, Sum, Min, Max, SampleCount, percentiles p90/p99, trimmed mean).
- **Resolution**: standard 60 s; **high-resolution** custom metrics down to 1 s (alarms at 10 s or 30 s periods). EC2 basic monitoring 5 min (status check metrics 1 min), **detailed monitoring** 1 min (paid).
- Retention: 1-s data 3 h, 60-s data 15 days, 5-min data 63 days, 1-h data 455 days (15 months).
- Metrics can't be deleted; they expire.
- Custom metrics via `PutMetricData` (batch up to 1,000 metrics per call), **Embedded Metric Format** (structured JSON logs auto-extracted to metrics; asynchronous, no `PutMetricData` calls, suited to Lambda and other short-lived compute), CloudWatch agent, StatsD/collectd.
- **Metric math** (e.g., error rate = errors/requests × 100), **Metrics Insights** (SQL over metrics, e.g., top 10 instances by CPU), **search expressions**.

### Default metrics worth memorizing

| Service | Key metrics |
|---|---|
| EC2 | `CPUUtilization`, `NetworkIn/Out`, `DiskReadOps` (instance store), `StatusCheckFailed_Instance`, `StatusCheckFailed_System`, `StatusCheckFailed_AttachedEBS`, `CPUCreditBalance` (burstable). **No memory or disk space** → CloudWatch agent |
| ALB | `RequestCount`, `TargetResponseTime`, `HTTPCode_Target_5XX_Count`, `HTTPCode_ELB_5XX_Count`, `HealthyHostCount`, `UnHealthyHostCount`, `RejectedConnectionCount`, `RequestCountPerTarget` |
| NLB | `ActiveFlowCount`, `NewFlowCount`, `ProcessedBytes`, `TCP_Target_Reset_Count`, `UnHealthyHostCount` |
| RDS | `CPUUtilization`, `FreeableMemory`, `FreeStorageSpace`, `DatabaseConnections`, `ReadLatency/WriteLatency`, `ReplicaLag`, **`DiskQueueDepth`** (queue length), `ReadIOPS/WriteIOPS` |
| Aurora | `AuroraReplicaLag`, `AuroraGlobalDBReplicationLag`, `Deadlocks`, `BufferCacheHitRatio` |
| DynamoDB | `ConsumedRead/WriteCapacityUnits`, `ThrottledRequests`, `ReadThrottleEvents`, `SystemErrors`, `SuccessfulRequestLatency`, `ReplicationLatency` |
| Lambda | `Invocations`, `Errors`, `Throttles`, `Duration`, `ConcurrentExecutions`, `IteratorAge` (streams), `DeadLetterErrors`, `AsyncEventAge` |
| SQS | `ApproximateNumberOfMessagesVisible`, `ApproximateAgeOfOldestMessage`, `NumberOfMessagesSent/Received/Deleted`, `ApproximateNumberOfMessagesNotVisible` |
| API Gateway | `Count`, `4XXError`, `5XXError`, `Latency`, `IntegrationLatency`, `CacheHitCount` |
| ECS | `CPUUtilization`, `MemoryUtilization` (service), Container Insights for task-level |
| Kinesis | `IncomingRecords`, `GetRecords.IteratorAgeMilliseconds`, `WriteProvisionedThroughputExceeded`, `ReadProvisionedThroughputExceeded` |
| CloudFront | `Requests`, `4xxErrorRate`, `5xxErrorRate`, `CacheHitRate` (additional metrics) — in us-east-1 |
| Billing | `EstimatedCharges` — us-east-1 only |

### CloudWatch agent

- Collects **memory, disk space, swap, processes (procstat), netstat**, custom app logs, Windows performance counters and event logs; on EC2 and **on-prem**; also StatsD/collectd; sends metrics to CloudWatch or Amazon Managed Service for Prometheus (`metrics_destinations`), sends traces to X-Ray, and can scrape Prometheus metrics. Built on the OpenTelemetry Collector; the OpenTelemetry configuration is now AWS's recommended model.
- Config JSON via wizard; store it in **SSM Parameter Store** (`AmazonCloudWatch-*`) and deploy with SSM (`AWS-ConfigureAWSPackage` to install `AmazonCloudWatchAgent`, `AmazonCloudWatch-ManageAgent` to apply config) — the DevOps-approved fleet method.
- IAM: `CloudWatchAgentServerPolicy` on instance profile (or on-prem credentials profile).
- With the Classic configuration, metrics land in the `CWAgent` namespace by default; `append_dimensions` (InstanceId, ASG name) and `aggregation_dimensions`.

### CloudWatch Logs

- **Log groups** (retention 1 day → 10 years or never expire; **KMS encryption** with CMK — key policy must allow `logs.<region>.amazonaws.com`), **log streams**.
- **Log classes**: Standard vs **Essentials** (formerly **Infrequent Access**): lower ingestion price only (storage and Logs Insights prices are the same); no metric filters, subscription filters, Live Tail, anomaly detection, field indexes, EMF or `GetLogEvents`/`FilterLogEvents`; Logs Insights, export to S3, KMS and data masking still work. The class can't be changed after creation.
- Sources: agent, Lambda (automatic), ECS `awslogs`/FireLens, API Gateway execution/access logs, VPC Flow Logs, Route 53 resolver/query logs, CloudTrail, RDS log exports, EKS control plane logs, etc.
- **Metric filters**: pattern → metric (count occurrences of `ERROR`, extract latency value with JSON pattern `{ $.latency > 1000 }`); apply only to **new** log events; optional default value (e.g., 0) for periods with logs but no match (not allowed together with dimensions); dimensions from JSON fields.
- **Subscription filters** (real-time stream): destinations **Kinesis Data Streams**, **Data Firehose**, **Lambda**, an HTTPS **OTLP** endpoint (same account only), **OpenSearch Service** (via managed Lambda); **up to 5 subscription filters per log group** (Standard log class only); one **account-level subscription filter policy** per Region (all log groups or a subset chosen by selection criteria).
- **Cross-account log delivery**: destination (Kinesis stream/Firehose) in central account + **destination access policy** allowing source accounts/org → subscription filter in source accounts points to the destination ARN. Typical: all accounts → central Kinesis → Firehose → S3 (and OpenSearch).
- **Export to S3** (`CreateExportTask`, batch, up to 12 h delay, one active task per account, SSE-S3/KMS bucket) vs subscription (real-time).
- **Logs Insights** query language:

```
fields @timestamp, @message, @logStream
| filter @message like /ERROR/ and status >= 500
| parse @message "user=* latency=*ms" as user, latency
| stats count(*) as errors, avg(latency) by bin(5m), user
| sort errors desc
| limit 20
```
  Lambda example: `filter @type = "REPORT" | stats max(@maxMemoryUsed/1000/1000) as maxMB, avg(@duration) by bin(1h)`. Query multiple log groups (up to 50 picked by name, or up to 15,000 by name prefix or "all log groups") and across accounts with cross-account observability; saved queries; field indexes for faster queries; natural-language query generation.
- Filter pattern syntax (for metric/subscription filters and `FilterLogEvents`): terms (`ERROR`), exclusion (`ERROR -Retrying`), OR via `?ERROR ?WARN`, JSON (`{ $.eventType = "UpdateTrail" }`), space-delimited (`[ip, user, ..., status_code = 5*, bytes]`).
- **Live Tail** for real-time viewing; **anomaly detection** on log patterns; **data protection policies** (mask PII like emails, credit cards; audit findings).

### Metric streams

- **CloudWatch Metric Streams**: continuous near-real-time streaming of metrics (all or filtered namespaces/metrics) to **Amazon Data Firehose** → S3, or third-party (Datadog, Splunk, New Relic, Dynatrace) via HTTP endpoint; formats **JSON** or **OpenTelemetry 0.7/1.0**; cross-account from a monitoring account; choose statistics (including percentiles).
- Use instead of polling `GetMetricData` for external monitoring tools.

### Securing logs and metrics

- Encrypt: CloudWatch Logs with KMS CMK (associate at log group creation or later; `logs:AssociateKmsKey`), S3 log buckets with SSE-KMS + bucket policies (TLS-only, deny delete), CloudTrail with SSE-KMS + **log file validation**, Firehose encryption, Kinesis SSE.
- In transit: TLS to all endpoints; VPC interface endpoints for `logs`, `monitoring` to keep traffic private.
- IAM for collection: instance profile for agent; Flow Logs permissions (S3 bucket policy for `delivery.logs.amazonaws.com`, or an IAM role trusting `vpc-flow-logs.amazonaws.com` for CloudWatch Logs), Firehose roles, subscription role allowing CloudWatch Logs to put to Kinesis (`logs.amazonaws.com` trust).
- Immutable retention: S3 Object Lock, separate log archive account, restrict `logs:DeleteLogGroup` with SCP.

### Lifecycle management

- CloudWatch Logs retention per log group (automate: Config rule `cw-loggroup-retention-period-check` + remediation, or Lambda on `CreateLogGroup` events).
- S3 lifecycle (Standard → IA → Glacier → expire); Firehose partitioned/compressed Parquet output for Athena.
- OpenSearch index lifecycle (ISM) to UltraWarm/cold.

---

## Task 4.2 — Audit, monitor, analyze

### CloudWatch alarms

- States `OK`, `ALARM`, `INSUFFICIENT_DATA`; period, **evaluation periods**, **datapoints to alarm** (M of N); **missing data treatment** (`missing`, `notBreaching`, `breaching`, `ignore`); statistic/percentile; static threshold, **anomaly detection** (band of N standard deviations based on ML model of history, accounts for daily/weekly seasonality and trends; exclude anomalous periods from training), **metric math** expressions.
- **Composite alarms**: rule expressions `ALARM(A) AND ALARM(B)`; reduce noise; **actions suppression** (e.g., suppress during deployments or when a parent alarm is firing).
- Actions: SNS, Auto Scaling, **EC2 actions** (stop, terminate, reboot, **recover**), SSM OpsItem / Incident Manager incident (Incident Manager is closed to new customers since 7 November 2025), **Lambda**, start a CloudWatch investigation.
- Alarm on custom metrics same as standard; alarm on Logs metric filter metrics (e.g., `RootLoginCount >= 1`).
- CIS-style alarms: unauthorized API calls, console sign-in without MFA, root usage, IAM policy changes, CloudTrail config changes, security group/NACL changes — implemented with **CloudTrail → CloudWatch Logs → metric filter → alarm → SNS**.

### Dashboards and visualizations

- **CloudWatch dashboards**: cross-account and cross-Region widgets, automatic dashboards per service, variables, alarms widgets, Logs Insights widgets, sharing (public/SSO), **Application Signals** application map and the **X-Ray trace map** (the old ServiceLens service map now lives in the X-Ray trace map).
- **AWS Quick Sight** (formerly Amazon QuickSight, then Amazon Quick Sight, the name the exam guide uses; renamed AWS Quick Sight in November 2026): BI dashboards over Athena/S3/CUR/Redshift data — e.g., visualize CloudTrail or ALB logs queried by Athena, SPICE.
- **Amazon Managed Grafana**: dashboards over CloudWatch, AMP, X-Ray, OpenSearch, Athena; Identity Center auth.

### AWS X-Ray

- Concepts: **trace** (request end-to-end, trace ID header `X-Amzn-Trace-Id`), **segments** (per service), **subsegments** (downstream calls), **annotations** (indexed key-value for filter expressions, e.g., `annotation.customer_tier = "gold"`), **metadata** (not indexed), **service map / trace map**, **groups** (filter expressions with their own metrics/insights), **sampling rules** (reservoir per second + fixed rate; default 1 req/s + 5%), **X-Ray Insights** (anomaly notifications).
- Instrumentation: **ADOT/OpenTelemetry SDKs** (AWS's recommended path for new instrumentation) or X-Ray SDKs (legacy; the SDKs and the daemon are in maintenance mode since 25 February 2026, security fixes only); **X-Ray daemon** or **CloudWatch agent / ADOT Collector** listening on UDP 2000.
- Service configs:
  - **Lambda**: enable **active tracing** (CloudFormation `TracingConfig: Mode: Active`; SAM `Tracing: Active`); role needs `xray:PutTraceSegments`, `xray:PutTelemetryRecords` (`AWSXRayDaemonWriteAccess`).
  - **API Gateway**: enable X-Ray tracing on the stage (REST APIs).
  - **ECS**: run X-Ray daemon / ADOT collector as a **sidecar container** (port 2000/udp), task role with X-Ray write; on EC2 launch type can be a daemon service.
  - **EKS**: ADOT Collector as DaemonSet/sidecar via **ADOT add-on**; or CloudWatch Observability add-on (Application Signals).
  - **Elastic Beanstalk**: enable X-Ray daemon in configuration (`.ebextensions` option `XRayEnabled: true`).
  - **EC2**: install daemon/agent; instance profile.
  - SNS, SQS, Step Functions, EventBridge propagate trace headers (Step Functions tracing toggle).
- **Transaction Search**: ingest spans to CloudWatch Logs for search/analytics; **Application Signals** builds SLOs on top.

### Amazon Inspector and assessments

- **Inspector (v2)**: continuous, automatic — EC2 (SSM agent-based or agentless via EBS snapshots), ECR images, Lambda functions & code; **CIS benchmark assessments** for EC2 OS (on-demand/scheduled, tag-targeted); network reachability findings; risk score; findings to Security Hub + EventBridge; suppression rules; SBOM export.
- Legacy "assessment templates" (Inspector Classic: CVE, CIS, Security best practices, Network reachability rules packages, agent-based) appear in the exam guide wording; Inspector Classic reached end of support on 20 May 2026, and the modern equivalent is continuous scanning + CIS scans.

### AWS Config rules (monitoring side)

- Evaluate resource configs: managed rules (hundreds), custom Lambda rules, **custom Guard policy rules**; trigger types: **configuration changes** (resource type/tag scope) or **periodic** (1, 3, 6, 12, 24 h); compliance timeline; **conformance packs**; **aggregators** for multi-account/Region view; advanced queries (SQL over current config).
- Config is regional; record global resources (IAM) in one Region only to avoid duplicates.

### CloudTrail events

- **Management events** (control plane, on by default 90-day **Event history**), **data events** (S3 object-level, Lambda invoke, DynamoDB item-level, etc. — opt-in, high volume; **advanced event selectors** to filter), **network activity events** (VPC endpoint API calls), **Insights events** (unusual API call rate/error rate).
- Trails: multi-Region, **organization trail**, to S3 (+ optional CloudWatch Logs + EventBridge), SSE-KMS, **log file integrity validation** (digest files, `validate-logs` CLI).
- **CloudTrail Lake**: event data stores, SQL queries, ingest non-AWS events, cross-account, dashboards. Closed to new customers since 31 May 2026 (existing customers continue; AWS points new users to CloudWatch).
- Delivery to S3 averages about 5 minutes after the API call (not guaranteed); EventBridge receives management events near real-time (for "AWS API Call via CloudTrail" rules).
- Key fields: `eventSource`, `eventName`, `userIdentity` (type, arn, `sessionContext`, `invokedBy`), `sourceIPAddress`, `errorCode`, `requestParameters`, `responseElements`, `readOnly`.

### Real-time log stream analysis

- **Kinesis Data Streams** as subscription destination → consumers: Lambda, **Managed Service for Apache Flink** (windowed aggregations, anomaly detection with SQL/Java/Python), KCL apps; → Firehose → S3/OpenSearch/Splunk.
- **OpenSearch Service** dashboards for log search, alerting plugin, anomaly detection plugin; OpenSearch Ingestion (Data Prepper pipelines) from S3/HTTP/Kafka.

### Log analysis with Athena and Logs Insights

- **Athena** over S3 logs: CloudTrail (CloudTrail console "create Athena table", partition projection by Region/date), ALB/NLB access logs, CloudFront logs, VPC Flow Logs, S3 server access logs, WAF logs; use partitioning, Parquet (Firehose conversion), and CTAS to reduce scanned data.
- **Logs Insights** for logs still in CloudWatch Logs (recent, ad hoc troubleshooting).

---

## Task 4.3 — Automate monitoring and event management

### Event-driven patterns

- **S3 Event Notifications** → SNS, SQS, Lambda (prefix/suffix filters; one destination per event type/prefix overlap), or **send to EventBridge** (all events, richer filtering, multiple targets, archive/replay).
- **EventBridge** rule with **event pattern** → SNS/Lambda/SQS/Step Functions/SSM Automation/CodePipeline/ECS task/API destination etc.; input transformer to shape messages; DLQ and retry policy on targets.

Event pattern examples:

```json
{
  "source": ["aws.ec2"],
  "detail-type": ["EC2 Instance State-change Notification"],
  "detail": { "state": ["stopped", "terminated"] }
}
```

```json
{
  "source": ["aws.codepipeline"],
  "detail-type": ["CodePipeline Pipeline Execution State Change"],
  "detail": { "state": ["FAILED"], "pipeline": ["prod-pipeline"] }
}
```

```json
{
  "source": ["aws.s3"],
  "detail-type": ["AWS API Call via CloudTrail"],
  "detail": { "eventSource": ["s3.amazonaws.com"], "eventName": ["PutBucketPolicy", "DeleteBucketPolicy", "PutBucketAcl"] }
}
```

Pattern operators: prefix, suffix, `anything-but`, numeric ranges, `exists`, IP address (CIDR), `equals-ignore-case`, wildcard, `$or`.

### Auto scaling capabilities across services (exam guide examples, plus ECS service, Aurora and Lambda)

| Service | Mechanism |
|---|---|
| EC2 Auto Scaling groups | Target tracking / step / scheduled / predictive; warm pools; lifecycle hooks |
| RDS storage auto scaling | Max storage threshold, automatic increases |
| DynamoDB | Application Auto Scaling target tracking on RCU/WCU (table + GSIs), or on-demand |
| ECS capacity provider | Managed scaling of ASG based on `CapacityProviderReservation` |
| ECS service | Application Auto Scaling of desired count |
| EKS autoscalers | Cluster Autoscaler, Karpenter, HPA/VPA |
| Aurora | Replica auto scaling; Serverless v2 ACUs |
| Lambda | Automatic; provisioned concurrency via Application Auto Scaling |

### Alerts and actions

- CloudWatch alarm → **SNS** (email, SMS, HTTPS, Lambda, SQS, Chatbot/Q Developer in chat apps) → humans/automation.
- Alarm → **Lambda** action directly.
- Alarm → **EC2 automatic recovery** (`arn:aws:automate:region:ec2:recover` on `StatusCheckFailed_System`): same instance ID, public/private IPs, EIP, attached EBS, metadata on new hardware (RAM is lost; alarm-based recovery supports instance store only on selected types, and that data is lost). Default **simplified automatic recovery** is on for supported instances (not for instances with instance store volumes or in an ASG).
- Alarm → ASG scaling policy; → SSM OpsItem/Incident.

### Health checks

| Health check | Details |
|---|---|
| **ALB/NLB target group** | Path, port, protocol, thresholds, interval (5–300 s), timeout, matcher (HTTP codes / gRPC codes) |
| **Route 53** | HTTP/HTTPS/TCP endpoint checks from global checkers (interval 30 s or 10 s fast, failure threshold 1–10, string matching in first 5,120 bytes, latency graphs, Regions selection), **calculated** health checks (child checks AND/OR/N of M), **CloudWatch alarm** health checks (classic option for private resources, because public health checkers can't reach private IPs), **private endpoint** health checks from a health check source in your VPC (since November 2026, for private hosted zone records), `EvaluateTargetHealth` on alias |
| ASG | EC2/ELB/Lattice/EBS/custom |
| ECS container health check | `healthCheck` in the container definition (command, interval, timeout, retries, startPeriod) |
| EKS probes | Liveness, readiness, startup |

Health check gotchas: Route 53 health checkers need firewall/SG access from their IP ranges; HTTPS checks don't validate certificates; deep health checks can cause cascading failures.

### Agents on EC2

- **SSM Agent**: preinstalled on many AWS AMIs; needs permissions (instance profile, or Default Host Management Configuration, which needs IMDSv2) + network path/endpoints; update with State Manager association `AWS-UpdateSSMAgent`; hybrid activation for on-prem.
- **CloudWatch agent**: install via SSM Distributor, configure via Parameter Store (see 4.1).
- **CodeDeploy agent**: SSM Distributor / State Manager / user data.
- **Inspector**: uses SSM agent (no separate agent in Inspector v2).

### Config rules for remediation

- Rule → **remediation action** = SSM Automation document (AWS-managed `AWS-EnableS3BucketEncryption`, `AWS-DisableS3BucketPublicReadWrite`, `AWSConfigRemediation-RemoveUnrestrictedSourceIngressRules`, `AWS-PublishSNSNotification`, or custom), **automatic** with retry attempts/seconds, parameters from resource ID, **automation assume role**.
- Org-wide via conformance packs including remediation, or StackSets.
- Alternative: Config compliance change event → EventBridge → Lambda/Step Functions for complex remediation.

---

## Domain 4 quick decision table

| Scenario | Answer |
|---|---|
| Need memory and disk utilization of EC2 | CloudWatch agent (config in Parameter Store, deployed with SSM) |
| Count "OutOfMemoryError" occurrences and alarm | Metric filter on log group + alarm |
| Stream all accounts' app logs to central S3 + OpenSearch in near real time | Cross-account subscription filter → Kinesis/Firehose destination in central account |
| Export logs to Datadog / third party in real time | Subscription filter → Firehose HTTP endpoint; metrics via Metric Streams |
| Ad hoc search of last hour's Lambda errors | Logs Insights |
| Analyze 1 year of ALB logs | Athena on S3 (partitioned) |
| Alert when traffic deviates from normal weekly pattern | Anomaly detection alarm |
| Too many alarms during deployments | Composite alarm with actions suppression |
| Trace latency across API Gateway → Lambda → DynamoDB | X-Ray active tracing (or ADOT/Application Signals) |
| Trace ECS app | X-Ray daemon/ADOT collector sidecar + task role |
| Alert on root login | CloudTrail → CloudWatch Logs → metric filter → alarm → SNS (or EventBridge rule on `ConsoleLogin` by root) |
| Notify on pipeline failure | EventBridge rule on CodePipeline state FAILED → SNS |
| Process new log files dropped in S3 into OpenSearch | S3 event → Lambda → OpenSearch (or OpenSearch Ingestion pipeline) |
| Instance hardware failure recovery keeping IP | EC2 auto recovery alarm action |
| Private endpoint health for Route 53 failover | Route 53 private endpoint health check (since Nov 2026), or the classic CloudWatch alarm-based health check |
| Logs must be encrypted with our key | KMS CMK on log group (key policy for logs service principal) |
| Remediate unencrypted S3 buckets automatically | Config rule + auto remediation SSM document |

## Labs

1. Install CloudWatch agent on 3 instances via SSM with config from Parameter Store; build a dashboard.
2. Metric filter + alarm on `ERROR`; composite alarm combining ALB 5xx and latency.
3. Cross-account log subscription to a Firehose in another account delivering to S3.
4. X-Ray tracing for API Gateway + Lambda + DynamoDB; add annotations and a group.
5. Athena table for CloudTrail logs with partition projection; query `errorCode = 'AccessDenied'`.
6. Metric stream to Firehose → S3.

## Sources

Checked against public documentation on 29 December 2026.

- Exam guide, Domain 4: https://docs.aws.amazon.com/aws-certification/latest/devops-engineer-professional-02/devops-engineer-professional-02-domain4.html
- CloudWatch concepts (dimensions, resolution, retention, alarm periods): https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html; EC2 basic vs detailed monitoring periods: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/manage-detailed-monitoring.html
- PutMetricData API: https://docs.aws.amazon.com/AmazonCloudWatch/latest/APIReference/API_PutMetricData.html
- Embedded metric format: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Embedded_Metric_Format.html
- Systems Manager Default Host Management Configuration: https://docs.aws.amazon.com/systems-manager/latest/userguide/fleet-manager-default-host-management-configuration.html
- CloudWatch agent overview: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html
- CloudWatch agent configuration file: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Agent-Configuration-File-Details.html
- VPC Flow Logs IAM role for CloudWatch Logs: https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs-iam-role.html
- ECS container health check (HealthCheck API): https://docs.aws.amazon.com/AmazonECS/latest/APIReference/API_HealthCheck.html
- CloudWatch Logs log classes: https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CloudWatch_Logs_Log_Classes.html
- CloudWatch Logs subscriptions (5 per log group, 1 account-level filter per Region): https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Subscriptions.html; OTLP filters are same-account only: https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CrossAccountSubscriptions.html
- Logs Insights log group selection: https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Field-Indexing-Selection.html
- Metric filters: https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/MonitoringLogData.html
- Alarm actions: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarm-actions.html
- CloudWatch application map (replaces Service Map): https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/ServiceMap.html; X-Ray trace map (X-Ray service map and ServiceLens map combined): https://docs.aws.amazon.com/xray/latest/devguide/xray-console-servicemap.html
- Amazon Quick is now AWS Quick: https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-quick-aws-quick/
- X-Ray SDK and daemon support timeline: https://docs.aws.amazon.com/xray/latest/devguide/xray-sdk-daemon-timeline.html
- Lambda X-Ray tracing: https://docs.aws.amazon.com/lambda/latest/dg/services-xray.html
- Services in full shutdown (Inspector Classic): https://docs.aws.amazon.com/general/latest/gr/full_shutdown_services.html
- CloudTrail Lake availability change: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake-service-availability-change.html
- How CloudTrail works (delivery time): https://docs.aws.amazon.com/awscloudtrail/latest/userguide/how-cloudtrail-works.html
- EC2 automatic instance recovery: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-recover.html; simplified automatic recovery limits: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-configuration-recovery.html
- How Route 53 determines health (intervals, 5,120-byte string match, HTTPS certificates, private endpoint checks): https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover-determining-health-of-endpoints.html; failure threshold range: https://docs.aws.amazon.com/Route53/latest/APIReference/API_HealthCheckConfig.html
- Route 53 private endpoint health checks: https://aws.amazon.com/about-aws/whats-new/2026/11/route-53-private-endpoint-health-checks/
- Incident Manager availability change: https://docs.aws.amazon.com/incident-manager/latest/userguide/incident-manager-availability-change.html
