# DOP-C02 Domain 3 — Resilient Cloud Solutions (15%)

Tasks: 3.1 Implement highly available solutions to meet resilience and business requirements. 3.2 Implement solutions that are scalable to meet business requirements. 3.3 Implement automated recovery processes to meet RTO and RPO requirements.

---

## Task 3.1 — High availability

### Translating requirements

- **SLA** composition: serial dependencies multiply (99.9% × 99.9% ≈ 99.8%); redundancy in parallel raises availability (1 − (1 − a)²).
- Availability targets → design: 99.9% (≈ 8.8 h/yr downtime) usually Multi-AZ; 99.99% (≈ 52 min/yr) needs Multi-AZ with automated failover and careful deployments; beyond → multi-Region.
- **RTO/RPO** per tier drive the DR choice (see 3.3).

### Single points of failure — find and fix

| SPOF | Fix |
|---|---|
| Single EC2 instance | ASG (min 2) across AZs behind ELB; or ASG min=max=1 for self-healing single instance |
| Single NAT Gateway | One zonal NAT GW per AZ with per-AZ route tables, or a regional NAT gateway (Nov 2025) that expands across AZs |
| Single-AZ RDS | Multi-AZ (instance or DB cluster), Aurora replicas in other AZs |
| ElastiCache single node | Replication group with Multi-AZ auto failover |
| EBS-only data | Snapshots (DLM/Backup), or move to EFS (multi-AZ) / S3 |
| Hard-coded IPs | DNS names, Elastic IP remap automation, ELB |
| One VPN tunnel / one DX | Two tunnels (both up), redundant DX locations, VPN backup |
| Cron on one server | EventBridge Scheduler + Lambda/ECS task, or ASG of 1 |
| Single Region DNS dependency | Route 53 (global, 100% SLA data plane) with health checks |

### Multi-AZ by service

| Service | HA mechanism |
|---|---|
| ELB (ALB/NLB) | Nodes in each enabled AZ; enable ≥2 AZs; cross-zone load balancing (ALB on by default, NLB off by default) |
| EC2 Auto Scaling | Spread across AZs, AZ rebalancing |
| RDS Multi-AZ instance | Synchronous standby, automatic failover (~1–2 min), endpoint DNS unchanged |
| RDS Multi-AZ DB cluster | Writer + 2 readable standbys, faster failover |
| Aurora | Storage 6 copies/3 AZs; replicas with failover priority tiers (0–15); cluster/reader endpoints |
| DynamoDB, S3, SQS, SNS, Lambda, EFS (Standard) | Regional, multi-AZ by design |
| ElastiCache (Valkey/Redis OSS) | Multi-AZ with automatic failover, replicas |
| ECS/EKS | Spread tasks/pods across AZs (ECS `spread` placement strategy on `attribute:ecs.availability-zone`; EKS topology spread constraints), multi-AZ node groups |
| OpenSearch | Multi-AZ with standby (3 AZs), dedicated master nodes |
| FSx | Multi-AZ deployment types (Windows, ONTAP, OpenZFS) |

### Cross-Region capabilities (exam guide examples: DynamoDB, RDS, Route 53, S3, CloudFront)

| Service | Cross-Region feature |
|---|---|
| **DynamoDB** | **Global tables** (multi-active; eventual or multi-Region strong consistency); cross-Region backups via AWS Backup |
| **RDS** | **Cross-Region read replicas** (promote on DR), automated backup replication, snapshot copy |
| **Aurora** | **Global Database** (RPO ~1 s, RTO ~1 min, managed switchover/failover, write forwarding) |
| **Route 53** | Failover, latency, geolocation, weighted routing with health checks; ARC routing controls |
| **S3** | **Cross-Region Replication** (versioning required on both, IAM role, optional RTC 15-min SLA, replicate delete markers optional, KMS-encrypted objects need configuration), **Multi-Region Access Points** with failover controls |
| **CloudFront** | Global edge; **origin groups** for origin failover (primary/secondary origins; fails over on the codes you select from 400, 403, 404, 416, 429, 500, 502, 503, 504, for GET/HEAD/OPTIONS requests) |
| ECR | Cross-Region replication |
| KMS | Multi-Region keys |
| Secrets Manager | Secret replication to Regions |
| EBS/AMI | Snapshot/AMI copy (DLM/Backup cross-Region copy) |
| ElastiCache | Global Datastore |
| EventBridge | Global endpoints (failover of event ingestion) |

### Load balancing for cross-AZ HA

