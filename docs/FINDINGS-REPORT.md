# Nocturne Library: findings report (Group 8)

Numbers come from the tools on 2026-11-29.

## What we learned

A pipeline is only as strong as its weakest gate. Gitleaks, Snyk, Trivy and SonarCloud each caught
something the others missed, and the most useful skill was reading a failed gate and fixing the
cause instead of loosening the check. Running the deploy for real taught us more than the design
did: OIDC trust, rolling refresh timing and rollback state only showed their problems on live runs.

## Main problems and how we fixed them

- **Secrets leak.** `backend/.env` with real credentials was in early history. Gitleaks (CI stage 2)
  failed until we purged history; `.env*` is now ignored and production secrets live in SSM
  Parameter Store. On 2026-11-29 the team decided **not to rotate** the leaked credentials; this is
  recorded as an accepted risk in `SECURITY.md` (rotate before any real use). Email and Google
  Books are off in production because those keys are not set.
- **OIDC immutable subject.** AWS login failed because GitHub now sends owner and repo IDs in the
  token subject. Trust policies were fixed (PR #30), and again when the move to the organization
  changed the owner ID (PR #33).
- **Infra scripts failed on re-run** (tab handling, NAT `--filter` flag). Fixed in PR #21.
- **SonarCloud link broke after the repo move** until a new org was created and Automatic Analysis
  was turned off.
- **Trivy** flagged `libxml2` in the frontend image; fixed in PR #28.
- **First deploy had no previous image tag** in Parameter Store, so automatic rollback was not
  available for that one deploy. Parameter Store now holds `previous_image_tag`.
- **Slow instance refresh.** Rolling refresh (min healthy 50%, 120 s warm-up) took about 19 min for
  two instances. CD runs #13 and #14 were the first green deploys, with the smoke test passing;
  `/api/health` now reports the running version (PR #34).

## Impact on our understanding

- **DevOps:** small PRs through one pipeline make every change traceable from commit to running
  version.
- **Security:** a pushed secret is compromised; purging history hides it but does not un-leak it.
- **Automation:** scripts must be idempotent, because re-runs are normal, not exceptional.
- **Reliability:** rollback needs state (the previous tag) before it can work; health checks and
  warm-up time decide how fast and how safely a rollout goes.
- **Cloud:** a VPC across two AZs, least-privilege IAM roles, target-tracking scaling (CPU 50%) and
  a budget are cheap to set up early and hard to retrofit.

## Post-incident note (D3)

On 29 Nov we broke `MONGODB_URI` on one API instance. The ALB removed it within a minute, `nocturne-tg-api-unhealthy-hosts` fired after 3.5 minutes and emailed us through SNS, the logs showed `querySrv ENOTFOUND`, and the Auto Scaling group replaced the instance from the correct value in Parameter Store. Capacity was back in about 12 minutes and users saw no errors. Lesson: our DB-error alarm missed this message, so we are widening its filter. Full note: `docs/incidents/2026-11-29-d3-db-connectivity.md`.

## Members

| Name          | Roll number | Contributions                                                                                          |
| ------------- | ----------- | ------------------------------------------------------------------------------------------------------ |
| Vania Ejaz    | 23L-3037    | App and API, Jest suite, Dockerfiles and compose, k6 tests, docs, repo move, SonarCloud re-link        |
| Walija Fatima | 23L-3055    | AWS VPC and IAM, OIDC fixes (PR #30, #33), infra scripts (PR #21), health version (PR #34), CD #13/#14 |
| Maryam Irshad | 23L-3093    | CD workflow config (PR #25), CODEOWNERS, deploy and smoke-test flow                                    |
| Ayka Imran    | 23L-3051    | CI pipeline with SonarCloud, branch protection, Dependabot, Vite 8 upgrade, libxml2 fix (PR #28)       |
| Zahra Amjad   | 23L-3072    | Monitoring screenshots, screenshot checklist (PR #29), health-check script, final PDF                  |

Full evidence per member is in `docs/CONTRIBUTIONS.md`.
