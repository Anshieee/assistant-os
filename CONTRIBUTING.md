# Contributing

Thanks for taking a look. assistant-os is plain Markdown plus Python hooks with no dependencies
beyond the standard library, so most changes stay inside one module folder.

## Getting set up

```bash
git clone https://github.com/ozkanerbatuhan/assistant-os
cd assistant-os
python .claude/tests/test_system.py
```

The test suite installs the system into a temporary folder and runs every hook the way
Claude Code runs it (same working directory, stdin and environment). It needs only Python 3.8+
and git. Run it from a plain terminal: inside a Claude Code session, the session's environment
variables can change the result.

## Before opening a pull request

- `python .claude/tests/test_system.py` passes. It includes a hygiene test that rejects personal
  names, absolute paths and secrets in tracked files.
- A new hook or script has a test that calls it as Claude Code would, and checks an outside
  effect (a file was written, a line was added), not only its exit code.
- User-facing changes get a line in `CHANGELOG.md` under the next version.

## House rules

- **Standard library only.** A module that needs a package is not a core module.
- **Hooks fail open.** A hook that crashes must not block the user's session. Catch, log, exit 0.
- **Measure, don't assume.** Session-start injection has a budget. If you add context, show how
  many characters it costs.
- **One module, one folder.** A module lives under `.claude/modules/<name>/` and is listed in
  `.claude/modules.json`. It must turn on and off cleanly through `setup.py enable` / `disable`.
- **English in code, comments and commits.** Translations of the README are welcome.
- Comments explain *why*, not *what*.

## AI-assisted contributions

AI tools are welcome here. This project is itself built for Claude Code. Two conditions:

1. You have read and understood every line you submit, and you can explain it in review.
2. The pull request says which parts an AI tool wrote or changed, in one line.

A pull request that the author cannot explain will be closed.

## Reporting a bug

Include your OS, Python version, Claude Code version, which modules you installed, and the
output of `python .claude/tests/test_system.py`. If a hook misbehaved, attach the relevant lines
from the `log/` folder (remove anything private first).
