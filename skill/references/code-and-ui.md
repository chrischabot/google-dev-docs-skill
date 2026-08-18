# Code, commands, and UI

Full rules for documenting software surfaces. Source pages: developers.google.com/style/{code-in-text, code-samples, code-syntax, placeholders, ui-elements, api-reference-comments, filenames, semantic-tagging}.

## Contents
- [Code font: when and when not](#code-font-when-and-when-not)
- [Writing about code](#writing-about-code)
- [Code samples](#code-samples)
- [Command-line syntax](#command-line-syntax)
- [Placeholders](#placeholders)
- [UI elements](#ui-elements)
- [Interaction verbs](#interaction-verbs)
- [Filenames](#filenames)

## Code font: when and when not

Code font (backticks in Markdown, `code` in HTML) for anything the machine reads or writes:

- Attribute names and values; class, method, and function names; enum and constant names; language keywords; data types; namespaces; package names.
- Command-line utility names (`gcloud`, `kubectl`, `bq`) and full commands; command output; environment variables; query parameters; port numbers; IP addresses; DNS record types (`CNAME`); database rows and columns.
- Filenames, extensions, paths, and folders (`config.yaml`, `/usr/local/bin`).
- HTTP verbs (`GET`, `POST`); HTTP content types; HTTP status codes as number plus name — `404 Not Found`, `500 Internal Server Error` — always called a "status code," with ranges as `2xx`.
- HTML and XML element names without angle brackets ("the `div` element").
- Text the reader types, and UI text that renders the reader's earlier input (code font plus bold).
- Strings used inside code, including URLs and domains appearing as code values.

Never code font:

- Product, service, and organization names.
- Domain names in ordinary prose and URLs the reader visits in a browser.

Judgment cases:

- Boolean: code font for the literal value (`true`); plain for the evaluated condition ("if the condition is true").
- Utility versus product: "`gcloud` is the command; Google Cloud CLI is the product."
- Email addresses: code font when input or output, plain when just contact info.

## Writing about code

- Never inflect a code name. Not "`Pod`s" or "`instanceId`'s" — write "the `Pod` objects," "the value of `instanceId`."
- Never use a keyword as an English verb. "Send a `POST` request," not "`POST` the data." "Use the `ssh` command to connect," not "SSH into the box."
- Method names usually omit the class: "`get()`," not "`Request.get()`," unless disambiguation demands it.
- Don't wrap code in quotation marks unless the quotes are literally part of the code.
- API reference descriptions open with a third-person present verb: "Returns…," "Creates…," "Deletes…."
- Don't make claims about code quality or ease; state what the code does, once.

## Code samples

- Follow the language's own style guide first. Absent one: indent two spaces per level; wrap at 80 characters (narrower if readers may print or split panes).
- Introduce a sample with a sentence saying what it does. Introduce output with: "The output is similar to the following:".
- Use `pre`/fenced blocks for multi-line code; never an image of code.
- Provide runnable, copyable samples: minimal optional arguments, placeholders as the only edits required.

## Command-line syntax

- Link the command name to its reference on first mention.
- Line continuation: backslash at the end of each continued line on Linux and Cloud Shell; caret on Windows.
- Syntax notation: square brackets for optional arguments, braces with pipes for mutually exclusive choices, ellipsis for repeatable arguments — all placed outside the placeholder markup.
- Prefer a form the reader can copy and run after substituting placeholders.

## Placeholders

- UPPER_SNAKE_CASE: `PROJECT_ID`, `BUCKET_NAME`, `REGION`.
- Descriptive names; never bare `x` or `xxx` (the HTTP `2xx` convention is the exception).
- No possessives: never `MY_PROJECT` or `YOUR_API_KEY`.
- Explain every placeholder at first use. After a command with two or more placeholders, list them in order of appearance, each in code font followed by a colon and a lowercase description. Introduce inline examples with "such as" or an em dash.
- HTML: `<var>` inside `<code>`. Markdown inline: italicized code — asterisk, backtick, name, backtick, asterisk. Fenced blocks can't carry the styling; the follow-up list does the explaining there.

## UI elements

- Prefer the task to the widget: "Refresh the page" over "Click **Refresh**" when the audience doesn't need the widget. Give widget detail when they do.
- Bold for every named UI element: buttons, menus, dialogs, fields, tabs, checkboxes, list items. Match the on-screen capitalization; if the UI shouts in all caps or is inconsistent, normalize to sentence case.
- Never a UI name as a verb or generic noun: "In the **Name** field, enter a name," not "**Name** the account."
- Menu sequences: single bold span with angle brackets — "Click **File > New > Document**." Nonbreaking space before each ">". Only for menus, never mixed element types.
- Vocabulary: "command" for a menu item (not "option" or "choice"); "dialog" (never "pop-up," "popup window"); "page"; "pane" or "panel"; "window"; "menu"; "toolbar"; "navigation menu" (not "nav bar," "left nav"). Never widget slang: no "hamburger," "kebab," "zippy" — use the control's accessible name.
- "Field" versus "box": Google Cloud and Workspace docs say "field"; general docs may say "box"; never "textbox."
- Icons: name the control from its tooltip, icon image before the name with a nonbreaking space, empty alt when tooltip and name match.
- Users "enter" values (typing, pasting, dictating); typed input renders in code font.

## Interaction verbs

| Action | Verb | Never |
|---|---|---|
| Mouse on button, link, item | click | click on, hit |
| Touchscreen | tap | click (in Android docs), touch |
| Keyboard key, mechanical button | press | hit |
| Checkbox on | select | check, tick |
| Checkbox off | clear | uncheck, deselect, unselect |
| Pointer rest | hold the pointer over, point to | hover |
| Text entry | enter | type (as the default), input |
| Drag | drag | drag and drop (as a verb) |

Right-click, left-click, and double-click hyphenate. "Touch & hold" (with the ampersand) is the Android term.

## Filenames

- Lowercase; hyphens between words (getting-started.md, not getting_started.md or GettingStarted.md); code font in prose.
- "Filename" is one word; "file system" is two.
