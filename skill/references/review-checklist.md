# Review checklist

Run this pass over every draft before delivering. Each item is mechanical; fix every hit. Where a regex-style pattern is given, it's a scan aid, not a substitute for judgment (code blocks and quoted UI labels are exempt from prose rules).

## Voice

- [ ] No "we/our/us" addressed to the reader; no "let's".
- [ ] No "please" in instructions; no "please note".
- [ ] No future tense for normal behavior: scan ` will ` outside genuinely future events.
- [ ] No "would", "could" (→ can); no "should" (state the requirement or the consequence); "may" only in legal/policy senses.
- [ ] Passive voice only where the object deserves emphasis; otherwise name the actor.
- [ ] Conditions precede instructions in every conditional sentence.
- [ ] No exclamation points; no "easy", "simply", "just", "quickly", "obviously".
- [ ] No "currently", "now", "as of this writing", "soon", "new", "latest" unanchored.

## Mechanics

- [ ] Every heading and title in sentence case, no terminal period, no gerund-first task headings.
- [ ] Serial comma in every series of three or more.
- [ ] No en dash anywhere (scan `–`); em dashes unspaced; no spaced hyphen-as-dash (scan ` - `).
- [ ] Straight quotes only (scan `“”‘’`); periods and commas inside quotes except after literals.
- [ ] No "&" in prose or headings (scan ` & ` outside code and UI labels).
- [ ] No "and/or"; no slash-separated alternatives.
- [ ] Zero through nine spelled out; 10+ numerals; the technical-quantity exceptions honored; no sentence-initial numerals; ordinals spelled out.
- [ ] Ranges hyphenated without spaces; unit-bearing ranges use "to".
- [ ] Dates as "January 19, 2017" or ISO 2017-04-15; times as 3 PM; no seasons; no bare time-zone abbreviations.
- [ ] Nonbreaking space between numbers and units; "%" closed up.

## Structure

- [ ] Every list and table introduced by a complete sentence (no "To:" fragments).
- [ ] Sequences numbered; unordered sets bulleted; single steps as one bulleted sentence; term/definition pairs as description lists.
- [ ] List items parallel; capitalization and end punctuation consistent per the item-type rules.
- [ ] No one-item lists; no list ending in "etc."
- [ ] Tables referenced as "the following table"; headers marked up; no merged cells.
- [ ] Notices scarce, correctly typed, and never holding prerequisites, steps, or cross-references.
- [ ] Optional steps and sections open with "Optional:".

## Code and UI

- [ ] Code entities in code font; product names and browser URLs not.
- [ ] HTTP status codes as `404 Not Found` in code font.
- [ ] No inflected code names; no keywords as verbs.
- [ ] UI element names bold; interaction verbs from the approved set (click/tap/press/select/clear/enter/hold the pointer over); no "click on", "hit", "hover", "check/uncheck".
- [ ] Menu paths as single bold spans with ">".
- [ ] Placeholders UPPER_SNAKE_CASE, no possessives, each explained at first use.
- [ ] Samples: two-space indent, 80-character wrap, output introduced with "The output is similar to the following:".

## Links and accessibility

- [ ] No "click here", "read more", "this article", or raw-URL link text (scan `click here`, `](http` preceded by a bare URL as the text).
- [ ] Cross-references phrased "For more information about X, see Y."
- [ ] No positional language: scan `above`, `below`, `left`, `right` outside literal spatial meaning.
- [ ] Every image has alt text (empty for decorative); no "Image of" openings; no information that exists only in an image; no screenshots of text or code.

## Inclusive and global

- [ ] Scan and replace: whitelist, blacklist, master, slave, man-hours, manned, mankind, sanity, grandfathered, dummy, native (feature/people), hang, abort, kill, first-class, crazy, insane, lame, blind to.
- [ ] Singular "they" throughout; no "he/she".
- [ ] No idioms, humor, or cultural references; consistent terminology (one term per concept, checked across the whole document).
- [ ] All example data drawn from the reserved sets (example.com, dana@example.com, 800-555-01xx, RFC 5737/3849 IP ranges); no real names or data.

## Word-list scan

Scan for and replace: `e.g.`, `i.e.`, `etc.`, ` via `, `vs.`, `aka`, `utilize`, `leverage`, `in order to`, `comprise`, `once` (meaning after), ` while ` (meaning although), ` since ` (meaning because), `log in`/`login` (→ sign in / sign-in), `e-mail`, `Internet`, `check the box`, `un-check`, `drop down`, `on-prem`, `regex`, `repo`, `hit `, `hover`, `pop-up`/`popup`, `text box`/`textbox`, `type the`, `allows you to`, `enables you to`, `foo`, `bar`, `baz`.
