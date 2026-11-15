# PostgreSQL migration — safe implementation plan

Status: PREPARATION ONLY. No production database cutover has occurred.
Branch: `feature/postgres-safe-migration-20261115`
Baseline: existing JSON demo on main remains unchanged.

## Verified code facts
- `server/db.ts` exposes synchronous `loadDatabase`, `saveDatabase`, and `DB` operations using JSON files.
- `server.ts` invokes synchronous `DB` methods across login, cases, clinical notes, uploads, drafts, history and audit endpoints.
- `supabase/migrations/20261015000000_init_rehabpath360.sql` and `20261015000001_institution_multitenancy.sql` exist but are not a verified drop-in schema for the current data model.
- `server.ts` writes uploaded document bytes to local disk; migrating only metadata would not make uploaded files durable.

## Existing SQL blockers to resolve before applying migrations
1. Demo user IDs such as `usr-admin` are strings, but the SQL `staff_users.id` is UUID; likewise note/document IDs may be string-prefixed.
2. TypeScript `OffenderCase.decision` includes `rejected`, while the SQL CHECK does not.
3. The app's `DatabaseSchema` includes drafts, institution configuration and history that must be mapped and validated against the complete SQL schema.
4. The SQL RLS policies use `current_setting('request.jwt.claims', true)`; the current Express JWT does not automatically set PostgreSQL transaction claims. The server must explicitly establish a trusted tenant/role context per transaction, and the DB role must not bypass RLS.
5. Existing SQL seeds and ID conventions must be reconciled; never migrate real records with guessed mappings.
6. The status endpoint's `DATABASE_URL` check is not evidence that PostgreSQL is actually used for persistence.
7. JSON file writes are not a relational database and should not be described as ACID-safe relational persistence.

## Implementation sequence
1. Preserve the exhibition demo and create an isolated development PostgreSQL database with synthetic data only.
2. Design a new reviewed schema compatible with actual app IDs, role rules, document metadata, drafts, case versions and audit events; do not run the existing SQL blindly.
3. Add `pg` and `@types/pg` with an isolated connection pool and explicit TLS configuration; never commit credentials.
4. Introduce asynchronous repository interfaces and migrate endpoint calls deliberately; do not call asynchronous PG operations from the existing synchronous DB API.
5. Make all case writes transactional, with optimistic concurrency checks (`UPDATE ... WHERE version = expected_version`) and institution-scoped predicates.
6. Enforce tenant isolation in BOTH server authorization and PostgreSQL, including negative cross-tenant tests; restrict clinical records separately.
7. Move uploaded file bytes to durable private object storage, with authenticated download authorization.
8. Build an explicit one-time import script for **fictional demo data**, including counts, checksum validation, rollback and no overwrite by default.
9. Test authentication, all six roles, notes, drafts, document intake, audit, report exports, simultaneous updates and restart persistence.
10. Enable PostgreSQL only with a deliberate feature flag on an isolated staging service; never silently switch the existing Render demo.
11. Commission security/privacy review and operational backup/restore tests before any real-world data.

## Non-negotiable acceptance checks
- Default configuration continues using JSON demo exactly as before.
- No PG connection is made or required for demo startup.
- PostgreSQL staging tests pass with synthetic records and at least two distinct institutions.
- Cross-institution reads/writes are denied even with crafted HTTP requests.
- Educators and wardens cannot access restricted clinical notes.
- Concurrent updates cannot silently overwrite one another.
- A database outage fails closed rather than falling back to JSON.
- Audit events are persisted and permission-denial events are recorded.
- File uploads survive service restarts and cannot be accessed by other tenants.
- Restore from backup is tested.
- Production credentials never appear in the repo or client bundle.

## Deployment
Create a separate staging Render service and PostgreSQL instance, not a change to the current demo. Do not set `DATABASE_URL` on the existing demo as a substitute for implementing a PG adapter. Use environment-managed secrets and validate backup retention, TLS and connectivity.

## Current status
This document is a code-grounded migration checklist, NOT a claim that PostgreSQL is implemented, connected, tested or deployed.
