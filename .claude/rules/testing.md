# Verification by affected area

For web logic changes, run the existing CRA/Jest suite without watch mode:

```sh
pnpm --filter @tourniquet/web run test --watchAll=false --runInBand
pnpm build:web
```

Set `CI=true` for a CI-style run (PowerShell: `$env:CI = 'true'`; POSIX: prefix the command with `CI=true`). CRA treats build warnings more strictly in CI; report the environment used.

`apps/web/src/hooks/usePoll.test.ts` currently covers advancing/back, both q7 branches and edge targets. Extend meaningful cases for the behavior touched: reset on remount, back after completion, invalid answers, terminal nodes or localization where applicable. Do not change clinical edges merely to make a test pass.

For API work, run `pnpm build:api` and `pnpm --filter @tourniquet/api run test --runInBand`. Jest expects `src/**/*.spec.ts`; the inspected baseline contains none. Report “no tests found” as a coverage gap, not success. The `test:e2e` script refers to a missing `test/jest-e2e.json`; do not advertise a working E2E suite.

Public UI smoke: open Home → Start → `/flow`, advance/back, complete the changed branch, switch UK/EN, leave/reload and confirm progress resets. No auth/poll requests should appear in Network. Verify direct `/flow` navigation with the existing SPA rewrite for routing changes.

No `.github/workflows` are tracked in the inspected baseline. Vercel/Render deployment configuration is not evidence that lint/tests run in CI. Record each check as passed, failed or not run with a reason.
