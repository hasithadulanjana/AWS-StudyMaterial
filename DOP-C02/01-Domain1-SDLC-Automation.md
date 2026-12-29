# DOP-C02 Domain 1 — SDLC Automation (22%)

Tasks: 1.1 Implement CI/CD pipelines. 1.2 Integrate automated testing into CI/CD pipelines. 1.3 Build and manage artifacts. 1.4 Implement deployment strategies for instance, container, and serverless environments.

---

## Task 1.1 — CI/CD pipelines

### SDLC and pipeline patterns

- CI: every commit/PR → build → unit tests → static analysis → artifact.
- CD (delivery): artifact deployable at any time, manual approval to prod. Continuous deployment: automatic to prod.
- **Single-account**: pipeline and environments in one account (small teams).
- **Multi-account** (recommended): tooling/deployment account runs the pipeline; dev/test/prod in separate accounts; deploy through cross-account roles. Promotion of **the same artifact** across stages.

### Source: repositories

| Source | Notes |
|---|---|
| **AWS CodeCommit** | Managed Git, IAM auth (HTTPS Git credentials, SSH keys, or `git-remote-codecommit` with IAM/federated creds), encryption at rest (KMS), triggers (SNS/Lambda), **approval rule templates** for PRs, notifications via CodeStar Notifications, EventBridge events (`referenceUpdated`, `pullRequestCreated`). GA again since Nov 2025 |
| **GitHub / GitHub Enterprise / GitLab (incl. self-managed) / Bitbucket Cloud / Azure DevOps** | Via **AWS CodeConnections** (formerly CodeStar Connections) — a connection resource authorized once, used by CodePipeline and CodeBuild |
| **S3** | Versioned bucket as source (zip), started by an EventBridge rule. The console creates the rule plus a CloudTrail trail; for CLI/CloudFormation the recommended method is a bucket with EventBridge notifications turned on (no trail). With no rule, the action polls |
| **ECR** | Image push triggers pipeline (e.g., deploy new image) |

Classic question: "Run unit tests on every pull request and post results" → CodeCommit PR event (EventBridge) → CodeBuild → update PR comment/approval via Lambda; or for GitHub, **CodeBuild webhooks** with PR filter groups (`PULL_REQUEST_CREATED`, `PULL_REQUEST_UPDATED`).

### AWS CodePipeline

- Structure: pipeline → **stages** → **actions** (Source, Build, Test, Deploy, Approval, Invoke, Compute). Actions in a stage can run in parallel (`runOrder` same value) or sequentially.
- **Artifacts** are stored in an S3 **artifact store** (one per Region used), encrypted with KMS.
- **Pipeline type V2** (V1 supports none of the items below except action output variables and SUPERSEDED mode):
  - **Triggers** with filters on Git push (branches, tags, file paths) and pull requests.
  - **Pipeline-level variables** (set at start, overrides) and action output variables (`#{SourceVariables.CommitId}`).
  - **Execution modes**: **SUPERSEDED** (newer execution replaces waiting one — default), **QUEUED** (one by one, in order), **PARALLEL** (independent executions).
  - **Stage conditions/rules**: entry conditions (e.g., deploy window, CloudWatch alarm state check, `LambdaInvoke` rule) and on-failure **rollback** of a stage to the last successful execution; on-success conditions.
  - **Commands action**: run shell commands on CodeBuild-managed compute without creating a project.
- **Manual approval** action: SNS notification, optional review URL, comments; default timeout 7 days, configurable per action from 5 minutes to 60 days.
- **Invoke** actions: Lambda (must call `PutJobSuccessResult`/`PutJobFailureResult`), Step Functions.
- Deploy action providers: CodeDeploy, CloudFormation (create/update stack, **change set create + execute**, StackSets), ECS (rolling), ECS (Blue/Green via CodeDeploy), Elastic Beanstalk, S3, Service Catalog, AppConfig, **EC2 deploy action**, **EKS deploy action** (Helm/manifests), **Lambda deploy action** (these three are V2 only), Alexa, OpsWorks (still listed, but the service was shut down in 2024).
- Monitoring: **EventBridge events** for pipeline/stage/action state changes (`CodePipeline Pipeline Execution State Change` with `state: FAILED`) → SNS/Lambda/Amazon Q Developer in chat applications (formerly AWS Chatbot).
- Cross-Region actions: specify `region` on the action and an artifact store in that Region.

