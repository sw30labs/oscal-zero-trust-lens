# 0012. Ship as a src-layout setuptools package with an `oscal-zt` CLI and three output formats

- **Status:** Accepted (retrospective, inferred 2026-12-02)
- **Repository:** sw30labs/oscal-zero-trust-lens @ `d4e311b`

## Context

Users run the analysis from a shell and may want machine-readable or document output.

## Decision

`pyproject.toml` builds with setuptools from `src/` and exposes `oscal-zt = oscal_zt.cli:main` (also `python -m oscal_zt.cli`). The CLI takes `--catalog`, `--ssp`, `--save-lens`, `--verbose` and prints a console report (emoji status: ≥75% ✅, ≥50% ⚠️, else ❌; 20-char bars), `--json`, and/or `--markdown [path]`; JSON and Markdown can both be requested in one run.

## Consequences

**Positive**

- One entry point serves humans, scripts and docs.
- `pip install -e .` gives a working command.

**Negative**

- `pyproject.toml` declares an MIT licence and placeholder author/URLs, while `LICENSE` and README say Apache-2.0 (A-006).
- `run_pipeline()` in `graph.py` duplicates what the CLI does and is unused by it.

## Alternatives considered

- Script-only usage without packaging (not chosen).

## Evidence

- `pyproject.toml` (`[project.scripts]`, `license`, `authors`, `[project.urls]`)
- `LICENSE` (Apache-2.0)
- `src/oscal_zt/cli.py` (`main`, `print_report`, `render_markdown`)
