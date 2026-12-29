# SAP-C03 Domain 2 — Security, Compliance, and Governance (25%)

Exam guide tasks: 2.1 identity, 2.2 encryption and keys, 2.3 multi-account governance, 2.4 compliance architectures, 2.5 security and responsible AI.

---

## Task 2.1 — Design identity security architectures

### 2.1.1 Identity federation (workforce)

- **AWS IAM Identity Center** is the default answer for workforce access to many accounts:
  - Identity source: Identity Center directory, **AWS Managed Microsoft AD / AD Connector**, or an **external IdP** (Okta, Entra ID, Ping, Google) via **SAML 2.0**, with **SCIM** automatic user/group provisioning.
  - **Permission sets** → provisioned as IAM roles (`AWSReservedSSO_*`) in each assigned account. Assign groups to accounts.
  - **ABAC**: pass IdP attributes (department, cost center) as session tags → use `aws:PrincipalTag/...` in policies.
  - Delegated administrator account for Identity Center (keep management account clean).
  - Trusted identity propagation: user identity flows to Redshift, Athena, Lake Formation, Q Business, S3 Access Grants for user-level audit and permissions.
- **IAM SAML 2.0 / OIDC identity providers** directly in IAM: use for single-account or legacy setups, or **OIDC for machine federation** (GitHub Actions, GitLab, Kubernetes) → `AssumeRoleWithWebIdentity` with `sub`/`aud` conditions in the role trust policy.
- Avoid IAM users with long-term keys for humans. Root user: MFA, no access keys; **centralized root access management** in Organizations lets you remove root credentials from member accounts and perform privileged root tasks centrally.

### 2.1.2 Application authentication and authorization

- **Amazon Cognito user pools**: user directory and OIDC/OAuth 2.0 IdP for your app (sign-up/sign-in, MFA, social and SAML/OIDC federation, hosted UI / managed login, Lambda triggers, threat protection (formerly advanced security features), groups → claims). Issues **ID and access tokens (JWTs)** plus an encrypted, opaque **refresh token**.
- **Cognito identity pools**: exchange a token (user pool, social, SAML, or guest) for **temporary AWS credentials** for direct AWS access (e.g., upload to S3 prefix per user via `${cognito-identity.amazonaws.com:sub}`).
- OAuth 2.0 flows: **authorization code + PKCE** (web/mobile), **client credentials** (machine-to-machine with resource servers and custom scopes).
- API protection: API Gateway **Cognito authorizer** (REST), **JWT authorizer** (HTTP API), **Lambda authorizer** (custom tokens, returns IAM policy, cached), **IAM auth** (SigV4).
- **Amazon Verified Permissions**: managed fine-grained authorization using **Cedar** policies (RBAC + ABAC) for your applications; integrates with Cognito tokens and API Gateway (generated Lambda authorizer). Use when authorization logic is complex and should be externalized from code.
- **Amazon EKS Pod Identity**: associate an IAM role with a Kubernetes service account via the EKS API (Pod Identity Agent add-on). Simpler than **IRSA** (no OIDC provider per cluster, role reusable across clusters, supports session tags for ABAC). IRSA is still valid; Pod Identity is the newer, preferred approach for most cases.

### 2.1.3 Least privilege, cross-account, temporary credentials

**IAM policy evaluation (single account):** explicit **Deny** wins → otherwise need an **Allow** that survives all applicable guardrails. Order of checks: RCPs → SCPs (org) → resource-based policy → identity-based policy → **permissions boundary** → **session policy**. Effective permissions = intersection of the guardrails with the grants.

**Cross-account access:** caller needs identity permission **and** target must allow it (resource policy or role trust policy). For a role: trust policy in target account + `sts:AssumeRole` permission in source.

