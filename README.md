# 111x Skills

A collection of reusable AI agent skills following the open **`SKILL.md`** standard. Built primarily for **Claude Code** and compatible with **Codex**, **Antigravity**, and **Grok CLI**.

## Installation

Requires Node.js (`npx`). Install all skills at once or pick individual skills using the [skills.sh](https://www.skills.sh/docs) CLI.

### Install all skills

```bash
# Project scope (current repo)
npx skills add 111x-SAS/skills

# Global scope (available across all projects)
npx skills add 111x-SAS/skills -g
```

### Install an individual skill

```bash
# Project scope
npx skills add 111x-SAS/skills --skill red-diff

# Global scope
npx skills add 111x-SAS/skills --skill red-diff -g
```

### Target a specific agent

```bash
# Claude Code
npx skills add 111x-SAS/skills -a claude-code

# Codex
npx skills add 111x-SAS/skills -a codex

# Antigravity
npx skills add 111x-SAS/skills -a antigravity
```

> **Note for Grok CLI:** Grok discovers skills in `~/.grok/skills/` (or `.grok/skills/`) and can also load `~/.agents/skills/` via the `[skills]` section in `~/.grok/config.toml`.

### Manage installed skills

```bash
npx skills list      # List installed skills
npx skills check     # Check for updates
npx skills update    # Update installed skills to latest
```

---

## Available Skills

| Skill | Description | Individual install |
| --- | --- | --- |
| [`simplify-first`](skills/simplify-first/SKILL.md) | Removes dead weight, single-caller wrappers, redundant state, and legacy internal shims before building or refactoring, keeping one source of truth and the smallest effective change. | `npx skills add 111x-SAS/skills --skill simplify-first` |
| [`trim-diff`](skills/trim-diff/SKILL.md) | Trims bloated or over-defensive code from a branch diff before committing (abnormal try/catch, `any` casts, deep nesting, dead branches) without changing behavior, reruns checks, and automatically runs `code-speaks` if installed. | `npx skills add 111x-SAS/skills --skill trim-diff` |
| [`code-speaks`](skills/code-speaks/SKILL.md) | Deletes needless comments, commented-out code, and unsafe lint/type suppressions while keeping 5 strict exceptions, applies minimal root-cause fixes to unclear code, and proposes tests, types, or lint rules to replace "do not remove" comments. | `npx skills add 111x-SAS/skills --skill code-speaks` |
| [`red-diff`](skills/red-diff/SKILL.md) | Adversarial multi-model diff and design review. Independent reviewers attack the change, proofs are re-run, and one consolidated verdict (`Must Fix`, `Evaluate`, `Heads Up`, `Rejected`) is returned without modifying code. | `npx skills add 111x-SAS/skills --skill red-diff` |
| [`write-like-a-human`](skills/write-like-a-human/SKILL.md) | Strips AI writing habits (em-dashes, buzzwords, filler, chatbot phrasing) from docs, READMEs, PRs, emails, and copy in English and Spanish while preserving meaning, tone, and code blocks. | `npx skills add 111x-SAS/skills --skill write-like-a-human` |
| [`tech-docs`](skills/tech-docs/SKILL.md) | Writes and reviews single-purpose technical documentation (tutorial, how-to, reference, explanation), READMEs, RFCs, PR briefings, and commit messages for fast scanning and zero guesswork. | `npx skills add 111x-SAS/skills --skill tech-docs` |
| [`say-it-simply`](skills/say-it-simply/SKILL.md) | Restates the last reply or pasted technical text in short, plain everyday language without jargon, while keeping facts and risks intact (with optional audience or length limits). | `npx skills add 111x-SAS/skills --skill say-it-simply` |
| [`what-now`](skills/what-now/SKILL.md) | Read-only catch-up since your last real chat message: checks live PR/CI/worker state, summarizes what changed in plain language (using `say-it-simply` style if installed), and lists only the decisions that need you. | `npx skills add 111x-SAS/skills --skill what-now` |
| [`orca-deck`](skills/orca-deck/SKILL.md) | Builds a private local web button deck (with optional Tailscale access) that wakes one or more Orca bots via Orca webhook automations, keeping webhook URLs out of chat and browser code and verifying delivery with the Orca CLI. | `npx skills add 111x-SAS/skills --skill orca-deck` |

---

## Adding a New Skill

1. Create a folder under `skills/` using lowercase kebab-case: `skills/<skill-name>/`.
2. Copy `templates/SKILL.template.md` to `skills/<skill-name>/SKILL.md` and fill in `name`, `description`, and instructions.
3. Put optional supporting files in `references/`, `scripts/`, or `assets/` inside that skill's folder.
4. Write all Markdown in plain ASCII (no em-dashes, smart quotes, or Unicode arrows) to keep files clean across terminals and agents.
5. Add the new skill to the **Available Skills** table in this `README.md` (and `.claude-plugin/marketplace.json` if applicable).

> **Important:** This repository is public. Never commit secrets, tokens, internal URLs, or private client details.

## License

[MIT](LICENSE)
