# Formatting and organization

Full rules for document structure. Source pages: developers.google.com/style/{headings, lists, procedures, tables, notices, numbers, dates-times, units-of-measure, text-formatting, capitalization}.

## Contents
- [Capitalization](#capitalization)
- [Headings and titles](#headings-and-titles)
- [Lists](#lists)
- [Procedures](#procedures)
- [Tables](#tables)
- [Notices](#notices)
- [Numbers](#numbers)
- [Dates and times](#dates-and-times)
- [Units of measurement](#units-of-measurement)
- [Text formatting](#text-formatting)

## Capitalization

- Sentence case everywhere: titles, headings, navigation, table headings, captions, labels, list items, glossary terms. Capitalize only the first word, the first word after a colon in a heading, and proper nouns.
- No unnecessary capitalization. Don't distinguish meaning by case alone (Pod vs pod). No all-caps or camel case except official names, always-caps abbreviations, or code that uses them.
- After a colon in body text: lowercase, unless the next word is a proper noun, starts a quotation, or follows a notice label (Note:, Caution:).
- Hyphenated word starting a sentence or heading: capitalize only the first element ("Built-in functions are…") unless a later element is a proper noun.
- When citing a work that doesn't follow this guide, keep its original capitalization. When referring to a heading in a guide-following doc, use sentence case.
- Don't name casing styles ("camel case," "snake case") in docs; state the requirement and show an example.

## Headings and titles

- Sentence case; unique and descriptive; no terminal punctuation; no "&"; avoid numbers and heavy punctuation.
- Task-based heading: bare infinitive — "Create an instance," "Configure the firewall." Never a gerund first word ("Creating an instance" is wrong).
- Conceptual heading: noun phrase — "Migration to Google Cloud."
- One `h1` per page, used once. Don't skip levels (h2 → h4). No empty headings. Don't repeat the page title as an on-page heading.
- If a heading introduces an abbreviation, define it in the first paragraph after the heading.
- Optional sections: prefix "Optional:".
- Make headings stable link targets; avoid renaming them once published.

## Lists

**Choosing a list type:**
- Numbered list: the order matters (steps, ranked items). Nested numbering: 1 → a → i.
- Bulleted list: order doesn't matter.
- Description list (`dl`/`dt`/`dd`): pairs of terms and definitions, or run-in headings with explanations.
- Never a list of one item.
- In-sentence lists of three or more take serial commas. Don't end any list with "etc." or "and so on"; introduce non-exhaustive lists with "such as" or "including" instead.

**Introducing a list:**
- Always a complete sentence. Colon if it directly precedes the list, period if material intervenes.
- Recommended: "Use the **Submit** button for any of the following purposes:" Not recommended: "Use the **Submit** button to:"
- "The following" works as a noun phrase, but adding a noun ("the following options") aids accessibility.

**Item formatting:**
- Parallel structure across all items (all sentences, or all noun phrases, or all commands — never mixed).
- Capitalize the first word of each item (unless case is semantically meaningful).
- End punctuation: a period on every item, except items that are single words, verbless fragments, entirely code font, or entirely link text. Be consistent within one list.
- Description lists: capitalize each term, no period on the term; every description ends with a period. Run-in headings start capitalized and end with a period or colon consistently; text after a colon starts lowercase.
- Never a spaced dash between an item and its description ("Example - text" is wrong); use a colon or a description list.
- UI microcopy follows Material Design list punctuation instead of these rules.

## Procedures

- Numbered steps; sub-steps are lowercase letters, sub-sub-steps lowercase Roman numerals.
- Introduce with a complete sentence or an imperative: "To customize the buttons, follow these steps:" or "Customize the buttons:".
- **Single-step procedure: one sentence as a single bulleted item**, never a numbered list of one.
- One action per step. Exception: sequential menu commands combine with angle brackets — "Click **Next > Finish**."
- **Location before action**: "In Google Docs, click **File > New > Document**."
- **Goal before action**: "To start a new document, click **File > New > Document**."
- Order within a complex step: action → command → placeholder explanations → further explanation → output → result/justification (result in its own paragraph if long).
- Each step's first sentence contains an imperative verb. Complete sentences, parallel structure.
- Optional steps start with "Optional:" (never "(Optional)").
- Expected results go in regular text, not a Note.
- If several methods achieve the task, document one accessible method (prefer keyboard-only, fewest steps, most familiar surface); split alternatives into tabs, headings, or pages. Link to a canonical procedure rather than repeating it.

## Tables

- Tables are for two-dimensional data: each item has three or more facts. One-dimensional data belongs in a list. Never tables for layout, single rows/columns, or code snippets. Avoid a table mid-procedure.
- Introduce every table with a complete sentence using "the following table"; never refer to a table by position ("the table below" is doubly wrong).
- Sentence case in every cell, heading, label, and caption. No end punctuation in column headings.
- Header row/column uses `th` with `scope`. Never merged cells (no colspan/rowspan). Never convey headers through styling alone.
- Sort rows logically or alphabetically.
- Multiple tables nearby: caption each ("**Table 1.** Regional pricing" in a `caption` element, sentence case, no terminal period) and refer to them by number.
- Images in cells need alt text; never convey new information through a symbol or image alone.

## Notices

- Types: **Note** (useful, non-critical), **Caution** (proceed carefully), **Warning** (serious or irreversible consequences), **Success** (interactive content only).
- Open with a bold run-in label ("**Warning:** …").
- Use sparingly; a page dense with notices trains readers to skip them. If in doubt, write regular text.
- Never use a notice for: cross-references, prerequisites, required steps, expected results, or anything that flows from the preceding paragraph.

## Numbers

- Spell out zero through nine; numerals for 10 and greater.
- Numerals regardless of size for: version numbers; technical quantities (memory, disk, limits, quotas, queries); page/chapter/step numbers; prices; percentages; dimensions; decimals; negatives; measurements; a number under 10 in the same sentence as one 10 or over.
- A sentence never starts with a numeral — rewrite or spell it out; a four-digit year is the one exception.
- Two adjacent numbers: spell one out ("fifteen 100,000-byte files").
- Ordinals spelled out: first, twelfth, forty-third. Never 1st/2nd.
- Casual quantities spelled out: thousands of requests. "k" only with a following noun and no space: 55k download operations.
- Fractions as decimals where possible; leading zero below 1 (0.3 inches); decimals take plural units (1.0 inches).
- Percent: numeral + "%" with no space (40%); spell both out when starting a sentence.
- Ranges: hyphen, no spaces, never an en dash (2012-2016, 5-10 minutes). If a hyphen could read as subtraction or the range includes units, use "from … to" or repeat the unit ("from 8 to 20 files," "10 GB to 100 GB").
- Digit grouping: commas at four digits and up (2,000; 1,532,784); a period for the decimal marker; nothing right of the decimal point.
- Dimensions: numerals joined by lowercase "x," no spaces (192x192). Exponents closed up (2³). Roman numerals only as procedure sub-sub-step labels.
- Currency: name the country if ambiguous; "$" with commas and a period decimal, nothing after the decimal group ($10,000; $0.006653).

## Dates and times

- Prose dates: full month, day, four-digit year — "January 19, 2017." With a weekday: "Tuesday, April 27, 2021." Month and year alone take no comma ("January 2017"). A full date mid-sentence takes a comma after the year.
- Numeric dates: ISO 8601 only — 2017-04-15. Never regional numeric forms (04/05/09). In fictional examples pick a day above 12 so the format is self-evident.
- Date and time together: date first ("2017-04-15 at 3 PM").
- Times: 12-hour clock unless the surface itself is 24-hour, then match it consistently. "3 PM," "9:30 AM" — capitals, one space, no periods, minutes dropped on the hour. "Noon" and "midnight" are fine.
- Time zones only when necessary: spell out the region and add the UTC offset — "Pacific Standard Time (UTC-8)." Never bare abbreviations (PST).
- Never seasons ("spring 2026" means opposite things across hemispheres); use the month or quarter.

## Units of measurement

- Nonbreaking space between number and unit (64 GB, 10 s). Exceptions with no space: percent (40%), degrees of angle (90°), and currency symbols.
- Numerals always accompany abbreviated units.
- Temperature: nonbreaking space before the degree symbol, none after it (50° C). Kelvin takes no degree symbol (300 K).
- Rates: "per," never a slash (requests per day), unless space is severely constrained. Data rates close up without slashes: Gbps, GBps.
- Ranges with units: repeat the unit and use "to" ("10 GB to 100 GB"), never a bare hyphen.
- Multiplied units hyphenate: vCPU-hours, person-hours.
- Don't hyphenate number + abbreviated unit as a modifier (a 200 GB disk), but do hyphenate spelled-out modifiers (a 100,000-byte file, a 64-bit system).

## Text formatting

- **Bold** (`**` in Markdown, `b` in HTML): UI element names and run-in headings (including notice labels) only. Never bold product names unless they label an on-screen element.
- *Italic* (`_` in Markdown): introducing or defining a term, words as words, titles of full-length works (unless linked), mathematical variables, the variable part of a version number (1.4.*x*). Sparingly for emphasis; prefer sentence structure.
- Underline: links only. Never underline non-links.
- Code font: see `code-and-ui.md`.
- Never override fonts, sizes, or colors inline; use semantic markup. In Markdown: `**bold**`, `_italic_`.
- `br` only for genuine line breaks in content (addresses, poems), never for spacing.
