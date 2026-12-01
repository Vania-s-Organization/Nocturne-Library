# Post-incident note – API instance lost its database connection (deliberate exercise D3)

> Blameless. No secrets, connection strings or tokens in this note.

| Field                 | Value                                                                                    |
| --------------------- | ---------------------------------------------------------------------------------------- |
| Date (UTC)            | 2026-11-29                                                                               |
| Severity              | SEV-3 (degraded: one of two API instances down, no user-visible errors)                  |
| Status                | Resolved                                                                                 |
| Duration              | failure injected → alarm: 3.5 min; failure injected → full capacity back: about 12 min   |
| Detected by           | ALB health check (about 1 min), then alarm `nocturne-tg-api-unhealthy-hosts` → SNS email |
| Deliberate exercise?  | yes – scenario A (DB connectivity)                                                       |
| Author(s)             | Walija Fatima (with Claude)                                                              |
| Image tag(s) involved | `image_tag` = `sha-c7352cb` (no deploy involved)                                         |

## Summary

We broke `MONGODB_URI` in the `.env` of one API instance (`i-08c0f5b19d303bc38`), pointing it at a hostname that does not exist, to simulate configuration drift on a single server. The backend on that instance could not reach MongoDB Atlas and kept restarting. The ALB stopped routing to it, CloudWatch raised an alarm and emailed the team, and the Auto Scaling group replaced the instance with a healthy one built from the correct value in Parameter Store. Users saw no errors.

## Impact

- User-visible effect: none. 300 of 300 health checks against the ALB (one every 2 s, 21:14–21:24) returned HTTP 200 from the healthy instance.
- Capacity: the API ran on one instance instead of two from about 21:14 to 21:25.
- Data loss: none. The shared value in SSM Parameter Store was never changed.

## Timeline (UTC)

| Time     | Event                                                                                                                                     |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| 21:13:38 | Failure injected with SSM Run Command on `i-08c0f5b19d303bc38`: `.env` backed up, `MONGODB_URI` set to an invalid host, backend recreated |
| 21:14:52 | `nocturne-tg-api` reports the instance `unhealthy` (`Target.FailedHealthChecks`); ALB routes only to `i-00ef1e3647b4538a1`                |
| 21:15:27 | Logs read in CloudWatch: `MongoDB Connection Error: querySrv ENOTFOUND _mongodb._tcp.demo-broken.invalid` then `Failed to start server`   |
| 21:16:03 | ASG takes the instance out of service ("ELB system health check failure") and terminates it                                               |
| 21:16:04 | ASG launches the replacement `i-0b91d442fffcf8f6e`                                                                                        |
| 21:17:13 | Alarm `nocturne-tg-api-unhealthy-hosts` → ALARM; SNS action to `nocturne-alerts` executed (email to both subscribers)                     |
| 21:20:44 | `nocturne-tg-web-unhealthy-hosts` → ALARM while the new instance boots (expected)                                                         |
| ~21:25   | New instance healthy in both target groups                                                                                                |
| 21:26    | `scripts/smoke-test.sh` PASSED (4/4) against the ALB; alarms return to OK                                                                 |

## Detection

The ALB health check noticed first (within about a minute) and protected users by removing the instance. The first human-facing signal was `nocturne-tg-api-unhealthy-hosts` (HealthyHost metric, 2 of 2 one-minute datapoints), 3.5 minutes after the failure. `nocturne-db-connection-errors` did **not** fire: its log metric filter only matches `MongooseServerSelectionError`, `MongoServerSelectionError`, `MongoNetworkError`, `MongoNetworkTimeoutError` and "connection timed out", and this failure logs `MongoDB Connection Error: querySrv ENOTFOUND`.

## Diagnosis

1. Target health: `nocturne-tg-api` showed `i-08c0f5b19d303bc38 unhealthy Target.FailedHealthChecks`, while `nocturne-tg-web` was still healthy on both instances, so the problem was in the API container only.
2. Logs: `aws logs filter-log-events --log-group-name /nocturne/prod/containers --log-stream-name-prefix i-08c0f5b19d303bc38` showed repeated `querySrv ENOTFOUND` for the database host and `Failed to start server`, so the backend could not resolve its database host.
3. ASG activity: "an instance was taken out of service in response to an ELB system health check failure", then "launched in response to an unhealthy instance needing to be replaced".

## Root cause

The API container on one instance had an invalid `MONGODB_URI` (injected on purpose). The backend exits when it cannot connect at start-up, Docker restarts it, and the API health check never passes. Because each instance builds its `.env` from Parameter Store at boot, the drift existed only on that one server.

## Resolution and recovery

No manual fix was needed. The ASG uses ELB health checks, so it terminated the broken instance and launched a new one, which read the correct `MONGODB_URI` from `/nocturne/prod/`. The prepared manual restore (move `.env.demo-bak` back and recreate the backend with Run Command) was not used. Recovery was verified with target health (4 of 4 healthy), `/api/health` (`"db":"connected"`) and the smoke test.

## What went well / what went poorly

- Well: no user-visible errors; the ALB, alarm, SNS and ASG worked together without anyone touching a server; logs gave the exact cause in one query.
- Poorly: the DB-specific alarm stayed silent because its filter pattern misses this error text; replacing an instance takes about 9 minutes (boot plus health checks), during which the API runs on one instance.
- Lucky: the failure hit only one instance. The same bad value in Parameter Store would break every new instance, and the ASG would keep replacing them.

## Action items

| #   | Action                                                                                                                               | Type     | Owner         | Due        | Issue/PR |
| --- | ------------------------------------------------------------------------------------------------------------------------------------ | -------- | ------------- | ---------- | -------- |
| 1   | Add `"MongoDB Connection Error"` and `ENOTFOUND` to the `nocturne-db-connection-errors` filter pattern (`infra/60-observability.sh`) | detect   | Walija Fatima | 2026-12-05 | –        |
| 2   | Validate `MONGODB_URI` (connect once) before a change to the SSM value is accepted, e.g. in a small script used by the team          | prevent  | Walija Fatima | 2026-12-05 | –        |
| 3   | Shorten instance replacement (pre-pull images in the AMI or reduce health-check thresholds)                                          | mitigate | Team          | –          | –        |

## Evidence (for the submission)

- [ ] Alarm `nocturne-tg-api-unhealthy-hosts` in ALARM (21:17) + SNS email (screenshot from inbox)
- [ ] Target group `nocturne-tg-api` showing one target unhealthy
- [x] Log excerpt showing the root cause (`querySrv ENOTFOUND`, above)
- [x] ASG activity: replacement at 21:16:03 / 21:16:04
- [x] Smoke test PASSED at 21:26, alarms back to OK
