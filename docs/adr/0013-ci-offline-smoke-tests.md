# 0013. Gate pushes and PRs with offline CLI smoke tests on GitHub Actions

- **Status:** Accepted (retrospective, inferred 2026-12-02)
- **Repository:** sw30labs/oscal-zero-trust-lens @ `d4e311b`

## Context

The real pipeline needs an OpenAI key and the NIST submodule; CI should not spend tokens.

## Decision

Commit d4e311b added `.github/workflows/ci.yml` (on every push and pull request; Ubuntu, Python 3.11; `pip install -e .[dev]`; `ruff check tests`; `pytest -q`) with `OPENAI_API_KEY=test-key`. `tests/test_cli_smoke.py` covers `--help`, a JSON happy path with `build_graph` and `load_catalog_controls` monkeypatched to fakes, and the missing-catalog exit code.

## Consequences

**Positive**

- No network or LLM calls in CI.
- Exit-code behaviour is pinned.

**Negative**

- Agents, loader and gap arithmetic have no tests; ruff lints only `tests/`.
- The checkout step does not fetch submodules (not needed by the smoke tests).
- The last CI run on `main` (d4e311b, 2026-02-24) concluded `failure`; logs have expired, cause unknown (A-011).

## Alternatives considered

- Live integration tests against OpenAI (not chosen).

## Evidence

- `.github/workflows/ci.yml`
- `tests/test_cli_smoke.py`
- Commit d4e311b ("Add CI workflow and CLI smoke tests")
- `gh run list` for main at d4e311b: conclusion failure