**Cross-account CodePipeline (must know)**
1. Customer managed **KMS key** in tooling account; key policy allows target account roles to `Decrypt`/`DescribeKey`.
2. **Artifact bucket policy** allows target account roles `s3:GetObject`/`PutObject`.
3. In target account: **cross-account role** (trusted by tooling account / pipeline role) with permissions to run CloudFormation/CodeDeploy, plus a **CloudFormation service role** for stack operations.
4. Pipeline action specifies `roleArn` of the target-account role.
Common failure: artifact bucket encrypted with `aws/s3` (AWS managed key) → target account can't decrypt.

### AWS CodeBuild

- Fully managed build containers (managed images: Amazon Linux, Ubuntu, Windows; or custom images from ECR/Docker Hub). Compute: EC2 on-demand types (small → 2xlarge, GPU, ARM), **reserved capacity fleets** (pre-warmed EC2; choose vCPU/memory/disk or an instance type), **Lambda compute** (fast start, limited) and the newer **Lambda MicroVM** mode.
- **buildspec.yml** (in repo root by default, or override name/inline):

```yaml
version: 0.2
env:
  variables:
    APP_ENV: "test"
  parameter-store:
    DB_USER: "/app/db/user"
  secrets-manager:
    DB_PASS: "prod/db:password"
  exported-variables:
    - IMAGE_TAG
phases:
  install:
    runtime-versions:
      python: 3.12
    commands:
      - pip install -r requirements.txt
  pre_build:
    commands:
      - aws ecr get-login-password | docker login --username AWS --password-stdin $REPO
      - export IMAGE_TAG=$CODEBUILD_RESOLVED_SOURCE_VERSION
  build:
    commands:
      - pytest --junitxml=reports/junit.xml --cov --cov-report xml:reports/coverage.xml
      - docker build -t $REPO:$IMAGE_TAG .
  post_build:
    commands:
      - docker push $REPO:$IMAGE_TAG
      - printf '[{"name":"app","imageUri":"%s"}]' $REPO:$IMAGE_TAG > imagedefinitions.json
reports:
  unit-tests:
    files: ["reports/junit.xml"]
    file-format: JUNITXML
  coverage:
    files: ["reports/coverage.xml"]
    file-format: COBERTURAXML
artifacts:
  files:
    - imagedefinitions.json
    - appspec.yml
    - taskdef.json
cache:
  paths:
    - '/root/.cache/pip/**/*'
```

- Phases order: **install → pre_build → build → post_build**. If `build` fails, `post_build` still runs (check `CODEBUILD_BUILD_SUCCEEDING`). `finally` blocks per phase. `on-failure: ABORT | CONTINUE | RETRY` (also `RETRY-<count>`, `RETRY-<regex>`; not supported on Lambda compute or reserved capacity).
- **Exit code**: any command returning non-zero fails the phase → build fails → pipeline action fails. This is how "measure application health based on exit codes" works (tests return non-zero on failure).
- Secrets: `parameter-store` and `secrets-manager` env sections (resolved at runtime, masked in logs); never plaintext env vars in project config. Build role needs `ssm:GetParameters` / `secretsmanager:GetSecretValue` (+ `kms:Decrypt`).
- **Docker builds**: enable **privileged mode**; push to ECR (role needs `ecr:GetAuthorizationToken`, `ecr:BatchCheckLayerAvailability`, `ecr:PutImage`, `ecr:InitiateLayerUpload`, `ecr:UploadLayerPart`, `ecr:CompleteLayerUpload`; the documented push policy also includes `ecr:BatchGetImage`).
- **VPC builds**: build in private subnets to reach RDS/internal services; needs NAT or VPC endpoints for internet/AWS APIs.
- **Caching**: S3 cache (shared across builds) or local cache (source, Docker layer, custom) on the build host.
- **Batch builds**: build graph / build matrix / build list / build fanout for parallel builds.
- **Test reports**: JUnit, Cucumber, TestNG, NUnit, Visual Studio TRX; **code coverage** (JaCoCo, Cobertura, Clover, SimpleCov, LCOV).
- Logs to CloudWatch Logs and/or S3. Build badges. Events to EventBridge (`CodeBuild Build State Change`).
- Local testing: CodeBuild local agent.

