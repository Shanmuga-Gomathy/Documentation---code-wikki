---
type: architecture
title: LLM Backends and Agents
description: The LLMBackend abstraction, its pydantic-ai and coding-agent-wrapper implementations, agent tools, doc guard, sub-module delegation, providers and usage tracking.
tags: [llm, backend, agents, pydantic-ai, caw, providers]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-03T10:11:00.394Z
sources:
  - id: openwiki-source-234d87e25c571aa93fb578e4
    resource: repo://codewiki/src/be/agent_tools/doc_guard.py
  - id: openwiki-source-8ce78701aa99fa03b5c53d43
    resource: repo://codewiki/src/be/backend.py
  - id: openwiki-source-cf0c0a602677cd5da2b98053
    resource: repo://codewiki/src/be/caw_backend.py
  - id: openwiki-source-0565e0d949e788e9509ddf62
    resource: repo://codewiki/src/be/module_scope.py
generated: { by: "copilot", at: "2026-12-03T10:11:00.394Z" }
---

# LLM Backends and Agents

`LLMBackend` (`codewiki/src/be/backend.py`) is abstract with three operations:
`complete()` (single prompt), `run_module_agent()` (write docs for a module) and
`run_update_agent()` (used by the [incremental updater](../workflows/incremental-updates.md)).
`get_backend()` returns `CawBackend` for providers `claude-code` and `codex`,
otherwise `PydanticAIBackend`.

<!-- openwiki: mermaid parse failed and this diagram was converted to a text fence so it does not break rendering. Fix the diagram source and restore the mermaid fence. Parser error: Heuristic: an unescaped angle bracket inside a label breaks rendering; rephrase the label. -->
```text
flowchart LR
  P[DocumentationGenerator] --> B{get_backend}
  B -->|claude-code / codex| C[CawBackend]
  B -->|other providers| D[PydanticAIBackend]
  D --> F[FallbackModel main -> fallback]
  D --> T[Agent tools]
  C --> T
```

## Providers

openai-compatible, atlas-cloud, anthropic, bedrock, azure-openai, google,
google-vertex (ADC), claude-code and codex (no API key; they use the local CLI
agent). Models are built in `llm_services.py`; `main_model`, `cluster_model` and
`fallback_model` come from [configuration](../operations/cli-and-configuration.md).

## PydanticAIBackend

Builds pydantic-ai agents with a `FallbackModel`, `request_limit` (default 100)
and `agent_retries` (3). Prompt caching adds `cache_control` and is auto-disabled
for models that reject it. Token usage and cost are recorded per phase
(clustering, modules, overview…) in a `UsageLedger`, with optional user
pricing overrides.

## CawBackend

Wraps the `coding-agent-wrapper` library. It disables the native writer tool
group so agents must use the repo's `str_replace_editor`, which runs Mermaid
validation; Codex uses an EXEC workaround.

## Agent tools

- `read_code_components` – fetch source of component ids.
- `str_replace_editor` – create/view/replace doc files under the docs dir with
  path-safety and Mermaid validation.
- `generate_sub_module_documentation_tool` – delegates sub-modules to child
  agents; only given when `can_split_module` (more than one file, depth below
  `max_depth` (default 2), and enough tokens). Otherwise a leaf agent gets only
  the first two tools.
- `doc_guard.run_until_doc_written` – re-prompts up to twice if the page was not
  written, then raises `DocumentationWriteError`.

Prompts combine the base template with language, doc type, focus modules and
custom instructions. See [generation pipeline](generation-pipeline.md).
