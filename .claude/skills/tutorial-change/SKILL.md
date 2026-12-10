---
name: tutorial-change
description: Implements scoped changes to the public tourniquet tutorial, tracing local flow state, reusable UI and UK/EN localization. Use for tutorial navigation or presentation tasks, not legacy API features.
---
# Tutorial change

1. Restate the requested observable behavior and acceptance checks. Read `CLAUDE.md`, then trace `App.tsx`, `pages/Flow/Flow.tsx`, `hooks/usePoll.ts` and the relevant UI/data files under `apps/web/src`.
2. Identify whether the task affects rendering, state, localization or clinical content. For presentation/state work, preserve medical wording and edges. For a requested clinical change, identify the supplied source and required content review before proposing new guidance.
3. Give a short plan listing affected paths and a regression check. Keep tutorial state local; do not follow the disconnected `api/pollApi.ts` path.
4. Implement the smallest cohesive change. Reuse UI-kit/theme pieces and update both language resources when appropriate. Keep node/item IDs stable for English overlays.
5. Add a behavior test when logic changes; use `hooks/usePoll.test.ts` as the existing testing pattern. Run affected checks in `.claude/rules/testing.md` and `.claude/rules/lint.md`.
6. Return changed behavior, exact files, commands/results and remaining manual checks. Do not publish, deploy or claim medical validation.

Example: `/tutorial-change Add a regression test that leaving and reopening the tutorial resets progress; preserve production code unless the test demonstrates a bug.`