| Tool | Purpose |
|---|---|
| **Roles + STS AssumeRole** | Temporary credentials (15 min–12 h depending on role max session duration; role chaining capped at 1 h) |
| **External ID** (`sts:ExternalId` condition) | Prevent **confused deputy** when a third party (SaaS vendor) assumes a role in your account |
| `aws:SourceArn` / `aws:SourceAccount` | Confused-deputy protection for AWS service principals in resource policies |
| **Permissions boundary** | Max permissions for a user/role; lets developers create roles without escalating privileges (require boundary via `iam:PermissionsBoundary` condition) |
| **Session policies** | Further restrict a session at AssumeRole time (e.g., per-request scoping) |
| **ABAC** | `aws:PrincipalTag`, `aws:ResourceTag`, `aws:RequestTag`, `aws:TagKeys` — scales without updating policies per project |
| **IAM Access Analyzer** | Policy validation, policy generation from CloudTrail activity, external/internal access findings, **unused access findings** (unused roles, keys, permissions), custom policy checks (`CheckNoNewAccess`, `CheckAccessNotGranted`) in CI/CD |

### 2.1.4 Data perimeter and external access validation

A **data perimeter** ensures: only **trusted identities** access **trusted resources** from **expected networks**.

| Perimeter | Control | Key condition keys |
|---|---|---|
| Resource — my identities only access trusted resources | SCP | `aws:ResourceOrgID`, `aws:ResourceAccount` |
| Identity — my resources only accessed by trusted identities | **RCP** / resource policies | `aws:PrincipalOrgID`, `aws:PrincipalIsAWSService`, `aws:SourceOrgID` |
| Network — access only from my networks | SCP/RCP + **VPC endpoint policies** | `aws:SourceVpc`, `aws:SourceVpce`, `aws:SourceIp`, `aws:ViaAWSService` |

- **VPC endpoint policies** restrict which principals/resources can be used through the endpoint (e.g., S3 gateway endpoint only to buckets in your org: `aws:ResourceOrgID`).
- **S3 Block Public Access** at account/org level; **S3 Object Ownership = bucket owner enforced** (ACLs disabled).
- **IAM Access Analyzer external access** findings across the org (zone of trust = organization) for S3, IAM roles, KMS, Lambda, SQS, Secrets Manager, SNS, EBS/RDS snapshots, ECR, EFS, DynamoDB. **Internal access** analysis shows who inside the org can reach critical resources.
- **AWS Verified Access**: zero-trust, VPN-less access to internal HTTP(S) and non-HTTP (TCP/SSH/RDP) applications; evaluates each request against Cedar policies using identity (Identity Center/OIDC) and device posture (Jamf, CrowdStrike, JumpCloud) context; integrates WAF; logs every request.

### 2.1.5 Workload identity for hybrid and multi-cloud

- **IAM Roles Anywhere**: workloads outside AWS (on-prem servers, other clouds) get temporary AWS credentials by presenting an **X.509 certificate** issued by a trusted CA registered as a **trust anchor** (AWS Private CA or your own CA). Configure a **profile** (roles + session policy) and role trust for `rolesanywhere.amazonaws.com`. Use the credential helper. Replaces long-term IAM access keys on servers.
- Other options: SSM **hybrid activations** (managed instances get credentials via the SSM agent), OIDC federation from other clouds/CI systems.

---

## Task 2.2 — Design solutions to implement encryption and key management strategies

### 2.2.1 Encryption at rest with KMS

- Key types: **AWS owned** (free, invisible), **AWS managed** (`aws/s3`, auto-rotated yearly, cannot change policy), **customer managed keys (CMK)** (your policy, rotation, grants, cross-account use, audit).
- **Key policy** is the primary control; the default policy delegates to IAM in the account. Cross-account use: key policy allows the other account + IAM policy there. **Grants** for temporary/delegated use by services (EBS, RDS).
- **Automatic rotation** for symmetric CMKs: configurable period **90–2,560 days** (default 365), plus **on-demand rotation**. Old key material is retained so old ciphertext still decrypts; key ID/ARN unchanged. Symmetric keys with imported key material: no automatic rotation, but on-demand rotation is supported. Asymmetric, HMAC and custom key store keys: rotate manually (create a new key + alias switch).
- **Envelope encryption**: KMS generates data keys (`GenerateDataKey`); KMS encrypts only up to 4 KB directly.
- **Multi-Region keys**: same key ID and material replicated in Regions → decrypt in another Region without cross-Region calls (DR, global tables, client-side encryption). Each replica has its own key policy.
- **Encryption context** for integrity and audit (and conditions `kms:EncryptionContext:*`).
- `kms:ViaService` condition to allow key use only through a specific service.
- **S3 encryption**: SSE-S3 (default for all new objects), SSE-KMS (use **S3 Bucket Keys** to cut KMS request cost by up to 99%), DSSE-KMS (dual-layer), SSE-C (disabled by default on new general purpose buckets in most Regions since April 2026), client-side. Enforce with bucket policy (`s3:x-amz-server-side-encryption`) or default encryption.
- Encrypting existing unencrypted RDS/EBS: snapshot → copy snapshot with encryption → restore. Cross-account sharing of encrypted snapshots needs a CMK (not AWS managed key) shared to the target account.
- **External key store (XKS)**: keys stay in your HSM outside AWS (sovereignty); **custom key store backed by CloudHSM**: KMS API with keys in your CloudHSM cluster.