### Build and deployment secrets

| Need | Use |
|---|---|
| DB passwords, API keys needing rotation | **Secrets Manager** (rotation via Lambda / managed rotation) |
| Config values, non-rotating secrets, cheapest | **Parameter Store** `SecureString` |
| Secrets in ECS tasks | Task definition `secrets` with `valueFrom` (Secrets Manager ARN or SSM parameter) — task **execution role** needs access |
| Secrets in Lambda | Fetch at init with caching (Parameters and Secrets Lambda Extension), avoid plain env vars for sensitive data or encrypt env vars with a CMK |
| Secrets in CloudFormation | Dynamic references `{{resolve:secretsmanager:MySecret:SecretString:password}}` |
| Secrets in Elastic Beanstalk | Environment properties referencing Secrets Manager/SSM (supported natively) or fetch at startup |

### Choosing deployment strategies (CodeDeploy overview)

See Task 1.4 for detail. Mapping: EC2/on-prem → in-place or blue/green; Lambda → canary/linear/all-at-once traffic shifting; ECS → blue/green (canary/linear/all-at-once) via CodeDeploy, or ECS native strategies.

---

## Task 1.2 — Automated testing

### Test types by stage

| Stage | Tests | AWS tools |
|---|---|---|
| Commit / PR | Unit tests, linting, SAST, secrets scanning, IaC linting (cfn-lint, cfn-guard, cdk-nag) | CodeBuild (PR webhooks), Amazon Inspector code security / CodeGuru Reviewer (legacy) |
| Build | Unit tests + coverage, dependency (SCA) scans, container image scan | CodeBuild reports, ECR scanning, Inspector |
| Test/staging env | Integration, contract, API, end-to-end, UI tests (Selenium/Playwright), **security DAST** | CodeBuild against deployed env, Device Farm (mobile/browser) |
| Pre-prod | **Load/stress/performance** benchmarks, chaos tests | **Distributed Load Testing on AWS** (solution using Fargate), JMeter/Locust in CodeBuild/ECS, **AWS FIS** |
| Prod | Canary analysis, synthetic monitoring, smoke tests | CodeDeploy alarms, **CloudWatch Synthetics**, Lambda `AfterAllowTraffic` hooks |

Principles: fast tests first (fail fast), expensive tests later; same artifact throughout; test infrastructure ephemeral (create stack → test → delete stack in pipeline).

### Running tests on PRs and merges

- GitHub/Bitbucket/GitLab: **CodeBuild webhook** with filter groups (`EVENT: PULL_REQUEST_CREATED, PULL_REQUEST_UPDATED`, `BASE_REF: ^refs/heads/main$`), reports build status back to the PR.
- CodeCommit: EventBridge rule on `pullRequestCreated`/`pullRequestSourceBranchUpdated` → CodeBuild (or Lambda starting CodeBuild) → Lambda posts comment (`PostCommentForPullRequest`) and **approval** (`UpdatePullRequestApprovalState`) → approval rule template requires that approval to merge.
- Pipeline V2 **pull request triggers** run pipeline executions for PRs.

### Load testing at scale

