---
type: Operations
title: AWS infrastructure and deployment
description: What the Terraform in infra/ declares for psd-athletics (bootstrap state bucket, envs/prod root, modules/athletics), which AWS services the app uses and how they connect, how images reach ECS, and the rule that only the CIO approves a Terraform apply.
tags: [aws, terraform, infrastructure, ecs-fargate, rds, deployment, waf, ses, kms, operations]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:16:14.982Z
sources:
  - id: openwiki-source-e63bde7e93caef957f70314b
    resource: repo://.github/workflows/psd-ci.yml
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-bb1ebe868e35e9e500714501
    resource: repo://Dockerfile
  - id: openwiki-source-8cc00b595f36ac50faf3d2e8
    resource: repo://docs/DECISIONS.md
  - id: openwiki-source-0dc689c0da24ac7f045149c5
    resource: repo://infra/bootstrap/main.tf
  - id: openwiki-source-787ed48448c7994058b2949d
    resource: repo://infra/envs/prod/main.tf
  - id: openwiki-source-f8752ac68fb78c5d0fc2adb2
    resource: repo://infra/envs/prod/providers.tf
  - id: openwiki-source-af576ffe690517e34af2b19f
    resource: repo://infra/envs/prod/variables.tf
  - id: openwiki-source-6e492c78787e5c1ca18e8c24
    resource: repo://infra/modules/athletics/app.tf
  - id: openwiki-source-077a5a88061c8246cd6f8403
    resource: repo://infra/modules/athletics/ci.tf
  - id: openwiki-source-537e102a8253c8fdbec26c8a
    resource: repo://infra/modules/athletics/database.tf
  - id: openwiki-source-2b07404baabc39d5cbf8d932
    resource: repo://infra/modules/athletics/dns.tf
  - id: openwiki-source-007d307edc784696cd4c527a
    resource: repo://infra/modules/athletics/email.tf
  - id: openwiki-source-2c8d24606babe0b3d484dc73
    resource: repo://infra/modules/athletics/jobs.tf
  - id: openwiki-source-6a01a493eb6b99f31b9c19a3
    resource: repo://infra/modules/athletics/kms.tf
  - id: openwiki-source-e9f9039474dc1c7c89b73127
    resource: repo://infra/modules/athletics/load_balancer.tf
  - id: openwiki-source-0fa590876f91ad9bdd01990a
    resource: repo://infra/modules/athletics/monitoring.tf
  - id: openwiki-source-68397d45a435f16a89817d32
    resource: repo://infra/modules/athletics/network.tf
  - id: openwiki-source-98d572787b00da86dc5ec475
    resource: repo://infra/modules/athletics/outputs.tf
  - id: openwiki-source-9fc9a16545b132c469f1676c
    resource: repo://infra/modules/athletics/secrets.tf
  - id: openwiki-source-d17598ab33846886a152857b
    resource: repo://infra/modules/athletics/sms.tf
  - id: openwiki-source-3a63f648d333c5774c0ca601
    resource: repo://infra/modules/athletics/storage.tf
  - id: openwiki-source-2faeb7de483271faff7db5a4
    resource: repo://infra/modules/athletics/variables.tf
  - id: openwiki-source-e4020af3c63dffda91a62a83
    resource: repo://infra/modules/athletics/waf.tf
  - id: openwiki-source-862443b88cee5adeb9e4ba55
    resource: repo://infra/README.md
  - id: openwiki-source-fe6799112607ed1e7c7b39f9
    resource: repo://jobs/deliver-alerts.ts
  - id: openwiki-source-c7273c5ff7734e8de0347b34
    resource: repo://lib/db/postgres.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:16:14.982Z" }
---

# AWS infrastructure and deployment

This page describes what the Terraform under `infra/` declares, how the AWS pieces connect at runtime, and how new images and infrastructure changes reach production. It describes code and decisions in the repository. It does not describe a live account, and it does not run or recommend `terraform apply`.

**Approval rule:** no one applies Terraform for this app without the owner's go-ahead. The owner is the CIO, who approves each plan before it is applied ([AGENTS.md](../../AGENTS.md), [DECISIONS](../../docs/DECISIONS.md) entry 116). The agent-facing rule is the same: never run `terraform apply` locally ([AGENTS.md](../../AGENTS.md)).