### 2.2.2 Encryption in transit and certificates

- **ACM public certificates**: free, auto-renew (DNS validation recommended), usable on ELB, CloudFront (must be in **us-east-1**), API Gateway, App Runner, etc. **Exportable public certificates** can be used on EC2/on-prem. They launched as a paid option and have cost nothing extra since November 2026.
- **AWS Private CA**: private PKI hierarchy (root/subordinate), certificates for internal services, mTLS, IoT, IAM Roles Anywhere trust anchors; short-lived certificate mode for lower cost.
- **TLS policies**: ELB security policies supporting **TLS 1.3**, FIPS policies, and post-quantum hybrid key exchange policies; CloudFront security policies (`TLSv1.2_2021` and newer). Enforce HTTPS: S3 bucket policy `aws:SecureTransport = false → Deny`; CloudFront viewer protocol policy redirect-to-HTTPS; ALB HTTP → HTTPS redirect.
- **mTLS**: ALB mutual TLS (verify mode with trust store), API Gateway mTLS with truststore in S3.
- In-VPC: Nitro instances encrypt traffic between supported instance types automatically; Network Firewall TLS inspection where decryption is required.

### 2.2.3 Dedicated HSMs (CloudHSM)

- **CloudHSM**: single-tenant, **FIPS 140-3 Level 3** HSMs (hsm2m.medium; the legacy hsm1.medium was FIPS 140-2 Level 3 and its certificate became historical in January 2026) in your VPC; you control users/keys (AWS cannot access keys); cluster across AZs for HA; PKCS#11, JCE, OpenSSL, KSP/CNG; use for regulated workloads, TLS offload, Oracle TDE, code signing, custom key store for KMS.
- KMS HSMs are also FIPS 140-3 Level 3 validated; choose **CloudHSM** when you need **single tenancy, exclusive control, specific APIs** or regulation requires dedicated HSMs.
- **AWS Payment Cryptography** for payment HSM functions (PCI PIN, card data).

### 2.2.4 Post-quantum cryptography (PQC)

Threat: **"harvest now, decrypt later"** — adversaries record encrypted traffic today and decrypt with future quantum computers. Long-lived sensitive data and long-lived signatures are most at risk.

| Standard | What | AWS support |
|---|---|---|
| **ML-KEM** (FIPS 203) | Key encapsulation (key exchange) | **Hybrid post-quantum TLS** (ECDH + ML-KEM) on AWS endpoints such as KMS, ACM, Secrets Manager and others; supported in AWS SDKs/CRT; opt-in ELB PQ TLS policies (names contain `PQ`); CloudFront viewer connections prefer hybrid PQ automatically; **AWS KMS ML-KEM keys** (`ML_KEM_512/768/1024`, Encapsulate/Decapsulate) for key establishment — https://docs.aws.amazon.com/kms/latest/developerguide/pqtls.html |
| **ML-DSA** (FIPS 204) | Digital signatures | **AWS KMS ML-DSA keys** (`ML_DSA_44/65/87` key specs) for signing firmware, code, documents inside FIPS 140-3 HSMs (since June 2025); **AWS Private CA** ML-DSA certificates — https://docs.aws.amazon.com/kms/latest/developerguide/pqkeys.html |

