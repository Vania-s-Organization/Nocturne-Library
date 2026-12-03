# Maryam's guide: tasks, ideal workflow, tech stack

Plain words. Everything here comes from the project plan, the git history and `Group8.pdf`.

## 1. Maryam's tasks (from the plan, only hers)

**Days 5-7: Delivery**

- On merge to `main`: build the images, tag them with the commit SHA and a version, push them to ECR.
- Rolling deploy with an instance refresh (or Systems Manager).
- A smoke-test script that runs against the load balancer.
- A target-tracking scaling policy.
- Gate on day 7: a merge to `main` is live on the load balancer URL.

**Days 11-12: Load and failure**

- Run the k6 load test. Show scale-out and scale-in with CloudWatch and Auto Scaling activity screenshots.
- Run one deliberate failure (a bad deploy or broken database credentials). Show the alarm firing, diagnose it with logs and metrics, fix it, and write the post-incident note.

**Days 13-14 (shared)**

- Add your row to the contribution table.
- Push one change through the pipeline live.
- Explain one area you did not build.

## 2. Ideal workflow, step by step

Each step: what to do, then how to know it is done.

1. **Agree the contract first.**
   - Names and scripts the workflow will call: `scripts/deploy.sh <tag>`, `rollback.sh <tag>`, `smoke-test.sh <url>`. SSM parameters `/nocturne/prod/image_tag` and `previous_image_tag`. GitHub variables: `AWS_REGION`, `AWS_DEPLOY_ROLE_ARN`, `ECR_REGISTRY`, `ASG_NAME`, `APP_URL`.
   - Done when: `docs/SHARED-NAMES.md` matches the workflow.
2. **Pick the version scheme.**
   - `VERSION` file holds major.minor. Tags are `sha-<short commit>` and `v<major>.<minor>.<run number>`.
   - Done when: both tags can be computed in the workflow.
3. **Write the CD workflow** (`.github/workflows/cd.yml`).
   - Runs on every push to `main`, after the CI jobs pass.
   - Steps: OIDC login to AWS, ECR login, build both images, Trivy re-scan, push with immutable tags, record the current tag as the rollback target, rolling instance refresh.
   - Done when: a merge deploys with no manual step.
4. **Write the smoke test** (`scripts/smoke-test.sh`).
   - Strict mode, retries with backoff, clear exit codes. Checks `/`, `/health`, `/api/health` (database connected) and that `/api/books` returns 401 without a token.
   - Done when: it passes against the live ALB and fails when something is wrong.
5. **Add the scaling policy.**
   - Target tracking on average CPU (50%), ASG of 2 to 4 instances in two zones.
   - Done when: the policy shows in the ASG's Automatic scaling tab.
6. **Check the gate.**
   - Merge a small change. Watch the run. Open `/api/health` and see the new `sha-...` version.
   - Done when: the live version equals the merged commit.
7. **Load test.**
   - Run `loadtest/k6-load.js` (0 to 200 virtual users, then idle). Thresholds: p95 under 800 ms, errors under 2%.
   - Done when: k6 exits 0.
8. **Collect the scaling evidence.**
   - CloudWatch dashboard during the test, Auto Scaling activity history showing scale-out, then scale-in after traffic stops.
   - Done when: one screenshot each.
9. **Run the deliberate failure.**
   - Break one thing safely (for example a wrong `MONGODB_URI` on one instance). Show the alarm and the SNS email. Diagnose with CloudWatch Logs Insights and metrics. Fix it. Restore the value.
   - Write the note from `docs/INCIDENT_TEMPLATE.md` (what happened, timeline, root cause, fix, lesson).
   - Done when: the note is in `docs/incidents/`.
10. **Shared tasks.** Contribution row, one live change through the pipeline, one area explained at the viva.

## 3. What actually happened (from git)

- **Maryam's own commits:** 2 commits plus 2 merges, all in PR #25 ("pass CONFIG_BUCKET to deploy; set real CODEOWNERS"). She changed `.github/workflows/cd.yml` and `.github/CODEOWNERS`. No reviews are recorded under her name.
- **The delivery work itself** was written and run by others:
  - `cd.yml` (full workflow), `scripts/deploy.sh`, `rollback.sh`, the scaling policy in `infra/50-compute.sh` and the k6 tests: Vania.
  - `scripts/smoke-test.sh`: Vania and Walija.
  - The live deploys, rollback demos, load test and the failure demo with its note: Walija (`docs/evidence/demos.md`, `docs/incidents/2026-11-29-d3-db-connectivity.md`).
- **Result:** the plan's delivery and load/failure tasks are done in the repo, but git shows little of it under Maryam's name.

## 4. Tech stack for her area

- **CI/CD:** GitHub Actions (`workflow_call`, environments, concurrency, OIDC to AWS), semantic versioning.
- **Containers:** Docker Buildx, Amazon ECR with immutable tags, Trivy.
- **AWS:** Auto Scaling (instance refresh, target tracking), ALB, EC2, SSM Parameter Store, CloudWatch (metrics, Logs Insights, alarms), SNS.
- **Scripting:** Bash with strict mode, `curl`, AWS CLI.
- **Load testing:** k6 (JavaScript scenarios and thresholds).

## 5. Where her work appears in `Group8.pdf`

- **Page 5:** D1 (a commit deployed automatically) and R2 (manual rollback).
- **Page 6:** R1 (automatic rollback after the smoke test fails).
- **Pages 10-11:** D2 (scale-out to 4 instances under k6, dashboard, k6 result).
- **Page 12:** scale-in after the load.
- **Pages 12-13:** D3 (alarm in ALARM, SNS email, root cause in the logs).
- **Page 14:** her row in the member table, and the post-incident note.

## 6. Gaps against the ideal, and what to do now

- **Contributions are thin in git.** The brief says every member needs commits, PRs or reviews. Fix: review and approve at least a few open PRs (for example #48, #22, #46, #47), and add your row to `docs/CONTRIBUTIONS.md`.
- **Push one change live yourself.** Open a small PR, get it approved, merge it, and watch the CD run. That also covers the viva.
- **Be able to explain, without notes:**
  - the CD steps in order and why Trivy runs again before the push;
  - why tags are immutable and how a rollback finds the previous tag;
  - what the smoke test checks and what happens when it fails;
  - how target tracking decides to scale, and why scale-in is slower.
- **Read `docs/evidence/demos.md` and `docs/incidents/2026-11-29-d3-db-connectivity.md`.** They are the proof for her sections of the PDF.
