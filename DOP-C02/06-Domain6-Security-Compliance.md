# DOP-C02 Domain 6 — Security and Compliance (17%)

Tasks: 6.1 Implement techniques for identity and access management at scale. 6.2 Apply automation for security controls and data protection. 6.3 Implement security monitoring and auditing solutions.

---

## Task 6.1 — IAM at scale

### IAM entities — human vs machine

| Entity | Use | Avoid |
|---|---|---|
| **IAM Identity Center users/groups + permission sets** | Humans across accounts (SSO, MFA, short-lived creds) | — |
| **IAM roles** | Machines (EC2 instance profiles, Lambda execution roles, ECS task roles, EKS Pod Identity/IRSA), cross-account, federation | — |
| **IAM users** | Legacy, break-glass, third-party tools that can't assume roles | Long-term access keys for humans or apps on AWS compute |
| **IAM groups** | Attach policies to sets of IAM users | Groups can't be principals in policies; can't nest |
| **Identity providers (SAML/OIDC)** | Federation directly into IAM roles (e.g., GitHub Actions OIDC, corporate SAML for a single account) | — |
| **Service-linked roles** | Pre-defined roles owned by services (not affected by SCPs) | — |

### Policy types

| Policy | Attached to | Effect |
|---|---|---|
| Identity-based (managed/inline) | User, group, role | Grants |
| Resource-based | S3 bucket, KMS key, SQS, SNS, Lambda, ECR, Secrets Manager, role trust policy | Grants (incl. cross-account), specifies `Principal` |
| **Permissions boundary** | User or role | Maximum permissions (doesn't grant) |
| **Session policy** | Passed at `AssumeRole`/`GetFederationToken` | Further limits session |
| **SCP / RCP** | Org root/OU/account | Maximum for principals/resources in member accounts |
| ACLs | S3 (legacy), VPC | Legacy cross-account |

Evaluation: explicit deny → RCP allow? → SCP allow? → resource-based allow (same account can grant alone) → identity allow ∩ boundary ∩ session policy. Cross-account requires **both** identity policy in caller account and resource/trust policy in target.

### Federation

- **IAM Identity Center** with external IdP (SAML 2.0 + SCIM), AD (Managed Microsoft AD / AD Connector), or built-in directory; permission sets; ABAC with user attributes; CLI with `aws configure sso` / `aws sso login`.
- **IAM SAML federation**: IdP → SAML assertion → `AssumeRoleWithSAML` → role per group.
- **Web identity / OIDC**: `AssumeRoleWithWebIdentity` for GitHub Actions (`token.actions.githubusercontent.com`, condition on `sub: repo:org/repo:ref:refs/heads/main`), EKS IRSA, Cognito identity pools.
- **Cognito**: user pools (app users, JWT), identity pools (AWS creds for app users).

### Permissions boundaries for delegation

Classic: allow developers to create IAM roles for their Lambda functions without privilege escalation.
1. Create boundary policy `DevBoundary` (e.g., allow only S3/DynamoDB/Logs on project resources).
2. Developer policy allows `iam:CreateRole`, `iam:PutRolePolicy`, `iam:AttachRolePolicy` **only with condition** `iam:PermissionsBoundary = arn:...:policy/DevBoundary`.
3. Deny developers from modifying/deleting the boundary policy and from removing boundaries (`iam:DeleteRolePermissionsBoundary`).
4. Allow `iam:PassRole` only for roles with a path/prefix (e.g., `role/dev-*`).

### SCP patterns

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Sid": "DenyLeaveOrg", "Effect": "Deny", "Action": "organizations:LeaveOrganization", "Resource": "*" },
    { "Sid": "ProtectSecurityServices", "Effect": "Deny",
      "Action": ["cloudtrail:StopLogging","cloudtrail:DeleteTrail","config:StopConfigurationRecorder","config:DeleteConfigurationRecorder","guardduty:DeleteDetector","guardduty:DisassociateFromAdministratorAccount","guardduty:DisassociateFromMasterAccount","securityhub:DisableSecurityHub"],
      "Resource": "*",
      "Condition": { "ArnNotLike": { "aws:PrincipalArn": "arn:aws:iam::*:role/OrgSecurityAdmin" } } },
    { "Sid": "DenyOutsideApprovedRegions", "Effect": "Deny",
      "NotAction": ["iam:*","organizations:*","sts:*","route53:*","cloudfront:*","support:*","budgets:*","waf:*","health:*"],
      "Resource": "*",
      "Condition": { "StringNotEquals": { "aws:RequestedRegion": ["eu-west-1","eu-central-1"] } } },
    { "Sid": "RequireIMDSv2", "Effect": "Deny", "Action": "ec2:RunInstances",
      "Resource": "arn:aws:ec2:*:*:instance/*",
      "Condition": { "StringNotEquals": { "ec2:MetadataHttpTokens": "required" } } }
  ]
}
```

### RBAC vs ABAC

- **RBAC**: policies per job function (permission sets / roles: Admin, Developer, ReadOnly). Grows with number of projects.
- **ABAC**: one policy using tags — scales automatically:

```json
{
  "Effect": "Allow",
  "Action": ["ec2:StartInstances","ec2:StopInstances"],
  "Resource": "*",
  "Condition": { "StringEquals": { "aws:ResourceTag/Project": "${aws:PrincipalTag/Project}" } }
}
```
  Plus control tagging: `aws:RequestTag/Project` must equal principal tag on create, deny changing `Project` tag (`aws:TagKeys`). Session tags from IdP (Identity Center attributes, SAML `PrincipalTag` attributes).

### Credential rotation for machine identities

- **Secrets Manager rotation**: rotation schedule (e.g., every 30 days or cron), **managed rotation** for service-managed master/admin passwords (RDS, Aurora, Redshift, DocumentDB), **Lambda rotation functions** (single-user vs **alternating-users** strategy for high availability), steps `createSecret` → `setSecret` → `testSecret` → `finishSecret`, staging labels `AWSCURRENT`/`AWSPENDING`/`AWSPREVIOUS`; rotation Lambda in VPC needs endpoint to Secrets Manager and network to DB.
- Apps fetch secrets at runtime with caching (client-side caching libraries) → pick up rotated values.
- IAM access keys (when unavoidable): Config rule `access-keys-rotated`, automation to rotate and store new key in Secrets Manager; better: replace with roles (IAM Roles Anywhere for on-prem).
- **STS** temporary credentials everywhere: instance profiles, task roles, OIDC.

### Managing human/machine access

- **MFA**: enforce in Identity Center; for IAM users, policy condition `aws:MultiFactorAuthPresent: true` (deny all except MFA self-management when false); `aws:MultiFactorAuthAge`; MFA-protected API with `sts:GetSessionToken`.
- **IMDSv2** required for instance profile credential theft protection (hop limit 1 for non-container, 2 for containers).
- **IAM Access Analyzer**: unused access (roles/keys/permissions not used), policy generation from CloudTrail, external access findings, policy validation & custom checks in pipelines.
- **IAM credential report** and **access advisor / last accessed** data for cleanup.
- `iam:PassRole` restrictions (with `iam:PassedToService` condition).

---

## Task 6.2 — Security controls and data protection automation

### Network security components

| Component | Notes |
|---|---|
| Security groups | Stateful, allow only, reference SGs; automate audits with Firewall Manager SG policies (content audit, usage audit, common SGs) |
| NACLs | Stateless subnet-level, deny rules, ephemeral ports |
| Route tables | Isolation (no IGW route = private), endpoints routes |
| **AWS Network Firewall** | Stateful/stateless rules (Suricata) in Classic policies (Next Generation policies, recommended for new firewalls, use a firewall engine plus an IPS engine), domain filtering, IPS, TLS inspection; central inspection VPC with TGW; managed threat signatures |
| **AWS WAF** | Web ACLs (shown as protection packs in the new console) on CloudFront/ALB/API Gateway/AppSync/Cognito; managed rule groups, rate-based rules, Bot Control, logging to S3/CloudWatch Logs/Firehose |
| **AWS Shield** | Standard (auto) / Advanced (Shield Response Team, SRT; IAM names still say DRT, e.g., `AWSShieldDRTAccessPolicy`; cost protection; health-based detection; L7 protection through the AWS WAF Anti-DDoS managed rule group, which replaces automatic application-layer mitigation by 29 January 2027) |
| **Firewall Manager** | Org-wide policies for WAF, Shield Advanced, SGs, NACLs, Network Firewall, DNS Firewall, third-party firewalls; auto-apply to new accounts/resources |
| VPC endpoints + endpoint policies | Private access to AWS services, data perimeter |

### Certificates and PKI

- **ACM**: public certs (free, auto-renew with DNS validation; email validation needs manual action), private certs from **AWS Private CA**, imported certs (no auto-renew → monitor expiry: `DaysToExpiry` metric, EventBridge `ACM Certificate Approaching Expiration` (sent daily from 45 days before expiry for imported and private certs, 30 days for public certs; configurable), Config rule `acm-certificate-expiration-check`).
- CloudFront certs must be in **us-east-1**; ALB/NLB certs in the LB's Region; multiple certs with SNI.
- **AWS Private CA** for internal mTLS, service mesh, IoT, code signing; short-lived certificates; **cross-account sharing via RAM**.
- **CloudHSM** for customer-controlled keys (SSL offload, custom PKI).

### Data management

- **Classification**: Macie for S3; tags (`DataClassification=Confidential`) drive ABAC and backup/encryption policies.
- **Encryption at rest**: KMS CMKs (key policies, grants, rotation, multi-Region keys), default encryption on S3 (SSE-S3 default; enforce SSE-KMS via bucket policy/default + **Bucket Keys**), **EBS encryption by default** (account-level per Region setting), RDS/Aurora encryption can't be turned on in place (restore a snapshot with a KMS key or use blue/green; RDS also allows an encrypted snapshot copy or read replica, but an Aurora snapshot copy can't add encryption; new Aurora clusters are encrypted by default since 18 February 2026), DynamoDB (always encrypted; choose AWS owned/managed/CMK), EFS (at creation), CloudWatch Logs CMK, SNS/SQS SSE, Secrets Manager/Parameter Store with KMS.
- **CloudHSM** for FIPS 140-3 Level 3 single-tenant needs; KMS **custom key store** backed by CloudHSM.
- **Encryption in transit**: TLS everywhere (ACM on ELB/CloudFront), enforce with bucket policy `aws:SecureTransport`, RDS `rds.force_ssl` / `require_secure_transport`, ElastiCache in-transit encryption, VPN/MACsec for hybrid.
- **Access controls**: S3 Block Public Access (account/org level), Object Ownership bucket owner enforced, bucket policies, Access Points, **S3 Access Grants**, Lake Formation for data lakes.

### Automating security controls in multi-account/Region

- **Security Hub (CSPM)**: delegated admin, **Security Hub CSPM declarative policies** in AWS Organizations (per root/OU/account: enablement, standards, controls; the recommended replacement for the legacy **central configuration**), **cross-Region aggregation**, auto-enable new accounts, **automation rules** (update/suppress findings on ingest), custom actions → EventBridge → remediation; standards AWS FSBP, CIS AWS Foundations Benchmark (v5.0.0 recommended; v3.0.0, v1.4.0, v1.2.0 still supported), PCI DSS, NIST 800-53, AWS Resource Tagging Standard.
- **Organizations**: SCPs, RCPs, declarative policies, tag policies, backup policies.
- **Control Tower**: controls (preventive/detective/proactive) enabled per OU from the control catalog.
- **Systems Manager**: Quick Setup org-wide configurations (patch policies, DHMC, Config), Automation multi-account remediation, Session Manager preferences org-wide.
- **StackSets** to deploy security baselines (roles, Config rules, alarms, GuardDuty settings, EventBridge rules forwarding findings).

### Defense in depth combos

Example: public web app
1. Edge: CloudFront + **ACM** TLS + **WAF** (managed rules + rate limit) + **Shield Advanced**.
2. Network: ALB in public subnets (SG only from CloudFront managed prefix list), app in private subnets (SG from ALB SG), DB in isolated subnets (SG from app SG), NACLs for coarse blocks, **Network Firewall** for egress domain filtering.
3. Identity: Least-privilege task/instance roles, Secrets Manager, IMDSv2.
4. Data: KMS CMKs, TLS to DB, backups encrypted and locked.
5. Detect: **GuardDuty**, **Inspector**, **Config rules**, **Security Hub**, **Macie**, CloudTrail, VPC Flow Logs; investigate with **Detective**.
6. Respond: EventBridge → SSM Automation/Step Functions.

### Sensitive data discovery at scale — Amazon Macie

- Org-wide with delegated admin; **automated sensitive data discovery** (sampling across all buckets, daily, sensitivity scores), **sensitive data discovery jobs** (scheduled/one-time, scope by bucket criteria/tags), managed data identifiers (PII, financial, credentials), custom data identifiers (regex + keywords), allow lists; bucket inventory (public, unencrypted, shared buckets); findings (policy findings + sensitive data findings) → Security Hub/EventBridge → remediation (e.g., move object to quarantine bucket, tag, notify). Results stored in an S3 bucket encrypted with KMS.

### Encrypting data in transit and at rest

| Service | Choose |
|---|---|
| KMS | Default for most encryption (integrated with 100+ services) |
| CloudHSM | Single-tenant, full control, custom crypto, compliance |
| ACM | TLS certificates for AWS-integrated endpoints |
| Private CA | Private certificates |

KMS key policy gotchas: services publishing to encrypted SNS/SQS (EventBridge, CloudWatch alarms, S3 notifications) need `kms:GenerateDataKey*`/`kms:Decrypt` in the CMK policy for the service principal; AWS managed keys can't be modified → use CMK for those integrations and cross-account.

---

## Task 6.3 — Security monitoring and auditing

### Auditing services

| Service | What it records |
|---|---|
| **CloudTrail** | API calls (who/what/when/where); org trail; data events; Lake (closed to new customers since 31 May 2026); Insights; integrity validation |
| **AWS Config** | Resource configuration history & relationships; compliance; snapshots to S3; aggregator |
| **VPC Flow Logs** | IP traffic metadata (accept/reject) at VPC/subnet/ENI; to CloudWatch Logs, S3 (Parquet, partitions), Firehose; custom fields |
| **CloudFormation drift detection** | Infrastructure changed outside IaC |
| S3 server access logs / CloudTrail S3 data events | Object-level access |
| ELB/CloudFront/WAF/Route 53 resolver logs | Edge and DNS activity |

### Vulnerability and threat detection

| Service | Detects |
|---|---|
| **Amazon GuardDuty** | Threats from CloudTrail management events, VPC Flow Logs, DNS logs (foundational, no agents needed), plus protection plans: S3 data events, EKS audit logs, **Runtime Monitoring** (EKS/ECS/EC2 agent), **Malware Protection** (EBS scans on findings, S3 uploads, AWS Backup), RDS login activity, Lambda network activity, AI Protection (Bedrock, SageMaker AI); **Extended Threat Detection** (multi-stage attack sequences); findings by type (e.g., `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS`, `CryptoCurrency:EC2/BitcoinTool.B!DNS`, `Recon:EC2/PortProbeUnprotectedPort`); trusted IP lists/threat lists; suppression rules; new findings go to EventBridge in near real time; updated findings (repeat occurrences) go to EventBridge and the S3 export every 6 h by default (the administrator or standalone account can set 15 min or 1 h); findings kept 90 days |
| **Amazon Inspector** | Software vulnerabilities (CVEs) and network reachability for EC2, ECR, Lambda; code security |
| **IAM Access Analyzer** | External/internal/unused access |
| **AWS Config** | Misconfigurations (e.g., `s3-bucket-public-read-prohibited`, `s3-bucket-server-side-encryption-enabled`, `restricted-ssh`, `iam-root-access-key-check`, `mfa-enabled-for-iam-console-access`, `cloudtrail-enabled`, `encrypted-volumes`, `rds-storage-encrypted`, `vpc-flow-logs-enabled`) |
| **Amazon Detective** | Investigation graph from CloudTrail, Flow Logs, GuardDuty, EKS audit logs — root cause and scope |
| **Security Hub CSPM** (formerly Security Hub) | Aggregation, standards checks; the newer **AWS Security Hub** (GA December 2025) adds correlation and risk prioritization |
| **Macie** | Sensitive data exposure in S3 |

### Common cloud threats → controls

| Threat | Prevent | Detect | Respond |
|---|---|---|---|
| Insecure web traffic (HTTP, weak TLS) | ALB HTTP→HTTPS redirect, CloudFront viewer policy, TLS policies, bucket policy `aws:SecureTransport` | Config rules (`alb-http-to-https-redirection-check`, `s3-bucket-ssl-requests-only`), Security Hub | Auto-remediate listener/bucket policy |
| Exposed access keys | No long-term keys, roles/OIDC, git-secrets in pipelines | AWS Health `AWS_RISK_CREDENTIALS_EXPOSED`, GuardDuty credential exfiltration findings, Access Analyzer unused keys | Deactivate key, review CloudTrail, rotate (Step Functions automation) |
| Public S3 buckets | Block Public Access at org/account, SCP deny `s3:PutAccountPublicAccessBlock` changes, RCP | Config `s3-bucket-public-read/write-prohibited`, Access Analyzer, Macie, Security Hub | SSM `AWS-DisableS3BucketPublicReadWrite` |
| Unencrypted buckets/volumes | Default encryption, EBS encryption by default, SCP requiring encryption, CFN Hooks | Config rules | Remediate/notify (EBS can't encrypt in place: snapshot+copy) |
| Open SSH/RDP | Session Manager instead, Firewall Manager SG policies | Config `restricted-ssh`, GuardDuty port probe | Revoke rule via Lambda/SSM |
| Compromised instance | IMDSv2, least privilege, patching | GuardDuty, Inspector, Detective | Isolate SG, snapshot, forensics, replace |
| Root account usage | MFA, no root keys, centralized root access | CloudTrail + metric filter/EventBridge | Alert security |

### Robust auditing implementation

1. Org CloudTrail (all Regions, management + needed data events) → Log Archive S3 (SSE-KMS, Object Lock, bucket policy deny delete, log file validation) + CloudWatch Logs for alerting; Athena or CloudWatch for queries (CloudTrail Lake only if you already use it).
2. Config recorder all accounts/Regions → aggregator; conformance packs.
3. VPC Flow Logs on all VPCs (Config rule + remediation to enable).
4. GuardDuty, Security Hub, Inspector, Macie, Detective org-wide with delegated admin in Security Tooling account.
5. Central alerting: EventBridge rules in each account forward findings to central bus → SNS/ticketing/SIEM; Security Lake for long-term analytics.

### Alerting on anomalous security events

- **CloudTrail Insights** (unusual API rates/errors), **GuardDuty** (ML anomaly detection), **CloudWatch anomaly detection** on security metrics, metric filters for specific events (failed console logins, unauthorized calls `errorCode = AccessDenied/UnauthorizedOperation`), EventBridge patterns (`ConsoleLogin` with `additionalEventData.MFAUsed = No`), **Security Hub CSPM** custom insights, **Cost Anomaly Detection** (crypto-mining cost spikes).

### Service and application logging

- CloudTrail (org trail; data events for sensitive buckets/functions), CloudWatch Logs (app logs via agent/awslogs/FireLens/Lambda), ELB/CloudFront/WAF/API Gateway access logs, RDS audit logs export, EKS control plane audit logs, S3 access logs, Route 53 query logs, Session Manager session logs.

### Analyzing logs, metrics and findings

- Athena on CloudTrail/Flow Logs/WAF logs in S3; CloudTrail Lake SQL; Logs Insights; Security Hub CSPM insights; Detective investigations; OpenSearch Security Analytics; Security Lake + Athena/SIEM.

Example CloudTrail Lake query (for existing Lake customers):
```sql
SELECT eventTime, userIdentity.arn, eventName, sourceIPAddress, errorCode
FROM <event_data_store_id>
WHERE eventSource = 'iam.amazonaws.com'
  AND eventName IN ('CreateAccessKey','AttachUserPolicy','PutUserPolicy')
  AND eventTime > '2026-01-01 00:00:00'
