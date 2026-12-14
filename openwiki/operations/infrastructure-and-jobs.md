---
type: operations
title: Infrastructure, jobs and runtime operations
description: How the AWS Terraform layout (infra/bootstrap, modules/athletics, envs/prod) runs the PSD Athletics app on ECS Fargate, including the load balancer health check, the EventBridge Scheduler job that drains the alert outbox, WAF, KMS, secrets, SES email, End User Messaging texts, monitoring, and the rule that Terraform is not applied without the owner's go-ahead.
tags: [operations, infrastructure, terraform, aws, ecs, fargate, eventbridge, jobs, waf, kms, secrets, ses, sms, monitoring]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:19:45.764Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-a033c1c768c326d629fbfd90
    resource: repo://app/api/health/route.test.ts
  - id: openwiki-source-cb8dbb28d49f672186ae4f68
    resource: repo://app/api/health/route.ts
  - id: openwiki-source-bb1ebe868e35e9e500714501
    resource: repo://Dockerfile
  - id: openwiki-source-0dc689c0da24ac7f045149c5
    resource: repo://infra/bootstrap/main.tf
  - id: openwiki-source-787ed48448c7994058b2949d
    resource: repo://infra/envs/prod/main.tf
  - id: openwiki-source-6e492c78787e5c1ca18e8c24
    resource: repo://infra/modules/athletics/app.tf
  - id: openwiki-source-077a5a88061c8246cd6f8403
    resource: repo://infra/modules/athletics/ci.tf
  - id: openwiki-source-537e102a8253c8fdbec26c8a
    resource: repo://infra/modules/athletics/database.tf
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
  - id: openwiki-source-acdf713a7e59f8f8146c382f
    resource: repo://lib/alerts/outbox.ts
  - id: openwiki-source-294e059501f7606f1b01b9a2
    resource: repo://lib/alerts/sender.ts
  - id: openwiki-source-c7273c5ff7734e8de0347b34
    resource: repo://lib/db/postgres.ts
  - id: openwiki-source-980b3981a710e7d0b4a4f92e
    resource: repo://scripts/job.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:19:45.764Z" }
---

# Infrastructure, jobs and runtime operations

This page describes the AWS infrastructure that the repository defines, how the one container image runs both the website and the scheduled alert job, and which operational rules apply. The code is Terraform under `infra/`. Treat everything here as **defined in code**. The repository records that the first apply happened on 2026-10-09, but this page does not re-verify the live state of AWS.

The application code itself is described in [Layers and boundaries](../architecture/layers-and-boundaries.md) and [Schedule sync and alerts](../integrations/schedule-sync-and-alerts.md). CI, which builds and deploys the image, is covered in [CI and workflow](ci-and-workflow.md). Local commands are in [Local development](local-development.md).

## Terraform layout

`infra/` has three parts, plus a tflint config.

| Path | Role |
|---|---|
| `infra/bootstrap/` | One-time root that creates the Terraform state bucket (versioned, KMS-encrypted, public access blocked, native S3 lockfile, `prevent_destroy`). An administrator applied it once with local state, then moved that state into the bucket. |
| `infra/modules/athletics/` | The application module. It holds the network, load balancer, WAF, ECS Fargate service and task, RDS, S3, SES, SMS, secrets, the scheduler, alarms, KMS and the CI deploy role. |
| `infra/envs/prod/` | The production root module. It sets the provider and the district tag set, guards the account ID, and calls `modules/athletics` with production values. |

`envs/prod/main.tf` is short. It passes `environment = "prod"`, the domain, the alert sender, the OIDC and permissions-boundary inputs, the alarm email, the SMS identity and the Route 53 zone into the module. It also overrides two values: `db_multi_az = false` (single-AZ, described as a cost choice) and `log_retention_days = 365`. The module default for `db_multi_az` is `true`, so single-AZ in production is an explicit environment decision ([envs/prod/main.tf](../../infra/envs/prod/main.tf), [variables.tf](../../infra/modules/athletics/variables.tf)).