Strategy for the exam:
1. **Inventory** where cryptography is used (TLS endpoints, signing, stored data, certificates).
2. **Protect data in transit first** — enable hybrid PQ TLS (update SDKs/clients, choose PQ TLS policies on load balancers; CloudFront viewer connections already prefer hybrid PQ).
3. Symmetric AES-256 data at rest is considered quantum-resistant → KMS symmetric keys are fine.
4. Move **long-lived signatures** (firmware, code signing roots) to **ML-DSA** keys in KMS / Private CA.
5. Build **crypto agility** (abstract algorithms, short-lived certs) so algorithms can be swapped.

---

## Task 2.3 — Design multi-account governance and compliance solutions

### 2.3.1 Organization structure and landing zones

- **AWS Organizations**: management account (billing, org policies only — no workloads), OUs, member accounts, **consolidated billing** (volume discounts, RI/SP sharing), delegated administrators for services (Security Hub, GuardDuty, Config, Backup, Identity Center, Firewall Manager, IPAM, CloudFormation StackSets, etc.).
- Recommended OU structure (AWS *Organizing Your AWS Environment* whitepaper): **Security** (Log Archive, Security Tooling/Audit), **Infrastructure** (network, shared services), **Workloads** (Prod / Non-Prod / SDLC), **Sandbox**, **Policy Staging**, **Suspended**, **Exceptions**, **Transitional**, **Deployments** (CI/CD), **Individual business users**, **Business Continuity**.
- **AWS Control Tower**: sets up a well-architected **landing zone** — Log Archive + Audit accounts, org CloudTrail, Config, Identity Center, baseline controls. Since landing zone 4.0 (November 2025) these service integrations are optional and a Security OU is no longer required.
  - **Controls**: *preventive* (SCPs/RCPs and declarative policies), *detective* (Config rules), *proactive* (CloudFormation Hooks, block non-compliant resources before provisioning). Mandatory / strongly recommended / elective.
  - **Account Factory** (Service Catalog product) for vended accounts; **Account Factory for Terraform (AFT)** for GitOps account vending with customizations; **Account Factory Customization (AFC)** with blueprints; **Customizations for Control Tower (CfCT)** for StackSets/SCPs on account creation.
  - Drift detection (e.g., SCP modified outside CT, account moved) → repair/re-register.
  - **Landing Zone Accelerator on AWS (LZA)**: config-driven solution on top of CT for regulated industries.

### 2.3.2 Centralized logging and configuration management

| Capability | How |
|---|---|
| API activity | **CloudTrail organization trail** (management account or delegated admin) → S3 in **Log Archive** account (bucket policy, Object Lock, KMS), optionally CloudWatch Logs; **CloudTrail Lake** event data stores for SQL queries, org-wide, long retention; data events for S3/Lambda/DynamoDB as needed; **Insights** for unusual API rates. CloudTrail Lake is closed to new customers since 31 May 2026 (AWS points them to CloudWatch) |
| Configuration history/compliance | **AWS Config** recorder in every account/Region (Control Tower can do this), **aggregator** in audit account, **conformance packs** deployed org-wide |
| Threat detection | **GuardDuty** org-wide via delegated admin, auto-enable new accounts |
| Security posture + findings | **Security Hub CSPM** (standards: AWS Foundational Security Best Practices, CIS, PCI DSS, NIST 800-53) + **AWS Security Hub** (correlation and risk prioritization across GuardDuty, Inspector, CSPM, Macie) with cross-Region aggregation |
| Security data lake | **Amazon Security Lake**: centralizes CloudTrail, VPC Flow Logs, Route 53 resolver logs, Security Hub CSPM findings, EKS audit logs, WAF logs and third-party data in **OCSF** format, Parquet in S3 (your account), subscribers (SIEMs, Athena) with query or data access |
| Application logs | CloudWatch Logs **cross-account subscription** to a central destination (Firehose → S3/OpenSearch), or **CloudWatch cross-account observability** (OAM sinks/links), or CloudWatch Logs **centralization rules** to copy logs across accounts/Regions |
| **AI model invocation logs** | Enable **Bedrock model invocation logging** (prompts, responses, metadata) to CloudWatch Logs/S3 in each account, then centralize; CloudTrail records Bedrock API calls (management + data events) |

