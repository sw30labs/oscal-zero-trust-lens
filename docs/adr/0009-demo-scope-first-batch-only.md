# 0009. Classify only the first batch of 40 controls (demo scope)

- **Status:** Accepted (retrospective, inferred 2026-12-02)
- **Repository:** sw30labs/oscal-zero-trust-lens @ `d4e311b`

## Context

The 800-53 Rev 5 catalog has over a thousand controls and enhancements; classifying all of them costs many LLM calls.

## Decision

`BATCH_SIZE = 40`; `classifier_node` classifies `controls[:BATCH_SIZE]` in a single call, with the comment "For demo, just process first batch / In production, you'd loop through all batches". The CLI says "No missing core controls in analyzed subset!" when none are missing. The README roadmap lists "Classify the full 800-53 catalog" as open.

## Consequences

**Positive**

- One cheap LLM call per run; quick to demo.

**Negative**

- Reports reflect only the first 40 catalog entries in file order, not the whole catalog, while the README sample output shows several families (A-005).
- Coverage percentages read as system-wide but are subset-wide.

## Alternatives considered

- Loop over all batches (described in the comment, not implemented).
- Use the persisted lens to avoid re-classifying (see ADR 0010).

## Evidence

- `src/oscal_zt/agents/classifier.py` (`BATCH_SIZE`, `subset = controls[:BATCH_SIZE]`)
- `src/oscal_zt/cli.py` ("analyzed subset")
- `README.md` "Roadmap", "Sample Output"
