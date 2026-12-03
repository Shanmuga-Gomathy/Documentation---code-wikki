# Files

- [Data Persistence](data-persistence.md) - What CodeWiki writes to disk (docs folder, module_tree.json, metadata.json, dependency graphs, caches, update records), where user configuration and API keys live, and how in-memory MCP sessions relate to files.
- [Dependency Analysis](dependency-analysis.md) - How CodeWiki turns a repository into a graph of components using Tree-sitter analyzers, artifact nodes for build/CI/config files, call relationships, cycle handling and leaf-node selection.
- [Documentation Generation Pipeline](generation-pipeline.md) - End-to-end full generation flow in CodeWiki from CLI to dependency graph, clustering, leaf-first module agents, parent overviews, validation and resume behavior.
- [LLM Backends and Agents](llm-backends-and-agents.md) - The LLMBackend abstraction, its pydantic-ai and coding-agent-wrapper implementations, agent tools, doc guard, sub-module delegation, providers and usage tracking.
- [Module Clustering and Splitting](module-clustering.md) - How leaf components are grouped by an LLM into a hierarchical module tree, including token thresholds, batching, super-grouping, the artifact module and split rules.
- [System Architecture Overview](overview.md) - Layered architecture of CodeWiki - CLI, MCP server, backend pipeline, analyzers, LLM backends, updater and output generators - with component diagram and application flow.
