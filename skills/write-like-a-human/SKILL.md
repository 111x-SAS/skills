---
name: write-like-a-human
description: "Strip AI writing habits from documentation, READMEs, PR descriptions, commit messages, emails, and product copy while keeping the original meaning and tone. Removes em-dashes, AI buzzwords, filler phrasing, chatbot openers/closers, and vague fluff in English and Spanish without touching code blocks or links. Use when asked to \"write-like-a-human\", \"write like a human\", \"humanize this text\", \"remove AI tone\", \"strip em-dashes\", or polish prose before publishing."
---

# Write Like a Human

Rewrite prose to remove AI writing tells while preserving the exact meaning, technical accuracy, and intended tone.

## 1. Frame the Target

- **Files or docs:** Edit the files the user names (README, RFC, changelog, landing copy, email draft).
- **Branch diff:** If the user asks to clean markdown or copy changes in a branch, edit only the prose modified in the current branch diff against its base branch. Leave untouched paragraphs alone.
- **Inline text:** If the user pastes text in chat (a PR description, commit body, Slack message, or email), return the cleaned version directly.
- **Language:** Preserve the language of the source text (English, Spanish, or another language). Never translate unless asked.

## 2. Protect Technical Content

Never alter:
- Fenced code blocks, inline code spans, shell commands, flags, or file paths.
- URLs, anchor links, YAML frontmatter keys, or structured data (JSON, TOML, env vars).
- Direct quotes, legal text, error messages, or proper product names.

## 3. Scan and Rewrite

Read [references/patterns.md](references/patterns.md) for the full checklist of patterns in English and Spanish.

Scan the target prose across five categories and rewrite each hit in plain language:

1. **Typography and formatting:** Replace em-dashes, en-dashes, and mid-sentence hyphens used as dashes with periods, commas, or parentheses. Use straight quotes. Remove decorative emojis and Unicode arrows in prose. Use sentence case for headings unless the file already uses title case consistently. Remove excessive bolding and redundant bold labels (`**Speed:** Speed improved...`).
2. **Cliche vocabulary and hollow metaphors:** Replace overused AI words (`delve`, `crucial`, `showcase`, `leverage`, `utilize`, `enhance`, `foster`, `landscape`, `pivotal`, `vibrant`, `seamless`, `robust`) and abstract metaphor nouns (`flywheel`, `paradigm`, `north star`, `substrate`, `synergy`) with concrete words.
3. **Formulaic sentence structures:** Cut "not just X, but Y", fake ranges ("from X to Y" without a real scale), forced lists of three, weak verbs ("serves as", "stands as", "boasts", "features" -> "is" or "has"), and tacked-on "-ing" clauses ("..., ensuring...", "..., highlighting...").
4. **Chatbot filler and hedging:** Delete praise openers ("Great question!"), throat-clearing ("It is important to note that", "In order to" -> "to"), vague attributions ("experts agree"), stacked hedges (keep at most one "may" when genuine uncertainty exists), generic conclusions, and sign-offs ("I hope this helps!", "Let me know if...").
5. **Clarity and specificity:** Prefer active voice, one idea per sentence, full sentences with articles and verbs, and consistent naming (one name per concept). Replace generic praise with concrete facts, mechanisms, or numbers. Cut any sentence that could be pasted unchanged into a different project's docs.

## 4. Guardrails

- **Keep facts exact:** Never invent metrics, drop caveats that matter, or change technical behavior described by the docs.
- **Keep the voice:** Match the author's intended register (casual Slack note vs. formal RFC vs. concise PR body). Do not make everything sound stiff.
- **Verify clean edits:** When editing files, check `git diff` to confirm no code blocks, links, or frontmatter were broken.

## 5. Output

- For **inline text**, output the cleaned text ready to paste (plus a 1-line note only if a factual ambiguity needs the author's input).
- For **file edits**, summarize the files updated and the main patterns removed in 1 to 3 short sentences.