## Layout

```
infra/
  bootstrap/           one-time: the state bucket and its KMS key (local state, then moved into the bucket)
  envs/prod/           production root module: provider, account guard, tags, one call to modules/athletics
  modules/athletics/   everything the app runs on, one file per concern
  .tflint.hcl          tflint with the AWS ruleset
```

- **`bootstrap/`** creates the Terraform state bucket with versioning, KMS encryption through a rotating customer key, public access blocked, object ownership enforced, a 90-day expiry for noncurrent state versions, and a bucket policy that denies non-TLS access. The bucket name carries the account ID, so the backend bucket is passed at `terraform init` time instead of being written into code ([infra/README.md](../../infra/README.md)). Its `prevent_destroy` lifecycle guard is set.
- **`envs/prod/`** holds the only environment. Its provider pins `allowed_account_ids` to a required `aws_account_id` variable, so a plan against any other account is refused. It sets the district `psd:*` default tags, with `psd:data-classification = student-pii`. Its `main.tf` makes one module call with `db_multi_az = false` and `log_retention_days = 365`. The account ID and `sms_origination_identity_arn` have no defaults and must come from a git-ignored `terraform.tfvars` or `-var` ([DECISIONS](../../docs/DECISIONS.md) entry 117).
- **`modules/athletics/`** declares the application. The files are `network.tf`, `kms.tf`, `app.tf` (ECR, ECS, roles, task definition and service), `database.tf` (RDS), `storage.tf` (photo and log buckets), `load_balancer.tf`, `waf.tf`, `dns.tf`, `email.tf`, `sms.tf`, `secrets.tf`, `jobs.tf`, `monitoring.tf`, `ci.tf` (GitHub OIDC and the deploy role), `locals.tf`, `variables.tf`, `outputs.tf` and `versions.tf`.

The module names every resource with `${name}-${environment}`, so for production the prefix is `psd-athletics-prod`. Every role the module creates takes the optional permissions boundary variable, which is `null` until the account's boundary exists ([variables.tf](../../infra/modules/athletics/variables.tf)).

Terraform and the AWS provider are pinned to Terraform 1.15.x and provider `~> 6.0` ([versions.tf](../../infra/envs/prod/versions.tf), [bootstrap main.tf](../../infra/bootstrap/main.tf)). The S3 backend uses a native lockfile and encryption, and `envs/prod` takes its bucket, key and region from a `backend.hcl` file.

## Runtime topology

```mermaid
flowchart LR
  Browser["Browser"] --> DNS["Route 53 alias for the site name"]
  DNS --> WAF["WAF regional web ACL"]
  WAF --> ALB["ALB: HTTPS 443, HTTP 80 redirects to HTTPS"]
  ALB --> TG["Target group: IP, port 3000, health check /api/health"]
  TG --> Tasks["ECS Fargate app tasks, 2 of them, ARM64, public subnets"]
  Tasks --> RDS[("RDS PostgreSQL 17, private subnets")]
  Tasks --> Photos["S3 photo bucket, KMS encrypted"]
  Tasks --> Secrets["Secrets Manager app secrets"]
  Tasks --> SES["SES alert email"]
  Tasks --> EUM["End User Messaging text alerts"]
  Sched["EventBridge Scheduler, every 5 minutes"] --> Job["ECS RunTask: bun run job deliver-alerts"]
  Job --> RDS
  Job --> SES
  Job --> EUM
```

The site and the scheduled job run the same container image. The ECS service is the web tier. The scheduled job is a one-off ECS task started by EventBridge Scheduler. Both are described below. Note that the hosting service is ECS on Fargate, not App Runner.

## Request path