### 2.3.3 Cross-account resource sharing (AWS RAM)

Share with accounts, OUs or the whole org (enable sharing with Organizations, no invitation needed): **VPC subnets** (shared VPC), **Transit Gateways**, Route 53 Resolver rules and Profiles, **IPAM pools**, License Manager configs, Aurora DB clusters (clones), Glue/Lake Formation catalog resources, Network Firewall policies, VPC Lattice service networks/services, Outposts, Capacity Reservations, prefix lists, Private CA, CodeBuild projects, EC2 Image Builder components, and more. Use **customer managed permissions** to limit actions on shared resources.

### 2.3.4 SCPs and RCPs

| | **SCP** (service control policy) | **RCP** (resource control policy) |
|---|---|---|
| Applies to | **Principals** (IAM users/roles) in member accounts | **Resources** in member accounts, whoever calls them (including external principals) |
| Grants permissions? | Never — sets maximum | Never — sets maximum |
| Management account | Not affected | Not affected |
| Service-linked roles | Not affected | Not affected |
| Typical use | Deny leaving org, deny disabling CloudTrail/GuardDuty/Config, deny Regions (`aws:RequestedRegion` with exemptions for global services), require IMDSv2, deny root user actions, restrict Bedrock models | Data perimeter: deny access to S3/KMS/SQS/Secrets Manager/STS (and other supported services) from principals outside the org (`aws:PrincipalOrgID`), enforce TLS, prevent confused deputy (`aws:SourceOrgID`) |

- SCP strategies: **deny list** (default `FullAWSAccess` + explicit denies — most common) vs **allow list** (remove `FullAWSAccess`, allow specific services).
- Inheritance: a principal needs Allow at **every level** (root → OU → account) for allow-list SCPs; Deny anywhere applies.
- **EC2 policies** (the original declarative policy type; cover EC2, VPC, EBS): enforce desired configuration in the service control plane (e.g., block public AMI sharing, block VPC public access, enforce IMDSv2 defaults) — persists even when new APIs/features are added.
- **Tag policies**, **backup policies**, **AI services opt-out policies**, **chat applications policies**, plus newer **Security Hub**, **Amazon Inspector**, **GuardDuty**, **Amazon Bedrock**, **Amazon S3** and **upgrade rollout** policies, are other Organizations policy types. Organizations now groups all of them, with EC2 policies, as declarative policies.

### 2.3.5 Automated compliance monitoring

- **AWS Config rules**: managed (e.g., `s3-bucket-public-read-prohibited`, `encrypted-volumes`, `restricted-ssh`, `required-tags`), custom (Lambda or **Guard** policy-as-code), periodic or change-triggered; **conformance packs** (templates for CIS, PCI, HIPAA, NIST); **proactive** evaluation mode before resource creation.
- **Remediation**: Config rule → **SSM Automation** runbook (manual or automatic, with retries) — e.g., `AWS-DisableS3BucketPublicReadWrite`.
- **Security Hub CSPM** runs most controls on AWS Config rules; **Security Hub CSPM declarative policies** in AWS Organizations to enable it and set standards and controls per root, OU or account (these replace **central configuration**, now the legacy option); **automation rules** to suppress/route findings; EventBridge integration for automated response.
- **AWS Audit Manager**: continuous evidence collection mapped to frameworks (SOC 2, PCI, HIPAA, GDPR, generative AI best practices) for auditors. It is in maintenance mode: no setup in new accounts since 30 April 2026, and AWS suggests Config conformance packs instead.

### 2.3.6 Vulnerability scanning and patching

- **Amazon Inspector**: continuous scanning of **EC2** (agent via SSM, or **agentless** via EBS snapshots), **ECR images** (and mapping to running containers), **Lambda** (packages and code), **code repositories** (Code Security: SAST, SCA for dependencies, IaC via GitHub/GitLab integration), CIS benchmark assessments; risk score with network reachability; org-wide via delegated admin; SBOM export.
- **Systems Manager Patch Manager**: patch baselines (auto-approval rules, approved/rejected lists), **patch policies** via Quick Setup across org/Regions, scan vs install operations, maintenance windows, compliance reporting into Security Hub/Config.
- Immutable approach: rebuild AMIs/containers with **EC2 Image Builder** (with Inspector scanning in pipeline) and replace instances (instance refresh) rather than patching in place.

