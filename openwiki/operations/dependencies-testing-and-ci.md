---
type: operations
title: Dependencies, Testing and CI
description: CodeWiki's third-party dependencies, packaging, test suite layout and GitHub Actions CI jobs.
tags: [dependencies, pytest, ci, ruff, packaging]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-03T10:11:00.394Z
sources:
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-05ccef8d4cf1698187f20464
    resource: repo://pyproject.toml
generated: { by: "copilot", at: "2026-12-03T10:11:00.394Z" }
---

# Dependencies, Testing and CI

## Packaging and dependencies

`pyproject.toml` defines package `codewiki` v2.0.0 (Python 3.12) exposing the
`codewiki` console script. Main dependency groups:

- Parsing: tree-sitter with per-language grammars; networkx for graphs
  ([dependency analysis](../architecture/dependency-analysis.md)).
- LLM: pydantic-ai-slim, litellm, openai, anthropic, google-genai, and the
  git-sourced `coding-agent-wrapper` ([backends](../architecture/llm-backends-and-agents.md)).
- Diagrams: mermaid-py, mermaid-parser-py.
- CLI/config: click, rich, keyring, Jinja2, GitPython.
- Server/obs: `mcp>=1.30,<2`, starlette, uvicorn, logfire
  ([MCP](../integrations/mcp-server.md)).

## Tests

About 50 `tests/test_*.py` files: per-language analyzers, clustering, layout,
language, pricing, usage ledger, Mermaid, TechDocs, `doc_guard`, and the
[updater](../workflows/incremental-updates.md) (orchestrator, graph_diff,
graph_store, change_report, reference_index, tree_repair, write_guard), plus MCP
smoke tests. pytest's default `addopts` includes `--cov=codewiki`.

## CI (`.github/workflows/ci.yml`)

```mermaid
flowchart LR
  PR[push/PR] --> M[mermaid: Node 24 npm test in tests/mermaid]
  PR --> T[test: pytest on Python 3.12]
  PR --> L[lint: ruff check + format on changed files]
```

- `test` runs `pytest -p no:cacheprovider -o addopts="" tests/ -q` after
  installing `requirements.txt`.
- Ruff rules E4, E7, E9, F at line length 100.
