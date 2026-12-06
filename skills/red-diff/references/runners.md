# Multi-Model Reviewer Dispatch Guide

`red-diff` is runtime-agnostic. Detect what is available in the current environment and dispatch **2 to 4 independent, read-only reviewers in parallel**.

## 1. Detect Available Runners

Before fanning out, check which tools/CLIs exist in the environment (do not fail if some are missing):

```bash
for cmd in claude codex gemini grok; do
  command -v "$cmd" >/dev/null 2>&1 && echo "available: $cmd"
done
```

Also check whether the host agent supports native parallel subagents with model selection (e.g., Claude Code `Agent` tool, Antigravity `invoke_subagent`, Codex `spawn_agent`).

## 2. Choose the Dispatch Strategy

Pick the richest strategy supported by the current environment:

### Strategy A: Native Multi-Model Subagents (Preferred when supported)
- **Claude Code:** Spawn parallel subagents (read-only / plan / general-purpose instructed not to edit) across distinct models (e.g., `opus`, `sonnet`) and optionally pair with an external CLI (`codex`, `gemini`, `grok`) in parallel.
- **Antigravity:** Spawn parallel read-only `research` subagents (or distinct models if configured) plus any available external CLIs.
- **Codex / Grok CLI:** Spawn native subagents if supported, and combine with other installed CLIs.

### Strategy B: External Agent CLIs in Parallel (Cross-Vendor Diversity)
When multiple vendor CLIs are installed and authenticated, pass the diff (or a temporary diff file in `/tmp/red-diff-<id>.patch`) plus the brief to each CLI in non-interactive, read-only mode in parallel:

- **Claude Code CLI:** `claude -p "<brief + diff path>" --permission-mode plan` (or read-only tools)
- **Codex CLI:** `codex exec --sandbox read-only "<brief + diff path>"`
- **Gemini CLI:** `gemini -p "<brief + diff path>"`
- **Grok CLI:** `grok -p "<brief + diff path>"`

> Always verify the exact flags supported by the locally installed CLI version (`<cli> --help`) if a command fails, and never pass flags that allow auto-editing project files. If a CLI is not authenticated or times out, skip it cleanly and note it in the `Reviewers` section of the final report.

### Strategy C: Single-Model Fallback (Guaranteed to Work Everywhere)
If only one model/runtime is available (no extra CLIs and no multi-model subagent support), run **3 independent passes** (in parallel subagents if available, or sequentially with isolated prompts) using three distinct adversarial lenses:
1. **Correctness & Regressions**
2. **Security & Data Integrity**
3. **Contracts, Concurrency & Failure Modes**

State clearly in the final report's `Reviewers` section whether findings came from multiple distinct models or single-model multi-lens passes.

## 3. Isolation & Cleanliness Rules

- Never modify tracked files in the user's working tree.
- If you save the diff to a temporary file for external CLIs, place it in `/tmp/` and remove it after synthesis.
- If a reviewer writes a quick reproduction script to prove a bug, it must run in `/tmp/` or via an inline command (`node -e`, `python3 -c`, `pytest ...`) without leaving untracked files in the repository.
