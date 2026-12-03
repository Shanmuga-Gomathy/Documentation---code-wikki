---
type: integration
title: Output Formats and Mermaid Validation
description: How generated Markdown is published as a GitHub Pages viewer or a Backstage TechDocs (MkDocs) project, and how Mermaid diagrams are validated and repaired.
tags: [github-pages, techdocs, mkdocs, mermaid, output]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-03T10:11:00.394Z
sources:
  - id: openwiki-source-20a7fb824507e4a8c0d56f60
    resource: repo://codewiki/cli/html_generator.py
  - id: openwiki-source-ed3cd0ac0849d62c4b3e3450
    resource: repo://codewiki/cli/techdocs_generator.py
  - id: openwiki-source-7c8b729a0c3a869ed13d32ae
    resource: repo://codewiki/src/be/mermaid_support.py
generated: { by: "copilot", at: "2026-12-03T10:11:00.394Z" }
---

# Output Formats and Mermaid Validation

The canonical output is Markdown in the docs directory (see
[data persistence](../architecture/data-persistence.md)). Two optional
post-processing steps run at the end of the
[generation pipeline](../architecture/generation-pipeline.md).

## GitHub Pages (`--github-pages`)

`HTMLGenerator` renders a static viewer from Jinja2 templates in
`codewiki/templates/github_pages`, using `module_tree.json` for navigation.

## TechDocs (`--techdocs`, `--techdocs-dir`, `codewiki techdocs`)

`techdocs_generator.py` exports an MkDocs project: `mkdocs.yml`,
`docs/index.md` from the overview, front matter, a provenance banner and source
links per git host. A marker file `.codewiki-techdocs` guards the target dir so
only previously exported dirs are wiped. Internal files (`module_tree.json`,
`metadata.json`, `update_record.json`, `temp/`) are excluded.

## Mermaid validation

`mermaid_support.py` supplies `MERMAID_GUIDELINES` for prompts and conservative
automatic repairs. `validate_mermaid_content` calls mermaid-py (remote
mermaid.ink) and degrades to a warning if unavailable. Validation runs in
`str_replace_editor`, parent-doc generation and the
[MCP doc writer](mcp-server.md); see
[LLM backends](../architecture/llm-backends-and-agents.md).
