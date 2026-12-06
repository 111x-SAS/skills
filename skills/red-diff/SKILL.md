---
name: red-diff
description: "Adversarial multi-model diff and design review. Use when asked to \"red-diff\", \"red team this diff\", \"adversarial review\", \"multi-model review\", \"stress test this change\", or \"find blind spots\" before opening or merging a PR. Launches independent reviewers across available models/agents, verifies proof-backed findings, and returns one consolidated verdict without modifying project code."
---

# Red Diff

Run an adversarial, multi-model review against a diff, branch, file set, or design proposal. Independent reviewers try to break the change. The lead verifies evidence, merges overlapping root causes, and delivers one ranked verdict.

**Hard rule:** Never apply fixes to the user's code. Report findings only.

## 1. Frame the Scope and Intent

1. **Scope:**
   - If the user names specific files, commits, a PR, or a design doc, use that exact scope.
   - Otherwise, scope to the current branch diff from its merge base with the default base branch (`git merge-base HEAD main` or `master`), including staged and unstaged changes in the working tree.
2. **Intent:**
   - Summarize what the change is trying to accomplish in **one concise paragraph**, derived from the user's prompt, commit messages, PR description (if any), and the diff itself.
   - If the intent is genuinely ambiguous and affects whether behavior is a bug or expected, ask one brief clarifying question before fanning out.
3. **Tone / Focus:**
   - Honor any user constraints (e.g., "focus on security", "no nitpicks", "skeptical pass on migrations").

## 2. Select Reviewers (Portable Multi-Model)

Read [references/runners.md](references/runners.md) to pick the best available fan-out mechanism for the current environment.

- **Goal:** Launch **2 to 4 independent reviewers in parallel** so different models (or distinct adversarial lenses) attack the change without seeing each other's output.
- **Model priority (use what is installed/available):**
  1. Distinct models via native subagents (e.g., Claude Code subagents with different models) and/or locally installed agent CLIs (`claude`, `codex`, `gemini` / Antigravity, `grok`) running in non-interactive read-only mode.
  2. **Fallback (single-model environment):** If only one model/runtime is available, launch 3 independent parallel reviewers with distinct adversarial lenses:
     - **Lens A (Correctness & Regressions):** edge cases, state bugs, broken invariants, off-by-one errors, async/race conditions.
     - **Lens B (Security & Data Integrity):** injection, auth/authz gaps, secret leaks, destructive migrations, unvalidated input.
     - **Lens C (Contracts & Failure Modes):** API/type drift, backwards compatibility, partial failures, resource leaks, error handling.

## 3. Fan Out (Adversarial Brief)

Give every reviewer the **same scope**, the **one-paragraph intent**, and the criteria in [references/rubric.md](references/rubric.md), plus this brief:

> You are an independent adversarial reviewer. Your job is to break this change.
>
> - Treat the change skeptically. Look for real bugs, regressions, security flaws, broken invariants, or design holes that violate the stated intent.
> - **Prove what you can:** Whenever possible, prove a finding with a concrete reproduction (a failing test, a minimal repro command, or exact command output against the real code). If a finding cannot be executed directly (such as a design or concurrency flaw), cite exact file paths, line numbers, and a step-by-step failure trace.
> - **Do not edit project files.** Keep any temporary repro commands self-contained (or in `/tmp`) and leave the repository untouched.
> - **Zero nitpicks:** Omit style preferences, naming bikesheds, formatting, and speculative risks that require unrelated future changes.
> - **"No findings" is a valid and respected result.** Do not invent issues to look thorough.
>
> For each finding, report:
> 1. Short title
> 2. Exact file/line or design section
> 3. How it breaks the intent
> 4. Proof: exact command + observed output vs. expected output (or concrete step-by-step trace if non-executable)

Launch all reviewers in parallel and wait for them to finish.

## 4. Verify and Merge (Lead Synthesis)

Once all reviewers return:

1. **Verify executable proofs:** Re-run every reproduction command or test cited by a reviewer against the current tree.
   - If the command reproduces the failure and violates the stated intent, mark it **Verified (run-proven)**.
   - If the command fails to reproduce or does not violate the intent, downgrade or drop it and record why.
2. **Merge by root cause:** Combine findings that describe the same underlying bug. Track **which reviewers/models raised each finding independently**.
   - **Cross-model agreement (2+ models independently raising the same issue) is the strongest signal** and should be highlighted explicitly.
3. **Classify every surviving finding** using [references/rubric.md](references/rubric.md) into four buckets:
   - **Must Fix:** Proven bug, regression, security vulnerability, or clear intent violation. Fix before merge.
   - **Evaluate:** Real edge case, design weakness, or unverified-but-plausible risk worth weighing before shipping.
   - **Heads Up:** Minor caveat, tradeoff, or non-blocking observation worth being aware of.
   - **Rejected:** False positive, failed verification, nitpick, or out-of-scope claim (kept briefly for transparency with the reason it was rejected).

## 5. Output Format

Present one clean, skimmable report:

```markdown
## Red Diff Verdict

### Intent
<One-paragraph restatement of the change's intent and scope.>

### Reviewers
<List of models/CLIs or adversarial lenses that ran.>

### Must Fix
- **[Title]** (`path/to/file:line`) | *Found by: Model A, Model B* | *Proof: Verified by run / Trace*
  - **Impact:** How it breaks the intent.
  - **Evidence:** Exact command + key output (or concise failure trace).

### Evaluate
- ...

### Heads Up
- ...

### Rejected
- **[Title]** (*Found by: Model X*): Reason rejected (e.g., failed repro, nitpick, intentional per spec).

### Summary
<1-2 lines: ship-readiness recommendation. Say "No actionable findings" when Must Fix and Evaluate are empty.>
```

Never modify files in the repository as part of this skill. If the user wants fixes applied afterward, wait for them to ask.
