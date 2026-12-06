# Red Diff Rubric

Use this rubric to separate real defects from noise during adversarial review and lead synthesis.

## What Counts as a Real Finding

Focus exclusively on issues that can break correctness, safety, or stated intent:

- **Correctness & Logic Bugs:** wrong conditions, off-by-one errors, broken state transitions, null/undefined dereferences, silent data truncation.
- **Regressions:** existing behavior, tests, callers, or API contracts broken by the diff.
- **Concurrency & Timing:** race conditions, stale closures, non-atomic read-modify-write, deadlocks, missing idempotency.
- **Security & Privacy:** auth/authz bypasses, injection (SQL, shell, XSS, template), path traversal, secret exposure, unsafe deserialization, missing tenant/user scoping.
- **Data Integrity & Migrations:** irreversible schema changes, lock-heavy migrations, missing backfills, partial write failures without rollback.
- **Resource & Failure Handling:** swallowed errors, unbounded memory/loops, leaked handles/listeners, missing timeouts on external calls.

## What to Omit (Zero Nitpicks)

Do **not** report:
- Formatting, whitespace, import ordering, or linter-enforced style.
- Subjective naming or "I would have structured this differently" preferences when the current code is clear and correct.
- Missing comments/docstrings unless public API docs are explicitly part of the intent.
- Hypothetical future-proofing ("what if someday we switch databases") unrelated to the current change.
- Pre-existing issues in untouched code, unless the diff directly triggers or worsens them.

## Verdict Buckets

| Bucket | Criteria | Action |
| --- | --- | --- |
| **Must Fix** | Proven by a failing run/repro, OR undeniable bug/security flaw/intent violation confirmed in code. High priority if raised by 2+ models independently. | Fix before merging. |
| **Evaluate** | Real edge case, fragile assumption, or meaningful design tradeoff that isn't a hard blocker but merits a deliberate decision. | Decide to fix now or explicitly accept. |
| **Heads Up** | Valid minor caveat, operational note, or follow-up item that does not block shipping. | Track or ignore at author's discretion. |
| **Rejected** | Failed to reproduce on re-run, contradicts the stated intent/spec, nitpick, or false positive. | No action; listed briefly with reason. |

## Signal Weighting

1. **Run-proven + 2+ models:** Highest confidence. Always **Must Fix**.
2. **Run-proven (1 model):** High confidence once lead re-runs and confirms it breaks intent. Usually **Must Fix**.
3. **Trace-only + 2+ models:** Strong signal for non-executable issues (design, concurrency, security). Usually **Must Fix** or **Evaluate**.
4. **Trace-only (1 model):** Scrutinize carefully; promote to **Must Fix** only if the code path undeniably fails. Otherwise **Evaluate**, **Heads Up**, or **Rejected**.
