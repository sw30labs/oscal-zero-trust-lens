# 0003. Call OpenAI through langchain-openai at temperature 0, configured by environment

- **Status:** Accepted (retrospective, inferred 2026-12-02)
- **Repository:** sw30labs/oscal-zero-trust-lens @ `d4e311b`

## Context

Two nodes need a chat model.

## Decision

Both LLM nodes build a module-level `ChatOpenAI(model=OPENAI_MODEL, temperature=0)`. `config.py` loads a repo-root `.env` with `python-dotenv` and reads `OPENAI_MODEL` (default `gpt-4o-mini`); `OPENAI_API_KEY` is read by the OpenAI client. Paths (catalog, demo SSP, lens store) are fixed relative to the repo root (`BASE_DIR = parents[2]`).

## Consequences

**Positive**

- Temperature 0 aims at stable classifications between runs.
- `.env.example` documents the two settings; `.env` is gitignored.

**Negative**

- Clients are created at import time, so importing `oscal_zt` needs an API key in the environment (the tests set a dummy one).
- README's configuration table says the default model is `gpt-5`; code and `.env.example` say `gpt-4o-mini` — see A-003.
- `python-dotenv` is imported but not declared in `pyproject.toml` or `requirements.txt` — see A-004.
- Paths resolve from the source tree, so a non-editable install would look for `data/` inside site-packages.

## Alternatives considered

- Provider-agnostic model selection (not present; OpenAI only).
- Lazy client construction inside the node (not chosen).

## Evidence

- `src/oscal_zt/config.py`
- `src/oscal_zt/agents/classifier.py`, `src/oscal_zt/agents/gap_analyzer.py` (`_llm`)
- `.env.example`, `.gitignore` (`.env`)
- `README.md` "Configuration"
- `tests/test_cli_smoke.py` (`os.environ.setdefault("OPENAI_API_KEY", "test-key")`)
