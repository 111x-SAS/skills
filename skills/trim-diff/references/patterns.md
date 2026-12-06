# Trim Diff Patterns (Cut vs. Keep)

Use this reference to separate real code bloat from legitimate safety checks.

## 1. Over-Defensive Checks and Abnormal `try/catch`

**Cut:**
- Null/undefined checks on values already guaranteed non-null by the type system or immediate caller in internal code.
- `try/catch` blocks around pure in-memory logic that cannot throw, or catch blocks that only `console.error` and return `undefined` silently.
- Redundant re-validation of an object that was already parsed/validated one layer up in the same call chain.

**Keep:**
- Validation at trust boundaries: HTTP handlers, webhook payloads, CLI arguments, environment variables, database/JSON parsing, and third-party API responses.
- `try/catch` blocks around real failure-prone I/O (network, filesystem, external processes) that perform meaningful recovery, translation, or cleanup.

## 2. Type Bypasses

**Cut:**
- `as any`, `as unknown as Foo`, `@ts-ignore`, or Python `Any` / `# type: ignore` introduced on new code just to make a build pass quickly.
- Widening a strict union or interface to `Record<string, unknown>` when the concrete shape is already known.

**Keep:**
- Narrow, documented type assertions at an untyped external boundary where the runtime check happens right next to the cast.

## 3. Deep Nesting and Padded Flow

**Cut:**
- 3+ levels of nested `if/else` that become flat and obvious with early returns:
  - Prefer: `if (!user) return null;` at the top over wrapping the entire function body in `if (user) { ... }`.
- Single-use variables that merely alias an already clear expression right before returning it (`const result = computeTotal(items); return result;`).
- Thin wrapper functions that only forward arguments to a single call with no added semantics, validation, or reuse.

**Keep:**
- Named intermediate variables when they clarify a complex formula, prevent duplicate work, or improve stack traces/debugging.
- Small wrappers that define an intentional abstraction boundary or are called in multiple places.

## 4. Dead Code and Incidental Diffs

**Cut:**
- Unused imports, unused local variables, unreachable `else` branches after `return`/`throw`.
- Backwards-compatibility shims or fallback branches for formats/flags that do not exist in the repo.
- Unrelated edits in files you barely touched (reformatted unrelated functions, reordered imports in untouched areas).

**Keep:**
- Explicit deprecation or compatibility paths required by an active public API, migration window, or stated task requirement.

## 5. Local Consistency and Duplication

**Cut:**
- Small helper functions added in the diff that duplicate utilities already present in the codebase (`formatDate`, `slugify`, `clamp`, error builders).
- Coding patterns that clash with the surrounding file (e.g., introducing a class where the module uses plain functions, or raw `fetch` where the repo wraps requests in an API client).

**Keep:**
- New patterns that are explicitly the purpose of the branch (e.g., migrating a module to a new client).
