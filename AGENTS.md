# factory-test-calc

A tiny Python calculator library, used to test the software factory.
Python 3 standard library only; no dependencies.

## Layout

- `calc.py`: the calculator functions.
- `tests/`: `unittest` tests, one test class per function.

## Setup

A fresh checkout needs no setup: there are no dependencies to install.

## Validation

```bash
python3 -m unittest discover -s tests -t .
```

## Conventions

- One function per operation in `calc.py`, with a one-line docstring.
- Every function has tests in `tests/test_calc.py`.

## Software factory

`/factory run` builds every open GitHub issue labeled `factory` through
intake → spec → build → gate → review → approve, one PR per issue. State is in
`factory/jobs/` (gitignored); `factory/bin/job` is its only writer. Checks:
`factory/checks.sh`. Dashboard: `cd factory && python3 -m http.server --bind 127.0.0.1`,
then open http://localhost:8000/dashboard.html.

Each job works in its own git worktree, a full checkout of the repo at
`.worktrees/<job-id>` (gitignored). A tool run from the repo root that doesn't
read `.gitignore` sees those copies too; exclude `.worktrees/` in its config.

### Windows

The factory runs on Windows with Git for Windows (Git Bash) and the GitHub CLI
(`gh`) on `PATH`. `factory/checks.sh` always runs under Git Bash, never WSL.
`.gitattributes` keeps `factory/bin/*` and `*.sh` in LF so their shebangs work
from Git Bash; if one still fails, call it through Python instead, e.g.
`python factory/bin/job queue`.
