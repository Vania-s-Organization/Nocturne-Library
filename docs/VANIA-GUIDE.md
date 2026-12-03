# Vania's guide: tasks, ideal workflow, tech stack

Plain words. Everything here comes from the project plan, the git history and `Group8.pdf`.

## 1. Vania's tasks (from the plan, only hers)

**Days 1-2 (her solo block)**

- **App:** fix the audit bugs (token loss, notification permission check, book update, delete). Add `/health` endpoints. Move the API address into config.
- **Database:** create a new MongoDB Atlas cluster and connect the app to it.
- **Security:** rotate every leaked secret. Scrub `.env` from git history. Add `.env.example`.
- **Containers:** multi-stage Dockerfiles for frontend and backend (pinned base image, non-root user). `.dockerignore` files. `docker compose up` works locally.
- **Repo:** CODEOWNERS. Branching strategy in the README. `npm audit fix` and dependency updates.
- **Architecture:** a one-page plan (address ranges, subnets, load-balancer routing, IAM roles) so Walija can build from it.

**Days 3-4 (shared block, her part is "lastly")**

- ECR with tag immutability.
- Parameter Store for secrets.
- Launch template.
- Auto Scaling Group, minimum 2.
- ALB with health checks.
- Session Manager instead of SSH.
- AWS budget alert.

**Days 8-9**

- Automatic rollback to the previous image when the smoke test fails.
- A manual rollback workflow that takes an image tag as input.
- Demo: a commit going live, then a rollback.

**Days 13-14**

- Write the findings report. Review the final PDF.
- Everyone: add your row to the contribution table, push one change through the pipeline live, explain one area you did not build.

## 2. Ideal workflow, step by step

Each step: what to do, then how to know it is done.

1. **Read the brief and write the plan first.**
   - Make `docs/ARCHITECTURE.md`: region, CIDRs, subnets, ALB routing, security groups, IAM roles, secrets, deploy flow.
   - Done when: Walija can build the network and roles from it alone.
2. **Fix the app.**
   - Fix the audit bugs. Add `/health` (liveness) and `/api/health` (readiness, checks the database). Put the API address in `VITE_API_URL`.
   - Done when: Jest tests pass, including update and delete ownership tests.
3. **Create the Atlas cluster.**
   - New cluster, a database user, `MONGODB_URI` in the environment only.
   - Done when: `/api/health` says `db: connected`.
4. **Clean up secrets (before anything is public).**
   - Purge `.env` from history, add `.env*` to `.gitignore` and `.dockerignore`, add `.env.example`.
   - **Rotate** every secret that was ever in git (Atlas password, JWT secret, Gmail app password, API key).
   - Done when: Gitleaks passes on the full history, and the old values no longer work.
5. **Containerise.**
   - Multi-stage Dockerfiles, pinned base images (with digest), non-root user, `.dockerignore`, `HEALTHCHECK`.
   - `docker-compose.yml` for local, `docker-compose.prod.yml` for the cloud instances.
   - Done when: `docker compose up` runs the whole stack with one command.
6. **Repo hygiene.**
   - Branching strategy in the README, `CODEOWNERS`, PR template, Dependabot, `npm audit fix`.
   - Done when: every change goes through a PR with a reviewer.
7. **Write the AWS setup as idempotent scripts** (`infra/00` to `60`, plus `config.env`).
   - ECR (immutable tags), SSM Parameter Store, launch template, ASG (min 2, two AZs, CPU target tracking), ALB with health checks, Session Manager, budget alert.
   - The account owner (Walija) runs them. Re-running must be safe.
   - Done when: the ALB URL serves the app and `/api/*` goes to the API.
8. **Write the deploy and rollback logic.**
   - `scripts/deploy.sh`, `rollback.sh`, `smoke-test.sh`. Workflows `cd.yml` (build, scan, push, rolling refresh, smoke test, automatic rollback) and `rollback.yml` (manual, takes an image tag).
   - Done when: a merge to `main` deploys by itself.
