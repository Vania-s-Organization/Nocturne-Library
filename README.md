# The Cozy Nook – Aesthetic Reading Journal

## Introduction

The Cozy Nook is an aesthetic digital reading journal designed to help readers document their reading experiences, track progress, and capture memorable quotes while maintaining a cozy and visually pleasing interface. The platform allows users to manage their personal reading library, monitor reading sessions, and record emotional connections with books through mood tags.

This web application primarily targets book lovers, students, and casual readers who want a visually appealing and organized way to track their reading journey and maintain motivation to read regularly.

## Tech Stack

| Layer    | Technology                 | Purpose                                                                             |
| -------- | -------------------------- | ----------------------------------------------------------------------------------- |
| Frontend | React 19                   | UI framework                                                                        |
| Frontend | Vite 7                     | Dev server and production build                                                     |
| Frontend | Plain CSS (`src/**/*.css`) | Styling (no CSS framework)                                                          |
| Frontend | Axios                      | HTTP client for the backend API                                                     |
| Backend  | Node.js (>= 22)            | Runtime                                                                             |
| Backend  | Express 5                  | REST API (`/api/*`)                                                                 |
| Backend  | MongoDB + Mongoose 9       | Persistence (users, books, quotes, missives, notifications)                         |
| Backend  | JSON Web Tokens + bcryptjs | Authentication and password hashing                                                 |
| Backend  | Nodemailer                 | Email notifications over SMTP                                                       |
| External | Google Books API           | Book search (called from the backend)                                               |
| External | Spotify embed (iframe)     | Ambient playlist on the reading timer page (embed only; no Spotify API integration) |

## Features

### Core Functionalities

- **Book Search** - Search for books (via Google Books) to add to your library
- **Digital Bookshelf Dashboard** - Visual bookshelf displaying all books as cover images
- **Mood Tagging System** - Assign mood tags (cozy, dark academia, light academia, etc.) to track emotional reading experiences
- **Reading Session Tracker** - Timer interface to track reading duration
- **Quote Collection Module** - Save favorite quotes with page numbers during or after reading sessions
- **Ambient Reading Environment** - Embedded Spotify playlist for background music (a deeper Spotify API integration is planned, not implemented)
- **Automatic Progress Saving** - Auto-saves reading progress when updating current page or stopping timer
- **Quote Gallery** - Browse and revisit all saved quotes from reading journey
- **Missives and Notifications** - Share quotes with people in your reading circle and get notified (in-app and by email)

## Objectives

- Provide a personalized digital reading journal for organized reading activity tracking
- Enhance reading experience through quotes, session tracking, and progress monitoring
- Create an aesthetically pleasing interface that encourages consistent reading habits
- Share quotes with people in your reading circle via the application
- Store and manage reading data efficiently using a database for books, quotes, moods, and progress

## Team

The project is developed by a team of 5.

| Name          | GitHub          | Role / area                                                                          |
| ------------- | --------------- | ------------------------------------------------------------------------------------ |
| Vania Ejaz    | @VE-Vaniya      | App and backend, MongoDB Atlas, containers, secrets rotation, rollback, architecture |
| Ayka Imran    | @aykaimran      | CI pipeline, SonarCloud, Snyk, Dependabot, security findings                         |
| Walija Fatima | @Jee-core       | AWS network and IAM (OIDC), resilience, teardown                                     |
| Maryam Irshad | @maryamirshad04 | Deploy workflow, smoke test, scaling, load and failure tests                         |
| Zahra         | @ZahraAmjad145  | Monitoring, health-check script, ShellCheck, screenshots, final report               |

## Repository Layout

```
.
├── index.html, src/, public/   # React SPA (Vite); served by nginx in the frontend image
├── Dockerfile                  # frontend image (Vite build -> nginx on :8080)
├── nginx/                      # nginx config: SPA, /health, /api/ proxy to the backend
├── backend/                    # Express + Mongoose API (:5000), Dockerfile, Jest tests
├── docker-compose.yml          # local stack: frontend + backend + MongoDB
├── docker-compose.prod.yml     # override used on EC2: ECR images, Atlas, secrets from SSM
├── infra/                      # AWS CLI scripts 00..99, config.env, IAM policies, user data
├── scripts/                    # deploy, rollback, smoke test, health check, Mongo backup/restore
├── loadtest/                   # k6 load tests
├── docs/                       # architecture, deploy guide, runbook, security findings
└── .github/                    # CI, CD and rollback workflows, CODEOWNERS, Dependabot
```