- **Distributed Load Testing on AWS** (AWS Solution): web console, runs JMeter/k6/Locust containers on Fargate across Regions, results in S3/DynamoDB/CloudWatch.
- Run in a production-like environment; watch scaling behavior, DB connections, throttles; compare to baseline in pipeline (fail if p95 regresses).

### Invoking AWS services in a pipeline for testing

- CodePipeline **Invoke** action → Lambda that runs smoke tests (HTTP checks) and reports success/failure.
- Step Functions action for complex test orchestration.
- CloudFormation action to create a test stack, CodeBuild to test it, CloudFormation delete action.
- CodeDeploy hook Lambdas (`BeforeAllowTraffic`, `AfterAllowTestTraffic`) for validation tests during deployment.

---

## Task 1.3 — Artifacts

### Repositories

| Repository | Use | Key features |
|---|---|---|
| **AWS CodeArtifact** | Language packages: npm, PyPI, Maven/Gradle, NuGet, RubyGems, Swift, Cargo, generic | **Domains** (shared storage + KMS key across repos, cross-account via domain policy), **repositories** with **upstream repositories** and **external connections** (public npmjs, PyPI, Maven Central — one external connection per repo), resource policies, **package origin controls** (block dependency-confusion attacks), auth token via `aws codeartifact login` / `get-authorization-token` (max 12 h), VPC endpoints (`codeartifact.api`, `codeartifact.repositories`) |
| **Amazon ECR** | Container images, OCI artifacts, Helm charts | Private/public registries, scanning (basic/enhanced with Inspector), lifecycle policies, tag immutability, replication (cross-Region/account), pull-through cache, repository policies, KMS encryption, **repository creation templates** |
| **Amazon S3** | Zip/JAR/WAR bundles, CodeDeploy revisions, Lambda packages, CloudFormation templates | Versioning, lifecycle, encryption, Object Lock, bucket policies |

CodeArtifact typical setup: domain `my-company` → repo `npm-store` with external connection to npmjs → team repos with `npm-store` as upstream. Developers and CodeBuild authenticate with a token; CodeBuild role needs `codeartifact:GetAuthorizationToken`, `codeartifact:GetRepositoryEndpoint`, `codeartifact:ReadFromRepository` and `sts:GetServiceBearerToken`.

### Artifact lifecycle and security

- Version every artifact (semantic version or commit SHA). Immutable tags for releases.
- Retention: ECR lifecycle policies (expire untagged after 1 day, keep last 50 `release-*`), S3 lifecycle on artifact buckets, CodeArtifact package version **status** (Published/Unlisted/Archived/Disposed) and deletion.
- Sign artifacts (AWS Signer for Lambda/containers), generate SBOMs, scan before promote.
- Least privilege on repositories: separate publish vs read roles; cross-account read via repository policies.

### Generating artifacts

- CodeBuild produces artifacts (zip to S3, images to ECR, packages to CodeArtifact via `npm publish` / `twine upload` / `mvn deploy`).
- Lambda can be used for lightweight packaging/transform steps.
- SAM `sam package`/`sam deploy` uploads code to S3 and rewrites templates; CloudFormation `aws cloudformation package`.

### EC2 Image Builder

- Automates **AMI and container image** creation: **image recipe** (parent image + **components** — build and test components written as YAML documents run by AWS TOE), **infrastructure configuration** (instance type, subnet, IAM instance profile with `EC2InstanceProfileForImageBuilder` + SSM), **distribution configuration** (copy AMI to Regions/accounts, launch permissions, **update launch templates** automatically, share with org/OUs), **image pipeline** with a cron schedule (optionally build only when the base image or components have updates) and **workflows**.
- Built-in **vulnerability scanning with Amazon Inspector**, CIS hardening components, test phase.
- Output: AMI IDs stored in SSM Parameter Store (parameter output) for consumption by CloudFormation/ASGs; EventBridge/SNS notifications on completion → trigger ASG **instance refresh**.
- **Lifecycle policies** to deprecate/disable/delete old images and snapshots.
- Pattern "golden AMI pipeline": Image Builder monthly → Inspector scan → distribute → update SSM parameter → instance refresh via EventBridge + Lambda/SSM Automation.

