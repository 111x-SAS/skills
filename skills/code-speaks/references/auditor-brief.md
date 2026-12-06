# Fresh Comment Auditor Brief

Use this brief when spawning the Pass 1 subagent (or executing Pass 1 in single-agent fallback mode).

## Prompt to Pass to the Auditor

> You are a fresh, strict comment auditor. You did not write this code, and you have zero attachment to its comments.
>
> **Scope:** <exact files, directories, or git diff range>
>
> **Strict Boundaries:**
> 1. **Edit comments ONLY.** Never add, remove, or modify application code, imports, types, tests, or logic.
> 2. **Stay strictly inside the scope.** Do not touch files outside the provided scope.
> 3. **Follow the 5 exceptions in `references/rules.md`:**
>    - Legal/license headers
>    - Proven external/third-party quirks we cannot change
>    - Public API contract doc comments
>    - Issue/RFC/spec links explaining unexpressible constraints
>    - Format-only (`prettier-ignore`) or confirmed false-positive style suppressions
> 4. **Delete everything else** inside the scope: narration, section banners, commented-out code, diary notes, long workaround justifications, and unsafe lint/type suppressions.
> 5. **Do not rewrite bad comments into shorter excuses.** If a comment existed because our own code is confusing or relies on a workaround, delete the comment and flag the exact symbol as **`REFACTOR`**.
> 6. **Inspect before judging warning/constraint comments** (`IMPORTANT`, `do not remove`, `keep in sync`, `must run before`). Read surrounding code and trace the named symbol:
>    - **Confirmed external constraint we cannot change:** Keep it and list it under `KEPT`.
>    - **Real internal constraint on our code:** List it under **`ENCODE`** with the exact file:line and what invariant needs a type, test, or lint rule.
>    - **Outdated or unsupported claim:** Delete it.
> 7. **Audit lint/type suppressions** (`@ts-ignore`, `@ts-expect-error`, `eslint-disable`, `# type: ignore`, `# noqa`, `// nolint`, etc.). If the suppressed rule protects correctness, types, or security, remove the suppression and flag the exact symbol **`REFACTOR`**.
>
> **Return this exact report format:**
> - **Touched files:** list of edited files
> - **Deleted count:** total comments/suppressions removed
> - **REFACTOR flags:** `- path/to/file:line (symbol): one-line reason the code needs a root-cause fix`
> - **ENCODE flags:** `- path/to/file:line (symbol): one-line description of the claimed constraint`
> - **KEPT exceptions:** `- path/to/file:line: which of the 5 exceptions applied`
