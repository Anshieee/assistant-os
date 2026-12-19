# AGENTS.md

Instructions for coding agents (Claude Code, Codex, Copilot, Cursor and others) working on this
repository. Humans: see [CONTRIBUTING.md](CONTRIBUTING.md); the rules are the same.

## What this repository is

A memory and self-correction system for Claude Code, installed into one folder. Plain Markdown
plus Python hooks. **Python standard library only**, Python 3.8+.

A development clone is the template, not an installed copy. Do not run `setup.py init` in it:
that turns the clone into an installed brain with personal memory files. The tests install into
a temporary folder for you.

## Layout

- `.claude/scripts/`: one script per feature; `hook.py` is the entry point Claude Code calls.
- `.claude/modules/<name>/`: optional modules, each listed in `.claude/modules.json`.
- `.claude/templates/`: files copied into a new install (memory skeleton, `CLAUDE.md`).
- `.claude/tests/test_system.py`: the whole test suite.

## Before you submit

1. Run the tests from a plain environment:

   ```bash
   python .claude/tests/test_system.py
   ```

   Inside a Claude Code session, the session's `CLAUDE*` environment variables leak into the
   hooks. Run with them removed, for example
   `env -u CLAUDECODE -u CLAUDE_CODE_SESSION_ID python .claude/tests/test_system.py`.
2. A new hook or script gets a test that runs it the way Claude Code runs it (same working
   directory, stdin, environment) and checks an outside effect: a file was written, a line was
   added. Exit code alone is not enough.
3. User-facing change: one line in `CHANGELOG.md` under the next version.

## Rules

- No third-party packages. A feature that needs one is not a core feature.
- Hooks fail open: catch, log, exit 0. A crashing hook must never block the user's session.
- Session-start context has a character budget. If you add injected text, state its size.
- No personal names, absolute paths, tokens or secrets in tracked files. The hygiene test checks.
- English in code, comments, commit messages and PRs.
- Do not edit `LICENSE` or `NOTICE`.

## Pull requests

- One issue per PR; write `Closes #N`.
- Say in one line which parts an AI tool wrote. The author must be able to explain every line.
- Say how you tested it and on which OS.
