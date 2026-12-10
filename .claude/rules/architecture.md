---
paths:
  - "apps/**/*"
  - "packages/**/*"
  - "turbo.json"
  - "pnpm-workspace.yaml"
---
# Architecture boundaries

- Public flow: `apps/web/src/pages/Flow/Flow.tsx` → `hooks/usePoll.ts` → `data/tutorial-flow.ts`. `api/poll.types.ts` supplies types; this does not imply a network dependency.
- `App.tsx` owns routes; `layout/Layout.tsx` bridges navigation callbacks. Preserve cleanup when registering flow navigation.
- Legacy HTTP clients live in web `src/api/`; legacy persistence belongs to API feature services. Do not mix those paths into the public tutorial.
- Keep Nest controller → service → repository/DTO boundaries; auth, users and poll own their feature modules.
- Do not create a shared package merely to remove similar-looking legacy/current data. Establish a real shared contract first. Never cross-import app source.
- Update the relevant architecture docs when behavior changes; do not rely on historical route tables over executable code.
