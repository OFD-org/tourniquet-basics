# Quality commands (run from repository root)

Read package scripts before running them. Current root `pnpm lint` delegates to Turbo: web lint is an echo placeholder and API lint uses `--fix`. Use these non-mutating checks for review instead:

```sh
pnpm --filter @tourniquet/web exec eslint src --ext .ts --ext .tsx
pnpm --filter @tourniquet/api exec eslint src --ext .ts
pnpm --filter @tourniquet/web exec tsc --noEmit
pnpm --filter @tourniquet/api exec tsc --noEmit --incremental false
```

Backend parser resolution depends on running in its package; `pnpm --filter ... exec` supplies that working directory. Do not run API ESLint from the repository root with the wrong tsconfig.

Web uses the CRA `react-app` / `react-app/jest` configuration in its package.json. API uses `.eslintrc.js` with TypeScript and Prettier. These are ESLint 8-era configurations; do not silently migrate them to flat config.

For intentional formatting, scope it to touched files and inspect the resulting diff. Report existing lint errors separately instead of sweeping the codebase or disabling rules. No markdown linter is currently configured.
