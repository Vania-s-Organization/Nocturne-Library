# AWS audit (read-only)

Checked with the AWS CLI in CloudShell on 2026-11-29 (ap-south-1). Only names, settings and IDs of resources are listed. No parameter values, secrets or account IDs are written here (the repository is public).

Result: **every required item is in place.** Notes at the end list small gaps that do not break a requirement.

## Network

| Item             | Found                                                                                                                                                                                  | Required             | OK  |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- | --- |
| VPC              | `vpc-0517b8573f3eccc50`, `10.20.0.0/16`                                                                                                                                                | 10.20.0.0/16         | Yes |
| Public subnets   | `nocturne-public-a` 10.20.0.0/24 (ap-south-1a), `nocturne-public-b` 10.20.1.0/24 (ap-south-1b)                                                                                         | 2 AZs                | Yes |
| Private subnets  | `nocturne-private-app-a` 10.20.10.0/24 (ap-south-1a), `nocturne-private-app-b` 10.20.11.0/24 (ap-south-1b); no public IPs on launch                                                    | 2 AZs                | Yes |
| Internet gateway | `igw-02df5bf1b1c9f317b` attached                                                                                                                                                       | Yes                  | Yes |
| NAT gateway      | `nat-0f91c5e45a74637cf`, public, in a public subnet, state available                                                                                                                   | Yes                  | Yes |
| Route tables     | `nocturne-rt-public` (2 public subnets): local + `0.0.0.0/0 -> IGW`. `nocturne-rt-private-a` and `-b` (1 subnet each): local + `0.0.0.0/0 -> NAT` + S3 prefix list -> gateway endpoint | Public/private split | Yes |
| VPC endpoint     | `com.amazonaws.ap-south-1.s3`, Gateway, available                                                                                                                                      | Optional             | Yes |

## Security groups

| Group                                      | Inbound rules                                                        | OK  |
| ------------------------------------------ | -------------------------------------------------------------------- | --- |
| `nocturne-sg-alb` (`sg-01784545c04d2704e`) | TCP 80 and 443 from `0.0.0.0/0`                                      | Yes |
| `nocturne-sg-app` (`sg-09a51aeddd37261a3`) | TCP 8080 (web) and TCP 5000 (api) **only from `nocturne-sg-alb`**    | Yes |
| `default` (`sg-0349fa9f991d40797`)         | Self-reference only (AWS default, not used by any Nocturne resource) | Yes |
| Port 22                                    | **No security group in the VPC allows port 22** (`port22_groups=0`)  | Yes |

## Access without SSH

| Item            | Found                                                                                                            | OK  |
| --------------- | ---------------------------------------------------------------------------------------------------------------- | --- |
| Session Manager | Both instances registered with Systems Manager, ping status **Online** (Amazon Linux)                            | Yes |
| Key pair        | Launch template has **no key pair**                                                                              | Yes |
| Instance role   | `nocturne-ec2` with `AmazonSSMManagedInstanceCore` and `CloudWatchAgentServerPolicy` plus a scoped inline policy | Yes |

## Container registry (ECR)

| Repository          | Tag mutability | Scan on push | Encryption | Recent tags                                                            |
| ------------------- | -------------- | ------------ | ---------- | ---------------------------------------------------------------------- |
| `nocturne-frontend` | IMMUTABLE      | true         | AES256     | `sha-c7352cb, v1.0.16`, `sha-c38a5c5, v1.0.15`, `sha-74d5089, v1.0.14` |
| `nocturne-backend`  | IMMUTABLE      | true         | AES256     | `sha-c7352cb, v1.0.16`, `sha-c38a5c5, v1.0.15`, `sha-74d5089, v1.0.14` |

Every image carries both a commit tag (`sha-<short>`) and a semantic version (`v<major>.<minor>.<run>`).

## Compute

| Item               | Found                                                                                                                                                                                    | Required        | OK  |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- | --- |
| Launch template    | `nocturne-lt` v1: `t3.micro`, AMI `resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64`, IMDSv2 **required**, no key pair, instance profile `nocturne-ec2` | Exists          | Yes |
| Auto Scaling group | `nocturne-asg`: min **2**, desired 2, max 4; AZs ap-south-1a and ap-south-1b; health check type **ELB**, grace 900 s; template version `$Default`                                        | Min 2, 2 AZs    | Yes |
| Instances          | `i-0a4f0168768d9bbbf` (ap-south-1a) and `i-092f6e8850c33e756` (ap-south-1b), both InService and Healthy                                                                                  | One per AZ      | Yes |
| Scaling policy     | `nocturne-target-tracking`, TargetTrackingScaling, `ASGAverageCPUUtilization` target **50**                                                                                              | Target tracking | Yes |

## Load balancer

| Item          | Found                                                                                                                               | OK  |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------- | --- |
| ALB           | `nocturne-alb`, internet-facing, application, active, ap-south-1a and ap-south-1b                                                   | Yes |
| Listener      | HTTP 80                                                                                                                             | Yes |
| Path routing  | Priority 10: `/api/*` -> `nocturne-tg-api`. Default: -> `nocturne-tg-web`                                                           | Yes |
| Target groups | `nocturne-tg-api` HTTP 5000 and `nocturne-tg-web` HTTP 8080; health check `/health` every 10 s, healthy 2, unhealthy 2, matcher 200 | Yes |
| Target health | Both instances **healthy** in both target groups                                                                                    | Yes |

