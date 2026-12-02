# 0011. Fail soft inside nodes, fail hard at the CLI boundary

- **Status:** Accepted (retrospective, inferred 2026-12-02)
- **Repository:** sw30labs/oscal-zero-trust-lens @ `d4e311b`

## Context

Network/LLM errors and missing files can happen at each step.

## Decision

Nodes catch exceptions and degrade: the classifier returns no annotations on parse or call failure, the SSP mapper returns an empty set on a missing or bad file, the gap analyzer returns an empty state when nothing was annotated and a fallback summary on LLM failure. The CLI exits 1 when the catalog path is missing, the catalog fails to load, the graph raises, or no report is produced.

## Consequences

**Positive**

- A partial failure still yields a report where possible.
- Clear non-zero exit codes for scripted use (covered by a smoke test).

**Negative**

- A missing SSP silently produces 0% coverage instead of an error.
- Errors surface only in logs, which are INFO-level by default.

## Alternatives considered

- Raise on every failure (not chosen).

## Evidence

- `src/oscal_zt/agents/classifier.py`, `ssp_mapper.py`, `gap_analyzer.py` (try/except blocks)
- `src/oscal_zt/cli.py` (`sys.exit(1)` paths)
- `tests/test_cli_smoke.py` (`test_missing_catalog_exits_nonzero`)