- **Target group health checks**: protocol, path, port, `HealthyThresholdCount`, `UnhealthyThresholdCount`, interval, timeout, success codes (default `200`; ranges such as `200-299` allowed). Unhealthy targets get no traffic; if **all** targets are unhealthy ALB **fails open** (routes to all).
- **Deregistration delay** (connection draining, default 300 s) — lower it for faster deployments if requests are short.
- **Slow start** mode for new targets.
- **ALB** also: **Automatic target weights (ATW)** anomaly mitigation to shift traffic away from targets returning more errors; **zonal shift** support (ARC) to move traffic away from an impaired AZ.
- Route 53 health checks evaluating ELB (alias `EvaluateTargetHealth = true`).

### Minimizing downtime across AZs/Regions

- Deploy with blue/green or rolling with `MinInstancesInService`, ECS `minimumHealthyPercent` 100.
- **Database failover testing**: RDS `reboot-db-instance --force-failover`, Aurora `failover-db-cluster`, Aurora Global `switchover-global-cluster` (planned) / `failover-global-cluster` (unplanned, `--allow-data-loss`).
- App must reconnect: use DNS endpoints (not IPs), short DNS TTL in JVM, retries; **RDS Proxy** reduces failover time impact for apps.

---

## Task 3.2 — Scalability

### Scaling metrics — pick the right one

| Workload | Good scaling metric |
|---|---|
| Web tier behind ALB | `ALBRequestCountPerTarget` (target tracking) or CPU |
| Queue workers | **Backlog per instance** (`ApproximateNumberOfMessagesVisible` ÷ in-service instances) via custom metric / metric math target tracking |
| Kinesis consumers | `GetRecords.IteratorAgeMilliseconds` (falling behind) |
| Lambda | Concurrency (`ConcurrentExecutions`), throttles; provisioned concurrency utilization |
| DynamoDB | Consumed vs provisioned RCU/WCU (auto scaling target utilization, e.g., 70%) |
| ECS | Service CPU/memory utilization, ALB requests per target |
| EKS | HPA on CPU/memory or custom/external metrics (KEDA for SQS) |
| Memory-bound EC2 | Custom metric from CloudWatch agent (`mem_used_percent`) |

### EC2 Auto Scaling deep dive

- **Launch templates** (versions, `$Latest`/`$Default`), **mixed instances policy** (multiple types, On-Demand base + Spot %, allocation strategies: `price-capacity-optimized` recommended for Spot, `lowest-price`, `capacity-optimized`, prioritized), **attribute-based instance type selection** (vCPU/memory ranges).
- **Scaling policies**: target tracking (recommended), step, simple (cooldown default 300 s), scheduled, **predictive**.
- **Instance warmup** (default instance warmup) so new instances' metrics don't trigger more scaling prematurely.
- **Health checks**: EC2 (default), **ELB** (turn on!), VPC Lattice, EBS, custom (`SetInstanceHealth`); **health check grace period** (default 300 s in console) avoids killing instances during boot.
- **Lifecycle hooks**: `autoscaling:EC2_INSTANCE_LAUNCHING` → `Pending:Wait`, `autoscaling:EC2_INSTANCE_TERMINATING` → `Terminating:Wait`; default heartbeat timeout **3600 s** (range 30–7200 s; extend with `RecordLifecycleActionHeartbeat` up to 48 h or 100 × the heartbeat timeout, whichever is smaller); default result `ABANDON` (or set `CONTINUE`); notifications to EventBridge/SNS/SQS → Lambda/SSM run tasks (install software, pull config, register in external system / drain, copy logs to S3) → `CompleteLifecycleAction`.
- **Warm pools**: pre-initialized instances (Stopped (cheapest), Running, Hibernated) for apps with long boot; lifecycle hooks run when moving into the pool too; reuse on scale-in option.
- **Instance refresh**: rolling replacement for launch template/AMI changes: `MinHealthyPercentage`, `MaxHealthyPercentage` (launch-before-terminate when >100%), **checkpoints**, **skip matching**, **auto rollback** (and alarm-based rollback), bake time; can be started by automation (e.g., SNS/EventBridge + Lambda) when an Image Builder pipeline publishes a new AMI.
- **Instance maintenance policy**: min/max healthy percentage for replacement events (health check replacement, instance refresh); choose launch before terminating (max above 100%) or terminate and launch.
- **Termination policies**: Default (AZ balance → allocation strategy alignment for mixed instances groups → outdated launch configuration/template → closest to next billing hour → random), `OldestInstance`, `NewestInstance`, `OldestLaunchTemplate`, `AllocationStrategy`, custom Lambda; **scale-in protection** for specific instances.
- **Suspend processes** (`Launch`, `Terminate`, `HealthCheck`, `ReplaceUnhealthy`, `AZRebalance`, `AlarmNotification`, `ScheduledActions`, `AddToLoadBalancer`, `InstanceRefresh`) — e.g., suspend `ReplaceUnhealthy` / `HealthCheck` while debugging an instance; put instance in **Standby** to troubleshoot/update without it being replaced.
- **Capacity Rebalancing** for Spot (replace at elevated interruption risk).

### Loosely coupled, serverless, containers