## Run locally

The whole stack (React SPA on nginx, Express API, MongoDB) runs with Docker Compose. You need neither an Atlas account nor Node on the host. Full guide: [docs/LOCAL_DEV.md](docs/LOCAL_DEV.md).

**Prerequisites:** Docker Desktop or Docker Engine with Compose v2.24 or newer (`docker compose version`), and ports 8080 and 5000 free.

```sh
# Optional: only if you want email (password reset, notifications) or a Google Books key.
cp backend/.env.example backend/.env.local
#   edit backend/.env.local and delete every line you don't override;
#   leave MONGODB_URI out to use the compose MongoDB.

docker compose up --build
```

Without `backend/.env.local` the stack still starts: `backend/compose.env` holds non-secret local defaults (compose MongoDB, a dev-only JWT secret, CORS for localhost), and `.env.local` overrides it. All `.env*` files except `.env.example` are git-ignored and kept out of image builds. Start order is enforced by health checks: `mongo` healthy, then `backend` (`GET /health`), then `frontend`.

| What                                     | URL                              |
| ---------------------------------------- | -------------------------------- |
| App (SPA)                                | http://localhost:8080            |
| API through the nginx proxy              | http://localhost:8080/api/...    |
| Backend readiness through the proxy      | http://localhost:8080/api/health |
| Frontend container liveness              | http://localhost:8080/health     |
| API directly (debugging, 127.0.0.1 only) | http://localhost:5000/health     |

Useful commands:

```sh
docker compose exec backend node seed.js   # sample user, book and quote (safe to re-run)
docker compose logs -f backend             # follow API logs
docker compose ps                          # health of each service
docker compose down                        # stop, keep the database volume
docker compose down -v                     # stop and wipe the local database
```

For hot reload, run `npm run dev` (Vite on :5173) on the host and keep the API and database in Docker with `docker compose up mongo backend`, then start Vite with `VITE_API_URL=http://localhost:5000/api npm run dev`.

**Tests and checks** (the same commands the CI jobs run):

```sh
npm ci && npx eslint . --max-warnings=0 && npx prettier --check .   # lint + format
(cd backend && npm ci && npm test)                                 # Jest + coverage, in-memory MongoDB
shellcheck --external-sources scripts/*.sh scripts/lib/*.sh        # shell scripts
```

## Deploy from scratch

Production is **AWS ap-south-1 (Mumbai) + MongoDB Atlas M0 + GitHub Actions CD**. This is the condensed version of [docs/DEPLOY.md](docs/DEPLOY.md); every value comes from [`infra/config.env`](infra/config.env), so the environment can be rebuilt exactly. Plan about one hour the first time.

**1. Tools and an admin session.** AWS CLI v2, bash 4.4 or newer, Docker, git, curl (on Windows use WSL or Git Bash). Use an IAM Identity Center (SSO) admin profile only to build infrastructure; never create IAM user access keys for this project.

```sh
aws configure sso --profile nocturne-admin        # region ap-south-1
export AWS_PROFILE=nocturne-admin AWS_REGION=ap-south-1
aws sso login && aws sts get-caller-identity
```

**2. MongoDB Atlas.** Create an M0 cluster on **AWS / Mumbai (ap-south-1)**, a database user `nocturne-app` with a generated password (no `'` character), and copy the `mongodb+srv://...` connection string with the database name `nocturnelibrary`. Leave Network Access empty for now; never add `0.0.0.0/0`.

**3. Run the infra scripts in order.** Each one is idempotent (safe to re-run) and prints what the next step needs.

