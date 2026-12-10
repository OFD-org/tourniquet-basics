---
name: review-change
description: Reviews a tourniquet-basics diff for functional regressions, local tutorial boundaries, localization and legacy API authorization. Use for a requested code or pre-PR review; produces findings without editing.
---
# Review a change

Read the diff against the agreed base, `CLAUDE.md` and applicable scoped rules. Trace callers before judging behavior. Do not edit during a review unless separately asked.

Prioritize concrete defects:

- Public flow accidentally imports auth/network behavior, persists answers or breaks reset/back/completion semantics.
- Node IDs, edge targets or translated item IDs diverge; clinical wording/branching changes without explicit scope and content review.
- UI bypasses existing navigation registration cleanup, accessibility or UK/EN resources.
- Legacy API trusts client ownership, skips expected-node checks or treats JWT as admin authorization. Check DTO execution, not just decorators.
- A claimed quality gate is an echo, auto-fix command, absent test suite or unexecuted CI job.

For each finding give severity, file/line, reproduction or triggering condition, user impact and a focused remedy. Separate introduced defects from pre-existing issues. End with actual verification evidence and remaining risk; if no findings, say so without inventing problems. Do not deploy, merge or post externally without authorization.
