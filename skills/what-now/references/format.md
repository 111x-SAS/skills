# What Now Output Format

Spend words on decisions, not narration. The user should be able to act on every call directly from your reply without opening extra tabs.

## Length Guidelines

- **What happened:** Keep under 100 words (excluding embedded media), and shorter when little happened. Skip internal steps that changed nothing for the user.
- **Each decision item:** Aim for ~30 concise words. Scale the total reply naturally with the actual number of open calls. Never drop an item or replace a list with just a count or link to meet a word target.

## Section Templates

### 1. Opening Line

State the decision count up front:
- `"Two things need your call: approving the checkout PR and picking a retry strategy."`
- `"Nothing is waiting on you right now."`

### 2. What Happened

Lead with any existing screenshots or diagrams, then one bullet per task the user asked for:
- Write each line as natural speech: `"Search was slow because of a missing index; fixed and verified."` rather than `"Search investigation: done."`
- Note any bug found and fixed along the way.
- Never repeat items that belong in **Needs your call**.
- Add at most 3 short extra lines only if something changed what the user knows or needs to do.
- End with one line naming any remaining work you can finish yourself without waiting.

### 3. Needs Your Call

Adapt the layout to the type of decision:

**Single-item call (one bullet):**
- Include: the decision needed, your recommended choice, what changes for users, the evidence behind your pick, the risk (even when low, e.g., `"Low risk: layout colors only."`), and the link/number of the PR, issue, or task.
- Mention the cost of waiting only when it is more than a normal delay (such as a deadline, expiring token, or data loss).
- Write `"unknown"` for any required fact you could not verify. Omit links you do not have.

**Shared call across multiple items (for example, several PRs ready to merge):**
- State the shared decision and default recommendation once.
- List one bullet per item, **riskiest first**: link/name, user impact, evidence, and risk. Note a per-item recommendation only where it differs from the group pick.

**Choice between options:**
- List every option evaluated with what it gains, what it costs, and the current state (if one already exists).
- State your pick and why (put any irreversible step or prerequisite first).
- Because each option lists its own cost, omit a separate redundant risk line.

## Visual Checklist

Before including a diagram or chart, confirm all four checks:
1. It shows connections, dependencies, before/after contrast, or real numbers (not a flat list).
2. It has at most 6 boxes/nodes and plain labels (under 8 words per node).
3. Every label uses plain words rather than terse tags (`"Tests pass"` or `"Waiting for merge"`, not `"CI:OK"`).
4. It uses real verified facts only and never repeats information already written out in text.
