# 0004. Require strict JSON from the LLM, strip code fences, and validate against the vocabulary

- **Status:** Accepted (retrospective, inferred 2026-12-02)
- **Repository:** sw30labs/oscal-zero-trust-lens @ `d4e311b`

## Context

LLM output feeds typed models; malformed or off-vocabulary answers must not crash the run.

## Decision

Prompts demand "STRICT JSON only". Responses are unwrapped from ```json / ``` fences by string splitting, then `json.loads`. Classifier output is filtered: unknown dimensions are dropped, unknown criticality becomes `supporting`, unknown control ids are ignored. Gap items with an unknown dimension are skipped.

## Consequences

**Positive**

- Robust to the most common formatting drift without a structured-output API.
- Off-vocabulary values cannot reach the report.

**Negative**

- No use of provider structured output / function calling, so a malformed answer silently yields zero annotations for the batch.
- A control whose dimensions are all invalid is kept with an empty dimension list and then counts toward no dimension.
- The model's `missing_controls` per gap are not cross-checked against the computed missing-core list (A-010).

## Alternatives considered

- LangChain `with_structured_output` / OpenAI JSON mode (not used; reason not recorded).

## Evidence

- `src/oscal_zt/agents/classifier.py` (`_classify_batch`, `classifier_node` validation)
- `src/oscal_zt/agents/gap_analyzer.py` (fence stripping, `valid_dims`)
