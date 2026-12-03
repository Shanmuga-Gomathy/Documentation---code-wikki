---
type: operations
title: CLI and Configuration
description: CodeWiki CLI commands and generate flags, the persistent configuration file, credential storage, providers, pricing overrides and Docker usage.
tags: [cli, configuration, credentials, docker, flags]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-03T10:11:00.394Z
sources:
  - id: openwiki-source-45c880f61a2f07c042e42f58
    resource: repo://codewiki/cli/commands/generate.py
  - id: openwiki-source-1df0c2ac019cac8f93736056
    resource: repo://codewiki/cli/config_manager.py
  - id: openwiki-source-5be27729131e30130689f927
    resource: repo://docker/docker-compose.yml
generated: { by: "copilot", at: "2026-12-03T10:11:00.394Z" }
---

# CLI and Configuration

Entry point: `codewiki = codewiki.cli.main:cli` (click + rich).

## Commands

- `generate` – run the [pipeline](../architecture/generation-pipeline.md).
- `config set|show|validate|agent` and `config pricing set|show|remove`.
- `techdocs` – export ([output formats](../integrations/output-formats.md)).
- `mcp` – start the [MCP server](../integrations/mcp-server.md).
- `version`.

## Key `generate` flags

`--output`, `--create-branch`, `--github-pages`, `--techdocs`, `--no-cache`,
`--include`, `--exclude`, `--focus`, `--doc-type`, `--instructions`,
`--language`, `--max-tokens` / `--max-token-per-module` / `--max-token-per-leaf-module`,
`--max-depth`, `--main-model`, `--cluster-model`, `--flat`, `--artifact-*`
(token budget, exclude), `--with-prose`, and update options `--update`,
`--compare-to`, `--update-rung`, `--tau-*`, `--k-hop`, `--max-diff-tokens`,
`--no-ownership-closure` (see [incremental updates](../workflows/incremental-updates.md)).

## Configuration

`ConfigManager` stores settings in `~/.codewiki/config.json` (pydantic
`Configuration`: base_url, main/cluster/fallback models, provider, cloud
settings, token limits, max_depth, request_limit, agent_retries, use_gitignore,
prompt_caching, pricing, agent_instructions). Per-run CLI flags override stored
values, and `agent_instructions` set via `config agent` act as defaults. The API
key is kept in the OS keyring, or in `credentials.json` when the keyring is
unavailable or `CODEWIKI_NO_KEYRING=1`. Providers: see
[LLM backends](../architecture/llm-backends-and-agents.md); `claude-code`/`codex`
need no key.

## Docker

`docker/docker-compose.yml` sets `CODEWIKI_NO_KEYRING=1`, mounts the target repo
at `/workspace` and a `codewiki-config` volume at `/root/.codewiki`.
