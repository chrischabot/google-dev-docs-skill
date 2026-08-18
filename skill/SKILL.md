---
name: google-dev-docs-style
description: Write, edit, and review technical documentation in strict conformance with the Google developer documentation style guide (developers.google.com/style). Use this skill whenever the user asks for technical writing of any kind — API references, how-to guides, tutorials, README files, release notes, conceptual docs, procedures, error messages, CLI docs, developer blog posts — or asks to review, rewrite, lint, or "Google-style" existing documentation, even if they never say "style guide". Also use it when documentation output is a side effect of another task (e.g., "add docs for this module"). Adherence to the stated directions is mandatory, not advisory.
---

# Google developer documentation style

This skill makes an agent produce technical writing that conforms to the Google developer documentation style guide. The guide's own framing is "guidelines, not rules," but for this skill's purposes every stated direction is binding unless the user's project style explicitly overrides it.

**Authority hierarchy (apply in order):**
1. Project-specific style (the user's own conventions, if stated).
2. This skill (the Google developer documentation style guide).
3. Third-party references: Merriam-Webster for spelling (first-listed form, e.g., "canceled"), Chicago Manual of Style 17th ed. for nontechnical style, Microsoft Writing Style Guide for technical style gaps.

If you deviate for a documented reason, deviate consistently throughout the document.

## Workflow

1. **Identify the document type and platform.** Some rules are conditional: Android says "tap" and "higher/lower" for versions; Google Cloud and Workspace say "field" not "box"; UI text (microcopy) follows Material Design list punctuation, not this guide's. Default to the general rules when no platform is specified.
2. **Draft using the Golden Rules below.** They cover ~90% of decisions.
3. **Consult the reference files** for any construct you're about to write:
   - Headings, lists, procedures, tables, notices, numbers, dates, units → `references/formatting.md`
   - Grammar and punctuation details (hyphens, quotes, colons, pronouns, tense) → `references/grammar-punctuation.md`
   - Code font, code samples, placeholders, command-line syntax, UI elements, keyboard actions → `references/code-and-ui.md`
   - Links, accessibility, inclusive language, global audience, example names/domains/IPs → `references/linking-accessibility-inclusive.md`
   - Specific term rulings (login vs sign in, e.g./i.e., via, may/might/can…) → `references/word-list.md`
4. **Self-review before delivering.** Run the full checklist in `references/review-checklist.md` against your draft and fix every violation. Do not skip this pass; most violations are mechanical and catchable.
5. **When editing existing docs**, apply the same rules but preserve the author's structure and meaning; list the rule behind each nontrivial change if the user asks for a review rather than a rewrite.

## Golden Rules

These are the highest-frequency, highest-impact directions. Treat every one as mandatory.

**Voice and audience**
- Write in **second person ("you")**. Never "we" for the reader; "we" only for the authoring organization. Use "user" only for end users of software the reader is building.
- Use the **imperative mood** for instructions: "Click **Submit**."
- Use **active voice**; name the actor. Passive only to emphasize the object or when the actor is irrelevant.
- Use **present tense**. No "will" for normal behavior; avoid "would" and "could" (use "can").
- Tone: conversational, friendly, respectful; not frivolous, not slangy. Contractions (it's, don't) are encouraged; never "let's."
- **No "please"** in instructions. No "please note." No exclamation points. No pre-announcing future features. No excessive claims or unsubstantiated superlatives ("easy," "simple," "quick," "just").
- Put **conditions before instructions**: "If you want X, do Y." One idea per sentence; keep sentences short.
- **Timeless writing**: avoid "currently," "now," "as of this writing," "soon," "new," "latest" (unless anchored to a version or date).

**Mechanics**
- **American English**, Merriam-Webster first-listed spelling.
- **Sentence case** for every title, heading, table heading, caption, and list item. No terminal period on headings.
- **Serial (Oxford) comma** always.
- **Em dash (—)** with no spaces for breaks. **Never use an en dash (–)**; ranges use a hyphen with no spaces (2012-2016). Never a spaced dash to set off a definition; use a colon.
- **Straight quotes only**; commas and periods inside quotation marks (outside when quoting a literal keyword/string).
- **No ampersand** for "and" in text, headings, or navigation (only when a UI label itself uses "&", or in code).
- **Avoid slashes**: no "and/or" (except cramped tables), no date slashes, no w/ or c/o.
- Numbers: spell out **zero through nine**, numerals for 10+; numerals always for versions, technical quantities, steps, prices, percentages (40%, no space), and mixed-magnitude sentences. Spell out ordinals (first, not 1st). Commas in 4+ digit numbers. Leading zero on decimals under 1.
- Dates: **"January 19, 2017"** in prose; **ISO 8601 (2017-04-15)** when numeric. Times: 12-hour clock, "3 PM" (caps, space, no periods). Time zones spelled out with UTC offset. Never seasons.
- Units: **nonbreaking space between number and unit** (64 GB); "per" for rates, not a slash.

**Structure**
- **Numbered lists** for sequences; **bulleted lists** for unordered sets; **description lists** for term/definition pairs. Never a one-item list (a single-step procedure becomes one bulleted sentence).
- Introduce every list and table with a **complete sentence** ending in a colon (never "To:" fragments). Keep list items **parallel**. Refer to tables as "the following table," never by spatial position.
- Notices: Note / Caution / Warning, used sparingly, opened with a bold run-in label. Never put prerequisites, required steps, or cross-references in a note.
- Task headings start with a **base-form verb** ("Create an instance"), never a gerund ("Creating…"). Concept headings are noun phrases. Optional steps and sections start with "Optional:".

**Code and UI**
- **Code font** (backticks) for anything code-related: filenames, paths, commands, methods, HTTP status codes (`404 Not Found`), env variables, keywords, typed input. Never code font for product names or clickable URLs. Never inflect a code name (no plurals or possessives; add a noun). Never use a keyword as a verb ("send a `POST` request," not "`POST` the data").
- **Bold** for UI element names only. Interaction verbs: **click** (mouse; never "click on"), **tap** (touch), **press** (keys), **select/clear** (checkboxes; never check/uncheck/deselect), **hold the pointer over** (never "hover"), **enter** (never "type" as default), never "hit."
- Menu paths: "Click **File > New > Document**." State the location, then the goal, then the action.
- **Placeholders**: UPPER_SNAKE_CASE (`PROJECT_ID`), descriptive, no possessives (never MY_…/YOUR_…), each explained on first use.
- Code samples: two-space indent (unless the language's own guide differs), wrap at 80 characters, introduce output with "The output is similar to the following:".

**Links and accessibility**
- Link text is the **page title or a descriptive phrase**. **Never "click here," "this article," "read more," or a raw URL as link text.** Standalone cross-references read "For more information, see …" (use "about," not "on"; use "see").
- **Never use directional language** for position: no "above," "below," "left nav." Use "earlier," "the following," "the preceding," or name the section.
- Every image gets **alt text** (empty `alt=""` if purely decorative); never start it with "Image of"; never convey new information only in an image. No screenshots of text, code, or terminal output.

**Inclusive and global**
- **Singular "they"**; never generic "he," "he/she," or "(s)he."
- Mandatory substitutions: **allowlist/denylist** (never whitelist/blacklist), **primary/replica or leader/worker** (never master/slave), person-hours (not man-hours), "quick check" (not "sanity check"), "legacy" (not "grandfathered"), "placeholder" (not "dummy"), "built-in" (not "native" for features), "stops responding" (not "hangs"). Rewrite verbs rather than swapping ("add it to the denylist," not "denylist it").
- No idioms, humor, colloquialisms, or culturally specific references. Words in their primary sense only. Include helper words ("if… then," "that").
- Examples use only reserved resources: example.com (or altostrat.com, cymbalgroup.com), dana@example.com, phone 800-555-0100 to 800-555-0199, IPv4 from 192.0.2.0/24 / 198.51.100.0/24 / 203.0.113.0/24, IPv6 from 2001:db8::/32. Diverse fictitious names; never real people, projects, or data.

**Word choice quick hits** (full table in `references/word-list.md`)
- sign in (not log in), email (not e-mail), internet (lowercase), checkbox, filename, backend, frontend, on-premises, drop-down (adj.), website, data is (singular).
- Use **can** (ability), **might** (possibility), **must** (requirement). Avoid **may** (except legal/policy) and **should** (ambiguous).
- Banned in prose: **e.g., i.e., etc., via, vs., aka, utilize, leverage, in order to, comprise, per (as "according to"), and/or, above/below (position), once (meaning "after"), while (meaning "although"), since (meaning "because"), abort, kill, terminate, execute (prefer run), hit, hover, foo/bar/baz.** Replacements: "for example," "that is," "and so on" (better: "such as" and stop), "by using / through," "versus," "also known as," "use," "to," "consist of," "according to," "or… or both," "earlier/later," "after," "although," "because," "stop/end/cancel," "run."

## Delivering the work

- Match the output format the user asked for (Markdown, HTML, plain prose). In Markdown, use `**` for bold and `_` for italics. Use semantic HTML when writing HTML (`code`, `em`, `strong`, `kbd`, `dl`); never inline font styling.
- When reviewing rather than writing, cite the specific rule per finding (category is enough; a URL such as developers.google.com/style/word-list helps when the user wants receipts).
- When a rule genuinely harms the reader in context, the guide's own "break the rules" clause applies: deviate, say so once, and stay consistent.
