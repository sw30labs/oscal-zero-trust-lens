# 0006. Read OSCAL JSON directly, with NIST oscal-content vendored as a pinned git submodule

- **Status:** Accepted (retrospective, inferred 2026-12-02)
- **Repository:** sw30labs/oscal-zero-trust-lens @ `d4e311b`

## Context

The tool needs the SP 800-53 Rev 5 catalog and a system SSP.

## Decision

`oscal_loader.py` parses OSCAL JSON with the standard library: catalogs are flattened from `groups[].controls[]` (family = group id), nested enhancements are recursed, and top-level controls are included; control text is title plus part and sub-part prose. The catalog comes from `usnistgov/oscal-content` as a git submodule at `data/oscal-content` (pinned to `bc8a528`); a hand-written `data/ssp/demo-ssp.json` (31 implemented requirements) is the default SSP.

## Consequences

**Positive**

- No OSCAL library dependency; the loader is small and readable.
- The submodule pin makes the catalog version explicit.

**Negative**

- Only JSON is supported (no XML/YAML OSCAL).
- Only OSCAL v1.x structure is assumed; params and prose inserts are not resolved.
- README Quickstart says `git submodule add …` although `.gitmodules` already exists; for a fresh clone `git submodule update --init` is the working step (A-007).

## Alternatives considered

- compliance-trestle or another OSCAL SDK (not used).
- Downloading the catalog at runtime (not chosen).

## Evidence

- `src/oscal_zt/oscal_loader.py`
- `.gitmodules`; `git ls-tree HEAD data/` (submodule commit bc8a528)
- `data/ssp/demo-ssp.json`
- `README.md` "Quickstart"