- Buffer with **SQS** between tiers; **SNS/EventBridge** fan-out; **Kinesis** for streams; **Step Functions** for orchestration.
- **API Gateway**: throttling (account default 10,000 rps / 5,000 burst per Region, 2,500 / 1,250 in some newer Regions; stage/method limits, usage plans), caching (REST), Lambda/HTTP/AWS service integrations, private APIs.
- **Lambda**: concurrency quotas, reserved and provisioned concurrency (scaled by Application Auto Scaling on schedule or utilization), SQS event source **maximum concurrency**, Kinesis **parallelization factor**, **SnapStart** for cold starts, Lambda@Edge.
- **Fargate**: serverless containers for ECS/EKS; ECS service auto scaling; **Fargate Spot**.
- **ECS capacity providers**: ASG capacity provider with **managed scaling** (target capacity %, scales ASG to fit tasks), **managed termination protection** (don't terminate instances with running tasks), managed instance draining; capacity provider strategy (base + weight).
- **EKS autoscaling**: **Cluster Autoscaler** (scales managed node groups/ASGs when pods are pending), **Karpenter** (just-in-time nodes, consolidation, Spot), **HPA**, **VPA**, **EKS Auto Mode** (AWS-managed Karpenter-based nodes).
- **DynamoDB**: on-demand or provisioned + auto scaling; DAX; adaptive capacity.
- **RDS storage auto scaling** (max storage threshold; scales when free space ≤ 10%, low storage lasts at least 5 min, and the previous storage optimization has finished with fewer than 4 storage modifications in the past 24 h; the old 6-hour wait was removed in July 2026); Aurora storage grows automatically; **Aurora Auto Scaling** for replicas; **Aurora Serverless v2**.
- **Caching**: CloudFront, API Gateway cache, ElastiCache, DAX.

### Global scalability

- Multi-Region active-active: Route 53 latency routing / Global Accelerator, DynamoDB global tables, Aurora Global Database with write forwarding, S3 CRR / Multi-Region Access Points, CloudFront.
- Deploy identical stacks per Region with StackSets/CDK Pipelines; regional ECR replication; parameterize Region-specific config (SSM parameters per Region).

---

## Task 3.3 — Automated recovery for RTO/RPO

### DR strategies

| Strategy | RPO / RTO | Automation pieces |
|---|---|---|
| Backup & restore | Hours / hours | AWS Backup cross-Region copy, IaC rebuild, SSM Automation to restore |
| Pilot light | Minutes / tens of minutes | Data replicated (Aurora Global, DynamoDB global, S3 CRR), IaC/ASG at 0 → scale on failover via automation |
| Warm standby | Seconds–minutes / minutes | Scaled-down running stack, Route 53 failover, auto scaling up |
| Multi-site active/active | ~0 / ~0 | Global routing, multi-active data |

These bands follow Well-Architected REL13-BP02 (now marked historical). The DR whitepaper's summary figure gives one band for RPO and RTO together: hours, tens of minutes, minutes, real time.

### AWS Backup

- Backup plans (frequency, window, lifecycle to cold storage, retention, **copy to another Region/account**), resource assignment by tags, **backup vaults** (KMS, access policies, **Vault Lock** governance/compliance), **Organizations backup policies**, **cross-account backup** (delegated admin), **Backup Audit Manager** (compliance reports), **restore testing** (automated scheduled restore jobs + validation).
- Continuous backups / **PITR** (up to 35 days) for RDS, Aurora, S3 and SAP HANA on EC2, plus log-based PITR for self-managed SQL Server and Oracle (RPO minutes); DynamoDB PITR native (recovery period 1–35 days, default 35).
- **AWS Elastic Disaster Recovery** for server-level replication (RPO seconds, RTO minutes, drills, failback).

### S3 recovery patterns

- Versioning + lifecycle for noncurrent versions; CRR to DR Region/account; Object Lock; **S3 Batch Operations** to restore/copy at scale; S3 Batch Replication for existing objects.

### Systems Manager for recovery

- Automation runbooks: custom restore runbooks (e.g., `aws:executeAwsApi` calling AWS Backup `StartRestoreJob`), `AWS-CreateImage`, promote read replica (`aws:executeAwsApi` `PromoteReadReplica`), update Route 53 records, scale ASGs.
- Trigger via CloudWatch alarm → EventBridge → Automation.

### Testing failover

| Test | How |
|---|---|
| RDS Multi-AZ | Reboot with failover |
| Aurora | `failover-db-cluster`; Aurora Global switchover |
| Route 53 failover | Make primary health check fail (block health check path / invert health check) and watch DNS answers |
| CloudFront origin failover | Return 5xx from primary origin |
| AZ failure | **AWS FIS** AZ power interruption scenario, ARC zonal shift practice runs |
| Instance/task failure | FIS terminate instances / stop ECS tasks / delete pods |
| Region failover | Game day with ARC Region switch / runbooks; **AWS Resilience Hub** assessments and recommended FIS experiments |

### Load balancer recovering from backend failure

- ELB health checks remove failed targets; ASG with **ELB health check type** replaces them; ECS replaces unhealthy tasks; set deregistration delay; Route 53 + ELB health for Regional failover; ALB fail-open behavior when all targets unhealthy; CloudFront origin groups for origin-level failover.

---

## Domain 3 quick decision table

| Scenario | Answer |
|---|---|
| Instances failing app health still in service | Change ASG health check type to ELB |
| Instances terminated during long bootstrap | Increase health check grace period (or use lifecycle hook) |
| Need to run script before instance terminates (copy logs) | Lifecycle hook `Terminating:Wait` → EventBridge → SSM Run Command → CompleteLifecycleAction |
| App boot takes 10 min, scale-outs too slow | Warm pool (Stopped) + predictive scaling |
| Roll new AMI across ASG safely with rollback | Instance refresh with checkpoints and auto rollback |
| Queue backlog-driven scaling | Target tracking on backlog-per-instance custom metric |
| RDS disk fills unexpectedly | RDS storage auto scaling |
| ECS tasks pending, no capacity | ASG capacity provider with managed scaling |
| EKS pods pending | Cluster Autoscaler or Karpenter |
| Global relational DB, RPO 1 s, RTO 1 min | Aurora Global Database |
| Multi-Region active-active NoSQL | DynamoDB global tables |
| Static site origin failover | CloudFront origin group |
| Automated cross-Region backups org-wide with immutability | AWS Backup org backup policy + copy rules + Vault Lock |
| Validate backups restore correctly | AWS Backup restore testing |
| Measure resilience against RTO/RPO targets | AWS Resilience Hub |

## Labs

1. ASG with lifecycle hooks (launch + terminate) driven by EventBridge and SSM.
2. Instance refresh with checkpoints after changing the launch template AMI.
3. Aurora cluster failover test; measure app reconnect time with and without RDS Proxy.
4. Route 53 failover records between two Regions with health checks.
5. FIS experiment: stop 50% of ECS tasks with an alarm stop condition.

## Sources

Checked against public documentation on 29 December 2026.

- Exam guide, Domain 3: https://docs.aws.amazon.com/aws-certification/latest/devops-engineer-professional-02/devops-engineer-professional-02-domain3.html
- Exam guide, domain weightings: https://docs.aws.amazon.com/aws-certification/latest/devops-engineer-professional-02/devops-engineer-professional-02.html
- RDS Multi-AZ DB instance failover: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.Failover.html
- Aurora Global Database switchover and failover: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database-disaster-recovery.html
- failover-global-cluster CLI: https://docs.aws.amazon.com/cli/latest/reference/rds/failover-global-cluster.html
- DynamoDB point-in-time recovery: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Point-in-time-recovery.html
- S3 replication requirements: https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-requirements.html
- Instance refresh on new Image Builder AMI (aws-samples): https://github.com/aws-samples/ec2-auto-scaling-instance-refresh-sample
- CloudFront origin failover: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/high_availability_origin_failover.html
- Regional NAT gateways: https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateways-regional.html
- ALB target group health checks: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html
- PutLifecycleHook API: https://docs.aws.amazon.com/autoscaling/ec2/APIReference/API_PutLifecycleHook.html
- LifecycleHook (GlobalTimeout): https://docs.aws.amazon.com/autoscaling/ec2/APIReference/API_LifecycleHook.html
- Health check grace period: https://docs.aws.amazon.com/autoscaling/ec2/userguide/health-check-grace-period.html
- Warm pools: https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-warm-pools.html
- Instance maintenance policies: https://docs.aws.amazon.com/autoscaling/ec2/userguide/instance-maintenance-policy-overview-and-considerations.html
- Termination policies: https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-termination-policies.html
- Suspend and resume processes: https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-suspend-resume-processes.html
- API Gateway quotas: https://docs.aws.amazon.com/apigateway/latest/developerguide/limits.html
- RDS storage autoscaling: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIOPS.Autoscaling.html
- RDS four storage modifications in 24 hours: https://aws.amazon.com/about-aws/whats-new/2026/07/amazon-rds-upto-four-storage-modifications-24-hours/
- AWS Backup continuous backups and PITR: https://docs.aws.amazon.com/aws-backup/latest/devguide/point-in-time-recovery.html
- Elastic Disaster Recovery concepts: https://docs.aws.amazon.com/drs/latest/userguide/CloudEndure-Concepts.html
- DR strategies (Well-Architected REL13-BP02): https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_disaster_recovery.html
- FIS scenario library: https://docs.aws.amazon.com/fis/latest/userguide/scenario-library-scenarios.html
