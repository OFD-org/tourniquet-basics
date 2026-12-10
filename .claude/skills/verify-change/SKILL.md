---
name: verify-change
description: Selects and runs non-mutating checks for a tourniquet-basics change, distinguishing real checks, missing coverage and existing failures. Use before handing off changes or diagnosing validation failures.
---
# Verify a change

1. Inspect `git status --short`, the requested base and `git diff`. Read package scripts and applicable `.claude/rules/lint.md` / `testing.md`; do not assume root lint/test is a complete quality gate.
2. For documentation-only changes, check referenced paths, package names, commands, Markdown links and YAML frontmatter. For source changes run relevant lint, typecheck, tests and build. Never use `--fix`, `format`, `--passWithNoTests` or app startup to manufacture a green result.
3. If dependencies are missing, use the pinned pnpm version and frozen lockfile. Do not replace the lockfile or upgrade packages to repair unrelated failures.
4. On failure, identify whether the changed lines caused it. Compare with the base when needed without overwriting user work. Report pre-existing failures and stop unrelated remediation; continue independent checks.
5. Review the final diff for accidental source, generated output, lockfile or secret changes. Give commands, exit results, scope and unrun checks. Missing API tests and missing CI are explicit gaps, not passing checks.
