# Nuthan — source and integration manifest

The original project's [team contribution table](https://github.com/maninaidupspk27-cell/freelance-gig-marketplace#team-members-and-individual-contributions) credits Nuthan with:

> User registration, login, JWT authentication, and backend security.

The original Git commits in `freelance-gig-marketplace` were uploaded under Manikanta's account (`Manikanta <maninaidupspk27@gmail.com>`). This import does **not** rewrite or reassign those original commits.

## Source commits

- [c50834c](https://github.com/maninaidupspk27-cell/freelance-gig-marketplace/commit/c50834c) — Phase 1, Module 1 (Express foundation, base `.env.example` JWT placeholders, `src/config/env.js` with `requireEnv` and `jwtSecret`/`jwtExpiresIn`/`corsOrigin`, base `src/middleware/error.middleware.js`, and `.gitignore`)
- [28a6e35](https://github.com/maninaidupspk27-cell/freelance-gig-marketplace/commit/28a6e35) — Phase 1, Module 2 (user registration, login, JWT signing/verification, bcrypt password hashing, auth input validation, JWT authentication middleware, JWT error mapping, and startup `JWT_SECRET` enforcement)

No subsequent commits in the original repository modified `auth.controller.js`, `auth.routes.js`, `jwt.util.js`, `password.util.js`, `auth.middleware.js`, `error.middleware.js`, or `config/env.js`.

## New files (copied at original paths from `28a6e35`)

- `phase-1-sqlite/src/controllers/auth.controller.js` — `register`, `login`, `getMe`, `getAdminStatus` (blocks deactivated accounts, never returns `password_hash`)
- `phase-1-sqlite/src/routes/auth.routes.js` — `/register`, `/login`, `/me`, `/admin/status`
- `phase-1-sqlite/src/utils/jwt.util.js` — `getJwtSecret`, `signToken`, `verifyToken`
- `phase-1-sqlite/src/utils/password.util.js` — `hashPassword`, `comparePassword` (`bcryptjs`, 10 salt rounds)

## Shared / overlapping files (patch only)

Recorded in [`shared-files.patch`](shared-files.patch) (verified with `git apply --check` against Module 1 base `c50834c`):

- `phase-1-sqlite/package.json` — isolated hunk adding `bcryptjs` (`^3.0.3`) and `jsonwebtoken` (`^9.0.3`) only (excludes Nikhil's `sqlite`, `sqlite3`, and `seed` script)
- `phase-1-sqlite/src/app.js` — imports `authRoutes` and mounts `/api/v1/auth`
- `phase-1-sqlite/src/middleware/auth.middleware.js` — full Module 2 file isolated as a patch because it overlaps with Siva's authentication-check / route-protection middleware scope
- `phase-1-sqlite/src/middleware/error.middleware.js` — isolated hunk mapping `JsonWebTokenError` and `TokenExpiredError` to HTTP `401` (excludes Nikhil's SQLite constraint block)
- `phase-1-sqlite/src/server.js` — isolated hunk importing `requireEnv` and enforcing `requireEnv('JWT_SECRET', process.env.JWT_SECRET || env.jwtSecret)` on startup (excludes Nikhil's `connectDb`/`closeDb` lifecycle)
- `phase-1-sqlite/src/utils/validation.util.js` — Module 2 input validation (`validateEmail`, `validatePassword`, `validateRegisterInput`, `validateLoginInput`, plus shared helpers extended later by Modules 3–7)

Auth and JWT tests from `phase-1-sqlite/tests/module2.test.js` (lines 131–307 of `28a6e35`) are isolated separately in [`auth-tests.patch`](auth-tests.patch), excluding Nikhil's SQLite schema/FK/seed/transaction tests (lines 64–129) and Siva's deactivated-user/RBAC tests (lines 310–377).

## Explicitly excluded (other members, foundation, or non-code artifacts)

- `phase-1-sqlite/src/config/env.js` and `phase-1-sqlite/.env.example` — part of the Module 1 foundation (`c50834c`), which defines `jwtSecret`, `jwtExpiresIn`, `corsOrigin`, and `requireEnv` alongside server/DB/storage config (no real secrets stored)
- `phase-1-sqlite/src/config/database.js`, `phase-1-sqlite/src/db/{schema.sql,seed.sql,seed.js}` — Nikhil's SQLite database contribution
- `phase-1-sqlite/src/middleware/role.middleware.js` — Siva's RBAC middleware (`authorize`, `authorizeOwnerOrAdmin`)
- `phase-1-sqlite/postman/LG7-Phase1.postman_collection.json` — introduced in Module 3 (`7c5d85c`), contains the shared `2. Auth & RBAC` folder
- Modules 5–7 — Aravindh (already imported in this repository)
- `phase-2-mongodb/` and `frontend/` — Manikanta
- `phase-1-sqlite/package-lock.json` — regenerate with `npm install` after all Phase 1 dependencies are merged
- Secrets, `.env` files, SQLite `.db` files, and `node_modules/` are intentionally excluded

## Integration steps

1. Assemble the Phase 1 Module 1 foundation (original base commit `c50834c`), including `src/config/env.js`, `src/config/database.js` (Nikhil), `src/utils/apiError.util.js`, `src/utils/asyncHandler.util.js`, `.env.example`, and `.gitignore`.
2. Add Nikhil's SQLite files (`schema.sql`, `seed.sql`, `seed.js`, `database.js`) and Siva's `role.middleware.js` (required by `auth.routes.js`).
3. Verify and apply shared changes on top of `c50834c`:
   ```bash
   git apply --check contributions/nuthan/shared-files.patch
   git apply contributions/nuthan/shared-files.patch
   ```
   (Do not re-copy the 4 new files listed above; they are already at their original paths.)
4. Reconcile `phase-1-sqlite/src/utils/validation.util.js`, `src/app.js`, `src/server.js`, `src/middleware/error.middleware.js`, and `package.json` with later module patches (Ayyappa Modules 3–4, Aravindh `contributions/aravindh/shared-files.patch`).
5. Merge the 4 auth/JWT test blocks from `contributions/nuthan/auth-tests.patch` into `phase-1-sqlite/tests/module2.test.js` alongside the shared test harness.
6. Run `npm install` inside `phase-1-sqlite/` to regenerate `package-lock.json`, configure a local `.env` with a strong `JWT_SECRET` (never commit `.env`), and run `npm test`.
