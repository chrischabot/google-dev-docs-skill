# Links, accessibility, inclusive language, and the global audience

Source pages: developers.google.com/style/{cross-references, headings-targets, accessibility, images, inclusive-documentation, translation, examples, product-names, trademarks, timeless-documentation, future, excessive-claims, jargon}.

## Contents
- [Cross-references and link text](#cross-references-and-link-text)
- [Accessibility](#accessibility)
- [Images and alt text](#images-and-alt-text)
- [Inclusive language](#inclusive-language)
- [Global audience](#global-audience)
- [Example names, domains, and data](#example-names-domains-and-data)
- [Product names and trademarks](#product-names-and-trademarks)
- [Timelessness and claims](#timelessness-and-claims)

## Cross-references and link text

- Link selectively; every link taxes attention and offers an exit. Prefer a sentence of context on the page (define the term, sketch the concept) over a link, when brief context suffices.
- Link text is the target's exact title or a descriptive phrase; front-load the important words; keep it short; never reuse identical link text for different destinations; avoid duplicate links to one destination on a page.
- Prohibited link text: "click here," "here," "this article," "this document," "read more," "learn more" (bare), and raw URLs (legal documents excepted).
  - Recommended: "For more information, see [Make headings into link targets]."
  - Not recommended: "Want more? [Click here!]"
- Standalone cross-reference formula: "For more information, see X." / "For more information about Y, see X." Use "about," never "on." Use "see" for links (it's fine for accessibility).
- Include the element's type when you link a code element: "the linked
  `--hostname` flag."
- Never quote link text; punctuation sits outside the link.
- Don't force new tabs; if unavoidable, append "(opens in a new tab)." No external-link icons; mention a domain change in words when it matters.
- Links look like links: contrasting color, underlined, visited state distinct. Nothing else is underlined.
- Headings are link targets: keep them stable; changing one breaks inbound links.

## Accessibility

- Write so the document works with screen readers, keyboard-only navigation, magnification, and braille displays; the same choices help everyone.
- Never directional or spatial language for position: no "above," "below," "the box on the left," "left-hand menu." Use "earlier," "the preceding table," "the following list," "in the navigation menu," or link to the section.
- Prefer keyboard-first procedure variants when documenting one of several methods.
- Tables: `th` with `scope`; no merged cells; no meaning carried by color or styling alone.
- Provide captions and transcripts for audio and video; ensure captions can be translated. Nothing flashes or flickers.
- Don't rely on color to convey meaning anywhere.

## Images and alt text

- Every image has an `alt` attribute. Decorative images take `alt=""` — the empty attribute is mandatory, since omitting it makes screen readers announce the filename.
- Alt text summarizes the image's intent in context; never opens with "Image of" or "Photo of"; carries punctuation; stays at or under roughly 155 characters. Longer descriptions belong in body text, with diagrams introduced in prose.
- Test: substituting every image with its alt text leaves the page's meaning intact.
- Never convey new information only in an image. Never screenshot text, code, or terminal output — publish the text. Prefer SVG to PNG. Use screenshots sparingly (they don't translate, and they rot).

## Inclusive language

Hard replacements — never the left column:

| Never | Use |
|---|---|
| whitelist / blacklist / graylist | allowlist / denylist / provisional list |
| master / slave | primary, main, leader, controller / replica, worker, secondary, standby |
| man-hours, manned, mankind, manmade | person-hours, staffed or crewed, humanity, synthetic or artificial |
| man-in-the-middle | on-path attacker, person-in-the-middle |
| sanity check | quick check, confidence check |
| crazy, insane, lame, dumb, blind to, cripple | pick the precise word (unexpected, severe, unaware, degrade) |
| grandfathered | legacy, exempt |
| dummy variable | placeholder |
| native (feature) / native (person) | built-in / name the language or region |
| hang, hung | stop responding, stopped responding |
| abort, kill, terminate | stop, exit, cancel, end (CLI signals and telephony excepted) |
| first-class citizen | full support, core feature |
| brown bag | learning session |
| guru, ninja, rockstar, sherpa | expert |
| male/female connector | plug/socket |
| you guys | everyone, folks |
| the elderly, seniors | older adults |
| tribal knowledge | institutional knowledge |
| war room | operations center, incident room |

- Rewrite verbs rather than substituting nouns: "To deny requests from an address, add it to the denylist file," not "To denylist an address…". When code literally uses a banned identifier, reference it once in code font and use the replacement thereafter.
- Person-first disability language: "person who is blind," "person who uses a wheelchair."
- Singular "they" everywhere gender is unknown; never "he/she."
- Diverse example names across genders, cultures, and ages; no stereotyped roles.

## Global audience

- The document will be read by non-native speakers and machine-translated. Short sentences, active voice, direct address, consistent terminology (one name per concept, forever).
- No idioms, colloquialisms, slang, or figures of speech (ballpark figure, back burner, out of the box as an idiom). No humor. No cultural or geographic references (holidays, sports, seasons).
- Words in their primary dictionary sense only; no metaphorical usage.
- Keep helper words: "if the build fails, then…"; "verify that the value…".
- Screenshots and text-in-images sparingly — they don't translate.

## Example names, domains, and data

- Domains: example.com, example.org, example.net, or the Google-owned documentation domains altostrat.com, examplepetstore.com, example-pet-store.com, cymbalgroup.com, myownpersonaldomain.com.
- Email: dana@example.com and the like. People: fictitious, diverse, unstereotyped.
- Phone numbers: 800-555-0100 through 800-555-0199 only.
- IPv4: 192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24 (RFC 5737). IPv6: 2001:db8::/32 (RFC 3849).
- Never real domains, addresses, credentials, project IDs, credit cards, or any personal data. When a value is arbitrary, prefer a placeholder (`USER_ID`) over an invented literal.
- Fictional dates use a day above 12 (2025-04-15, not 2025-04-05) so the ISO ordering is self-evident.

## Product names and trademarks

- Capitalize product names exactly as their owners do; never abbreviate, pluralize, or possessivize them ("the Cloud Storage bucket," never "Cloud Storage's bucket" or "GCS").
- Trademarks are never verbs or possessives: "search with Google," never "Google it."
- Bold a product name only when it labels an on-screen element.

## Timelessness and claims

- Ban the words that rot: currently, now, at present, as of this writing, presently, soon, eventually, in the future, does not yet, new, newer, latest — unless anchored ("in version 2.1 and later").
- Never pre-announce, hint at, or promise unreleased features.
- No excessive claims: no "easy," "simply," "just," "quickly," "obviously," "of course"; no unverifiable superlatives; treat "compliant" as a legal assertion and use it only when it is one.
- Jargon: avoid; where unavoidable, define at first use and never vary the term afterward.
