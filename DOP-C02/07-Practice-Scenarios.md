# DOP-C02 Practice Scenarios

Original practice questions in DOP style. These are not real exam questions.

---

### Q1 (Domain 1) — Cross-account deployment
A CodePipeline in a tooling account deploys CloudFormation stacks to a production account. The deploy action fails with `AccessDenied` when the production role reads the input artifact. The artifact bucket uses the default `aws/s3` key. What should be done? (Choose two.)

A. Create a customer managed KMS key for the artifact store and grant the production role `kms:Decrypt` in the key policy
B. Make the artifact bucket public
C. Add a bucket policy allowing the production account role `s3:GetObject`
D. Copy artifacts with Lambda into the production account
E. Use the AWS managed key with a grant to the production account

<details><summary>Answer</summary>**A and C.** AWS managed keys can't be used cross-account.</details>

---

### Q2 (Domain 1) — CodeDeploy failure
Every new CodeDeploy deployment to an EC2 fleet fails at `ApplicationStop`, even after fixing the stop script in the new revision. Why and how to fix with LEAST effort?

<details><summary>Answer</summary>`ApplicationStop` runs the script from the **previously deployed** revision. Redeploy with `--ignore-application-stop-failures` (or the console option) once; future deployments use the fixed script.</details>

---

### Q3 (Domain 1) — Lambda safe release
A team uses SAM. They want 10% of traffic to new Lambda versions for 10 minutes, automatic rollback if the error alarm fires, and a smoke test before any traffic shifts. How?

<details><summary>Answer</summary>`AutoPublishAlias` + `DeploymentPreference: Type: Canary10Percent10Minutes`, `Alarms: [ErrorAlarm]`, `Hooks: PreTraffic: SmokeTestFunction` (which calls `PutLifecycleEventHookExecutionStatus`).</details>

---

### Q4 (Domain 1) — Beanstalk
A production Elastic Beanstalk app must keep full capacity during deployments, and failed deployments must roll back quickly without affecting existing instances. Which deployment policy?

<details><summary>Answer</summary>**Immutable** (or traffic splitting if canary evaluation is wanted). Rolling with additional batch keeps capacity but rollback means redeploying.</details>

---

### Q5 (Domain 2) — Bootstrap signal
A stack creates an ASG with `CreationPolicy` (Count 2, Timeout PT10M). The stack fails after 10 minutes with "received 0 SUCCESS signals". Instances are in private subnets with no NAT gateway. Most likely cause and fix?

<details><summary>Answer</summary>`cfn-signal` (and `cfn-init` package downloads) can't reach the CloudFormation endpoint. Add a NAT gateway or a `cloudformation` interface VPC endpoint (and any endpoints for package repos/S3).</details>

---

### Q6 (Domain 2) — StackSets
Security wants an IAM role and a set of Config rules in every current and future account under the Workloads OU, in two Regions, with no manual steps. What?

<details><summary>Answer</summary>CloudFormation **StackSets with service-managed permissions** targeting the OU with **automatic deployment** enabled. Deploy the IAM role in one Region only (separate StackSet) to avoid name collisions.</details>

---

### Q7 (Domain 2) — Desired state
Ops needs the CloudWatch agent installed and configured on all current and future EC2 instances tagged `Env=prod`, including instances whose agent gets uninstalled. LEAST effort?

<details><summary>Answer</summary>SSM **State Manager** associations: `AWS-ConfigureAWSPackage` (install AmazonCloudWatchAgent) and `AmazonCloudWatch-ManageAgent` with config from Parameter Store, targeting the tag, on a schedule.</details>

---

### Q8 (Domain 3) — Lifecycle hook
Before instances are terminated by scale-in, application logs must be copied to S3. How?

<details><summary>Answer</summary>ASG lifecycle hook on `EC2_INSTANCE_TERMINATING` → EventBridge rule → SSM Run Command (or Automation) copies logs → `CompleteLifecycleAction` with `CONTINUE`.</details>

