# Claude Code — AgentKeeper

## What this repo is

A Python package that proxies LLM (OpenAI + Anthropic) and MCP traffic, injecting configurable faults. Config lives in `.agentkeeper/`, created by `agentkeeper init`.

## Quick commands

```bash
pip install -e '.[dev]'
agentkeeper init
agentkeeper validate
agentkeeper serve
```

For MCP: `agentkeeper inspect` then `serve`.

## Skill

Install the portable skill with:

```bash
npx skills add mnvsk97/agentkeeper --skill agent-resilience-testing --yes
```

Then ask: `Test my agent for resilience.`

## Verification

Before suggesting a change is done: run **`agentkeeper verify`**.
