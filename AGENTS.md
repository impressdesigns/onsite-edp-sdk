# AGENTS.md

Operational guidance for AI agents working in this SDK. Setup, pull request and release steps: [CONTRIBUTING.md](CONTRIBUTING.md).

## Project Overview

`idi-onsite-edp-sdk` is a typed Python library for building OnSite EDP documents (order, customer, contact, design, product and payment blocks) and serializing them to EDP text. It makes no network calls.

- **Stack:** Python 3.14 or newer, [uv](https://docs.astral.sh/uv/), Pydantic; Sphinx with furo and sphinx-autoapi for the docs.
- **Distribution:** `idi-onsite-edp-sdk`, importable as `onsite_edp_sdk`, published to PyPI when a GitHub release is published.
- **Docs:** https://impressdesigns.github.io/onsite-edp-sdk/, built from `docs/` and published by `docs.yaml` from `main`.

## Development & Verification Commands

```bash
# Sync every dependency group (dev, tests, docs)
uv sync --all-groups

# Run linters (prek, ruff format + ruff check --fix, mypy --strict, ty) -- rewrites files
uv run nox -s lints

# Run the test suite
uv run nox -s tests

# Build the docs into site/, warning on every unresolved cross-reference
uv run nox -s docs

# Non-mutating equivalents of what CI runs
uv run prek run --all-files
uv run ruff format --check .
uv run ruff check .
uv run mypy --strict src/ tests/
uv run ty check .
uv run python -m coverage run -m pytest -v
```

## Critical Invariants

- **The SDK knows OnSite and nothing else.** No caller's business rules, names, IDs or defaults; anything a caller chooses is a parameter.
- **Strict in.** Every block is a validated Pydantic model, so a bad value fails before a document is written.
- **A change someone using the package would notice bumps `version` in `pyproject.toml` and adds a curated entry to `docs/changelog.rst`** in the same pull request. An entry (`:feature:`, `:bug:` or `:support:`, from the `releases` Sphinx extension) tells that person what changed and what they need to do, never a commit title; a breaking change says **Breaking:**. The pull request that bumps the version adds its `- :release:` line above the entries it ships, so the changelog is ready before the release is published.
- **`docs/field-list.rst` is OnSite's published field list.** A block's fields follow it; a change to a field cites the row it relies on.
- **This repository is public.** Nothing private goes in it: no customer, employee or account names, no internal hostnames, no links into private repositories, and only made-up credentials and IDs in tests and docs.

## Where Things Live

```
src/onsite_edp_sdk/
└── models.py           # The EDP blocks and EDPDocument.to_edp()
tests/                  # test_models.py: serialization
docs/                   # Sphinx guides and changelog.rst; autoapi builds the module index
noxfile.py              # lints, tests, docs, clean
pyproject.toml          # Package, dependency groups, ruff/mypy/ty/coverage/pytest settings
.github/workflows/      # ci.yaml, docs.yaml (GitHub Pages), python-publish-pypi.yaml
```

## Canonical References

- OnSite's EDP documentation: https://www.shopworkshelp.com/index.php?solution_id=1037
- This SDK's documentation: https://impressdesigns.github.io/onsite-edp-sdk/