Naming follows one prefix: `local.prefix = "${var.name}-${var.environment}"`, which yields `psd-athletics-prod` for production. The app listens on port 3000 (`local.app_port`), and the region is `us-west-2` in the provider and the state backend ([locals.tf](../../infra/modules/athletics/locals.tf)).

## Runtime topology

```mermaid
flowchart LR
  User[Browser] --> WAF[WAF web ACL]
  WAF --> ALB[ALB HTTPS 443]
  ALB -->|HTTP 3000, from ALB SG only| Task[ECS Fargate app task]
  Task --> RDS[(RDS PostgreSQL 17)]
  Task --> S3[(Photo bucket)]
  Task --> SES[SES]
  Task --> EUM[End User Messaging SMS]
  Sched[EventBridge Scheduler rate 5 minutes] -->|RunTask same task definition, job command| Job[ECS task: bun run job deliver-alerts]
  Job --> RDS
  Job --> SES
  Job --> EUM
```

Both the web service and the scheduled job run the same container image. Only the command differs.

## The container image

The [Dockerfile](../../Dockerfile) builds the app for ECS. It has these properties that operations depend on:

- The base is `node:24.21.0-slim` with the `bun` binary copied in. Next.js runs on Node, and `bun` installs packages and runs jobs. The image's `CMD` is `bun run start`.
- The image bundles the Amazon RDS certificate bundle at `/etc/ssl/rds/global-bundle.pem`. This is what lets [`lib/db/postgres.ts`](../../lib/db/postgres.ts) verify the database TLS certificate.
- It copies `lib`, `jobs`, `scripts`, `drizzle`, `fixtures`, `public` and the built `.next` output. It runs as `USER node`, which is uid 1000, matching the task definition.
- `infra/README.md` says CI builds the image for `linux/arm64`, matching the Fargate ARM64 task.

The ECR repository uses immutable tags and scan on push, with KMS encryption and a lifecycle rule that keeps the 30 most recent images ([app.tf](../../infra/modules/athletics/app.tf)).

## The ECS web service

[`app.tf`](../../infra/modules/athletics/app.tf) defines the website's ECS task and service.

- **Task size.** Fargate, `ARM64` (`LINUX`), `app_cpu` 512 and `app_memory` 1024 MiB by default. The container is named `app` and listens on port 3000.
- **Image.** `"${repository_url}:${var.image_tag}"`. `image_tag` defaults to `bootstrap`, which is the tag used for the first deploy.
- **Service.** `desired_count` defaults to 2. The service runs in the two public subnets with public IPs, in the app security group. It has a 60-second health-check grace period, `deployment_minimum_healthy_percent` 100 and `deployment_maximum_percent` 200, and a deployment circuit breaker with rollback enabled.
- **Lifecycle.** The service ignores changes to `task_definition`. CI deploys by registering new task definition revisions, so Terraform does not overwrite the revision CI has rolled out.
- **Environment.** The task sets `NODE_ENV=production`, `SITE_URL` and `BETTER_AUTH_URL` from the domain, `PHOTO_STORAGE=s3` with `PHOTO_BUCKET`, the database host, port, name and `DATABASE_SECRET_ARN`, `ALERTS_EMAIL=ses` with the from address and `SES_CONFIGURATION_SET`. When texting is enabled it also sets `ALERTS_SMS=eum`, `SMS_POOL_ARN` and `SMS_CONFIGURATION_SET`. The four app secrets are injected as container secrets from Secrets Manager.
- **Logs.** Container logs go to the CloudWatch log group `/psd-athletics/prod/app`, encrypted with the app KMS key and kept for `log_retention_days`.

The health check that decides whether a task is healthy is described in the next section.

## Load balancer and health check

[`load_balancer.tf`](../../infra/modules/athletics/load_balancer.tf) defines an internet-facing application load balancer.

