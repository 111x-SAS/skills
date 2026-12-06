# Tech Docs Modes and Templates

Pick the single mode that matches the reader's goal before drafting or editing.

## 1. Tutorial (Learn by Doing)

**Reader goal:** Build understanding through a guided, working example.

**Structure:**
1. **Outcome:** One sentence stating what the reader will build and prerequisites.
2. **Guided steps:** Numbered actions where each step ends with a concrete check ("You should see...").
3. **Next steps:** Links to deeper how-to guides or reference pages.

**Guardrail:** Do not stop mid-tutorial to debate architecture or list every flag. Link out instead.

## 2. How-to Guide (Complete a Specific Task)

**Reader goal:** Solve a concrete real-world problem quickly.

**Structure:**
1. **Task title:** Imperative verb + goal (for example, `Configure webhook retries`).
2. **Prerequisites:** Short bullet list of required access, tools, or state.
3. **Steps:** Direct numbered commands. Put conditions before actions ("If you use Docker, run...").
4. **Verification:** One concrete command or check confirming the task succeeded.

**Guardrail:** Assume the reader knows the basics. Do not teach foundational concepts inline.

## 3. Reference (Accurate Lookup)

**Reader goal:** Verify exact syntax, options, schemas, return types, or error codes.

**Structure:**
- Mirror the shape of the code, CLI, or API (grouped by subcommand, endpoint, or config section).
- Use consistent tables or field lists: name, type, default, required/optional, exact behavior.
- Include one minimal, accurate example per entry when helpful.

**Guardrail:** Zero opinions, zero storytelling, zero unverified claims. Every flag, default, and path must match the current code.

## 4. Explanation (Context and Rationale)

**Reader goal:** Understand why the system is designed this way.

**Structure:**
1. **Context:** The problem or constraint that drove the design.
2. **Approach:** How the current design works at a conceptual level.
3. **Trade-offs and alternatives:** What was rejected and why.
4. **Open limits:** Known edge cases or future constraints.

**Guardrail:** Keep each explanation bounded to one topic. Move step-by-step procedures into a how-to guide and link to it.

## 5. PR Description Briefing (Under 1 Minute)

**Structure:**
- **Summary:** 1 to 3 bullets stating what changed and why.
- **Verification:** Exact commands run (tests, builds, manual checks) and their outcomes.
- **Notes for reviewers (optional):** Non-obvious decisions, migration impact, or links to related issues/logs.

## 6. Short RFC / Design Note

**Structure:**
1. **Problem:** Concrete failure or gap with evidence.
2. **Goal / Non-goals:** Clear boundaries of what is in and out of scope.
3. **Proposed design:** Exact interfaces, data flow, and failure handling.
4. **Alternatives considered:** Brief comparison and why they were not chosen.
5. **Rollout and verification:** How the change ships safely and how success is measured.
