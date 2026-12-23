# LexOne Web + API — agent guide

Start with the workspace [`../AGENTS.md`](../AGENTS.md) for the product overview, shared architecture documents, canonical backlog, and cross-platform rules. This repository contains the React frontend (`web_src/`) and Express + Mongoose + Socket.IO API (`node_api/`). Each has a nested guide with local instructions.

## Shared references

- Canonical API endpoint contracts: [`Endpoints.md`](Endpoints.md)
- Cross-platform implemented flows: [`../docs/architecture/implemented-flows.md`](../docs/architecture/implemented-flows.md)
- Live AI lawyer agent: [`../docs/architecture/ai-lawyer-agent.md`](../docs/architecture/ai-lawyer-agent.md)
- Future-only agent and MCP proposals: [`../docs/architecture/agent-future-design.md`](../docs/architecture/agent-future-design.md), [`../docs/architecture/mcp-future-design.md`](../docs/architecture/mcp-future-design.md)
- Infrastructure and deployment: [`INFRA.md`](INFRA.md)
- Active backlog: [GitHub Project #6](https://github.com/users/isoto-muuyal/projects/6). `MobileBacklog.MD` and other old backlog docs are historical references.

## Current AI lawyer search

The live endpoint is `POST /web/api/v1/lawyers/agent`, implemented in `node_api/src/controllers/web/agentController.js` and called by web and iOS (Android parity should use the same contract). It uses LLM intent extraction, MongoDB category/lawyer matching and ranking, and LLM response wording. It is not the future `agent_api/` service and does not use vector search. See the shared AI architecture document.

## Infrastructure

Read `INFRA.md` before changing deployment configuration, environment shape, DNS/TLS, or managed-service integrations. Keep API contract changes reflected in `Endpoints.md` and verify clients against that canonical contract.
