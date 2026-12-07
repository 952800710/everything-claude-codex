# Write your first skill

A skill in this repo is one folder with one markdown file. No code needed:
the agent reads the file and follows it. This guide walks through a real
one, `/standup`, then shows you how to write your own and test it in
Claude Code and Codex.

If you only need the short version, it is in
[CONTRIBUTING.md](../CONTRIBUTING.md) ("Add a skill") and in the
[Contributing section](../README.md#contributing) of the README.

## The worked example: `/standup`

The skill lives at `skills/standup/SKILL.md`. Open it and you will see two
parts: a frontmatter block, then the instructions.

### 1. The folder

```
skills/
  standup/
    SKILL.md
```

One skill, one folder, one file. The folder name is the skill name: the
folder is `standup` and the frontmatter says `name: standup`. Keep them
the same — every skill in this repo does.

### 2. The frontmatter

```yaml
---
name: standup
description: Use when the user says "/standup", "standup", "stand-up", "daily standup", "what did I do yesterday", "what am I doing today", "what are my blockers", or wants a quick standup summary
---
```

Two fields, both required:

- `name`: the slash command. This is what you type (`/standup`).
- `description`: the trigger. This is the important one — it is how the
  agent decides the skill applies. List the exact phrases a user might
  say, including the slash command itself, plain words ("standup",
  "stand-up"), and the underlying need ("what did I do yesterday",
  "what are my blockers"). If a phrase is missing here, the agent may
  never offer the skill for it.

Copy the frontmatter shape from
[`skills/boot/SKILL.md`](../skills/boot/SKILL.md) when you start your own.

### 3. The instructions

Everything below the frontmatter is what the agent does. `/standup` has
three parts — copy this shape:

1. **What to read.** The files, in order, and how to find them:
   `daily/<yesterday>.md`, `daily/<today>.md`, `.remember/hot.md`.
   Dates are ISO format (`YYYY-MM-DD`); yesterday is today minus one
   calendar day.
2. **The exact output.** The headings, the order, and what to print when
   a file is missing ("No note for \<date\>."). No intro, no commentary
   after the last section.
3. **Rules.** The guard-rails: never invent items (every bullet must
   trace to text in one of the three files), say so in one line and move
   on if a file does not exist, one line per bullet.

Write the steps the agent should follow and the exact output format. If
the output matters, spell it out literally — the agent will follow what
you wrote, not what you meant.

## Write your own

1. Create the folder and the file:

   ```bash
   mkdir skills/<name>
   # then create skills/<name>/SKILL.md
   ```

   Replace `<name>` with your slash command, for example `gratitude`
   for a `/gratitude` skill.
2. Paste the frontmatter from `skills/boot/SKILL.md` and change `name`
   and `description`. Write the description as the list of phrases that
   should trigger it — the slash command, the plain words, and the need
   behind them.
3. Write the body: what to read, the exact output, the rules. Keep it
   short enough to read in one go. If you cannot explain a line, cut it.
4. Install it so you can try it:

   ```bash
   ./install.sh
   ```

   The installer links every folder in `skills/` into `~/.claude/skills`
   (Claude Code) and `~/.agents/skills` (Codex), so your skill shows up
   in both right away. To see what the installer would do without
   touching your machine, add `--dry-run`.

## Test it in Claude Code and Codex

You need a vault with the files your skill reads. `/standup` reads
`daily/<date>.md` notes and `.remember/hot.md` — if you do not have them
yet, create a throwaway vault first (or run the installer with
`--vault /tmp/test-vault`) and add a `daily/` note or two. Missing files
are fine: the skill is written to say "No note for \<date\>." and carry
on, so a half-empty vault still tests the shape of the output.

1. Re-run `./install.sh` after creating or changing the skill.
2. Open Claude Code and type `/standup`. Check three things: it
   triggers, the output has the Yesterday / Today / Blockers sections
   in that order, and every bullet traces to a real file.
3. Do the same in Codex. The skill file is shared — the same
   `SKILL.md` is linked into both agents — so if it works in one and
   not the other, say so on the issue or PR; that is useful signal, not
   a failure.
4. Try the edges: a missing daily note, a day with no blockers. The
   skill should say so in one line, never invent an item, and never
   error.

## Before you open a PR

```bash
python3 -m unittest discover tests
```

No packages are needed to run the tests (Python 3.9 or newer). This
guide is docs only, so it adds no behaviour and needs no new test — but
run the suite anyway; CI runs the same command on macOS and Linux,
Python 3.9 and 3.12.

The repo rules, from [CONTRIBUTING.md](../CONTRIBUTING.md):

- One change per PR. Link the issue with `Closes #N`.
- Add a test for anything you change in `hooks/` or `scripts/`. (Docs
  do not need one.)
- You should be able to explain every line. AI help is fine, but a PR
  you cannot answer questions about will be closed.

Done when: this guide exists, it is linked from the Contributing
section, and someone following it ends up with a working skill. If you
followed it and something snagged, say so — rough notes beat a polished
write-up, and a single sentence in the docs may be the fix.