9. **Prove it with demos and screenshots.**
   - A commit going live, an automatic rollback (make the smoke test fail on purpose), a manual rollback.
   - Done when: each one has a screenshot and a run link.
10. **Findings report and final review.**
    - One page: what we learned, main problems and fixes, post-incident note, member table with roll numbers.
    - Read the whole PDF against the brief before submitting.
11. **Everyone's tasks.** Contribution row, one live change through the pipeline, one area explained.

## 3. What actually happened (from git)

- **Mar-Apr 2026:** built the first app (timer, quotes, library, explore, backend).
- **Jun 2026:** README.
- **13 Nov 2026 (the big day):**
  - audit fixes, health endpoints, API address in config, container files;
  - README, branching strategy, CODEOWNERS, Dependabot, PR template;
  - ESLint and Prettier, scanner configs, the CI pipeline (stages 2-10), the CD workflow with automatic and manual rollback, `SECURITY.md`;
  - infra scripts and deploy scripts, k6 load tests, the architecture plan, Jest tests, the redesigned UI.
- **14-15 Nov:** Hadolint and Trivy fixes, strict mode in scripts.
- **27 Nov onward:** repo moved to the organization, OIDC subject and Sonar re-link, docs, findings, requirements checklist. Walija ran the AWS setup and the demos.

## 4. Tech stack Vania worked on

- **Frontend:** React 19, Vite, Axios, ESLint 9, Prettier.
- **Backend:** Node.js 22+, Express 5, Mongoose 9, JWT, bcryptjs, Nodemailer (Gmail), express-rate-limit, CORS.
- **Database:** MongoDB Atlas.
- **Tests:** Jest, Supertest, mongodb-memory-server, k6 (load tests).
- **Containers:** Docker (multi-stage, Alpine, non-root), Docker Compose, nginx (unprivileged).
- **CI/CD:** GitHub Actions, OIDC to AWS, Dependabot.
- **Security tools:** Gitleaks, Hadolint, SonarCloud, Snyk, Trivy, ShellCheck.
- **Scripting:** Bash with `set -euo pipefail`, AWS CLI.
- **AWS:** VPC, ALB, Auto Scaling, EC2, ECR, SSM Parameter Store and Session Manager, IAM, CloudWatch, SNS, S3, Budgets.
- **Docs:** Markdown, Mermaid diagrams.

## 5. What `Group8.pdf` contains

- **Page 1:** members, roll numbers, links (repo, live app, health, pipelines).
- **Page 2:** architecture diagram.
- **Pages 3-4:** CI runs with every stage as a separate job, CI on a branch push, the vulnerable PR #36 blocked.
- **Pages 5-6:** a commit deployed automatically (D1), manual rollback (R2), automatic rollback (R1), the OIDC trust policy (C4).
- **Pages 7-9:** VPC across two AZs, security group (no port 22), ECR with immutable tags, ALB routing, target health, Session Manager, budget.
- **Pages 10-13:** self-healing, scale-out and scale-in under k6, dashboard, alarm and SNS email, root cause in the logs.
- **Page 14:** one-page findings report with the member table.

**Missing from the original, now added (pages 4a and 4b of the updated copy):** branch protection settings for `main` (screenshot C2), and the Snyk log showing the lodash finding behind the blocked PR.

## 6. Gaps against the ideal

- **Rotation of leaked secrets was skipped.** The report calls it an accepted risk. Ideal: rotate.
- **Frontend has no unit tests.** Any frontend change adds uncovered "new code" and can trip SonarCloud's coverage gate on `main`.
- **Notification permission check:** the code has no browser permission call, so the audit fix is not confirmed.
- **AWS steps** (ECR, SSM, launch template, ASG, ALB, Session Manager, budget) were written as scripts by Vania and run by Walija, because Walija owns the AWS account.
- **Demos** (commit going live, rollbacks) were run by Walija, not Vania.
- **Findings report** was finalized by Walija. Vania's job is to review the final PDF.
- **Open small items:** Dependabot PRs #22, #46, #47; Zahra's GitHub noreply email.
