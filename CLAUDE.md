# Tourniquet Basics — working context

## Current product

This pnpm 9.15.0 / Turborepo workspace contains a public React tutorial and a retained legacy NestJS API. Start with `README.md` and the current-public-tutorial notice in `docs/ARCHITECTURE.md`; later auth descriptions in that document are historical.

- `apps/web`: React 19, CRA 5, TypeScript, MUI 7, React Router, i18next. `src/App.tsx` exposes public learning routes. `src/hooks/usePoll.ts` advances `src/data/tutorial-flow.ts` in local React state. Leaving/reloading resets progress. No login, API or database is required.
- `apps/api`: NestJS 10, TypeORM/Postgres, JWT/Google auth, legacy persisted poll sessions. Work here only when the task concerns this backend.
- Never import one app's source into the other. `packages/*` is a reserved workspace pattern, not an existing shared package.

## Working agreement

Trace the active call path before changing code. Existing legacy files are not proof that a feature is active. Keep changes scoped; do not reconnect auth, add persistence, upgrade CRA or delete legacy modules as incidental cleanup.

Use the existing lockfile and `pnpm install --frozen-lockfile`. Root `pnpm dev:web` starts the public UI; `pnpm dev` also starts the database-backed API. No secrets are needed for the public UI.

For code changes, inspect `git diff`, run applicable checks from `.claude/rules/lint.md` and `.claude/rules/testing.md`, and report actual commands/results, including pre-existing failures. Never treat the placeholder web lint script as a successful lint check.

Preserve medical wording and decision edges during engineering tasks. Changes to clinical guidance need explicit scope, authoritative sources and qualified content review; passing software tests does not validate medical accuracy.

## Reusable workflows

- `/tutorial-change`: trace and implement a scoped public tutorial change with regression checks.
- `/verify-change`: select non-mutating checks and distinguish baseline failures from regressions.
- `/review-change`: inspect a diff for public/legacy boundary, flow, localization and security regressions.

See `docs/AI_WORKFLOW.md` for setup, known limitations and a Ukrainian interview demo. Scoped rules live in `.claude/rules/`. Rules guide the model; they are not enforcement or a substitute for review.
