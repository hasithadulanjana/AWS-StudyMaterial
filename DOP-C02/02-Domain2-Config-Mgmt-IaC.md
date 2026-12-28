# DOP-C02 Domain 2 — Configuration Management and IaC (17%)

Tasks: 2.1 define cloud infrastructure and reusable components, 2.2 automate account creation/onboarding/security in multi-account and multi-Region, 2.3 automate complex tasks in large environments.

---

## Task 2.1 — Infrastructure and reusable components

### CloudFormation — template anatomy

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Transform: AWS::Serverless-2016-10-31        # optional (SAM, LanguageExtensions, macros)
Description: ...
Metadata:
  AWS::CloudFormation::Interface: ...         # parameter grouping in console
Parameters:
  Env: { Type: String, AllowedValues: [dev, prod] }
  AmiId: { Type: 'AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>', Default: /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 }
Mappings: ...                                 # static lookups (Fn::FindInMap)
Conditions:
  IsProd: !Equals [!Ref Env, prod]
Rules: ...                                    # parameter validation
Resources:                                    # ONLY required section
  ...
Outputs:
  VpcId:
    Value: !Ref Vpc
    Export: { Name: !Sub "${AWS::StackName}-VpcId" }
```

Intrinsic functions: `Ref`, `Fn::GetAtt`, `Fn::Sub`, `Fn::Join`, `Fn::Select`, `Fn::Split`, `Fn::If`, `Fn::Equals`, `Fn::And/Or/Not`, `Fn::FindInMap`, `Fn::ImportValue`, `Fn::GetAZs`, `Fn::Base64`, `Fn::Cidr`, `Fn::Transform`; with `AWS::LanguageExtensions`: `Fn::ForEach`, `Fn::Length`, `Fn::ToJsonString`.

Pseudo parameters: `AWS::AccountId`, `AWS::Region`, `AWS::StackName`, `AWS::StackId`, `AWS::Partition`, `AWS::URLSuffix`, `AWS::NoValue`.

### Resource attributes (heavily tested)

| Attribute | Purpose |
|---|---|
| `DependsOn` | Explicit ordering (e.g., EC2 instance after IGW attachment for public IP) |
| `DeletionPolicy` | `Delete` (default for most), `Retain`, `Snapshot` (EBS, RDS, ElastiCache, Redshift, Neptune, DocumentDB), `RetainExceptOnCreate` |
| `UpdateReplacePolicy` | Same options, applies when an update **replaces** the resource |
| `CreationPolicy` | Wait for success signals: `ResourceSignal: {Count: 3, Timeout: PT15M}` (EC2, ASG), `AutoScalingCreationPolicy: {MinSuccessfulInstancesPercent}`; for AppStream fleets too |
| `UpdatePolicy` | ASG: `AutoScalingRollingUpdate` (MaxBatchSize, MinInstancesInService, PauseTime, WaitOnResourceSignals, SuspendProcesses), `AutoScalingReplacingUpdate` (`WillReplace: true` → new ASG, roll back easily), `AutoScalingScheduledAction` (`IgnoreUnmodifiedGroupSizeProperties`), `AutoScalingInstanceRefresh` (newer — triggers an ASG instance refresh when specific properties change); Lambda alias `CodeDeployLambdaAliasUpdate`; ElastiCache/OpenSearch `EnableVersionUpgrade` |
| `Condition` | Create resource only if condition true |
| `Metadata` | `AWS::CloudFormation::Init` for cfn-init |

### CloudFormation helper scripts (EC2)

| Script | Role |
|---|---|
| **cfn-init** | Reads `AWS::CloudFormation::Init` metadata: `packages`, `groups`, `users`, `sources`, `files`, `commands`, `services` (in that order within a config); **configSets** for ordering multiple configs |
| **cfn-signal** | Sends success/failure to a `CreationPolicy` or `WaitCondition` (`cfn-signal -e $? --stack ... --resource ... --region ...`) |
| **cfn-hup** | Daemon that polls metadata changes (default every 15 min, `interval` configurable) and runs hooks → apply config changes without replacing instance |
| **cfn-get-metadata** | Retrieve metadata |

Typical user data:
```bash
#!/bin/bash -xe
yum update -y aws-cfn-bootstrap
/opt/aws/bin/cfn-init -v --stack ${AWS::StackName} --resource WebServer --configsets default --region ${AWS::Region}
/opt/aws/bin/cfn-signal -e $? --stack ${AWS::StackName} --resource WebServer --region ${AWS::Region}
```

Troubleshooting: stack fails with "Received 0 SUCCESS signals out of 1" / timeout → instance couldn't reach CloudFormation endpoint (no internet/NAT/VPC endpoint), cfn-init error (check `/var/log/cfn-init.log`, `/var/log/cfn-init-cmd.log`, `/var/log/cloud-init-output.log`), wrong resource logical ID in cfn-signal, or timeout too short. Use **`--disable-rollback` / "Preserve successfully provisioned resources"** to log in and debug.

**WaitCondition** + **WaitConditionHandle**: legacy way to wait for external signals (e.g., on-prem process); prefer CreationPolicy for EC2/ASG.

### Custom resources

- `Type: Custom::MyThing` / `AWS::CloudFormation::CustomResource` with `ServiceToken` = **Lambda** ARN or **SNS** topic.
- Lambda receives `RequestType` (`Create`/`Update`/`Delete`), `ResponseURL` (pre-signed S3 URL), `ResourceProperties`, `OldResourceProperties`; must **PUT a response** (`SUCCESS`/`FAILED`, `PhysicalResourceId`, `Data`) — use `cfnresponse` module or CDK custom resource provider framework.
- If the function never responds → stack waits up to the custom resource timeout (default 1 h; configurable with `ServiceTimeout`) → common cause of stuck stacks. Always handle exceptions and Delete events (otherwise stack deletion hangs).
- Changing `PhysicalResourceId` on Update → CloudFormation sends a Delete for the old one (replacement).
- Uses: look up AMI, empty S3 bucket before delete, call third-party APIs, create resources not supported natively.
- **Resource types in the registry** (private types built with CloudFormation CLI, or third-party public extensions) are the more robust alternative to Lambda custom resources; **Hooks** and **modules** also live in the registry.

### Stack operations

- **Change sets**: preview adds/modifies/removes and **replacement** (True/Conditional/False); execute or delete. Use in pipelines for manual approval before execute.
- **Rollback**: on failure stack rolls back; `UPDATE_ROLLBACK_FAILED` → fix cause (e.g., resource changed outside CFN, missing permissions) and **`ContinueUpdateRollback`** (optionally `--resources-to-skip`). `CREATE_FAILED` with rollback disabled → fix and retry or delete. **Rollback triggers**: CloudWatch alarms monitored during and up to 180 minutes after an update.
- **Stack policy**: JSON that denies `Update:Replace`/`Update:Delete`/`Update:*` on specific resources (e.g., production DB); override temporarily during an update.
- **Termination protection**; **service role** (CloudFormation assumes it for operations — lets users deploy without having direct resource permissions; users need `iam:PassRole`).
- **Drift detection**: compares actual config to template for supported resources/properties (only properties defined in the template); status `DRIFTED`/`IN_SYNC`; fix by updating template or reverting resource; resource **import** to bring existing resources into a stack (needs `DeletionPolicy`); **IaC generator** scans account and generates templates.
- **Nested stacks** (`AWS::CloudFormation::Stack`, reuse components, update through root) vs **cross-stack references** (exports/imports, independent lifecycles, can't change export used by another stack).
- **Modules** (`MyOrg::Network::Vpc::MODULE`): reusable template fragments registered in the registry, with parameters — used for standardizing patterns.
- **Macros**: transform templates via Lambda (`AWS::Include`, `AWS::Serverless`, `AWS::LanguageExtensions`, custom).
- Parameters from SSM (`AWS::SSM::Parameter::Value<String>`) — always resolves current value at stack update; dynamic references for secrets.
- Limits to remember: 500 resources per stack (split with nested stacks), template body 51,200 bytes inline / 1 MB from S3, 200 parameters, 200 outputs.

### StackSets

- Deploy one template to many **accounts × Regions** (stack instances).
- **Permission models**: self-managed (admin role + execution role you create) vs **service-managed** (Organizations, deploy to **OUs**, **automatic deployment** to new accounts, **delegated administrator** account).
- **Operation preferences**: `MaxConcurrentCount/Percentage`, `FailureToleranceCount/Percentage`, `RegionConcurrencyType` (SEQUENTIAL/PARALLEL), `RegionOrder`, concurrency mode (STRICT_FAILURE_TOLERANCE vs SOFT_FAILURE_TOLERANCE).
- **Parameter overrides** per account/Region; **managed execution** (queue non-conflicting operations); drift detection across instances; `--retain-stacks` when removing instances.
- Gotchas: global resources (IAM roles with fixed names) deployed to multiple Regions in the same account collide → deploy IAM in one Region only or include Region in names; failure tolerance 0 cancels remaining instances after one failure.

### AWS CDK

- Constructs L1/L2/L3, `App` → `Stack`s → constructs; `cdk synth` → CloudFormation in `cdk.out`; `cdk diff`; `cdk deploy` (uses bootstrap roles); `cdk bootstrap aws://ACCOUNT/REGION --trust TOOLING_ACCOUNT --cloudformation-execution-policies ...` for cross-account deployments.
- **CDK Pipelines** (`pipelines.CodePipeline`): self-mutating pipeline, stages/waves for multi-account/Region, pre/post steps (ShellStep, ManualApprovalStep).
- **Aspects** for policy enforcement (tags, encryption checks), **cdk-nag** for compliance rule packs.
- Testing: `aws-cdk-lib/assertions` (fine-grained assertions, snapshot tests).
- Context values and `cdk.context.json` (cache lookups like AZs/AMIs for deterministic synth).

