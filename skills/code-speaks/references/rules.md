# Code Speaks Rules

Default stance: **good code does not need narration.** Every comment inside the scope must earn its place through one of the five exceptions below. Otherwise it is deleted, or the code is improved so the comment is unnecessary.

## The 5 Allowed Exceptions (Keep List)

A comment survives **only** if it clearly fits one of these categories:

1. **Legal / License Headers**
   - Copyright notices, SPDX identifiers (`// SPDX-License-Identifier: MIT`), or required third-party attribution headers.
2. **External Constraints We Cannot Change**
   - Non-obvious behavior forced by a third-party library, OS/browser quirk, external API bug, or wire protocol outside our control.
   - *Test:* Can we fix or rename our own code to make this obvious? If **yes**, it does **not** qualify. Delete the comment and flag the symbol **`REFACTOR`**.
3. **Public API Documentation Contracts**
   - Docstrings, JSDoc, TSDoc, or GoDoc comments that define the public contract of an exported symbol, library function, CLI flag, or schema field (especially when consumed by IDE hovers or doc generators).
   - *Exclude:* Redundant docblocks on private helpers that merely repeat the function name and parameter types.
4. **Issue / RFC / Spec Links for Unexpressible Constraints**
   - Short links to a tracker ticket, RFC, or upstream bug explaining *why* a deliberate decision exists when code alone cannot express it (e.g., `// Upstream bug: https://... (remove once v4 ships)`).
5. **Format-Only or Defective-Rule Suppressions**
   - `// prettier-ignore` or formatting directives (`# fmt: off`) where machine formatting would harm readability (e.g., aligned matrices/tables).
   - Lint suppressions **only** when the rule is strictly stylistic or a confirmed false positive in the linter itself.

## What Always Gets Deleted

- **Narration comments:** restating what the next line does (`// Fetch user`, `// Increment counter`, `// Return early if empty`).
- **Section banners and visual dividers:** `// ===== Helpers =====`, `// --- Types ---`.
- **Commented-out code:** dead blocks, old implementations, debug logs left commented out (Git history preserves old code).
- **Changelog / diary comments:** `// Added by Alice on 2026-05-01`, `// Updated for ticket #123` (belongs in commit messages).
- **Apology / deferral comments without a real fix:** `// Hacky, clean up later`, `// Fine for now`, `// Probably safe`. Delete and flag **`REFACTOR`** if the underlying code is genuinely broken or unclear.
- **Long prose explaining our own confusing code:** never shorten or polish an excuse. Delete the comment and flag the exact symbol **`REFACTOR`** so the code itself becomes clear.

## Linter, Type, and Compiler Suppressions

Audit every suppression in scope (`@ts-ignore`, `@ts-expect-error`, `eslint-disable`, `# type: ignore`, `# noqa`, `// nolint`, `#[allow(...)]`, etc.):

- Look up what the suppressed rule checks.
- If the rule guards **correctness, type safety, security, or resource hygiene** (e.g., unsafe `any`, exhaustive deps, unhandled promises, SQL/XSS checks), **delete the suppression** and flag the exact symbol **`REFACTOR`**.
- Keep a suppression only if it is style-only or proven to be a genuine tool/upstream bug (with a one-line reason or link).

## Constraint Comments (`ENCODE` Candidates)

Watch for comments trying to enforce invariants through human memory:
- `// IMPORTANT: do not remove`
- `// Keep in sync with ...`
- `// Must run before ...`
- `// Do not change this string/order`

Trace the referenced symbol in the codebase first:
- If the constraint is real and belongs to our code, flag **`ENCODE`** so it can be replaced with a type, runtime check, test, or lint rule.
- If the constraint is caused by an external dependency we cannot control and verified active today, **Keep** it (Exception #2).
- If the claim is outdated, false, or unverifiable after checking the code, **Delete** it.

## Tie-Breaker Rule

When unsure after reading the surrounding code and tracing the referenced symbol, **do not keep the comment out of caution.** Delete needless prose, and flag real code problems as `REFACTOR` or `ENCODE`.