ORDER BY eventTime DESC
```

---

## Domain 6 quick decision table

| Scenario | Answer |
|---|---|
| Developers create roles without escalation | Permissions boundary + conditional `iam:CreateRole` |
| GitHub Actions deploy without stored keys | IAM OIDC provider + role trust with `sub` condition |
| On-prem servers need AWS credentials | IAM Roles Anywhere (or SSM hybrid activation for SSM tasks) |
| Same policy should scale across 100 projects | ABAC with principal/resource tags |
| Rotate RDS password with highest availability | Secrets Manager alternating-users rotation |
| Enforce MFA for IAM users | Deny-unless-`aws:MultiFactorAuthPresent` policy |
| Stop anyone disabling GuardDuty/CloudTrail | SCP with exception for security role |
| Enable Security Hub standards in all accounts/Regions automatically | Security Hub CSPM delegated admin + Security Hub CSPM declarative policy in Organizations (replaces the legacy central configuration) |
| Manage WAF/SG policies org-wide | Firewall Manager |
| Discover PII in S3 org-wide | Macie automated sensitive data discovery |
| Imported cert expiring | ACM expiry EventBridge event / Config rule → notify |
| Instance credentials used from outside AWS | GuardDuty `InstanceCredentialExfiltration` → revoke sessions (`AWSRevokeOlderSessions` policy), rotate |
| Investigate scope of a finding | Amazon Detective |
| Who changed SG yesterday | CloudTrail (event history / Lake for existing Lake customers), Config timeline |
| Detect unexpected network flows to known bad IPs | GuardDuty (Flow Logs + threat intel) |
| Infrastructure changed outside CFN | Drift detection (Config rule `cloudformation-stack-drift-detection-check`) |
| Log files must be tamper-evident | CloudTrail log file integrity validation + Object Lock |

## Labs

1. Permissions boundary delegation scenario end-to-end.
2. ABAC with Identity Center attributes and tagged EC2 instances.
3. Secrets Manager rotation for an RDS database; observe `AWSPENDING`/`AWSCURRENT`.
4. GuardDuty sample findings → EventBridge → Lambda quarantine.
5. Macie job on a bucket with sample PII.
6. CloudTrail Lake query for IAM changes (existing Lake customers only; otherwise query CloudTrail logs in S3 with Athena).

## Sources

Checked against public documentation on 29 December 2026.

- Exam guide, Domain 6: https://docs.aws.amazon.com/aws-certification/latest/devops-engineer-professional-02/devops-engineer-professional-02-domain6.html
- IAM policy evaluation order: https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-denyallow.html
- Service control policies (effects, service-linked roles, management account): https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html
- IAM roles for OIDC and GitHub Actions: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp_oidc.html
- GuardDuty IAM actions and the still-supported legacy DisassociateFromMasterAccount: https://docs.aws.amazon.com/service-authorization/latest/reference/list_amazonguardduty.html and https://docs.aws.amazon.com/guardduty/latest/ug/guardduty-legacy-parameters.html
- Secrets Manager rotation strategies and managed rotation: https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotation-strategy.html and https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotate-secrets_managed.html
- IMDS options and hop limit: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-options.html
- Network Firewall policy types (Classic and Next Generation): https://docs.aws.amazon.com/network-firewall/latest/developerguide/firewall-policy-versions.html
- Firewall Manager policy types: https://docs.aws.amazon.com/waf/latest/developerguide/working-with-policies.html
- Shield Advanced moves to the Anti-DDoS managed rule group, and SRT access (DRT IAM names): https://aws.amazon.com/blogs/security/aws-shield-advanced-is-embracing-the-aws-waf-anti-ddos-managed-rule-group-what-changes-and-how-to-prepare/ and https://docs.aws.amazon.com/waf/latest/developerguide/authorize-srt.html
- How AWS WAF works (protection packs): https://docs.aws.amazon.com/waf/latest/developerguide/how-aws-waf-works.html
- ACM EventBridge events and managed renewal: https://docs.aws.amazon.com/acm/latest/userguide/supported-events.html and https://docs.aws.amazon.com/acm/latest/userguide/managed-renewal.html
- CloudFront certificate requirements (us-east-1): https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cnames-and-https-requirements.html
- Encrypting existing RDS and Aurora databases: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.Encryption.html and https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Overview.Encryption.html
- S3 Block Public Access permissions and Organizations S3 policies: https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html and https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_s3.html
- Security Hub CSPM standards and CIS versions: https://docs.aws.amazon.com/securityhub/latest/userguide/standards-reference.html and https://docs.aws.amazon.com/securityhub/latest/userguide/cis-aws-foundations-benchmark.html
- Security Hub CSPM declarative policies (replace central configuration) and insights: https://docs.aws.amazon.com/securityhub/latest/userguide/accounts-orgs-policies.html and https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-insights.html
- AWS Security Hub general availability: https://aws.amazon.com/about-aws/whats-new/2025/12/security-hub-near-real-time-risk-analytics/
- SNS encryption with AWS service event sources: https://docs.aws.amazon.com/sns/latest/dg/sns-key-management.html
- GuardDuty features and protection plans: https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html
- GuardDuty EventBridge notification and findings export frequency: https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_findings_eventbridge.html and https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_exportfindings.html
- GuardDuty finding types: https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_finding-types-active.html
- Revoke role sessions (AWSRevokeOlderSessions): https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_revoke-sessions.html
- CloudTrail Lake availability change: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake-service-availability-change.html
- AWS Config managed rules list: https://docs.aws.amazon.com/config/latest/developerguide/managed-rules-by-aws-config.html