---

### Q9 (Domain 3) — Slow scale-out
An app takes 12 minutes to initialize. Traffic peaks each weekday morning. Scale-outs are too slow. Which combination is MOST cost-effective? (Choose two.)

A. Predictive scaling
B. Warm pool with instances in Stopped state
C. Keep max capacity running 24/7
D. Simple scaling with 0 cooldown
E. Larger instance types

<details><summary>Answer</summary>**A and B.**</details>

---

### Q10 (Domain 3) — Multi-Region DB
A global app needs a relational database with cross-Region DR, RPO of about 1 second and RTO of about 1 minute, with managed failover. What?

<details><summary>Answer</summary>**Aurora Global Database** (managed switchover/failover).</details>

---

### Q11 (Domain 4) — Central logging
50 accounts must stream application logs from CloudWatch Logs into a central S3 bucket and an OpenSearch domain in near real time. How?

<details><summary>Answer</summary>In the central account create a CloudWatch Logs **destination** (backed by Kinesis Data Streams or Firehose) with a destination policy allowing the org; in each account add **subscription filters** (or an account-level subscription policy, deployed via StackSets) pointing to the destination; Firehose delivers to OpenSearch and backs up all records to S3 (or use one Firehose stream per destination).</details>

---

### Q12 (Domain 4) — Memory alarms
The team wants alarms when EC2 memory usage exceeds 85%. What's required?

