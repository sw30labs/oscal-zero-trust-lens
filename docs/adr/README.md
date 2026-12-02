# Architecture Decision Records

Retrospective ADRs for `sw30labs/oscal-zero-trust-lens`, written 2026-12-02 from a full read of the default branch at `d4e311b` (every tracked source, config, test and doc file, plus the full git log). Each record is marked *retrospective*: it documents a decision the code already embodies. Where the *why* is not stated in the repo it is labelled as inferred and logged in [../assumptions.md](../assumptions.md).

Format: Title; Status; Context; Decision; Consequences (positive/negative); Alternatives considered; Evidence (file paths, commit SHAs).

| # | Decision | Status |
|---|----------|--------|
| [0001](0001-langgraph-sequential-three-agent-pipeline.md) | Orchestrate the analysis as a sequential three-node LangGraph pipeline | Accepted (retrospective) |
| [0002](0002-llm-zero-trust-taxonomy.md) | Use an LLM to classify controls into seven SP 800-207 dimensions and three criticality tiers | Accepted (retrospective) |
| [0003](0003-openai-via-langchain-env-config.md) | Call OpenAI through langchain-openai at temperature 0, configured by environment | Accepted (retrospective) |
| [0004](0004-strict-json-contract-with-validation.md) | Require strict JSON from the LLM, strip code fences, and validate against the vocabulary | Accepted (retrospective) |
| [0005](0005-pydantic-v2-domain-models.md) | Model the domain with Pydantic v2 and Literal vocabularies | Accepted (retrospective) |
| [0006](0006-oscal-json-inputs-nist-submodule.md) | Read OSCAL JSON directly, with NIST oscal-content vendored as a pinned git submodule | Accepted (retrospective) |
| [0007](0007-ssp-presence-means-implemented.md) | Treat any control listed in an SSP's implemented-requirements as implemented (v0) | Accepted (retrospective) |
| [0008](0008-deterministic-coverage-llm-narrative.md) | Compute coverage numbers in code; use the LLM only for the narrative | Accepted (retrospective) |
| [0009](0009-demo-scope-first-batch-only.md) | Classify only the first batch of 40 controls (demo scope) | Accepted (retrospective) |
| [0010](0010-persist-lens-json-gitignored.md) | Persist the classification lens as local JSON under data/zt_lens (gitignored) | Accepted (retrospective) |
| [0011](0011-fail-soft-nodes-hard-cli-exits.md) | Fail soft inside nodes, fail hard at the CLI boundary | Accepted (retrospective) |
| [0012](0012-cli-three-output-formats-src-layout.md) | Ship as a src-layout setuptools package with an `oscal-zt` CLI and three output formats | Accepted (retrospective) |
| [0013](0013-ci-offline-smoke-tests.md) | Gate pushes and PRs with offline CLI smoke tests on GitHub Actions | Accepted (retrospective) |

New decisions: copy the format, take the next number, and add a row here.