| Step | Command                         | Creates                                                                                                                                                                                                                                                                                     | Then                                                                                                |
| ---- | ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| 00   | `./infra/00-bootstrap.sh`       | ECR repos `nocturne-frontend` and `nocturne-backend` (immutable tags, scan on push, lifecycle), SSM parameters under `/nocturne/prod/`, S3 buckets `nocturne-config-<acct>-ap-south-1` and `nocturne-backups-<acct>-ap-south-1`, SNS topic `nocturne-alerts`, AWS Budget `nocturne-monthly` | Needs `BUDGET_EMAIL`. Prompts with hidden input for the secrets. Confirm the SNS subscription email |
| 10   | `./infra/10-network.sh`         | VPC, subnets, internet gateway, NAT gateway with Elastic IP, route tables, S3 gateway endpoint                                                                                                                                                                                              | Add the printed NAT Elastic IP (`/32`) to Atlas Network Access                                      |
| 20   | `./infra/20-iam.sh`             | GitHub OIDC provider, roles `gha-ci`, `gha-deploy`, `nocturne-ec2` and instance profile `nocturne-ec2`                                                                                                                                                                                      | Copy the printed role ARNs and names into the GitHub variables (step 4)                             |
| 30   | `./infra/30-security-groups.sh` | Security groups `nocturne-sg-alb` and `nocturne-sg-app`                                                                                                                                                                                                                                     | –                                                                                                   |
| 40   | `./infra/40-alb.sh`             | ALB `nocturne-alb`, target groups `nocturne-tg-web` and `nocturne-tg-api`, listener and `/api/*` rule; writes `/nocturne/prod/CORS_ORIGINS`                                                                                                                                                 | Set the printed live URL as the GitHub variable `APP_URL`                                           |
| –    | first image push (manual)       | Both images in ECR and `/nocturne/prod/image_tag` set (see below)                                                                                                                                                                                                                           | Instances refuse to start until `image_tag` names images that exist                                 |
| 50   | `./infra/50-compute.sh --wait`  | Uploads the compose files and CloudWatch agent config to the config bucket, launch template `nocturne-lt`, ASG `nocturne-asg`, target tracking policy                                                                                                                                       | Waits until both target groups report 2 healthy targets                                             |
| 60   | `./infra/60-observability.sh`   | Log groups, metric filter, dashboard `nocturne-prod`, 5 alarms to SNS                                                                                                                                                                                                                       | Test an alarm (below)                                                                               |

```sh
export BUDGET_EMAIL=team-alerts@example.com   # receives budget and alarm emails
./infra/00-bootstrap.sh                       # MONGODB_URI, JWT_SECRET (openssl rand -base64 48); EMAIL_USER,
                                              # EMAIL_PASS, GOOGLE_BOOKS_API_KEY are optional (Enter to skip)
./infra/10-network.sh
./infra/20-iam.sh
./infra/30-security-groups.sh
./infra/40-alb.sh                             # with a domain: ACM_CERT_ARN=arn:aws:acm:... ./infra/40-alb.sh --set-cors

# First release by hand (afterwards CD pushes on every merge to main):
ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
REG=$ACCOUNT.dkr.ecr.ap-south-1.amazonaws.com
SHA=sha-$(git rev-parse --short=7 HEAD); VER=v0.1.0
aws ecr get-login-password | docker login --username AWS --password-stdin "$REG"
docker build -t "$REG/nocturne-frontend:$SHA" -t "$REG/nocturne-frontend:$VER" .
docker build -t "$REG/nocturne-backend:$SHA"  -t "$REG/nocturne-backend:$VER"  ./backend
for img in nocturne-frontend nocturne-backend; do
  docker push "$REG/$img:$SHA" && docker push "$REG/$img:$VER"
done
aws ssm put-parameter --name /nocturne/prod/image_tag --type String --overwrite --value "$SHA"

./infra/50-compute.sh --wait
./infra/60-observability.sh
aws cloudwatch set-alarm-state --alarm-name nocturne-alb-5xx-rate --state-value ALARM --state-reason "test"
scripts/smoke-test.sh "http://<alb-dns>"
```

Images are x86_64 (`t3` instances): on Apple Silicon add `--platform linux/amd64` to `docker build`. Tags are immutable, so pushing the same tag twice fails by design. If `50-compute.sh` times out, open an instance with Session Manager and read `/var/log/nocturne-bootstrap.log` (also in the log group `/nocturne/prod/bootstrap`).

**4. GitHub settings** (Settings → Environments, and Settings → Secrets and variables → Actions):