---

## Task 2.4 — Design architectures to meet compliance requirements

### 2.4.1 Data protection requirements

- Classify data (**Amazon Macie** discovers PII/sensitive data in S3 with managed and custom data identifiers, automated sensitive data discovery, findings → EventBridge/Security Hub).
- Encrypt everywhere (KMS CMKs, TLS), least-privilege access, audit (CloudTrail data events for S3/DynamoDB/Lambda, S3 server access logs, Config).
- Tokenization/masking: application-level encryption for DynamoDB (AWS Database Encryption SDK, which supports DynamoDB only) or Aurora (your own client-side encryption), Glue/DataBrew PII masking, CloudWatch Logs **data protection policies** (mask PII in logs).

### 2.4.2 / 2.4.4 Data sovereignty and residency

- **Region choice** is the primary control; data stays in the Region you put it (except services/features that are global or explicitly replicate).
- Enforce with **SCP `aws:RequestedRegion` deny** (exempt global services such as IAM, Organizations, Route 53, CloudFront, Support), **Control Tower Region deny control**, and data residency controls (a preventive and detective subgroup of the Control Tower digital sovereignty controls).
- Watch features that move data: S3 Cross-Region Replication, DynamoDB global tables, Aurora Global Database, backup copy rules, **Bedrock cross-Region inference** (use **geographic** inference profiles to keep processing inside a geography, or restrict profiles with SCPs), CloudFront caching at edge, global endpoints.
- Need AWS infrastructure in a country without a Region → **Outposts**, **Local Zones**, **Dedicated Local Zones**; strict sovereignty → **AWS European Sovereign Cloud** (generally available since January 2026, first Region in Brandenburg, Germany; EU-only operated and controlled, separate partition) — awareness.
- **KMS XKS** when keys must stay outside AWS under your control.

### 2.4.3 Audit trails for regulated workloads (including AI)

- CloudTrail org trail with **log file integrity validation** (SHA-256 digest files), S3 **Object Lock (compliance mode)** for WORM, MFA delete, separate Log Archive account with restricted access, KMS CMK.
- CloudTrail Lake for immutable, queryable event data stores (up to 3,653 days, about 10 years, with one-year extendable retention pricing; up to 2,557 days, about 7 years, with seven-year retention pricing). Closed to new customers since 31 May 2026; existing customers keep using it.
- AI audit: Bedrock **model invocation logging** (inputs/outputs), CloudTrail Bedrock events, Guardrails trace/intervention metrics, AgentCore observability traces; store centrally with retention matching regulation.

### 2.4.5 Compliance evidence

- **AWS Artifact**: on-demand access to AWS's compliance reports (SOC 1/2/3, ISO, PCI AOC, C5) and agreements (**BAA** for HIPAA, NDA and others). The AWS GDPR DPA is part of the AWS Service Terms and applies automatically, with no Artifact acceptance needed. Org-wide agreement acceptance from the management account. Third-party ISV reports.
- **Audit Manager** for **your** evidence (existing customers only since April 2026); **Config conformance packs** and **Security Hub CSPM** standard scores for continuous compliance status.

### 2.4.6 Risk assessment and threat modeling

- Threat modeling (STRIDE: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege) early in design; AWS Threat Composer tool; Well-Architected Security pillar reviews in the **Well-Architected Tool** (custom lenses, generative AI lens).
- Map threats to mitigations: WAF/Shield (DoS, injection), KMS + IAM (disclosure), CloudTrail + Object Lock (repudiation), MFA/Identity Center (spoofing), permissions boundaries/SCPs (elevation).

---

## Task 2.5 — Design security and responsible AI controls

### 2.5.1 Amazon Bedrock Guardrails

