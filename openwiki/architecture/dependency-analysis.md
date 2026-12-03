---
type: architecture
title: Dependency Analysis
description: How CodeWiki turns a repository into a graph of components using Tree-sitter analyzers, artifact nodes for build/CI/config files, call relationships, cycle handling and leaf-node selection.
tags: [tree-sitter, dependency-graph, analyzers, artifacts, leaf-nodes]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-03T10:11:00.394Z
sources:
  - id: openwiki-source-987089075ebaa1c31c3667ca
    resource: repo://codewiki/src/be/dependency_analyzer/dependency_graphs_builder.py
  - id: openwiki-source-501e7a2ce92ab3e1d12fd525
    resource: repo://codewiki/src/be/dependency_analyzer/leaf_selection.py
  - id: openwiki-source-2ee4e8345f1a4b5c4166ef21
    resource: repo://codewiki/src/be/dependency_analyzer/topo_sort.py
  - id: openwiki-source-755937d81aa070358d681e16
    resource: repo://codewiki/src/be/dependency_analyzer/utils/security.py
generated: { by: "copilot", at: "2026-12-03T10:11:00.394Z" }
---

# Dependency Analysis

Stage 1 of [generation](generation-pipeline.md) needs no LLM. It parses the repo
into a dictionary of `Node` components keyed by component id plus a list of
**leaf nodes** that feed [module clustering](module-clustering.md).

## Entry point and layers

`DependencyGraphBuilder.build_dependency_graph()` is the facade
(`codewiki/src/be/dependency_analyzer/dependency_graphs_builder.py`):

1. creates a `DependencyParser` with include/exclude patterns (from agent
   instructions), the `use_gitignore` flag and `ArtifactOptions`;
2. `parse_repository()` -> `AnalysisService._analyze_structure` (file tree,
   filtering) then `_analyze_call_graph` (AST parsing);
3. saves `<repo>_dependency_graph.json` and, when artifacts are enabled,
   `artifact_index.json`;
4. builds an adjacency graph, finds leaf nodes and filters them by type.

<!-- openwiki: mermaid parse failed and this diagram was converted to a text fence so it does not break rendering. Fix the diagram source and restore the mermaid fence. Parser error: Heuristic: an unescaped angle bracket inside a label breaks rendering; rephrase the label. -->
```text
flowchart LR
  R[Repository files] --> S[_analyze_structure<br/>filter + file tree]
  S --> C[CallGraphAnalyzer<br/>per-language analyzers]
  C --> A[Artifact analyzer]
  A --> P[DependencyParser<br/>Node dict + depends_on]
  P --> G[graph JSON saved]
  P --> L[get_leaf_nodes + leaf_selection]
  L --> CL[Module clustering]
```

## Node model

`Node` (pydantic, `models/core.py`) holds id (`<relative_path>::<name>`),
`component_type` (class, function, method, interface, struct, artifact, file…),
paths, `source_code`, line range, docstring, parameters, base classes, language
and `depends_on: set[str]`. Artifact nodes also carry `artifact_class`.

## Language analyzers

`analyzers/` has one module per language: Python, Java, JavaScript, TypeScript,
C, C++, C#, Kotlin, PHP, Ruby, Scala, Rust, Dart (+Flutter), Go, Zig, Vue and
Lean. `CallGraphAnalyzer` (`analysis/call_graph_analyzer.py`) routes each file
by language, keeps cross-file state (Python project modules, Dart libraries, Go
package visibility, Lean scopes), and downloads pack grammars up front via
`ensure_pack_grammars` so a missing grammar fails once with a clear message.
Per-file parsing uses a SIGALRM timeout where available (main thread on Unix);
it is skipped on Windows and worker threads. The timeout is a `BaseException`
so language analyzers' broad `except Exception` blocks cannot swallow it.

`DependencyParser._build_components_from_analysis` converts function dicts to
`Node`s and relationships to `depends_on` edges; unresolved callees fall back to
matching by name. Source files with no extracted symbols are kept as a
`<path>::__file__` node so coverage stays complete.

## Artifact nodes

When enabled (default; `--no-artifacts` disables), `analyzers/artifact.py` adds
nodes for Dockerfiles, CI workflows, Makefiles, manifests (`pyproject.toml`,
`package.json`), schemas, config and scripts, with child unit nodes (CI jobs,
Docker stages, Make targets) and edges to code they reference. A total token
budget (default 200,000) is filled in `CLASS_PRIORITY` order, with per-file head
caps. `--with-prose` additionally reads README/docs.

## Cycles, ordering and leaves

`topo_sort.py` detects cycles with Tarjan's SCC, breaks them by dropping one edge
per cycle, and provides topological/dependency-first orderings and
`get_leaf_nodes`. `leaf_selection.py` decides which types may be leaves: classes,
interfaces, structs and artifacts always; free functions too when the repo is
function-centric (no OOP components, fewer than 20 OOP components with more
functions, or OOP under 20% of OOP+function). Above 400 candidates the set is
pruned to true graph leaves. Non-component ids are dropped by membership alone.

## Safety

File reads use `safe_open_text`/`safe_read_head`: symlinks are blocked, paths
escaping the repo raise `PermissionError`, `O_NOFOLLOW` is used where present
(`utils/security.py`). Binary artifacts (NUL in head) are dropped.

## Consumers

The `components`/`leaf_nodes` pair is consumed by clustering, the module agents
(`read_code_components`), the [incremental updater](../workflows/incremental-updates.md)
(old vs new graph diff) and the [MCP server](../integrations/mcp-server.md).
