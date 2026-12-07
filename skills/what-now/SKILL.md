---
name: what-now
description: "Catch the user up on everything that changed since their last real message in a long or multi-agent chat, verify live PR/CI/worker status without modifying anything, and surface only the decisions that require the user. Uses plain human language (reusing say-it-simply style if installed) and compact visuals only when they clarify relationships or numbers. Use when asked \"what-now\", \"what now?\", \"catch me up\", \"what needs me?\", or \"what happened while I was away?\"."
---

# What Now

Give the user a fast, read-only catch-up on everything that changed since their last real message in this chat, and present every decision that only they can make so they can decide directly from your reply.

**Hard rule:** Keep this turn strictly read-only. Do not modify files, start background jobs, merge PRs, or post external comments.

## 1. Anchor the Window and Gather Live State

1. **Find the anchor:** Locate the last real message written by the user before this request. Ignore system notifications, cron wakeups, and subagent reports. Assume the user remembers their last message and nothing after it.
2. **Collect what changed since then:** Gather your own work, subagent/worker reports, and messages from other participants since the anchor.
3. **Verify live status (never trust stale chat logs):**
   - Check the current state of every PR, branch, or CI run touched in this chat (for example via `gh pr view`, `gh pr checks`, `git status`).
   - Check live subagents/workers. When running inside an Orca environment where `orca` is available, check `orca bot work list` and `orca bot item list` if relevant.
   - Cross-check any numbers or statuses you report against live facts. If an earlier chat report is now outdated, correct it explicitly.

## 2. Separate What Happened from What Needs the User

An item belongs under **Needs your call** only when **only the user** can take the step:
- A product, UX, or design choice.
- An approval or merge decision.
- An irreversible or externally visible action (deploy, push, delete, send message).
- Access, credentials, or context the agent does not have.

Rules for filtering:
- Include unresolved calls still waiting on the user even if they were raised before the user's last message.
- Never list work the agent can still do itself as a user decision.
- Never invent a decision just to fill the section. If nothing needs the user, say so in the first line.

## 3. Match Voice and Language

- Reply in the language the user is using in this conversation.
- **Voice (`say-it-simply` integration):** If the `say-it-simply` skill is installed, apply its plain-language voice (no jargon, short sentences, preserve real risks and facts) to this reply while keeping `what-now`'s catch-up task. If `say-it-simply` is not installed, follow the same plain-language standard directly:
  - Say what changed for users, not internal implementation steps ("the tests pass", not "CI is green").
  - Omit commit hashes, raw file paths, build numbers, and shell commands unless the user needs one to act.
  - Refer to each PR, branch, or task by a plain name the user recognizes.

## 4. Structure the Reply

Read [references/format.md](references/format.md) for the exact layout, grouping rules, and visual criteria.

Honor explicit modifiers:
- If the user asks for `decisions only`, skip the progress recap and list only the opening status line plus **Needs your call**.
- If nothing changed and nothing waits on the user, say so in one sentence and stop.

Default order:
1. **Opening line:** One short sentence stating how many calls wait on the user (or that nothing waits on them).
2. **What happened** *(keep under ~100 words, shorter when little happened)*: Existing screenshots/visuals first (if any), then one plain spoken-style bullet per requested task stating the outcome and real status (done, still running, failed, or not checked). Never mark an item done if it still waits on the user. Add one short line for any remaining work the agent can handle on its own.
3. **Needs your call:** Every decision the user owns, with enough evidence, impact, risk, and recommendation to decide without leaving the chat.

## 5. Visuals (Only When They Add Clarity)

Use a visual only when a picture communicates faster than sentences (a PR dependency chain, before/after of a fix, architecture flow, side-by-side options, or a small chart of real numbers). Never draw a plain status list or unconnected boxes, and never duplicate the same facts across text and visuals.

- **Existing captures:** Embed screenshots or recordings produced by the work when the client supports inline media. If a visual UI change has no capture yet, note "No screenshot yet" and describe the visible change in one phrase.
- **Diagrams and charts (portable across environments):**
  - When running inside **Orca** with inline visuals available (`orca-chat-visuals`), use an Orca inline visual if a chart or visual comparison truly clarifies the decision.
  - In any other environment (Claude Code, Codex, Antigravity CLI, Grok CLI), use a compact **Mermaid** diagram (at most 6 nodes, short plain labels of under 8 words each).
- Never invent numbers or fabricate screenshots that were not actually captured.