Configurable safeguards applied to **inputs and outputs**, usable with any Bedrock model, Agents, Knowledge Bases, and also with models outside Bedrock via the **`ApplyGuardrail` API**:
- **Content filters**: hate, insults, sexual, violence, misconduct, **prompt attacks** (jailbreak / prompt injection) with strength levels; image content filtering.
- **Denied topics**: natural-language topic definitions to block (e.g., investment advice).
- **Word filters**: custom words/phrases, profanity.
- **Sensitive information filters**: PII entities (block or **mask/anonymize**) and custom regex.
- **Contextual grounding checks**: block responses not grounded in the source or irrelevant to the query (hallucination control for RAG).
- **Automated Reasoning checks**: verify responses against formal policy rules (logic-based validation).
- Versioning, CloudWatch metrics on interventions, and **enforcing guardrails org-wide**: IAM condition key `bedrock:GuardrailIdentifier` to require a specific guardrail on `InvokeModel`/`Converse`; organization-level enforcement through AWS Organizations **Amazon Bedrock policies**, or account-level enforcement, applies a guardrail to every model invocation without code changes (Automated Reasoning checks are not supported in enforced guardrails).

### 2.5.2 Access controls for generative and agentic AI

- IAM least privilege for `bedrock:InvokeModel*` scoped to model / inference profile ARNs; SCPs to deny unapproved models and Regions; PrivateLink endpoints + endpoint policies; KMS for custom models, knowledge bases, agent sessions.
- **Bedrock AgentCore Identity**: workload identities for agents; **inbound auth** (who can invoke the agent — IAM SigV4 or OAuth/JWT from Cognito, Okta, Entra ID) and **outbound auth** (agent obtains OAuth 2.0 tokens or API keys from a token vault to call Google, Slack, Salesforce, GitHub or internal APIs **on behalf of the user** with user consent, no hard-coded secrets).
- Knowledge Base access control: metadata filtering per user/tenant; separate KBs per sensitivity level; Lake Formation/S3 permissions on sources.
- Least privilege for agent tools: each action group/Lambda/Gateway target with its own narrowly scoped role; AgentCore Policy for deterministic tool-call rules.

### 2.5.3 Human oversight workflows

- **Step Functions** with **`.waitForTaskToken`**: agent proposes an action → state machine sends approval request (SNS email / Slack via Lambda / internal UI) → approver calls `SendTaskSuccess`/`SendTaskFailure` → workflow proceeds or rolls back. Timeouts (`HeartbeatSeconds`, `TimeoutSeconds`) fail the waiting task with `States.Timeout`; catch it to auto-reject.
- Bedrock Agents Classic (formerly Bedrock Agents; closed to new customers since 30 July 2026) **return of control** / user confirmation before executing action groups. AWS recommends AgentCore instead, where inline function tools give the same pause for user input.
- **Amazon Augmented AI (A2I)** for human review of ML predictions (awareness; closed to new customers since 30 July 2026).
- Combine with audit logs of who approved what (CloudTrail + Step Functions execution history).

---

## Domain 2 decision cheat sheet

| If the question says... | Think... |
|---|---|
| "Workforce SSO to 200 accounts with Okta, auto-provision users" | IAM Identity Center + SAML + SCIM, permission sets |
| "Vendor needs access to our account" | IAM role with trust to vendor account + **External ID** |
| "Developers create roles but can't escalate" | Permissions boundary + condition requiring it |
| "Prevent any principal outside the org from reading our S3/KMS" | **RCP** with `aws:PrincipalOrgID` |
| "Prevent our identities from writing to buckets outside the org" | SCP with `aws:ResourceOrgID` |
| "Only reach S3 via our VPC endpoints" | Bucket policy / RCP with `aws:SourceVpce` + endpoint policy |
| "On-prem servers need AWS creds without access keys" | IAM Roles Anywhere |
| "Pods need IAM roles, least setup" | EKS Pod Identity |
| "Fine-grained app authorization with policies outside code" | Amazon Verified Permissions (Cedar) |
| "VPN-less access to internal apps with device posture" | AWS Verified Access |
| "Single-tenant HSM, FIPS 140-3 L3, we control keys" | CloudHSM (or KMS custom key store on CloudHSM) |
| "Keys must remain outside AWS" | KMS External Key Store |
| "Decrypt in DR Region without cross-Region calls" | KMS multi-Region keys |
| "Protect against harvest-now-decrypt-later" | Hybrid PQ TLS (ML-KEM); ML-DSA for signatures |
| "Central SQL over org-wide API history for years" | CloudTrail Lake (closed to new customers since May 2026; AWS points them to CloudWatch) |
| "Security data lake, OCSF, SIEM subscribers" | Amazon Security Lake |
| "Auto-fix non-compliant resources" | Config rule + SSM Automation remediation |
| "Download SOC 2 report / sign BAA" | AWS Artifact |
| "Block PII and jailbreaks in chatbot" | Bedrock Guardrails (sensitive info + prompt attack filters) |
| "Agent calls Salesforce as the user" | AgentCore Identity outbound OAuth |
| "Human must approve AI action" | Step Functions `.waitForTaskToken` |
| "Find sensitive data across thousands of buckets" | Macie automated sensitive data discovery |