1. **DNS.** When `route53_zone_id` is set, Terraform adds an A alias for the site name to the load balancer, with target health evaluation. It also adds the DNS validation CNAME for the certificate and three SES DKIM CNAMEs. Only names under the site's own hostname are created ([dns.tf](../../infra/modules/athletics/dns.tf)). When the variable is null, DNS is left to someone else and the needed records are published as the `dns_records` output ([outputs.tf](../../infra/modules/athletics/outputs.tf)).
2. **WAF.** The regional web ACL is attached to the load balancer. It has the AWS common rule set, with the body-size rule set to count (photo uploads are larger than its limit), the AWS known-bad-inputs rule set, and a per-IP rate limit of 1000 that blocks. WAF logs go to a log group named with the `aws-waf-logs-` prefix, and the cookie and authorization headers are redacted ([waf.tf](../../infra/modules/athletics/waf.tf)).
3. **Load balancer.** An internet-facing ALB in the public subnets. Its HTTPS listener uses an ACM certificate that is validated by DNS and a TLS 1.3/1.2 policy. Port 80 returns a 301 redirect to HTTPS. Invalid header fields are dropped and deletion protection is on. Access logs go to the logs bucket ([load_balancer.tf](../../infra/modules/athletics/load_balancer.tf)).
4. **Tasks.** The target group uses IP targets on port 3000 and checks `GET /api/health` every 15 seconds. The route is shallow and does not query the database ([README](../../infra/README.md)).

## Compute: the container and the ECS service

- **Image.** The [Dockerfile](../../Dockerfile) is multi-stage on Node 24 slim, with bun copied in. It installs with `--frozen-lockfile`, runs `bun run build`, and then runs `bun run start` as uid 1000 (`node`). It adds the RDS certificate bundle to `/etc/ssl/rds/global-bundle.pem`, which the database connection uses for verified TLS. CI builds it for `linux/arm64`.
- **Repository.** The ECR repository uses immutable tags, scan on push, KMS encryption, and a lifecycle rule that keeps the 30 most recent images.
- **Task definition.** It is ARM64 on Fargate, with `awsvpc` networking. Its container gets the site URL, the photo bucket, the database host, port, name and secret ARN, `ALERTS_EMAIL=ses`, and the SES configuration set. When texting is on, it also gets `ALERTS_SMS=eum`, the pool ARN and the SMS configuration set. The four app secrets are passed as `valueFrom` references to Secrets Manager, so their values are never in the task definition. The container runs as user `1000`.
- **Service.** `desired_count` defaults to 2. The rolling deploy keeps 100% healthy and allows up to 200%. The deployment circuit breaker is on with rollback. The health-check grace period is 60 seconds. The service has `ignore_changes = [task_definition]`, so Terraform does not revert the revision CI registers ([app.tf](../../infra/modules/athletics/app.tf)).
- **Roles.** The execution role can pull this repository's image, write to the app log group, read the app secrets and decrypt with the app key. The task role is what the app uses at run time. It can get, put and delete photo objects, list the photo bucket, send email through the SES identity and configuration set, send texts only when texting is enabled, and read the RDS-managed database secret.
- **Logs.** The app log group and the VPC flow log group use the app KMS key. Retention is `log_retention_days`, 365 in production. Container Insights is on.

## Network

- A new VPC with the default CIDR `10.40.0.0/16`. It has two public subnets and two private subnets, one each in the pinned zones `us-west-2a` and `us-west-2b`.
- The public subnets hold the load balancer and the app tasks. The app tasks take public IPs for outbound calls to AWS APIs, Google sign-in and image pulls. There is no NAT gateway. The private subnets hold only the database.
- The default security group has no rules. Traffic is allowed only by four named groups. The ALB group accepts 443 and 80 from anywhere and can reach the app on 3000. The app group accepts 3000 only from the ALB, sends HTTPS out, and can reach the database on 5432. The database group accepts 5432 only from the app group.
- VPC flow logs record rejected traffic only, to CloudWatch.

## Data

**RDS PostgreSQL.** Engine version 17, default class `db.t4g.small`, storage starting at 20 GiB and growing to five times that size. Storage is gp3 and encrypted. The database is not publicly accessible, and the parameter group sets `rds.force_ssl` to 1. The master password is generated and kept by RDS in Secrets Manager with `manage_master_user_password`, so it never enters Terraform state. The app reads that secret when a connection opens, so rotation does not break connections ([database.tf](../../infra/modules/athletics/database.tf), [postgres.ts](../../lib/db/postgres.ts)).

