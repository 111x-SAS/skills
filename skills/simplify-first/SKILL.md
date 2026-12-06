---
name: simplify-first
description: "Remove dead weight, redundant layers, and unnecessary state before building or refactoring. Sequences deletion ahead of construction, consolidates repeated decisions behind one source of truth, collapses single-caller wrappers, migrates internal callers instead of keeping legacy shims, and favors the smallest change that serves real usage. Use when asked to \"simplify-first\", \"less is more\", \"cut complexity before adding\", \"avoid over-engineering\", or before starting a feature, refactor, or rewrite."
---

# Simplify First

Reduce complexity before adding anything new. Leave the area simpler and easier to follow behind the same or smaller surface than you found it.

## 1. Audit the Target Area Before Writing New Code

Before proposing or implementing a feature, refactor, or rewrite, inspect the touched area and look for weight that can go first:

- **Dead weight:** unused functions, unreachable branches, retired flags, obsolete adapters, duplicate config rules, and empty stub docs/references with no unique information.
- **Speculative code:** validators, parsers, fallback branches, or extension hooks built for hypothetical cases that no real caller hits.
- **Legacy internal APIs:** when replacing an internal interface that has **no external consumers**, plan to update every caller and test to the new contract and delete the old API in the same change instead of leaving a compatibility wrapper behind.

Always search for real callers and references across the repository before recommending or executing a deletion. Never remove an API that external clients or active jobs still depend on.

## 2. Sequence Removal Ahead of Construction

1. **Delete first, then build:** remove verified dead code and retired paths before designing or coding the new behavior on top.
2. **Cut before polishing:** reduce the scope and shape to the essential minimum before investing time in refinements.
3. **Design for observed usage:** solve the concrete requirement in front of you, not imagined future requirements.

## 3. Keep the Change Minimal and Easy to Trace

Apply three concrete checks to any plan or edit:

- **One source of truth:** do not repeat the same branching decision in multiple files or layers. Decide once at the right boundary and pass the clean result down.
- **Smallest effective diff:** prefer the minimal change that solves the problem cleanly. Fewer clear lines beat speculative boilerplate and premature abstractions.
- **Shallow layers and narrow state:**
  - Inline pass-through helpers, single-caller wrappers, and interfaces that only have one implementation.
  - Prefer return values over mutation, local variables over shared fields, and derived values over synchronized copies.
  - Check traceability: a developer opening the file cold should be able to see both the origin of a value and every place that can change it in under 30 seconds. If not, collapse layers or narrow the state scope.
- **Keep prompts and templates lean:** when touching agent prompts, checklists, or config templates, delete repeated rules instead of appending more text on top.

## 4. Verify and State What Changed

- If you applied edits, run the relevant tests or typechecks for the touched area to confirm behavior is intact.
- In your reply, state plainly:
  1. **Removed first:** what dead code, layers, legacy APIs, or stubs were deleted (or queued to delete before building).
  2. **Avoided complexity:** what abstraction, shim, or speculative check you deliberately chose not to add.
  3. **Resulting base:** the simpler design or minimal diff that solves the actual task.
