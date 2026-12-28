# Backend group project – Freelance Gig Marketplace

This repository is being assembled from the existing [LG-7 group project](https://github.com/maninaidupspk27-cell/freelance-gig-marketplace). Its original commit history is preserved there. This repository is currently **partial**; it will become runnable after all team members add and integrate their assigned work.

## Ayyappa — Phase 1, Modules 3–4

- Gigs and skills management (`user_skills`, `gig_skills`, search, filtering, and pagination)
- Bids CRUD and atomic bid acceptance with contract creation
- Phase 1 Postman collection baseline (Modules 1–4)

The new source files, tests, and Postman collection (at base commit `eda3e99`) are in their original project paths. Updates to pre-existing shared files are recorded in [shared-files.patch](contributions/ayyappa/shared-files.patch), with integration instructions in [the contribution manifest](contributions/ayyappa/README.md).

## Aravindh — Phase 1, Modules 5–7

- Contracts and milestones
- Reviews and ratings
- File handling and monthly CSV reports

The new source files and tests are in their original project paths. Updates to pre-existing shared files are recorded in [shared-files.patch](contributions/aravindh/shared-files.patch), with integration instructions in [the contribution manifest](contributions/aravindh/README.md).

## Manikanta — Phase 2 (MongoDB) & Phase 3 (Frontend)

- Phase 2 MongoDB & Mongoose API (`phase-2-mongodb/`, Modules 8–10)
- Phase 3 React + Vite + Tailwind marketplace UI (`frontend/`)
- Milestone-completion-before-review integration fix (`c18227c`)

The new Phase 2 and Phase 3 directories are in their original project paths. Updates to shared Phase 1 files are isolated in [shared-files.patch](contributions/manikanta/shared-files.patch), with source commits and integration instructions in [the contribution manifest](contributions/manikanta/README.md).

## Nuthan — Phase 1, Module 2 (Auth & Backend Security)

- User registration and login (`bcryptjs` password hashing, safe user projections)
- JWT signing and verification utilities
- Auth input validation, JWT error handling, and startup `JWT_SECRET` enforcement

The exclusive auth files are in their original project paths. Shared/overlapping changes (including `auth.middleware.js`, `validation.util.js`, `app.js`, `server.js`, `error.middleware.js`, and `package.json`) are recorded in [shared-files.patch](contributions/nuthan/shared-files.patch), auth test cases in [auth-tests.patch](contributions/nuthan/auth-tests.patch), and integration instructions in [the contribution manifest](contributions/nuthan/README.md).

## Team collaboration

Each member should push only their documented work using their own verified GitHub identity, preserve source attribution, and coordinate on shared files. Do not overwrite another member's work or rewrite history. Do not commit credentials, databases, dependencies or generated output.