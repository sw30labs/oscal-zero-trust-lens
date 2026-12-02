# 0008. Compute coverage numbers in code; use the LLM only for the narrative

- **Status:** Accepted (retrospective, inferred 2026-12-02)
- **Repository:** sw30labs/oscal-zero-trust-lens @ `d4e311b`

## Context

The report mixes metrics (coverage per dimension, missing core controls) with prose recommendations.

## Decision

`gap_analyzer_node` counts, per dimension, classified controls and implemented ones, giving `coverage = round(100 × implemented / total, 1)`, and lists unimplemented `core` controls. Only this computed payload is sent to the LLM, which returns `summary` and `gaps`. The final `ZTReport` takes the numbers from code and the prose from the model.

## Consequences

**Positive**

- Percentages and missing-control lists are reproducible given the same annotations.
- The model cannot alter the metrics.

**Negative**

- A control mapped to several dimensions counts once in each, so dimensions are not independent.
- If the LLM call fails, the report still has numbers but the summary is an error string.

## Alternatives considered

- Letting the LLM compute or estimate coverage (not chosen).

## Evidence

- `src/oscal_zt/agents/gap_analyzer.py` (`counts_by_dim`, `implemented_by_dim`, `missing_core_by_dim`, `ZTReport(...)`)
