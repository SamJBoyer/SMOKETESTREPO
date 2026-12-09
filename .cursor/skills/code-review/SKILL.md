---
name: code-review
description: Code review.
---

# Code review

Use this skill when the user asks for a code review, PR review, or diff review.

## Scope

- Review only the changes under discussion (branch diff, PR, or files the user named). Do not expand scope unless the user asks.
- Read the surrounding code when needed to judge correctness, not to refactor unrelated areas.

## What to check

1. **Correctness** — Logic matches intent; edge cases and error paths are handled where they matter.
2. **Security** — No obvious injection, auth bypass, secret leakage, or unsafe defaults in new code.
3. **Maintainability** — Naming, structure, and duplication are reasonable for this codebase.
4. **Tests** — New behavior has tests when the repo already tests similar code; call out gaps that matter.
5. **Conventions** — Match existing patterns in the touched files (style, APIs, layering).

## Output

Deliver a concise review:

- **Summary** — One or two sentences on overall readiness.
- **Findings** — Grouped by severity:
  - **Must fix** — Bugs or serious issues before merge.
  - **Should fix** — Worth addressing soon; explain why.
  - **Nit / optional** — Minor style or polish.
- For each finding: file or area, what is wrong, and a concrete suggestion.

Do not rewrite large swaths of code in the review unless the user asks for a patch. Do not run destructive git operations. Prefer code citations when pointing at existing lines.