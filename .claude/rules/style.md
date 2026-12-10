---
paths:
  - "apps/**/*.ts"
  - "apps/**/*.tsx"
  - "apps/**/*.css"
---
# Existing style

- Follow `docs/CLEAN_CODE.md`: intention-revealing names, functional React components, `use*` hooks, Nest `*.service.ts` / `*.dto.ts` conventions, typed boundaries and explicit error handling.
- Match neighboring code; avoid whole-file reformatting. Web commonly uses two spaces; backend ESLint's Prettier rule specifies four spaces, double quotes, semicolons and ES5 trailing commas.
- Prefer `unknown` plus narrowing to new `any`, even though backend lint permits `any`. Do not claim backend TypeScript is strict: its config disables several strict checks; web enables strict mode.
- Do not weaken TypeScript, disable lint broadly or add dependencies to make a focused change pass.
