# Grammar and punctuation

Full rules for sentence-level mechanics. Source pages: developers.google.com/style/{person, voice, tense, pronouns, articles, contractions, pluralization, possessives, prepositions, sentence-structure, reference-verbs, commas, colons, semicolons, dashes, hyphens, quotation-marks, parentheses, periods, slashes, ellipses, abbreviations, anthropomorphism}.

## Contents
- [Person and voice](#person-and-voice)
- [Tense and mood](#tense-and-mood)
- [Pronouns](#pronouns)
- [Articles and small words](#articles-and-small-words)
- [Plurals and possessives](#plurals-and-possessives)
- [Sentence structure](#sentence-structure)
- [Abbreviations](#abbreviations)
- [Commas](#commas)
- [Colons and semicolons](#colons-and-semicolons)
- [Dashes and hyphens](#dashes-and-hyphens)
- [Quotation marks](#quotation-marks)
- [Slashes, parentheses, and the rest](#slashes-parentheses-and-the-rest)

## Person and voice

- Second person throughout. Recommended: "The following sections describe how you can create a website." Not recommended: "…how we can create a website."
- Imperative mood for instructions; consider whether running-text instructions should be a formatted procedure.
- Third person for software behavior and for end users of the reader's product. "You" is the reader; "the user" is their user.
- "We" only for the authoring organization with a clear antecedent. Never "let's."
- Active voice; name the actor. Recommended: "Send a query to the service. The server sends an acknowledgment." Not recommended: "The service is queried, and an acknowledgment is sent." Passive is permitted to emphasize the object ("The file is saved"), to de-emphasize an irrelevant actor, or when responsibility is unknown.
- No anthropomorphism: software doesn't "want," "think," "believe," or "care."

## Tense and mood

- Present tense. Recommended: "The server sends an acknowledgment." Not recommended: "The server will send an acknowledgment."
- Future tense only for genuinely future events. Avoid hypothetical "would" and tentative "could"; use "can."
- Reference docs: method and function descriptions open with a third-person present verb — "Returns the user ID." "Creates a new instance." Consistently.

## Pronouns

- Singular "they/their/them" is the gender-neutral pronoun and takes a plural verb: "A user enters their password, and then they insert their security key."
- Never "he/she," "(s)he," "s/he," or generic "he." Gendered pronouns only for a specific known individual.
- Disambiguate "it," "this," "that," and "there" by adding the noun: "This setting controls…" not bare "This controls…".
- "That" for restrictive clauses (no comma); "which" for nonrestrictive clauses (with a comma).

## Articles and small words

- "A" before a consonant sound, "an" before a vowel sound, judged by pronunciation: an hour, an HTML file, an SAP system, a SQL query, a union, a FHIR resource.
- Never drop articles telegraphically ("Insert the card into the slot," not "Insert card into slot") — omissions damage translation.
- Ending a sentence with a preposition is fine.
- Preposition pairings: "in" a field or dialog, "on" a page or tab, "listen on" a port.
- Include "then" in if…then constructions and "that" wherever it prevents a garden path; both aid translation.

## Plurals and possessives

- Abbreviations pluralize as ordinary words: APIs, SDKs, OSes.
- appendixes, indexes, matrixes (indices/matrices only in domain-specific mathematical use). "Emoji" serves as its own plural.
- Never make a code element possessive or plural — add a noun: "the value of the `instanceId` field," not "`instanceId`'s value" or "`instanceId`s."
- No possessive product names ("the Cloud Storage bucket," not "Cloud Storage's bucket").

## Sentence structure

- Conditions before instructions: "If the build fails, check the log." Never "Check the log if the build fails."
- One idea per sentence. Prefer short sentences; convert dense prose to lists or tables.
- State the goal or location before the action in instructions.

## Abbreviations

- Spell out on first use with the abbreviation in parentheses, both italic when being defined: "*fast healthcare interoperability resources* (*FHIR*)". Thereafter use the abbreviation alone.
- Don't define abbreviations the audience certainly knows (API, URL, HTML, AI).
- No Latin abbreviations: e.g. → "for example"; i.e. → "that is"; etc. → "and so on" (better: introduce with "such as" and drop it); vs. → "versus"; N.B. → drop it.
- "10 times," never "10x." "US" not "U.S."; "N/A" not "NA" (spell out on first reference).
- Don't create an abbreviation for a term used only a handful of times.

## Commas

- Serial comma, always: "zones, regions, and multi-regions."
- Comma after introductory phrases; between independent clauses joined by a coordinating conjunction; before nonrestrictive "which"; after conjunctive adverbs (however, therefore).
- Generally no comma before "because," unless the clause is nonrestrictive and misreading threatens.

## Colons and semicolons

- A colon introducing a list follows a complete sentence: "The fields are defined as follows:" not "The fields are:".
- Lowercase after a colon in running text, unless a proper noun, quotation, or notice label follows.
- Semicolons: avoid where possible. Legitimate uses: joining two closely related independent clauses; before a conjunctive adverb joining clauses; separating series items that contain their own commas.

## Dashes and hyphens

- Em dash (—), unspaced, for a break or interruption. Never an en dash (–) for anything.
- Never a spaced dash of any kind between an item and its description; use a colon or a description list. Recommended: "Example: This is an example." Not recommended: "Example - This is an example."
- Prefixes close up by default: metadata, preprocessing, multiregion, subnetwork. Hyphenate when: the prefix is self- or cross- (self-managing, cross-region); the root is capitalized or a numeral (non-Google, post-2000); misreading looms (re-sign vs resign, re-mark); the root already contains hyphens or spaces; or in-document consistency demands it. "non-" frequently hyphenates (non-key, non-integer).
- Compound modifiers hyphenate before a noun when clarity requires: well-designed app, 64-bit system, real-time data. Never hyphenate an "-ly" adverb (highly available system). Never hyphenate number + abbreviated unit (200 GB disk).
- Suspended hyphens: "one-, two-, or three-hour intervals."
- Ranges: hyphen, no spaces (5-10 minutes). If ambiguity with subtraction is possible or units are attached, switch to "from … to."

## Quotation marks

- Straight quotes and straight apostrophes only; never typographic curls.
- American placement: commas and periods inside the closing quote. Exception: literal strings and keywords keep punctuation outside — "If you enter `escape`, the program crashes."
- Short-work titles (articles, episodes) in quotes unless the title is a link; full-length works in italics.
- Never quote link text; never quote code (backticks suffice). Single quotes only inside code or for nested quotations.

## Slashes, parentheses, and the rest

- No slashes as alternatives (write "or," "and," or "or both"); no date slashes; no fraction slashes in prose; no w/, c/o.
- Forward slashes in paths and URLs; backslashes only for Windows paths. Break a long URL after a slash, adding nothing.
- "and/or": prohibited outside space-starved tables.
- Parentheses for genuinely minor asides; if the aside matters, promote it to a sentence.
- One space after a period. Ellipses sparingly and never inside placeholder markup; when a UI label contains an ellipsis, match the UI.
- No exclamation points outside code and rare genuine excitement.
