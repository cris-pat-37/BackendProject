# Ayyappa — source and integration manifest

The original project's [team contribution table](https://github.com/maninaidupspk27-cell/freelance-gig-marketplace#team-members-and-individual-contributions) credits Ayyappa with gigs, skills, bidding, and bid acceptance functionality (Phase 1, Modules 3–4). The original Git commits were uploaded under Manikanta's account. This import does not reassign or rewrite those commits.

Source commits (in order):

- [7c5d85c](https://github.com/maninaidupspk27-cell/freelance-gig-marketplace/commit/7c5d85c) — Module 3 (gigs, skills, `user_skills`, `gig_skills`, search/filtering/pagination, Postman collection)
- [eda3e99](https://github.com/maninaidupspk27-cell/freelance-gig-marketplace/commit/eda3e99) — Module 4 (bids CRUD and atomic bid acceptance with contract creation)

Files newly introduced by these modules are copied at their original paths at the end of Module 4 (`eda3e99`). Subsequent changes by other contributors (such as Module 7 attachment routes added to `phase-1-sqlite/src/routes/gig.routes.js` and later folders added to `phase-1-sqlite/postman/LG7-Phase1.postman_collection.json`) are intentionally excluded here and remain in [Aravindh's patch](../aravindh/shared-files.patch).

Note: `phase-1-sqlite/postman/LG7-Phase1.postman_collection.json` was introduced in `7c5d85c` and updated in `eda3e99` to cover Modules 1–4 (it includes baseline Health and Auth/RBAC request definitions for testing Modules 3–4). Both `gig.routes.js` and `LG7-Phase1.postman_collection.json` are kept at their `eda3e99` snapshot so `contributions/aravindh/shared-files.patch` applies directly to them.

Integration:
1. Assemble the Phase 1 base through Module 2 (original base commit `28a6e35`), including `phase-1-sqlite/src/app.js`, `phase-1-sqlite/src/config/database.js`, and `phase-1-sqlite/src/utils/validation.util.js`.
2. Run `git apply --check contributions/ayyappa/shared-files.patch`, followed by `git apply contributions/ayyappa/shared-files.patch` (or reconcile manually if intervening changes exist). Do not re-apply newly added files; they are already present.
3. After Ayyappa's patch is applied (completing the Phase 1 base through `eda3e99`), apply `contributions/aravindh/shared-files.patch` for Modules 5–7.
4. Original `README.md` changes are left upstream because this repository has its own `README.md`.
5. Run the Phase 1 test suite only after Modules 1–2 (database, auth, configuration, middleware, and `package.json`) are integrated.

## New files (at commit `eda3e99`)
- phase-1-sqlite/postman/LG7-Phase1.postman_collection.json
- phase-1-sqlite/src/controllers/bid.controller.js
- phase-1-sqlite/src/controllers/gig.controller.js
- phase-1-sqlite/src/controllers/skill.controller.js
- phase-1-sqlite/src/routes/bid.routes.js
- phase-1-sqlite/src/routes/gig.routes.js
- phase-1-sqlite/src/routes/skill.routes.js
- phase-1-sqlite/src/routes/userSkills.routes.js
- phase-1-sqlite/tests/module3.test.js
- phase-1-sqlite/tests/module4.test.js

## Shared files (patch only, `28a6e35..eda3e99`)
- phase-1-sqlite/src/app.js
- phase-1-sqlite/src/config/database.js
- phase-1-sqlite/src/utils/validation.util.js
