# Relay · multi-agent dev+test workflow

**Relay** is a model-agnostic multi-agent workflow for the whole dev + test lifecycle: a supervisor
dispatches, specialists each own one write channel, parallel helpers scale out — and a **scoring
gate** checks the flow was followed and re-runs until it passes (default pass 80, configurable).

- Source: https://github.com/InnoNestX/Relay
- Docs: https://innonestx.github.io/Relay/  (English, with a 中文 toggle)
- ClawHub: `clawhub install @xuxuclassmate/relay` (skill) · `clawhub package inspect @xuxuclassmate/relay` (plugin)

## Tags
- `latest`, `0.5.0` — multi-arch (arm64 / amd64).

## Use as an MCP server
Point any MCP client (Claude Code, Cursor, Gemini CLI, ChatGPT connectors, …) at:

```json
{ "mcpServers": { "relay": { "command": "docker", "args": ["run","-i","--rm","xuxuclassmate/relay:0.4.2@sha256:4ce5281fc95bbc709caf47c530031bc0750cb0f3168860cf456796e91c3165e8"] } } }
```

Tools exposed: `relay_list_skills`, `relay_get_skill`, `relay_get_file`, `relay_scorecard`.

## Use as a CLI
```bash
docker run --rm xuxuclassmate/relay:0.4.2@sha256:4ce5281fc95bbc709caf47c530031bc0750cb0f3168860cf456796e91c3165e8 list        # list the skills
docker run --rm xuxuclassmate/relay:0.4.2@sha256:4ce5281fc95bbc709caf47c530031bc0750cb0f3168860cf456796e91c3165e8 show supervisor
docker run --rm xuxuclassmate/relay:0.4.2@sha256:4ce5281fc95bbc709caf47c530031bc0750cb0f3168860cf456796e91c3165e8 score       # print the scoring gate
docker run --rm xuxuclassmate/relay:0.4.2@sha256:4ce5281fc95bbc709caf47c530031bc0750cb0f3168860cf456796e91c3165e8 help
```

## What's inside
The full Relay pack: bilingual skills, shared conventions, templates (incl. the
scorecard), a fictional end-to-end example, and the thin MCP/CLI server. Everything is desensitized —
systems are `{placeholders}`, examples use fictional names.

MIT · InnoNestX
