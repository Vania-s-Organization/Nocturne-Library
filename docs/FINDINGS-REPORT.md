# Findings report (draft)

Draft for the final submission. Numbers come from the tools on 2026-11-29; re-check before submitting.

## 1. Secrets leak (incident)

- `backend/.env` with real credentials (database URI, JWT secret, SMTP app password, API key) was committed early in the history and later untracked.
- Detected in review; Gitleaks full-history scan (CI stage 2) reported it.
- Fix: history purged, `.env*` ignored in git and Docker, production secrets moved to SSM Parameter Store (SecureString), `.env.example` added.
- Rotation of every credential that appeared in the file is the real fix. Status is tracked in `SECURITY.md`.

## 2. Pipeline gates and what they caught

| Stage | Tool               | Result                                                   |
| ----- | ------------------ | -------------------------------------------------------- |
| 2     | Gitleaks           | Failed until the history purge; passes now               |
| 3     | ESLint, ShellCheck | Pass                                                     |
| 4     | Prettier           | Pass                                                     |
| 5     | Hadolint           | Fixed warnings in both Dockerfiles                       |
| 6     | Jest + coverage    | Pass; about 52.7% coverage reported by SonarCloud        |
| 7     | SonarCloud         | Quality gate passes (new-code gate); see section 3       |
| 8     | Snyk               | Pass at high severity and above                          |
| 9     | Image build        | Pass                                                     |
| 10    | Trivy              | Fixed a `libxml2` finding in the frontend image (PR #28) |

## 3. SonarCloud (whole-project snapshot)

- Lines of code: about 9,300. Duplication: 0.0%. Security hotspots: 0.
- Vulnerabilities: 8 (2 blocker, 1 critical, 2 major, 3 minor). Bugs: 6. Code smells: 23.
- Each vulnerability is either fixed or listed in the "Accepted findings" table in `SECURITY.md` with a reason and review date. Two blocker NoSQL-injection reports are false positives, because the ids are validated with `isObjectId()` and queries are scoped to the signed-in user. The API-path findings were fixed by validating ids as ObjectIds before they go into request paths.
- The 6 bugs are "promise not awaited or caught" (rule S9383) in `Timer.jsx`, `FriendsModal.jsx`, `Profile.jsx`, `server.js` and `seed.js`. They are not security issues; still to fix.

## 4. Dependencies

- Dependabot is on for npm, Docker and GitHub Actions. One open alert: `minimatch` (medium, dev-only, fix in 11.0.1), listed in `SECURITY.md`.
- Major updates (for example ESLint 10) are held back for review instead of auto-merged.

## 5. Operations findings

- OIDC login to AWS failed at first, because GitHub now sends an immutable subject (owner and repo IDs). Trust policies were updated (PR #30). The owner ID changed again when the repo moved to the organization (PR #33).
- The first deploy had no previous image tag in Parameter Store, so automatic rollback was unavailable for that one deploy.
- Infra scripts failed on re-run (tab handling, NAT `--filter` flag). Fixed in PR #21.
- Moving the repo broke the SonarCloud link until a new org was created and Automatic Analysis was turned off.

## 6. Still to demonstrate (evidence needed)

Rollback demo, vulnerable PR blocked (see the demo PR), instance-termination recovery, k6 scale-out and scale-in, deliberate failure with alarm and post-incident note. Screenshots are tracked in `docs/screenshot-checklist.md`.