## Labs for Domain 2

1. Create an org with two OUs; attach a Region-deny SCP and an RCP enforcing `aws:PrincipalOrgID` on S3; test access.
2. Identity Center with an external IdP (free Okta/Entra dev tenant) + SCIM; ABAC with a department attribute.
3. KMS CMK with custom rotation period; share an encrypted EBS snapshot cross-account.
4. Config rule `s3-bucket-public-read-prohibited` with auto-remediation runbook.
5. Bedrock Guardrail with a denied topic and PII masking; test via `ApplyGuardrail`.
6. Step Functions human-approval workflow with task token.

## Sources

Checked against public documentation on 29 December 2026.

- SAP-C03 exam guide, Domain 2: https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain2.html
- SAP-C03 exam guide, domain weights: https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.html
- Cognito user pool tokens: https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html
- IAM policy evaluation logic: https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-denyallow.html
- Data perimeter objectives: https://docs.aws.amazon.com/whitepapers/latest/building-a-data-perimeter-on-aws/perimeter-overview.html
- AWS services in maintenance: https://docs.aws.amazon.com/general/latest/gr/maintenance_services.html
- KMS key rotation: https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html
- KMS post-quantum keys (ML-DSA, ML-KEM): https://docs.aws.amazon.com/kms/latest/developerguide/pqkeys.html
- S3 default SSE-C setting: https://docs.aws.amazon.com/AmazonS3/latest/userguide/default-s3-c-encryption-setting-faq.html
- ACM public certificates at no additional charge: https://aws.amazon.com/about-aws/whats-new/2026/11/aws-certificate-manager-essentials-pro-plans/
- ALB security policies (PQ TLS): https://docs.aws.amazon.com/elasticloadbalancing/latest/application/describe-ssl-policies.html
- AWS post-quantum TLS status by service: https://aws.amazon.com/security/post-quantum-cryptography/aws-pq-readiness-confidentiality/
- CloudHSM FIPS validation: https://docs.aws.amazon.com/cloudhsm/latest/userguide/fips-validation.html
- Recommended OUs: https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/recommended-ous-and-accounts.html
- Control Tower landing zone 4.0: https://docs.aws.amazon.com/controltower/latest/userguide/2025-all.html
- Organizations declarative policies: https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_declarative_policies.html
- Resource control policies: https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html
- CloudTrail Lake retention: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake.html
- CloudTrail Lake availability change: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake-service-availability-change.html
- Audit Manager availability change: https://docs.aws.amazon.com/audit-manager/latest/userguide/audit-manager-availability-change.html
- Inspector Code Security: https://docs.aws.amazon.com/inspector/latest/user/code-security-assessments.html
- AWS European Sovereign Cloud launch: https://aws.amazon.com/blogs/aws/opening-the-aws-european-sovereign-cloud/
- AWS compliance FAQ (Artifact agreements, GDPR DPA): https://aws.amazon.com/compliance/faq/
- Bedrock Guardrails enforcements: https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-enforcements.html
- Bedrock Agents Classic maintenance mode: https://docs.aws.amazon.com/bedrock/latest/userguide/agents-classic-maintenance-mode.html