| Kind              | Name                  | Value                                                                       |
| ----------------- | --------------------- | --------------------------------------------------------------------------- |
| Environment       | `production`          | Deployment branches: `main` only. The `gha-deploy` trust policy requires it |
| Variable          | `AWS_REGION`          | `ap-south-1`                                                                |
| Variable          | `AWS_DEPLOY_ROLE_ARN` | `arn:aws:iam::<acct>:role/gha-deploy`                                       |
| Variable          | `AWS_CI_ROLE_ARN`     | `arn:aws:iam::<acct>:role/gha-ci` (only needed if CI ever reads ECR)        |
| Variable          | `ECR_REGISTRY`        | `<acct>.dkr.ecr.ap-south-1.amazonaws.com`                                   |
| Variable          | `ASG_NAME`            | `nocturne-asg`                                                              |
| Variable          | `CONFIG_BUCKET`       | `nocturne-config-<acct>-ap-south-1`                                         |
| Variable          | `APP_URL`             | `http://<alb-dns>` (printed by `40-alb.sh`; used by the smoke test)         |
| Secret            | `SONAR_TOKEN`         | SonarCloud token (also add it under Dependabot secrets)                     |
| Secret            | `SNYK_TOKEN`          | Snyk token (also add it under Dependabot secrets)                           |
| Branch protection | `main`                | PR with 1 approval, all CI checks required, no force pushes                 |

There are **no AWS keys** in GitHub: the workflows get short-lived credentials through OIDC.

**5. First CD run.** Merge a pull request into `main`. `cd.yml` re-runs CI stages 2–10, then the `deploy` job assumes `gha-deploy` through OIDC, builds and Trivy-scans both images, pushes `sha-<short>` and `v<major>.<minor>.<run>` to ECR, runs `scripts/deploy.sh` (copies `image_tag` to `previous_image_tag`, sets the new tag, re-uploads the compose files and starts a rolling ASG instance refresh), then `scripts/smoke-test.sh "$APP_URL"`. If the deploy or the smoke test fails it runs `scripts/rollback.sh` with the previous tag and fails the job. The manual `rollback.yml` workflow (input `image_tag`) rolls back to any tag still in ECR.

Manual operations with the same scripts:

```sh
scripts/deploy.sh v0.2.0            # deploy a specific tag
scripts/rollback.sh                 # back to previous_image_tag
scripts/deploy.sh --refresh-only    # roll the instances without changing the tag (e.g. after rotating a secret)
./infra/00-bootstrap.sh --rotate JWT_SECRET   # change one secret in SSM, then refresh
```

## Tear down

> **Warning:** the live stack must stay up until grading is complete. Do not run `90-pause.sh` or `99-teardown.sh` before then.

| Command                              | Removes                                                                                                                                                                                                                                                        | Keeps                                                                                                               |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `./infra/90-pause.sh pause`          | Scales the ASG to 0 (instances terminate) and deletes the NAT gateway                                                                                                                                                                                          | Everything else, including the ALB (about 0.6 USD/day) and the NAT Elastic IP, so the Atlas access list stays valid |
| `./infra/90-pause.sh resume`         | Nothing: recreates the NAT gateway with the same Elastic IP and scales the ASG back to 2/2/4 (healthy in about 5 minutes)                                                                                                                                      | –                                                                                                                   |
| `./infra/99-teardown.sh --yes`       | In reverse order: alarms, dashboard, metric filter, ASG and instances, launch template, ALB, target groups, security groups, S3 endpoint, NAT gateway, Elastic IP, route tables, internet gateway, subnets, VPC, IAM roles, instance profile and OIDC provider | ECR images, SSM parameters (secrets), S3 buckets, log groups, SNS topic, budget                                     |
| `./infra/99-teardown.sh --yes --all` | Everything above plus ECR repositories and images, SSM parameters, S3 buckets (config and Mongo backups), log groups, SNS topic and the budget. Irreversible                                                                                                   | Nothing                                                                                                             |
| add `--keep-eip` to `99-teardown.sh` | –                                                                                                                                                                                                                                                              | The NAT Elastic IP (billed while unattached, about 3.6 USD/month)                                                   |

After a full teardown, remove the NAT Elastic IP from the Atlas access list (or delete the Atlas cluster) and delete the GitHub variables. To rebuild later, run the scripts again from step 3.

## Infrastructure

All values below are the defaults in [`infra/config.env`](infra/config.env), applied by the `infra/*.sh` scripts. Every resource is tagged `Project=nocturne`, `Environment=prod`. Design and justification: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md). Diagram:

![Architecture diagram](docs/diagram.png)

### Network (`10-network.sh`)

Region **ap-south-1**, VPC `nocturne-vpc` **10.20.0.0/16** with DNS support and DNS hostnames on. No subnet auto-assigns public IPs; only the ALB and the NAT gateway live in the public subnets.

| Subnet                   | AZ          | CIDR          | Route table             | Contents                    |
| ------------------------ | ----------- | ------------- | ----------------------- | --------------------------- |
| `nocturne-public-a`      | ap-south-1a | 10.20.0.0/24  | `nocturne-rt-public`    | ALB node, NAT gateway + EIP |
| `nocturne-public-b`      | ap-south-1b | 10.20.1.0/24  | `nocturne-rt-public`    | ALB node                    |
| `nocturne-private-app-a` | ap-south-1a | 10.20.10.0/24 | `nocturne-rt-private-a` | EC2 instances of the ASG    |
| `nocturne-private-app-b` | ap-south-1b | 10.20.11.0/24 | `nocturne-rt-private-b` | EC2 instances of the ASG    |

| Route table             | Routes                                                                                            |
| ----------------------- | ------------------------------------------------------------------------------------------------- |
| `nocturne-rt-public`    | 10.20.0.0/16 local; 0.0.0.0/0 → internet gateway `nocturne-igw`                                   |
| `nocturne-rt-private-a` | 10.20.0.0/16 local; 0.0.0.0/0 → NAT gateway `nocturne-nat-a`; S3 prefix list → `nocturne-vpce-s3` |
| `nocturne-rt-private-b` | 10.20.0.0/16 local; 0.0.0.0/0 → the same `nocturne-nat-a`; S3 prefix list → `nocturne-vpce-s3`    |

- **Internet gateway** `nocturne-igw`, attached to the VPC.
- **NAT gateway** `nocturne-nat-a` in public-a with Elastic IP `nocturne-nat-a-eip`. It is the only egress for the instances, so its EIP is the only address in the Atlas access list. One NAT for both AZs is a cost trade-off: a whole-AZ outage of ap-south-1a is not covered (instance failure is).
- **S3 gateway endpoint** `nocturne-vpce-s3` (free) on both private route tables: config downloads, backups and ECR image layers do not go through the NAT.
- NACLs stay at the default allow-all; the security groups enforce the rules.

### Security groups (`30-security-groups.sh`)

| Security group    | Inbound                                       | Outbound                                                                                    |
| ----------------- | --------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `nocturne-sg-alb` | TCP 80 and 443 from 0.0.0.0/0                 | TCP 8080 and 5000 to `nocturne-sg-app` only (default allow-all egress removed)              |
| `nocturne-sg-app` | TCP 8080 and 5000 from `nocturne-sg-alb` only | TCP 443 (AWS APIs, ECR, S3, Google Books), TCP 27017 (MongoDB Atlas), TCP 465 (Gmail SMTPS) |

There is **no port 22** anywhere; the script fails if someone opens it on the app group. Shell access is through **SSM Session Manager**.

### Load balancer (`40-alb.sh`)

Internet-facing ALB `nocturne-alb` in public-a and public-b, security group `nocturne-sg-alb`, invalid header fields dropped, idle timeout 60 s.

| Listener / rule                            | Action                                                                                              |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------- |
| HTTP :80, rule priority 10                 | Path `/api/*` → `nocturne-tg-api`                                                                   |
| HTTP :80, default                          | → `nocturne-tg-web`                                                                                 |
| HTTPS :443 (only if `ACM_CERT_ARN` is set) | Same rules with TLS policy `ELBSecurityPolicy-TLS13-1-2-2021-06`; :80 then redirects (301) to HTTPS |

Without `ACM_CERT_ARN` the ALB serves HTTP only on its AWS DNS name.

| Target group      | Port      | Serves                        | Health check                                                           |
| ----------------- | --------- | ----------------------------- | ---------------------------------------------------------------------- |
| `nocturne-tg-web` | HTTP 8080 | nginx with the SPA (frontend) | `GET /health`, matcher 200                                             |
| `nocturne-tg-api` | HTTP 5000 | Express API (backend)         | `GET /health` (liveness only, never the database-backed `/api/health`) |