### AWS SAM

- `AWS::Serverless::Function`, `Api`, `HttpApi`, `SimpleTable`, `StateMachine`, `LayerVersion`, `Application` (nested from **Serverless Application Repository**), `Connector` (permissions between resources).
- `Globals` section, policy templates (`DynamoDBCrudPolicy`), `AutoPublishAlias`, `DeploymentPreference` (CodeDeploy traffic shifting, alarms, hooks), `sam build`, `sam local invoke/start-api`, `sam sync` (fast dev deploys), `sam pipeline init` (generate CI/CD).

### Reusable governed IaC: AWS Service Catalog

- **Portfolios** of **products** (CloudFormation or Terraform templates, versions), shared to accounts/OUs; **constraints**: **launch constraint** (IAM role used to provision — end users don't need resource permissions), template constraint (restrict parameter values), notification, tag update, stack set constraint; **TagOptions**; self-service provisioning for developers; Control Tower Account Factory is a Service Catalog product.
- Use when: "let developers self-provision approved, compliant resources without giving them broad IAM permissions".

### Configuration management services — which one?

| Need | Service |
|---|---|
| Desired-state config on EC2/on-prem (install agents, enforce settings), periodically | **Systems Manager State Manager** associations (SSM documents, Ansible playbooks, Chef recipes, PowerShell DSC) |
| One-off commands at scale | **Run Command** (rate control, targets by tags, output to S3/CloudWatch) |
| Multi-step operational workflows | **Automation** runbooks |
| Patching | **Patch Manager** |
| Package distribution | **Distributor** |
| Application config / feature flags with safe rollout | **AWS AppConfig** (hosted config, feature flags, validators — JSON schema or Lambda, deployment strategies, alarm rollback, AppConfig agent/Lambda extension) |
| Resource configuration recording/compliance | **AWS Config** |
| Chef/Puppet managed servers | OpsWorks (retired) → self-managed Chef/Puppet or SSM State Manager running Chef/Ansible |
| Parameters/secrets | Parameter Store / Secrets Manager |

---

## Task 2.2 — Multi-account and multi-Region account automation

### Account structure best practices

- Organizations with OUs: Security (Log Archive, Audit/Security Tooling), Infrastructure (Network, Shared Services), Workloads (Prod, Non-Prod), Sandbox, Deployments, Suspended, Policy Staging.
- One workload/environment per account (blast radius, quotas, billing clarity).
- Management account: billing and org management only.

### Creating and enrolling accounts

- **Control Tower Account Factory** (console/Service Catalog API) → baseline (CloudTrail, Config, IAM Identity Center access, guardrails/controls) applied automatically.
- **Account Factory for Terraform (AFT)**: Git-driven account requests + global/account customizations pipelines.
- **Customizations for Control Tower (CfCT)**: manifest + CloudFormation/SCPs deployed via StackSets on lifecycle events (`CreateManagedAccount`).
- **Organizations API** `CreateAccount` → `OrganizationAccountAccessRole` created in new account for admin access from management account; automate further setup with EventBridge on `CreateAccountResult` + StackSets service-managed auto-deployment.
- Enroll existing accounts into Control Tower (needs `AWSControlTowerExecution` role).
- **Quota request templates** in Service Quotas to auto-request quotas for new accounts.

### IAM for multi-account

- **SCPs**: guardrails (deny leaving org, deny disabling CloudTrail/Config/GuardDuty, deny unapproved Regions, deny root, require tags, protect security roles from modification: `ArnNotLike aws:PrincipalArn arn:aws:iam::*:role/SecurityAdmin`).
- SCP facts: never grant; don't apply to management account or service-linked roles; affect root user of member accounts; max 5 SCPs per node; inheritance.
- **Cross-account roles**: hub roles in security/tooling accounts assume spoke roles (deployed via StackSets) for automation.
- **IAM Identity Center** for humans; permission sets per job role.
- **RCPs** for resource-side perimeter.

### Governance and security controls at scale

| Control | Org-wide mechanism |
|---|---|
| AWS Config | Control Tower, or StackSets / Config **organization rules** and **organization conformance packs**; aggregator in audit account |
| Security Hub (CSPM) | **Delegated admin** + **central configuration policies** (enable standards/controls per OU), auto-enable new accounts, cross-Region aggregation |
| GuardDuty | Delegated admin, auto-enable for org (incl. protection plans: S3, EKS, Runtime Monitoring, Malware Protection, RDS, Lambda) |
| Amazon Detective | Delegated admin, behavior graph across accounts; investigate GuardDuty findings (entity profiles, timelines) |
| Inspector | Delegated admin, auto-activation for EC2/ECR/Lambda |
| Macie | Delegated admin, automated sensitive data discovery |
| Firewall Manager | Delegated admin; policies for WAF, Shield Advanced, security groups, Network Firewall, Route 53 DNS Firewall across accounts; auto remediation |
| Service Catalog | Portfolios shared to OUs |
| SCPs/RCPs/tag policies/backup policies | Organizations policies |

---

## Task 2.3 — Automating complex tasks at scale

### AWS Systems Manager — the big one

**Managed nodes** require: SSM Agent (preinstalled on Amazon Linux, Ubuntu, Windows AMIs from AWS), an **instance profile** with `AmazonSSMManagedInstanceCore` (or **Default Host Management Configuration** to grant it org-wide without instance profiles), network path to `ssm`, `ssmmessages`, `ec2messages` endpoints (NAT or **VPC interface endpoints**). On-prem: **hybrid activation** (activation code + ID) → `mi-` IDs.

| Capability | Key facts |
|---|---|
| **Inventory** | Collect software, files, network config, Windows updates, custom inventory; **resource data sync** to S3 → Athena/QuickSight across accounts/Regions |
| **State Manager** | **Associations** apply a document on a schedule/at boot to targets (tags) — e.g., ensure CloudWatch agent installed and configured, domain join, antivirus running; compliance reported |
| **Patch Manager** | **Patch baselines** (predefined `AWS-*DefaultPatchBaseline` or custom: auto-approve after N days, classification/severity filters, approved/rejected lists, include non-security), **patch groups** (tag `Patch Group`) or **patch policies** (Quick Setup, org-wide, multiple Regions), `AWS-RunPatchBaseline` with `Scan` or `Install` (reboot options), **maintenance windows** with targets, tasks, concurrency and error thresholds; compliance data → Config/Security Hub |
| **Maintenance Windows** | Schedule (cron/rate), duration, cutoff; tasks: Run Command, Automation, Lambda, Step Functions |
| **Run Command** | Execute documents (`AWS-RunShellScript`, `AWS-RunPowerShellScript`) with **rate control** (concurrency, error threshold), output to S3/CloudWatch, SNS notifications |
| **Automation** | Runbooks (YAML/JSON) with steps (`aws:executeAwsApi`, `aws:executeScript`, `aws:runCommand`, `aws:approve`, `aws:branch`, `aws:createImage`, `aws:waitForAwsResourceProperty`, `aws:invokeLambdaFunction`); multi-account/Region execution; triggers from EventBridge, Config remediation, alarms; e.g., `AWS-UpdateLinuxAmi`, `AWS-StopEC2Instance`, `AWSConfigRemediation-*` |
| **Session Manager** | Shell/RDP/port forwarding without SSH keys, bastions or inbound ports; IAM-controlled; logging to S3/CloudWatch Logs; KMS encryption of session data; replaces bastion hosts |
| **Parameter Store** | String/StringList/SecureString, hierarchies `/app/prod/db`, versions & labels, standard vs advanced tiers (policies: expiration, no-change notification), public parameters (latest AMI IDs), EventBridge change events |
| **Distributor** | Package and install software (e.g., CloudWatch agent, CodeDeploy agent, third-party) |
| **OpsCenter** | OpsItems from CloudWatch alarms, Config, EventBridge, Security Hub; run runbooks from OpsItem |
| **Explorer** | Aggregated operational dashboard across accounts/Regions |
| **Change Manager / Change Calendar** | Change requests with approvals; calendar blocks automation in freeze periods |
| **Fleet Manager** | GUI for managing nodes |
| **Quick Setup** | Org-wide configs (host management, patch policies, DHMC, Config recording, etc.) |

### Lambda automations for complex scenarios

- Lambda + SDK (boto3) for custom logic: e.g., tag enforcement, cleanup of unused resources, cross-account actions via `sts.assume_role`.
- **Step Functions** to orchestrate multi-step automations with retries, waits, parallel fan-out across accounts (Map state), human approvals; direct SDK integrations reduce Lambda code.
- **EventBridge Scheduler** for scheduled automation; EventBridge rules for event-driven automation.
- Design: idempotent functions, timeouts, DLQs/destinations, least-privilege roles, pagination and throttling handling (SDK retry modes).

### Desired-state application configuration

- State Manager association running `AWS-ApplyAnsiblePlaybooks` (from S3/GitHub) or `AWS-ApplyChefRecipes`, `AWS-ApplyDSCMofs`; schedule enforces drift correction.
- OpsWorks lifecycle events (Setup, Configure, Deploy, Undeploy, Shutdown) — legacy knowledge only.

### Maintaining software compliance

- Patch compliance + **State Manager association compliance** + **Inventory** → **Config** rules `ec2-managedinstance-patch-compliance-status-check`, `ec2-managedinstance-applications-required/blacklisted` (prohibited applications), `ec2-instance-managed-by-systems-manager` → Security Hub; Automation remediation.
- License tracking: **AWS License Manager** (license configurations, rules, limits, track BYOL usage across accounts, integrates with SSM inventory).

---

## Domain 2 quick decision table

| Scenario | Answer |
|---|---|
| EC2 must finish bootstrapping before stack is CREATE_COMPLETE | `CreationPolicy` + `cfn-signal` |
| Push config changes to running instances via stack update without replacement | `cfn-hup` + updated `AWS::CloudFormation::Init` metadata |
| Rolling update of ASG instances on launch template change | `UpdatePolicy: AutoScalingRollingUpdate` (or `AutoScalingReplacingUpdate` for safest rollback) |
| Keep RDS data when stack deleted | `DeletionPolicy: Snapshot` (or Retain) |
| Prevent accidental replacement of prod DB in updates | Stack policy + `UpdateReplacePolicy: Snapshot` |
| Stack stuck UPDATE_ROLLBACK_FAILED | Fix cause, `ContinueUpdateRollback` (skip resources if needed) |
| Need resource not supported by CFN | Custom resource (Lambda) or registry resource type |
| Same baseline in all accounts incl. future ones | StackSets service-managed with auto-deployment to OUs |
| Developers self-provision approved RDS without IAM rights | Service Catalog product with launch constraint |
| Ensure CloudWatch agent always installed and configured | SSM State Manager association |
| Patch all instances monthly, report compliance | Patch Manager patch policy / maintenance window + baseline |
| Shell access without SSH/bastion, audited | Session Manager with logging |
| Feature flag rollout with automatic rollback on errors | AppConfig with deployment strategy + CloudWatch alarm |
| Investigate GuardDuty finding across accounts | Amazon Detective |
| Manage WAF rules across 100 accounts | Firewall Manager |
| Inventory software on all servers across org | SSM Inventory + resource data sync to S3 + Athena |

## Labs

1. CloudFormation: EC2 with cfn-init/cfn-signal/cfn-hup; break the signal and observe the failure.
2. Lambda custom resource that empties an S3 bucket on delete.
3. StackSet (service-managed) deploying an IAM role and Config rule to an OU with auto-deployment.
4. SSM: patch baseline + maintenance window; State Manager association installing CloudWatch agent from a Parameter Store config.
5. Service Catalog portfolio with a launch constraint shared to another account.
