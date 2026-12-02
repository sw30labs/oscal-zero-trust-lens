# 0001. Orchestrate the analysis as a sequential three-node LangGraph pipeline

- **Status:** Accepted (retrospective, inferred 2026-12-02)
- **Repository:** sw30labs/oscal-zero-trust-lens @ `d4e311b`

## Context

The tool has three distinct steps: classify catalog controls into Zero Trust terms, find which controls an SSP implements, and compute coverage plus a gap narrative. The README pitches it as "orchestrated as a LangGraph pipeline with multiple agents".

## Decision

`graph.build_graph()` compiles a `StateGraph(ZTState)` with nodes `classifier → ssp_mapper → gap_analyzer` wired START→…→END with plain edges (no conditional routing, no loops). Shared state is the `ZTState` TypedDict (`controls`, `annotated_controls`, `implemented_controls`, `zt_report`, `ssp_path`). Each node is a plain function in `src/oscal_zt/agents/` returning a partial state update.

## Consequences

**Positive**

- Each step is isolated and testable; nodes can be swapped or extended without touching the others.
- Leaves room for the roadmap's integration with `oscal-agent-lab` / `oscal-digital-twin-playground`.

**Negative**

- For a strictly linear flow, LangGraph adds a dependency (and its version churn) that three function calls would not need.
- `ssp_mapper` is called an *agent* but has no LLM; only two of the three nodes use a model.

## Alternatives considered

- Plain sequential function calls (not chosen; no rationale recorded — see A-001).
- A conditional / looping graph (e.g. re-classify on parse failure) — not present.

## Evidence

- `src/oscal_zt/graph.py` (`build_graph`, `run_pipeline`, `ZTState`)
- `src/oscal_zt/agents/__init__.py`
- `README.md` "Pipeline Architecture"
- Commit e28f7e3 (Initial Commit)
