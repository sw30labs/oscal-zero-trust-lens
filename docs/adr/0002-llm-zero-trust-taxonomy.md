# 0002. Use an LLM to classify controls into seven SP 800-207 dimensions and three criticality tiers

- **Status:** Accepted (retrospective, inferred 2026-12-02)
- **Repository:** sw30labs/oscal-zero-trust-lens @ `d4e311b`

## Context

NIST SP 800-53 controls carry no Zero Trust labels. The tool needs a per-control mapping to ZT concerns to compute ZT coverage.

## Decision

A fixed vocabulary is defined as `Literal` types: dimensions `identity, device, network, application, data, visibility_analytics, automation_orchestration` and criticality `core | supporting | optional`. The classifier node sends control id, title, family and text (truncated to 2,000 chars) to the LLM with a system prompt that defines each dimension and tier, and asks for a rationale per control. A control may map to several dimensions.

## Consequences

**Positive**

- No hand-curated mapping table to maintain; works on any OSCAL catalog in the same shape.
- Each annotation carries a rationale, so the mapping is reviewable.

**Negative**

- Classification is model-dependent and not reproducible across model versions even at temperature 0.
- The seven-dimension list is the author's reading of SP 800-207 (the README cites 800-207 as inspiration); it is not a NIST-published enumeration — see A-002.

## Alternatives considered

- A static, hand-maintained 800-53→ZT mapping (not chosen; reason not recorded).
- Embedding/keyword similarity — not present.

## Evidence

- `src/oscal_zt/models.py` (`ZTDimension`, `ZTCriticality`, `ZTAnnotation`)
- `src/oscal_zt/agents/classifier.py` (`_PROMPT`, `_classify_batch`)
- `README.md` "Zero Trust Dimensions (NIST SP 800-207)"
