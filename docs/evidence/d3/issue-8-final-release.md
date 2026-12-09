# Delivery 3 — Issue 8 final release verification

**Branch:** `release/d3-v1.0.0`  
**Verification commit:** `e002ccf3d5ae225a41fd982413c7630a9d4ad0ac`  
**Date:** 28 November 2026 (Asia/Bangkok)  
**Release target:** `release/v1.0.0` on `main`

## Verification results

All commands below were rerun locally after starting the repository PostgreSQL service with Docker Compose.

| Check | Command | Result |
|---|---|---|
| Build | `npm run build` | PASS — API and Web builds completed |
| Unit | `npm run test:unit` | PASS — 6 suites, 19 tests; 0 failed, 0 skipped |
| API/database | `npm run test:api` | PASS — 14 suites, 83 tests; 0 failed, 0 skipped |
| E2E | `npm run test:e2e` | PASS — 4 tests; 0 failed, 0 skipped |

Docker prerequisite: `habit-tracker-postgres-1` was healthy on port 5433 before the API and E2E reruns. The earlier failed attempt was caused by the Docker daemon being stopped and is not used as release evidence.

## RC and UAT status

The official RC deployment and independent UAT evidence are recorded in [issue-7-rc-deploy.md](issue-7-rc-deploy.md): UAT-01 through UAT-11 are 11/11 PASS on revision `habit-tracker-rc-20261128-00001-q7n`, with no new defect reported.

Internal UAT was executed by Kulchaya on 28 November 2026. An independent partner retest was completed by Chayanit on 29 November 2026 at 18:30 ICT against `release/v1.0.0` / commit `4967cd80eaa6271136ce4313a74e872e9434ec2b`; UAT-01 through UAT-11 passed with no new defect reported.

External UAT was completed by Pattarawadee Thanapoomthakul (`@KaiDaoMuKrobb`) from Team EN-011 on 3 December 2026, 15:23–17:09 ICT. UAT-01 through UAT-11 passed 11/11 with no defect reported; the sanitized external report contains no credentials or session secrets.

## Release gate

- [x] Staging branch synchronized at `e002ccf3d5ae225a41fd982413c7630a9d4ad0ac`.
- [x] Build, unit, API, and E2E verification passed locally.
- [x] RC deployment and independent UAT evidence retained.
- [x] Chayanit verifies final deployment/durability evidence.
- [x] CI passed for the release PR.
- [x] Immutable `release/v1.0.0` tag created on the approved release commit.
- [x] Release PR merged to `main` after partner review.

The release tag and production release are recorded separately from the RC evidence. External UAT is now also recorded in the UAT plan and Issue 7 evidence.
