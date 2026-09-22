# Agent setup

Working configuration for AI coding agents (Claude Code, Codex, and similar)
used on this fork.

**None of it is committed.** Agent configuration is local working setup, not
project content, and this repository is public — so the files live only in your
clone, excluded from git. This page is the source of truth: clone the repo,
run the prompt below, and your agent configuration is rebuilt.

## Why untracked

Three reasons:

1. **It is not project content.** The upstream project does not use this
   workflow. Committing it would push personal tooling into any pull request
   sent to the parent repository.
2. **It keeps the tree clean.** Planning lives in
   [Issues](https://github.com/mafreitas/OpenLap/issues) and this wiki, not in
   committed markdown.
3. **It is a safety surface.** Agent config tends to accumulate local paths and
   environment details. Keeping it out of git removes the risk entirely rather
   than relying on review to catch it.

## What gets created

| Path | Purpose |
|---|---|
| `AGENTS.md` | Binding rules for any agent working in the repo — above all, never publish private data |
| `docs/PROJECT.md` | Local kanban board (untracked) |
| `docs/BOARD-LOG.md` | Append-only log of board changes (untracked) |
| `.git/info/exclude` entries | Keeps all of the above out of git permanently |

Skills (board management, session start/end) are **user-level**, not
repo-level — they live in your agent's own config directory and work across all
projects. The prompt below creates them there.

## Setup prompt

Clone the repository, then paste this into Claude Code (or an equivalent agent)
from the repository root.

````text
Set up the untracked agent configuration for this repository. This repo is a
PUBLIC fork that processes motorsport telemetry and dashcam video. Nothing you
create here may be committed.

STEP 1 — Exclude the files from git first, before creating any of them.
Append to .git/info/exclude:

    docs/PROJECT.md
    docs/BOARD-LOG.md
    AGENTS.md
    CLAUDE.local.md
    .agents/
    .claude/

Do NOT touch .gitignore (it is tracked and shared with upstream). Do NOT
exclude CLAUDE.md — that one is tracked project documentation.
Verify with: git check-ignore -v AGENTS.md

STEP 2 — Create AGENTS.md in the repository root with these rules, written
strictly and without hedging:

  * THIS REPOSITORY IS PUBLIC. Git history is permanent — deleting a file in a
    later commit does not remove it from history, clones, forks or cached
    views. Treat every `git add` as irreversible publication.

  * NEVER COMMIT, and never quote in code, comments, tests, commit messages,
    issues or wiki pages:
      - Credentials: API keys, tokens, passwords, OAuth secrets, private keys
      - Identity: email addresses, phone numbers, third-party real names
      - Absolute paths that leak a username (/Users/<name>, /home/<name>,
        C:\Users\<name>) — use ~/ or a relative path
      - Telemetry files (.vbo, .csv, .gpx, .xrk, .ld) from real sessions.
        These carry GPS coordinates: a precise record of where a person was,
        when, and how fast. A trace starting at someone's house discloses
        their home address to metre precision.
      - Video from dashcams or action cameras — faces, number plates, and
        often burned-in GPS and timestamps
      - Anything from the application's user config directory (config, scan
        caches, logs) — these hold absolute local paths and session history
      - Screenshots or exported video showing any of the above

  * INSTEAD: synthesise fixtures. Build the minimum synthetic file the test
    needs, in a temp directory. Every existing test in tests/ does this.
    Anonymise coordinates to a public landmark. Refer to a real session by its
    shape ("a 25 Hz session, 15 laps"), never by its path.

  * CHECK BEFORE COMMITTING. Include this command in the file and verify it
    works before you finish — plant a fake path, address and key in a staged
    file, confirm it flags all three, then confirm it is silent on a clean
    diff:

        git diff --cached -U0 | grep -nEi \
          '/Users/|/home/[a-z]|C:\\\\Users|[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}|(api[_-]?key|secret|token|password|bearer)[[:space:]]*[:=]|-----BEGIN [A-Z ]*PRIVATE KEY'

    And check no data files were swept in:

        git diff --cached --name-only | grep -Ei '\.(vbo|csv|gpx|xrk|ld|mp4|mov|avi|json)$'

  * NEVER use `git add -A` or `git add .` without reading the staged list
    first. Stage named paths, then run `git status` and look at what is
    actually staged.

  * REMOTES: `origin` is this fork. `upstream` is the parent project and its
    push URL should be disabled locally. Never push to upstream and never open
    a pull request against it without being asked explicitly at that moment.
    Ask before any action visible to other people; approval for one such
    action is not approval for the next.

  * IF YOU LEAK SOMETHING: say so immediately and plainly. Treat any exposed
    credential as compromised — it must be revoked and rotated, not just
    deleted. Removing it from history requires a rewrite and force push, which
    breaks every clone and fork; that is the owner's decision, not yours.
    Present the options and wait.

  * PROJECT RULES: see CLAUDE.md for architecture, especially the DUAL
    RENDERING STACKS rule — every gauge exists twice, in frontend/js/gauges/
    for the live preview and in styles/ for video export. Changing one without
    the other makes the preview lie about what the export will produce.

  * TESTING: `python -m pytest tests/ -q` and `npm run test:run`. CHECK THE
    EXIT CODE, not the printed summary — both suites have printed a full pass
    line while exiting non-zero. Piping through `tail` hides this.

STEP 3 — Create docs/PROJECT.md as a kanban board with sections In Progress,
Backlog, and Done, and docs/BOARD-LOG.md as an append-only change log. Seed
the backlog from the open GitHub issues, in issue-number order. Note at the
top that both files are untracked and that tracked work lives in Issues.

STEP 4 — Create user-level skills in your agent's skills directory (for Claude
Code: ~/.claude/skills/<name>/SKILL.md, each with YAML frontmatter carrying
`name` and a `description` saying when to use it):

  - board          : show the board
  - board-add      : add an item to Backlog, with date; append to BOARD-LOG
  - board-move     : move an item between states, with a reason on backward
                     moves; append to BOARD-LOG
  - board-status   : detail for one item
  - board-health   : flag stale items, WIP-limit violations, orphaned branches
  - session-start  : read the board, run git status, summarise and suggest a
                     next action
  - session-end    : capture accomplished / decisions / blockers / next step

  These skills must NOT commit the board files — they are untracked by design.
  If a skill template you find elsewhere commits them, drop that step.

STEP 5 — Verify and report:
  - `git status --porcelain` is clean (no new files appear)
  - `git check-ignore -v AGENTS.md docs/PROJECT.md` confirms exclusion
  - `git ls-files --error-unmatch CLAUDE.md` still succeeds (stays tracked)
  - the leak-check command flags a planted secret and passes a clean diff
````

## Verifying afterwards

```bash
git status --porcelain                       # clean — nothing new staged
git check-ignore -v AGENTS.md                # excluded
git ls-files --error-unmatch CLAUDE.md       # still tracked
```

If `git status` shows `AGENTS.md` as untracked, the exclude step was missed or
run after the file was created. Fix `.git/info/exclude` before doing anything
else.

## A note on scope

The workflow this describes — kanban board, session handoff, board health
checks — is deliberately written out in full here rather than pointing at an
external toolkit, so that anyone cloning this repository can rebuild it without
needing access to anything else.
