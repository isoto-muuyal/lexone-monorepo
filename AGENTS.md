# LexOne workspace guide

This file is the shared starting point for work across the LexOne repositories in this workspace. Read it first, then read the `AGENTS.md` in the project you are changing and any nested guide in that project.

## What this workspace contains

LexOne is a legal services platform connecting clients with lawyers and legal offices (despachos). It consists of a React web app, an Express/Mongoose API, and native Android and iOS apps. The clients share product concepts and API contracts, while each app has platform-specific UI and implementation details.

## Shared project documents

- [`docs/architecture/implemented-flows.md`](docs/architecture/implemented-flows.md): cross-platform flows reconstructed from current code. Use this to understand current behavior.
- [`docs/architecture/android-app.md`](docs/architecture/android-app.md): Android app structure and platform notes.
- [`docs/architecture/ai-lawyer-agent.md`](docs/architecture/ai-lawyer-agent.md): live AI lawyer search flow, MongoDB retrieval, and why it is not vector RAG.
- [`docs/architecture/agent-future-design.md`](docs/architecture/agent-future-design.md): proposal for future agent service; proposal only, not the live implementation.
- [`docs/architecture/mcp-future-design.md`](docs/architecture/mcp-future-design.md): MCP/vector-search proposal; proposal only, not the live lawyer search path.
- [`LexOneWeb-API/Endpoints.md`](LexOneWeb-API/Endpoints.md): canonical API endpoint contracts for all clients. Check implementation in `LexOneWeb-API/node_api/` when contract and code appear inconsistent.
- [`LexOneWeb-API/INFRA.md`](LexOneWeb-API/INFRA.md): deployment and managed services. Read before infrastructure, environment, DNS, or deployment changes.
- [`LexOneWeb-API/CedulaVerification.md`](LexOneWeb-API/CedulaVerification.md), [`Subscriptions.md`](LexOneWeb-API/Subscriptions.md), and other feature docs in that repo: detailed feature-specific API/product behavior.

## Backlog

The active cross-platform backlog is [GitHub Project #6](https://github.com/users/isoto-muuyal/projects/6). Older `MobileBacklog.MD` and other backlog documents remain in their original locations for historical/reference context. Do not treat them as the active task list; check Project #6 for current status and priorities.

## Working across projects

- Keep shared behavior and API contracts consistent across web, Android, and iOS. Update the canonical endpoint contract when an API contract changes, and point platform implementation notes back to it.
- Use the implemented flow and architecture documents to understand existing behavior before changing it. Proposals under `docs/architecture/*future*` are not evidence that a feature is live. Verify current behavior in code.
- Preserve project-local conventions and follow the project’s `AGENTS.md`. Add/update project guidance when introducing a new subproject or materially changing its workflow.
- Avoid credentials, production data, or environment-specific secrets in documentation.

## Repository map

| Directory | Responsibility | Local guide |
|---|---|---|
| `LexOneWeb-API/web_src/` | React web frontend | `LexOneWeb-API/web_src/AGENTS.md` |
| `LexOneWeb-API/node_api/` | Express API and Mongoose models | `LexOneWeb-API/node_api/AGENTS.md` |
| `LexOneAndroid/` | Native Android app | `LexOneAndroid/AGENTS.md` |
| `LexOneIOS/` | Native iOS app | `LexOneIOS/AGENTS.md` |
