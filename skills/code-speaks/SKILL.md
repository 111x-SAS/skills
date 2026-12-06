---
name: code-speaks
description: "Delete needless code comments, dead commented-out blocks, and unsafe lint/type suppressions; fix the underlying code that relied on prose; and propose tests, types, or lint rules to replace \"do not remove\" comments. Use when asked to \"code-speaks\", \"clean up comments\", \"strip noisy comments\", \"remove needless comments\", \"remove ts-ignore\", or before opening a PR."
---

# Code Speaks

Clean a diff or file set so the code explains itself. Delete needless comments, fix confusing code or workarounds that needed prose, and turn claimed constraints into real types, tests, or lint rules.

## 1. Frame the Scope

- If the user names specific files, directories, or a commit range, restrict edits strictly to that scope.
- Otherwise, scope to the current branch diff from its merge base with the default base branch (`git merge-base HEAD main` or `master`), including staged and unstaged working-tree changes.
- Honor explicit modifiers:
  - If the user asks for **`comments only`** (no logic edits), run Passes 1 and 2 only and list any `REFACTOR` and `ENCODE` items in the final report instead of changing application code.
  - If the user already approved encoding constraints in their prompt (e.g., *"turn 'do not remove' comments into tests"*), proceed directly in Pass 4 without pausing for confirmation.

## 2. Pass 1: Fresh Comment Audit (Comments Only)

Read [references/rules.md](references/rules.md) and [references/auditor-brief.md](references/auditor-brief.md).

- **Preferred (when subagents are available):** Spawn one fresh subagent (e.g., Claude Code `Agent`, Antigravity `invoke_subagent`, Codex `spawn_agent`) using the brief in [references/auditor-brief.md](references/auditor-brief.md) and passing the exact scope. A fresh reviewer who did not write the comments is far less likely to rationalize keeping them.
- **Fallback (single-agent environment):** Run a strict comments-only pass first following [references/auditor-brief.md](references/auditor-brief.md) without touching application code, inspect the resulting `git diff`, then move to Pass 2.

During Pass 1, the auditor may **only** delete comments and report flags (`REFACTOR`, `ENCODE`, `KEPT`). It must never edit application code or touch files outside the scope.

## 3. Pass 2: Lead Audit & Verification

Inspect the diff and report from Pass 1 carefully:

1. **Enforce boundaries:** Revert immediately if Pass 1 edited any application code or touched files outside the scope.
2. **Verify deletions against the keep list:** Restore a deleted comment **only** when there is concrete proof it matches one of the 5 allowed exceptions in [references/rules.md](references/rules.md). Never restore ambiguous narration or self-inflicted workaround prose.
3. **Catch missed suppressions:** Scan the scoped diff for remaining linter/type/compiler suppressions (`@ts-ignore`, `@ts-expect-error`, `eslint-disable`, `# type: ignore`, `# noqa`, `// nolint`, `#[allow(...)]`). If the suppressed rule catches real bugs, type errors, or safety issues, mark that symbol `REFACTOR`.
4. **Verify constraint & warning comments:** Before keeping or deleting any `IMPORTANT`, `WARNING`, `HACK`, or `do not remove` comment, trace the referenced symbol or call site in the codebase:
   - **Proven third-party/platform quirk we cannot change:** Keep it.
   - **Confusing behavior in our own code:** Delete the comment and mark **`REFACTOR`**.
   - **Internal invariant or ordering rule:** Mark **`ENCODE`**.
   - **Unverified or stale claim:** Delete it.

If Pass 1 violated boundaries (edited app code or escaped scope), revert its changes and re-run Pass 1 once with the exact violation called out. If it fails a second time, keep only valid comment edits and continue manually.

## 4. Pass 3: Fix Flagged Code (`REFACTOR`)

*(Skip this pass if the user requested `comments only`.)*

For each accepted `REFACTOR` flag:

1. Apply the **smallest root-cause fix inside the scope** so the code no longer needs a comment or suppression:
   - Rename unclear symbols or extract a well-named helper.
   - Delete dead branches or unused parameters.
   - Replace a workaround with the real API or fix the underlying type instead of keeping `@ts-ignore` / `eslint-disable`.
2. **Respect the fence:** Never bolt on symptom guards and never widen edits into unrelated files. If the true root cause lives outside the scope, land the cleanest minimal fix in scope and report the remaining work clearly.
3. Run the relevant fast tests or typechecks for the touched files (when available) to confirm behavior did not regress.

## 5. Pass 4: Encode Claimed Constraints (`ENCODE`)

For each `ENCODE` flag (`do not remove`, `must stay in sync with X`, `do not reorder`, `do not change wording`):

1. Identify the **cheapest in-scope enforcement** that makes the constraint impossible to violate silently, in order of preference: static type/schema, runtime assertion, unit test, or lint rule.
2. Unless the user already pre-approved encoding in their prompt, **propose each encoding and wait for confirmation** before writing new tests/rules.
3. Once approved, implement the enforcement and delete the comment. If declined (or out of scope), report the unenforced constraint clearly in the final summary with a brief sketch of how to enforce it later.

## 6. Output Report

Finish with a concise, scannable summary:

```markdown
## Code Speaks Summary

- **Files touched:** <count and list>
- **Comments deleted:** <count>
- **Comments restored (valid exception):** <count + brief reason, or 0>
- **Kept exceptions:** <brief list of kept comments and which exception applied>
- **Refactors applied:** <list of file:line root-cause fixes, or "None (comments-only mode)">
- **Constraint encodings:** <proposed or implemented type/test/lint replacements, or "None">
- **Open work (out of scope):** <any root causes outside scope, or "None">
```