- The HTTPS listener on 443 uses the `ELBSecurityPolicy-TLS13-1-2-2021-06` policy and an ACM certificate for `var.domain_name`. The certificate validates through DNS records. The apply waits for those records to exist, and the module creates them when the Route 53 zone is set ([dns.tf](../../infra/modules/athletics/dns.tf)).
- The HTTP listener on 80 only returns a 301 redirect to HTTPS.
- The ALB drops invalid header fields, has deletion protection on, uses a 60-second idle timeout and writes access logs to the logs bucket.
- The target group is `HTTP` on port 3000 with `target_type = "ip"`. Its health check calls `/api/health`, expects `200`, checks every 15 seconds, and marks a target healthy after 2 successes and unhealthy after 3 failures.

The health route is intentionally shallow. [`app/api/health/route.ts`](../../app/api/health/route.ts) returns `{ "ok": true }` with `Cache-Control: no-store` and never touches the database. Its comment explains the reason: a database blip should not make every task unhealthy and get replaced at once. Database trouble has separate alarms. [`route.test.ts`](../../app/api/health/route.test.ts) checks the 200 response, the no-store header and the body.

## Network and security groups

[`network.tf`](../../infra/modules/athletics/network.tf) builds a dedicated VPC (`10.40.0.0/16` by default) in `us-west-2a` and `us-west-2b`. It has two public subnets, for the load balancer and the app tasks, and two private subnets, for the database. There is **no NAT gateway**. App tasks get public IPs for outbound calls to Google sign-in, SES, the AWS APIs and image pulls.

Traffic is chained through security groups rather than CIDR ranges:

- `alb` accepts 443 and 80 from anywhere, and sends only to the app port of the `app` group.
- `app` accepts the app port only from the `alb` group. Outbound is HTTPS to anywhere and Postgres to the `db` group.
- `db` accepts 5432 only from the `app` group.

The default security group has no rules. VPC flow logs capture only `REJECT` traffic and go to an encrypted CloudWatch log group.

## Scheduled job: deliver-alerts

[`jobs.tf`](../../infra/modules/athletics/jobs.tf) runs the alert outbox drain. It is an EventBridge Scheduler schedule, not a cron inside the app.

- **Schedule.** `aws_scheduler_schedule.deliver_alerts` uses `var.alerts_schedule`, which defaults to `rate(5 minutes)`. The flexible window is `OFF`, and `retry_policy.maximum_retry_attempts` is `0`. A failed run is not retried by the scheduler. The next tick runs the job again.
- **Target.** An ECS `RunTask` on the cluster. The task definition is the `arn_without_revision` ARN, so the schedule runs the **latest** revision CI registered. The same security group and public subnets as the web service are used, with public IPs.
- **Command.** `containerOverrides` sets the container `app` command to `["bun", "run", "job", "deliver-alerts"]`.
- **Permissions.** The scheduler role may run tasks on this cluster only, pass the execution and task roles to ECS, and use the app KMS key.

Inside the container, `bun run job deliver-alerts` goes through [`scripts/job.ts`](../../scripts/job.ts), which validates the name against `^[a-z0-9-]+$`, imports `jobs/deliver-alerts.ts` and prints the JSON result. That file calls `deliverOutbox(await appDb(), appSenders(), currentTime())` ([deliver-alerts.ts](../../jobs/deliver-alerts.ts)).

`deliverOutbox` in [`lib/alerts/outbox.ts`](../../lib/alerts/outbox.ts) is what makes re-running safe. It loads up to 200 rows with status `queued` and sends them one at a time. A successful send marks the row `sent`. A failed send marks it `failed`. Messages for followers who have stopped are marked `failed` without sending. During Pacific quiet hours (9 pm to 7 am), only messages about a game on the current day go out; the rest wait. The job returns counts of sent, failed and waiting. The Schedule sync page explains that overlapping runs have no row lock, so the same message could be selected twice.