- Backups are kept for 14 days. Deletion protection is on, `prevent_destroy` is set, and a final snapshot is taken on deletion.
- In production it runs single-AZ (`db_multi_az = false`). The owner chose this to save cost ([DECISIONS](../../docs/DECISIONS.md) entry 114). The Checkov skip for the Multi-AZ check cites the standards' exceptions file.
- IAM database authentication is enabled. Performance Insights uses the app KMS key with 7-day retention. Enhanced monitoring runs at 60-second intervals.

**Photos.** A private S3 bucket with a random prefix, KMS encryption with the app key, versioning, TLS-only policy, noncurrent versions expired after 30 days, and server access logs. Photos are never served straight from S3. The app serves them through its own media route ([storage.tf](../../infra/modules/athletics/storage.tf)).

**Logs bucket.** Holds load balancer access logs and S3 server access logs. It uses SSE-S3 (`AES256`) because load balancer access logs do not support KMS keys. Objects expire after `log_retention_days`.

## Keys and secrets

- **KMS.** The module declares one customer-managed key with yearly rotation, a 30-day deletion window and the alias `alias/<prefix>`. It covers the ECR repository, the app secrets, the photo bucket, the log groups, Performance Insights and the scheduler. The key policy gives account administration to the account root, with IAM deciding who uses the key, and lets the CloudWatch Logs service use it only for log groups whose names match the app name ([kms.tf](../../infra/modules/athletics/kms.tf)). The alarm topic uses the AWS-managed SNS key. The state bucket has its own key in `bootstrap/`.
- **App secrets.** Terraform creates four Secrets Manager secrets, encrypted with the app key, with a 7-day recovery window. They hold the Better Auth signing secret, the Google OAuth client ID and client secret for sign-in, and the secret that signs alert stop links. Terraform never sets their values. An administrator sets each one by hand once, and the `app_secret_names` output lists them ([secrets.tf](../../infra/modules/athletics/secrets.tf), [README](../../infra/README.md)). Automatic rotation is off on purpose, because rotating the OAuth or signing values by automation would sign everyone out (a checkov skip cites this).
- ECS will not start a task while a referenced secret has no value. The [decision record](../../docs/DECISIONS.md) entry 116 notes that the Google values were set to a filler until Technology Services supplied the client.

## Email and text alerts

- **SES.** A domain identity for the site's hostname, DKIM signed with three CNAMEs, and a configuration set. The configuration set requires TLS, turns on reputation metrics and suppresses bounces and complaints. The production SES account already has production access, per the decision record ([email.tf](../../infra/modules/athletics/email.tf), [DECISIONS](../../docs/DECISIONS.md) entry 115).
- **Texts.** Texting shares psd-eoc's existing End User Messaging pool, so this stack creates no pool and changes none of its opt-out list or STOP/HELP replies. Athletics adds only its own configuration set and the permission to send. Nothing is created until `sms_origination_identity_arn` is set. Setting it to null keeps texting off, and the task role then gets no SMS permission ([sms.tf](../../infra/modules/athletics/sms.tf)).

## Scheduled jobs

EventBridge Scheduler runs `bun run job deliver-alerts` in the app image every five minutes (`rate(5 minutes)`). It starts a Fargate task with the latest task definition revision, on the public subnets with public IPs, with flexible time window off and zero retries. The scheduler role can run tasks in that cluster, pass the two ECS task roles, and decrypt with the app key ([jobs.tf](../../infra/modules/athletics/jobs.tf)).

The handler `jobs/deliver-alerts.ts` drains the alert outbox. It is idempotent: only queued messages are sent, and each is marked sent or failed ([deliver-alerts.ts](../../jobs/deliver-alerts.ts)). Because the scheduler does not retry, a failed run waits for the next five-minute tick. Quiet hours are enforced in application code, not by the schedule ([schedule and alerts](../integrations/schedule-sync-and-alerts.md)).

## Monitoring

- One SNS topic for alarms. Its email subscription exists only when `alarm_email` is set. As of the 2026-10-09 apply, no subscription was set, by the CIO's decision ([DECISIONS](../../docs/DECISIONS.md) entry 116).
- Four CloudWatch alarms, each with OK and alarm actions to that topic. Missing data is treated as not breaching.
  - The site returns more than 10 server errors (5xx) in a 5-minute period.
  - A web task fails its health check (any unhealthy target).
  - Database CPU is above 80% for 5 minutes.
  - Database free storage is below 2 GiB.

