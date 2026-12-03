---
type: workflow
title: Incremental Updates
description: How `codewiki generate --update` refreshes docs by diffing dependency graphs, repairing the module tree, running per-leaf agents, and falling back to full regeneration when changes are large.
tags: [update, incremental, graph-diff, tree-repair, fallback]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-03T10:11:00.394Z
sources:
  - id: openwiki-source-0105e132c11423ca0e1f58b3
    resource: repo://codewiki/src/be/updater/options.py
  - id: openwiki-source-235f4a650131e3796bc08b0b
    resource: repo://codewiki/src/be/updater/orchestrator.py
generated: { by: "copilot", at: "2026-12-03T10:11:00.394Z" }
---

# Incremental Updates

`--update` (with `--compare-to <ref>` and `--update-rung 0|1|2|3|3b`) refreshes
existing docs instead of a [full generation](../architecture/generation-pipeline.md).
Implemented in `codewiki/src/be/updater/` (`IncrementalUpdater._run` in
`orchestrator.py`). Rung 0 is the legacy file-level invalidation.

```mermaid
flowchart TD
  S0[0 load old graph + tree] -->|detector failure| FB[full build]
  S0 --> S1[1 diff_graphs]
  S1 --> S2[2 repair_tree: rules + RoutingAgent]
  S2 --> S3[3a close_ownership / 3 build_reports]
  S3 --> S4{4 fallback ratios}
  S4 -->|exceeded| FB
  S4 --> S5[5 one leaf agent per active leaf, dependency order]
  S5 --> S6[6.1 missing pages, 6.2 StaleScanner, 6.3 organize_docs + reference index]
  S6 --> R[update_record.json]
```

## Mechanics

- **Baseline:** commit and language stored in `metadata.json`
  ([persistence](../architecture/data-persistence.md)); the language is reused.
- **Diff:** old vs new graph produce created/deleted/modified/renamed
  components; changed ones plus `k_hop` (default 1) neighbours become active.
- **Tree repair:** existing modules keep their pages; new components are routed
  to modules by rules or a `RoutingAgent`.
- **Write-set roles:** leaf, ancestor, dependent and referrer limit what each
  agent may edit.
- **Fallback:** `tau_full` 0.5 (active leaves / all leaves) and `tau_tree` 0.3
  (created+deleted+re-clustered / all leaves). Others: `tau_ren` 0.95,
  `tau_nb` 0.5, `tau_grow` 0.33, `max_diff_tokens` 8000.
- **Outcomes:** `no_change`, `incremental`, `full_fallback`, `detector_failure`.
- Whole-repo mode uses a virtual leaf and one overview page.
- The result is saved as `UpdateRecord` in `update_record.json`.

Flags are summarised in [CLI and configuration](../operations/cli-and-configuration.md);
agent mechanics in [LLM backends](../architecture/llm-backends-and-agents.md).