---

## Task 1.4 — Deployment strategies

### Mutable vs immutable

| Mutable (in-place) | Immutable |
|---|---|
| Update existing servers (CodeDeploy in-place, SSM, Chef/Ansible) | Replace servers with new ones from a new image/version (blue/green, immutable ASG, containers, Lambda versions) |
| Faster, cheaper, risk of config drift and partial failure | Clean rollback, no drift, needs extra capacity temporarily |

### Application storage patterns

- **EBS** — instance-attached; lost with instance replacement unless snapshots; avoid storing app state for immutable deployments.
- **EFS** — shared across instances/containers/Lambda; keep user uploads/shared content outside the deployable unit.
- **S3** — artifacts, static assets, user content; ideal for stateless deployments.
- Containers: ephemeral storage; mount EFS for persistence (ECS/EKS/Fargate support EFS).

### AWS CodeDeploy

**Components**: Application → **Deployment group** (targets by EC2 tags, ASG names, on-prem tags; ECS service; for Lambda the function and alias are named in the AppSpec) → **deployment configuration** → **revision** (S3 bundle or GitHub for EC2; AppSpec for ECS/Lambda).

**CodeDeploy agent** (EC2/on-prem only)
- Install via SSM Distributor (`AWS-ConfigureAWSPackage`; package `AWSCodeDeployAgentV2` for agent 2.x, `AWSCodeDeployAgent` for 1.8.x and earlier), once or on a State Manager schedule, or via user data.
- Instance profile needs read access to the S3 revision bucket (and KMS decrypt); CodeDeploy **service role** (`AWSCodeDeployRole`) for the service itself.
- On-prem: register with IAM user or **IAM role session** (`register-on-premises-instance`) and tags.
- Logs: `/var/log/aws/codedeploy-agent/codedeploy-agent.log`, deployment logs under `/opt/codedeploy-agent/deployment-root/`.

**appspec.yml for EC2/on-prem**

```yaml
version: 0.0
os: linux
files:
  - source: /
    destination: /var/www/app
permissions:
  - object: /var/www/app
    owner: app
hooks:
  ApplicationStop:
    - location: scripts/stop.sh
      timeout: 60
  BeforeInstall:
    - location: scripts/install_deps.sh
  AfterInstall:
    - location: scripts/configure.sh
  ApplicationStart:
    - location: scripts/start.sh
  ValidateService:
    - location: scripts/health_check.sh
      timeout: 300
```

**EC2 in-place hook order**: `ApplicationStop` → `DownloadBundle`\* → `BeforeInstall` → `Install`\* → `AfterInstall` → `ApplicationStart` → `ValidateService`. With a load balancer: `BeforeBlockTraffic` → `BlockTraffic`\* → `AfterBlockTraffic` at the start, `BeforeAllowTraffic` → `AllowTraffic`\* → `AfterAllowTraffic` at the end. (\* = reserved for CodeDeploy, no scripts.)

Gotcha: `ApplicationStop` runs scripts from the **previous** revision. If a previous revision's stop script is broken, deployments fail at ApplicationStop → fix by deploying with `--ignore-application-stop-failures` or cleaning the previous revision.

**EC2 deployment configurations**: `CodeDeployDefault.AllAtOnce`, `HalfAtATime`, `OneAtATime`, or custom (minimum healthy hosts as count or %). **Zonal configuration** (custom configurations only) to deploy AZ by AZ with bake time.

**EC2 blue/green**: CodeDeploy copies the ASG (or uses existing instances tagged as green), deploys, reroutes the load balancer, then terminates or keeps the original instances after a wait time.

