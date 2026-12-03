---
type: architecture
title: Module Clustering and Splitting
description: How leaf components are grouped by an LLM into a hierarchical module tree, including token thresholds, batching, super-grouping, the artifact module and split rules.
tags: [clustering, module-tree, tokens, batching]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-03T10:11:00.394Z
sources:
  - id: openwiki-source-842312b2a5a0660f6d0201ba
    resource: repo://codewiki/src/be/cluster_modules.py
  - id: openwiki-source-0565e0d949e788e9509ddf62
    resource: repo://codewiki/src/be/module_scope.py
  - id: openwiki-source-b0826344db4916dbba9a352d
    resource: repo://codewiki/src/config.py
generated: { by: "copilot", at: "2026-12-03T10:11:00.394Z" }
---

# Module Clustering and Splitting

Input: components and leaf nodes from [dependency analysis](dependency-analysis.md).
Output: `first_module_tree.json` and `module_tree.json` (see
[data persistence](data-persistence.md)) consumed by the
[generation pipeline](generation-pipeline.md).

<!-- openwiki: mermaid parse failed and this diagram was converted to a text fence so it does not break rendering. Fix the diagram source and restore the mermaid fence. Parser error: Heuristic: an unescaped angle bracket inside a label breaks rendering; rephrase the label. -->
```text
flowchart TD
  L[Leaf nodes] --> T{tokens <= max_token_per_module?}
  T -->|yes| W[Empty tree: whole-repo mode]
  T -->|no| B[Partition by directory into batches]
  B --> C[cluster_modules via LLM per batch]
  C --> S{top level > 3 modules?}
  S -->|yes| G[super_group_modules]
  S -->|no| A
  G --> A[ensure_artifact_module]
  A --> D[dedupe_module_tree_names]
  D --> V[validate_module_file_coverage]
```

## Rules

- **Skip threshold:** `max_token_per_module` (default 36369) – small repos are
  documented as one unit.
- **Batching:** large leaf sets are partitioned by directory structure;
  `_cluster_batch_fits` limits a batch to `max_leaf_nodes_per_cluster` (600) and
  to an output budget of about `max_tokens // 2`. Batch results can be cached
  (`cluster_batch_cache.py`).
- **Super-grouping:** only when the top level has more than 3 modules.
- **Artifact module:** `ensure_artifact_module` gathers build/CI/config nodes into
  their own module.
- **Integrity:** names are de-duplicated and every file must be covered
  (`validate_module_file_coverage`).
- **Model:** `cluster_model` (falls back to the main model).

## Splitting during generation

`can_split_module` (`module_scope.py`) allows an agent to delegate sub-modules
when the module has more than one file, `depth < max_depth` (2) and tokens are at
least `max(2*min_token, max_token_per_leaf*depth)` (leaf 8000, min 1000). See
[LLM backends and agents](llm-backends-and-agents.md).
