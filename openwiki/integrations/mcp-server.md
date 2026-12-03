---
type: integration
title: MCP Server
description: The CodeWiki MCP stdio server - fine-grained tools for IDE agents, legacy LLM-backed tools, sessions, workspace files and change detection.
tags: [mcp, ide, tools, sessions, stdio]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-03T10:11:00.394Z
sources:
  - id: openwiki-source-5da74a5911e13930b26a1909
    resource: repo://codewiki/mcp/server.py
  - id: openwiki-source-71d4fb8f76e6e0081fbbae45
    resource: repo://codewiki/mcp/session.py
  - id: openwiki-source-56bb19e3080dd79991b42de7
    resource: repo://codewiki/mcp/tools/doc_writer.py
generated: { by: "copilot", at: "2026-12-03T10:11:00.394Z" }
---

# MCP Server

Started with `codewiki mcp` (stdio transport, `mcp>=1.30,<2`). It lets an
external coding agent drive documentation using CodeWiki's analysis while the
agent itself does the writing, so no CodeWiki LLM key is needed for the
fine-grained tools. See [architecture overview](../architecture/overview.md).

```mermaid
sequenceDiagram
  participant A as IDE agent
  participant S as MCP server
  A->>S: analyze_repo
  S-->>A: summary + workspace file paths
  A->>S: get_processing_order / get_prompt
  A->>S: read_code_components
  A->>S: write_doc_file / edit_doc_file
  A->>S: save_module_tree
  A->>S: close_session
  S-->>A: metadata.json baseline written
```

## Tools

- Fine-grained: `analyze_repo`, `read_code_components`, `write_doc_file`,
  `edit_doc_file`, `save_module_tree`, `get_processing_order`, `get_prompt`,
  `close_session`.
- Legacy (need a configured LLM): `generate_docs`, `get_module_tree`.

## Behavior

- `analyze_repo` reuses the [dependency analysis](../architecture/dependency-analysis.md),
  is serialised by an asyncio lock and runs in `asyncio.to_thread`. Large results
  are written to workspace files (`workspace.py`) instead of being returned
  inline. Changes are detected via git or mtimes (`tools/analysis.py`).
- `doc_writer.py` checks every path is inside the docs directory and validates
  Mermaid before writing.
- `session.py` holds per-session state; `close_session` writes the
  `metadata.json` baseline from the analyzed commit only if docs were written,
  enabling later [incremental updates](../workflows/incremental-updates.md).
  Files are described in [data persistence](../architecture/data-persistence.md).