Both target groups: instance targets, interval 10 s, timeout 5 s, healthy and unhealthy thresholds 2, deregistration delay 30 s, no stickiness (auth is a stateless JWT). The ALB forwards `/api/*` with the path unchanged, exactly like the nginx `/api/` proxy used locally, so the browser always calls the same origin.

### Launch template `nocturne-lt` (`50-compute.sh`)

| Setting          | Value                                                                                                                         |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| AMI              | `resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64` (latest Amazon Linux 2023 at each launch) |
| Instance type    | `t3.micro`, standard CPU credits                                                                                              |
| Metadata         | IMDSv2 required, hop limit 1 (containers cannot reach the instance credentials)                                               |
| Storage          | 8 GiB gp3 root volume, encrypted, deleted on termination                                                                      |
| Key pair         | None (Session Manager instead of SSH)                                                                                         |
| Security group   | `nocturne-sg-app`                                                                                                             |
| Instance profile | `nocturne-ec2`                                                                                                                |
| User data        | Rendered from [`infra/user-data.sh`](infra/user-data.sh); contains no secrets                                                 |

User data at boot: installs Docker, the Docker Compose plugin (pinned, sha256-verified) and the CloudWatch agent; downloads `docker-compose.yml` and `docker-compose.prod.yml` from the config bucket through the S3 endpoint; starts the CloudWatch agent; reads every `/nocturne/prod/*` parameter (SecureStrings decrypted) into `/opt/nocturne/.env` (root only, mode 0600); logs in to ECR, pulls the images for `/nocturne/prod/image_tag`, runs `docker compose up -d` and waits for `:8080/health` and `:5000/health`. A new template version is created only when the rendered data changes.

### Auto Scaling Group `nocturne-asg` (`50-compute.sh`)

| Setting          | Value                                                                                                                              |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Subnets          | `nocturne-private-app-a` (ap-south-1a) and `nocturne-private-app-b` (ap-south-1b)                                                  |
| Capacity         | min 2, desired 2, max 4                                                                                                            |
| Target groups    | `nocturne-tg-web` and `nocturne-tg-api`                                                                                            |
| Health check     | Type ELB, grace period 900 s on the live ASG (`ASG_HEALTH_GRACE=120` in `infra/config.env`; align before a rebuild)                |
| Instance warm-up | 120 s (default instance warm-up)                                                                                                   |
| Scaling policy   | `nocturne-target-tracking`: target tracking on average CPU 50% (`SCALING_METRIC=requests` switches to 500 ALB requests per target) |
| Instance refresh | Used by every deploy: Rolling, MinHealthyPercentage 50, InstanceWarmup 120 s                                                       |
| Metrics          | Group metrics every minute                                                                                                         |

### IAM (`20-iam.sh`, policies in [`infra/policies/`](infra/policies/))

| Role                                     | Trusted by                                                                             | Can do                                                                                                                                                                                             |
| ---------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `gha-deploy`                             | GitHub OIDC, only jobs in the `production` environment (deployments limited to `main`) | Push to the two ECR repos, read/write `image_tag` and `previous_image_tag`, start an instance refresh on `nocturne-asg`, upload compose files to the config bucket, describe ASG and target health |
| `gha-ci`                                 | GitHub OIDC, any branch of the repository                                              | ECR read-only on the two repos. Not used by `ci.yml` today                                                                                                                                         |
| `nocturne-ec2` (role + instance profile) | EC2                                                                                    | ECR pull, read `/nocturne/prod/*`, read the config bucket, read/write Mongo backups, `AmazonSSMManagedInstanceCore`, `CloudWatchAgentServerPolicy`                                                 |

The OIDC provider is `token.actions.githubusercontent.com` with audience `sts.amazonaws.com`. There are no long-lived AWS keys.

### Secrets: SSM Parameter Store `/nocturne/prod/`

| Parameter                                          | Type         | Written by                         |
| -------------------------------------------------- | ------------ | ---------------------------------- |
| `MONGODB_URI`, `JWT_SECRET`                        | SecureString | `00-bootstrap.sh` (required)       |
| `EMAIL_USER`, `EMAIL_PASS`, `GOOGLE_BOOKS_API_KEY` | SecureString | `00-bootstrap.sh` (optional)       |
| `CORS_ORIGINS`                                     | String       | `40-alb.sh`                        |
| `image_tag`, `previous_image_tag`                  | String       | `00-bootstrap.sh`, then CD/scripts |

