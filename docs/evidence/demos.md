# Demo evidence

Collected live on 2026-11-29 (times UTC) against http://nocturne-alb-2113533622.ap-south-1.elb.amazonaws.com. Commands and logs only; console screenshots are listed in `docs/screenshot-checklist.md`.

## D1 commit going live

- PR #35 merged (bc5bb45) -> CD #17 (run 46281606058): refresh 0fd65d6f started 16:06:36, Successful 16:24:01; "deployed sha-bc5bb45"; smoke test PASSED 16:24:03 (4/4).
- Images sha-bc5bb45 / v1.0.17 pushed to ECR. Live /api/health -> {"status":"ok","db":"connected","version":"sha-bc5bb45"}.

## R2 manual rollback

- Actions > Rollback, image_tag=sha-c7352cb, Rollback #1 (run 46285764318). Queued behind CD #18 (PR #37, sha-9a0366f).
- 17:04:47 "ROLLBACK nocturne-asg: sha-9a0366f -> sha-c7352cb"; SSM image_tag = sha-c7352cb; refresh 754bf792 17:04:52 -> Successful 17:22:24; smoke test PASSED 17:22:26.
- Live /api/health -> version "sha-c7352cb".

## A2 instance recovery (CloudShell ~/a2.sh, polling /api/health every 2 s)

- Before 20:44:14: i-08c0f5b19d303bc38 (1b) and i-0d056aea894e1a8ef (1a), both InService/Healthy.
- 20:44:36 terminated i-0d056aea894e1a8ef (1a). ASG activity: 20:45:56 "Terminating EC2 instance: i-0d056aea894e1a8ef", 20:45:58 "Launching a new EC2 instance: i-00ef1e3647b4538a1".
- After 20:52:44: i-00ef1e3647b4538a1 (1a) + i-08c0f5b19d303bc38 (1b) InService/Healthy, healthy in both target groups.
- Polling: 263 x HTTP 200, 2 x timeout (20:44:47, 20:44:54, while the ALB still routed to the terminating instance). Availability 99.2 %, recovery ~8 min, no manual action.

## D2 load test (k6 v2.4.0 from CloudShell, loadtest/k6-load.js, 0->200 VUs, 15 min)

- 20:55:08 - 21:10:09. 220,558 requests (245 req/s), 110,279 iterations, http_req_failed 0.00 %, checks 100 %, p95 1.66 ms (threshold p95<800 ms passed), k6 exit 0.
- ASG stayed at desired 2 / in service 2. ASG average CPU only ~4-6 % (5-min datapoints 3.8 % and 5.9 %), far below the 50 % target, so target tracking did not scale out.
- Fix options (needs approval): temporary ALBRequestCountPerTarget policy (README troubleshooting), or a heavier load.

## D3 deliberate failure (DB connectivity on one instance) - full note: docs/incidents/2026-11-29-d3-db-connectivity.md

- 21:13:38 MONGODB_URI broken in /opt/nocturne/.env on i-08c0f5b19d303bc38 (SSM Run Command); SSM value untouched.
- 21:14:52 tg-api target unhealthy (Target.FailedHealthChecks). Logs: "MongoDB Connection Error: querySrv ENOTFOUND _mongodb._tcp.demo-broken.invalid" / "Failed to start server".
- 21:16:03 ASG terminated it (ELB health check failure); 21:16:04 launched i-0b91d442fffcf8f6e.
- 21:17:13 alarm nocturne-tg-api-unhealthy-hosts -> ALARM, SNS action to nocturne-alerts executed.
- ~21:25 replacement healthy in both target groups; 21:26 smoke test PASSED. 300/300 ALB checks returned 200 during the incident.
- Gap found: nocturne-db-connection-errors filter does not match "MongoDB Connection Error"/ENOTFOUND.

## Still open

- R1 automatic rollback: PR #40 ready, waiting for a teammate's approval.
- D2 scale-out: no scale-out at ~6 % CPU; needs approval for a temporary request-count policy or heavier load.