[monitoring.tf](../../infra/modules/athletics/monitoring.tf) describes these as the signals that mean "families can't use the site" or "the database is in trouble".

## Deploys and CI access

- **GitHub OIDC.** The module reads the account's existing GitHub OIDC provider. It creates one only when `create_github_oidc_provider` is true, which is false in production because the provider already exists ([DECISIONS](../../docs/DECISIONS.md) entry 115).
- **Deploy role.** It can be assumed only with `sts:AssumeRoleWithWebIdentity`, audience `sts.amazonaws.com`, and subject `repo:psd401/psd-athletics:environment:production`. That is, only a job in this repository's protected `production` environment. Branches and pull requests cannot assume it. The role can push images to the one ECR repository, register and describe task definitions, update and describe the one ECS service, run one-off tasks in the cluster for migrations, describe those tasks, and pass the two task roles to ECS tasks ([ci.tf](../../infra/modules/athletics/ci.tf)).
- **What the deploy role cannot do.** It has no access to the Terraform state bucket or any other infrastructure API. The repository declares no role that applies Terraform.

**Deploy sequence.** The [infra README](../../infra/README.md) describes the path the reusable workflow in `PSD401/.github` is expected to follow. It builds the arm64 image and pushes it to ECR, registers a new task definition revision, runs `bun run db:migrate` as a one-off task using the `app_subnets` and `app_security_group` outputs, and updates the service. That reusable workflow is not in this repository and is not yet in `PSD401/.github` ([ci-and-workflow](ci-and-workflow.md)).

**Applying infrastructure changes.** Terraform changes go through a plan that the CIO reviews and approves before anyone applies it. The `infra/README.md` says that from this point on, CI applies through the OIDC role after a human approves the plan. The deploy role in `ci.tf` does not include the state-bucket access or infrastructure permissions that such an apply would need, so that flow is not yet declared in code. Until it is, apply runs only from a person with the owner's go-ahead.

## Checks

Local checks recorded in [infra/README.md](../../infra/README.md) on 2026-10-09 and again later: `terraform fmt -check -recursive`, `terraform validate`, `tflint` with the AWS ruleset, and Checkov. Every inline Checkov skip carries a comment that cites its entry in the standards' `exceptions.yml`. No workflow in this repository runs these checks. The org's reusable IaC workflow does not exist yet ([ci-and-workflow](ci-and-workflow.md)). The app side is tested separately. The health route has its own test, and the SES, SMS and S3 clients are tested with stand-ins. The real AWS calls are not verified until an AWS environment runs them ([README](../../infra/README.md)).

## Open items

- The internal (split-horizon) DNS for the district network still answers the site name through the wildcard record. It needs a matching CNAME to the load balancer. This is open with Technology Services ([QUESTIONS](../../docs/QUESTIONS.md) entry 29).
- The Google OAuth client values are still open with Technology Services ([QUESTIONS](../../docs/QUESTIONS.md) entry 17). Until they are set, sign-in does not work ([DECISIONS](../../docs/DECISIONS.md) entry 116).
- The README lists two checks not yet confirmed: whether EventBridge Scheduler accepts a task definition ARN without a revision (the design assumes it runs the latest revision), and whether pushing to the KMS-encrypted ECR repository needs more than the deploy role's ECR permissions.
- The permissions boundary is `null`, and the reusable deploy workflow is not yet in `PSD401/.github`.

## Related pages

- [Quickstart](../quickstart.md) for the repository's shape and the local check commands.
- [CI, review gates and automation workflows](ci-and-workflow.md) for which checks gate a change, and why Terraform checks are not among them.
- [Local development and config](local-development-and-config.md) for the environment variables the app reads and how it runs without AWS.
- [Identity and sign-in](../integrations/identity-and-sign-in.md) for the Google sign-in that depends on the OAuth secrets.
- [Schedule sync and alerts](../integrations/schedule-sync-and-alerts.md) for the alert outbox that the scheduled job drains.
