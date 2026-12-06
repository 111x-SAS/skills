---
name: trim-diff
description: "Trim bloated, redundant, or over-defensive code from a branch diff before committing without changing behavior. Removes abnormal try/catch blocks, type-bypass casts (any), deep nesting, dead branches, empty wrappers, and out-of-scope edits, then reruns checks. Automatically delegates comment cleanup to code-speaks if installed. Use when asked to \"trim-diff\", \"trim this diff\", \"clean up the diff\", \"debloat this branch\", or before committing."
---

# Trim Diff

Remove unnecessary code bloat introduced on the current branch before committing. Keep behavior intact, keep edits minimal, verify every change with local checks, and leave a leaner diff that matches the surrounding codebase.

## 1. Frame the Scope

- If the user names specific files, directories, or a commit range, restrict edits strictly to that scope.
- Otherwise, scope to the current branch diff against its base branch (the PR base branch if known, otherwise the branch it was cut from, otherwise the repository's default branch `main` or `master`), including staged and unstaged changes in the working tree.
- Honor explicit modifiers:
  - If the user says `code only` or `skip comments`, do not run `code-speaks` in Step 4 and leave comment cleanup out of scope.

## 2. Inspect and Trim Code Bloat

Read [references/patterns.md](references/patterns.md) for concrete cut vs. keep boundaries.

Review only the lines introduced or modified in scope and apply minimal, targeted edits for:

1. **Over-defensive checks and abnormal `try/catch` blocks:** Remove redundant null/type guards on trusted internal code paths and `try/catch` blocks that only swallow, log-and-rethrow unchanged, or guard code that cannot fail in context. Keep legitimate boundary validation (HTTP/CLI/user input, external I/O, parsing).
2. **Type-system bypasses:** Replace `any` casts, `as unknown as X`, or weak wildcard types introduced solely to silence the compiler with accurate types inferred from the codebase.
3. **Deep nesting and padded control flow:** Flatten nested `if/else` pyramids with early returns or guard clauses. Collapse single-use temporary variables and passthrough wrappers that add indirection without clarity.
4. **Dead branches and phantom compatibility:** Remove unreachable branches, unused imports/parameters, fallback paths with no callers, and unrelated formatting or incidental edits outside the branch's purpose.
5. **Local style mismatches:** Align with existing conventions in the file and surrounding module. Reuse existing project helpers instead of duplicating small utilities.
6. **Obvious inline comment noise (only if `code-speaks` is NOT installed):** Strip trivial narrating comments newly added in the diff. If `code-speaks` is installed, leave comment auditing for Step 4.

## 3. Guardrails and Verification

- **Behavior unchanged:** Do not alter observable behavior unless fixing an obvious bug introduced in the diff.
- **Minimal footprint:** Prefer small, focused trims over rewriting whole files or refactoring untouched code.
- **Rerun checks:** After editing, run the project's relevant verification commands for the touched files (unit tests, typecheck, linter).
- **Automatic rollback on failure:** If any check fails because of a trim edit, revert that edit immediately and re-verify until checks pass.

## 4. Optional Handoff to `code-speaks`

Unless the user passed `code only` or `skip comments`:

- Check whether the `code-speaks` skill is available in the current agent's skill list (or installed under `.agents/skills/code-speaks`, `~/.agents/skills/code-speaks`, `.claude/skills/code-speaks`, `~/.claude/skills/code-speaks`, `.grok/skills/code-speaks`, or `~/.grok/skills/code-speaks`).
- **If `code-speaks` is installed:** Automatically run `code-speaks` on the **exact same scope** after Step 3 passes so comments, suppressions, and constraint notes get a dedicated fresh-eyes audit.
- **If `code-speaks` is not installed:** Skip this step cleanly and finish with Step 5.

## 5. Summary

Keep the final response concise (1 to 3 sentences):
- State what was trimmed (or say the diff was already clean).
- Report the verification checks run and their pass/fail status (including any reverted edit).
- Note whether `code-speaks` ran automatically.