**Lambda deployments** (through aliases):
- Configs: `CodeDeployDefault.LambdaCanary10Percent5Minutes` (also 10%/10, 15, 30 min), `LambdaLinear10PercentEvery1Minute` (also every 2, 3, 10 min), `LambdaAllAtOnce`.
- Hooks: `BeforeAllowTraffic`, `AfterAllowTraffic` (Lambda functions that call `PutLifecycleEventHookExecutionStatus`).
- SAM: `AutoPublishAlias: live` + `DeploymentPreference: {Type: Canary10Percent5Minutes, Alarms: [...], Hooks: {PreTraffic: ..., PostTraffic: ...}}`.

**ECS blue/green via CodeDeploy**:
- Needs ALB/NLB with **two target groups** and a **production listener** (+ optional **test listener**).
- AppSpec specifies task definition, container name/port; `taskdef.json` + `appspec.yaml` + `imageDetail.json` artifacts from CodeBuild (CodePipeline "ECS (Blue/Green)" action).
- Configs: `ECSAllAtOnce`, `ECSLinear10PercentEvery1Minutes`/`3Minutes`, `ECSCanary10Percent5Minutes`/`15Minutes` (with an NLB, only `ECSAllAtOnce`).
- Hooks: `BeforeInstall` → `AfterInstall` → `AfterAllowTestTraffic` → `BeforeAllowTraffic` → `AfterAllowTraffic`.
- Termination wait for original task set lets you roll back quickly.

**ECS native deployments**: rolling update (`minimumHealthyPercent`, `maximumPercent`), **deployment circuit breaker** with automatic rollback, **CloudWatch alarm-based rollback**; ECS also now offers **built-in blue/green** (and linear/canary) deployment strategies with lifecycle hooks and bake time without CodeDeploy.

**Rollbacks**: automatic on deployment failure or when **CloudWatch alarms** go to ALARM during deployment; rollback = new deployment of last known good revision (new deployment ID).

**Troubleshooting CodeDeploy**

| Symptom | Likely cause |
|---|---|
| Deployment stuck "Pending", instances not picked up | Agent not installed/running, wrong tags, instance profile missing, no network path to CodeDeploy/S3 endpoints |
| `ApplicationStop` failure | Broken script in previous revision |
| Script timeout | `timeout` too low or script waiting on input; background processes not detached (redirect output, `&`) |
| `HEALTH_CONSTRAINTS` failure | Too many instances failed vs minimum healthy hosts |
| Access denied downloading bundle | Instance profile lacks `s3:GetObject`/KMS |
| ASG scale-out instances get old version | Scale-out during a deployment: the CodeDeploy launch hook installs the previously deployed revision, then CodeDeploy starts a follow-on deployment by default (check the outdated-instances setting). Don't delete the CodeDeploy ASG hook |
| Files already exist | `file_exists_behavior: OVERWRITE` in appspec or CLI option |

### AWS Elastic Beanstalk deployment policies

| Policy | Capacity during deploy | Downtime | Rollback | Speed/cost |
|---|---|---|---|---|
| **All at once** | Down | Yes | Manual redeploy | Fastest, cheapest |
| **Rolling** | Reduced by batch | No | Manual redeploy | Medium |
| **Rolling with additional batch** | Full (launches extra batch) | No | Manual redeploy | Slightly higher cost |
| **Immutable** | Full + new temp ASG | No | Terminate new instances (fast, safe) | Slower, double capacity |
| **Traffic splitting** (canary) | Full + new instances get % of traffic for evaluation period | No | Automatic if health degrades | Needs ALB |
| **Blue/green** (not a policy) | Separate environment, **swap environment CNAMEs** (or Route 53 weighted) | No | Swap back | Double env cost; DB must be outside EB env |

