---
name: tech-docs
description: "Write and review clear, single-purpose technical documentation, READMEs, RFCs, guides, PR descriptions, and commit messages. Separates document modes (tutorial, how-to, reference, explanation), enforces direct reader-focused prose, atomic step-by-step instructions, and unambiguous syntax. Use when asked to \"tech-docs\", \"write docs\", \"review this README\", \"structure an RFC\", or \"clean up a PR description\"."
---

# Tech Docs

Optimize technical writing for fast scanning and zero guesswork.

Core habits:
- Cut every word that adds no information.
- Use plain, everyday verbs (`use`, not `utilize`; `start`, not `initialize` when talking to a user).
- Name the real symbol, file path, flag, or command instead of describing it vaguely.
- Define any project-specific term or pattern the first time it appears.
- When a rule makes a specific sentence awkward, rewrite the sentence cleanly rather than forcing the rule.

## 1. Pick One Document Mode First

Read [references/modes.md](references/modes.md) for templates and boundaries.

One document serves one purpose. Do not mix modes in the same page. If a page tries to do two jobs (for example, a setup tutorial mixed with a full CLI flag table), split the sections and link them.

- **Tutorial (learning by doing):** State what the reader will build. Give concrete steps that each produce a visible outcome, and tell the reader what they should see. Keep background theory to one short clause and link to an explanation page.
- **How-to (steps to finish a task):** Name the document after the task. Assume basic competence, stick to actions, and allow branches when real variants exist.
- **Reference (facts for lookup):** Describe behavior accurately and completely with zero opinion. Mirror the structure of the API, CLI, or config being documented.
- **Explanation (context and why):** Focus on one bounded topic: architecture, design trade-offs, history, constraints, and alternatives. Opinion and rationale belong here and nowhere else.

*(PR descriptions and commit messages follow Sections 2 through 5 below, not the four-mode split.)*

## 2. Write Directly to the Reader

- Address the reader as `you` in the present tense.
- Use active voice and name the actor unless the actor is unknown or irrelevant.
- Write procedures as direct commands. Put conditions and warnings **before** the step they apply to, and present the common case first.
- Omit hollow fillers and false reassurance in procedures (`simply`, `just`, `easily`, `quickly`, `please`).
- Avoid meta-announcements ("In this section we will...") and repetitive sentence openers.
- Write descriptive link text that states the destination (never "click here" or "see link").
- Make headings state the point in sentence case. Use one `#` heading per page and never skip heading levels.
- Use numbered lists for ordered steps and bulleted lists for unordered items. Introduce every list with a complete sentence and keep list items grammatically parallel.
- Put code, paths, flags, and commands in inline code font. Put UI labels in bold. Avoid trailing `etc.`.

## 3. Keep Instructions Atomic and Scannable

- Put **one instruction per sentence** in procedures and **one core idea per sentence** everywhere else.
- Keep procedural sentences under ~20 words and prose sentences under ~25 words. Vary sentence length naturally so paragraphs do not feel robotic.
- Use one consistent word per action and one consistent name per component throughout the document.
- Prefer concrete failures or numbers over vague warnings (write "renaming the column breaks existing queries", not "schema changes can cause issues").
- Keep articles (`the`, `a`, `an`) and structural connectors (`that`) when dropping them creates ambiguity.

## 4. Eliminate Ambiguity

- Place modifiers (`only`, `not`, `also`) directly next to the word they modify.
- Break up long noun chains (turn "default webhook retry interval configuration file" into "the config file for default webhook retry intervals").
- Make every pronoun (`it`, `they`, `this`, `which`) point to one unmistakable noun. Never use `this` or `which` to refer to an entire previous sentence.
- Avoid idioms, regional slang, figurative verbs, and Latin abbreviations (`e.g.`, `i.e.`, `viz.`). Write `for example` or `that is` instead.
- Use periods and commas instead of semicolons or em-dashes.

## 5. Repo, PR, and Commit Rules

- **PR descriptions:** Write a briefing a reviewer can read in under a minute: what changed, why, and how it was verified. Link long logs, benchmark tables, or commit lists instead of pasting them inline.
- **Commit messages:** State the concrete change in imperative mood; explain *why* in the body only when the diff alone does not show it.
- **Snippets and paths:** Match the target repository's existing code style and indentation. Verify that every file path, flag, command, and tree count is accurate at the current commit, and note the command that regenerates derived outputs when relevant.
- **UI copy is separate:** Product interface strings follow product UX/copy guidelines, not technical documentation rules.

## 6. Optional Handoff to `write-like-a-human`

- **Default:** Do **not** run `write-like-a-human` automatically. `tech-docs` runs standalone by default.
- **Opt-in only:** If the user explicitly asks to also run `write-like-a-human` (for example, `"with write-like-a-human"` or `"also run write-like-a-human"`), run `write-like-a-human` on the updated text after finishing Sections 1 to 5. If `write-like-a-human` is not installed, mention that briefly instead of failing.
