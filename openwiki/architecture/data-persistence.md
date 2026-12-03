---
type: architecture
title: Data Persistence
description: What CodeWiki writes to disk (docs folder, module_tree.json, metadata.json, dependency graphs, caches, update records), where user configuration and API keys live, and how in-memory MCP sessions relate to files.
tags: [persistence, filesystem, metadata, configuration, keyring]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-03T10:11:00.394Z
sources:
  - id: openwiki-source-1df0c2ac019cac8f93736056
    resource: repo://codewiki/cli/config_manager.py
  - id: openwiki-source-71d4fb8f76e6e0081fbbae45
    resource: repo://codewiki/mcp/session.py
  - id: openwiki-source-f73da2f0ea5854cdf9c2de1f
    resource: repo://codewiki/src/be/documentation_generator.py
  - id: openwiki-source-58dc67ce4bfda067908f3654
    resource: repo://codewiki/src/be/generation_metadata.py
  - id: openwiki-source-b0826344db4916dbba9a352d
    resource: repo://codewiki/src/config.py
generated: { by: "copilot", at: "2026-12-03T10:11:00.394Z" }
---

# Data Persistence

CodeWiki has **no database**. All state is JSON/Markdown files in the output
("docs") directory, plus a small per-user config under `~/.codewiki`. Runs are
resumable because every stage checks for files already on disk.

See also: [Generation pipeline](generation-pipeline.md),
[Incremental updates](../workflows/incremental-updates.md),
[CLI and configuration](../operations/cli-and-configuration.md).

## Docs directory layout

`Config.from_cli` sets `docs_dir` to the output directory and puts working files in
`<output>/temp` (`dependency_graph_dir = <output>/temp/dependency_graphs`)
(`codewiki/src/config.py`). A typical result:

```text
docs/
  overview.md                  # repository root page
  <module>.md  <module>/...    # one page per module (hierarchical layout)
  module_tree.json             # live module hierarchy (agents add children)
  first_module_tree.json       # initial clustering result (cache)
  metadata.json                # generation_info, statistics, usage
  update_record.json           # last incremental update decisions
  reference_index.json         # page -> referenced components (updater)
  temp/
    dependency_graphs/<repo>_dependency_graph.json   (+ .prev.json snapshot)
    artifact_index.json
    clustering_batch_cache.json
```

Constant names live in `codewiki/src/config.py` (`MODULE_TREE_FILENAME`,
`FIRST_MODULE_TREE_FILENAME`, `OVERVIEW_FILENAME`, `CLUSTERING_BATCH_CACHE_FILENAME`).

### Layouts

`hierarchical` (default) mirrors the module tree in folders (`auth.md`,
`auth/login.md`); `flat` puts every page in the root (`--flat`). Module names
are unique across the tree so the tree key is always the page's filename stem.
Lookups (`find_doc`, `list_doc_files`) are layout-agnostic, and
`organize_docs` relocates misplaced pages and rewrites relative links
(`codewiki/src/be/doc_layout.py`). The layout used is recorded in
`metadata.json` and reused by `--update`.

## module_tree.json vs first_module_tree.json

`first_module_tree.json` is the cached clustering output; `module_tree.json`
starts as a copy and then also carries sub-modules inserted by module agents.
A resumed run never overwrites an existing `module_tree.json` with the first
tree, because that would drop agent-inserted children whose pages already exist
(`codewiki/src/be/documentation_generator.py`, `run`). Processing order is
derived from `module_tree.json`. An empty tree means *whole-repository mode*
(one page documents everything).

## metadata.json

Written by `create_documentation_metadata` after generation: timestamp,
provider, main model, generator version, repo path, **commit id**, output
**language**, **layout**, statistics, generated file list and the usage
ledger summary. `--update` reads the commit id, language and layout back.
On failure the run still persists usage with `incomplete` set, and
`GenerationArtifacts` only stamps language/layout when the run really produced
or changed pages, so a failed attempt cannot relabel untouched docs.
`save_metadata` writes atomically (temp file + `os.replace`)
(`codewiki/src/be/generation_metadata.py`).

## Working caches

- **Dependency graph**: `<repo>_dependency_graph.json`; before a rebuild the
  updater snapshots the previous graph (`.prev.json`) so old and new can be
  diffed (`codewiki/src/be/updater/graph_store.py`).
- **Clustering batch cache**: each successful LLM clustering batch is
  persisted (versioned, keyed by scope, node-id digest and request fingerprint,
  atomic writes) so a failed clustering run resumes, then deleted after a
  successful tree save (`codewiki/src/be/cluster_batch_cache.py`).
- **Update artifacts**: `update_record.json` (`RECORD_FILENAME`) and
  `reference_index.json`.

## User configuration and credentials

`ConfigManager` stores non-secret settings in `~/.codewiki/config.json` and the
API key in the OS keyring (service `codewiki`). If the keyring is unavailable or
`CODEWIKI_NO_KEYRING=1|true|yes`, the key goes to
`~/.codewiki/credentials.json` in plaintext with `0600` permissions
(`codewiki/cli/config_manager.py`). The standalone backend entry point instead
reads environment variables (`MAIN_MODEL`, `LLM_BASE_URL`, `LLM_API_KEY`...).

## MCP session state

MCP `analyze_repo` creates an **in-memory** `SessionState` (components, leaf
nodes, module tree, baseline commit, docs-written counter). Sessions expire
after 2 hours idle and at most 10 are kept; the oldest is evicted with its
workspace files (`codewiki/mcp/session.py`). Only `close_session` persists
(`metadata.json` baseline). See [MCP server](../integrations/mcp-server.md).
