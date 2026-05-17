# clearstreet-skills

> A collection of [Agent Skills](https://vercel.com/kb/guide/agent-skills-creating-installing-and-sharing-reusable-agent-context) that help coding agents work accurately with Clear Street Studio APIs, WebSockets, execution workflows, and platform concepts.

Clear Street Studio spans REST APIs, WebSocket streams, trading workflows, risk and margin data, locates, account/entity structures, symbology, SDKs, and Demo/Production environments. These skills are designed to make agents useful in that ecosystem while avoiding the most common failure mode: answering from stale model memory.

Every skill in this repo tells the agent to consult the latest official Clear Street Studio documentation before answering or generating code.

## Install

Skills install with a single command:

```bash
# The whole collection
npx skills add dvf/clearstreet-skills

# Or just one skill
npx skills add dvf/clearstreet-skills --skill "Clear Street Studio Expert"
npx skills add dvf/clearstreet-skills --skill "Clear Street REST API Expert"
npx skills add dvf/clearstreet-skills --skill "Clear Street WebSocket Expert"
```

List available skills:

```bash
npx skills add dvf/clearstreet-skills --list
```

You can also clone the repo and install from a local checkout:

```bash
npx skills add . --list --skill '*'
npx skills add . --skill "Clear Street Studio Expert"
```

## The Skills

Each skill is a directory under `skills/` with its own `SKILL.md`. They are designed to stand alone, but they compose well: use the Studio skill for broad conceptual questions, then the REST or WebSocket skill for implementation details.

### 🧭 `clear-street-studio-expert`

General Clear Street Studio expertise for questions about Studio concepts and workflows: REST and WebSocket capabilities, Demo vs Production behavior, accounts/entities, symbology, primitive data types, SDKs, order execution strategies, smart order routing, DMA, algorithmic strategies, locates, market data behavior, and trading/risk workflows.

Location: [`skills/clear-street-studio-expert/SKILL.md`](skills/clear-street-studio-expert/SKILL.md)

### 🔌 `clear-street-rest-api-expert`

Endpoint-level Clear Street Studio REST API expertise. Use it for authentication, endpoint discovery, request/response typing, SDK/client generation, integrations, troubleshooting API calls, and questions about REST API behavior. The skill includes a URL map of the current API reference and requires agents to inspect current request/response schemas before coding.

Location: [`skills/clear-street-rest-api-expert/SKILL.md`](skills/clear-street-rest-api-expert/SKILL.md)

### 📡 `clear-street-websocket-expert`

Clear Street Studio WebSocket expertise, especially the Execution Activity channel for streaming order, trade, position, buying power, and locate inventory updates. Use it for subscription payloads, auth, sequencing, replay behavior, heartbeat/error handling, reconnect logic, and typed streaming clients.

Location: [`skills/clear-street-websocket-expert/SKILL.md`](skills/clear-street-websocket-expert/SKILL.md)

## Official Clear Street documentation

The skills point agents back to the official documentation, including:

- Studio guides: https://docs.clearstreet.io/studio/docs
- Getting Started: https://docs.clearstreet.io/studio/docs/getting-started
- REST guide: https://docs.clearstreet.io/studio/docs/rest
- WebSocket guide: https://docs.clearstreet.io/studio/docs/websockets
- API reference: https://docs.clearstreet.io/studio/reference/

## Development

Validate that the skills CLI can discover the collection:

```bash
npx --yes skills add . --list --skill '*'
```

Expected result: the CLI validates the local path and lists all skills.

## Skill format

Skills live under `skills/<skill-directory>/SKILL.md` and use YAML frontmatter:

```md
---
name: Skill Name
description: When agents should use this skill.
---

# Skill instructions
```

## License

MIT