- Config: `.ebextensions/*.config` (option settings, packages, files, `commands` (before app extract) and `container_commands` (after extract, before deploy; `leader_only: true` for DB migrations)), **platform hooks** in `.platform/hooks/prebuild|predeploy|postdeploy` (Amazon Linux 2/2023), `.platform/nginx` config overrides, `Procfile`, `Buildfile`.
- **Saved configurations**, `env.yaml` for environment manifests, `cron.yaml` for worker environments (worker tier uses SQS + `sqsd` daemon).
- **Managed platform updates** in weekly maintenance window (minor/patch), done immutably.
- Keep RDS **outside** the EB environment for production (decoupled lifecycle). A coupled DB follows its deletion policy when the environment is terminated: `Snapshot` or `Delete` remove the instance, `Retain` keeps it.
- Lifecycle policy for application versions (max count/age; the 1,000-version quota applies per Region across all applications).

### Lambda deployments

- **Versions** (immutable code + config, `$LATEST` mutable) and **aliases** (pointer, **weighted routing** between two versions).
- Deploy with SAM/CodeDeploy for traffic shifting with alarms; or manual alias weights.
- **Provisioned concurrency** on alias for latency-sensitive functions (warm during shifting).
- **Lambda layers** for shared dependencies; **container images** (up to 10 GB) from ECR.
- **Code signing** with AWS Signer.

### Container deployments

- **ECS**: rolling (with circuit breaker), blue/green (CodeDeploy or native), external controller. Deploy action in CodePipeline uses `imagedefinitions.json` (rolling) or `imageDetail.json` (blue/green).
- **EKS**: rolling updates via Deployments (`maxSurge`, `maxUnavailable`), blue/green via separate Deployments + Service selector switch or ALB weighted target groups (AWS Load Balancer Controller), canary with Argo Rollouts/Flagger, GitOps (Argo CD/Flux); CodePipeline **EKS action** or CodeBuild with `kubectl`/Helm (map CodeBuild role into cluster via **EKS access entries**).
- **App Runner**: automatic deployments from ECR/source. Closed to new customers (announced 31 Mar 2026); AWS points new users to Amazon ECS Express Mode.

### Other deployment tools

