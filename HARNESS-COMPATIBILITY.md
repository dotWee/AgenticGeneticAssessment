# Multi-Harness Compatibility Guide

This repository can be run with GitHub Copilot, OpenAI Codex, Anthropic Claude Code, or OpenCode.

## What Was Added

- Shared instructions: [AGENTS.md](AGENTS.md)
- Claude compatibility: [CLAUDE.md](CLAUDE.md), [.mcp.json](.mcp.json), [.claude/agents/](.claude/agents/)
- Codex compatibility: [.codex/config.toml](.codex/config.toml), [.codex/agents/](.codex/agents/)
- OpenCode compatibility: [opencode.json](opencode.json), [.opencode/agents/](.opencode/agents/)
- Existing Copilot compatibility remains: [.github/copilot-instructions.md](.github/copilot-instructions.md), [.vscode/mcp.json](.vscode/mcp.json)

## MCP Configuration Mapping

- Copilot (VS Code): [.vscode/mcp.json](.vscode/mcp.json)
- Claude Code (project scope): [.mcp.json](.mcp.json)
- Codex: [.codex/config.toml](.codex/config.toml) under [mcp_servers.*]
- OpenCode: [opencode.json](opencode.json) under mcp

All four are configured with the same servers:

- context7: [https://mcp.context7.com/mcp](https://mcp.context7.com/mcp)
- pubmed: [https://pubmed.caseyjhand.com/mcp](https://pubmed.caseyjhand.com/mcp)

## Subagent Configuration Mapping

- Copilot: specialist prompts in [specialists/](specialists/) and snippets in [specialists.code-snippets.json](specialists.code-snippets.json)
- Claude Code: markdown subagents in [.claude/agents/](.claude/agents/)
- Codex: TOML custom agents in [.codex/agents/](.codex/agents/)
- OpenCode: markdown agents in [.opencode/agents/](.opencode/agents/)

## Source References Used

OpenAI Codex docs:

- MCP: [https://developers.openai.com/codex/mcp](https://developers.openai.com/codex/mcp)
- Subagents: [https://developers.openai.com/codex/subagents](https://developers.openai.com/codex/subagents)
- AGENTS discovery: [https://developers.openai.com/codex/guides/agents-md](https://developers.openai.com/codex/guides/agents-md)

Anthropic Claude Code docs:

- MCP: [https://code.claude.com/docs/en/mcp](https://code.claude.com/docs/en/mcp)
- Subagents: [https://code.claude.com/docs/en/sub-agents](https://code.claude.com/docs/en/sub-agents)
- Settings and file scopes: [https://code.claude.com/docs/en/settings](https://code.claude.com/docs/en/settings)

OpenCode docs:

- MCP servers: [https://opencode.ai/docs/mcp-servers](https://opencode.ai/docs/mcp-servers)
- Agents: [https://opencode.ai/docs/agents](https://opencode.ai/docs/agents)
- Config: [https://opencode.ai/docs/config](https://opencode.ai/docs/config)

## Quick Start by Harness

### GitHub Copilot (VS Code)

1. Open repository in VS Code.
2. Keep .vscode/mcp.json enabled.
3. Use specialist XML files or specialists.code-snippets.json.

### OpenAI Codex

1. Install Codex CLI.
2. Start in repo root so .codex/config.toml and AGENTS.md are discovered.
3. Use custom agents from .codex/agents/ by prompting Codex to spawn them by name.

### Claude Code

1. Start Claude in repo root.
2. Project MCP servers load from .mcp.json.
3. Project subagents load from .claude/agents/.
4. CLAUDE.md imports AGENTS.md for shared behavior.

### OpenCode

1. Start OpenCode in repo root.
2. Project MCP servers load from opencode.json.
3. Project agents load from .opencode/agents/.
4. AGENTS.md is referenced from opencode.json instructions.

## Notes

- Keep specialist logic in specialists/*.xml as source of truth.
- Keep AGENTS.md vendor-neutral.
- If MCP URLs or tool choices change, update all four harness config files together.