Operationally, the scheduler and the job depend on several things being in place: the sender environment variables described above, the RDS secret, and a sender for each channel. A queued text is reported as waiting while no SMS sender is configured.

Migrations are not scheduled. They run as a one-off ECS task from the `app_subnets` and `app_security_group` outputs, using `bun run db:migrate` ([outputs.tf](../../infra/modules/athletics/outputs.tf), [infra/README.md](../../infra/README.md)).

## Database

[`database.tf`](../../infra/modules/athletics/database.tf) defines a PostgreSQL 17 RDS instance:

- `db.t4g.small` by default, gp3 storage starting at 20 GiB and growing up to five times that, encrypted, not publicly accessible, in the private subnets.
- The parameter group forces SSL (`rds.force_ssl = 1`) and logs statements over one second.
- The master password is managed by RDS in Secrets Manager (`manage_master_user_password`), so it is not in Terraform state. The task reads it through `DATABASE_SECRET_ARN`, and [`lib/db/postgres.ts`](../../lib/db/postgres.ts) fetches it when a connection opens and caches it for a minute.
- Backups are kept for 14 days, deletion protection is on, `prevent_destroy` is set, and a final snapshot is taken on destroy. Performance Insights uses the app KMS key, and enhanced monitoring samples every 60 seconds.

## Storage and photos

[`storage.tf`](../../infra/modules/athletics/storage.tf) defines two buckets, both private, versioned, owned by the bucket owner and with public access blocked:

- `photos` (`prevent_destroy`) holds photo files. It is encrypted with the app KMS key and has a bucket policy that denies non-TLS requests. Old versions expire after 30 days. The app serves photos through its own media route, not directly from S3. The task role may get, put and delete objects, list the bucket and use the KMS key.
- `logs` holds ALB access logs and S3 server access logs for the photo bucket. It uses SSE-S3 because load balancer access logs do not support KMS. Logs expire after `log_retention_days`.

## KMS

[`kms.tf`](../../infra/modules/athletics/kms.tf) defines one customer-managed key, `alias/psd-athletics-prod`, with yearly automatic rotation and a 30-day deletion window. Its key policy gives account administration to the account root, so IAM decides who uses the key. It also lets CloudWatch Logs use the key for log groups in this app's name.

The key encrypts the app log groups, the WAF log group, the ECR repository, the app secrets, the photo bucket, Performance Insights, the scheduler schedule and the VPC flow logs. Some resources do not use it: the alarm SNS topic uses the AWS-managed `alias/aws/sns` key, and the logs bucket uses SSE-S3. The Terraform state bucket has its own key in `bootstrap/`.

## Secrets

[`secrets.tf`](../../infra/modules/athletics/secrets.tf) creates four Secrets Manager secrets, each encrypted with the app key and with a 7-day recovery window:

- `BETTER_AUTH_SECRET`, a signing secret of 32 bytes or more.
- `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`, the OAuth credentials for psd401.net sign-in.
- `ALERTS_SECRET`, which signs alert stop links.

Terraform creates these secrets **empty**. Values are set by an administrator outside Terraform, so they never enter Terraform state. The `app_secret_names` output lists the names. Automatic rotation is deliberately off, with the reason given in the Terraform comment: rotating the auth secret would sign everyone out. The execution role may read these secrets and decrypt them with the app key, and ECS injects them into the container as environment variables.

`lib/alerts/follow.ts` uses `ALERTS_SECRET`, falling back to `BETTER_AUTH_SECRET`, and throws in production when neither is set. The Google values are read in `lib/auth/server.ts`.

## IAM roles

The module separates roles by purpose. Every role takes `var.permissions_boundary_arn` when it is set.

