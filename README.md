# Google developer documentation style skill

An unofficial skill for writing, editing, and reviewing technical documentation
against the
[Google developer documentation style guide][google-style-guide].

Portions of the skill are modifications based on work created and shared by
Google and are used according to the
[Creative Commons Attribution 4.0 License][cc-by-4].

## How it works

The skill follows this workflow:

- Identify the document type and platform.
- Apply the guide's rules for voice, structure, code, UI text, links,
  accessibility, and inclusive language.
- Load topic-specific reference files when the document needs detailed guidance.
- Review the result against the included checklist.

## Principles

The skill uses the following principles:

- Follow project-specific style when it conflicts with the skill.
- Preserve the author's meaning when editing existing documentation.
- Apply documented exceptions consistently when a rule harms the reader.

The skill can trigger automatically for technical documentation work. You can
also invoke it by name.

## Install

Clone the repository once:

```sh
git clone \
  https://github.com/chrischabot/google-dev-docs-skill.git \
  ~/Projects/google-dev-docs-skill
```

### Codex

Create a personal Codex skill link:

```sh
mkdir -p ~/.agents/skills
ln -s \
  ~/Projects/google-dev-docs-skill/skill \
  ~/.agents/skills/google-dev-docs-style
```

Invoke with `$google-dev-docs-style`, or let Codex select the skill for
technical documentation work. If the skill doesn't appear, restart Codex.

### Claude Code

Create a Claude Code skill link:

```sh
mkdir -p ~/.claude/skills
ln -s \
  ~/Projects/google-dev-docs-skill/skill \
  ~/.claude/skills/google-dev-docs-style
```

Invoke with `/google-dev-docs-style`, or let Claude Code select the skill for
technical documentation work.

### Pi

Create a Pi skill link:

```sh
mkdir -p ~/.pi/agent/skills
ln -s \
  ~/Projects/google-dev-docs-skill/skill \
  ~/.pi/agent/skills/google-dev-docs-style
```

Invoke with `/skill:google-dev-docs-style`, or ask Pi to use the
`google-dev-docs-style` skill.

### Cursor

Create a Cursor skill link:

```sh
mkdir -p ~/.cursor/skills
ln -s \
  ~/Projects/google-dev-docs-skill/skill \
  ~/.cursor/skills/google-dev-docs-style
```

Invoke `/google-dev-docs-style` from Agent chat. Cursor also discovers skills
installed for Codex and Claude Code. If one of those copies is visible, don't
add a second Cursor copy.

To update any installation, pull the repository:

```sh
git -C ~/Projects/google-dev-docs-skill pull --ff-only
```

## License

The original repository packaging and metadata are available under the
[MIT License](LICENSE). Google-derived documentation remains subject to the
[Creative Commons Attribution 4.0 License][cc-by-4]
as described in [NOTICE](NOTICE).

[cc-by-4]: https://creativecommons.org/licenses/by/4.0/
[google-style-guide]: https://developers.google.com/style/
