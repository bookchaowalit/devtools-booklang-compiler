# Agent Instructions

What this repository is and how it is laid out: [README.md](README.md).

- Human-facing replies are in Thai by default; keep code, commands and identifiers as they are.
- Never print, commit or copy secrets; environment files stay out of Git.
- Work on a branch and open a pull request. Merge only when every check on its latest commit passed.
- Fix what a check finds. Do not loosen, skip or delete the check.

## Commands

<!-- commands: platform-ci-workflows scripts/repo_standard.py -->
Python 3.11:

```bash
uv sync --frozen --all-extras --no-editable  # install
uvx ruff@0.17.1 format .  # format the code
uvx ruff@0.17.1 check .  # lint
python -m pytest -q --cov && book-lang check examples/hello.book && book-lang run examples/hello.book && book-lang compile examples/hello.book --out "$RUNNER_TEMP/hello.ir.json" && book-lang exec "$RUNNER_TEMP/hello.ir.json"  # test
```

The file layout, script names and formatters follow the shared
[repository standard](https://github.com/bookchaowalit/platform-ci-workflows/blob/main/standard/README.md).
