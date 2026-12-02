# 0007. Treat any control listed in an SSP's implemented-requirements as implemented (v0)

- **Status:** Accepted (retrospective, inferred 2026-12-02)
- **Repository:** sw30labs/oscal-zero-trust-lens @ `d4e311b`

## Context

Coverage needs a set of implemented controls per system.

## Decision

`extract_implemented_controls_from_ssp` returns every `control-id` under `control-implementation.implemented-requirements`, ignoring statements, by-components and implementation status. The docstring says: "For v0, treat any control-id present … as 'implemented'. You can refine to look at implementation status later."

## Consequences

**Positive**

- Simple and works with minimal SSPs.

**Negative**

- Planned / partial / alternative implementations count as fully implemented, inflating coverage.
- Matching is exact string equality on ids; mixed case (e.g. `AC-2` vs `ac-2`) would not match (A-008).

## Alternatives considered

- Reading `implementation-status` props or by-component status (deferred per docstring).

## Evidence

- `src/oscal_zt/oscal_loader.py` (`extract_implemented_controls_from_ssp` docstring)
- `src/oscal_zt/agents/ssp_mapper.py`
