---
type: quickstart
title: CodeWiki Quickstart
description: One-screen orientation to CodeWiki, the repository documentation generator, and a task-routing map to the rest of this wiki.
tags: [quickstart, orientation, navigation]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-03T10:11:00.394Z
sources:
  - id: openwiki-source-7d15b829a1c56013c7b833e4
    resource: repo://codewiki/cli/main.py
  - id: openwiki-source-05ccef8d4cf1698187f20464
    resource: repo://pyproject.toml
generated: { by: "copilot", at: "2026-12-03T10:11:00.394Z" }
---

# CodeWiki Quickstart

CodeWiki analyses a repository with Tree-sitter, groups components into modules,
and uses LLM agents to write linked Markdown docs with Mermaid diagrams. Install
the `codewiki` package (Python 3.12), then run `codewiki config set ...` and
`codewiki generate`.

## Where to go

| I want to... | Read |
|---|---|
| Understand the big picture | [Architecture overview](architecture/overview.md) |
| Follow a full run | [Generation pipeline](architecture/generation-pipeline.md) |
| Change language parsing / leaf selection | [Dependency analysis](architecture/dependency-analysis.md) |
| Tune module grouping | [Module clustering](architecture/module-clustering.md) |
| Add a provider or agent tool | [LLM backends and agents](architecture/llm-backends-and-agents.md) |
| Know what files are written | [Data persistence](architecture/data-persistence.md) |
| Refresh docs after commits | [Incremental updates](workflows/incremental-updates.md) |
| Drive it from an IDE agent | [MCP server](integrations/mcp-server.md) |
| Publish docs | [Output formats](integrations/output-formats.md) |
| Flags, config, Docker | [CLI and configuration](operations/cli-and-configuration.md) |
| Deps, tests, CI | [Dependencies, testing and CI](operations/dependencies-testing-and-ci.md) |
