# TASK-006.1 — Compatibility Notes

Ngày: 2026-10-13  
Trạng thái: `Verified from source and local PostgreSQL/Redis runtime smoke; client smoke pending`

## PostgreSQL mapping confirmed from Prisma

| Domain | Prisma model | Physical table | Key columns |
|---|---|---|---|
| Auth | `Auth` | `auths` | `id`, `phone`, `email`, `password`, `name`, `date_of_birth`, `gender`, `avatar`, `address`, `citizen_id`, `role` |
| Patient | `Patient` | `patients` | `id`, `patient_code`, `auth_id`, `loyalty_points` |
| Patient profile | `PatientProfile` | `patient_profiles` | `id`, `profile_code`, `patient_id`, `name`, `phone`, `date_of_birth`, `gender`, `emergency_contact`, `is_active`, `created_at`, `updated_at` |
| Doctor directory | `Doctor` | `doctors` | `id`, `doctor_code`, `auth_id`, `years_experience`, `rating`, `work_history`, `description`, `specialty_id`, `is_active` |

Required relation assumptions:

- `patients.auth_id` is nullable and unique, referencing `auths.id`.
- `patient_profiles.patient_id` is nullable, referencing `patients.id`.
- `doctors.auth_id` is unique, referencing `auths.id`.
- `auths.role` preserves the legacy role values `DOCTOR`, `PATIENT`, `RECEPTIONIST`, `ADMIN`, `CASHIER`, `TECHNICIAN`.
- `patient_profiles.emergency_contact` is Prisma `Json`, so Spring must use an explicit JSON mapping/converter rather than a string column assumption.

Local PostgreSQL connectivity, schema validation and representative row-level queries have been verified. Staging row-level reconciliation is still pending. TASK-006 implementation must not enable destructive or auto-create DDL.

## JWT compatibility confirmed from Nest source

- Signing secret: `process.env.JWT_SECRET`, with legacy fallback `default_secret` in Nest source.
- Algorithm: default `jsonwebtoken` HMAC algorithm because no custom algorithm is configured.
- Issuer: not configured by Nest `JwtModule`; legacy tokens are not required to contain `iss`.
- Login claims: `sub`, `phone`, `email`, `role`, and a role-specific nested object such as `patient: { id, patientCode }`.
- Normal login response token TTL: access `15d`, refresh `30d`.
- Refresh endpoint verifies the submitted JWT and returns access `15m`, refresh `7d`.
- Google login uses separate access `15m`, refresh `7d` behavior and is outside TASK-006 P0.

Spring decision:

- Keep `jwt-issuer` configuration for newly issued Spring tokens when configured.
- Do not require issuer validation for legacy tokens that do not carry `iss`; signature and expiration remain mandatory.
- Use the configured `JWT_SECRET` equivalent as the only signing-key source; do not recreate the Nest `default_secret` fallback in production.
- Preserve legacy claim names and response names (`accessToken`, `refreshToken`).
- Make access/refresh TTL explicit in Spring properties so the compatibility decision is visible and testable.

## Success response envelope decision

Decision date: 2026-10-13. The implemented TASK-006 contract is:

- Every supported feature route is under `/api/v1`; no feature alias is registered under `/api`.
- Successful controllers return `ResponseEntity<ApiResponse<T>>`.
- Legacy field names such as `accessToken`, `refreshToken` and `user` are preserved inside `data`.
- Errors return `ApiResponse<Void>` with `success=false`, structured `error` and `meta.requestId`; HTTP status remains authoritative.
- Do not introduce `EntityResponse`; JPA entities stay inside the persistence/domain boundary and are mapped to feature-specific API DTOs.

`ResponseEntity` controls HTTP status and headers while `ApiResponse<T>` standardizes the JSON body. This keeps transport semantics and payload semantics explicit without exposing persistence entities.

## Registration compatibility confirmed

- OTP is a six-digit string with 300-second TTL.
- Registration session is stored in Redis; after OTP verification it receives a 1800-second TTL.
- Completion creates `auths` row with role `PATIENT` and `patients` row in one transaction.
- Password is BCrypt-hashed with cost 10 in the Nest implementation.
- The current production fallback does not pretend that delivery succeeded: until an email/SMS adapter is configured, registration step 1 returns the shared `503 service_unavailable` error. Tests use `TestOtpSender`.

## Bounded profile list compatibility

- Patient-profile list endpoints return the bounded array inside `ApiResponse.data` and are exposed only under `/api/v1`.
- The JPA query is bounded to the newest 1,000 records to avoid loading an unbounded staff result set into memory.
- A future version can add explicit page/size metadata without changing the current P0 response contract.

## Runtime evidence

Disposable local runtime verification on 2026-10-13:

- PostgreSQL `16.15` was started on `localhost:55432` and the test schema was loaded with `ddl-auto=validate`.
- Redis `7.4.11` was started on `localhost:56379`; `SET`, `TTL` and `GET` for a probe key succeeded.
- Spring Boot started on `localhost:18080`; `/actuator/health` returned `{"status":"UP"}`.
- `/api/v1/users/doctors` returned the v1 envelope both without a specialty and with `specialty=dermat`.
- Registration step 1 returned the expected `503 service_unavailable` while the OTP provider was intentionally unconfigured; no registration session key remained in Redis.
- PostgreSQL exposed an untyped nullable parameter in the specialty query. The repository now selects an unfiltered query for blank input and a parameterized filtered query otherwise; the regression test covers the no-filter path.

## Open staging gate

Before staging cutover, run a read-only database inspection and compare:

1. Actual table/column names and PostgreSQL types.
2. Existing UUID, unique and foreign-key constraints.
3. Real `JWT_SECRET` and token samples from a non-production environment.
4. Redis connectivity and key namespace policy.

No unresolved item above blocks local entity/test implementation, but runtime deployment remains gated on this inspection.
