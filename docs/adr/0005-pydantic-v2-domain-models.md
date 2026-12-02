# 0005. Model the domain with Pydantic v2 and Literal vocabularies

- **Status:** Accepted (retrospective, inferred 2026-12-02)
- **Repository:** sw30labs/oscal-zero-trust-lens @ `d4e311b`

## Context

Controls, annotations, gaps, reports and the cached lens pass between nodes, the CLI and disk.

## Decision

`models.py` defines `ControlMeta`, `ZTAnnotation`, `AnnotatedControl`, `ZTGapItem`, `ZTReport` and `ZTLens` as Pydantic `BaseModel`s, with `ZTDimension`/`ZTCriticality` as `Literal` types. JSON output uses `model_dump()`; the lens loads with `model_validate()`.

## Consequences

**Positive**

- One schema for in-memory state, JSON output and the on-disk lens.
- Invalid dimension values raise at construction.

**Negative**

- Validation happens after the LLM call, so bad batches are discarded rather than retried.

## Alternatives considered

- dataclasses / TypedDicts for the domain (TypedDict is used only for graph state).

## Evidence

- `src/oscal_zt/models.py`
- `src/oscal_zt/lens_store.py`
- `src/oscal_zt/cli.py` (`model_dump`)
- `pyproject.toml` (`pydantic>=2.0.0`)