- **Execution role.** Pulls the image, writes logs, reads the four app secrets and decrypts with the app key.
- **Task role.** What the running app may do: read and write photos, send email through SES, send texts through End User Messaging when enabled, and read the RDS master secret.
- **Scheduler role.** Runs the app task definition on this cluster and passes the execution and task roles.
- **Deploy role.** Used by GitHub Actions; see the CI section below.
- **Flow-log and RDS-monitoring roles.** Used by the VPC flow logs and RDS enhanced monitoring.

The execution and task roles are assumed only by `ecs-tasks.amazonaws.com` in this account. The scheduler role is assumed only by `scheduler.amazonaws.com`, with the same account condition.

## Email (SES)

[`email.tf`](../../infra/modules/athletics/email.tf) defines an SESv2 domain identity for `var.domain_name` and a configuration set named `psd-athletics-prod-alerts`. The configuration set requires TLS for delivery, enables reputation metrics, and suppresses addresses that bounce or complain. The task role may call `ses:SendEmail` on the identity and configuration set.

The sender for alerts is [`lib/alerts/ses-sender.ts`](../../lib/alerts/ses-sender.ts). It is used when `ALERTS_EMAIL=ses` and `ALERTS_EMAIL_FROM` are set, as they are in the task. When the Route 53 zone is set, [`dns.tf`](../../infra/modules/athletics/dns.tf) creates the three DKIM CNAME records in that zone. The SES account needs production access to send to arbitrary addresses. `infra/README.md` lists that as a manual check on the shared account.

## Texts (End User Messaging)

[`sms.tf`](../../infra/modules/athletics/sms.tf) creates texting **only when** `sms_origination_identity_arn` is set. The pool belongs to psd-eoc, which shares it. `envs/prod` requires the variable, and a null value leaves texting off; the repository does not record the value itself. This module creates only its own configuration set, `psd-athletics-prod-alerts`, so athletics delivery events stay separate. The opt-out list and STOP and HELP replies stay with psd-eoc's pool.

When enabled, the task gets `sms-voice:SendTextMessage` on the shared identity and the athletics configuration set, and the container sets `ALERTS_SMS=eum`, `SMS_POOL_ARN` and `SMS_CONFIGURATION_SET`. The sender is [`lib/alerts/eum-sender.ts`](../../lib/alerts/eum-sender.ts). When it is not enabled, the app has no SMS sender, and queued texts wait.

## WAF

[`waf.tf`](../../infra/modules/athletics/waf.tf) defines a regional web ACL attached to the ALB. The default action is allow, and three rules run in order:

1. `AWSManagedRulesCommonRuleSet`, with `SizeRestrictions_BODY` set to count rather than block, because photo uploads are larger than the rule's 8 KB limit.
2. `AWSManagedRulesKnownBadInputsRuleSet`.
3. A rate-based rule that blocks any single IP address that exceeds 1,000 requests within WAF's evaluation window.

Each rule has CloudWatch metrics and sampled requests. Logging goes to a log group named `aws-waf-logs-psd-athletics-prod`, which is required by WAF, and that group is encrypted and retained for `log_retention_days`. The `cookie` and `authorization` headers are redacted from the logs.

## Monitoring

[`monitoring.tf`](../../infra/modules/athletics/monitoring.tf) defines one SNS topic, `psd-athletics-prod-alarms`, and four CloudWatch alarms that send to it and to `ok_actions`:

| Alarm | Condition |
|---|---|
| `site-5xx` | `HTTPCode_Target_5XX_Count` sum above 10 in a 5-minute period. |
| `unhealthy-tasks` | `UnHealthyHostCount` above 0 on the app target group. |
| `db-cpu` | RDS `CPUUtilization` average above 80% for a 5-minute period. |
| `db-storage` | RDS `FreeStorageSpace` minimum below 2 GiB. |

Alarm email goes to `alarm_email` through an SNS email subscription, which is created only when the variable is set. The ECS cluster has Container Insights enabled. Application logs, WAF logs and flow logs are kept for `log_retention_days`, which `envs/prod` sets to 365 days.

## Deploys and the CI role

