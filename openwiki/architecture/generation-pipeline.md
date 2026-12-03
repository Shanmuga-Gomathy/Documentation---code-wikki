---
type: architecture
title: Documentation Generation Pipeline
description: End-to-end full generation flow in CodeWiki from CLI to dependency graph, clustering, leaf-first module agents, parent overviews, validation and resume behavior.
tags: [pipeline, generation, agents, validation, resume]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-03T10:11:00.394Z
sources:
  - id: openwiki-source-69ce2dfce9b3a06650d24a88
    resource: repo://codewiki/cli/adapters/doc_generator.py
  - id: openwiki-source-f73da2f0ea5854cdf9c2de1f
    resource: repo://codewiki/src/be/documentation_generator.py
generated: { by: "copilot", at: "2026-12-03T10:11:00.394Z" }
---

# Documentation Generation Pipeline

`codewiki generate` (see [CLI and configuration](../operations/cli-and-configuration.md))
builds a backend `Config` (`Config.from_cli`) and `CLIDocumentationGenerator.generate()`
runs `asyncio.run(_run_backend_generation)`, which drives `DocumentationGenerator`
(`codewiki/src/be/documentation_generator.py`).

<!-- openwiki: mermaid parse failed and this diagram was converted to a text fence so it does not break rendering. Fix the diagram source and restore the mermaid fence. Parser error: Heuristic: an unescaped angle bracket inside a label breaks rendering; rephrase the label. -->
```text
flowchart TD
  A[CLI generate] --> B[1. Dependency analysis]
  B --> C[2. Cluster modules -> module_tree.json]
  C --> D[3. Leaf-first module docs]
  D --> E[Parent module docs]
  E --> F[Repo overview.md]
  F --> G[organize_docs + validate]
  G --> H[metadata.json + optional HTML/TechDocs]
```

## Stages

1. **Analysis** – see [dependency analysis](dependency-analysis.md).
2. **Clustering** – see [module clustering](module-clustering.md). If total code
   tokens are at or below `max_token_per_module` (36369) no tree is made and the
   run uses whole-repo mode with a single overview.
3. **Module docs** – `generate_module_documentation` walks `module_tree.json`
   leaf-first. Leaf modules go to `backend.run_module_agent`; parents go to
   `generate_parent_module_docs`, a single `complete()` call fed the children's
   docs; Mermaid is validated (with repair) and the call retried once.
   Agents are described in [LLM backends and agents](llm-backends-and-agents.md).
4. **Overview and organisation** – repo overview is generated, then
   `organize_docs` arranges files per `doc_layout` (flat or nested).
5. **Validation** – `validate_generated_docs` raises
   `IncompleteDocumentationError` when expected pages are missing.
6. **Metadata/output** – `metadata.json` records commit, model, language and
   usage; optional [GitHub Pages / TechDocs](../integrations/output-formats.md).

## Failure and resume semantics

- Existing non-empty pages short-circuit regeneration, so re-running resumes an
  interrupted run (`--no-cache` forces rebuild).
- Failures per module are collected; the run continues and raises a single
  `RuntimeError` listing failed modules at the end.
- `doc_guard.run_until_doc_written` reminds an agent up to twice if it did not
  write its page, then raises `DocumentationWriteError`.
- For later changes use the [incremental updater](../workflows/incremental-updates.md).

Artifacts written during a run are listed in [data persistence](data-persistence.md).
