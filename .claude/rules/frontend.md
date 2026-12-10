---
paths:
  - "apps/web/src/**/*"
  - "apps/web/public/**/*"
---
# Public React tutorial

- Keep route pages under `src/pages/<Name>/` with their existing exports. Reuse `pages/components/ui-kit/` (FlowPageShell, StepNavActions, YesNoChoice, FlowAccordion) before introducing parallel controls.
- Keep progression in `hooks/usePoll.ts`, rendering in `pages/Flow/Flow.tsx`, data in `data/tutorial-flow.ts`. Preserve backward navigation and terminal acknowledgement; branch lengths differ, so do not invent a fixed progress total.
- Tutorial progress is ephemeral; do not add localStorage, accounts or API calls without a product requirement.
- General UI text uses `locales/uk/translation.json` and `locales/en/translation.json`. Ukrainian flow copy lives in tutorial data; English overlays use `locales/en/flow.json` and `i18n/localizeFlowNode.ts`, keyed by node/item IDs. Preserve IDs and fallback behavior.
- Reuse `theme/tokens.ts` and MUI theme variants. Check narrow screens, keyboard operation, accessible button names and image alternatives when changing UI.
- For image changes, use existing local assets where suitable and update `public/images/flow/ATTRIBUTIONS.md` when introducing licensed media.
