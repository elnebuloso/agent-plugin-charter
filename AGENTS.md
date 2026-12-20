# Agent Guide

## Development

This section is the same in every `elnebuloso/agent-plugin-*` repo: change it in all of them or not
at all. What holds for one plugin only goes under "Plugin".

### Plugin description

- The one-sentence description lives in four places and must stay identical:
  `.claude-plugin/plugin.json`, the GitHub repo description, the plugin's entry in
  `elnebuloso/agent-plugins` (`.claude-plugin/marketplace.json` and its README table) and the first
  paragraph of `README.md`.
- When it changes, update all four — the marketplace repo and the GitHub description are separate
  steps; remind the user.

### Skills in README.md

- Each skill in `skills/` has its own section under `## Skills`, in the form of the existing ones. A
  skill and its section change in the same commit.
- Agents in `agents/` are building blocks of a skill and are described with it.

### Public repository

- Never commit tokens, credentials, internal hostnames or personal data.
- Third-party content only under an MIT-compatible license, with attribution. No license means no
  copying: the method may be credited, the text must be original.

### Git

- Conventional Commits in English, always with a scope: the skill, agent or rule, as in
  `fix(<skill-name>): …`, otherwise the area, such as `release`, `readme` or `agents`.
- One commit per completed, coherent step.
- Markdown prose wraps at 100 columns.
- Run `claude plugin validate .` before pushing. Ask before pushing.
- Never force-push, amend pushed commits, or hard-reset.

### Versioning

- Never change `version` in `.claude-plugin/plugin.json` by hand: a push to `main` releases from the
  commits since the last tag. Users get an update only through a new version.
- `fix:`, `perf:` and reverts → patch, `feat:` → minor, breaking changes → minor while pre-1.0 (the
  rule for that is in `.releaserc.json`). `docs`/`chore`/`ci`/`refactor`/`style` release nothing.
- The release commit lands on `main`: pull before the next push.

## Plugin

This repo is the `charter` plugin: rule files for coding agents and the skill that installs them.
Skills that do other work belong in `elnebuloso/agent-plugin-werkbank`. Rules reach a project only
through `/charter:install-rules`, which writes them as plain files to
`.claude/rules/agent-plugin-charter/`. Nothing here is active while you work in this repo.

### Rules are installed, never injected

- No hooks: injecting rules at session start was tried and dropped, see "Why" in `README.md`.
- Every rule file is self-contained. An installed copy is all a project has — no links into this
  repo, no reference to the plugin, no "delete this if it doesn't apply" inside a rule.

### How rules are written

Every file under `rules/` meets the same five criteria:

- **Checkable, not aspirational.** A rule can be applied while writing; `write robust code` cannot.
- **Limits, not goals.** Say what not to produce; models overproduce.
- **No assumptions about the setup.** `base.md` names no language, build tool or pipeline; every
  other rule names nothing beyond the one dependency it exists for, and names that itself.
- **Nothing said twice.** Not within a rule, not across rules.
- **Always on.** No `paths:` frontmatter — a scoped rule misses the file that does not exist yet.
  A rule set that grows past a page of prose (template, worked example, migration guide) becomes a
  skill instead.

A new rule that fails one of them belongs in the discussion, not in a file.

### Settings

- `<UPPERCASE_NAME>` in a rule is a setting the project chooses at install time. Every one in use
  is listed under "Settings" in `skills/install-rules/SKILL.md`, with a default or none, and a
  common alternative — `AskUserQuestion` needs two options. A placeholder missing from that list
  is never asked for. `grep -rno '<[A-Z_]*>' rules` lists the ones in use.
- Lowercase brackets like `<topic>` or `<adr-dir>` are filled in by the model at runtime.
- Skills in `werkbank` read settings from the installed `adrs`, `backlog`, `design` and `v0-design`
  rules. Renaming one of these files or the target directory breaks them.

### README.md

- The rules table lists every file in `rules/`; a rule and its entry change in the same commit.
- A skill section opens with its command in a `text` code block, so it can be copied. A skill
  that takes arguments gets a `#### With arguments` subsection with one example call, again as a
  code block.

### Language

Everything here is written in English: rules, skills, README. `<LANGUAGE>` is how an
adopting project chooses its own.
