# ai901-cert-buddy (plugin package)

This folder is the installable Claude Code plugin form of AI-901 Cert Buddy. It is **generated** from the project's single source of truth in `../../.claude/` and `../../mcp-server/` by `scripts/build-plugin.ps1` (or `build-plugin.sh`). Do not edit files here by hand; edit the project primitives and re-run the build script.

## What it bundles

- `agents/` -- the cert-buddy orchestrator, grounding-verifier, and azure-principal-architect subagents.
- `commands/` -- `/quiz`, `/lab`, `/plan`, `/explain`, `/grade`.
- `skills/` -- item creator, lab creator, study planner, with their references.
- `hooks/` -- the four hook scripts plus `hooks.json` (rooted at `${CLAUDE_PLUGIN_ROOT}`).
- `mcp-server/` -- the FastMCP server (tools, resources, prompts).
- `.mcp.json` -- the Microsoft Learn MCP and the local cert-buddy server.

## Install

```text
/plugin marketplace add timothywarner-org/ai901-cert-buddy-claude
/plugin install ai901-cert-buddy
```

The local server needs its dependency once: `pip install -r mcp-server/requirements.txt`.