Values are entered at a hidden prompt and go straight to SSM; they are never in the repository, the images, the AMI or the launch template. GitHub holds only `SONAR_TOKEN` and `SNYK_TOKEN`.

### Container registry and storage (`00-bootstrap.sh`)

- **ECR** `nocturne-frontend` and `nocturne-backend`: tag immutability on, scan on push, AES256; lifecycle expires untagged images after 3 days and keeps the newest 20. Images are tagged `sha-<short commit>` and `v<major>.<minor>.<run>`.
- **S3** `nocturne-config-<acct>-ap-south-1` (versioned; compose files, CloudWatch agent config, helper scripts) and `nocturne-backups-<acct>-ap-south-1` (Mongo backups under `mongo/`, expire after 30 days). Both block public access, use SSE-S3 and allow TLS only.

### Monitoring (`60-observability.sh`)

| Item         | Value                                                                                                                                                                                                      |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Logs         | `/nocturne/prod/containers` (Docker logs, one stream per instance) and `/nocturne/prod/bootstrap` (user data, cloud-init); 14-day retention                                                                |
| Metrics      | ALB and target group metrics, ASG CPU, CloudWatch agent memory/swap/disk (`CWAgent`), `Nocturne/DbConnectionErrors` from a log metric filter                                                               |
| Dashboard    | `nocturne-prod`: request rate, 4xx/5xx and 5xx %, latency p50/p95/p99, healthy/unhealthy hosts, ASG instances, CPU, memory, DB errors, alarms                                                              |
| Alarms       | `nocturne-alb-5xx-rate` (> 5% of requests), `nocturne-tg-web-unhealthy-hosts` and `nocturne-tg-api-unhealthy-hosts` (> 0), `nocturne-asg-high-cpu` (> 80%), `nocturne-db-connection-errors` (≥ 5 in 5 min) |
| Notification | SNS topic `nocturne-alerts` → email, on ALARM and OK                                                                                                                                                       |
| Cost         | AWS Budget `nocturne-monthly`: 60 USD/month, emails at 50/80/100% actual and 100% forecast                                                                                                                 |

Day-2 operations and failure drills: [docs/RUNBOOK.md](docs/RUNBOOK.md).

## Branching Strategy

We use **trunk-based development**.

- **`main` is the trunk** and is protected: no direct pushes, no force pushes.
- All work happens on **short-lived branches** (aim for less than a few days) cut from `main`:
  - `feature/<short-description>` – new functionality
  - `fix/<short-description>` – bug fixes
  - `chore/<short-description>` – tooling, dependencies, maintenance
  - `docs/<short-description>` – documentation only

  Use lowercase kebab-case, optionally prefixed with an issue number, e.g. `feature/42-quote-sharing`.

- Changes reach `main` only through a **pull request** that has:
  - at least **1 approving review** from another group member (CODEOWNERS are requested automatically), and
  - **all CI checks green**.
- PRs are **squash-merged**; the squash commit title must follow the commit convention below. Delete the branch after merging.
- **Commit messages** follow [Conventional Commits](https://www.conventionalcommits.org/): `<type>(<optional scope>): <summary>`, where type is one of `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `ci`, `build`, `perf`. Examples:
  - `feat(timer): auto-save progress when the timer stops`
  - `fix(backend): reject expired JWTs`
  - `ci: add npm audit job`

## Contributing Workflow

1. Pick or open an issue describing the change.
2. Update your local trunk: `git switch main && git pull`.
3. Create a branch: `git switch -c feature/<short-description>`.
4. Make small, focused commits using Conventional Commits.
5. Run checks locally before pushing:
   - `npm ci && npm run lint && npx prettier --check . && npm run build` (frontend, formatting)
   - `cd backend && npm ci && npm test` (backend tests with coverage)
6. Push the branch and open a pull request against `main`, filling in the PR template (link the issue, tick the checklist).
7. Address review feedback; keep the branch up to date with `main` (rebase or merge).
8. Once approved and CI is green, squash-merge and delete the branch.

Never commit secrets (`.env` files, API keys, SMTP credentials). Use `backend/.env.example` as the template for local configuration.
