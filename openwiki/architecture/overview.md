---
type: architecture
title: System Architecture Overview
description: Layered architecture of CodeWiki - CLI, MCP server, backend pipeline, analyzers, LLM backends, updater and output generators - with component diagram and application flow.
tags: [architecture, overview, layers, components]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-03T10:11:00.394Z
sources:
  - id: openwiki-source-7d15b829a1c56013c7b833e4
    resource: repo://codewiki/cli/main.py
  - id: openwiki-source-5da74a5911e13930b26a1909
    resource: repo://codewiki/mcp/server.py
  - id: openwiki-source-f73da2f0ea5854cdf9c2de1f
    resource: repo://codewiki/src/be/documentation_generator.py
generated: { by: "copilot", at: "2026-12-03T10:11:00.394Z" }
---

# System Architecture Overview

CodeWiki (Python package `codewiki`, entry point `codewiki.cli.main:cli`) generates
repository documentation from code structure plus LLM agents.

```mermaid
flowchart TB
  subgraph Frontends
    CLI[CLI: generate / config / techdocs / mcp]
    MCP[MCP stdio server]
  end
  subgraph Backend[codewiki/src/be]
    DG[DocumentationGenerator]
    DA[dependency_analyzer]
    CM[cluster_modules]
    LB[LLMBackend: pydantic-ai / caw]
    UP[updater]
  end
  subgraph Out[Outputs]
    MD[Markdown docs + module_tree.json + metadata.json]
    HTML[GitHub Pages HTML]
    TD[TechDocs / MkDocs]
  end
  CLI --> DG
  CLI --> UP
  MCP --> DA
  DG --> DA --> CM --> LB
  UP --> LB
  LB --> MD --> HTML
  MD --> TD
```

## Layers

| Layer | Location | Page |
|---|---|---|
| CLI & config | `codewiki/cli` | [CLI and configuration](../operations/cli-and-configuration.md) |
| Analysis | `src/be/dependency_analyzer` | [Dependency analysis](dependency-analysis.md) |
| Clustering | `src/be/cluster_modules.py` | [Module clustering](module-clustering.md) |
| Orchestration | `src/be/documentation_generator.py` | [Generation pipeline](generation-pipeline.md) |
| LLM | `src/be/backend.py` etc. | [Backends and agents](llm-backends-and-agents.md) |
| Updater | `src/be/updater` | [Incremental updates](../workflows/incremental-updates.md) |
| MCP | `codewiki/mcp` | [MCP server](../integrations/mcp-server.md) |
| Rendering | `html_generator.py`, `techdocs_generator.py` | [Output formats](../integrations/output-formats.md) |
| State | docs dir files | [Data persistence](data-persistence.md) |

## Application flow

`generate` loads config, validates paths, optionally routes to `--update`, then
runs analysis -> clustering -> leaf-first agents -> parent/overview docs ->
validation -> metadata and optional HTML/TechDocs. The MCP server exposes the
non-LLM parts (analysis, reading components, writing docs) so an external agent
can do the writing. There is no database; all state is files. See
[dependencies and CI](../operations/dependencies-testing-and-ci.md) and the
[quickstart](../quickstart.md).
