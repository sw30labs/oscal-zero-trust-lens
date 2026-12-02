# 0010. Persist the classification lens as local JSON under data/zt_lens (gitignored)

- **Status:** Accepted (retrospective, inferred 2026-12-02)
- **Repository:** sw30labs/oscal-zero-trust-lens @ `d4e311b`

## Context

LLM classification is the expensive step; its output can be reused across SSPs.

## Decision

`--save-lens` writes a `ZTLens` (catalog source, annotated controls, metadata incl. model and timestamps) to `data/zt_lens/zt-lens-800-53.json` via `lens_store.save_lens`. `data/zt_lens/*.json` is gitignored (only `.gitkeep` tracked). `load_lens` / `lens_exists` exist but nothing calls them yet.

## Consequences

**Positive**

- Groundwork for running many SSPs against one paid classification.
- Generated lenses do not end up in git.

**Negative**

- The pipeline never reads the lens back, so every run re-classifies (A-009).
- Uses `datetime.utcnow()`, deprecated since Python 3.12.

## Alternatives considered

- Committing a reference lens to the repo (not chosen; JSON is gitignored).

## Evidence

- `src/oscal_zt/lens_store.py`
- `src/oscal_zt/cli.py` (`--save-lens`)
- `.gitignore` (`data/zt_lens/*.json`, `!data/zt_lens/.gitkeep`)
- `src/oscal_zt/config.py` (`ZT_LENS_PATH`)