## Parameter Store (names and types only)

| Name                                | Type         |
| ----------------------------------- | ------------ |
| `/nocturne/prod/MONGODB_URI`        | SecureString |
| `/nocturne/prod/JWT_SECRET`         | SecureString |
| `/nocturne/prod/CORS_ORIGINS`       | String       |
| `/nocturne/prod/image_tag`          | String       |
| `/nocturne/prod/previous_image_tag` | String       |

The optional `EMAIL_USER`, `EMAIL_PASS` and `GOOGLE_BOOKS_API_KEY` are not set in production, so email and Google Books features are off there.

## IAM roles

| Role           | Trust                                                                                                                                                                                   | Permissions (inline unless noted)                                                                                                                                                                                                                                                                                    | Least privilege |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| `gha-ci`       | GitHub OIDC provider; `aud` = `sts.amazonaws.com`; `sub` like `repo:Vania-s-Organization@<owner-id>/Nocturne-Library@<repo-id>:*`                                                       | ECR auth token; read-only on the two project repositories. No managed policies                                                                                                                                                                                                                                       | Yes             |
| `gha-deploy`   | GitHub OIDC provider; `aud` = `sts.amazonaws.com`; `sub` equals **`repo:Vania-s-Organization@<owner-id>/Nocturne-Library@<repo-id>:environment:production`** (IDs match the repository) | ECR auth token; push and pull on the two project repositories only; get/put only `/nocturne/prod/image_tag` and `previous_image_tag`; start/cancel instance refresh only on `nocturne-asg`; describe calls that have no resource-level support; write compose files to the config bucket prefix. No managed policies | Yes             |
| `nocturne-ec2` | `ec2.amazonaws.com`                                                                                                                                                                     | Managed: `AmazonSSMManagedInstanceCore`, `CloudWatchAgentServerPolicy`. Inline: ECR pull on the two repositories; read `/nocturne/prod/*`; **explicit Deny on parameters outside this app**; read helper scripts and runtime config in the config bucket; read/write Mongo backups prefix                            | Yes             |

## Cost and monitoring

| Item      | Found                                                                                                                                                           | OK              |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Budget    | `nocturne-monthly`, 60 USD per month; alerts at **50 %, 80 %, 100 % actual** and 100 % forecasted, all in state OK                                              | Yes             |
| Dashboard | `nocturne-prod`                                                                                                                                                 | Yes             |
| Alarms    | `nocturne-alb-5xx-rate`, `nocturne-asg-high-cpu`, `nocturne-db-connection-errors`, `nocturne-tg-api-unhealthy-hosts`, `nocturne-tg-web-unhealthy-hosts`; all OK | Yes (5, need 2) |
| SNS       | Topic `nocturne-alerts` with 2 email subscriptions, both **confirmed**                                                                                          | Yes             |
| Logs      | `/nocturne/prod/bootstrap` and `/nocturne/prod/containers`, 14-day retention                                                                                    | Yes             |

## Notes (not failures)

- **No HTTPS listener.** The ALB security group allows 443, but there is only an HTTP 80 listener because no ACM certificate is set (`ACM_CERT_ARN` is empty).
- **One NAT gateway.** Both private subnets route through a single NAT gateway. This keeps cost down. If its AZ fails, instances in the other AZ lose outbound internet, but they keep serving traffic through the ALB.
- **Health-check grace drift.** The live ASG uses 900 s; `infra/config.env` says `ASG_HEALTH_GRACE=120`.
- An extra account-wide budget, "My Zero-Spend Budget", also exists.

## Console pages to screenshot

| ID  | Page                                                                                 | What must be visible                                                             |
| --- | ------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------- |
| A1  | VPC > Your VPCs > `nocturne` > Resource map                                          | 4 subnets across 2 AZs, route tables, IGW, NAT, S3 endpoint                      |
| A1  | VPC > Route tables > `nocturne-rt-private-a` > Routes                                | `0.0.0.0/0 -> nat-...`                                                           |
| SG  | EC2 > Security groups > `nocturne-sg-app` > Inbound rules                            | 8080 and 5000 from `nocturne-sg-alb`, no 22                                      |
| ECR | ECR > Repositories (list) and `nocturne-backend` > Images                            | "Immutable", `sha-*` and `v*` tags                                               |
| C4  | IAM > Roles > `gha-deploy` > Trust relationships                                     | OIDC provider, `aud`, `sub` with `environment:production` (crop the numeric IDs) |
| ASG | EC2 > Auto Scaling groups > `nocturne-asg` > Details and Automatic scaling           | Min 2, 2 AZs, target tracking CPU 50                                             |
| ALB | EC2 > Load balancers > `nocturne-alb` > Listeners and rules; Target groups > Targets | `/api/*` rule, both targets healthy                                              |
| SSM | Systems Manager > Fleet Manager (or Session Manager > Start session)                 | Both instances Online, no SSH                                                    |
| BUD | Billing > Budgets > `nocturne-monthly` > Alerts                                      | 50 / 80 / 100 % thresholds                                                       |