The deploy role in [`ci.tf`](../../infra/modules/athletics/ci.tf) is what GitHub Actions assumes through OIDC. Its trust policy requires the token subject `repo:psd401/psd-athletics:environment:production`, so only the protected `production` environment job can assume it, not a branch or a pull request. It can:

- Push image layers to the app ECR repository and read image manifests.
- Register and describe ECS task definitions.
- Update and describe the app service.
- Run one-off tasks on the cluster, watch tasks, and pass the execution and task roles to ECS tasks.

The role has no Terraform state access and no permission to change this infrastructure. `infra/README.md` says the org's reusable deploy workflow lives in `PSD401/.github`, and that this repo cannot add CI logic. The deploy steps are described in [CI and workflow](ci-and-workflow.md).

## Terraform change control

The owner go-ahead rule is stated in `AGENTS.md`: "Never apply Terraform or provision anything without the owner's go-ahead," and "Never run `terraform apply` locally." Anyone working on `infra/` must follow this.

In practice:

- Do not run `terraform apply`, for the bootstrap root or for `envs/prod`, and do not recommend it as a next step. Changes to infrastructure are proposed as code and planned for review. They are applied only after the owner gives a go-ahead.
- `infra/README.md` records that the first apply on 2026-10-09 was done with Hagel approving each plan before its apply. It also says that from now on CI applies through the OIDC role after a human approves the plan. The deploy role in `ci.tf` does not include Terraform permissions, so that CI apply path is not visible in this repository. Treat the owner's approval as required for any apply.
- The first-apply steps in `infra/README.md` are a historical record of how the environment was created, not a runbook. The state bucket was created once by an administrator with local state, and the secret values are set by hand.
- Repository checks on the Terraform code are `terraform fmt`, `terraform validate`, `tflint` with the AWS ruleset, and Checkov. The README reports that all of them were clean on 2026-10-09. The org's reusable IaC workflow does not exist yet, so CI does not run these checks.

## Failure modes and operational notes

- **Unhealthy tasks** are replaced only by the ALB and ECS health checks, and the `unhealthy-tasks` alarm fires. The health route checks nothing beyond the process, so a database outage shows up in the database alarms and in 5xx counts, not in task health.
- **A failed deploy** rolls back through the ECS circuit breaker, since rollback is enabled.
- **A missed scheduler run** is not retried. The outbox is not lost, because unsent rows remain `queued` for the next run.
- **Secrets not yet set.** Terraform creates the four app secrets empty, so their values must be set by hand before the app can use them.
- **Texting not enabled** leaves queued texts waiting rather than failing them.
- The `ignore_changes = [task_definition]` setting means Terraform changes to the task definition do not reach the running service until CI registers a revision.

## Tests that cover this layer

- [`app/api/health/route.test.ts`](../../app/api/health/route.test.ts) checks the health route's response, status and no-store header.
- [`lib/alerts/alerts.test.ts`](../../lib/alerts/alerts.test.ts) covers the outbox behavior that the scheduled job relies on.
- [`lib/alerts/ses-sender.test.ts`](../../lib/alerts/ses-sender.test.ts) and [`lib/alerts/eum-sender.test.ts`](../../lib/alerts/eum-sender.test.ts) cover the AWS senders with stand-in clients. `infra/README.md` notes that the real Secrets Manager, S3 and SES calls have not yet been verified against AWS.
- Terraform itself has no unit tests in the repository. Its checks are the fmt, validate, tflint and Checkov runs listed above.

## Related pages

- [Layers and boundaries](../architecture/layers-and-boundaries.md) explains how `jobs/` and `lib/` depend on each other.
- [Schedule sync and alerts](../integrations/schedule-sync-and-alerts.md) describes the alert outbox and its delivery rules.
- [CI and workflow](ci-and-workflow.md) covers how the image is built and deployed.
- [Local development](local-development.md) covers running the job locally with `bun run job deliver-alerts`.