<details><summary>Answer</summary>Install the **CloudWatch agent** (memory isn't a default EC2 metric), publish `mem_used_percent`, then create an alarm. Distribute the agent with SSM.</details>

---

### Q13 (Domain 4) — Noisy alarms
During deployments, latency and 5xx alarms page on-call engineers even though the deployment's own rollback handles it. Reduce noise without losing real alerts.

<details><summary>Answer</summary>**Composite alarm** combining the signals, with **actions suppression** tied to a "deployment in progress" alarm; page only on the composite.</details>

---

### Q14 (Domain 5) — Health events
The company wants every account's team notified in Slack about AWS scheduled maintenance affecting their resources, managed centrally.

<details><summary>Answer</summary>Enable **AWS Health organizational view** (delegated admin) and use EventBridge rules for `aws.health` events → SNS / Amazon Q Developer in chat applications (Chatbot) → Slack. Or per-account EventBridge rules forwarding to a central bus.</details>

---

### Q15 (Domain 5) — ECS troubleshooting
Fargate tasks in private subnets with no NAT gateway fail with `CannotPullContainerError`. What fixes it? (Choose two.)

A. Interface VPC endpoints for `ecr.api` and `ecr.dkr`, and an S3 gateway endpoint
B. Increase task memory
C. Ensure the task **execution role** has ECR pull permissions
D. Add the task role ECR permissions only
E. Enable ECS Exec

<details><summary>Answer</summary>**A and C.** Also add a `logs` endpoint if using awslogs.</details>

---

### Q16 (Domain 5) — CFN recovery
A stack is `UPDATE_ROLLBACK_FAILED` because someone deleted a security group the stack manages. How to recover?

<details><summary>Answer</summary>`ContinueUpdateRollback`, skipping the deleted resource (`--resources-to-skip`; `--force-rollback` skips every resource whose rollback failed) or recreating it; then re-align the template.</details>

---

### Q17 (Domain 6) — Delegation
Developers need to create IAM roles for their Lambda functions but must not grant more than S3 and DynamoDB access on their project resources.

<details><summary>Answer</summary>**Permissions boundary**: allow `iam:CreateRole`/`AttachRolePolicy` only when `iam:PermissionsBoundary` equals the boundary policy ARN; deny changing/removing the boundary; restrict `iam:PassRole`.</details>

---

### Q18 (Domain 6) — Exposed keys
Respond automatically when AWS detects an IAM access key exposed in a public GitHub repo.

<details><summary>Answer</summary>EventBridge rule on AWS Health `AWS_RISK_CREDENTIALS_EXPOSED` → Step Functions/Lambda: deactivate/delete the key, attach a deny policy or revoke sessions, query CloudTrail for the key's recent activity, notify security.</details>

---

### Q19 (Domain 6) — Public buckets
Ensure any S3 bucket that becomes public in any account is automatically fixed and the security team is notified.

<details><summary>Answer</summary>Prevent with S3 Block Public Access at org level through an AWS Organizations S3 policy (member accounts can't change it), or at account level with an SCP that denies `s3:PutAccountPublicAccessBlock`. Detect/fix with Config rules `s3-bucket-public-read-prohibited` / `-write-prohibited` (org conformance pack) + auto remediation `AWS-DisableS3BucketPublicReadWrite`; EventBridge on compliance change → SNS.</details>

---

### Q20 (Domain 6) — Org-wide security services
Enable GuardDuty, Security Hub standards and Inspector in all accounts and Regions, including new accounts, with findings in one place.

<details><summary>Answer</summary>Delegated administrator (Security Tooling account) for each service with **auto-enable** for the org; Security Hub CSPM (formerly Security Hub) **declarative policies** in AWS Organizations (the replacement for the legacy **central configuration**, which exam questions may still name) and **cross-Region aggregation**.</details>

## Sources

Checked against public documentation on 29 December 2026.

- CodePipeline cross-account pipelines (customer managed key): https://docs.aws.amazon.com/codepipeline/latest/userguide/pipelines-create-cross-account.html
- CodeDeploy troubleshooting (ApplicationStop): https://docs.aws.amazon.com/codedeploy/latest/userguide/troubleshooting-deployments.html
- SAM gradual deployments: https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/automating-updates-to-serverless-apps.html
- CloudFormation wait conditions and PrivateLink: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-waitcondition.html
- StackSets automatic deployments: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stacksets-orgs-manage-auto-deployment.html
- Install the CloudWatch agent with Systems Manager: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/installing-cloudwatch-agent-ssm.html
- EC2 Auto Scaling warm pools: https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-warm-pools.html
- Aurora Global Database (switchover and failover): https://aws.amazon.com/rds/aurora/global-database/ and https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html
- CloudWatch Logs cross-account subscriptions: https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CrossAccountSubscriptions.html
- Account-level subscription filters: https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/SubscriptionFilters-AccountLevel.html
- Firehose backup settings: https://docs.aws.amazon.com/firehose/latest/dev/create-configure-backup.html
- Composite alarm action suppression: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarm-suppression.html
- AWS Health organizational view on EventBridge: https://docs.aws.amazon.com/health/latest/ug/aggregating-health-events.html
- ECR interface VPC endpoints: https://docs.aws.amazon.com/AmazonECR/latest/userguide/vpc-endpoints.html
- CloudFormation continue update rollback: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-continueupdaterollback.html
- IAM permissions boundaries: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html
- AWS Health Tools, exposed credentials sample: https://github.com/aws/aws-health-tools/blob/master/automated-actions/AWS_RISK_CREDENTIALS_EXPOSED/README.md
- Organizations S3 policies (Block Public Access, override protection): https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_s3.html
- S3 Block Public Access permissions: https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html
- AWS Config managed rules list: https://docs.aws.amazon.com/config/latest/developerguide/managed-rules-by-aws-config.html
- AWS-DisableS3BucketPublicReadWrite runbook: https://docs.aws.amazon.com/systems-manager-automation-runbooks/latest/userguide/automation-aws-disables3bucketpublicreadwrite.html
- Security Hub CSPM declarative policies: https://docs.aws.amazon.com/securityhub/latest/userguide/accounts-orgs-policies.html
- Security Hub CSPM central configuration (legacy): https://docs.aws.amazon.com/securityhub/latest/userguide/central-configuration-intro.html
