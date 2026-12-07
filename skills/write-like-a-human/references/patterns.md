# Write Like a Human Pattern Reference

Check prose against these five pattern groups and rewrite each hit into direct, concrete language.

## 1. Typography and Formatting

- **Dashes:** Remove em-dashes, en-dashes, and space-hyphen-space connectors used mid-sentence. Split into two sentences with a period, use a comma, or use parentheses when truly parenthetical.
- **Colons:** Use a colon before a list, quote, or example. Avoid using colons repeatedly as mid-sentence connectors.
- **Quotes and arrows:** Use straight quotes (`"`, `'`). In running prose, spell out relationships in words instead of Unicode arrows.
- **Bolding:** Do not bold every tool name, proper noun, or acronym. Do not write a bold label that repeats the sentence right after it (`**Security:** Security is improved by...`).
- **Emojis:** Remove decorative emojis from technical docs, PRs, and formal writing unless the author explicitly wants them.
- **Headings:** Prefer sentence case (`Add a new skill`) unless the existing document strictly uses title case throughout.

## 2. Overused Vocabulary and Hollow Metaphors

### English
- **Replace buzzwords with plain words:**
  - `utilize`, `leverage` -> `use`
  - `delve into` -> `inspect`, `read`, `cover`
  - `enhance`, `elevate`, `supercharge` -> `improve`, `speed up`, or state the exact change
  - `showcase` -> `show`
  - `foster` -> `encourage`, `build`
  - `crucial`, `pivotal`, `vital` -> cut the adjective or explain why it matters
  - `seamless`, `robust`, `comprehensive`, `vibrant` -> name the actual property (e.g., "runs in one command", "retries failed requests")
  - `additionally`, `furthermore`, `moreover` -> `also`, or start a new sentence
  - `underscore`, `testament to`, `landscape` -> state the plain fact
- **Replace hollow metaphor nouns:** `substrate`, `wedge`, `vector`, `nexus`, `primitive`, `harness`, `surface`, `scaffolding`, `paradigm`, `ratchet`, `north star`, `flywheel`, `synergy`. Use the concrete noun (`queue`, `API`, `script`, `config file`, `goal`).

### Spanish
- **Replace common AI cliches with natural phrasing:**
  - `cabe destacar que`, `es importante notar que`, `es fundamental recordar que` -> cut and state the fact directly
  - `en el panorama actual`, `en el ecosistema actual` -> name the actual context or cut
  - `potenciar`, `optimizar de manera fluida`, `sin fisuras` -> state the specific improvement
  - `robusto`, `integral`, `clave`, `crucial` (when generic) -> name what makes it reliable or complete
  - `adicionalmente`, `asimismo`, `por otro lado` (overused) -> `tambien` or a clean new sentence
  - `sirve como`, `actua como` -> `es`

## 3. Formulaic Structures

- **False contrast:** Cut `not just X, but Y` / `no solo X, sino Y`. State the point directly.
- **Weak linking verbs:** Replace `serves as`, `stands as`, `boasts`, `features` with `is` or `has`.
- **Fake ranges:** Cut `from X to Y` unless X and Y sit on a real spectrum.
- **Forced triads:** Do not pad a two-item list into three just for rhythm.
- **Trailing participial clauses:** Cut tacked-on `-ing` phrases that add no new fact (`..., ensuring reliability`, `..., highlighting the flexibility`).
- **Synonym cycling:** Pick one clear term for each concept and repeat it instead of rotating synonyms across sentences.

## 4. Chatbot Filler and Hedging

- **Openers:** Delete `Great question!`, `Certainly!`, `Sure thing!`, `Excelente pregunta!`, `Claro que si!`. Start with the answer.
- **Closers:** Delete `I hope this helps!`, `Let me know if you have any questions!`, `Espero que esto te ayude!`, `No dudes en consultar si necesitas algo` (unless genuinely natural for a personal email).
- **Wordy connectors:** `in order to` -> `to`; `due to the fact that` -> `because`; `at this point in time` -> `now`; `con el objetivo de` -> `para`.
- **Vague attribution:** Delete `experts agree`, `many developers find`, `se suele decir`. Cite a real source or state the claim directly.
- **Stacked hedging:** Cut chains like `it may potentially help to possibly reduce`. Use at most one hedge (`may`) when uncertain.
- **Generic wrap-ups:** Cut closing sentences like `Overall, this change brings significant value to the team.` End on the concrete next step, fact, or result.

## 5. Clarity and Specificity

- **One idea per sentence:** Split dense sentences that require rereading.
- **Active voice:** Name the actor (`The script validates the schema`) unless the actor is unknown or irrelevant.
- **Strong verbs over adverbs:** Replace `runs very quickly` with `finishes in 40ms` or `runs fast`.
- **Literal over figurative:** Avoid personifying code (`The parser happily swallows...`) when a literal phrase is clearer (`The parser ignores...`).
- **Delete interchangeable fluff:** If a sentence could be copied verbatim into any other project's README without changing a word, cut it or make it specific.