- **CloudFormation** for infrastructure + app (e.g., update launch template + ASG UpdatePolicy rolling replace).
- **Systems Manager** Run Command/State Manager/**Distributor** for agent/package distribution.
- **AppConfig** for config/feature flag deployment with deployment strategies (linear/exponential, bake time) and automatic rollback on CloudWatch alarms.
- **CloudFront continuous deployment** (staging distribution with weight/header-based traffic) for CDN config changes.
- **API Gateway canary release** at stage level (% traffic to canary deployment, promote).

---

## Domain 1 quick decision table

| Scenario | Answer |
|---|---|
| Deploy same artifact to dev/test/prod accounts | Tooling-account CodePipeline, cross-account roles, CMK-encrypted artifact bucket |
| Pipeline should only run when files under `/service-a` change | CodePipeline V2 trigger with file path filter |
| Newer commits should wait, not replace, in-flight runs | QUEUED execution mode |
| Store DB password used by CodeBuild | Secrets Manager referenced in buildspec `env: secrets-manager` |
| Fail build when tests fail | Test command returns non-zero exit code |
| Show test results and coverage in console | CodeBuild report groups |
| Developers can't reach public npm; need private cache + approval of packages | CodeArtifact with external connection + package origin controls |
| Golden AMI monthly with CVE scanning, auto rollout | EC2 Image Builder + Inspector + EventBridge → ASG instance refresh |
| Lambda: 10% for 10 minutes then 100%, rollback on errors | CodeDeploy `LambdaCanary10Percent10Minutes` + alarms (SAM DeploymentPreference) |
| ECS: test new version on test port before shifting | CodeDeploy ECS blue/green with test listener + `AfterAllowTestTraffic` hook |
| Beanstalk: zero downtime, quickest safe rollback, full capacity | Immutable (or blue/green with CNAME swap) |
| Beanstalk: run DB migration once per deployment | `container_commands` with `leader_only: true` |
| CodeDeploy fails at ApplicationStop on every deploy | Previous revision stop script broken → `--ignore-application-stop-failures` |
| New ASG instances get old code | Ensure CodeDeploy ASG integration/lifecycle hook is intact; redeploy |

## Labs

1. CodePipeline (GitHub via CodeConnections) → CodeBuild (tests + reports) → CodeDeploy to EC2 ASG in-place, then switch to blue/green.
2. SAM app with canary DeploymentPreference and PreTraffic hook.
3. ECS Fargate blue/green with CodeDeploy and a test listener.
4. Cross-account pipeline deploying CloudFormation to a second account.
5. Image Builder pipeline producing an AMI and writing the ID to Parameter Store.
6. Elastic Beanstalk: try each deployment policy and time them.

## Sources

Checked against public documentation on 29 December 2026.

- Exam guide, Domain 1: https://docs.aws.amazon.com/aws-certification/latest/devops-engineer-professional-02/devops-engineer-professional-02-domain1.html
- CodeConnections providers: https://docs.aws.amazon.com/dtconsole/latest/userguide/welcome-connections-supported-providers.html
- CodePipeline change detection: https://docs.aws.amazon.com/codepipeline/latest/userguide/change-detection-methods.html
- CodePipeline S3 source with events: https://docs.aws.amazon.com/codepipeline/latest/userguide/create-S3-source-events.html
- CodePipeline pipeline types: https://docs.aws.amazon.com/codepipeline/latest/userguide/pipeline-types-planning.html
- CodePipeline stage conditions: https://docs.aws.amazon.com/codepipeline/latest/userguide/concepts-how-it-works-conditions.html
- CodePipeline quotas: https://docs.aws.amazon.com/codepipeline/latest/userguide/limits.html
- CodePipeline action providers: https://docs.aws.amazon.com/codepipeline/latest/userguide/actions-valid-providers.html
- CodePipeline Lambda deploy action: https://docs.aws.amazon.com/codepipeline/latest/userguide/action-reference-LambdaDeploy.html
- CodePipeline events: https://docs.aws.amazon.com/codepipeline/latest/userguide/detect-state-changes-cloudwatch-events.html
- Cross-account pipelines: https://docs.aws.amazon.com/codepipeline/latest/userguide/pipelines-create-cross-account.html
- AWS Chatbot rename: https://docs.aws.amazon.com/chatbot/latest/adminguide/service-rename.html
- CodeBuild compute modes: https://docs.aws.amazon.com/codebuild/latest/userguide/build-env-ref-compute-types.html
- Buildspec reference: https://docs.aws.amazon.com/codebuild/latest/userguide/build-spec-ref.html
- ECR push permissions: https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-push-iam.html
- CodeArtifact external connections: https://docs.aws.amazon.com/codeartifact/latest/ug/external-connection.html
- CodeArtifact tokens: https://docs.aws.amazon.com/codeartifact/latest/ug/tokens-authentication.html
- Image Builder pipeline schedule: https://docs.aws.amazon.com/imagebuilder/latest/userguide/cli-create-image-pipeline.html
- CodeDeploy components: https://docs.aws.amazon.com/codedeploy/latest/userguide/primary-components.html
- CodeDeploy agent with SSM: https://docs.aws.amazon.com/codedeploy/latest/userguide/codedeploy-agent-operations-install-ssm.html
- AppSpec hooks: https://docs.aws.amazon.com/codedeploy/latest/userguide/reference-appspec-file-structure-hooks.html
- CodeDeploy deployment configurations: https://docs.aws.amazon.com/codedeploy/latest/userguide/deployment-configurations.html
- CodeDeploy with Auto Scaling: https://docs.aws.amazon.com/codedeploy/latest/userguide/integrations-aws-auto-scaling.html
- Elastic Beanstalk coupled RDS: https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.managing.db.html
- Elastic Beanstalk version lifecycle: https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/applications-lifecycle.html
- App Runner availability change: https://docs.aws.amazon.com/apprunner/latest/dg/apprunner-availability-change.html
