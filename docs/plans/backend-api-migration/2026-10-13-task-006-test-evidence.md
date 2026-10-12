# TASK-006 Test Evidence

Date: 2026-10-13  
Status: `PARTIAL PASS — backend/runtime pass; client smoke blocked`

## Automated Spring suite

```text
cd spring-revita-be
.\mvnw.cmd -q test
```

Result: 45 tests passed, 0 failures, 0 errors, 0 skipped.

| Suite | Tests | Result |
|---|---:|---|
| `ExceptionContractTests` | 11 | PASS |
| `SpringRevitaBeApplicationTests` | 6 | PASS |
| `Task006CanonicalRouteTests` | 3 | PASS |
| `Task006AuthContractTests` | 7 | PASS |
| `Task006OwnershipTests` | 4 | PASS |
| `Task006PersistenceTests` | 3 | PASS |
| `Task006RegistrationContractTests` | 7 | PASS |
| `Task006UserPatientContractTests` | 4 | PASS |
| **Total** | **45** | **PASS** |

Verified by the suite:

- P0 feature routes use `/api/v1`; success bodies use `ApiResponse.data` and error bodies use `ApiResponse.error` plus `meta.requestId`.
- Authentication, registration, OTP state transitions, duplicate identity handling and rollback behavior are covered.
- Patient A cannot read or update Patient B's profile, including path/body substitution attempts.
- Doctor, patient and user self-service contracts are covered.
- `/api` has no supported feature mapping; tests do not treat it as a compatibility alias.
- The test schema uses `DOUBLE PRECISION` for PostgreSQL-compatible `rating` mapping and keeps `ddl-auto=validate` behavior.
- The doctor directory no-filter path has a regression test for PostgreSQL nullable-parameter handling.
- Sensitive password, OTP, access-token and refresh-token values are excluded from response assertions.

## PostgreSQL/Redis runtime smoke

Disposable local Docker services were used for evidence only:

- PostgreSQL `16.15` at `localhost:55432`, database `revita_task006`, initialized from `spring-revita-be/src/test/resources/schema-test.sql`.
- Redis `7.4.11` at `localhost:56379`.
- Spring Boot packaged runtime at `localhost:18080` with PostgreSQL and Redis URLs configured and Hibernate schema validation enabled.

Results:

- `GET /actuator/health` returned `{"status":"UP"}`.
- `GET /api/v1/users/doctors` returned HTTP 200 with the v1 envelope when no specialty was supplied.
- `GET /api/v1/users/doctors?specialty=dermat` returned HTTP 200 with the v1 envelope.
- `POST /api/v1/register/step1` returned the expected HTTP 503 `service_unavailable` because no real OTP delivery provider was configured. Redis inspection confirmed that no registration session key was retained after this failed delivery.
- The first PostgreSQL smoke request exposed `could not determine data type of parameter` in the nullable specialty filter. `DoctorDirectoryRepository` now uses separate filtered/unfiltered queries, and the full Spring suite passes with the fix.

## Web smoke

Status: `BLOCKED — client contract migration required`

- `revita-fe` installs successfully with `npm.cmd ci` (the audit reports existing dependency vulnerabilities).
- `npm.cmd run build` was started with `NEXT_PUBLIC_API_URL=http://localhost:18080/api/v1` but did not complete after remaining at Next.js `Creating an optimized production build`; it was stopped and is not counted as a pass.
- The web client defaults `NEXT_PUBLIC_API_URL` to `http://localhost:3000/api` and reads root-level DTO fields such as `response.data.sessionId`; it does not yet target `/api/v1` or unwrap `response.data.data`.
- Therefore browser login/registration/profile smoke cannot be claimed against the current v1 backend until the web API base URL and response adapter are migrated.

## Desktop smoke

Status: `BLOCKED — client contract migration required`

- `revita-desktop` dependencies were installed for smoke preparation, but `npm.cmd run lint` fails on the existing client code with 18 errors and 55 warnings; this is not an API-contract pass.
- The desktop API service defaults to legacy `/api` endpoints and no TASK-006 P0 auth client flow (login, refresh, me, logout) is currently implemented.
- Therefore desktop auth smoke cannot be claimed against the current v1 backend until the client route and envelope adapter are implemented.

## Remaining gates

- Migrate web base URL and API parsing to `/api/v1` plus `ApiResponse.data`.
- Add desktop TASK-006 auth client methods and v1 route/envelope handling.
- Run browser/desktop end-to-end smoke with a configured OTP provider.
- Reconcile the real staging PostgreSQL schema, identity rows and Redis namespace before cutover.
