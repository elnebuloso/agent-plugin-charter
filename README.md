# charter

Rules for coding agents — pick the ones your project needs, installed as files you own.

## Why rules you install beat rules a plugin injects

Every project's `CLAUDE.md` tends to end up as a list of good intentions — *write clean code*,
*keep it simple*. The model agrees with all of it and carries on as before, because none of it is a
decision it can act on. The rules here are the other kind: specific enough to change what gets
written.

Getting such rules into a project through a plugin is the hard part. Claude Code plugins can ship
skills, agents and hooks, but no rules — the usual workaround is a `SessionStart` hook that prints
the rule text into every session. We built that first and tested it. It falls short:

- **Subagents never see it.** Hook output reaches the main session only. A reviewer agent checking
  code against the rules has no rules to check against — unless a second hook re-encodes the text
  as JSON, which pulls in `jq` or a script.
- **It needs a Unix shell.** On Windows without Git Bash, hooks run in PowerShell and the rule
  silently never loads.
- **One setting for every project.** Plugin options are stored per user, so ADRs in German
  here and specs in English there is not possible.
- **You can't edit it.** A rule you disagree with stays on, unless you switch off the whole plugin.
- **Updates change your rules unread.** Every plugin update rewrites the rules in every project at
  once.

This plugin takes the other road: `/charter:install-rules` writes the rules into your project as
plain files under `.claude/rules/agent-plugin-charter/`. From there, Claude Code does what it does
with any rule file — and everything above turns around:

- **Native.** Loaded at every session start, in every subagent, again after `/compact`. No hooks,
  no shell, no `jq`; it works on Windows as it does anywhere.
- **Your choice, per project.** You pick which rules a project gets. A project without ADRs never
  carries the ADR rules.
- **Settings per project, per rule.** Language, ADR directory, mockup directory — asked once,
  kept in the file, kept on every update.
- **Yours to edit.** Read what was written and delete what you disagree with. A rule you don't
  actually want is worse than no rule, because the model will follow it.
- **Updates you decide on.** Run `/charter:install-rules` again: it shows what the new version
  changes and overwrites only on your yes.
- **Shared through git.** Commit the files and the whole team works under the same rules — whether
  or not they installed the plugin.
- **Plain Markdown.** Nothing in a rule file is specific to Claude; the text reads the same to any
  coding agent you point at it.

## Installation

```bash
claude plugin marketplace add elnebuloso/agent-plugins
claude plugin install charter@elnebuloso
```

Then, in each project that should follow the rules, run `/charter:install-rules`. It writes them
to `.claude/rules/agent-plugin-charter/`, apart from the project's own rules, and Claude Code loads
them like any other file under `.claude/rules/` — in every session, in subagents, after `/compact`.
Read what it wrote and delete what you disagree with; the files are yours from then on.

Update — auto-update is off for this marketplace unless you switch it on under `/plugin`. A plugin
update never touches a project's rules; run `/charter:install-rules` again to compare and pull them
in:

```bash
claude plugin marketplace update elnebuloso
claude plugin update charter@elnebuloso
```

## Rules

| Rule | For whom | What it covers |
| --- | --- | --- |
| `base.md` | Any project, any language | Working principles, design conventions, no push unless asked and no rewriting of pushed history |
| `adrs.md` | Projects that keep architecture decision records | Read the decision record before working in an area, plus when and how to write one, supersede one and keep the index |
| `backlog.md` | Users of the Backlog.md CLI | How task entries are written and kept current |
| `chat.md` | Anyone who wants to see that the rules are loaded | A marker at the start of every final chat reply |
| `commits.md` | Projects that use Conventional Commits | One coherent change per commit, always with a scope, which type cuts a release, empty `feat` commits on request, `git pull --rebase` before a push |
| `design.md` | Web frontends whose visual design is agreed and written down | Styling only with the values in the design file; what it leaves open is asked, not invented |
| `make.md` | Projects driven by a `Makefile` | Run the target instead of the command behind it, and what a command has to earn before it becomes one |
| `private-directory.md` | Anyone who keeps files in the repo the agent must not touch | A directory the agent never reads, searches or edits, unless the user names a file |
| `superpowers.md` | Users of the Superpowers plugin | File naming, language and standing of specs and plans |
| `tests.md` | Projects with automated tests | What gets a test and at which level, a regression test for every bugfix, no test that fails on its own |
| `v0-adrs.md` | Projects below 1.0 that keep architecture decision records | Every ADR stays a draft until the user reviews them all before 1.0: a direction, not a constraint, rewritten rather than superseded |
| `v0-commits.md` | Projects below 1.0 whose release tooling derives the version from commits | No breaking-change markers, so no commit cuts `1.0.0` |
| `v0-database.md` | Projects below 1.0 with a database schema | No migrations below 1.0; the first one is created from the final schema as the last step before it |
| `v0-design.md` | Web frontends whose visual design is not agreed yet | Structure and function only: no own styling, browser defaults, third-party styling unmodified — mockups exempt |

Some rules carry settings the project chooses at the first install: the rules that govern prose —
`adrs`, `backlog`, `superpowers` — ask for the language that prose is written in, one answer per
rule; `adrs` also asks where the ADRs live (default `docs/decisions`), `v0-design` where the mockups
live (default `docs/mockups`), `design` where the agreed design is written down (default
`docs/design.md`), `private-directory` where the private files live (default `docs/private`). The
answers stay in the installed files, and updates keep them.

`private-directory` is a limit the model keeps, not a lock. A search can still reach the directory
by accident; keeping it in `.gitignore` hides it from searches that honour that file, ripgrep among
them, and a deny rule in the project's `.claude/settings.json` blocks Claude Code's file tools
outright — adjust the path to the one you chose:

```json
{
  "permissions": {
    "deny": ["Read(./docs/private/**)", "Edit(./docs/private/**)"]
  }
}
```

The `v0-` rules hold for one phase of a project and are deleted from it when that phase ends: at
1.0, or for `v0-design` once the visual design is agreed — then `design` takes over.

## Skills

The audits, mockups, UX analysis, ADR consolidation and testing strategy moved to the
[werkbank](https://github.com/elnebuloso/agent-plugin-werkbank) plugin in 0.21.0: install it with
`claude plugin install werkbank@elnebuloso` and call `/werkbank:<skill>` instead of
`/charter:<skill>`. The `handbook` rule and its audit are gone; `/werkbank:write-documentation`
writes product documentation instead.

Rules changed names in 0.22.0: `releases` is part of `commits` now, and `private-notes` is called
`private-directory`. The points on tests and on Conventional Commits moved from `base` to `tests`
and `commits`. Run `/charter:install-rules` with the new names; it offers to delete the old files.

### Install rules – `/charter:install-rules`

```text
/charter:install-rules
```

Shows which rules the project has, which are missing and which differ from the plugin's version, and
asks which ones to install or update. A rule whose tool is missing from the system, or that is
written for a phase the project has left, is only named. Where rules are installed already, it first
offers to update only those — no picking again; rules not installed yet are named, not offered. A
copy that differs is only overwritten after it says what would change and gets an explicit yes, once
for all or per rule — the project's own edits would be lost. A rule the plugin no longer ships is
listed too, and deleted on request; nothing outside `.claude/rules/agent-plugin-charter/` is
touched.

#### With arguments

Rules and a language can be passed directly:

```text
/charter:install-rules base backlog make German
```

This installs those three rules without asking which ones, with German wherever a rule asks for a
language; settings still missing are asked for.
