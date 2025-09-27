# kilcer927 utilities

This repository contains a small collection of cleaned utility functions originally copied from a `.gitattributes` file and wrapped into a runnable Python module.

Files
- `927_kilcer.py` - The original cleaned module with utilities and a CLI (filename starts with digits).
- `kilcer927.py` - Importable alias module that re-exports the implementations in `927_kilcer.py`. Prefer importing `kilcer927` in your projects.
- `tests/test_927_kilcer.py` - Pytest test suite covering the public functions.

Quick usage

Import functions in Python:

```python
from kilcer927 import sum_of_positives, is_palindrome

print(sum_of_positives([1, -2, 3]))
print(is_palindrome("A man a plan a canal Panama"))
```

Run the CLI demos (non-interactive)

```bash
# Show CLI help
python3 927_kilcer.py -h

# Run a single demo
python3 927_kilcer.py sum_demo
python3 927_kilcer.py pal_demo "racecar"
python3 927_kilcer.py fac_demo 6
python3 927_kilcer.py table_demo

# Run all demos sequentially
python3 927_kilcer.py all_demo
```

Run tests

```bash
# From the repository root
pytest -q tests/test_927_kilcer.py
```

Notes
- `kilcer927.py` is the recommended module name for importing from other code. The `927_kilcer.py` file exists for historical reasons and is still usable as a script.
- If you want to remove `927_kilcer.py` and keep only `kilcer927.py`, I can do that for you.

Contact
- If you want changes to the function set, additional tests, or CI integration (GitHub Actions), tell me and I will add them.

## Contributing

Thanks for considering contributing! A few notes to help keep the project consistent.

- Fork the repository and create feature branches from `main` (branch names like `feature/<short-desc>` or `fix/<short-desc>`).
- Open a pull request against `main` with a clear title and description of the change.
- Small, focused PRs are easier to review.

Please include tests for any new behavior and run the test suite locally before opening a PR.

## Development setup

Clone the repo and create an isolated Python environment (venv recommended):

```bash
git clone <repo_url>
cd <repo_name>
python3 -m venv .venv
source .venv/bin/activate
pip install -U pip
pip install -r requirements.txt  # optional if you create it, otherwise install pytest
pip install pytest
```

If you don't have a `requirements.txt`, install pytest and any formatter/linter you prefer (examples below).

Run tests:

```bash
pytest -q tests/test_927_kilcer.py
```

Run the CLI demo:

```bash
python3 927_kilcer.py all_demo
```

## Formatting & linting

To keep code consistent, we recommend using Black and Ruff (or flake8) for formatting and linting.

Example install and run:

```bash
pip install black ruff
black .
ruff check .
```

Optionally add pre-commit hooks (recommended):

```bash
pip install pre-commit
pre-commit install
```

Add a `.pre-commit-config.yaml` with hooks for `black` and `ruff` if you'd like; I can add one in a follow-up.

## Packaging & distribution

If you want to package this project for distribution (PyPI) the modern approach is to use a `pyproject.toml`. Here is a minimal example using setuptools:

pyproject.toml (example)

```toml
[build-system]
requires = ["setuptools>=42", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "kilcer927"
version = "0.1.0"
description = "Small collection of utility functions"
authors = [ {name = "Your Name", email = "you@example.com"} ]
readme = "README.md"
license = { text = "MIT" }
requires-python = ">=3.8"
dependencies = []
```

Build a source distribution and wheel locally:

```bash
python -m build
# or with setuptools directly
python -m pip wheel . -w dist/
```

Upload to Test PyPI and PyPI using Twine:

```bash
pip install twine
twine upload --repository testpypi dist/*
# After verifying, upload to the real PyPI
twine upload dist/*
```

If you'd prefer `poetry` or `flit` for packaging, I can provide equivalent config and instructions.

## Continuous integration

I can add a GitHub Actions workflow to run tests and lint on push/PR. Example: run `pytest` and `ruff` on Python 3.8-3.12. Tell me if you'd like that and whether to add a workflow file under `.github/workflows/ci.yml`.

## Questions or changes

If you'd like me to generate the `pyproject.toml`, `.pre-commit-config.yaml`, or a GitHub Actions CI file, say which one and I'll add it.
