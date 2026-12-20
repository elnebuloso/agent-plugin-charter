# Agent Guide

This repo is the `charter` plugin: rule files for coding agents plus the skills around them. Rules
reach a project only through `/charter:install-rules`, which writes them as plain files to
`.claude/rules/agent-plugin-charter/`. Nothing here is active while you work in this repo.

## Rules are installed, never injected

- No hooks. Injecting rule text through a `SessionStart` hook was tried and dropped: subagents
  never see it, it needs a Unix shell, settings can only be per user, and nobody can edit what they
  got. The README's "Why" section is the public version of this; keep the two consistent.
- Every rule file is self-contained. An installed copy is all a project has — no links into this
  repo, no reference to the plugin, no "delete this if it doesn't apply" inside a rule.

## How rules are written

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

## Settings

- `<UPPERCASE_NAME>` in a rule is a setting the project chooses at install time. Every one in use
  is listed under "Settings" in `skills/install-rules/SKILL.md`, with a default or none, and a
  common alternative — `AskUserQuestion` needs two options. A placeholder missing from that list
  is never asked for. `grep -rno '<[A-Z_]*>' rules` lists the ones in use.
- Lowercase brackets like `<topic>` or `<adr-dir>` are filled in by the model at runtime.
- A skill that needs a setting reads it from the installed rule, the way `adrs-consolidate` reads
  `<ADR_DIRECTORY>` from `.claude/rules/agent-plugin-charter/adrs.md`, and asks when the rule is
  not installed. It never hardcodes the default.

## README.md

- The rules table lists every file in `rules/`; each skill in `skills/` has its own section,
  headed ``### <Name> – `/charter:<skill-name>` ``. Agents in `agents/` are building blocks of a
  skill and are described with it.
- A skill section opens with its command in a `text` code block, so it can be copied. A skill
  that takes arguments gets a `#### With arguments` subsection with one example call, again as a
  code block.
- A rule or skill and its README entry change in the same commit.

## Plugin description

- The one-sentence description lives in four places and must stay identical:
  `.claude-plugin/plugin.json`, the GitHub repo description, the plugin's entry in
  `elnebuloso/agent-plugins` (`.claude-plugin/marketplace.json` and its README table) and the first
  paragraph of `README.md`.
- When it changes, update all four — the marketplace repo and the GitHub description are separate
  steps; remind the user.

## Language

Everything here is written in English: rules, skills, agents, README, commits. `<LANGUAGE>` is how
an adopting project chooses its own.

## Public repository

- Never commit tokens, credentials, internal hostnames or personal data.
- Third-party content only under an MIT-compatible license, with attribution.

## Git

- Conventional Commits, English. The scope names the rule or skill:
  `feat(handbook): make the handbook directory a setting`.
- Markdown prose wraps at 100 columns; line endings are LF via `.gitattributes`.
- Run `claude plugin validate .` before pushing. Ask before pushing.
- Never force-push, amend pushed commits, or hard-reset.

## Versioning

- The version lives in `.claude-plugin/plugin.json`. Claude Code detects updates by this version
  only — without a bump, users get no update.
- Never change the version by hand. On a push to `main`, `.github/workflows/release.yml` runs
  semantic-release, which derives it from the Conventional Commits since the last tag, commits it as
  `chore: release <version>`, tags `v<version>` and publishes the GitHub release.
- `fix:`, `perf:` and reverts → patch, `feat:` → minor. While pre-1.0, a breaking change (`feat!:` /
  `BREAKING CHANGE:`) bumps the minor too; the rule in `.releaserc.json` that does this goes when
  1.0 is due. `docs`/`chore`/`ci`/`refactor`/`style` release nothing.
- The release commit lands on `main`: pull before the next push.
- A plugin update never changes a project's installed rules; users pull them in with
  `/charter:install-rules`.

<!-- BACKLOG.MD GUIDELINES START -->
<!-- backlog.md-instructions-version: 2.0.0 -->
<h2>Backlog.md</h2>
<p>This project uses Backlog.md for tasks (plans, acceptance criteria, Q&amp;A), drafts, milestones, docs and project decisions.</p>
<ul>
<li><code>backlog agent-instructions</code> — Start here for Backlog work.</li>
<li><code>backlog &lt;command&gt; --help</code> — Commands and options (record changes via CLI only).</li>
</ul>
<!-- BACKLOG.MD GUIDELINES END -->
